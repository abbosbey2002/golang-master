# Modul 7 — Xotira, garbage collector va profiling

Bir xizmat oyiga bir marta g'alati narsa qilardi: xotira sarfi 400 MB dan boshlanib, o'n kun ichida 3.8 GB ga chiqardi, keyin Kubernetes uni OOMKilled qilardi. Qayta ko'tarilgach, sikl yangidan boshlanardi.

Jamoa uch hafta izladi. `GOGC` ni o'zgartirdilar — yordam bermadi. Pod'ga ko'proq xotira berdilar — o'n kun o'rniga o'n olti kun ishladi, keyin baribir o'ldi. "Go'da xotira sizishi bo'lmaydi, GC bor-ku" degan fikr ularni noto'g'ri yo'lga solib qo'ygan edi.

Muammoni `pprof` ning bitta buyrug'i topdi:

```bash
go tool pprof -http=:8081 http://prod:6060/debug/pprof/heap
```

Grafikda bitta katta to'rtburchak turardi: `map[string]*Session` — 2.4 GB. Sessiyalar map'ga qo'shilardi, lekin hech qachon o'chirilmasdi. GC ularni tozalay olmasdi, chunki map ularga havola saqlab turardi.

GC "kerak bo'lmagan" xotirani tozalamaydi. U **hech kim havola qilmaydigan** xotirani tozalaydi. Bu ikki narsa emas.

Bu modulda Go'da xotira qanday ishlashini, GC nima qilishini, va nima yomon ketganda buni qanday topishni o'rganamiz. Bu kursning eng texnik moduli — sekin o'qing.

---

## 7.1 Stack va heap: escape analysis

Har bir qiymat ikki joyning birida yashaydi.

**Stack** — goroutine'ning shaxsiy xotirasi. Funksiya chaqirilganda kadr (frame) qo'shiladi, qaytganda olib tashlanadi. Arzon: bitta pointer siljitish. GC umuman aralashmaydi.

**Heap** — umumiy xotira. Funksiya tugagandan keyin ham yashaydigan qiymatlar shu yerda. GC tomonidan boshqariladi.

Go'da siz `malloc` yozmaysiz. Kompilyator o'zi qaror qiladi — bu **escape analysis** deb ataladi.

```go
package main

import "fmt"

type Order struct {
	ID    string
	Total int64
}

// Stack'da qoladi — pointer tashqariga chiqmaydi
func stackda() int64 {
	o := Order{ID: "ORD-1", Total: 4500000}
	return o.Total
}

// Heap'ga qochadi — pointer qaytariladi
func heapga() *Order {
	o := Order{ID: "ORD-2", Total: 3000000}
	return &o
}

func main() {
	fmt.Println(stackda())
	fmt.Println(heapga().Total)
}
```

Kompilyator qarorini ko'rish:

```bash
go build -gcflags='-m' main.go
```

```
./main.go:11:6: can inline stackda
./main.go:17:6: can inline heapga
./main.go:18:2: moved to heap: o
./main.go:23:14: ... argument does not escape
```

`moved to heap: o` — aynan shu. Ikkinchi funksiyadagi `o` heap'ga ko'chdi, birinchisidagi stack'da qoldi.

Batafsilroq ko'rish uchun `-m -m`:

```bash
go build -gcflags='-m -m' main.go
```

### Nima heap'ga qochadi

**1. Pointer funksiyadan tashqariga chiqsa:**
```go
func f() *Order { o := Order{}; return &o }        // qochadi
```

**2. Interfeysga solinsa:**
```go
func log(v any) { fmt.Println(v) }
log(Order{})                                        // qochishi mumkin
```

**3. Closure ushlasa:**
```go
func f() func() int {
	x := 42
	return func() int { return x }                  // x qochadi
}
```

**4. Hajmi kompilyatsiya paytida noma'lum bo'lsa:**
```go
n := soraldi()
s := make([]int, n)                                 // qochadi
s2 := make([]int, 100)                              // qochmasligi mumkin
```

**5. Juda katta bo'lsa** — stack kadri odatda 64 KB bilan cheklangan (bu chegara kompilyator versiyasiga bog'liq):
```go
var katta [1 << 20]byte                             // qochadi
```

### `fmt.Println` nima uchun qochirib yuboradi

Bu ko'pchilikni hayron qoldiradi:

```go
func f() {
	x := 42
	fmt.Println(x)     // x heap'ga qochadi!
}
```

Sababi: `fmt.Println(a ...any)` — argumentlar `any` interfeysiga o'raladi, va `fmt` paketi ularni reflection bilan o'qiydi. Kompilyator qiymatning `Println` dan keyin ham ishlatilmasligini isbotlay olmaydi, shuning uchun ehtiyot yuzasidan heap'ga qo'yadi.

Amaliy natija: **issiq yo'lda debug `fmt.Println` qoldirmang.** U nafaqat sekin, balki har chaqiruvda allokatsiya qiladi.

> **🔧 Kapot ostida**
>
> Escape analysis kompilyatorning SSA (Static Single Assignment) bosqichida ishlaydi. U har bir qiymat uchun **pointer oqimi grafigini** quradi va "bu qiymatga havola funksiya kadridan uzoqroq yashaydimi?" degan savolga javob izlaydi.
>
> Muhim nuqta: analiz **konservativ**. Isbotlay olmasa — heap'ga qo'yadi. Ya'ni ba'zan stack'da qolishi mumkin bo'lgan narsa heap'ga tushadi, lekin teskarisi hech qachon bo'lmaydi (bu xavfsizlik buzilishi bo'lardi).
>
> Analiz **funksiyalararo** (interprocedural), lekin cheklangan chuqurlikda. Shuning uchun:
>
> ```go
> func yordamchi(o *Order) int64 { return o.Total }   // o qochmaydi
> func asosiy() int64 {
>     o := Order{}
>     return yordamchi(&o)                            // o stack'da qoladi
> }
> ```
>
> `yordamchi` pointer'ni saqlab qolmagani uchun kompilyator buni ko'radi va `o` ni stack'da qoldiradi. Lekin `yordamchi` ni interfeys orqali chaqirsangiz — analiz to'xtaydi, chunki qaysi implementatsiya chaqirilishi noma'lum.
>
> **Inlining escape analysis'ga kuchli ta'sir qiladi.** Kichik funksiya inline bo'lsa, uning ichidagi allokatsiyalar chaqiruvchining kontekstida tahlil qilinadi va ko'pincha stack'da qoladi. Shuning uchun `-gcflags='-m'` chiqishida `can inline` qatorlari muhim.
>
> Inlining chegarasi — funksiyaning "narxi" (taxminan 80 tugun). `defer`, `recover`, sikl, `select`, `go` bo'lgan funksiyalar odatda inline bo'lmaydi (bu chegaralar versiyalar orasida yumshab bormoqda).

### 📝 O'zingizni sinang

**Test**

1. Escape analysis qachon ishlaydi?
   A) Runtime'da
   B) Kompilyatsiya paytida
   C) GC ishga tushganda
   D) Linkerda

2. Kompilyator qiymatning qochishini isbotlay olmasa nima qiladi?
   A) Stack'da qoldiradi
   B) Heap'ga qo'yadi (konservativ)
   C) Xato beradi
   D) Runtime'ga qoldiradi

3. `fmt.Println(x)` nima uchun `x` ni qochirib yuboradi?
   A) `fmt` sekin
   B) Argument `any` interfeysiga o'raladi va reflection bilan o'qiladi
   C) Bufer kerak
   D) Bu bug

4. Escape analysis natijasini qanday ko'rasiz?
   A) `go vet`
   B) `go build -gcflags='-m'`
   C) `go tool pprof`
   D) `go test -race`

5. Stack allokatsiyasi heap'dan nimasi bilan afzal?
   A) Ko'proq joy
   B) Arzon (pointer siljitish) va GC aralashmaydi
   C) Concurrency-safe
   D) O'zgaruvchan hajm

