# Modul 8 — HTTP xizmat, standart kutubxona va context

Payshanba kuni kechqurun TezYetkaz'ning to'lov xizmati javob bermay qoldi. Xizmatning o'zi tirik edi — `/health` javob berardi. Lekin buyurtma yaratish endpoint'i har safar 30 soniya kutib, keyin timeout berardi.

Sabab tashqi to'lov gateway'ida edi: u sekinlashib qolgan, javob 20 soniyagacha cho'zilardi. TezYetkaz esa har bir so'rov uchun goroutine ochib, unda gateway javobini kutardi. Goroutine'lar to'planib borardi, har biri baza ulanishini ushlab turardi, ulanishlar pool'i tugadi, va **butun xizmat** ishlamay qoldi — hatto to'lovga aloqasi yo'q endpoint'lar ham.

Bitta tashqi xizmatning sekinlashuvi butun tizimni yiqitdi. Bu **kaskadli nosozlik** deb ataladi va uni oldini oladigan mexanizm Go'da bor: `context`.

Bu modul ikki narsa haqida: standart kutubxona bilan production darajasidagi HTTP xizmat qurish, va `context` orqali so'rovning butun umrini nazorat qilish.

---

## 8.1 `net/http` server: production darajasida

Modul 1 da minimal serverni ko'rdik. Endi uni jiddiy qilamiz.

```go
package main

import (
	"encoding/json"
	"errors"
	"log/slog"
	"net/http"
	"os"
	"time"
)

type Order struct {
	ID       string `json:"id"`
	Customer string `json:"customer"`
	Total    int64  `json:"total_tiyin"`
	Status   string `json:"status"`
}

type Server struct {
	log   *slog.Logger
	store *OrderStore
}

func (s *Server) Routes() http.Handler {
	mux := http.NewServeMux()

	mux.HandleFunc("GET /health", s.health)
	mux.HandleFunc("GET /orders/{id}", s.orderOl)
	mux.HandleFunc("POST /orders", s.orderYarat)
	mux.HandleFunc("PATCH /orders/{id}/status", s.statusOzgartir)
	mux.HandleFunc("GET /couriers", s.kuryerlar)

	// Middleware zanjiri — teskari tartibda o'raladi
	var h http.Handler = mux
	h = s.logMiddleware(h)
	h = s.recoverMiddleware(h)
	h = s.requestIDMiddleware(h)
	return h
}

func (s *Server) health(w http.ResponseWriter, r *http.Request) {
	javobYoz(w, http.StatusOK, map[string]string{"status": "ok"})
}

func (s *Server) orderOl(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")

	o, err := s.store.Ol(r.Context(), id)
	if err != nil {
		xatoYoz(w, s.log, err)
		return
	}
	javobYoz(w, http.StatusOK, o)
}

func (s *Server) orderYarat(w http.ResponseWriter, r *http.Request) {
	var req struct {
		Customer string `json:"customer"`
		Merchant string `json:"merchant"`
		Total    int64  `json:"total_tiyin"`
	}

	dec := json.NewDecoder(http.MaxBytesReader(w, r.Body, 1<<20))  // 1 MB chegara
	dec.DisallowUnknownFields()                                     // noma'lum maydon = xato

	if err := dec.Decode(&req); err != nil {
		javobYoz(w, http.StatusBadRequest, map[string]string{"error": err.Error()})
		return
	}

	o, err := s.store.Yarat(r.Context(), req.Customer, req.Merchant, req.Total)
	if err != nil {
		xatoYoz(w, s.log, err)
		return
	}

	w.Header().Set("Location", "/orders/"+o.ID)
	javobYoz(w, http.StatusCreated, o)
}

func javobYoz(w http.ResponseWriter, kod int, v any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(kod)
	if err := json.NewEncoder(w).Encode(v); err != nil {
		// Sarlavha allaqachon yuborilgan — faqat log qilamiz
		slog.Error("javob yozishda xato", "err", err)
	}
}

func xatoYoz(w http.ResponseWriter, log *slog.Logger, err error) {
	switch {
	case errors.Is(err, ErrTopilmadi):
		javobYoz(w, http.StatusNotFound, map[string]string{"error": "topilmadi"})
	case errors.Is(err, ErrNotogri):
		javobYoz(w, http.StatusBadRequest, map[string]string{"error": err.Error()})
	default:
		log.Error("ichki xato", "err", err)
		javobYoz(w, http.StatusInternalServerError, map[string]string{"error": "ichki xato"})
	}
}
```

Bir necha muhim narsaga e'tibor bering.

**`http.MaxBytesReader`** — so'rov tanasi hajmini cheklaydi. Busiz kimdir 10 GB lik JSON yuborib xotirangizni tugatishi mumkin. Bu **majburiy**, ixtiyoriy emas.

**`dec.DisallowUnknownFields()`** — noma'lum maydon bo'lsa xato beradi. Bu API kontraktini qat'iy qiladi va mijozning yozuv xatolarini (`totl_tiyin` o'rniga `total_tiyin`) darhol ko'rsatadi.

**`r.Context()`** — har bir so'rovning o'z context'i bor. Uni butun zanjir bo'ylab uzatish shart. Pastda batafsil ko'ramiz.

**Xatolarni bitta joyda HTTP kodiga moslashtirish** — har bir handler'da `if errors.Is(...)` takrorlash o'rniga.

### Server sozlamalari — timeout'lar

```go
func main() {
	log := slog.New(slog.NewJSONHandler(os.Stdout, nil))
	srv := &Server{log: log, store: NewOrderStore()}

	httpSrv := &http.Server{
		Addr:              ":8080",
		Handler:           srv.Routes(),
		ReadHeaderTimeout: 5 * time.Second,
		ReadTimeout:       15 * time.Second,
		WriteTimeout:      30 * time.Second,
		IdleTimeout:       120 * time.Second,
		MaxHeaderBytes:    1 << 20,
		ErrorLog:          slog.NewLogLogger(log.Handler(), slog.LevelError),
	}

	log.Info("server ishga tushdi", "addr", httpSrv.Addr)
	if err := httpSrv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
		log.Error("server xatosi", "err", err)
		os.Exit(1)
	}
}
```

> **⚠️ Amaliyotda**
>
> `http.ListenAndServe(":8080", mux)` — bu **timeout'siz server**. Bu Go'ning eng xavfli standart sozlamasi.
>
> Timeout bo'lmasa, xizmatingiz **Slowloris** hujumiga ochiq: hujumchi 10 000 ta ulanish ochadi va har birida sarlavhani baytma-bayt, sekundiga bir bayt tezlikda yuboradi. Har bir ulanish goroutine va fayl deskriptorini ushlab turadi. Xizmat yangi ulanish qabul qila olmay qoladi.
>
> Bu nazariy xavf emas. Bir loyihada shu tarzda xizmat ikki soatga to'xtatilgan va hujumga jami 40 KB trafik ketgan.
>
> Har bir timeout nimani boshqaradi:
>
> - **`ReadHeaderTimeout`** — sarlavhalarni o'qish. Slowloris'ga qarshi eng muhimi. 5–10 soniya.
> - **`ReadTimeout`** — butun so'rovni (sarlavha + tana) o'qish.
> - **`WriteTimeout`** — javob yozish. Handler ishlash vaqti ham shunga kiradi.
> - **`IdleTimeout`** — keep-alive ulanishda keyingi so'rovni kutish.
>
> Fayl yuklash yoki uzun so'rovlar bo'lsa, `WriteTimeout` ni katta qo'yish o'rniga o'sha marshrut uchun `http.TimeoutHandler` yoki context timeout ishlating.

### Middleware

Middleware — `http.Handler` ni olib, boshqa `http.Handler` qaytaradigan funksiya.

```go
type contextKey string

const requestIDKey contextKey = "request_id"

func (s *Server) requestIDMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		id := r.Header.Get("X-Request-ID")
		if id == "" {
			id = uuid.NewString()
		}
		w.Header().Set("X-Request-ID", id)

		ctx := context.WithValue(r.Context(), requestIDKey, id)
		next.ServeHTTP(w, r.WithContext(ctx))
	})
}

// Status kodini ushlab qolish uchun o'rovchi
type statusYozuvchi struct {
	http.ResponseWriter
	kod  int
	bayt int
}

func (w *statusYozuvchi) WriteHeader(kod int) {
	w.kod = kod
	w.ResponseWriter.WriteHeader(kod)
}

func (w *statusYozuvchi) Write(b []byte) (int, error) {
	if w.kod == 0 {
		w.kod = http.StatusOK
	}
	n, err := w.ResponseWriter.Write(b)
	w.bayt += n
	return n, err
}

func (s *Server) logMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		sw := &statusYozuvchi{ResponseWriter: w}

		next.ServeHTTP(sw, r)

		s.log.Info("so'rov",
			"metod", r.Method,
			"yol", r.URL.Path,
			"status", sw.kod,
			"bayt", sw.bayt,
			"davomiylik", time.Since(start),
			"request_id", r.Context().Value(requestIDKey),
			"ip", r.RemoteAddr,
		)
	})
}

func (s *Server) recoverMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			if rec := recover(); rec != nil {
				s.log.Error("panic",
					"panic", rec,
					"yol", r.URL.Path,
					"stack", string(debug.Stack()),
				)
				javobYoz(w, http.StatusInternalServerError, map[string]string{"error": "ichki xato"})
			}
		}()
		next.ServeHTTP(w, r)
	})
}
```

