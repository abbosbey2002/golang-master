# Modul 9 — Testing, loyiha tuzilishi va production

Bir jamoada test qamrovi 87% edi. Har payshanba CI yashil, har juma deploy. Sifat bo'yicha hisobotlarda hammasi ajoyib ko'rinardi.

Keyin bir kuni chegirma kuponi mantig'i buzildi: 30% chegirma o'rniga 300% berilardi, ya'ni mijoz buyurtma bergani uchun pul olardi. Uch soat ichida 2 800 buyurtma shu tarzda o'tdi.

Testlar bor edi. Ular shunday ko'rinardi:

```go
func TestChegirmaHisobla(t *testing.T) {
	n := ChegirmaHisobla(100000, 30)
	if n != 30000 {
		t.Error("noto'g'ri")
	}
}
```

Bitta holat. Baxtli yo'l. Qamrov ko'rsatkichi funksiya "test qilingan" deb ko'rsatardi. Lekin manfiy foiz, 100 dan katta foiz, nol summa, `int64` to'lib ketishi — hech biri tekshirilmagan.

**Qamrov foizi sifat ko'rsatkichi emas.** U faqat "kod ishga tushdi" deydi, "kod to'g'ri" demaydi.

Bu modul haqiqatan foydali testlar yozish, loyihani tuzish, va xizmatni production'ga chiqarish haqida.

---

## 9.1 Test asoslari va table-driven testlar

Go'da testing standart kutubxonada va hech qanday framework kerak emas.

```go
// pricing.go bilan bir papkada: pricing_test.go
package pricing

import "testing"

func TestChegirmaHisobla(t *testing.T) {
	got := ChegirmaHisobla(100000, 30)
	want := int64(30000)
	if got != want {
		t.Errorf("ChegirmaHisobla(100000, 30) = %d; kutilgan %d", got, want)
	}
}
```

```bash
go test ./...
go test -v ./...              # batafsil
go test -run TestChegirma ./... # faqat mos keladiganini
```

Qoidalar: fayl `_test.go` bilan tugaydi, funksiya `Test` bilan boshlanadi va `*testing.T` qabul qiladi.

`t.Error` testni belgilaydi lekin davom etadi; `t.Fatal` darhol to'xtatadi. Odatda `Error` afzal — bir ishga tushirishda ko'proq ma'lumot olasiz.

### Table-driven — Go'ning asosiy test uslubi

```go
package pricing

import (
	"errors"
	"testing"
)

func TestChegirmaHisobla(t *testing.T) {
	tests := []struct {
		nom     string
		summa   int64
		foiz    int
		want    int64
		wantErr error
	}{
		{"oddiy 30%", 100000, 30, 30000, nil},
		{"nol foiz", 100000, 0, 0, nil},
		{"to'liq 100%", 100000, 100, 100000, nil},
		{"nol summa", 0, 30, 0, nil},
		{"yaxlitlash pastga", 333, 10, 33, nil},
		{"manfiy foiz", 100000, -5, 0, ErrNotogriFoiz},
		{"100 dan katta", 100000, 150, 0, ErrNotogriFoiz},
		{"manfiy summa", -100, 30, 0, ErrNotogriSumma},
		{"maksimal summa", 9_223_372_036_854_775_807, 50, 4_611_686_018_427_387_903, nil},
	}

	for _, tt := range tests {
		t.Run(tt.nom, func(t *testing.T) {
			got, err := ChegirmaHisobla(tt.summa, tt.foiz)

			if !errors.Is(err, tt.wantErr) {
				t.Fatalf("xato = %v; kutilgan %v", err, tt.wantErr)
			}
			if got != tt.want {
				t.Errorf("natija = %d; kutilgan %d", got, tt.want)
			}
		})
	}
}
```

```bash
go test -v -run TestChegirmaHisobla
```

```
=== RUN   TestChegirmaHisobla
=== RUN   TestChegirmaHisobla/oddiy_30%
=== RUN   TestChegirmaHisobla/nol_foiz
=== RUN   TestChegirmaHisobla/to'liq_100%
=== RUN   TestChegirmaHisobla/nol_summa
=== RUN   TestChegirmaHisobla/yaxlitlash_pastga
=== RUN   TestChegirmaHisobla/manfiy_foiz
=== RUN   TestChegirmaHisobla/100_dan_katta
=== RUN   TestChegirmaHisobla/manfiy_summa
=== RUN   TestChegirmaHisobla/maksimal_summa
--- PASS: TestChegirmaHisobla (0.00s)
    --- PASS: TestChegirmaHisobla/oddiy_30% (0.00s)
    ...
PASS
```

Table-driven testning afzalliklari aniq: yangi holat qo'shish — bitta qator; har bir holat alohida nom bilan ko'rinadi; `-run TestChegirmaHisobla/manfiy_foiz` bilan bittasini ishga tushirish mumkin.

> **🔧 Kapot ostida**
>
> `go test` sehr emas — u kod generatsiya qiladi.
>
> Buyruq berilganda `go` vositasi paketni skanerlaydi, `_test.go` fayllaridagi `Test*`, `Benchmark*`, `Fuzz*`, `Example*` funksiyalarini topadi, va vaqtinchalik `_testmain.go` faylini yasaydi. Uning ichida oddiy `main` funksiyasi bor:
>
> ```go
> func main() {
>     m := testing.MainStart(deps, tests, benchmarks, fuzzTargets, examples)
>     os.Exit(m.Run())
> }
> ```
>
> Keyin bu fayl sizning paketingiz bilan birga alohida **binar** ga kompilyatsiya qilinadi va ishga tushiriladi. Ya'ni har bir paketning testi — bu mustaqil dastur. Shuning uchun `TestMain` ishlaydi, shuning uchun testlar paketlar orasida izolyatsiyalangan, va shuning uchun `go test ./...` paketlarni **parallel** ishga tushira oladi (`-p` bayrog'i bilan boshqariladi).
>
> Binarni saqlab qolish mumkin: `go test -c -o test.bin ./internal/order`. Keyin uni `dlv` bilan debug qilish yoki boshqa mashinada ishga tushirish mumkin.
>
> **Qamrov (coverage) qanday o'lchanadi?** `-cover` berilganda kompilyator manba kodini **instrumentatsiya** qiladi: har bir bazaviy blok (basic block — shartsiz ketma-ket bajariladigan qatorlar guruhi) boshiga hisoblagichni oshiradigan qator qo'shiladi.
>
> ```go
> // Sizning kodingiz
> if x > 0 { return "musbat" }
>
> // Instrumentatsiyadan keyin (soddalashtirilgan)
> GoCover.Count[7] = 1
> if x > 0 { GoCover.Count[8] = 1; return "musbat" }
> ```
>
> Test tugagach hisoblagichlar `coverage.out` ga yoziladi. Aynan shu sababli **qamrov "qator ishga tushdimi" ni o'lchaydi, "natija to'g'rimi" ni emas** — hisoblagich bloknig bajarilganini biladi, lekin `t.Errorf` chaqirilgan-chaqirilmaganini bilmaydi. Modul boshidagi bug'da chegirma funksiyasi 100% qamrovda edi.
>
> Instrumentatsiya kodni ~10-20% sekinlashtiradi, shuning uchun `-race` bilan birga `-cover` ishlatilganda testlar sezilarli sekin ketadi.

**Qaysi holatlarni yozish kerak?** Bu savolga javob "chegara qiymatlari" ro'yxati:

- Nol, bo'sh, `nil`
- Bitta element
- Maksimal va minimal qiymat (to'lib ketish!)
- Manfiy qiymatlar
- Chegaraning aynan ustida va bir qadam narisida (99, 100, 101)
- Noto'g'ri kirish
- Unicode (kirill, emoji) — string bilan ishlasangiz

Modul boshidagi bug aynan "100 dan katta foiz" holati tekshirilmagani uchun chiqqan edi.

### Parallel testlar

```go
func TestParallel(t *testing.T) {
	tests := []struct{ nom string; ... }{ ... }

	for _, tt := range tests {
		t.Run(tt.nom, func(t *testing.T) {
			t.Parallel()          // bu subtest boshqalar bilan parallel ketadi
			// ...
		})
	}
}
```

> *Go 1.22 dan sikl o'zgaruvchisi to'g'ri ishlaydi. Undan oldin `tt := tt` yozish shart edi.*

`t.Parallel()` testlarni tezlashtiradi, lekin ular bir-biriga xalaqit bermasligi kerak: umumiy global holat, bir xil fayl, bir xil port — bularning hammasi muammo.

### 📝 O'zingizni sinang

**Test**

1. Test fayli qanday nomlanishi kerak?
   A) `test_pricing.go`
   B) `pricing_test.go`
   C) `pricing.test.go`
   D) `Test.go`