**Amaliy topshiriq**

1. TezYetkaz'ning `Order` struct'i uchun beshta funksiya yozing — har biri turli sababdan heap'ga qochsin (pointer qaytarish, interfeysga solish, closure, noma'lum hajmli `make`, juda katta massiv). `go build -gcflags='-m'` chiqishini `docs/escape-analysis.md` da saqlang va har bir qochishni izohlang.
2. `YetkazishNarxi` funksiyasini ikki versiyada yozing: biri `*Order` qabul qilsin, ikkinchisi `Order`. Escape analysis natijasini va `testing.B` benchmark'ini (`-benchmem` bilan) solishtiring. Qaysi biri kamroq allokatsiya qiladi va nima uchun?

**Mulohaza savollari**

1. Escape analysis konservativ — shubhalansa heap'ga qo'yadi. Bu qanday narxga olib keladi va nima uchun teskarisi (shubhalansa stack'da qoldirish) mumkin emas?
2. Interfeys ishlatish escape analysis'ni "ko'r" qiladi. Bu qanday dizayn maslahatini beradi va u qachon qo'llanilishi kerak?
3. Go'da `malloc`/`free` yo'q va joylashuvni siz nazorat qilmaysiz. Bu qaysi holatlarda cheklov bo'ladi? C/Rust'da bu qanday hal qilinadi?

---

## 7.2 Xotira allokatori

> **🔧 Kapot ostida**
>
> Go allokatori TCMalloc (Google'ning "thread-caching malloc") asosida qurilgan va uch bosqichli iyerarxiyaga ega.
>
> **1. `mcache` — har P uchun shaxsiy kesh.** Har bir P (mantiqiy protsessor) o'z `mcache` ga ega. Bu yerdan allokatsiya qilish **hech qanday qulf talab qilmaydi**, chunki bir vaqtda faqat bitta goroutine bu P da ishlaydi. Bu — allokatorning eng issiq yo'li.
>
> **2. `mcentral` — o'lcham klassi bo'yicha umumiy manba.** `mcache` bo'shab qolsa, `mcentral` dan yangi `mspan` (xotira bloki) so'raydi. Bu yerda qulf bor, lekin har bir o'lcham klassi uchun alohida — kontensiya kam.
>
> **3. `mheap` — global heap.** `mcentral` da ham joy qolmasa, OS dan yangi xotira so'raladi (`mmap` orqali, odatda 64 MB lik "arena" bo'laklarida).
>
> **O'lcham klasslari (size classes).** Go ixtiyoriy hajmni ajratmaydi. 68 ta oldindan belgilangan o'lcham bor: 8, 16, 24, 32, 48, 64, 80, 96, 112, 128, 144, 160, 176, 192, 208, 224, 240, 256, 288, ... 32768 bayt.
>
> 100 bayt so'rasangiz, sizga 112 bayt beriladi. 12 bayt "isrof" bo'ladi — bu **internal fragmentation**. Evaziga allokator juda tez ishlaydi: har bir o'lcham klassi uchun bo'sh bloklarning oddiy bog'langan ro'yxati bor, allokatsiya = ro'yxatning boshidan bitta olish.
>
> 32 KB dan katta obyektlar **large object** hisoblanadi va to'g'ridan-to'g'ri `mheap` dan, sahifa (8 KB) chegarasiga yaxlitlab ajratiladi.
>
> **Pointer'siz obyektlar alohida.** Har bir o'lcham klassi ikkiga bo'lingan: `noscan` (ichida pointer yo'q — `[]byte`, `[]int`) va `scan` (pointer bor). GC `noscan` obyektlarni umuman skanerlamaydi. Shuning uchun `[]byte` bilan ishlash `[]*Order` dan GC uchun ancha arzon.

Buni amalda ko'rish mumkin:

```go
package main

import (
	"fmt"
	"runtime"
)

func olcham(n int) uint64 {
	var m1, m2 runtime.MemStats
	runtime.GC()
	runtime.ReadMemStats(&m1)

	kesh := make([][]byte, 10000)
	for i := range kesh {
		kesh[i] = make([]byte, n)
	}

	runtime.ReadMemStats(&m2)
	runtime.KeepAlive(kesh)
	return (m2.TotalAlloc - m1.TotalAlloc) / 10000
}

func main() {
	for _, n := range []int{1, 8, 9, 16, 17, 100, 112, 113, 1000} {
		fmt.Printf("so'raldi %5d bayt -> ajratildi ~%d bayt\n", n, olcham(n))
	}
}
```

```
so'raldi     1 bayt -> ajratildi ~8 bayt
so'raldi     8 bayt -> ajratildi ~8 bayt
so'raldi     9 bayt -> ajratildi ~16 bayt
so'raldi    16 bayt -> ajratildi ~16 bayt
so'raldi    17 bayt -> ajratildi ~32 bayt
so'raldi   100 bayt -> ajratildi ~112 bayt
so'raldi   112 bayt -> ajratildi ~112 bayt
so'raldi   113 bayt -> ajratildi ~128 bayt
so'raldi  1000 bayt -> ajratildi ~1024 bayt
```

Amaliy xulosa: struct'ni 113 baytdan 112 baytga tushirsangiz — 16 bayt (14%) tejaysiz. Modul 2 dagi maydon tartibi haqidagi maslahat aynan shu yerda ta'sir ko'rsatadi.

### 📝 O'zingizni sinang

**Test**

1. `mcache` nima uchun qulfsiz ishlaydi?
   A) Atomik operatsiyalar ishlatadi
   B) Har P uchun shaxsiy — bir vaqtda faqat bitta goroutine tegadi
   C) Faqat kichik obyektlar uchun
   D) Read-only

2. 100 bayt so'ralsa, aslida qancha ajratiladi?
   A) 100
   B) 112 (keyingi o'lcham klassi)
   C) 128
   D) 256

3. `noscan` obyekt nima?
   A) GC ko'rmaydigan obyekt
   B) Ichida pointer bo'lmagan obyekt — GC uni skanerlamaydi
   C) Stack'dagi obyekt
   D) Katta obyekt

4. 32 KB dan katta obyekt qayerdan ajratiladi?
   A) `mcache`
   B) `mcentral`
   C) To'g'ridan-to'g'ri `mheap` dan
   D) Stack'dan

5. Nima uchun `[]byte` `[]*Order` dan GC uchun arzon?
   A) Kichikroq
   B) `noscan` — GC uni skanerlamaydi
   C) Stack'da yashaydi
   D) O'zgarmas

**Amaliy topshiriq**

1. O'lcham klasslarini o'zingiz o'lchang: 1 dan 300 gacha har bir hajm uchun `runtime.MemStats` bilan haqiqiy ajratilgan xotirani hisoblang va sakrash nuqtalarini toping. Natijani `docs/size-classes.md` da jadval qiling.
2. TezYetkaz'ning barcha struct'larini `unsafe.Sizeof` bilan o'lchang va ularning qaysi o'lcham klassiga tushishini aniqlang. Klassdan bir-ikki bayt oshib ketganlarini maydon tartibini o'zgartirib optimallashtiring va tejalgan xotirani hisoblang (1 million obyekt uchun).

**Mulohaza savollari**

1. O'lcham klasslari xotira isrofiga olib keladi (internal fragmentation). Bu narx nima evaziga to'lanadi va u qachon oqlanmaydi?
2. `mcache` har P uchun alohida. `GOMAXPROCS` katta bo'lsa, bu qanday xotira narxini keltiradi?
3. `noscan`/`scan` ajratmasi GC'ni tezlashtiradi. Bu qanday dasturlash uslubini rag'batlantiradi va u har doim to'g'rimi?

---

## 7.3 Garbage collector

Go'ning GC'si — **concurrent, tri-color, mark-and-sweep** kollektor. Har bir so'zning ma'nosi bor.