`statusYozuvchi` naqshi haqida bir ogohlantirish: `http.ResponseWriter` ni o'rasangiz, asl obyektning qo'shimcha interfeyslarini (`http.Flusher`, `http.Hijacker`, `io.ReaderFrom`) yo'qotasiz. WebSocket yoki SSE ishlatsangiz bu muammo bo'ladi. Yechim — `httpsnoop` kutubxonasi yoki kerakli interfeyslarni qo'lda uzatish.

> **🔧 Kapot ostida**
>
> `http.Server` har bir ulanish uchun **alohida goroutine** ochadi (`conn.serve`). Keep-alive yoqilgan bo'lsa, o'sha goroutine ulanishda ketma-ket kelayotgan barcha so'rovlarni ishlaydi.
>
> Bu shuni anglatadiki, 10 000 bir vaqtli ulanish = 10 000 goroutine. Har biri o'z o'qish va yozish buferiga ega (standart 4 KB dan). Ya'ni faqat buferlar uchun ~80 MB.
>
> `ServeMux` marshrutlarni ikkita strukturada saqlaydi: aniq yo'llar uchun map, namunali yo'llar uchun (Go 1.22 dan) **routing daraxti**. Daraxt segment bo'yicha qurilgan va har bir tugunda literal segmentlar, wildcard'lar va ko'p segmentli wildcard'lar alohida saqlanadi. Qidiruv aniqlik tartibida ketadi.
>
> **HTTP/2 avtomatik yoqiladi** — lekin faqat TLS bilan (`ListenAndServeTLS`). Oddiy HTTP'da h2c (cleartext HTTP/2) qo'llanmaydi; buning uchun `golang.org/x/net/http2/h2c` kerak.
>
> **Handler ichida panic bo'lsa** `net/http` uni ushlaydi, ulanishni yopadi va `ErrAbortHandler` bo'lmasa stack trace'ni `ErrorLog` ga yozadi. Ya'ni server yiqilmaydi — lekin sizning `recoverMiddleware` ingiz baribir kerak, chunki standart mexanizm mijozga chiroyli JSON javob qaytarmaydi.

### Graceful shutdown

```go
func main() {
	// ... server sozlash ...

	// Signal kutish
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	go func() {
		if err := httpSrv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
			log.Error("server xatosi", "err", err)
			os.Exit(1)
		}
	}()

	log.Info("server ishga tushdi", "addr", httpSrv.Addr)

	<-ctx.Done()
	log.Info("to'xtatish signali olindi, joriy so'rovlar tugatilmoqda...")

	shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	if err := httpSrv.Shutdown(shutdownCtx); err != nil {
		log.Error("graceful shutdown muvaffaqiyatsiz", "err", err)
		httpSrv.Close()   // majburan yopamiz
	}

	// Boshqa resurslarni yopish
	db.Close()
	log.Info("server to'xtadi")
}
```

`Shutdown` yangi ulanishlarni qabul qilishni to'xtatadi, bo'sh keep-alive ulanishlarni yopadi, va faol so'rovlar tugashini kutadi. Kubernetes pod'ni o'chirayotganda `SIGTERM` yuboradi — bu kod bo'lmasa, joriy so'rovlar yarim yo'lda uziladi.

`signal.NotifyContext` (Go 1.16 dan) signal kutishni context'ga bog'laydi — bu eski `make(chan os.Signal, 1)` naqshidan ancha toza.

### 📝 O'zingizni sinang

**Test**

1. `http.ListenAndServe(":8080", mux)` da qanday xavf bor?
   A) Port band bo'lishi
   B) Timeout'lar yo'q — Slowloris hujumiga ochiq
   C) TLS yo'q
   D) Xavf yo'q

2. `http.MaxBytesReader` nima qiladi?
   A) Javobni cheklaydi
   B) So'rov tanasi hajmini cheklaydi
   C) Sarlavhalarni cheklaydi
   D) Ulanishlar sonini cheklaydi

3. `dec.DisallowUnknownFields()` nima beradi?
   A) Tezlik
   B) Noma'lum JSON maydoni bo'lsa xato — qat'iy API kontrakti
   C) Xavfsizlik
   D) Kichikroq javob

4. `http.Server.Shutdown` nima qiladi?
   A) Darhol to'xtatadi
   B) Yangi ulanishlarni to'xtatib, faol so'rovlar tugashini kutadi
   C) Faqat log yozadi
   D) Process'ni o'ldiradi

5. `http.ResponseWriter` ni o'rashda qanday xavf bor?
   A) Sekinlashadi
   B) Asl obyektning qo'shimcha interfeyslari (`Flusher`, `Hijacker`) yo'qoladi
   C) Panic
   D) Xavf yo'q

**Amaliy topshiriq**

1. TezYetkaz serverini to'liq production ko'rinishiga keltiring: barcha timeout'lar, `MaxBytesReader`, `DisallowUnknownFields`, uchta middleware (request ID, log, recover), va graceful shutdown. `SIGTERM` yuborib, joriy so'rov tugatilishini isbotlang.
2. Slowloris hujumini simulyatsiya qiling: 100 ta ulanish ochib, har birida sarlavhani sekin yuboradigan skript yozing. `ReadHeaderTimeout` siz va u bilan serverning xatti-harakatini solishtiring va `docs/slowloris.md` da hujjatlashtiring.

**Mulohaza savollari**