2. `t.Error` va `t.Fatal` farqi nima?
   A) `Fatal` testni darhol to'xtatadi
   B) `Error` panic qiladi
   C) Farqi yo'q
   D) `Fatal` faqat subtestlarda ishlaydi

3. Table-driven testning asosiy afzalligi nima?
   A) Tezroq ishlaydi
   B) Yangi holat qo'shish oson va har biri alohida nom bilan ko'rinadi
   C) Kamroq xotira
   D) Coverage'ni oshiradi

4. `t.Run` nima qiladi?
   A) Testni qayta ishga tushiradi
   B) Nomlangan subtest yaratadi
   C) Parallel ishga tushiradi
   D) Benchmark qiladi

5. Test qamrovi 90% nimani kafolatlaydi?
   A) Kod to'g'ri
   B) Kodning 90% i ishga tushirilgan — to'g'riligini kafolatlamaydi
   C) Bug yo'q
   D) Production'ga tayyor

**Amaliy topshiriq**

1. TezYetkaz'ning `Order.Hisobla` metodiga to'liq table-driven test yozing: kamida 15 ta holat, jumladan barcha chegara qiymatlari, `int64` to'lib ketishi, bo'sh buyurtma, noto'g'ri foiz. Har bir holat uchun izoh yozing — nima uchun bu holat muhim.
2. `StatusOzgartir` metodining status mashinasiga test yozing: barcha qonuniy o'tishlar va barcha noqonuniylari. Matritsa ko'rinishida (har statusdan har statusga) generatsiya qiling.

**Mulohaza savollari**

1. Qamrov foizi keng ishlatiladigan ko'rsatkich, lekin sifat kafolati emas. Uni qanday to'g'ri ishlatish kerak? Qaysi qo'shimcha ko'rsatkichlar foydali?
2. Table-driven testlar chiroyli, lekin murakkab holatda jadval o'zi o'qib bo'lmaydigan bo'lib qoladi. Bu chegarani qanday aniqlaysiz?
3. `t.Parallel()` testlarni tezlashtiradi, lekin flaky testlar xavfini oshiradi. Bu savdo qachon oqlanadi?

---

## 9.2 Test yordamchilari

`testing` paketida hayotni osonlashtiradigan bir necha vosita bor.

```go
package store

import (
	"os"
	"path/filepath"
	"testing"
)

// t.Helper() — xato bu funksiyada emas, chaqiruvchida ko'rsatiladi
func tekshirTeng(t *testing.T, got, want int64) {
	t.Helper()
	if got != want {
		t.Errorf("got = %d; want = %d", got, want)
	}
}

func TestFaylBilan(t *testing.T) {
	// t.TempDir() — test tugagach avtomatik o'chiriladi
	dir := t.TempDir()
	yol := filepath.Join(dir, "buyurtmalar.json")

	if err := os.WriteFile(yol, []byte(`{"id":"ORD-1"}`), 0o600); err != nil {
		t.Fatal(err)
	}

	// t.Cleanup() — defer kabi, lekin subtest va helper'larda ham ishlaydi
	t.Cleanup(func() {
		t.Log("tozalash bajarildi")
	})

	// t.Setenv() — test tugagach eski qiymat qaytariladi
	t.Setenv("TEZYETKAZ_ENV", "test")

	tekshirTeng(t, 100, 100)
}
```

`t.Helper()` muhim: usiz xato xabari `tekshirTeng` funksiyasining qatorini ko'rsatadi, va siz qaysi test holati yiqilganini bilmaysiz.

`t.TempDir()` har bir test uchun alohida papka yaratadi va test tugagach o'chiradi — parallel testlar bir-biriga xalaqit bermaydi.

> *Go 1.24+ da `t.Chdir` qo'shildi — joriy papkani xavfsiz o'zgartirish. Undan oldin `os.Chdir` global holatni buzardi va parallel testlarni sindirardi.*

### `TestMain` — global tayyorlash

```go
func TestMain(m *testing.M) {
	// Barcha testlardan oldin
	if err := tayyorlash(); err != nil {
		fmt.Fprintln(os.Stderr, "tayyorlash muvaffaqiyatsiz:", err)
		os.Exit(1)
	}

	kod := m.Run()

	// Barcha testlardan keyin
	tozalash()

	os.Exit(kod)
}
```

Bu docker konteynerini ko'tarish, bazani tayyorlash, migratsiyalarni ishga tushirish uchun ishlatiladi.

### `t.Attr` va `t.Output` — Go 1.25

> *Go 1.25+ talab qiladi*

```go
func TestBuyurtma(t *testing.T) {
	t.Attr("component", "pricing")
	t.Attr("owner", "backend-team")
	t.Attr("jira", "TZ-1421")

	// ...
}
```

`t.Attr` testga strukturalangan metama'lumot qo'shadi. U `go test -json` chiqishida ko'rinadi va CI vositalari uni o'qishi mumkin — masalan, yiqilgan testni avtomatik to'g'ri jamoaga yo'naltirish.

`t.Output()` esa `io.Writer` qaytaradi — testning log oqimiga to'g'ridan-to'g'ri yozish uchun. Bu logger'ni testga ulash uchun qulay:

```go
func TestServis(t *testing.T) {
	log := slog.New(slog.NewTextHandler(t.Output(), nil))
	svc := NewService(log)
	// endi servis log'lari test chiqishida ko'rinadi
}
```

### 📝 O'zingizni sinang

**Test**

1. `t.Helper()` nima qiladi?
   A) Testni tezlashtiradi
   B) Xato xabarida chaqiruvchi qatori ko'rsatiladi
   C) Yordamchi funksiya yaratadi
   D) Testni o'tkazib yuboradi

2. `t.TempDir()` ning afzalligi nima?
   A) Tezroq
   B) Har test uchun alohida papka, test tugagach avtomatik o'chiriladi
   C) Xotirada ishlaydi
   D) Parallel ishlaydi

3. `TestMain` nima uchun kerak?
   A) `main` funksiyani test qilish
   B) Barcha testlardan oldin/keyin global tayyorlash va tozalash
   C) Testlarni parallel ishga tushirish
   D) Benchmark qilish

4. `t.Setenv` `os.Setenv` dan nimasi bilan afzal?
   A) Tezroq
   B) Test tugagach eski qiymat avtomatik qaytariladi
   C) Xavfsizroq
   D) Parallel ishlaydi

5. `t.Attr` (Go 1.25) nima uchun kerak?
   A) Test atributlarini o'zgartirish
   B) Testga strukturalangan metama'lumot qo'shish — CI vositalari o'qishi uchun
   C) Testni belgilash
   D) Coverage'ni oshirish

**Amaliy topshiriq**

1. TezYetkaz testlariga yordamchilar yozing: `tekshirBuyurtma(t, got, want Order)`, `testStore(t) *OrderStore` (`t.Cleanup` bilan tozalanadigan), `testServer(t) *httptest.Server`. Barchasida `t.Helper()` ishlating va xato xabarlarining to'g'ri qatorni ko'rsatishini isbotlang.
2. `TestMain` yozing: u test bazasini tayyorlasin, migratsiyalarni ishga tushirsin, barcha testlardan keyin tozalasin. Migratsiyalar `//go:embed` dan olinsin.

**Mulohaza savollari**

1. `t.Helper()` bo'lmasa nima yomon bo'ladi? Nima uchun bu avtomatik emas?
2. `TestMain` global holat yaratadi va parallel testlarga xalaqit berishi mumkin. Qanday holatda uni ishlatish kerak va qachon har test o'z tayyorlashini qilgani ma'qul?
3. Go 1.25 dagi `t.Attr` CI integratsiyasi uchun. Bu testing paketining rolini kengaytiradimi? Bunday metama'lumot testning o'zida bo'lishi kerakmi yoki alohida konfiguratsiyada?

---

## 9.3 Interfeys, mock va `httptest`

Testlanadigan kod yozishning kaliti — **bog'liqliklarni interfeys orqali qabul qilish**.