**Concurrent** — u sizning dasturingiz bilan bir vaqtda ishlaydi. Dastur to'xtatiladigan vaqt (stop-the-world) juda qisqa.

**Tri-color** — obyektlar uch rangga bo'linadi:
- **Oq** — hali ko'rilmagan. Sikl oxirida oq qolgan hamma narsa axlat.
- **Kulrang** — topilgan, lekin uning havolalar hali tekshirilmagan.
- **Qora** — o'zi ham, havolalari ham tekshirilgan. Tirik.

**Mark-and-sweep** — ikki bosqich: avval tiriklarni belgilash, keyin qolganini tozalash.

> **🔧 Kapot ostida**
>
> GC sikli qanday ketadi:
>
> **1. Sweep termination (STW, ~10-50 mikrosekund).** Oldingi siklning tozalash ishlari tugatiladi. Barcha goroutine'lar to'xtatiladi.
>
> **2. Mark setup (STW).** Write barrier yoqiladi, ildizlar (root) belgilanadi: global o'zgaruvchilar va barcha goroutine stack'lari. Goroutine'lar qayta ishga tushiriladi.
>
> **3. Marking (concurrent, siklning asosiy qismi).** Dedicated mark worker'lar (odatda `GOMAXPROCS` ning 25%) kulrang obyektlarni olib, ularning havolalarini kuzatib boradi. Bu sizning kodingiz bilan **parallel** ketadi.
>
> Bundan tashqari **mutator assist** mexanizmi bor: dasturingiz allokatsiya qilsa, u ham GC ishining bir qismini bajarishga majbur bo'ladi. Bu tez allokatsiya qiladigan dastur GC'dan qochib keta olmasligini kafolatlaydi.
>
> **4. Mark termination (STW, ~50-100 mikrosekund).** Belgilash tugallanadi, write barrier o'chiriladi.
>
> **5. Sweeping (concurrent, dangasa).** Oq obyektlarning xotirasi bo'sh ro'yxatlarga qaytariladi. Bu **dangasa** qilinadi: keyingi allokatsiya paytida kerak bo'lgan qism tozalanadi.
>
> **Write barrier — eng nozik qism.** Marking dastur bilan parallel ketgani uchun quyidagi xavf bor: dastur qora obyektga oq obyektga havola yozsa va oq obyektga oxirgi kulrang havolani o'chirsa — oq obyekt hech qachon topilmaydi va tirik bo'lsa ham tozalanadi.
>
> Buning oldini olish uchun marking paytida har bir pointer yozuvi **Yuasa deletion barrier** dan o'tadi: o'chirilayotgan eski pointer kulrang qilib belgilanadi. Bu "kuchsiz uch rang invarianti" ni saqlaydi.
>
> Write barrier narxi bor — marking paytida har bir pointer yozuvi qimmatroq. Shuning uchun `noscan` obyektlar (pointer'siz) bilan ishlash foydali.
>
> **Muhim: Go GC compaction qilmaydi.** Ya'ni obyektlar xotirada ko'chirilmaydi va fragmentatsiya to'planishi mumkin. Java GC ko'chiradi va bu allokatsiyani tezlashtiradi, lekin uzunroq pauzalar beradi. Go pauzani tanladi.

### `GOGC` — GC qachon ishga tushadi

Standart holda `GOGC=100`. Ma'nosi: **heap oxirgi GC dan keyin qolgan tirik hajmning ikki barobariga yetganda** yangi sikl boshlanadi.

```
Tirik heap oxirgi GC dan keyin: 100 MB
GOGC=100 -> keyingi GC: 200 MB da
GOGC=200 -> keyingi GC: 300 MB da  (kamroq GC, ko'proq xotira)
GOGC=50  -> keyingi GC: 150 MB da  (ko'proq GC, kamroq xotira)
GOGC=off -> GC umuman ishlamaydi   (faqat qisqa muddatli CLI uchun!)
```

```go
package main

import (
	"fmt"
	"runtime"
	"runtime/debug"
)

func main() {
	fmt.Println("Boshlang'ich GOGC:", debug.SetGCPercent(100))

	var s runtime.MemStats

	// Ko'p axlat yaratamiz
	for i := 0; i < 20; i++ {
		_ = make([]byte, 10<<20)   // 10 MB
	}

	runtime.ReadMemStats(&s)
	fmt.Printf("HeapAlloc:  %6.1f MB\n", float64(s.HeapAlloc)/(1<<20))
	fmt.Printf("HeapSys:    %6.1f MB\n", float64(s.HeapSys)/(1<<20))
	fmt.Printf("NumGC:      %d\n", s.NumGC)
	fmt.Printf("GC jami pauza: %.2f ms\n", float64(s.PauseTotalNs)/1e6)
	fmt.Printf("GC CPU ulushi: %.4f%%\n", s.GCCPUFraction*100)
}
```

```
Boshlang'ich GOGC: 100
HeapAlloc:     0.2 MB
HeapSys:      19.6 MB
NumGC:      13
GC jami pauza: 0.42 ms
GC CPU ulushi: 0.1873%
```

13 ta GC sikli, jami 0.42 millisekund pauza. Bu Go GC'sining kuchli tomoni: pauzalar odatda **bir millisekunddan kam**.

### `GOMEMLIMIT` — Go 1.19 dagi muhim qo'shimcha

> *Go 1.19+ talab qiladi*

`GOGC` ning katta muammosi bor edi: u **nisbiy**. Agar dasturingiz vaqtincha 2 GB tirik ma'lumot ushlab tursa, `GOGC=100` da heap 4 GB gacha o'sishga ruxsat beradi. Konteynerda limit 3 GB bo'lsa — OOMKilled.

Bir necha yil davomida jamoalar bu muammoni hiyla bilan yechardi: soxta "ballast" ajratish (`make([]byte, 1<<30)` va uni hech qachon ishlatmaslik) yoki `GOGC` ni qo'lda past qiymatga qo'yish. Ikkalasi ham mo'rt.

Go 1.19 **yumshoq xotira limitini** qo'shdi:

```bash
GOMEMLIMIT=2GiB ./tezyetkaz
```

yoki kodda:

```go
import "runtime/debug"

func init() {
	debug.SetMemoryLimit(2 << 30)   // 2 GiB
}
```

Endi GC ikki signalga qaraydi: `GOGC` chegarasi **yoki** xotira limitiga yaqinlashish. Limitga yaqinlashganda GC tez-tez ishga tushadi va heap'ni limit ostida ushlab turadi.

**"Yumshoq" degani nima?** Agar tirik ma'lumot haqiqatan limitdan oshib ketsa, dastur o'lmaydi — GC shunchaki uzluksiz ishlaydi (bu "GC death spiral" holati, CPU'ni yeydi, lekin ma'lumot yo'qolmaydi). Bu qattiq limitdan (darhol o'ldirish) afzal.

**Kubernetes uchun tavsiya etilgan sozlash:**

```yaml
env:
  - name: GOMEMLIMIT
    value: "900MiB"        # pod limitining ~90%
  - name: GOGC
    value: "200"           # limit bor, tez-tez GC kerak emas
resources:
  limits:
    memory: "1Gi"
```

Nima uchun 90%? Chunki Go heap'dan tashqari ham xotira ishlatadi: goroutine stack'lari, runtime metama'lumotlari, mmap qilingan fayllar. Ularga joy qoldirish kerak.

### Green Tea GC — Go 1.25 dagi eksperiment

> *Go 1.25+ da eksperiment sifatida*

Go GC'sining zaif nuqtasi — **kesh samaradorligi**. Klassik mark bosqichida GC obyektdan obyektga pointer bo'ylab sakrab yuradi. Bu xotirada tasodifiy joylarga murojaat qilish degani, va zamonaviy protsessorlarda har bir kesh promahi (cache miss) ~100 nanosekund.

**Green Tea GC** boshqacha yondashadi: u alohida obyektlar o'rniga **xotira sahifalari bilan** ishlaydi. Bitta sahifadagi barcha belgilanadigan obyektlarni birga skanerlaydi. Bu murojaatlarni lokal qiladi va kesh promahlarini keskin kamaytiradi.

Sinash:

```bash
GOEXPERIMENT=greenteagc go build ./...
```

Dastlabki natijalarga ko'ra, ko'p pointer'li ish yuklamalarida GC vaqti 10–40% ga kamayadi. Pointer kam bo'lgan yuklamalarda farq deyarli yo'q.

Bu Go 1.25 da eksperiment, keyingi relizlarda standart bo'lishi kutilyapti. Loyihangizda GC sezilarli CPU yeyayotgan bo'lsa (`GCCPUFraction` 5% dan yuqori), sinab ko'rishga arziydi.

> **⚠️ Amaliyotda**
>
> Modul boshidagi hikoyaga qaytamiz. Go'da "xotira sizishi" GC xatosi emas — bu **kerak bo'lmagan havolalar** muammosi. Eng ko'p uchraydigan beshta sabab:
>
> **1. Cheksiz o'sadigan map.** Sessiyalar, keshlar, hisoblagichlar. Yechim: TTL, LRU, yoki davriy tozalash.
>
> **2. Katta slice'ning kichik qismini ushlab qolish** (Modul 3 dagi tuzoq). `bytes.Clone` yoki `slices.Clone`.
>
> **3. Goroutine leak** (Modul 6). Har bir sizib ketgan goroutine o'z stack'ini va u havola qilgan hamma narsani ushlab turadi.
>
> **4. To'xtatilmagan `time.Ticker`.** `NewTicker` qilib `Stop` qilmasangiz, u abadiy ishlaydi.
>
> ```go
> t := time.NewTicker(time.Second)
> defer t.Stop()          // MAJBURIY
> ```
>
> *Eslatma: Go 1.23 dan boshlab `time.Timer` va `time.Ticker` `Stop` qilinmasa ham GC tomonidan yig'iladi (agar ularga havola qolmasa). Lekin `Ticker` uchun `Stop` baribir kerak — aks holda u fon rejimida ishlashda davom etadi.*
>
> **5. Ochiq qolgan resurslar.** `http.Response.Body` ni yopmaslik — eng ko'p uchraydigani. U nafaqat xotirani, balki TCP ulanishini ham ushlaydi.
>
> ```go
> resp, err := http.Get(url)
> if err != nil { return err }
> defer resp.Body.Close()          // MAJBURIY, hatto body kerak bo'lmasa ham
> ```
>
> Sizishni topish usuli har doim bir xil: `pprof` heap profilini ikki vaqtda oling va farqini ko'ring:
>
> ```bash
> curl http://prod:6060/debug/pprof/heap > heap1.pb.gz
> sleep 600
> curl http://prod:6060/debug/pprof/heap > heap2.pb.gz
> go tool pprof -http=:8081 -base heap1.pb.gz heap2.pb.gz
> ```
>
> `-base` bayrog'i farqni ko'rsatadi — o'n daqiqada nima o'sgan. Sizish deyarli har doim bir joyda ko'rinib turadi.

### 📝 O'zingizni sinang

**Test**

1. Tri-color GC'da oq rang nimani anglatadi?
   A) Tirik obyekt
   B) Hali ko'rilmagan — sikl oxirida oq qolgan hamma narsa axlat
   C) Belgilanayotgan obyekt
   D) Stack'dagi obyekt