1. Go standart holda timeout'siz server beradi. Bu xavfli standart. Nima uchun Go jamoasi buni o'zgartirmayapti? (Kompatibillik haqida o'ylang.)
2. Har bir ulanish uchun goroutine — bu model 100 000 ulanishda qanday cheklovga uchraydi? Muqobil modellar (event loop) qanday savdolar bilan keladi?
3. Middleware zanjiri teskari tartibda o'raladi. Bu qaysi tartibda ishlaydi va nima uchun `recover` middleware `log` dan tashqarida bo'lishi kerak?

---

## 8.2 `context` — so'rovning umri

`context.Context` — Go'da bekor qilish, timeout va so'rov doirasidagi qiymatlarni uzatish uchun standart mexanizm.

Modul boshidagi kaskadli nosozlik aynan context bo'lmagani uchun sodir bo'lgan edi.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

func sekinIsh(ctx context.Context, davomiylik time.Duration) error {
	select {
	case <-time.After(davomiylik):
		return nil
	case <-ctx.Done():
		return ctx.Err()          // context.Canceled yoki context.DeadlineExceeded
	}
}

func main() {
	// Timeout
	ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
	defer cancel()                // MAJBURIY — resurslarni ozod qiladi

	if err := sekinIsh(ctx, 500*time.Millisecond); err != nil {
		fmt.Println("1:", err, "| deadline?", errors.Is(err, context.DeadlineExceeded))
	}

	// Qo'lda bekor qilish
	ctx2, cancel2 := context.WithCancel(context.Background())
	go func() {
		time.Sleep(50 * time.Millisecond)
		cancel2()
	}()

	if err := sekinIsh(ctx2, time.Second); err != nil {
		fmt.Println("2:", err, "| canceled?", errors.Is(err, context.Canceled))
	}
}
```

```
1: context deadline exceeded | deadline? true
2: context canceled | canceled? true
```

### To'rt xil context

```go
context.Background()                        // ildiz — main, init, testlarda
context.TODO()                              // "keyinroq to'g'rilayman" belgisi
context.WithCancel(parent)                  // qo'lda bekor qilinadigan
context.WithTimeout(parent, d)              // d vaqtdan keyin bekor
context.WithDeadline(parent, t)             // t vaqtida bekor
context.WithValue(parent, key, val)         // qiymat qo'shish
context.WithoutCancel(parent)               // Go 1.21: qiymatlarni saqlab, bekor qilishni ajratish
context.AfterFunc(ctx, f)                   // Go 1.21: ctx bekor bo'lganda f ni ishga tushirish
```

Context'lar **daraxt** hosil qiladi. Ota bekor qilinsa — barcha bolalar ham bekor bo'ladi. Teskarisi emas.

### Qoidalar

**1. `ctx` doim birinchi parametr va `ctx` deb nomlanadi.**
```go
func (s *Store) Ol(ctx context.Context, id string) (*Order, error)
```

**2. Context'ni struct'da saqlamang.**
```go
type Server struct {
	ctx context.Context   // YOMON
}
```
Context so'rovga tegishli, obyektga emas. Yagona istisno — `http.Request` ning o'zi (u ham buni ichkarida saqlaydi).

**3. `nil` context uzatmang.** Kerak bo'lsa `context.TODO()`.

**4. `cancel` ni doim chaqiring.**
```go
ctx, cancel := context.WithTimeout(parent, time.Second)
defer cancel()
```
Chaqirmasangiz — taymer va context daraxti tugunlari ozod bo'lmaydi. Bu **context leak**. `go vet` ning `lostcancel` tekshiruvi buni topadi.

**5. Context qiymatlarini funksiya parametri o'rniga ishlatmang.**

`context.WithValue` faqat **so'rov doirasidagi metama'lumot** uchun: request ID, trace ID, autentifikatsiya qilingan foydalanuvchi. Biznes mantiqining parametrlari uchun emas.

```go
// YOMON
ctx = context.WithValue(ctx, "userID", 42)
ctx = context.WithValue(ctx, "limit", 100)

// YAXSHI
func Ol(ctx context.Context, userID int, limit int) ([]Order, error)
```

Sababi: context qiymatlari tipsiz (`any`), kompilyator ularni tekshirmaydi, va funksiya imzosidan nima kerakligi ko'rinmaydi.

### Kalit tipi — muhim tafsilot

```go
// YOMON — to'qnashuv mumkin
ctx = context.WithValue(ctx, "request_id", id)

// YAXSHI — o'z tipingiz, boshqa paket bilan to'qnashmaydi
type contextKey string
const requestIDKey contextKey = "request_id"

ctx = context.WithValue(ctx, requestIDKey, id)
```

`string` kalit ishlatsangiz, boshqa paket ham `"request_id"` yozib, sizning qiymatingizni bosib ketishi mumkin. O'z tipingiz bilan bu imkonsiz.

Yaxshiroq — tipli yordamchilar:

```go
type contextKey struct{ name string }

var requestIDKey = &contextKey{"request_id"}

func RequestIDBilan(ctx context.Context, id string) context.Context {
	return context.WithValue(ctx, requestIDKey, id)
}

func RequestID(ctx context.Context) (string, bool) {
	id, ok := ctx.Value(requestIDKey).(string)
	return id, ok
}
```

Endi foydalanuvchi type assertion yozmaydi va kalit butunlay yashirin.

> **🔧 Kapot ostida**
>
> `context.Context` — bu interfeys, va uning to'rtta amalga oshirilishi bor. Ularning har biri **ota context'ga pointer saqlaydi**, ya'ni context'lar bog'langan ro'yxat (aslida daraxt) hosil qiladi.
>
> `context.WithValue(parent, k, v)` shunchaki `valueCtx{parent, k, v}` yasaydi. `ctx.Value(kalit)` chaqirilganda u o'z kalitini tekshiradi, mos kelmasa **otasiga o'tadi**, va shu tarzda ildizgacha yuradi.
>
> Bundan ikkita amaliy natija kelib chiqadi. Birinchidan, `Value` qidiruvi **chiziqli** — o'nta qiymat qo'shsangiz, oxirgisini topish uchun o'nta qadam kerak. Shuning uchun context'ga o'nlab qiymat tiqishtirmang. Ikkinchidan, qiymat qo'shish **hech qachon eski context'ni o'zgartirmaydi** — u yangi tugun yasaydi, shuning uchun context'lar concurrency uchun xavfsiz.
>
> `WithCancel` esa boshqacha. U `cancelCtx` yasaydi va uni **otasiga ro'yxatdan o'tkazadi** (`propagateCancel` funksiyasi). Ota bekor qilinganda u o'z bolalari ro'yxatini aylanib chiqib, har birining `cancel` funksiyasini chaqiradi va `done` kanalini yopadi.
>
> Mana shu yerda `cancel` ni chaqirmaslikning haqiqiy narxi ko'rinadi: bola context ota ro'yxatida **qolib ketadi**. Ota uzoq yashaydigan bo'lsa (masalan, xizmatning ildiz context'i), bu ro'yxat cheksiz o'sadi. Har bir tugun o'zi bilan birga taymerni va u havola qilgan hamma narsani ushlab turadi. `cancel()` chaqirilganda esa bola otaning ro'yxatidan o'chiriladi.
>
> `WithTimeout` — bu `WithCancel` ustiga `time.AfterFunc` qo'yilgani, xolos. Taymer ishga tushganda u `cancel` ni `DeadlineExceeded` sababi bilan chaqiradi.
>
> Va nihoyat, `ctx.Done()` qaytaradigan kanal — bu oddiy `chan struct{}`. Bekor qilish `close(done)` orqali amalga oshiriladi, shuning uchun **barcha kutuvchilar bir vaqtda** uyg'onadi (Modul 6 dagi signal kanali naqshi).

### Context'ni butun zanjir bo'ylab uzatish

Bu modulning eng muhim amaliy qismi:

```go
package main

import (
	"context"
	"database/sql"
	"encoding/json"
	"net/http"
	"time"
)

// HTTP handler — context so'rovdan keladi
func (s *Server) orderOl(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()
	o, err := s.svc.Ol(ctx, r.PathValue("id"))
	// ...
}

// Servis qatlami — context'ni uzatadi
func (s *Service) Ol(ctx context.Context, id string) (*Order, error) {
	o, err := s.repo.Ol(ctx, id)
	if err != nil {
		return nil, err
	}
	// Tashqi xizmatga so'rov — o'z, qisqaroq timeout bilan
	ctx2, cancel := context.WithTimeout(ctx, 2*time.Second)
	defer cancel()

	holat, err := s.gateway.TolovHolati(ctx2, o.PaymentID)
	if err != nil {
		return nil, err
	}
	o.PaymentStatus = holat
	return o, nil
}

// Repository — bazaga uzatadi
func (r *Repo) Ol(ctx context.Context, id string) (*Order, error) {
	row := r.db.QueryRowContext(ctx, "SELECT id, total FROM orders WHERE id = $1", id)
	var o Order
	if err := row.Scan(&o.ID, &o.Total); err != nil {
		if errors.Is(err, sql.ErrNoRows) {
			return nil, ErrTopilmadi
		}
		return nil, err
	}
	return &o, nil
}

// HTTP klient — context'ni so'rovga bog'laydi
func (g *Gateway) TolovHolati(ctx context.Context, txID string) (string, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, g.baseURL+"/tx/"+txID, nil)
	if err != nil {
		return "", err
	}
	resp, err := g.client.Do(req)
	if err != nil {
		return "", err
	}
	defer resp.Body.Close()

	var v struct{ Status string `json:"status"` }
	if err := json.NewDecoder(resp.Body).Decode(&v); err != nil {
		return "", err
	}
	return v.Status, nil
}
```

Endi mijoz ulanishni uzsa, `r.Context()` bekor bo'ladi, va bu **butun zanjir bo'ylab** tarqaladi: baza so'rovi bekor qilinadi, HTTP so'rov uziladi, hech qanday resurs bekor sarflanmaydi.

Modul boshidagi kaskadli nosozlik aynan shu tufayli oldini olinardi: gateway sekinlashsa, 2 soniyalik timeout ishga tushardi, goroutine ozod bo'lardi, baza ulanishi qaytarilardi.

> **⚠️ Amaliyotda**
>
> Eng ko'p uchraydigan context xatosi — **fon vazifasiga so'rov context'ini uzatish**.
>
> ```go
> func (s *Server) orderYarat(w http.ResponseWriter, r *http.Request) {
>     o, _ := s.svc.Yarat(r.Context(), ...)
>
>     go s.smsYubor(r.Context(), o)    // ← XATO
>
>     javobYoz(w, 201, o)
> }
> ```
>
> Handler qaytgan zahoti `r.Context()` **bekor qilinadi**. SMS goroutine'i endi bekor qilingan context bilan ishlaydi va tashqi so'rovi darhol `context canceled` bilan yiqiladi.
>
> Bu bug jimgina ishlaydi: SMS'lar yuborilmaydi, lekin xato faqat logda ko'rinadi va odatda hech kim qaramaydi. Bir loyihada bu uch oy davom etgan — mijozlar SMS olmaganidan shikoyat qilgunicha.
>
> Yechim Go 1.21 dan beri toza:
>
> ```go
> // Bekor qilishni ajratamiz, lekin qiymatlarni (trace ID, request ID) saqlaymiz
> bgCtx := context.WithoutCancel(r.Context())
> bgCtx, cancel := context.WithTimeout(bgCtx, 30*time.Second)
>
> go func() {
>     defer cancel()
>     s.smsYubor(bgCtx, o)
> }()
> ```
>
> Go 1.21 gacha `context.Background()` dan yangi context yasab, qiymatlarni qo'lda ko'chirish kerak edi.

### 📝 O'zingizni sinang

**Test**

1. `ctx` funksiyada qayerda turishi kerak?
   A) Oxirgi parametr
   B) Birinchi parametr
   C) Struct maydonida
   D) Global o'zgaruvchida

2. `cancel` ni chaqirmasangiz nima bo'ladi?
   A) Hech narsa
   B) Context leak — taymer va daraxt tugunlari ozod bo'lmaydi
   C) Panic
   D) Timeout ishlamaydi

3. `context.WithValue` kaliti nima uchun o'z tipingiz bo'lishi kerak?
   A) Tezlik uchun
   B) Boshqa paket bilan to'qnashuvni oldini olish uchun
   C) Xotira tejash uchun
   D) Kompilyator talab qiladi

4. Handler qaytganda `r.Context()` bilan nima bo'ladi?
   A) Hech narsa
   B) Bekor qilinadi
   C) Yangilanadi
   D) Saqlanadi

5. `context.WithoutCancel` (Go 1.21) nima qiladi?
   A) Context'ni o'chiradi
   B) Qiymatlarni saqlab, bekor qilish zanjirini uzadi
   C) Timeout'ni olib tashlaydi
   D) Yangi ildiz context yaratadi

**Amaliy topshiriq**

1. TezYetkaz'ning butun zanjiriga context uzating: handler → service → repository → HTTP klient. Har bir bosqichda o'z timeout'ini qo'ying (umumiy 10s, baza 3s, tashqi API 2s). Mijoz ulanishni uzganda barcha bosqichlar to'xtaganini logdan isbotlang.
2. Fon vazifasi bug'ini takrorlang: handler ichida `go` bilan `r.Context()` uzating va SMS yuborish "yiqilishini" ko'rsating. Keyin `context.WithoutCancel` bilan tuzating. Ikkala holatni `docs/context-bg.md` da hujjatlashtiring.

**Mulohaza savollari**

1. Context Go'ga 1.7 da qo'shilgan va u "virusli" — bir marta ishlatsangiz, butun kod bazasi bo'ylab tarqaladi. Bu qanday narx va u nimaga arziydi?
2. `context.WithValue` tipsiz. Generics qo'shilgandan keyin uni tipli qilish mumkin edimi? Nima uchun qilinmagan?
3. Context bekor qilish **kooperativ** — funksiya `ctx.Done()` ni tekshirmasa, u to'xtamaydi. Bu qanday muammo tug'diradi va majburiy to'xtatish nima uchun mumkin emas?

---

## 8.3 HTTP klient: to'g'ri sozlash

```go
// YOMON — production'da hech qachon
resp, err := http.Get(url)
```

`http.DefaultClient` ning **timeout'i yo'q**. Tashqi xizmat javob bermasa, so'rov abadiy osilib qoladi.

```go
package main