```go
// XATO: bog'liqlik ichkariga qotirilgan
type Service struct{}

func (s *Service) Yarat(o Order) error {
	db, _ := sql.Open("postgres", os.Getenv("DB_URL"))   // test qilib bo'lmaydi
	// ...
}

// TO'G'RI: bog'liqlik tashqaridan beriladi
type OrderRepo interface {
	Saqla(ctx context.Context, o Order) error
	Ol(ctx context.Context, id string) (Order, error)
}

type Notifier interface {
	Yubor(ctx context.Context, telefon, xabar string) error
}

type Service struct {
	repo     OrderRepo
	notifier Notifier
	log      *slog.Logger
}

func NewService(repo OrderRepo, n Notifier, log *slog.Logger) *Service {
	return &Service{repo: repo, notifier: n, log: log}
}
```

Endi testda soxta implementatsiya beriladi:

```go
package service

import (
	"context"
	"errors"
	"testing"
)

type fakeRepo struct {
	saqlangan []Order
	saqlaXato error
	olNatija  Order
	olXato    error
}

func (f *fakeRepo) Saqla(ctx context.Context, o Order) error {
	if f.saqlaXato != nil {
		return f.saqlaXato
	}
	f.saqlangan = append(f.saqlangan, o)
	return nil
}

func (f *fakeRepo) Ol(ctx context.Context, id string) (Order, error) {
	return f.olNatija, f.olXato
}

type fakeNotifier struct {
	yuborilgan []string
	xato       error
}

func (f *fakeNotifier) Yubor(ctx context.Context, telefon, xabar string) error {
	if f.xato != nil {
		return f.xato
	}
	f.yuborilgan = append(f.yuborilgan, telefon+": "+xabar)
	return nil
}

func TestYaratMuvaffaqiyatli(t *testing.T) {
	repo := &fakeRepo{}
	notif := &fakeNotifier{}
	svc := NewService(repo, notif, testLogger(t))

	o, err := svc.Yarat(context.Background(), "CUS-1", "MER-1", 4500000)
	if err != nil {
		t.Fatalf("kutilmagan xato: %v", err)
	}

	if len(repo.saqlangan) != 1 {
		t.Fatalf("saqlangan buyurtmalar soni = %d; kutilgan 1", len(repo.saqlangan))
	}
	if repo.saqlangan[0].Total != 4500000 {
		t.Errorf("summa = %d; kutilgan 4500000", repo.saqlangan[0].Total)
	}
	if len(notif.yuborilgan) != 1 {
		t.Errorf("xabar yuborilmadi")
	}
	_ = o
}

func TestYaratBazaXatosi(t *testing.T) {
	repo := &fakeRepo{saqlaXato: errors.New("baza ishlamayapti")}
	notif := &fakeNotifier{}
	svc := NewService(repo, notif, testLogger(t))

	_, err := svc.Yarat(context.Background(), "CUS-1", "MER-1", 4500000)
	if err == nil {
		t.Fatal("xato kutilgan edi")
	}
	if len(notif.yuborilgan) != 0 {
		t.Error("baza xato berganda xabar yuborilmasligi kerak")
	}
}
```

Ikkinchi test muhim: u **xato yo'lini** tekshiradi. Ko'p jamoalar faqat baxtli yo'lni test qiladi, lekin bug'lar aynan xato yo'llarida yashaydi.

### Qo'lda yozilgan fake mi, generatsiya qilingan mock mi?

Go jamoasida qo'lda yozilgan oddiy `fake` lar afzal ko'riladi: ular o'qishga oson, kompilyator ularni tekshiradi, va ular "haqiqiy" xatti-harakatga yaqin bo'lishi mumkin (masalan, `fakeRepo` haqiqatan map'da saqlaydi).

Katta interfeyslar uchun `go.uber.org/mock` (eski `golang/mock` ning davomchisi) ishlatiladi:

```bash
go get -tool go.uber.org/mock/mockgen        # Go 1.24+ uslubi
go tool mockgen -source=repo.go -destination=mocks/repo.go
```

### `httptest` — HTTP handler'larni test qilish

```go
package api

import (
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
)

func TestOrderOl(t *testing.T) {
	srv := &Server{store: testStore(t), log: testLogger(t)}
	h := srv.Routes()

	tests := []struct {
		nom       string
		yol       string
		wantKod   int
		wantIDdek string
	}{
		{"mavjud buyurtma", "/orders/ORD-1", http.StatusOK, "ORD-1"},
		{"mavjud emas", "/orders/ORD-999", http.StatusNotFound, ""},
		{"bo'sh id", "/orders/", http.StatusNotFound, ""},
	}

	for _, tt := range tests {
		t.Run(tt.nom, func(t *testing.T) {
			req := httptest.NewRequest(http.MethodGet, tt.yol, nil)
			rec := httptest.NewRecorder()

			h.ServeHTTP(rec, req)

			if rec.Code != tt.wantKod {
				t.Fatalf("status = %d; kutilgan %d, tana: %s", rec.Code, tt.wantKod, rec.Body)
			}
			if tt.wantIDdek != "" {
				var o Order
				if err := json.NewDecoder(rec.Body).Decode(&o); err != nil {
					t.Fatal(err)
				}
				if o.ID != tt.wantIDdek {
					t.Errorf("id = %s; kutilgan %s", o.ID, tt.wantIDdek)
				}
			}
		})
	}
}

func TestOrderYaratNotogriJSON(t *testing.T) {
	srv := &Server{store: testStore(t), log: testLogger(t)}
	h := srv.Routes()

	req := httptest.NewRequest(http.MethodPost, "/orders",
		strings.NewReader(`{"customer":"Anvar","notogri_maydon":1}`))
	req.Header.Set("Content-Type", "application/json")
	rec := httptest.NewRecorder()

	h.ServeHTTP(rec, req)

	if rec.Code != http.StatusBadRequest {
		t.Errorf("status = %d; kutilgan 400 (DisallowUnknownFields)", rec.Code)
	}
}
```

`httptest.NewRecorder` haqiqiy tarmoq ishlatmaydi — bu tez va deterministik.

Tashqi xizmatni soxtalashtirish uchun `httptest.NewServer`:

```go
func TestGatewaySekin(t *testing.T) {
	soxta := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		time.Sleep(3 * time.Second)     // sekin javob
		w.Write([]byte(`{"status":"ok"}`))
	}))
	defer soxta.Close()

	g := &Gateway{client: &http.Client{Timeout: 500 * time.Millisecond}, baseURL: soxta.URL}

	ctx := context.Background()
	_, err := g.TolovHolati(ctx, "tx-1")
	if err == nil {
		t.Fatal("timeout xatosi kutilgan edi")
	}
}
```

Bu Modul 8 dagi kaskadli nosozlik ssenariysining testi.

### 📝 O'zingizni sinang

**Test**

1. Kodni testlanadigan qilishning kaliti nima?
   A) Ko'p test yozish
   B) Bog'liqliklarni interfeys orqali tashqaridan qabul qilish
   C) Global o'zgaruvchilar
   D) Kam funksiya

2. `httptest.NewRecorder` nima qiladi?
   A) Haqiqiy server ko'taradi
   B) Javobni yozib oladigan soxta `ResponseWriter` beradi
   C) So'rovni yozib oladi
   D) Testni qayd qiladi

3. Nima uchun xato yo'llarini test qilish muhim?
   A) Coverage uchun
   B) Bug'lar aynan xato yo'llarida yashaydi
   C) Tezlik uchun
   D) Muhim emas

4. Go jamoasida qaysi yondashuv afzal ko'riladi?
   A) Generatsiya qilingan mock'lar
   B) Qo'lda yozilgan oddiy fake'lar
   C) Reflection asosidagi mock'lar
   D) Test qilmaslik

5. `httptest.NewServer` nima uchun kerak?
   A) Xizmatni ishga tushirish
   B) Tashqi xizmatni soxtalashtirish (sekin javob, xato, noto'g'ri format)
   C) Load test
   D) Benchmark

**Amaliy topshiriq**

1. TezYetkaz'ning barcha bog'liqliklarini interfeys qiling: `OrderRepo`, `PaymentGateway`, `Notifier`, `Clock` (vaqt uchun!). Har biriga qo'lda fake yozing. `Clock` interfeysi test'da vaqtni boshqarish imkonini bersin.
2. `httptest` bilan barcha endpoint'larni test qiling: har biri uchun muvaffaqiyat, topilmadi, noto'g'ri kirish, va ichki xato holatlari. Kamida 25 ta test holati bo'lsin.

**Mulohaza savollari**