2. `GOGC=100` nimani anglatadi?
   A) Heap 100 MB ga yetganda GC
   B) Heap tirik hajmning ikki barobariga yetganda GC
   C) 100 ta obyektdan keyin GC
   D) Har 100 ms da GC

3. `GOMEMLIMIT` qaysi versiyada qo'shildi?
   A) 1.16
   B) 1.19
   C) 1.21
   D) 1.24

4. `GOMEMLIMIT` "yumshoq" limit degani nima?
   A) Uni oshirish mumkin
   B) Tirik ma'lumot limitdan oshsa, dastur o'lmaydi — GC uzluksiz ishlaydi
   C) Faqat tavsiya
   D) Faqat konteynerda ishlaydi

5. Write barrier nima uchun kerak?
   A) Yozishni tezlashtirish
   B) Concurrent marking paytida tirik obyektning yo'qolib qolishining oldini olish
   C) Race'ni oldini olish
   D) Stack'ni himoyalash

**Amaliy topshiriq**

1. TezYetkaz'da ataylab xotira sizishi yarating: TTL'siz sessiya map'i. Uni 10 daqiqa ishlatib, `pprof` heap profilini ikki nuqtada oling va `-base` bilan farqini toping. Skrinshot yoki matn chiqishini `docs/memory-leak.md` da saqlang, keyin TTL qo'shib tuzating.
2. `GOGC` ni 50, 100, 200, 400 va `off` qilib, TezYetkaz'ning yuk testini o'tkazing. Har biri uchun: maksimal RSS, GC sikllari soni, jami pauza, `GCCPUFraction`, va o'tkazuvchanlik. Natijalarni jadval qilib `docs/gogc-tuning.md` da yozing va o'z xizmatingiz uchun optimal qiymatni tanlang.

**Mulohaza savollari**

1. Go GC compaction qilmaydi (obyektlarni ko'chirmaydi). Bu qanday afzallik va kamchilik beradi? Java'ning tanlovi bilan solishtiring.
2. `GOMEMLIMIT` "yumshoq" — limitdan oshsa GC uzluksiz ishlaydi va CPU'ni yeydi. Bu OOMKilled bo'lishdan yaxshiroqmi? Qaysi holatlarda yo'q?
3. Mutator assist mexanizmi tez allokatsiya qiladigan dasturni GC ishiga majburlaydi. Bu adolatli yechimmi? Muqobil qanday bo'lishi mumkin edi?

---

## 7.4 `pprof` — profiling

`pprof` — Go'ning eng qimmatli vositasi. Uni bilmagan Go dasturchisi ko'zi bog'liq holda ishlaydi.

### HTTP endpoint'ini yoqish

```go
package main

import (
	"log"
	"net/http"
	_ "net/http/pprof"   // faqat yon ta'siri uchun — endpoint'larni ro'yxatga oladi
)

func main() {
	// Diagnostika serveri — ALOHIDA portda va ALOHIDA muxda
	go func() {
		log.Println(http.ListenAndServe("localhost:6060", nil))
	}()

	// Asosiy xizmat
	mux := http.NewServeMux()
	// ... TezYetkaz handler'lari
	log.Fatal(http.ListenAndServe(":8080", mux))
}
```

> **⚠️ Amaliyotda**
>
> `_ "net/http/pprof"` import qilinganda u endpoint'larni **`http.DefaultServeMux`** ga ro'yxatdan o'tkazadi. Agar siz `http.ListenAndServe(":8080", nil)` yozsangiz — `nil` `DefaultServeMux` degani — profiling endpoint'lari **ommaviy portda ochiq** bo'ladi.
>
> Bu jiddiy xavfsizlik muammosi. `/debug/pprof/heap` orqali hujumchi xotira tarkibini ko'radi (unda tokenlar, parollar bo'lishi mumkin). `/debug/pprof/profile` 30 soniyalik CPU profil oladi va xizmatni sekinlashtiradi — DoS vositasi.
>
> Bir kompaniyada bu xato bilan `/debug/pprof` internetga ochiq qolgan va bot skanerlar tomonidan topilgan. Ular `?seconds=3600` bilan bir soatlik profil so'rashgan va xizmat javob berolmay qolgan.
>
> **Qoida: profiling doim `localhost` ga bog'langan alohida portda, o'z `ServeMux` i bilan bo'lsin.** Kubernetes'da unga `kubectl port-forward` orqali kirasiz.