import (
	"context"
	"net"
	"net/http"
	"time"
)

func YangiKlient() *http.Client {
	transport := &http.Transport{
		DialContext: (&net.Dialer{
			Timeout:   5 * time.Second,
			KeepAlive: 30 * time.Second,
		}).DialContext,

		MaxIdleConns:        100,   // barcha hostlar uchun jami
		MaxIdleConnsPerHost: 10,    // bitta host uchun (standart atigi 2!)
		MaxConnsPerHost:     50,    // bitta hostga jami ulanish chegarasi
		IdleConnTimeout:     90 * time.Second,

		TLSHandshakeTimeout:   5 * time.Second,
		ExpectContinueTimeout: 1 * time.Second,
		ResponseHeaderTimeout: 10 * time.Second,

		ForceAttemptHTTP2: true,
	}

	return &http.Client{
		Transport: transport,
		Timeout:   30 * time.Second,   // butun so'rov uchun umumiy chegara
	}
}
```

**`MaxIdleConnsPerHost` standart qiymati 2 ta** — bu eng ko'p uchraydigan tezlik muammosi. Bitta tashqi API'ga sekundiga 100 so'rov yuborsangiz, faqat 2 ta ulanish qayta ishlatiladi, qolganlari har safar yangi TCP + TLS handshake qiladi. Bu so'rov vaqtiga 50–200 ms qo'shadi.

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"time"
)

type Gateway struct {
	client  *http.Client
	baseURL string
}

func (g *Gateway) TolovHolati(ctx context.Context, txID string) (string, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet,
		fmt.Sprintf("%s/tx/%s", g.baseURL, txID), nil)
	if err != nil {
		return "", fmt.Errorf("so'rov yaratishda: %w", err)
	}
	req.Header.Set("Accept", "application/json")

	resp, err := g.client.Do(req)
	if err != nil {
		return "", fmt.Errorf("so'rov yuborishda: %w", err)
	}
	defer func() {
		io.Copy(io.Discard, resp.Body)   // ulanish qayta ishlatilishi uchun
		resp.Body.Close()
	}()

	if resp.StatusCode != http.StatusOK {
		tana, _ := io.ReadAll(io.LimitReader(resp.Body, 4096))
		return "", fmt.Errorf("gateway %d qaytardi: %s", resp.StatusCode, tana)
	}

	var v struct {
		Status string `json:"status"`
	}
	if err := json.NewDecoder(resp.Body).Decode(&v); err != nil {
		return "", fmt.Errorf("javobni o'qishda: %w", err)
	}
	return v.Status, nil
}
```

> **⚠️ Amaliyotda**
>
> Ikkita klassik xato bor va ikkalasi ham jimgina ishlaydi.
>
> **1. `resp.Body` ni yopmaslik.** Bu ulanishni va uning buferini ushlab turadi. Yuz so'rovdan keyin fayl deskriptorlari tugaydi:
>
> ```
> dial tcp: socket: too many open files
> ```
>
> **`defer resp.Body.Close()` ni `err` tekshiruvidan keyin darhol yozing** — hatto tanani o'qimasangiz ham.
>
> **2. Tanani oxirigacha o'qimaslik.** Bu nozikroq:
>
> ```go
> resp, _ := client.Do(req)
> defer resp.Body.Close()
> if resp.StatusCode != 200 {
>     return errors.New("xato")        // tana o'qilmadi!
> }
> ```
>
> HTTP keep-alive ulanishi qayta ishlatilishi uchun tana **to'liq o'qilgan** bo'lishi kerak. O'qilmasa, `Transport` ulanishni qayta ishlata olmaydi va yangisini ochadi. Natijada connection pool foydasiz bo'ladi.
>
> Yechim — `io.Copy(io.Discard, resp.Body)` yopishdan oldin. Katta tanalarda `io.LimitReader` bilan cheklang, aks holda 1 GB lik javobni bekorga o'qib chiqasiz.
>
> Bir loyihada bu muammo tufayli tashqi API bilan ishlash latency'si 15 ms dan 180 ms ga chiqqan. Kod to'g'ri ko'rinardi, `Close()` ham bor edi — faqat tana o'qilmasdi.

### Retry va circuit breaker

Tashqi xizmatlar ishonchsiz. Ikkita himoya mexanizmi kerak.

```go
package main

import (
	"context"
	"errors"
	"math"
	"math/rand/v2"
	"time"
)

func RetryBilan(ctx context.Context, maxUrinish int, f func(ctx context.Context) error) error {
	var oxirgiXato error

	for urinish := 0; urinish < maxUrinish; urinish++ {
		if urinish > 0 {
			// Eksponensial backoff + jitter
			kechikish := time.Duration(math.Pow(2, float64(urinish-1))) * 100 * time.Millisecond
			jitter := time.Duration(rand.Int64N(int64(kechikish / 2)))

			select {
			case <-time.After(kechikish + jitter):
			case <-ctx.Done():
				return ctx.Err()
			}
		}

		oxirgiXato = f(ctx)
		if oxirgiXato == nil {
			return nil
		}
		// Bekor qilingan bo'lsa qayta urinmaymiz
		if errors.Is(oxirgiXato, context.Canceled) || errors.Is(oxirgiXato, context.DeadlineExceeded) {
			return oxirgiXato
		}
	}
	return oxirgiXato
}
```

`math/rand/v2` — Go 1.22 da qo'shilgan yangi paket. Eski `math/rand` dan farqi: global holat yo'q (`rand.Seed` kerak emas), tezroq algoritm (PCG va ChaCha8), va toza API (`rand.IntN` o'rniga `rand.Intn`).

**Jitter nima uchun kerak?** Jittersiz, xizmat tiklanganda barcha mijozlar bir vaqtda qayta urinadi va uni yana yiqitadi. Bu "thundering herd" muammosi. Tasodifiy qo'shimcha kechikish so'rovlarni vaqt bo'yicha tarqatadi.

### 📝 O'zingizni sinang

**Test**

1. `http.DefaultClient` ning asosiy muammosi nima?
   A) Sekin
   B) Timeout'i yo'q
   C) HTTP/2 qo'llamaydi
   D) Concurrency-safe emas

2. `MaxIdleConnsPerHost` standart qiymati qancha?
   A) 2
   B) 10
   C) 100
   D) Cheksiz