1. "Har narsani interfeys qilish" haddan oshsa, kod o'qib bo'lmaydigan bo'ladi. Qaysi bog'liqliklarni interfeys qilish kerak, qaysilarini yo'q?
2. Vaqtni (`time.Now`) test qilish qiyin. `Clock` interfeysi bir yechim, `testing/synctest` (Modul 6) boshqasi. Qaysi biri qachon to'g'ri?
3. Mock'lar implementatsiyaga bog'lanadi va refaktoringni qiyinlashtiradi. Bu narxni qanday kamaytirish mumkin?

---

## 9.4 Fuzzing — kompilyator o'ylab topmaydigan holatlar

> *Go 1.18+ talab qiladi*

Table-driven testda siz o'ylab topgan holatlar bo'ladi. Fuzzing esa **siz o'ylamagan** holatlarni topadi.

```go
package parser

import (
	"testing"
	"unicode/utf8"
)

func FuzzTelefonTozala(f *testing.F) {
	// Urug' korpusi (seed corpus) — boshlang'ich namunalar
	f.Add("+998901234567")
	f.Add("998901234567")
	f.Add("90 123 45 67")
	f.Add("+998 (90) 123-45-67")
	f.Add("")
	f.Add("абв")

	f.Fuzz(func(t *testing.T, kirish string) {
		natija, err := TelefonTozala(kirish)

		// Invariantlar — HAR DOIM to'g'ri bo'lishi kerak bo'lgan xususiyatlar
		if err != nil {
			return   // xato — normal natija
		}
		if !utf8.ValidString(natija) {
			t.Errorf("yaroqsiz UTF-8 qaytdi: %q", natija)
		}
		if len(natija) != 13 {
			t.Errorf("uzunlik = %d; har doim 13 bo'lishi kerak: %q", len(natija), natija)
		}
		if natija[:4] != "+998" {
			t.Errorf("prefiks noto'g'ri: %q", natija)
		}
		// Idempotentlik: ikkinchi marta tozalash natijani o'zgartirmasin
		ikkinchi, err2 := TelefonTozala(natija)
		if err2 != nil || ikkinchi != natija {
			t.Errorf("idempotent emas: %q -> %q", natija, ikkinchi)
		}
	})
}
```

```bash
go test -fuzz=FuzzTelefonTozala -fuzztime=30s
```

```
fuzz: elapsed: 0s, gathering baseline coverage: 0/6 completed
fuzz: elapsed: 0s, gathering baseline coverage: 6/6 completed, now fuzzing with 8 workers
fuzz: elapsed: 3s, execs: 421833 (140611/sec), new interesting: 12 (total: 18)
fuzz: elapsed: 6s, execs: 891245 (156470/sec), new interesting: 3 (total: 21)
--- FAIL: FuzzTelefonTozala (6.42s)
    --- FAIL: FuzzTelefonTozala (0.00s)
        parser_test.go:28: yaroqsiz UTF-8 qaytdi: "+998\xf0\x9f\x98"

    Failing input written to testdata/fuzz/FuzzTelefonTozala/a3f8c2d1e9b4
    To re-run:
    go test -run=FuzzTelefonTozala/a3f8c2d1e9b4
FAIL
```

Fuzzer emoji bilan tugagan kirishda funksiya yaroqsiz UTF-8 qaytarishini topdi — siz buni hech qachon o'ylab topmasdingiz.

Muhimi: **topilgan holat avtomatik `testdata/fuzz/` ga saqlanadi** va oddiy `go test` da doim ishga tushiriladi. Ya'ni bir marta topilgan bug qaytib kelmaydi.

> **🔧 Kapot ostida**
>
> Fuzzer tasodifiy bayt yubormaydi — bu samarasiz bo'lardi. U **coverage-guided mutation** ishlatadi.
>
> Ish tartibi shunday:
>
> 1. Dastlab `f.Add` bilan berilgan urug'lar va `testdata/fuzz/` dagi saqlangan holatlar ishga tushiriladi. Har biri uchun **qaysi kod bloklari bajarilgani** yozib olinadi (xuddi `-cover` kabi instrumentatsiya orqali, lekin yengilroq: 8-bitli hisoblagichlar).
>
> 2. Keyin fuzzer mavjud kirishni **mutatsiya** qiladi: bayt almashtirish, bo'lak o'chirish, ikkita kirishni birlashtirish, sonni chegara qiymatiga (0, 1, -1, `MaxInt`) almashtirish, va yana o'nlab strategiya.
>
> 3. Mutatsiyalangan kirish ishga tushiriladi. Agar u **yangi kod yo'lini** ochsa (ilgari ko'rilmagan blok bajarilsa), bu kirish "qiziqarli" deb belgilanadi va korpusga qo'shiladi. Keyingi mutatsiyalar undan boshlanadi.
>
> Aynan shu 3-qadam fuzzing'ni oddiy tasodifdan tubdan farqli qiladi. Fuzzer asta-sekin funksiyaning ichki tuzilishini "kashf qiladi": avval bo'sh string, keyin bitta belgi, keyin `+998` prefiksi, keyin ko'p baytli UTF-8. Har bir yangi yo'l keyingi qidiruvni yo'naltiradi.
>
> `fuzz: elapsed: 3s, execs: 421833, new interesting: 12` qatoridagi `new interesting` — aynan shu yangi yo'l ochgan kirishlar soni. U nolga tushsa, fuzzer to'yingan degani.
>
> Korpus `$GOCACHE/fuzz/` da saqlanadi va ishga tushirishlar orasida saqlanib qoladi. Ya'ni ikkinchi marta 30 soniya fuzz qilsangiz, u birinchisi to'xtagan joydan davom etadi. Bug topilganda esa faqat **minimallashtirilgan** kirish `testdata/fuzz/` ga yoziladi — fuzzer avval uni imkon qadar qisqartiradi, shunda siz 4000 baytlik axlat o'rniga 6 baytlik aniq holatni ko'rasiz.

**Fuzzing uchun eng mos joylar:**
- Parser'lar (JSON, CSV, telefon, manzil, sana)
- Kodlash/dekodlash (base64, URL, shifrlash)
- Validatsiya funksiyalari
- String manipulyatsiyasi (kesish, tozalash, normalizatsiya)

**Invariantlar** — fuzzing'ning kaliti. Aniq natijani tekshira olmaysiz (kirish tasodifiy), lekin xususiyatlarni tekshirasiz:
- Panic bo'lmasin
- Natija yaroqli UTF-8 bo'lsin
- Kodlash → dekodlash asl qiymatni bersin (round-trip)
- Idempotentlik: `f(f(x)) == f(x)`
- Natija hech qachon `nil` bo'lmasin

### 📝 O'zingizni sinang

**Test**

1. Fuzzing qaysi versiyada qo'shildi?
   A) 1.16
   B) 1.18
   C) 1.20
   D) 1.22

2. `f.Add` nima qiladi?
   A) Test holatini qo'shadi
   B) Urug' korpusiga namuna qo'shadi — fuzzer shundan boshlaydi
   C) Vaqt qo'shadi
   D) Ishchi qo'shadi

3. Fuzzer bug topsa nima bo'ladi?
   A) Faqat xabar beradi
   B) Yiqiluvchi kirish `testdata/fuzz/` ga saqlanadi va keyin doim tekshiriladi
   C) Testni o'chiradi
   D) Avtomatik tuzatadi

4. Fuzzing testida nima tekshiriladi?
   A) Aniq natija
   B) Invariantlar — har doim to'g'ri bo'lishi kerak bo'lgan xususiyatlar
   C) Tezlik
   D) Coverage

5. Round-trip invarianti nima?
   A) Ikki marta chaqirish
   B) Kodlash → dekodlash asl qiymatni berishi
   C) Parallel ishlash
   D) Xato qaytarish

**Amaliy topshiriq**

1. TezYetkaz uchun `TelefonTozala`, `ManzilNormalizatsiya` va `TiyinParse` funksiyalarini yozing va har biriga fuzz test yozing. Kamida 3 ta invariant tekshiring. 60 soniya fuzz qilib, topilgan holatlarni `testdata/` ga saqlang va tuzating.
2. `Order` struct'i uchun JSON round-trip fuzz testini yozing: tasodifiy `Order` yasang, JSON'ga aylantiring, qaytaring, va asl bilan solishtiring. `time.Time` va `Tiyin` maydonlari bilan qanday muammolar chiqadi?

**Mulohaza savollari**