### Profil turlari

| Endpoint | Nima ko'rsatadi |
|---|---|
| `/debug/pprof/profile?seconds=30` | CPU: qaysi funksiya protsessorni yeyapti |
| `/debug/pprof/heap` | Xotira: hozir nima ushlab turibdi |
| `/debug/pprof/allocs` | Barcha allokatsiyalar (ozod bo'lganlar ham) |
| `/debug/pprof/goroutine` | Barcha goroutine'lar va ularning stack'lari |
| `/debug/pprof/block` | Kanal/mutex'da kutish (yoqish kerak) |
| `/debug/pprof/mutex` | Mutex kontensiyasi (yoqish kerak) |
| `/debug/pprof/trace?seconds=5` | Batafsil hodisalar izi |

Oxirgi ikkitasi standart holda o'chirilgan:

```go
runtime.SetBlockProfileRate(1000)      // har 1000 ns bloklanishni yozadi
runtime.SetMutexProfileFraction(100)   // har 100-chi kontensiyani yozadi
```

### CPU profil o'qish

```bash
go tool pprof -http=:8081 http://localhost:6060/debug/pprof/profile?seconds=30
```

Brauzer ochiladi va bir necha ko'rinish beradi:

- **Flame Graph** — eng foydalisi. Gorizontal kenglik = sarflangan vaqt. Keng to'rtburchak = muammo.
- **Top** — funksiyalar ro'yxati, vaqt bo'yicha tartiblangan
- **Graph** — chaqiruvlar grafigi
- **Source** — qator-qator taqsimot

Terminalda:

```bash
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30
```

```
(pprof) top10
Showing nodes accounting for 2.31s, 78.03% of 2.96s total
      flat  flat%   sum%        cum   cum%
     0.87s 29.39% 29.39%      0.87s 29.39%  encoding/json.(*decodeState).object
     0.52s 17.57% 46.96%      1.44s 48.65%  encoding/json.Unmarshal
     0.31s 10.47% 57.43%      0.31s 10.47%  runtime.mallocgc
     0.24s  8.11% 65.54%      0.24s  8.11%  strings.Split
     ...

(pprof) list Unmarshal
(pprof) web
(pprof) peek mallocgc
```

**`flat` va `cum` farqi muhim:** `flat` — funksiyaning **o'zida** sarflangan vaqt, `cum` (cumulative) — u chaqirgan hamma narsa bilan birga. `main` ning `cum` i har doim 100%, `flat` i esa deyarli nol.

### Heap profil o'qish

```bash
go tool pprof -http=:8081 http://localhost:6060/debug/pprof/heap
```

To'rtta ko'rsatkich bor va to'g'risini tanlash muhim:

- `inuse_space` — **hozir** ushlab turilgan bayt (standart). Sizish qidirsangiz — shu.
- `inuse_objects` — hozir ushlab turilgan obyektlar soni
- `alloc_space` — dastur boshidan beri jami ajratilgan bayt. GC bosimini kamaytirmoqchi bo'lsangiz — shu.
- `alloc_objects` — jami ajratilgan obyektlar soni

```bash
go tool pprof -sample_index=alloc_space -http=:8081 heap.pb.gz
```

### `runtime/trace` va Flight Recorder

`trace` eng batafsil vosita: u har bir goroutine'ning har bir holat o'zgarishini yozadi.

```bash
curl -o trace.out 'http://localhost:6060/debug/pprof/trace?seconds=5'
go tool trace trace.out
```

Brauzerda goroutine'lar timeline'i, GC sikllari, scheduler kechikishlari, syscall'lar ko'rinadi. Bu "nima uchun latency 200 ms" degan savolga javob beradigan yagona vosita.

> *Go 1.25+ talab qiladi*

Go 1.25 da **Flight Recorder** qo'shildi — bu doimiy ishlab turadigan halqa buferi:

```go
package main

import (
	"os"
	"runtime/trace"
)

func main() {
	fr := trace.NewFlightRecorder(trace.FlightRecorderConfig{
		MinAge: 5 * time.Second,
	})
	fr.Start()
	defer fr.Stop()

	// ... xizmat ishlaydi ...

	// Anomaliya sezilganda (masalan, so'rov 1 soniyadan uzoq ketdi):
	f, _ := os.Create("anomaly.trace")
	fr.WriteTo(f)
	f.Close()
}
```

Muammo shunda ediki, `trace` ni doim yoqib qo'yib bo'lmasdi (u qimmat va katta fayl yozadi), lekin muammo sodir bo'lganda uni yoqishga ulgurmasdingiz. Flight Recorder oxirgi bir necha soniyani xotirada ushlab turadi va siz kerakli lahzada uni diskka tushirasiz.

Bu — nodir, takrorlab bo'lmaydigan latency spike'larni tekshirish uchun yaratilgan vosita.

### 📝 O'zingizni sinang

**Test**

1. `_ "net/http/pprof"` import qilinganda endpoint'lar qayerga ro'yxatdan o'tadi?
   A) Yangi ServeMux'ga
   B) `http.DefaultServeMux` ga
   C) Hech qayerga
   D) Faqat `localhost` ga

2. `flat` va `cum` farqi nima?
   A) `flat` — funksiyaning o'zida, `cum` — u chaqirganlar bilan birga
   B) `flat` — jami, `cum` — o'rtacha
   C) Farqi yo'q
   D) `flat` — xotira, `cum` — CPU

3. Xotira sizishini qidirayotganda qaysi ko'rsatkich kerak?
   A) `alloc_space`
   B) `inuse_space`
   C) `alloc_objects`
   D) `flat`

4. `block` va `mutex` profillari nima uchun standart holda o'chirilgan?
   A) Xavfsizlik
   B) Ular qo'shimcha yuklama keltiradi
   C) Ular ishlamaydi
   D) Ular faqat testda kerak

5. Flight Recorder (Go 1.25) nima uchun kerak?
   A) Doimiy profiling
   B) Nodir anomaliyalar sodir bo'lganda oxirgi bir necha soniyalik trace'ni saqlab qolish
   C) CPU profil olish
   D) Xotira sizishini topish

**Amaliy topshiriq**