3. `resp.Body` ni o'qimasdan yopish nimaga olib keladi?
   A) Xotira sizishi
   B) Keep-alive ulanishi qayta ishlatilmaydi
   C) Panic
   D) Ma'lumot yo'qolishi

4. Retry'da jitter nima uchun kerak?
   A) Tezlik
   B) Thundering herd — barcha mijozlarning bir vaqtda qayta urinishini oldini olish
   C) Xotira
   D) Log tozaligi

5. `math/rand/v2` (Go 1.22) ning eskisidan farqi nima?
   A) Sekinroq
   B) Global holat yo'q, tezroq algoritm, toza API
   C) Faqat `int` qo'llaydi
   D) Kriptografik xavfsiz

**Amaliy topshiriq**

1. TezYetkaz uchun to'g'ri sozlangan HTTP klient yozing va uch to'lov gateway'i bilan ishlating. `MaxIdleConnsPerHost` ni 2 (standart) va 50 qilib, 1000 so'rovning umumiy vaqtini solishtiring. Natijani `docs/http-client.md` da yozing.
2. `RetryBilan` funksiyasini yozing va uni `testing/synctest` bilan test qiling: 5 urinish, eksponensial backoff, jami kutish vaqtini aniq tekshiring. Test 0.05s dan tez o'tsin.

**Mulohaza savollari**

1. `MaxIdleConnsPerHost` standart qiymati 2 — bu ko'p loyihada tezlik muammosi. Nima uchun standart shunday past va uni o'zgartirish nima uchun xavfli bo'lardi?
2. Retry qaysi holatlarda **zararli**? (Idempotentlik haqida o'ylang.)
3. Circuit breaker naqshi retry'dan qanday farq qiladi va qachon ikkalasi birga kerak?

---

## 8.4 JSON bilan ishlash

```go
package main

import (
	"encoding/json"
	"fmt"
	"time"
)

type Order struct {
	ID        string     `json:"id"`
	Customer  string     `json:"customer"`
	Total     int64      `json:"total_tiyin"`
	Note      string     `json:"note,omitempty"`      // bo'sh bo'lsa chiqmaydi
	Discount  int64      `json:"discount,omitzero"`   // Go 1.24: nol bo'lsa chiqmaydi
	Internal  string     `json:"-"`                   // hech qachon chiqmaydi
	CreatedAt time.Time  `json:"created_at"`
	DeliverAt *time.Time `json:"deliver_at"`          // nil -> null
}

func main() {
	o := Order{
		ID:        "ORD-7781",
		Customer:  "Anvar Rasulov",
		Total:     4500000,
		Internal:  "maxfiy ma'lumot",
		CreatedAt: time.Date(2026, 8, 15, 14, 30, 0, 0, time.UTC),
	}

	b, _ := json.MarshalIndent(o, "", "  ")
	fmt.Println(string(b))
}
```

```json
{
  "id": "ORD-7781",
  "customer": "Anvar Rasulov",
  "total_tiyin": 4500000,
  "created_at": "2026-08-15T14:30:00Z",
  "deliver_at": null
}
```

### `omitempty` va `omitzero` — muhim farq

> *`omitzero` Go 1.24+ talab qiladi*

`omitempty` uzoq vaqt davomida chalkash ishlagan. U "bo'sh" deb hisoblaydi: `false`, `0`, `nil` pointer, bo'sh massiv/slice/map/string. Lekin **struct'lar uchun ishlamaydi**:

```go
type T struct {
	Vaqt time.Time `json:"vaqt,omitempty"`
}
// json.Marshal(T{}) -> {"vaqt":"0001-01-01T00:00:00Z"}
// omitempty ishlamadi!
```

Go 1.24 dagi `omitzero` buni tuzatadi:

```go
type T struct {
	Vaqt time.Time `json:"vaqt,omitzero"`
}
// json.Marshal(T{}) -> {}
```

`omitzero` tipning zero value'sini tekshiradi (yoki `IsZero() bool` metodini, agar bor bo'lsa). Bu `omitempty` dan aniqroq va bashorat qilinadigan.

### Maxsus marshalling

```go
package main

import (
	"encoding/json"
	"fmt"
)

type Tiyin int64

func (t Tiyin) MarshalJSON() ([]byte, error) {
	return []byte(fmt.Sprintf(`{"tiyin":%d,"som":"%.2f"}`, int64(t), float64(t)/100)), nil
}

func (t *Tiyin) UnmarshalJSON(b []byte) error {
	var v struct {
		Tiyin int64 `json:"tiyin"`
	}
	if err := json.Unmarshal(b, &v); err != nil {
		return err
	}
	*t = Tiyin(v.Tiyin)
	return nil
}

type Order struct {
	ID    string `json:"id"`
	Total Tiyin  `json:"total"`
}

func main() {
	b, _ := json.Marshal(Order{ID: "ORD-1", Total: 4500000})
	fmt.Println(string(b))

	var o Order
	json.Unmarshal(b, &o)
	fmt.Println(o.Total)
}
```

```json
{"id":"ORD-1","total":{"tiyin":4500000,"som":"45000.00"}}
```
```
4500000
```

### Stream bilan ishlash

Katta hajmlarda `Marshal`/`Unmarshal` o'rniga `Encoder`/`Decoder`:

```go
// Butun javobni xotiraga yig'masdan yozish
enc := json.NewEncoder(w)
enc.SetIndent("", "  ")
enc.Encode(katta Struktura)

// Ketma-ket JSON obyektlarini o'qish (JSONL formati)
dec := json.NewDecoder(fayl)
for {
	var o Order
	if err := dec.Decode(&o); err == io.EOF {
		break
	} else if err != nil {
		return err
	}
	ishla(o)
}
```

### `encoding/json/v2` — Go 1.25 dagi eksperiment

> *Go 1.25+ da eksperiment sifatida*

`encoding/json` 2011-yildan beri deyarli o'zgarmagan va bir necha jiddiy kamchiligi bor: sekinlik (reflection'ga to'liq tayanadi), chalkash `omitempty`, noto'g'ri JSON'ni jimgina qabul qilish, va `MarshalJSON` ning stream'siz ishlashi.

Go 1.25 da yangi versiya eksperiment sifatida chiqdi:

```bash
GOEXPERIMENT=jsonv2 go build ./...
```

Yangiliklar:
- **Sezilarli tezroq**, ayniqsa unmarshalling (ba'zi o'lchovlarda 2–10 barobar)
- **`json/jsontext`** — past darajali token API'si
- Aniqroq semantika: takroriy kalitlar, katta sonlar, noto'g'ri UTF-8 uchun qat'iy qoidalar
- Sozlanadigan opsiyalar: `json.Deterministic`, `json.RejectUnknownMembers` va boshqalar
- `MarshalerTo`/`UnmarshalerFrom` — stream bilan ishlaydigan interfeyslar

Muhimi: **`encoding/json` (v1) hech qayerga ketmaydi.** Kompatibillik va'dasi tufayli u abadiy qoladi. `json/v2` yoqilganda v1 API'si v2 ustida amalga oshiriladi va xatti-harakati saqlanadi.

Bu hali eksperiment — production'da ishlatmang, lekin kuzatib boring.

### 📝 O'zingizni sinang

**Test**

1. `json:"-"` nima qiladi?
   A) Maydonni `null` qiladi
   B) Maydon JSON'da umuman chiqmaydi
   C) Maydonni majburiy qiladi
   D) Nomini `-` qiladi

2. `omitempty` `time.Time` bilan nima uchun ishlamaydi?
   A) Bug
   B) `time.Time` struct — `omitempty` struct'larni "bo'sh" deb hisoblamaydi
   C) `time.Time` pointer emas
   D) Aslida ishlaydi

3. `omitzero` (Go 1.24) nimasi bilan farq qiladi?
   A) Tezroq
   B) Tipning zero value'sini (yoki `IsZero()` ni) tekshiradi — struct'lar bilan ham ishlaydi
   C) Faqat sonlar uchun
   D) Faqat pointer'lar uchun

4. Katta JSON javob yozishda nima ishlatish kerak?
   A) `json.Marshal` + `w.Write`
   B) `json.NewEncoder(w).Encode`
   C) `fmt.Fprintf`
   D) `strings.Builder`

5. `encoding/json/v2` Go 1.25 da qanday holatda?
   A) Standart
   B) `GOEXPERIMENT=jsonv2` ostida eksperiment
   C) Olib tashlangan
   D) Faqat testda

**Amaliy topshiriq**

1. TezYetkaz'ning barcha modellariga to'g'ri JSON teglarini qo'ying. `Tiyin` tipi uchun maxsus `MarshalJSON`/`UnmarshalJSON` yozing — u JSON'da so'm ko'rinishida chiqsin, lekin ichkarida tiyin bo'lib qolsin. `omitzero` va `omitempty` farqini o'z modellaringizda ko'rsating.
2. 100 000 buyurtmani JSON'ga yozishning uch usulini benchmark qiling: `json.Marshal` + `Write`, `json.NewEncoder(w).Encode`, va JSONL (har qatorga bitta obyekt). Xotira va vaqt bo'yicha solishtiring, natijani `docs/json-bench.md` da yozing.