1. Fuzzing tasodifiy kirish beradi, lekin u "aqlli" tasodif — coverage'ga qarab yo'naltiriladi. Bu qanday ishlaydi va nima uchun oddiy tasodifdan samaraliroq?
2. Fuzzing barcha funksiyalar uchun mos emas. Qaysi funksiyalar uchun u foydasiz va nima uchun?
3. Fuzzing CI'da qancha vaqt ishlashi kerak? Bu vaqt va topilgan bug'lar soni orasidagi bog'liqlik qanday?

---

## 9.5 Integratsiya testlari va build teglari

Birlik testlari tez, lekin ular haqiqiy bazani, haqiqiy Redis'ni yoki haqiqiy tashqi API'ni test qilmaydi.

```go
//go:build integration

package store_test

import (
	"context"
	"testing"
)

func TestPostgresRepo(t *testing.T) {
	db := testBaza(t)   // haqiqiy Postgres
	repo := NewRepo(db)

	ctx := context.Background()
	o := Order{ID: "ORD-TEST-1", Total: 4500000}

	if err := repo.Saqla(ctx, o); err != nil {
		t.Fatal(err)
	}

	got, err := repo.Ol(ctx, "ORD-TEST-1")
	if err != nil {
		t.Fatal(err)
	}
	if got.Total != o.Total {
		t.Errorf("total = %d; want %d", got.Total, o.Total)
	}
}
```

```bash
go test ./...                        # faqat birlik testlari
go test -tags=integration ./...      # integratsiya testlari ham
```

`//go:build integration` — bu **build tegi**. Fayl faqat shu teg berilganda kompilyatsiya qilinadi. Fayl boshida, `package` dan oldin va bo'sh qator bilan ajratilgan holda turishi shart.

> *Go 1.17 dan `//go:build` sintaksisi standart. Eski `// +build` shakli hali ishlaydi, lekin `gofmt` ikkalasini ham qo'yadi.*

Muqobil yondashuv — `testing.Short()`:

```go
func TestPostgresRepo(t *testing.T) {
	if testing.Short() {
		t.Skip("integratsiya testi -short da o'tkazib yuboriladi")
	}
	// ...
}
```

```bash
go test -short ./...   # tez testlar
go test ./...          # hammasi
```

### `testcontainers` — haqiqiy bazani testda ko'tarish

```go
//go:build integration

package store_test

import (
	"context"
	"testing"

	"github.com/testcontainers/testcontainers-go"
	"github.com/testcontainers/testcontainers-go/modules/postgres"
	"github.com/testcontainers/testcontainers-go/wait"
)

func testBaza(t *testing.T) *sql.DB {
	t.Helper()
	ctx := context.Background()

	konteyner, err := postgres.Run(ctx, "postgres:17-alpine",
		postgres.WithDatabase("tezyetkaz_test"),
		postgres.WithUsername("test"),
		postgres.WithPassword("test"),
		testcontainers.WithWaitStrategy(
			wait.ForLog("database system is ready to accept connections").
				WithOccurrence(2)),
	)
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { konteyner.Terminate(ctx) })

	dsn, err := konteyner.ConnectionString(ctx, "sslmode=disable")
	if err != nil {
		t.Fatal(err)
	}

	db, err := sql.Open("pgx", dsn)
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { db.Close() })

	if err := migratsiyalarniQoll(db); err != nil {
		t.Fatal(err)
	}
	return db
}
```

Bu haqiqiy PostgreSQL'ni Docker'da ko'taradi, migratsiyalarni qo'llaydi, va test tugagach o'chiradi. Sekinroq (10–30 soniya), lekin haqiqiy: SQL sintaksisi, indekslar, cheklovlar, transaksiya izolyatsiyasi — hammasi tekshiriladi.

> **⚠️ Amaliyotda**
>
> Test piramidasi haqida amaliy fikr.
>
> Klassik nazariya: ko'p birlik testi, kamroq integratsiya testi, juda kam E2E testi. Go'da bu biroz boshqacha ishlaydi.
>
> Go'da **integratsiya testlari nisbatan arzon** — testcontainers bilan bazani ko'tarish oson, `httptest` bilan HTTP qatlamini test qilish tez, va standart kutubxona hech qanday qo'shimcha framework talab qilmaydi.
>
> Shu sababli ko'p tajribali Go jamoalari nisbatni siljitadi: **kamroq mock'langan birlik testi, ko'proq haqiqiy integratsiya testi.** Sababi oddiy — mock'langan test "mening kodim mening mock'im bilan ishlaydi" deydi, integratsiya testi esa "mening kodim haqiqiy Postgres bilan ishlaydi" deydi. Ikkinchisi ancha qimmatliroq ma'lumot.
>
> Bir loyihada repository qatlami 100% mock bilan qoplangan edi va barcha testlar o'tardi. Production'da esa `ON CONFLICT DO UPDATE` so'rovi noto'g'ri yozilgani uchun takroriy buyurtmalar yaratilardi. Mock buni ko'ra olmasdi — u SQL'ni umuman bajarmasdi.
>
> **Amaliy qoida:** sof mantiq (narx hisoblash, validatsiya, status mashinasi) — birlik testi. Baza bilan ishlash — integratsiya testi. Mock'ni faqat tashqi xizmatlar uchun ishlating (to'lov gateway'i, SMS provayder), chunki ularni har testda chaqirib bo'lmaydi.

### 📝 O'zingizni sinang

**Test**

1. `//go:build integration` qayerda turishi kerak?
   A) `package` dan keyin
   B) Fayl boshida, `package` dan oldin, bo'sh qator bilan ajratilgan
   C) Funksiya ichida
   D) `go.mod` da

2. `go test ./...` build tegi bo'lgan faylni kompilyatsiya qiladimi?
   A) Ha
   B) Yo'q — `-tags=integration` kerak
   C) Faqat `-v` bilan
   D) Faqat `-race` bilan

3. `testing.Short()` nima uchun ishlatiladi?
   A) Testni qisqartirish
   B) `-short` bayrog'i berilganda sekin testlarni o'tkazib yuborish
   C) Chiqishni qisqartirish
   D) Timeout qo'yish

4. `testcontainers` nima qiladi?
   A) Test konteynerlarini yaratadi
   B) Docker'da haqiqiy bazani/xizmatni ko'taradi va test tugagach o'chiradi
   C) Testlarni izolyatsiya qiladi
   D) Coverage o'lchaydi

5. Mock'langan repository testining asosiy cheklovi nima?
   A) Sekin
   B) SQL'ni umuman bajarmaydi — SQL xatolarini topa olmaydi
   C) Ko'p kod
   D) Parallel ishlamaydi

**Amaliy topshiriq**

1. TezYetkaz uchun `testcontainers` bilan integratsiya testlarini yozing: repository qatlamining barcha metodlari, transaksiya, takroriy ID, va `ON CONFLICT` mantig'i. Build tegi bilan ajrating.
2. CI konfiguratsiyasini yozing (GitHub Actions yoki GitLab CI): birinchi bosqichda `go vet` + `go test -short -race`, ikkinchi bosqichda `go test -tags=integration -race`. Ikkalasining vaqtini o'lchang.

**Mulohaza savollari**

1. Test piramidasi nazariyasi Go'da boshqacha ishlaydi degan fikr qanchalik to'g'ri? Sizning tajribangizda mock'langan test qachon aldab qo'ygan?
2. `testcontainers` har testda Docker konteyner ko'taradi. Bu CI vaqtini oshiradi. Bu narxni qanday kamaytirish mumkin?
3. Build teglari kodni ikkiga bo'ladi va IDE ba'zan teg bilan ajratilgan kodni ko'rsatmaydi. Bu qanday noqulaylik va uni qanday hal qilish mumkin?

---

## 9.6 Loyiha tuzilishi

Go'da rasmiy majburiy tuzilma yo'q, lekin amaliyotda bir necha konventsiya shakllangan.