1. TezYetkaz'ga profiling endpoint'ini **to'g'ri** (alohida port, `localhost`, o'z ServeMux'i) qo'shing. Ataylab sekin endpoint yozing (masalan, har so'rovda 100 000 elementli slice'ni saralaydigan). Yuk bering (`hey` yoki `wrk` bilan), CPU profil oling va flame graph'da muammoni toping. Chiqishni `docs/cpu-profile.md` da hujjatlashtiring.
2. `alloc_space` profili bilan TezYetkaz'da eng ko'p allokatsiya qiladigan uchta joyni toping. Har birini optimallashtiring (`make` bilan oldindan o'lchamlash, `strings.Builder`, `sync.Pool`) va profilni qayta olib, farqni ko'rsating.

**Mulohaza savollari**

1. `pprof` production'da ishlatiladi va qo'shimcha yuklama keltiradi. Bu narx qanday oqlanadi? Doimiy profiling (continuous profiling) g'oyasi haqida nima o'ylaysiz?
2. Flame graph vertikal (chaqiruv chuqurligi) va gorizontal (vaqt) o'lchovga ega. Nima uchun bu ko'rinish top ro'yxatdan foydaliroq?
3. `trace` juda batafsil ma'lumot beradi, lekin uni o'qish qiyin. Qachon `pprof` yetarli, qachon `trace` ga o'tish kerak?

---

## 7.5 Benchmark yozish

Optimallashtirishning birinchi qoidasi: **taxmin qilmang, o'lchang.**

```go
package pricing

import (
	"strings"
	"testing"
)

func BenchmarkHisobotQoshish(b *testing.B) {
	buyurtmalar := testBuyurtmalar(1000)

	for b.Loop() {          // Go 1.24+
		var s string
		for _, o := range buyurtmalar {
			s += o.ID + ";"
		}
		_ = s
	}
}

func BenchmarkHisobotBuilder(b *testing.B) {
	buyurtmalar := testBuyurtmalar(1000)

	for b.Loop() {
		var sb strings.Builder
		sb.Grow(len(buyurtmalar) * 12)
		for _, o := range buyurtmalar {
			sb.WriteString(o.ID)
			sb.WriteByte(';')
		}
		_ = sb.String()
	}
}
```

```bash
go test -bench=. -benchmem -benchtime=3s ./...
```

```
BenchmarkHisobotQoshish-8      1204   2956412 ns/op   6284104 B/op   1999 allocs/op
BenchmarkHisobotBuilder-8    186429     19204 ns/op     24576 B/op      2 allocs/op
```

154 barobar tezroq, 255 barobar kam xotira, 1000 barobar kam allokatsiya. Bu Modul 3 dagi `strings.Builder` maslahatining aniq raqamli isboti.

### `b.Loop()` — Go 1.24 dagi yaxshilanish

> *Go 1.24+ talab qiladi*

Klassik shakl:

```go
func BenchmarkEski(b *testing.B) {
	tayyorlash()
	b.ResetTimer()              // tayyorlash vaqtini hisobga olmaslik uchun
	for i := 0; i < b.N; i++ {
		Natija = OgirFunksiya()  // global o'zgaruvchi — optimallashtirilib ketmasligi uchun
	}
}
```

Ikkita og'riq bor edi. Birinchisi — `b.ResetTimer()` ni unutish oson. Ikkinchisi va jiddiyrog'i — kompilyator natijasi ishlatilmaydigan chaqiruvni butunlay olib tashlashi mumkin, shuning uchun natijani global o'zgaruvchiga yozish kerak edi.

Go 1.24 dagi `b.Loop()`:

```go
func BenchmarkYangi(b *testing.B) {
	tayyorlash()
	for b.Loop() {              // ResetTimer avtomatik
		OgirFunksiya()          // kompilyator buni OLIB TASHLAMAYDI
	}
}
```

`b.Loop()` sikl tanasini kompilyator optimallashtirishidan himoyalaydi va birinchi iteratsiyada taymerni avtomatik qayta o'rnatadi. Kodni ham qisqartiradi, xatoni ham kamaytiradi.

### `benchstat` — natijalarni to'g'ri solishtirish

Bitta o'lchov ishonchsiz. `benchstat` statistik ahamiyatlilikni hisoblaydi:

```bash
go install golang.org/x/perf/cmd/benchstat@latest

go test -bench=Hisobot -count=10 > eski.txt
# ... optimallashtirasiz ...
go test -bench=Hisobot -count=10 > yangi.txt

benchstat eski.txt yangi.txt
```

```
name          old time/op    new time/op    delta
Hisobot-8       2.96ms ± 2%    0.02ms ± 1%  -99.35%  (p=0.000 n=10+10)

name          old alloc/op   new alloc/op   delta
Hisobot-8      6.28MB ± 0%    0.02MB ± 0%  -99.61%  (p=0.000 n=10+10)
```

`p=0.000` — natija statistik jihatdan ishonchli. `p > 0.05` bo'lsa, farq shovqin bo'lishi mumkin.

**Benchmark o'lchash bo'yicha maslahatlar:**

- `-count=10` dan kam ishlatmang
- Noutbukda o'lchamang: termal throttling, fon jarayonlari natijani buzadi
- CPU governor'ni `performance` ga qo'ying (Linux)
- `-benchtime=3s` yoki undan uzoq — qisqa o'lchovlar shovqinli
- Boshqa hech narsa ishlab turmasin

### 📝 O'zingizni sinang

**Test**

1. `-benchmem` bayrog'i nima qo'shadi?
   A) Xotira limitini
   B) Allokatsiya statistikasini (`B/op`, `allocs/op`)
   C) Xotira profilini
   D) GC ni o'chiradi

2. `b.Loop()` (Go 1.24) ning `for i := 0; i < b.N; i++` dan afzalligi nima?
   A) Tezroq
   B) `ResetTimer` avtomatik va kompilyator sikl tanasini olib tashlamaydi
   C) Ko'proq iteratsiya
   D) Parallel ishlaydi

3. `benchstat` da `p=0.000` nimani anglatadi?
   A) Natija nol
   B) Farq statistik jihatdan ishonchli
   C) Test yiqildi
   D) Xatolik yo'q

4. Nima uchun eski uslubda natijani global o'zgaruvchiga yozish kerak edi?
   A) Xotira uchun
   B) Kompilyator ishlatilmaydigan chaqiruvni olib tashlashi mumkin
   C) Test framework talab qilardi
   D) Concurrency uchun

5. Benchmark uchun `-count` ni qancha qo'yish tavsiya etiladi?
   A) 1
   B) 3
   C) 10 yoki ko'proq
   D) 100

**Amaliy topshiriq**

1. TezYetkaz'ning `Order.Hisobla` metodini benchmark qiling. Uch versiya yozing: qiymat qabul qilgich, pointer qabul qilgich, va oldindan o'lchamlangan ichki slice bilan. `-count=10` va `benchstat` bilan solishtiring. Natijani `docs/pricing-bench.md` da yozing.
2. Modul 5 dagi generic va konkret funksiyalarni benchmark qiling: `Filter[Order]` va `FilterOrders`. Qiymat tipi va pointer tipi (`[]Order` va `[]*Order`) uchun alohida o'lchang. GC shape stenciling haqidagi nazariy tushuntirish amaliyotda tasdiqlanadimi?

**Mulohaza savollari**

1. Benchmark natijalari mashinaga, OS ga, hatto kunning vaqtiga bog'liq. Qanday qilib ishonchli xulosa chiqarish mumkin?
2. Mikrobenchmark (bitta funksiya) va makrobenchmark (butun xizmat yuk ostida) farqi nima? Qaysi biri qachon aldab qo'yadi?
3. "Erta optimallashtirish — barcha yovuzliklarning ildizi" degan mashhur gap bor. Bu qachon to'g'ri va qachon uni noto'g'ri talqin qilishadi?

---

## 7.6 Optimallashtirish naqshlari

Profiling muammoni ko'rsatdi. Endi nima qilish kerak? Eng ko'p natija beradigan naqshlar, ta'sir tartibida.

### 1. Allokatsiyani umuman qilmaslik

Eng tez allokatsiya — qilinmagan allokatsiya.

```go
// YOMON: har chaqiruvda yangi slice
func Formatla(buyurtmalar []Order) []string {
	var natija []string
	for _, o := range buyurtmalar {
		natija = append(natija, o.ID)
	}
	return natija
}

// YAXSHI: oldindan o'lchamlangan
func Formatla(buyurtmalar []Order) []string {
	natija := make([]string, 0, len(buyurtmalar))
	for _, o := range buyurtmalar {
		natija = append(natija, o.ID)
	}
	return natija
}

// ENG YAXSHI: chaqiruvchi buferni beradi
func Formatla(dst []string, buyurtmalar []Order) []string {
	dst = dst[:0]                       // qayta ishlatamiz
	for _, o := range buyurtmalar {
		dst = append(dst, o.ID)
	}
	return dst
}
```

Uchinchi shakl standart kutubxonada keng ishlatiladi: `strconv.AppendInt`, `time.Time.AppendFormat`, `json.Encoder`. Sikl ichida chaqirilsa, bitta bufer qayta-qayta ishlatiladi.

### 2. `sync.Pool` — qimmat obyektlarni qayta ishlatish