**Mulohaza savollari**

1. `omitempty` 14 yil davomida chalkash ishlagan va faqat 2025-yilda `omitzero` bilan tuzatildi. Nima uchun uni to'g'ridan-to'g'ri tuzatib bo'lmadi?
2. `encoding/json` reflection'ga tayanadi va bu sekin. Kod generatsiyasi (`easyjson`, `ffjson`) tezroq. Nima uchun standart kutubxona bu yo'ldan bormagan?
3. `json/v2` yangi paket sifatida qo'shilyapti, eskisi qolmoqda. Bu Go 1 Compatibility Promise'ning amaliy natijasi. Bunday yondashuvning uzoq muddatli narxi nima?

---

## 8.5 `log/slog` — strukturalangan logging

> *Go 1.21+ talab qiladi*

Eski `log` paketi matn yozardi:

```go
log.Printf("buyurtma yaratildi: %s, mijoz: %s, summa: %d", id, mijoz, summa)
```

```
2026/08/15 14:30:00 buyurtma yaratildi: ORD-7781, mijoz: Anvar, summa: 4500000
```

Bu odam uchun o'qishga qulay, mashina uchun — dahshat. Loki, Elasticsearch yoki Datadog'da "summasi 1 milliondan katta barcha buyurtmalar" so'rovini yozib bo'lmaydi.

Go 1.21 `log/slog` ni keltirdi:

```go
package main

import (
	"log/slog"
	"os"
	"time"
)

func main() {
	log := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
		Level:     slog.LevelInfo,
		AddSource: true,
	}))
	slog.SetDefault(log)

	slog.Info("buyurtma yaratildi",
		"order_id", "ORD-7781",
		"customer", "Anvar Rasulov",
		"total_tiyin", 4500000,
		"davomiylik", 42*time.Millisecond,
	)

	slog.Warn("kuryer topilmadi", "hudud", "Chilonzor", "urinishlar", 3)
	slog.Error("to'lov rad etildi", "gateway", "payme", "kod", 402)
}
```

```json
{"time":"2026-08-15T14:30:00.123Z","level":"INFO","source":{"function":"main.main","file":"main.go","line":17},"msg":"buyurtma yaratildi","order_id":"ORD-7781","customer":"Anvar Rasulov","total_tiyin":4500000,"davomiylik":42000000}
{"time":"2026-08-15T14:30:00.124Z","level":"WARN","source":{...},"msg":"kuryer topilmadi","hudud":"Chilonzor","urinishlar":3}
{"time":"2026-08-15T14:30:00.124Z","level":"ERROR","source":{...},"msg":"to'lov rad etildi","gateway":"payme","kod":402}
```

Endi log'lar so'ralishi mumkin: `level:ERROR AND gateway:payme`.

### `With` — kontekstli logger

```go
func (s *Server) orderYarat(w http.ResponseWriter, r *http.Request) {
	// Bir marta kontekst qo'shamiz — barcha keyingi log'larda bo'ladi
	log := s.log.With(
		"request_id", r.Context().Value(requestIDKey),
		"metod", r.Method,
		"yol", r.URL.Path,
	)

	log.Info("so'rov boshlandi")

	o, err := s.svc.Yarat(r.Context(), ...)
	if err != nil {
		log.Error("yaratishda xato", "err", err)
		return
	}

	log.Info("buyurtma yaratildi", "order_id", o.ID)
}
```

`With` yangi logger qaytaradi, unda argumentlar oldindan formatlangan holda saqlanadi — bu har chaqiruvda ularni qayta formatlashdan tezroq.

### Tipli atributlar — tezroq va xavfsizroq

```go
slog.Info("buyurtma",
	slog.String("id", o.ID),
	slog.Int64("total", o.Total),
	slog.Duration("davomiylik", d),
	slog.Time("yaratildi", o.CreatedAt),
	slog.Bool("shoshilinch", o.Urgent),
	slog.Group("kuryer",
		slog.String("id", k.ID),
		slog.Float64("reyting", k.Rating),
	),
)
```

Kalit-qiymat juftliklari (`"id", o.ID`) qulayroq, lekin ular `any` orqali ketadi va allokatsiya qiladi. Issiq yo'lda tipli atributlar tezroq. Bundan tashqari, juftlik toq sonda qolib ketsa (`"id"` yozib qiymatni unutsangiz) — `slog` buni runtime'da aniqlaydi, kompilyator esa yo'q.

### `LogValuer` — maxfiy ma'lumotni yashirish

```go
type Customer struct {
	ID       string
	FullName string
	Phone    string
	CardNum  string
}

func (c Customer) LogValue() slog.Value {
	return slog.GroupValue(
		slog.String("id", c.ID),
		slog.String("phone", niqob(c.Phone)),
		// FullName va CardNum umuman logga chiqmaydi
	)
}

func niqob(s string) string {
	if len(s) < 8 {
		return "***"
	}
	return s[:4] + "****" + s[len(s)-2:]
}
```

Endi `slog.Info("mijoz", "customer", c)` yozsangiz, karta raqami logga hech qachon tushmaydi. Bu GDPR va PCI-DSS talablari uchun zarur mexanizm.

> **⚠️ Amaliyotda**
>
> Log'ga maxfiy ma'lumot tushishi — eng ko'p uchraydigan xavfsizlik hodisalaridan biri, va u odatda tasodifan sodir bo'ladi:
>
> ```go
> slog.Debug("so'rov", "body", string(tanaBaytlari))   // ichida karta raqami bor
> slog.Info("foydalanuvchi", "user", u)                // u da parol xeshi bor
> slog.Error("xato", "err", err)                       // xato matnida connection string bor
> ```
>
> Uchinchisi ayniqsa yashirin: baza ulanish xatosi ko'pincha to'liq DSN'ni o'z ichiga oladi, parol bilan birga.
>
> Uchta himoya:
> 1. Barcha maxfiy ma'lumot bo'lgan tiplarga `LogValue()` yozing
> 2. Xatolarni logga yozishdan oldin tozalang (`redactDSN(err)`)
> 3. CI'da linter qo'ying: log chaqiruvlarida `password`, `token`, `secret`, `card` so'zlari bo'lsa ogohlantirsin

### 📝 O'zingizni sinang

**Test**

1. `log/slog` qaysi versiyada qo'shildi?
   A) 1.19
   B) 1.20
   C) 1.21
   D) 1.23

2. `logger.With(...)` nima qaytaradi?
   A) `nil`
   B) Oldindan formatlangan atributlarga ega yangi logger
   C) String
   D) Handler

3. Tipli atributlar (`slog.String`) kalit-qiymat juftliklaridan nimasi bilan afzal?
   A) Qisqaroq
   B) Tezroq — `any` orqali allokatsiya bo'lmaydi
   C) Faqat JSON handler'da ishlaydi
   D) Farqi yo'q

4. `LogValuer` interfeysi nima uchun kerak?
   A) Tezlik
   B) Tipning logga qanday chiqishini boshqarish — maxfiy maydonlarni yashirish
   C) Formatlash
   D) Xato ishlash

5. Xatoni logga yozishda qanday xavf bor?
   A) Sekinlashadi
   B) Xato matnida maxfiy ma'lumot (masalan DSN paroli) bo'lishi mumkin
   C) Panic
   D) Xavf yo'q

**Amaliy topshiriq**

1. TezYetkaz'da barcha `fmt.Println` va `log.Printf` chaqiruvlarini `slog` ga ko'chiring. `Customer` va `Courier` tiplariga `LogValue()` yozib, telefon raqamlarini niqoblang. Development uchun `TextHandler`, production uchun `JSONHandler` tanlanadigan qiling.
2. `slog` ning ikki uslubini benchmark qiling: kalit-qiymat juftliklari va tipli atributlar. `-benchmem` bilan allokatsiya farqini ko'rsating. Natijani `docs/slog-bench.md` da yozing.

**Mulohaza savollari**

1. Strukturalangan logging matnli loggingdan sezilarli tezroq emas, lekin uni hamma tavsiya qiladi. Asosiy foyda nimada?
2. `slog` standart kutubxonaga kirgunicha `zap`, `zerolog`, `logrus` mavjud edi. Nima uchun standart kutubxonaga qo'shish muhim edi va bu ekotizimga qanday ta'sir qildi?
3. Log darajalari (DEBUG/INFO/WARN/ERROR) qanday tanlanadi? Production'da DEBUG yoqish qanday xatarlarni tug'diradi?

---

## 8.6 `database/sql` va boshqa foydali paketlar