```
tezyetkaz/
├── go.mod
├── go.sum
├── Makefile
├── Dockerfile
├── .golangci.yml
├── README.md
│
├── cmd/                          # ishga tushiriladigan dasturlar
│   ├── api/
│   │   └── main.go               # HTTP xizmat
│   ├── worker/
│   │   └── main.go               # fon vazifalari
│   └── migrate/
│       └── main.go               # migratsiya vositasi
│
├── internal/                     # FAQAT shu modul ichida import qilinadi
│   ├── order/                    # domen bo'yicha paketlar
│   │   ├── order.go              # modellar va biznes qoidalari
│   │   ├── service.go
│   │   ├── repo.go
│   │   ├── repo_postgres.go
│   │   └── *_test.go
│   ├── courier/
│   ├── payment/
│   │   ├── payment.go
│   │   ├── payme.go
│   │   └── click.go
│   ├── api/                      # HTTP qatlami
│   │   ├── server.go
│   │   ├── handlers.go
│   │   ├── middleware.go
│   │   └── *_test.go
│   ├── config/
│   │   └── config.go
│   └── platform/                 # umumiy infratuzilma
│       ├── database/
│       ├── logging/
│       └── metrics/
│
├── migrations/                   # SQL migratsiyalar (embed qilinadi)
│   ├── 001_orders.up.sql
│   └── 001_orders.down.sql
│
├── deployments/
│   ├── docker-compose.yml
│   └── k8s/
│
└── docs/
    └── api.md
```

### `internal/` — kompilyator darajasidagi himoya

`internal` papkasi Go'da **maxsus ma'noga ega**: uning ichidagi paketlarni faqat `internal` ning ota-papkasi va uning ostidagi kod import qila oladi.

```
github.com/user/tezyetkaz/internal/order   ← faqat tezyetkaz ichidan import qilinadi
```

Boshqa kimdir sizning modulingizni import qilsa, `internal` ga kira olmaydi — kompilyator ruxsat bermaydi. Bu API'ngizni qat'iy chegaralaydi.

**Amaliy qoida: hamma narsani `internal` ga qo'ying.** Faqat boshqalar ishlatishi kerak bo'lgan narsani tashqariga chiqaring. Aks holda har bir eksport qilingan funksiya kompatibillik majburiyatiga aylanadi.

### Paketlarni qanday bo'lish

Ikki asosiy yondashuv bor.

**Qatlam bo'yicha** (`handlers/`, `services/`, `repositories/`, `models/`) — Java va C# dunyosidan kelgan. Go'da bu **yomon** ishlaydi: bitta o'zgarish to'rt papkaga tegadi, va aylanma bog'liqlik xavfi doim bor.

**Domen bo'yicha** (`order/`, `courier/`, `payment/`) — Go'da tavsiya etiladigan yo'l. Bitta domen bilan bog'liq hamma narsa bir joyda: model, servis, repository, testlar.

Paket nomlash qoidalari:
- Qisqa, kichik harflar, bitta so'z: `order`, `payment`, `courier`
- `util`, `common`, `helpers`, `base` — bularni yozmang. Bu "men nomlashni o'ylamadim" degani.
- Nom takrorlanmasin: `order.OrderService` emas, `order.Service`. Chaqirilishi `order.Service` bo'ladi — o'qishga tabiiy.

### Konfiguratsiya

```go
package config

import (
	"fmt"
	"os"
	"strconv"
	"time"
)

type Config struct {
	Port            string
	DatabaseURL     string
	PaymeKey        string
	LogLevel        string
	ReadTimeout     time.Duration
	ShutdownTimeout time.Duration
	MaxDBConns      int
}

func Yukla() (*Config, error) {
	c := &Config{
		Port:            envOr("PORT", "8080"),
		LogLevel:        envOr("LOG_LEVEL", "info"),
		ReadTimeout:     durationOr("READ_TIMEOUT", 15*time.Second),
		ShutdownTimeout: durationOr("SHUTDOWN_TIMEOUT", 30*time.Second),
		MaxDBConns:      intOr("MAX_DB_CONNS", 25),
	}

	// Majburiy qiymatlar
	var xatolar []error
	if c.DatabaseURL = os.Getenv("DATABASE_URL"); c.DatabaseURL == "" {
		xatolar = append(xatolar, fmt.Errorf("DATABASE_URL o'rnatilmagan"))
	}
	if c.PaymeKey = os.Getenv("PAYME_KEY"); c.PaymeKey == "" {
		xatolar = append(xatolar, fmt.Errorf("PAYME_KEY o'rnatilmagan"))
	}

	return c, errors.Join(xatolar...)
}

func envOr(kalit, standart string) string {
	if v := os.Getenv(kalit); v != "" {
		return v
	}
	return standart
}

func intOr(kalit string, standart int) int {
	if v, err := strconv.Atoi(os.Getenv(kalit)); err == nil {
		return v
	}
	return standart
}

func durationOr(kalit string, standart time.Duration) time.Duration {
	if d, err := time.ParseDuration(os.Getenv(kalit)); err == nil {
		return d
	}
	return standart
}
```

**Muhim tamoyil: ishga tushishda barcha konfiguratsiyani tekshiring va yetishmasa darhol yiqiling.** Uch soatdan keyin, birinchi to'lov paytida "PAYME_KEY bo'sh" degan xato chiqishidan ko'ra, ishga tushishda yiqilgan yaxshiroq. Kubernetes pod'ni `CrashLoopBackOff` ga qo'yadi va siz darhol bilasiz.

Sirlarni (`PAYME_KEY`, `DATABASE_URL`) hech qachon kodda yoki repozitoriyda saqlamang. Muhit o'zgaruvchilari, Kubernetes Secret, yoki Vault.

### 📝 O'zingizni sinang

**Test**

1. `internal/` papkasi nima qiladi?
   A) Yashirin fayllar
   B) Faqat shu modul ichidan import qilinadigan paketlar
   C) Test fayllari
   D) Hech narsa, oddiy papka

2. Go'da paketlarni qanday bo'lish tavsiya etiladi?
   A) Qatlam bo'yicha (`handlers/`, `services/`)
   B) Domen bo'yicha (`order/`, `payment/`)
   C) Fayl turi bo'yicha
   D) Alifbo bo'yicha

3. `order.OrderService` nomi nima uchun yomon?
   A) Uzun
   B) Takrorlanish — `order.Service` yetarli
   C) Eksport qilinmagan
   D) Yaxshi nom

4. `util` paketi nima uchun tavsiya etilmaydi?
   A) Sekin
   B) "Nomlashni o'ylamadim" degani — mazmunsiz guruh
   C) Import qilib bo'lmaydi
   D) Kompilyatsiya xatosi

5. Konfiguratsiya yetishmasa nima qilish kerak?
   A) Standart qiymat ishlatish
   B) Ishga tushishda darhol yiqilish
   C) Log yozib davom etish
   D) Birinchi ishlatilganda xato berish

**Amaliy topshiriq**

1. TezYetkaz'ni to'liq tuzilmaga ko'chiring: `cmd/`, `internal/` domen paketlari bilan, `migrations/`, `deployments/`. Har bir paketda faqat o'ziga tegishli kod bo'lsin va aylanma bog'liqlik bo'lmasin.
2. `config` paketini yozing: barcha sozlamalar muhit o'zgaruvchilaridan, majburiylari tekshiriladi, `errors.Join` bilan barcha xatolar bir vaqtda ko'rsatiladi. Yetishmagan konfiguratsiya bilan ishga tushirib, xato xabarini `docs/config.md` da ko'rsating.

**Mulohaza savollari**

1. Go'da rasmiy loyiha tuzilmasi yo'q. Bu erkinlik foydami yoki chalkashlikmi? "Standard Go Project Layout" repozitoriysi rasmiy emas — nima uchun Go jamoasi standart e'lon qilmagan?
2. Domen bo'yicha bo'lish qatlam bo'yicha bo'lishdan afzalroq deb hisoblanadi. Qaysi loyiha hajmida bu farq sezilarli bo'ladi?
3. Konfiguratsiyani muhit o'zgaruvchilaridan olish 12-factor tamoyili. Uning cheklovi nimada va murakkab konfiguratsiya (masalan, ro'yxatlar, ichma-ich strukturalar) uchun nima qilinadi?

---

## 9.7 Production'ga chiqarish

### Dockerfile — multi-stage

```dockerfile
# ---- Qurish bosqichi ----
FROM golang:1.25-alpine AS builder

WORKDIR /src

# Bog'liqliklarni alohida qatlamda keshlash
COPY go.mod go.sum ./
RUN go mod download

COPY . .

# PGO profili bo'lsa avtomatik ishlatiladi (default.pgo)
RUN CGO_ENABLED=0 GOOS=linux go build \
    -ldflags="-s -w -X main.version=${VERSION:-dev}" \
    -trimpath \
    -o /bin/tezyetkaz ./cmd/api

# ---- Ishga tushirish bosqichi ----
FROM gcr.io/distroless/static-debian12:nonroot

COPY --from=builder /bin/tezyetkaz /tezyetkaz

USER nonroot:nonroot
EXPOSE 8080

ENTRYPOINT ["/tezyetkaz"]
```