```go
package main

import (
	"bytes"
	"fmt"
	"sync"
)

var buferPool = sync.Pool{
	New: func() any {
		return new(bytes.Buffer)
	},
}

func HisobotYoz(buyurtmalar []Order) string {
	buf := buferPool.Get().(*bytes.Buffer)
	defer func() {
		buf.Reset()              // MAJBURIY — eski ma'lumotni tozalash
		buferPool.Put(buf)
	}()

	for _, o := range buyurtmalar {
		fmt.Fprintf(buf, "%s;%d\n", o.ID, o.Total)
	}
	return buf.String()
}

type Order struct {
	ID    string
	Total int64
}

func main() {
	var wg sync.WaitGroup
	for i := 0; i < 100; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			_ = HisobotYoz([]Order{{ID: "ORD-1", Total: 100}})
		}()
	}
	wg.Wait()
	fmt.Println("tayyor")
}
```

`sync.Pool` haqida uchta muhim narsa:

**1. GC pool'ni tozalaydi.** Har GC siklida pool'dagi obyektlar (bir qismi) tashlanadi. Ya'ni bu abadiy kesh emas — bu GC bosimini kamaytirish vositasi.

**2. `Reset()` majburiy.** Pool'ga eski ma'lumot bilan qaytarsangiz, keyingi foydalanuvchi uni ko'radi. Bu xavfsizlik muammosi bo'lishi mumkin: bir loyihada HTTP javob buferlari pool'ga tozalanmasdan qaytarilib, bir foydalanuvchi boshqasining ma'lumotini ko'rgan.

**3. Faqat haqiqiy issiq yo'lda ishlating.** `sync.Pool` ning o'z narxi bor. Sekundiga bir necha marta chaqiriladigan funksiyada u foyda bermaydi, faqat kodni murakkablashtiradi.

### 3. Pointer'lardan qochish

```go
// GC uchun QIMMAT: har element skanerlanadi
kuryerlar := []*Courier{...}

// GC uchun ARZON: bitta bloк, ichida pointer bo'lmasa umuman skanerlanmaydi
kuryerlar := []Courier{...}
```

Million elementli slice'da bu farq GC vaqtida sezilarli bo'ladi. `[]*T` da GC million pointer'ni kuzatishi kerak; `[]T` da esa (agar `T` ichida pointer bo'lmasa) — bitta `noscan` blok.

`string` maydoni pointer saqlaydi, ya'ni `[]Order` da `ID string` bo'lsa, u baribir skanerlanadi. Haqiqiy `noscan` uchun barcha maydonlar pointer'siz bo'lishi kerak (`int`, `float`, `bool`, sobit massivlar).

### 4. Interfeys chaqiruvlarini issiq yo'ldan olib tashlash

```go
// Issiq yo'lda interfeys
for _, item := range million {
	notifier.Yubor(item)     // har chaqiruv itab orqali, inline bo'lmaydi
}

// Konkret tip
for _, item := range million {
	smsNotifier.Yubor(item)  // inline bo'lishi mumkin
}
```

Bu faqat haqiqatan issiq yo'lda muhim. Arxitektura sifatini interfeysdan voz kechish evaziga buzmang.

### 5. PGO — profil asosidagi optimallashtirish

> *Go 1.20 da preview, 1.21 dan barqaror*

Bu Go'ning eng oson "bepul tezlik" imkoniyati. Kompilyatorga real profil beriladi va u qaysi funksiyalar issiq ekanini bilgan holda optimallashtiradi.

```bash
# 1. Production'dan CPU profil oling
curl -o cpu.pprof 'http://prod:6060/debug/pprof/profile?seconds=60'

# 2. Uni loyiha ildiziga default.pgo nomi bilan qo'ying
mv cpu.pprof default.pgo

# 3. Oddiy qurish — Go uni avtomatik topadi
go build ./...
```

`default.pgo` fayli `main` paketi papkasida bo'lsa, Go 1.21 dan boshlab uni **avtomatik** ishlatadi. Hech qanday flag kerak emas.

PGO nima qiladi:
- **Agressiv inlining** — issiq funksiyalar inline qilinadi, garchi ular odatdagi chegaradan katta bo'lsa ham
- **Devirtualizatsiya** — interfeys chaqiruvi profilga ko'ra deyarli har doim bitta tipga borsa, u to'g'ridan-to'g'ri chaqiruvga aylantiriladi
- **Kod joylashuvi** — issiq kod bloklari birga joylashtiriladi, kesh samaradorligi oshadi

Kutilayotgan foyda: **2–14%**, ish yukiga qarab. Bu "hech narsa yozmasdan" olinadigan tezlik — kamdan-kam uchraydigan holat.

Profilni CI'da yangilab turing: kod o'zgargani sari eski profil ahamiyatini yo'qotadi. Go eski profillarga chidamli (funksiya nomlari o'zgarsa, u qismini e'tiborsiz qoldiradi), lekin oyiga bir marta yangilash yaxshi amaliyot.

> **⚠️ Amaliyotda**
>
> Optimallashtirish tartibi muhim, va ko'pchilik uni teskari qiladi.
>
> **1. Algoritm.** O(n²) dan O(n log n) ga o'tish har qanday mikro-optimallashtirishdan ko'ra ming barobar ko'proq beradi. Bir loyihada kuryer tanlash har bir buyurtma uchun barcha kuryerlarni aylanardi — 10 000 buyurtma × 500 kuryer = 5 million taqqoslash. Geo-indeks qo'shilgach 200 ta taqqoslashga tushdi.
>
> **2. I/O.** Ko'p xizmatlarda vaqtning 90% i bazani yoki tashqi API'ni kutishga ketadi. N+1 so'rovni bitta `JOIN` ga aylantirish — 200 ms dan 8 ms ga.
>
> **3. Allokatsiya.** Endi Go'ga xos optimallashtirishlar.
>
> **4. Mikro-optimallashtirish.** Eng oxirida, va faqat profil ko'rsatgan joyda.
>
> Bir jamoa `sync.Pool` va `unsafe` bilan uch hafta o'tkazib, endpoint'ni 12% tezlashtirdi. Keyin kimdir bazada indeks yo'qligini payqadi. Indeks qo'shilgach — 40 barobar tezlashdi. Uch haftalik ish besh daqiqalik ishdan ko'ra kam natija berdi.

### 📝 O'zingizni sinang

**Test**

1. `sync.Pool` dagi obyektlar qachon yo'qoladi?
   A) Hech qachon
   B) GC siklida
   C) Pool to'lganda
   D) Timeout bo'yicha

2. Pool'ga qaytarishdan oldin nima qilish shart?
   A) `Close()`
   B) `Reset()` — eski ma'lumotni tozalash
   C) `nil` qilish
   D) Hech narsa

3. `[]Courier` va `[]*Courier` orasidagi GC farqi nima?
   A) Farqi yo'q
   B) `[]*Courier` da GC har pointer'ni kuzatadi, `[]Courier` esa `noscan` bo'lishi mumkin
   C) `[]Courier` sekinroq
   D) `[]*Courier` kamroq xotira oladi

4. PGO qaysi fayl nomini avtomatik topadi?
   A) `profile.pprof`
   B) `default.pgo`
   C) `pgo.profile`
   D) `cpu.prof`

5. Optimallashtirishni qayerdan boshlash kerak?
   A) `sync.Pool` dan
   B) Algoritm va I/O dan
   C) `unsafe` dan
   D) Mikro-optimallashtirishdan

**Amaliy topshiriq**

1. TezYetkaz'ning JSON javob yaratish yo'liga `sync.Pool` qo'shing (`bytes.Buffer` uchun). `-benchmem` bilan oldingi va keyingi natijalarni solishtiring. Keyin ataylab `Reset()` ni olib tashlab, nima bo'lishini ko'ring va `docs/pool-reset.md` da hujjatlashtiring.
2. TezYetkaz uchun PGO'ni to'liq sozlang: yuk bering, CPU profil oling, `default.pgo` qiling, qayta quring va `benchstat` bilan farqni o'lchang. Binar hajmining o'zgarishini ham qayd eting.

**Mulohaza savollari**