```go
package main

import (
	"context"
	"database/sql"
	"errors"
	"time"

	_ "github.com/jackc/pgx/v5/stdlib"   // driver
)

func BazagaUlan(dsn string) (*sql.DB, error) {
	db, err := sql.Open("pgx", dsn)
	if err != nil {
		return nil, err
	}

	// Connection pool sozlash — MAJBURIY
	db.SetMaxOpenConns(25)
	db.SetMaxIdleConns(25)
	db.SetConnMaxLifetime(5 * time.Minute)
	db.SetConnMaxIdleTime(1 * time.Minute)

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	if err := db.PingContext(ctx); err != nil {
		db.Close()
		return nil, err
	}
	return db, nil
}
```

`sql.Open` **ulanmaydi** — u faqat pool obyektini yaratadi. Haqiqiy ulanish birinchi so'rovda bo'ladi. Shuning uchun `PingContext` bilan darhol tekshiring.

**Pool sozlamalari muhim.** `SetMaxOpenConns` siz Go cheksiz ulanish ochishga urinadi va PostgreSQL `max_connections` limitiga urilib, `too many clients` xatosini beradi. Amaliy qoida: `(yadrolar soni × 2) + disk soni`, yoki oddiy holatda 10–25.

`SetConnMaxLifetime` ham muhim: yuk balanslovchi orqasidagi bazalar bilan ishlaganda eski ulanishlar "o'lik" bo'lib qolishi mumkin.

### So'rovlar

```go
func (r *Repo) Ol(ctx context.Context, id string) (*Order, error) {
	const q = `SELECT id, customer_id, total_tiyin, status, created_at
	           FROM orders WHERE id = $1`

	var o Order
	err := r.db.QueryRowContext(ctx, q, id).Scan(
		&o.ID, &o.CustomerID, &o.Total, &o.Status, &o.CreatedAt,
	)
	if errors.Is(err, sql.ErrNoRows) {
		return nil, ErrTopilmadi
	}
	if err != nil {
		return nil, fmt.Errorf("orders.Ol(%s): %w", id, err)
	}
	return &o, nil
}

func (r *Repo) KuryerBoyicha(ctx context.Context, courierID string) ([]Order, error) {
	const q = `SELECT id, customer_id, total_tiyin, status
	           FROM orders WHERE courier_id = $1 ORDER BY created_at DESC LIMIT 100`

	rows, err := r.db.QueryContext(ctx, q, courierID)
	if err != nil {
		return nil, fmt.Errorf("orders.KuryerBoyicha: %w", err)
	}
	defer rows.Close()          // MAJBURIY

	natija := make([]Order, 0, 100)
	for rows.Next() {
		var o Order
		if err := rows.Scan(&o.ID, &o.CustomerID, &o.Total, &o.Status); err != nil {
			return nil, err
		}
		natija = append(natija, o)
	}
	return natija, rows.Err()   // MAJBURIY — sikl ichidagi xatolarni ushlaydi
}
```

Ikkita majburiy narsa: `defer rows.Close()` (ulanish pool'ga qaytishi uchun) va `rows.Err()` (iteratsiya paytidagi xatolarni tekshirish uchun). Ikkalasini ham unutish oson va ikkalasi ham jimgina buziladi.

### Transaksiya

```go
func (r *Repo) BuyurtmaYaratVaTolov(ctx context.Context, o Order, txID string) error {
	tx, err := r.db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelReadCommitted})
	if err != nil {
		return err
	}
	defer tx.Rollback()         // xatolik bo'lsa qaytaradi; Commit dan keyin no-op

	if _, err := tx.ExecContext(ctx,
		`INSERT INTO orders (id, customer_id, total_tiyin, status) VALUES ($1,$2,$3,$4)`,
		o.ID, o.CustomerID, o.Total, "yangi"); err != nil {
		return fmt.Errorf("buyurtma qo'shishda: %w", err)
	}

	if _, err := tx.ExecContext(ctx,
		`INSERT INTO payments (order_id, tx_id, amount_tiyin) VALUES ($1,$2,$3)`,
		o.ID, txID, o.Total); err != nil {
		return fmt.Errorf("to'lov qo'shishda: %w", err)
	}

	return tx.Commit()
}
```

`defer tx.Rollback()` — muhim idioma. `Commit` muvaffaqiyatli bo'lsa, keyingi `Rollback` hech narsa qilmaydi (`sql.ErrTxDone` qaytaradi, e'tiborsiz qoldiramiz). Xatolik yoki panic bo'lsa — transaksiya qaytariladi.

### `//go:embed` — fayllarni binarga qo'shish

> *Go 1.16+ talab qiladi*

```go
package main

import (
	"embed"
	"html/template"
	"net/http"
)

//go:embed migrations/*.sql
var migrations embed.FS

//go:embed templates/*.html
var templates embed.FS

//go:embed static
var static embed.FS

//go:embed VERSION
var version string

func main() {
	tmpl := template.Must(template.ParseFS(templates, "templates/*.html"))

	mux := http.NewServeMux()
	mux.Handle("GET /static/", http.FileServerFS(static))   // Go 1.22+
	// ...
}
```

Butun xizmat — bitta binar fayl. Migratsiyalar, shablonlar, statik fayllar ichida. Deploy = bitta faylni ko'chirish. Bu Go'ning eng qulay imkoniyatlaridan biri.

### `os.Root` — Go 1.24 dagi xavfsizlik yangiligi

> *Go 1.24+ talab qiladi*

Foydalanuvchi yuklagan fayllar bilan ishlaganda klassik zaiflik bor — **path traversal**:

```go
// XAVFLI
yol := filepath.Join("/uploads", r.PathValue("fayl"))
data, _ := os.ReadFile(yol)
// fayl = "../../etc/passwd" bo'lsa?
```

`filepath.Join` `..` ni tozalaydi, lekin simvolik havolalar (symlink) orqali chetlab o'tish mumkin. To'liq himoya yozish qiyin.

Go 1.24 `os.Root` ni qo'shdi:

```go
package main

import (
	"fmt"
	"os"
)

func main() {
	root, err := os.OpenRoot("/uploads")
	if err != nil {
		panic(err)
	}
	defer root.Close()

	// Bu ishlaydi
	f, err := root.Open("mijoz-123/chek.pdf")
	if err == nil {
		f.Close()
		fmt.Println("fayl ochildi")
	}

	// Bu ISHLAMAYDI — root'dan tashqariga chiqib bo'lmaydi
	_, err = root.Open("../../etc/passwd")
	fmt.Println("chiqishga urinish:", err)
}
```

```
fayl ochildi
chiqishga urinish: openat ../../etc/passwd: path escapes from parent
```

`os.Root` OS darajasidagi mexanizmlardan (`openat2` Linux'da) foydalanadi va **symlink orqali ham** chiqib bo'lmaydi. Bu barcha qo'lda yozilgan tekshiruvlardan ishonchliroq.

Metodlar: `Open`, `Create`, `Mkdir`, `Remove`, `Stat`, `Lstat`, `OpenFile`, `Rename`, `ReadFile`, `WriteFile` (Go 1.25 da kengaytirildi).

Foydalanuvchi fayllari bilan ishlaydigan har bir xizmat buni ishlatishi kerak.

### 📝 O'zingizni sinang

**Test**

1. `sql.Open` nima qiladi?
   A) Bazaga ulanadi
   B) Faqat pool obyektini yaratadi — ulanish birinchi so'rovda
   C) Bazani yaratadi
   D) Migratsiyalarni ishga tushiradi

2. `rows.Err()` ni tekshirmasangiz nima bo'ladi?
   A) Hech narsa
   B) Iteratsiya paytidagi xatolar sezilmay qoladi
   C) Panic
   D) Ulanish sizadi

3. `defer tx.Rollback()` `Commit` dan keyin nima qiladi?
   A) Transaksiyani qaytaradi
   B) Hech narsa (`sql.ErrTxDone` qaytaradi)
   C) Panic
   D) Yangi transaksiya ochadi

4. `//go:embed` nima qiladi?
   A) Kod generatsiya qiladi
   B) Fayllarni binarga qo'shadi
   C) Import optimallashtiradi
   D) Testni o'tkazadi

5. `os.Root` (Go 1.24) qanday hujumdan himoyalaydi?
   A) SQL injection
   B) Path traversal (symlink orqali ham)
   C) XSS
   D) CSRF

**Amaliy topshiriq**

1. TezYetkaz'ni PostgreSQL bilan bog'lang (yoki SQLite bilan, agar Postgres yo'q bo'lsa): repository qatlami, connection pool sozlamalari, context bilan barcha so'rovlar, va bitta transaksiyali operatsiya (buyurtma + to'lov). Migratsiyalarni `//go:embed` bilan binarga qo'shing.
2. Fayl yuklash endpoint'ini `os.Root` bilan yozing. Keyin `os.Root` siz versiyani yozib, path traversal hujumini simulyatsiya qiling (symlink orqali ham). Ikkala natijani `docs/path-traversal.md` da hujjatlashtiring.