Nima uchun shunday:

**`CGO_ENABLED=0`** — sof statik binar, hech qanday `libc` bog'liqligi yo'q. Bu `distroless` yoki `scratch` obrazida ishlash imkonini beradi.

**`-ldflags="-s -w"`** — symbol jadvali va debug ma'lumotini olib tashlaydi, hajmni ~30% kamaytiradi.

**`-X main.version=...`** — kompilyatsiya paytida o'zgaruvchiga qiymat beradi. Versiyani binarga qo'yish uchun.

**`-trimpath`** — binardan lokal fayl yo'llarini olib tashlaydi (`/home/user/projects/...`). Bu takrorlanuvchi build va xavfsizlik uchun.

**`distroless`** — ichida shell ham, paket menejeri ham yo'q. Hujum yuzasi minimal. Konteynerga kirib `curl` yoki `wget` ishlatib bo'lmaydi.

**`nonroot`** — root bo'lmagan foydalanuvchi. Bu xavfsizlik minimumi.

Natijaviy obraz odatda 10–20 MB — Node.js yoki Python obrazlari 200–900 MB bo'ladi.

### Kubernetes uchun asosiy sozlamalar

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tezyetkaz-api
spec:
  replicas: 3
  template:
    spec:
      terminationGracePeriodSeconds: 45     # shutdown timeout'dan katta
      containers:
      - name: api
        image: tezyetkaz:1.4.2
        ports:
        - containerPort: 8080
        env:
        - name: GOMEMLIMIT
          value: "900MiB"                   # limit'ning ~90%
        - name: GOGC
          value: "200"
        - name: SHUTDOWN_TIMEOUT
          value: "30s"
        resources:
          requests:
            cpu: "500m"
            memory: "256Mi"
          limits:
            cpu: "2"                        # Go 1.25 buni avtomatik o'qiydi
            memory: "1Gi"
        livenessProbe:
          httpGet: { path: /health, port: 8080 }
          periodSeconds: 10
          failureThreshold: 3
        readinessProbe:
          httpGet: { path: /ready, port: 8080 }
          periodSeconds: 5
        securityContext:
          runAsNonRoot: true
          readOnlyRootFilesystem: true
          allowPrivilegeEscalation: false
          capabilities: { drop: ["ALL"] }
```

**`liveness` va `readiness` farqi muhim:**

- **Liveness** — "xizmat tirikmi?" Yiqilsa, Kubernetes pod'ni **qayta ishga tushiradi**. Bu yengil tekshiruv bo'lishi kerak: bazani tekshirmang! Aks holda baza vaqtincha sekinlashsa, barcha pod'lar restart bo'lib, holat yomonlashadi.

- **Readiness** — "trafik qabul qila oladimi?" Yiqilsa, Kubernetes pod'ni **yuk balanslovchidan chiqaradi**, lekin o'ldirmaydi. Bu yerda bog'liqliklarni tekshirish o'rinli.

```go
func (s *Server) health(w http.ResponseWriter, r *http.Request) {
	// Liveness: process tirik ekanini bildirish, boshqa hech narsa
	javobYoz(w, http.StatusOK, map[string]string{"status": "ok"})
}

func (s *Server) ready(w http.ResponseWriter, r *http.Request) {
	ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
	defer cancel()

	if err := s.db.PingContext(ctx); err != nil {
		javobYoz(w, http.StatusServiceUnavailable, map[string]string{
			"status": "baza mavjud emas",
		})
		return
	}
	javobYoz(w, http.StatusOK, map[string]string{"status": "ready"})
}
```

**`terminationGracePeriodSeconds`** sizning `SHUTDOWN_TIMEOUT` ingizdan katta bo'lishi shart. Aks holda Kubernetes `SIGKILL` yuboradi va graceful shutdown tugamaydi.

### `Makefile`

```makefile
.PHONY: help build test lint run docker

VERSION := $(shell git describe --tags --always --dirty)
LDFLAGS := -s -w -X main.version=$(VERSION)

help:
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | \
	 awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-15s\033[0m %s\n", $$1, $$2}'

build: ## Binar qurish
	go build -ldflags="$(LDFLAGS)" -trimpath -o bin/tezyetkaz ./cmd/api

test: ## Birlik testlari (race bilan)
	go test -race -count=2 -short ./...

test-integration: ## Integratsiya testlari
	go test -race -tags=integration -count=1 ./...

cover: ## Qamrov hisoboti
	go test -coverprofile=coverage.out ./...
	go tool cover -html=coverage.out -o coverage.html
	go tool cover -func=coverage.out | tail -1

lint: ## Linterlar
	go vet ./...
	golangci-lint run ./...

fuzz: ## 60 soniya fuzzing
	go test -fuzz=Fuzz -fuzztime=60s ./internal/...

bench: ## Benchmarklar
	go test -bench=. -benchmem -count=10 ./... | tee bench.txt

pgo: ## Production profilidan PGO
	curl -o default.pgo 'http://localhost:6060/debug/pprof/profile?seconds=60'
	go build -ldflags="$(LDFLAGS)" -o bin/tezyetkaz ./cmd/api

docker: ## Docker obrazi
	docker build -t tezyetkaz:$(VERSION) .

ci: lint test ## CI uchun to'liq tekshiruv
```

### `.golangci.yml`

```yaml
run:
  timeout: 5m

linters:
  enable:
    - errcheck        # tekshirilmagan xatolar
    - govet
    - staticcheck     # eng foydali linter
    - unused
    - gosimple
    - ineffassign
    - bodyclose       # yopilmagan resp.Body
    - noctx           # context'siz HTTP so'rov
    - rowserrcheck    # tekshirilmagan rows.Err()
    - sqlclosecheck   # yopilmagan rows
    - contextcheck
    - errorlint       # noto'g'ri xato solishtirish
    - nilnil          # nil, nil qaytarish
    - copyloopvar
    - gosec           # xavfsizlik
    - revive

linters-settings:
  errcheck:
    check-type-assertions: true
  gosec:
    excludes:
      - G104

issues:
  exclude-rules:
    - path: _test\.go
      linters: [gosec, errcheck]
```

`bodyclose`, `rowserrcheck`, `noctx` — bu uchtasi Modul 8 da ko'rgan klassik xatolarni avtomatik topadi. Ularni yoqing.

### 📝 O'zingizni sinang

**Test**

1. `CGO_ENABLED=0` nima beradi?
   A) Tezroq kompilyatsiya
   B) Sof statik binar — `libc` bog'liqligisiz
   C) Kichikroq binar
   D) Xavfsizroq kod

2. `distroless` obrazining afzalligi nima?
   A) Kichik hajm va minimal hujum yuzasi (shell yo'q)
   B) Tezroq ishlaydi
   C) Bepul
   D) Ko'proq imkoniyat

3. Liveness probe'da bazani tekshirish nima uchun yomon?
   A) Sekin
   B) Baza vaqtincha sekinlashsa, barcha pod'lar restart bo'lib holat yomonlashadi
   C) Xavfsizlik
   D) Yomon emas

4. `terminationGracePeriodSeconds` qanday bo'lishi kerak?
   A) `SHUTDOWN_TIMEOUT` dan kichik
   B) `SHUTDOWN_TIMEOUT` dan katta
   C) Teng
   D) Ahamiyatsiz

5. `-trimpath` nima qiladi?
   A) Binarni kichraytiradi
   B) Binardan lokal fayl yo'llarini olib tashlaydi
   C) Import'larni tozalaydi
   D) Testlarni o'chiradi

**Amaliy topshiriq**

1. TezYetkaz uchun to'liq multi-stage `Dockerfile` yozing va obraz hajmini uch variantda solishtiring: `golang:alpine`, `alpine`, `distroless`. Natijani `docs/docker.md` da yozing.
2. `Makefile` va `.golangci.yml` yozing, keyin `golangci-lint run` ni ishga tushiring va topilgan barcha muammolarni tuzating. Nechta muammo topildi va qaysi linterlar eng foydali bo'ldi?

**Mulohaza savollari**

1. `distroless` obrazida shell yo'q, ya'ni `kubectl exec` bilan konteynerga kirib debug qilib bo'lmaydi. Bu qanday savdo va uni qanday hal qilish mumkin (ephemeral containers haqida o'ylang)?
2. Liveness probe noto'g'ri sozlanganda kaskadli nosozlikni kuchaytiradi. Boshqa qanday Kubernetes sozlamalari shunday xavf tug'diradi?
3. Linterlarni CI'da majburiy qilish jamoada qarshilikka uchraydi ("bu shunchaki uslub"). Qaysi linterlar haqiqatan bug topadi va qaysilari faqat uslub haqida?

---

## Xulosa

- **Qamrov foizi sifat ko'rsatkichi emas.** U "kod ishga tushdi" deydi, "kod to'g'ri" demaydi. Chegara qiymatlari, to'lib ketish, manfiy qiymatlar va xato yo'llari — muhim testlar aynan shu yerda.
- **Table-driven testlar** Go'ning asosiy uslubi: `t.Run` bilan nomlangan subtestlar, yangi holat — bitta qator. `-run TestX/holat` bilan bittasini ishga tushirish mumkin.
- `t.Helper()`, `t.Cleanup()`, `t.TempDir()`, `t.Setenv()` — kundalik vositalar. Go 1.24 dan `t.Chdir`, Go 1.25 dan `t.Attr` va `t.Output`.
- Testlanadigan kod = **bog'liqliklarni interfeys orqali tashqaridan qabul qiladigan kod**. Go jamoasida qo'lda yozilgan oddiy `fake` lar generatsiya qilingan mock'lardan afzal ko'riladi.
- `httptest.NewRecorder` handler'larni tarmoqsiz test qiladi, `httptest.NewServer` esa tashqi xizmatni (sekin javob, xato, noto'g'ri format) soxtalashtiradi.
- **Go 1.18 dagi fuzzing** siz o'ylab topmagan kirishlarni topadi. Kaliti — **invariantlar**: panic bo'lmasin, natija yaroqli UTF-8 bo'lsin, round-trip ishlasin, idempotent bo'lsin. Topilgan holat `testdata/` ga saqlanadi va abadiy tekshiriladi.
- Integratsiya testlarini `//go:build integration` yoki `testing.Short()` bilan ajrating. **Go'da integratsiya testlari nisbatan arzon** — mock'langan repository testi SQL xatolarini topa olmaydi.
- Loyiha tuzilishi: `cmd/` ishga tushiriladigan dasturlar, `internal/` domen bo'yicha paketlar (qatlam bo'yicha emas). `internal` kompilyator darajasida himoyalangan — hamma narsani shu yerga qo'ying.
- `util`, `common`, `helpers` paketlarini yozmang. `order.Service`, `order.OrderService` emas.
- Konfiguratsiya muhit o'zgaruvchilaridan, **ishga tushishda to'liq tekshiriladi va yetishmasa darhol yiqiladi**.
- Docker: multi-stage, `CGO_ENABLED=0`, `-ldflags="-s -w"`, `-trimpath`, `distroless` + `nonroot`. Natija 10–20 MB.
- Kubernetes: `GOMEMLIMIT` limitning 90% i, liveness yengil (bazani tekshirmang!), readiness bog'liqliklarni tekshiradi, `terminationGracePeriodSeconds` > `SHUTDOWN_TIMEOUT`.
- `golangci-lint` da `bodyclose`, `rowserrcheck`, `noctx`, `errorlint`, `nilnil` — bular real bug topadi, uslub emas.