1. `sync.Pool` ni GC tozalaydi. Bu qanday holatlarda uni foydasiz qiladi? Muqobil (o'z pool implementatsiyangiz) qanday xatarlarni tug'diradi?
2. PGO "bepul" 2–14% beradi. Nima uchun bu standart holda yoqilmagan va nima uchun har bir loyiha uni ishlatmaydi?
3. Optimallashtirish kodni murakkablashtiradi va o'qishni qiyinlashtiradi. Bu narxni qanday hisoblash kerak? Qaysi optimallashtirishlar "bepul" (murakkablik qo'shmaydigan)?

---

## Xulosa

- Kompilyator **escape analysis** bilan qiymat stack'da qoladimi yoki heap'ga chiqadimi hal qiladi. `go build -gcflags='-m'` bilan ko'ring. Analiz konservativ: isbotlay olmasa — heap.
- Pointer qaytarish, interfeysga solish, closure ushlashi, noma'lum hajmli `make` — asosiy qochish sabablari. `fmt.Println` argumentlarini ham qochiradi, shuning uchun issiq yo'lda undan qoching.
- Allokator uch bosqichli: **`mcache` (qulfsiz, har P uchun) → `mcentral` → `mheap`**. 68 ta o'lcham klassi bor; 113 bayt so'rasangiz 128 olasiz. Struct'ni klass chegarasiga siqish sezilarli xotira tejaydi.
- GC — **concurrent tri-color mark-and-sweep**. Pauzalar odatda bir millisekunddan kam. Write barrier concurrent marking'ning to'g'riligini ta'minlaydi. **Compaction yo'q** — obyektlar ko'chirilmaydi.
- `GOGC=100` (standart) — heap tirik hajmning ikki barobariga yetganda GC. **Go 1.19 dagi `GOMEMLIMIT`** yumshoq xotira limitini qo'shdi va konteynerlarda "ballast" hiylasini keraksiz qildi.
- **Go 1.25 dagi Green Tea GC** (`GOEXPERIMENT=greenteagc`) sahifa asosida ishlab, kesh promahlarini kamaytiradi — pointer'ga boy yuklamalarda 10–40% yaxshilanish.
- Go'da "xotira sizishi" — bu **kerak bo'lmagan havolalar**: cheksiz map, katta massivni ushlab qolgan slice, goroutine leak, to'xtatilmagan ticker, yopilmagan `resp.Body`.
- `pprof` — asosiy diagnostika vositasi. **Profiling endpoint'ini hech qachon ommaviy portda ochmang.** Sizish uchun `inuse_space`, GC bosimi uchun `alloc_space`.
- **Go 1.24 dagi `b.Loop()`** benchmark yozishni soddalashtiradi va kompilyator optimallashtirishidan himoyalaydi. Natijalarni `benchstat` bilan `-count=10` da solishtiring.
- Optimallashtirish tartibi: **algoritm → I/O → allokatsiya → mikro-optimallashtirish.** Teskari tartibda ishlash vaqt isrofi.
- **Go 1.21 dan PGO** (`default.pgo` fayli) hech qanday kod o'zgarishisiz 2–14% tezlik beradi.

---

## 🏁 Modul yakuniy sinovi

**Test**

1. `func f() *Order { o := Order{}; return &o }` da `o` qayerda yashaydi?
   A) Stack
   B) Heap
   C) Registr
   D) BSS

2. Escape analysis natijasini qaysi buyruq ko'rsatadi?
   A) `go vet -escape`
   B) `go build -gcflags='-m'`
   C) `go tool pprof`
   D) `go run -escape`

3. 100 bayt so'ralganda allokator qancha beradi?
   A) 100
   B) 112
   C) 128
   D) 96

4. Tri-color GC'da write barrier nima uchun kerak?
   A) Yozishni tezlashtirish
   B) Concurrent marking paytida tirik obyekt yo'qolib qolmasligi uchun
   C) Race'ni oldini olish
   D) Stack himoyasi

5. `GOMEMLIMIT` dan oshib ketilsa nima bo'ladi?
   A) Panic
   B) Dastur o'ldiriladi
   C) GC uzluksiz ishlaydi (yumshoq limit)
   D) Allokatsiya rad etiladi

6. Xotira sizishini qidirayotganda qaysi pprof ko'rsatkichi kerak?
   A) `alloc_space`
   B) `inuse_space`
   C) `flat`
   D) `cum`

7. `[]Courier` `[]*Courier` dan GC uchun nimasi bilan arzon?
   A) Kichikroq
   B) Pointer'siz bo'lsa `noscan` — GC skanerlamaydi
   C) Stack'da yashaydi
   D) Kamroq element

8. `sync.Pool` dan olingan obyektni qaytarishdan oldin nima qilish kerak?
   A) `Close()`
   B) `Reset()`
   C) `nil` qilish
   D) Hech narsa

9. Go 1.24 dagi `b.Loop()` qaysi muammoni yechadi?
   A) Benchmark sekinligini
   B) `ResetTimer` unutilishi va kompilyatorning sikl tanasini olib tashlashi
   C) Parallel benchmark'larni
   D) Xotira o'lchashni

10. PGO qanday optimallashtirishlar qiladi?
    A) Faqat inlining
    B) Agressiv inlining, devirtualizatsiya, kod joylashuvi
    C) GC sozlash
    D) Allokatorni o'zgartirish

**Mini-loyiha**

TezYetkaz uchun **to'liq performance auditi** o'tkazing va hujjatlashtiring.

1. **Profiling infratuzilmasi:**
   - `localhost:6060` da alohida ServeMux bilan pprof endpoint'lari
   - `runtime.SetBlockProfileRate` va `SetMutexProfileFraction` sozlanadigan qilib
   - `/metrics` endpoint'i: `NumGoroutine`, `HeapAlloc`, `HeapSys`, `NumGC`, `GCCPUFraction`, `PauseTotalNs`
   - Flight Recorder (Go 1.25) — 500 ms dan uzoq so'rov bo'lganda trace saqlansin

2. **Yuk generatori:**
   Alohida dastur yozing yoki `hey`/`wrk` ishlating. TezYetkaz'ga 60 soniya davomida 500 RPS bering.

3. **Audit (`docs/performance-audit.md`):**
   - CPU profil: eng ko'p vaqt yeyayotgan 5 ta funksiya, flame graph tahlili
   - Heap profil (`inuse_space` va `alloc_space`): eng ko'p allokatsiya qiladigan 5 ta joy
   - Goroutine profil: yuk paytida va yukdan keyin — leak bormi?
   - Block va mutex profillari: kontensiya qayerda?
   - Escape analysis: `-gcflags='-m'` chiqishida sizni hayron qoldirgan 3 ta qochish

4. **Optimallashtirish (kamida 5 ta):**
   Har biri uchun: muammo, yechim, `benchstat` bilan oldin/keyin raqamlari. Kamida bittasi algoritm darajasida, bittasi allokatsiya darajasida bo'lsin.

5. **GC sozlash:**
   - `GOGC` ni 50/100/200/400 da o'lchang
   - `GOMEMLIMIT` ni qo'ying va OOM'ga qarshi himoyani tekshiring (ataylab ko'p xotira ishlatib ko'ring)
   - `GOEXPERIMENT=greenteagc` bilan qurib, farqni o'lchang
   - O'z xizmatingiz uchun tavsiya etilgan sozlamani asoslang

6. **PGO:**
   Yuk ostidan profil oling, `default.pgo` qiling, qayta quring, `benchstat` bilan farqni ko'rsating. Binar hajmi va kompilyatsiya vaqti qanday o'zgardi?

Yakuniy hujjat kamida shu bo'limlarni o'z ichiga olsin va har bir da'vo raqam bilan tasdiqlansin. "Tezlashdi" degan gap yaramaydi — "2.96 ms dan 0.02 ms ga, p=0.000" yaraydi.