**Mulohaza savollari**

1. `database/sql` juda past darajali — hech qanday ORM yo'q. Bu Go falsafasiga mos, lekin ko'p boilerplate keltiradi. Bu savdo qanday oqlanadi va `sqlc`/`sqlx` kabi vositalar uni qanday hal qiladi?
2. `//go:embed` bitta binar deployni mumkin qiladi. Bu qanday holatlarda kamchilik bo'ladi (masalan, shablonni qayta deploysiz o'zgartirish kerak bo'lsa)?
3. `os.Root` faqat 2025-yilda qo'shildi, garchi path traversal 1990-yillardan beri ma'lum zaiflik. Nima uchun bunchalik kech va bu vaqt ichida qanday yechimlar ishlatilgan?

---

## Xulosa

- Production HTTP serveri **majburiy ravishda** timeout'larga ega bo'lishi kerak: `ReadHeaderTimeout` (Slowloris'ga qarshi), `ReadTimeout`, `WriteTimeout`, `IdleTimeout`. `http.ListenAndServe(addr, mux)` — timeout'siz va xavfli.
- `http.MaxBytesReader` bilan so'rov tanasini cheklang, `DisallowUnknownFields()` bilan API kontraktini qat'iy qiling.
- Middleware — `http.Handler` ni oladigan va qaytaradigan funksiya. Request ID, log, recover — minimal to'plam. `ResponseWriter` ni o'raganda qo'shimcha interfeyslar yo'qolishini yodda tuting.
- **Graceful shutdown** (`signal.NotifyContext` + `srv.Shutdown`) Kubernetes'da majburiy — aks holda deploy paytida joriy so'rovlar uziladi.
- **`context.Context`** — bekor qilish, timeout va so'rov metama'lumotlari uchun. Doim birinchi parametr, hech qachon struct maydonida emas, `cancel` doim `defer` bilan chaqiriladi.
- Context'ni **butun zanjir bo'ylab** uzating: handler → service → repo → baza → HTTP klient. Bu kaskadli nosozlikning oldini oladi.
- Fon vazifasiga `r.Context()` uzatmang — handler qaytganda u bekor bo'ladi. **Go 1.21 dagi `context.WithoutCancel`** buni to'g'ri hal qiladi.
- HTTP klientda `Timeout` va `MaxIdleConnsPerHost` (standart atigi 2!) ni sozlang. `resp.Body` ni doim yoping **va oxirigacha o'qing** — aks holda keep-alive ulanishi qayta ishlatilmaydi.
- Retry'da eksponensial backoff **plus jitter** ishlating. **Go 1.22 dagi `math/rand/v2`** global holatsiz, tezroq va toza API beradi.
- JSON teglarida `omitempty` struct'lar bilan ishlamaydi — **Go 1.24 dagi `omitzero`** buni tuzatadi. Katta hajmlarda `Encoder`/`Decoder` ishlating. **Go 1.25 dagi `encoding/json/v2`** eksperimenti sezilarli tezlik va aniqroq semantika va'da qiladi.
- **Go 1.21 dagi `log/slog`** strukturalangan logging beradi. `With` bilan kontekst qo'shing, `LogValuer` bilan maxfiy maydonlarni yashiring.
- `database/sql` da pool'ni sozlang (`SetMaxOpenConns`), `defer rows.Close()` va `rows.Err()` ni unutmang, `defer tx.Rollback()` idiomasini ishlating.
- **`//go:embed`** (Go 1.16) bitta binarda hamma narsani beradi. **`os.Root`** (Go 1.24) path traversal hujumidan symlink darajasida himoyalaydi.

---

## 🏁 Modul yakuniy sinovi

**Test**

1. Slowloris hujumidan qaysi timeout himoyalaydi?
   A) `WriteTimeout`
   B) `ReadHeaderTimeout`
   C) `IdleTimeout`
   D) `Client.Timeout`

2. Handler qaytganda `r.Context()` bilan nima bo'ladi?
   A) Saqlanadi
   B) Bekor qilinadi
   C) Yangi context yaratiladi
   D) Hech narsa

3. `context.WithValue` nima uchun ishlatilishi kerak?
   A) Biznes mantiqi parametrlari uchun
   B) So'rov doirasidagi metama'lumot (request ID, trace ID) uchun
   C) Konfiguratsiya uchun
   D) Baza ulanishi uchun

4. `MaxIdleConnsPerHost` ni oshirmasangiz nima bo'ladi?
   A) Xotira sizadi
   B) Faqat 2 ulanish qayta ishlatiladi, qolganlari har safar yangi handshake qiladi
   C) Panic
   D) Hech narsa

5. `resp.Body` ni yopib, lekin o'qimasangiz nima bo'ladi?
   A) Xotira sizadi
   B) Keep-alive ulanishi qayta ishlatilmaydi
   C) Panic
   D) Ma'lumot yo'qoladi

6. `omitzero` (Go 1.24) `omitempty` dan nimasi bilan farq qiladi?
   A) Tezroq
   B) Zero value'ni (yoki `IsZero()` ni) tekshiradi — struct'lar bilan ishlaydi
   C) Faqat pointer'lar uchun
   D) Faqat sonlar uchun

7. `slog.LogValuer` nima uchun kerak?
   A) Formatlash
   B) Tipning logga qanday chiqishini boshqarish — maxfiy maydonlarni yashirish
   C) Tezlik
   D) Xato ishlash

8. `sql.Open` bazaga ulanadimi?
   A) Ha
   B) Yo'q — faqat pool yaratadi, ulanish birinchi so'rovda
   C) Faqat `Ping` bilan
   D) Faqat transaksiyada

9. `defer tx.Rollback()` `Commit` muvaffaqiyatli bo'lsa nima qiladi?
   A) Transaksiyani qaytaradi
   B) Hech narsa — `sql.ErrTxDone` qaytaradi
   C) Panic
   D) Ikkinchi commit qiladi

10. `os.Root` (Go 1.24) nimadan himoyalaydi?
    A) SQL injection
    B) Path traversal, symlink orqali ham
    C) DoS
    D) XSS

**Mini-loyiha**

TezYetkaz'ni **to'liq production-ready HTTP xizmatga** aylantiring.

1. **Server (`server.go`):**
   - Barcha timeout'lar sozlangan `http.Server`
   - Go 1.22 routing bilan kamida 10 ta endpoint (CRUD buyurtmalar, kuryerlar, do'konlar, to'lov, statistika)
   - Middleware zanjiri: request ID → recover → log → metrics → rate limit
   - Graceful shutdown, `signal.NotifyContext` bilan
   - `//go:embed` bilan migratsiyalar va OpenAPI spetsifikatsiyasi binarda

2. **Context (`service.go`, `repo.go`):**
   - Context butun zanjir bo'ylab: handler → service → repo → DB → tashqi API
   - Har bosqichda mos timeout
   - Fon vazifalari (SMS, hisobot) `context.WithoutCancel` bilan
   - Tipli context kalitlari va yordamchi funksiyalar

3. **Tashqi integratsiya (`gateway.go`):**
   - To'g'ri sozlangan `http.Client` (timeout, pool)
   - `RetryBilan` — eksponensial backoff + jitter, `math/rand/v2` bilan
   - Circuit breaker: ketma-ket 5 xatodan keyin 30 soniya so'rov yubormasin
   - `resp.Body` doim yopiladi va oxirigacha o'qiladi

4. **Logging (`logging.go`):**
   - `slog` bilan JSON handler (production) va Text handler (development)
   - Har so'rovda request ID, metod, yo'l, status, davomiylik
   - `Customer`, `Courier`, `Payment` tiplarida `LogValue()` — telefon va karta niqoblangan
   - Xato logiga DSN yoki token tushmasligini tekshiring

5. **Ma'lumotlar bazasi (`db.go`):**
   - Pool sozlamalari asoslangan holda
   - Barcha so'rovlar `Context` variantida
   - `rows.Close()` va `rows.Err()` hamma joyda
   - Kamida bitta transaksiyali operatsiya

6. **Fayl yuklash (`upload.go`):**
   - `os.Root` bilan xavfsiz saqlash
   - `http.MaxBytesReader` bilan hajm chegarasi
   - Fayl turi tekshiruvi (kengaytmaga emas, mazmunga qarab)

7. **Hujjatlashtirish (`docs/api.md`):**
   - Har bir endpoint: metod, yo'l, so'rov, javob, mumkin bo'lgan xatolar
   - Timeout va retry siyosati
   - Rate limit qoidalari

Tekshirish: `go vet ./...` toza, `go test -race ./...` o'tadi, `curl` bilan barcha endpoint'lar sinaladi, `SIGTERM` yuborilganda joriy so'rov tugatiladi, va ataylab sekinlashtirilgan tashqi xizmat butun xizmatni yiqitmasligi isbotlanadi.