---

## 🏁 Modul yakuniy sinovi

**Test**

1. Test qamrovi 95% nimani anglatadi?
   A) Kodda bug yo'q
   B) Kodning 95% i test paytida ishga tushirilgan
   C) 95% test o'tdi
   D) Kod production'ga tayyor

2. `t.Helper()` bo'lmasa nima yomon bo'ladi?
   A) Test ishlamaydi
   B) Xato xabari yordamchi funksiyaning qatorini ko'rsatadi, test holatiniki emas
   C) Panic
   D) Sekinlashadi

3. Fuzz testda nima tekshiriladi?
   A) Aniq natija
   B) Invariantlar — har qanday kirishda saqlanishi kerak bo'lgan xususiyatlar
   C) Coverage
   D) Tezlik

4. Fuzzer bug topsa, kirish qayerga saqlanadi?
   A) Log'ga
   B) `testdata/fuzz/` papkasiga — keyin doim tekshiriladi
   C) Xotiraga
   D) Hech qayerga

5. `//go:build integration` qanday ishlaydi?
   A) Testni belgilaydi
   B) Fayl faqat `-tags=integration` berilganda kompilyatsiya qilinadi
   C) Testni o'tkazib yuboradi
   D) Docker ko'taradi

6. `internal/` papkasidagi paketni kim import qila oladi?
   A) Hamma
   B) Faqat `internal` ning ota-papkasi va uning ostidagi kod
   C) Faqat `main`
   D) Faqat testlar

7. Go'da paketlarni bo'lishning tavsiya etilgan usuli qaysi?
   A) Qatlam bo'yicha
   B) Domen bo'yicha
   C) Fayl hajmi bo'yicha
   D) Muallif bo'yicha

8. Liveness probe'da nima tekshirilmasligi kerak?
   A) Process tirikligini
   B) Tashqi bog'liqliklarni (baza, Redis)
   C) HTTP javobini
   D) Portni

9. `CGO_ENABLED=0` nima uchun kerak?
   A) Tezroq kompilyatsiya
   B) Sof statik binar — `distroless`/`scratch` da ishlaydi
   C) Kichikroq kod
   D) Xavfsizroq

10. `GOMEMLIMIT` Kubernetes'da qanday qo'yiladi?
    A) Limit bilan teng
    B) Limitning ~90% i
    C) Limitdan katta
    D) Qo'yilmaydi

**Mini-loyiha**

TezYetkaz'ni **production'ga tayyor holatga** keltiring. Bu modulning yakuniy va eng katta topshirig'i.

1. **Tuzilma:**
   - To'liq `cmd/` + `internal/` tuzilmasi, domen bo'yicha paketlar
   - Aylanma bog'liqlik yo'q (`go mod graph` bilan tekshiring)
   - `config` paketi — barcha sozlamalar tekshiriladi, `errors.Join` bilan xatolar

2. **Testlar (kamida 60 ta test holati):**
   - Table-driven birlik testlari barcha biznes mantig'i uchun, chegara qiymatlari bilan
   - `httptest` bilan barcha endpoint'lar (muvaffaqiyat, 400, 404, 500)
   - Kamida 3 ta fuzz test invariantlar bilan
   - `testcontainers` bilan integratsiya testlari, build teg ostida
   - `testing/synctest` bilan timeout va retry testlari
   - `goleak` bilan goroutine leak tekshiruvi

3. **Sifat:**
   - `go test -race -count=2 ./...` toza
   - `golangci-lint run` toza (kamida 12 ta linter yoqilgan)
   - Qamrov hisoboti — lekin hujjatda tushuntiring: qaysi qismlar past qamrovda va nima uchun bu maqbul

4. **Production:**
   - Multi-stage `Dockerfile`, `distroless`, `nonroot`, `-trimpath`
   - `docker-compose.yml` — xizmat + Postgres + (ixtiyoriy) Prometheus
   - Kubernetes manifestlari: Deployment, Service, ConfigMap, Secret, probe'lar, resurs limitlari
   - `Makefile` kamida 10 ta maqsad bilan
   - `.golangci.yml`

5. **Kuzatuvchanlik:**
   - `slog` bilan strukturalangan log, maxfiy maydonlar niqoblangan
   - `/health` (liveness) va `/ready` (readiness)
   - `/metrics` — asosiy ko'rsatkichlar
   - `localhost:6060` da pprof

6. **Hujjatlashtirish (`README.md` va `docs/`):**
   - Ishga tushirish yo'riqnomasi (lokal, Docker, Kubernetes)
   - API hujjati
   - Arxitektura qarorlari: nima uchun shunday tuzilgan
   - Yuk testi natijalari
   - Ishlab chiqarish bo'yicha runbook: nima buzilganda nima qilish kerak

Yakuniy tekshiruv ro'yxati:
- [ ] `make ci` toza o'tadi
- [ ] `docker build` ishlaydi va obraz 25 MB dan kichik
- [ ] `SIGTERM` yuborilganda joriy so'rovlar tugatiladi
- [ ] Yetishmagan konfiguratsiya bilan ishga tushirilsa, tushunarli xato bilan darhol yiqiladi
- [ ] Tashqi xizmat sekinlashsa, butun xizmat yiqilmaydi
- [ ] Yuk tugagach `runtime.NumGoroutine()` boshlang'ich qiymatiga qaytadi
