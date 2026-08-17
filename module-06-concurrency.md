# Modul 6 — Concurrency: goroutine, channel, scheduler

Buni har bir Go dasturchisi bir marta boshdan kechiradi.

Kod ishlaydi. Testlar yashil. Lokal mashinada minglab marta ishga tushirdingiz — hech qanday muammo. Production'ga chiqarasiz. Uch kun jim. Keyin, payshanba kuni soat 19:15 da, buyurtmalar hisoblagichi noto'g'ri raqam ko'rsata boshlaydi. Restart qilasiz — tuzaladi. Ertasiga yana takrorlanadi.

Log'da hech narsa yo'q. Xato yo'q. Panic yo'q. Shunchaki raqam noto'g'ri.

Bu — **race condition**. Ikkita goroutine bir xotiraga bir vaqtda tegdi va natija aniqlanmagan bo'lib qoldi. Sizning noutbukingizda 8 yadro bor va yuk kichik — race deyarli hech qachon yuz bermaydi. Production serverida 32 yadro va sekundiga 3000 so'rov — u har necha soatda bir marta yuz beradi.

Bu modul Go'ning eng kuchli va eng xavfli qismi haqida. Kuchli — chunki concurrency Go'da boshqa tillardagidan ancha oson. Xavfli — aynan shu osonlik tufayli: `go` deb yozish juda arzon, oqibatlarini o'ylash esa qimmat.

---

## 6.1 Goroutine — nima uchun million dona ochish mumkin

Restoranda ishlaysiz. Har bir buyurtma uchun alohida oshpaz yollash — bu **thread** modeli: qimmat, cheklangan, har biri o'z ish joyini talab qiladi. Bitta oshpaz o'nta idishni navbatma-navbat boshqarishi — bu **goroutine** modeli: bittasi kutayotganda (suv qaynashini), oshpaz boshqasiga o'tadi.

```go
package main

import (
	"fmt"
	"time"
)

func kuryerYuboradi(id int) {
	fmt.Printf("Kuryer %d yo'lga chiqdi\n", id)
	time.Sleep(100 * time.Millisecond)
	fmt.Printf("Kuryer %d yetkazdi\n", id)
}

func main() {
	for i := 1; i <= 3; i++ {
		go kuryerYuboradi(i)
	}

	fmt.Println("Barcha kuryerlar yuborildi")
	time.Sleep(200 * time.Millisecond)   // vaqtincha yechim, keyin tuzatamiz
	fmt.Println("main tugadi")
}
```

```
Barcha kuryerlar yuborildi
Kuryer 3 yo'lga chiqdi
Kuryer 1 yo'lga chiqdi
Kuryer 2 yo'lga chiqdi
Kuryer 1 yetkazdi
Kuryer 3 yetkazdi
Kuryer 2 yetkazdi
main tugadi
```

Uch narsaga e'tibor bering.

**Birinchidan, tartib tasodifiy.** Har ishga tushirishda boshqacha bo'lishi mumkin. Goroutine'lar qaysi tartibda ishlashi hech qachon kafolatlanmaydi.

**Ikkinchidan, `main` birinchi chiqdi.** `go` chaqiruvi darhol qaytadi — u goroutine'ni ishga tushirish uchun navbatga qo'yadi va davom etadi.

**Uchinchidan, `time.Sleep` bor.** Bu **vaqtinchalik yechim va production'da hech qachon ishlatilmasligi kerak.** `main` tugasa, barcha goroutine'lar hech qanday ogohlantirishsiz o'ldiriladi. To'g'ri yechim — `sync.WaitGroup` yoki kanal, ularni pastda ko'ramiz.

### Goroutine qanchalik arzon

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

func main() {
	const n = 1_000_000

	var m1, m2 runtime.MemStats
	runtime.GC()
	runtime.ReadMemStats(&m1)

	t := time.Now()

	var wg sync.WaitGroup
	wg.Add(n)
	for i := 0; i < n; i++ {
		go func() {
			defer wg.Done()
			time.Sleep(50 * time.Millisecond)
		}()
	}

	fmt.Println("Goroutine'lar soni:", runtime.NumGoroutine())
	runtime.ReadMemStats(&m2)
	fmt.Printf("Xotira: %.1f MB (goroutine boshiga ~%d bayt)\n",
		float64(m2.HeapAlloc-m1.HeapAlloc)/1024/1024,
		(m2.HeapAlloc-m1.HeapAlloc)/n)

	wg.Wait()
	fmt.Println("Jami vaqt:", time.Since(t))
}
```

```
Goroutine'lar soni: 1000001
Xotira: 3814.7 MB (goroutine boshiga ~4000 bayt)
Jami vaqt: 1.24s
```

Bir million goroutine. Taxminan 4 GB xotira va bir soniyadan sal ko'proq vaqt. Xuddi shu narsani OS thread'lari bilan qilishga urinsangiz, tizim ancha oldin qulaydi — 1 million × 8 MB = 8 TB stack kerak bo'lardi.

> **🔧 Kapot ostida**
>
> Goroutine nima uchun bunchalik arzon? Uchta sabab bor.
>
> **1. Kichik va o'suvchan stack.** Goroutine 2 KB (Go 1.4 dan beri; undan oldin 8 KB edi) stack bilan boshlanadi. OS thread'i esa 1–8 MB oladi. Stack yetmasa, runtime uni ikki barobar kattaroq joyga **ko'chiradi** va barcha pointer'larni yangilaydi. Bu `morestack` mexanizmi deb ataladi.
>
> Bu ko'chirish mumkin, chunki Go GC barcha pointer'larni aniq biladi (precise GC). C da bunday qilib bo'lmaydi — shuning uchun C'da stack oldindan katta ajratiladi.
>
> **2. Foydalanuvchi maydonidagi scheduler.** Thread almashtirish OS ishi: kernel'ga o'tish, registrlarni saqlash, TLB tozalash — 1–2 mikrosekund. Goroutine almashtirish esa Go runtime ichida bo'ladi: bir necha registr saqlanadi, stack pointer o'zgaradi. ~200 nanosekund, ya'ni **10 barobar tezroq**.
>
> **3. Bloklanish thread'ni band qilmaydi.** Goroutine tarmoqdan o'qishda bloklansa, runtime uni thread'dan yechib oladi va o'sha thread'ga boshqa goroutine beradi. Fayl operatsiyasi yoki tizim chaqiruvida esa runtime yangi thread yaratadi. Siz buni ko'rmaysiz.
>
> `runtime.Stack` va `runtime.NumGoroutine` bilan holatni kuzatish mumkin. Production'da `/debug/pprof/goroutine` endpoint'i eng qimmatli diagnostika vositalaridan biri — u barcha goroutine'larning stack trace'ini beradi.

### `sync.WaitGroup` — to'g'ri kutish

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func kuryerYuboradi(id int) string {
	time.Sleep(time.Duration(id*30) * time.Millisecond)
	return fmt.Sprintf("Kuryer %d yetkazdi", id)
}

func main() {
	var wg sync.WaitGroup
	natijalar := make([]string, 5)

	for i := 1; i <= 5; i++ {
		wg.Add(1)                  // hisoblagichni oshiramiz
		go func() {
			defer wg.Done()        // tugaganda kamaytiramiz
			natijalar[i-1] = kuryerYuboradi(i)
		}()
	}

	wg.Wait()                      // hisoblagich 0 bo'lguncha kutamiz
	for _, r := range natijalar {
		fmt.Println(r)
	}
}
```

```
Kuryer 1 yetkazdi
Kuryer 2 yetkazdi
Kuryer 3 yetkazdi
Kuryer 4 yetkazdi
Kuryer 5 yetkazdi
```

Uchta qoida:

1. **`wg.Add(1)` ni goroutine'ning ichida emas, tashqarisida yozing.** Ichkarida yozsangiz, `wg.Wait()` goroutine ishga tushishidan oldin bajarilishi mumkin va hech nima kutmaydi.
2. **`defer wg.Done()`** — panic bo'lsa ham hisoblagich kamayishi uchun.
3. **`WaitGroup` ni nusxalamang** — funksiyaga uzatsangiz pointer bilan uzating (`go vet` buni tekshiradi).

Har bir goroutine `natijalar` slice'ining **o'z indeksiga** yozayotganiga e'tibor bering — bu race emas, chunki hech kim bir xil xotiraga tegmaydi.

### Go 1.22: sikl o'zgaruvchisi nihoyat tuzatildi

> *Go 1.22+ talab qiladi*

Yuqoridagi kodda `i` ni goroutine ichida to'g'ridan-to'g'ri ishlatdik. **Go 1.21 va undan pastda bu jiddiy bug edi.**

```go
// Go 1.21 va undan pastda:
for i := 1; i <= 3; i++ {
	go func() {
		fmt.Println(i)    // hammasi 4 chiqarardi!
	}()
}
```

Sababi: 1.21 gacha `i` **butun sikl uchun bitta o'zgaruvchi** edi. Barcha goroutine'lar bir xil `i` ga havola qilardi, va ular ishga tushgunicha sikl tugab, `i` 4 bo'lib qolardi.

Yechim har bir Go tutorialida takrorlanardi:

```go
for i := 1; i <= 3; i++ {
	i := i              // "shadow" qilish — g'alati, lekin zarur
	go func() { fmt.Println(i) }()
}

// yoki
for i := 1; i <= 3; i++ {
	go func(i int) { fmt.Println(i) }(i)
}
```

Bu Go tarixidagi **eng ko'p bug keltirgan xatti-harakat** edi. Go jamoasi buni tan oldi va Go 1.22 da tuzatdi: endi `i` **har iteratsiya uchun yangi o'zgaruvchi**.

Bu Go 1 Compatibility Promise'ni buzadimi? Rasman — ha, xatti-harakat o'zgardi. Lekin Go jamoasi katta tahlil o'tkazdi: eski xatti-harakatga tayanadigan to'g'ri kod deyarli mavjud emas, unga tayanadigan kod esa deyarli har doim bug edi. Va o'zgarish `go.mod` dagi `go` versiyasiga bog'langan: `go 1.21` yozilgan modul eski xatti-harakatni saqlaydi, `go 1.22` yozilgani yangisini oladi.

Bu Go'ning versiyalarni boshqarish falsafasining eng yaxshi namunasi: **eski kod buzilmaydi, yangi kod to'g'ri ishlaydi.**

> **⚠️ Amaliyotda**
>
> Bir loyihada Go 1.21 da yozilgan kod bor edi:
>
> ```go
> for _, buyurtma := range buyurtmalar {
>     go func() {
>         yubor(buyurtma.ID)     // hammasi OXIRGI buyurtmani yuborardi
>     }()
> }
> ```
>
> 50 ta buyurtma o'rniga bitta buyurtma 50 marta yuborilardi. Bu SMS xizmatida chiqdi: bitta mijoz 50 ta bir xil SMS oldi, qolgan 49 tasi hech narsa olmadi.
>
> Go 1.22 ga o'tgandan keyin bu sinf bug'lar butunlay yo'qoldi. Lekin ehtiyot bo'ling: **`go.mod` dagi `go` qatorini ham yangilash kerak.** Faqat Go toolchain'ini yangilash yetarli emas — agar `go.mod` da `go 1.21` yozilgan bo'lsa, kompilyator eski semantikani saqlaydi.
>
> Loyihangiz 1.22 dan pastda qolsa, `go vet` ning `loopclosure` tekshiruvi bu xatolarning bir qismini topadi.

### 📝 O'zingizni sinang

**Test**

1. Goroutine boshlang'ich stack o'lchami qancha?
   A) 2 KB
   B) 64 KB
   C) 1 MB
   D) 8 MB

2. `go f()` chaqirilganda nima bo'ladi?
   A) `f` bajarilib tugaguncha kutiladi
   B) `f` navbatga qo'yiladi, chaqiruvchi darhol davom etadi
   C) Yangi OS thread yaratiladi
   D) `f` sinxron bajariladi

3. `main` funksiyasi tugaganda ishlab turgan goroutine'lar nima bo'ladi?
   A) Tugashini kutadi
   B) Ogohlantirishsiz o'ldiriladi
   C) Fon rejimida davom etadi
   D) Panic

4. `wg.Add(1)` ni qayerda yozish kerak?
   A) Goroutine ichida
   B) Goroutine ishga tushirilishidan oldin
   C) `wg.Wait()` dan keyin
   D) Ahamiyatsiz

5. Go 1.22 da sikl o'zgaruvchisi bilan nima o'zgardi?
   A) Sikl tezlashdi
   B) Har iteratsiya uchun yangi o'zgaruvchi yaratiladigan bo'ldi
   C) `range` yangi sintaksis oldi
   D) Hech narsa

**Amaliy topshiriq**

1. TezYetkaz uchun `BarchaKuryerlarniXabardorQil(kuryerlar []Courier, xabar string)` funksiyasini yozing — har bir kuryerga parallel xabar yuborsin, `sync.WaitGroup` bilan hammasini kutsin, va har birining natijasini (muvaffaqiyat/xato) yig'ib qaytarsin.
2. 1000, 10 000, 100 000 va 1 000 000 goroutine ochib, har birida `runtime.NumGoroutine()` va `runtime.ReadMemStats` bilan xotira sarfini o'lchang. Natijani `docs/goroutine-cost.md` da jadval qilib yozing va goroutine boshiga o'rtacha xotirani hisoblang.

**Mulohaza savollari**

1. Goroutine arzon bo'lgani uchun `go` yozish oson. Bu qanday yangi muammolar sinfini keltirib chiqaradi? (Goroutine leak haqida o'ylang.)
2. Go 1.22 dagi sikl o'zgaruvchisi o'zgarishi rasman kompatibillikni buzadi. Go jamoasi bunga qanday asos topdi va bu qaror to'g'rimi?
3. Stack ko'chirish (`morestack`) uchun runtime barcha pointer'larni bilishi kerak. Bu Go'ning qaysi boshqa imkoniyatlarini cheklaydi?

---

## 6.2 Channel — goroutine'lar orasidagi ko'prik

Go'ning mashhur shiori: *"Xotirani bo'lishib aloqa qilmang — aloqa qilib xotirani bo'lishing."*

Kanal — goroutine'lar orasida qiymat uzatish uchun tipli truba.

```go
package main

import "fmt"

func main() {
	// Buferlanmagan kanal
	kanal := make(chan string)

	go func() {
		kanal <- "Buyurtma qabul qilindi"   // yuborish
	}()

	xabar := <-kanal                        // qabul qilish
	fmt.Println(xabar)
}
```

```
Buyurtma qabul qilindi
```

**Buferlanmagan kanal sinxron.** Yuboruvchi qabul qiluvchi tayyor bo'lguncha kutadi, qabul qiluvchi esa yuboruvchini kutadi. Bu ikki goroutine orasidagi uchrashuv nuqtasi (rendezvous).

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	kanal := make(chan int)

	go func() {
		fmt.Println("goroutine: yuborishga tayyorlanyapman")
		time.Sleep(500 * time.Millisecond)
		fmt.Println("goroutine: yuboryapman")
		kanal <- 42
		fmt.Println("goroutine: yuborildi")
	}()

	fmt.Println("main: kutyapman")
	v := <-kanal
	fmt.Println("main: oldim ->", v)
}
```

```
main: kutyapman
goroutine: yuborishga tayyorlanyapman
goroutine: yuboryapman
goroutine: yuborildi
main: oldim -> 42
```

### Buferlangan kanal

```go
kanal := make(chan int, 3)   // 3 ta element sig'adi

kanal <- 1   // bloklanmaydi
kanal <- 2   // bloklanmaydi
kanal <- 3   // bloklanmaydi
// kanal <- 4   // BU BLOKLANADI — bufer to'ldi

fmt.Println(len(kanal), cap(kanal))   // 3 3
```

Buferlangan kanal to'lguncha yuborish bloklanmaydi, bo'sh bo'lguncha qabul qilish bloklanmaydi.

Qaysi birini tanlash? Amaliy qoida:

- **Buferlanmagan** — sinxronizatsiya kerak bo'lganda (signal, tugadi-belgisi). Standart tanlov.
- **Buferlangan** — ishlab chiqaruvchi va iste'molchi tezliklari farq qilganda, yoki aniq sondagi natijani yig'ayotganda.

Buferni "tezlik uchun" kattalashtirmang. Katta bufer muammoni yashiradi: iste'molchi sekin bo'lsa, bufer to'lguncha hech kim buni sezmaydi.

### Kanalni yopish va `range`

```go
package main

import "fmt"

func buyurtmaIshlab(n int) <-chan string {
	ch := make(chan string)
	go func() {
		defer close(ch)                  // ishlab chiqaruvchi yopadi
		for i := 1; i <= n; i++ {
			ch <- fmt.Sprintf("ORD-%03d", i)
		}
	}()
	return ch
}

func main() {
	for b := range buyurtmaIshlab(5) {   // kanal yopilguncha aylanadi
		fmt.Println(b)
	}
	fmt.Println("Hammasi ishlandi")
}
```

```
ORD-001
ORD-002
ORD-003
ORD-004
ORD-005
Hammasi ishlandi
```

Kanal yopilgandan keyin:
- Yozish — **panic**
- O'qish — qolgan elementlar, keyin zero value
- Qayta yopish — **panic**

Yopilganini tekshirish:

```go
v, ochiq := <-ch
if !ochiq {
	fmt.Println("kanal yopilgan")
}
```

**Muhim qoida: kanalni faqat yuboruvchi yopadi.** Qabul qiluvchi yopsa, yuboruvchi yopilgan kanalga yozib panic qiladi. Bir nechta yuboruvchi bo'lsa, ular ustidan `WaitGroup` bilan turuvchi alohida goroutine yopadi.

### Yo'nalishli kanallar

```go
func ishlabChiqaruvchi(out chan<- int)  { out <- 1 }    // faqat yozish
func istemolchi(in <-chan int)          { <-in }        // faqat o'qish
func ikkalasi(ch chan int)              { }             // ikkalasi ham
```

Bu kompilyator darajasidagi hujjatlashtirish. Funksiya imzosidan uning kanal bilan nima qilishini ko'rasiz, va tasodifan noto'g'ri tomondan foydalanish kompilyatsiya xatosi beradi.

> **🔧 Kapot ostida**
>
> Kanal — bu `runtime.hchan` struct'i:
>
> ```go
> type hchan struct {
>     qcount   uint           // buferdagi elementlar soni
>     dataqsiz uint           // bufer o'lchami
>     buf      unsafe.Pointer // aylanma bufer
>     elemsize uint16
>     closed   uint32
>     sendx    uint           // yozish indeksi
>     recvx    uint           // o'qish indeksi
>     recvq    waitq          // kutayotgan qabul qiluvchilar
>     sendq    waitq          // kutayotgan yuboruvchilar
>     lock     mutex
> }
> ```
>
> Kanal — bu mutex bilan himoyalangan aylanma bufer plus ikkita kutuvchi navbat. Ya'ni **sehr yo'q**: bu oddiy ma'lumot strukturasi.
>
> Yuborish operatsiyasi shunday ketadi:
>
> 1. `lock` olinadi.
> 2. `recvq` da kutayotgan goroutine bormi? Bor bo'lsa — **qiymat to'g'ridan-to'g'ri o'sha goroutine'ning stack'iga yoziladi** va u uyg'otiladi. Bufer umuman ishlatilmaydi. Bu muhim optimallashtirish: buferlanmagan kanalda qiymat bir goroutine stack'idan boshqasiga bevosita ko'chadi.
> 3. Kutuvchi yo'q, lekin buferda joy bor — qiymat buferga yoziladi.
> 4. Joy yo'q — joriy goroutine `sendq` ga qo'shiladi va `gopark` bilan uxlatiladi. **Bu OS thread'ini bloklamaydi** — scheduler o'sha thread'ga boshqa goroutine beradi.
>
> Mana shu 4-qadam Go concurrency'sining kaliti. Java'da bloklangan thread — bu bekor turgan OS resursi. Go'da bloklangan goroutine — bu bir necha kilobayt uxlab yotgan xotira, thread esa ishlashda davom etadi.
>
> Narxi: kanal operatsiyasi taxminan 60–100 nanosekund (mutex plus mumkin bo'lgan kontekst almashtirish). Atomik operatsiya ~5 ns. Ya'ni kanal arzon emas — sekundiga million marta qiymat uzatish kerak bo'lsa, boshqa yechim qidiring.

### 📝 O'zingizni sinang

**Test**

1. Buferlanmagan kanalga yozish qachon bloklanadi?
   A) Hech qachon
   B) Qabul qiluvchi tayyor bo'lmaguncha
   C) Bufer to'lganda
   D) Kanal yopilganda

2. Yopilgan kanalga yozsa nima bo'ladi?
   A) Xato qaytadi
   B) Panic
   C) Jimgina e'tiborsiz qoldiriladi
   D) Kanal qayta ochiladi

3. Kanalni kim yopishi kerak?
   A) Qabul qiluvchi
   B) Yuboruvchi
   C) `main`
   D) Ahamiyatsiz

4. `chan<- int` nimani anglatadi?
   A) Faqat o'qish uchun kanal
   B) Faqat yozish uchun kanal
   C) Ikki tomonlama kanal
   D) Buferlangan kanal

5. Buferlanmagan kanalda qiymat qanday uzatiladi?
   A) Bufer orqali
   B) To'g'ridan-to'g'ri qabul qiluvchining stack'iga
   C) Heap orqali
   D) Global o'zgaruvchi orqali

**Amaliy topshiriq**

1. TezYetkaz uchun buyurtma quvuri yozing: `BuyurtmaGeneratori(n int) <-chan Order` → `NarxHisoblovchi(<-chan Order) <-chan Order` → `KuryerTayinlovchi(<-chan Order) <-chan Order`. Har bosqich alohida goroutine'da ishlasin, yo'nalishli kanallar bilan. Oxirgi bosqichni `for range` bilan iste'mol qiling.
2. Buferlangan va buferlanmagan kanallarni benchmark qiling: 1 million element uzating, bufer o'lchamini 0, 1, 10, 100, 1000 qilib o'zgartiring. Natijalarni `docs/channel-buffer.md` da grafik yoki jadval qilib ko'rsating va nima uchun bunday chiqqanini tushuntiring.

**Mulohaza savollari**

1. "Xotirani bo'lishib aloqa qilmang" shiori har doim to'g'rimi? Qaysi holatlarda `sync.Mutex` kanaldan afzalroq?
2. Kanal operatsiyasi ~60–100 ns, atomik operatsiya ~5 ns. Bu farq qanday holatlarda ahamiyatli bo'ladi?
3. Kanalni faqat yuboruvchi yopishi kerak. Bir nechta yuboruvchi bo'lganda bu qanday murakkablik tug'diradi va qanday naqshlar bilan hal qilinadi?

---

## 6.3 `select` — bir nechta kanalni kuzatish

`select` — kanallar uchun `switch`. U bir nechta kanalni kuzatadi va qaysi biri tayyor bo'lsa, o'shanisini bajaradi.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	payme := make(chan string)
	click := make(chan string)

	go func() { time.Sleep(120 * time.Millisecond); payme <- "Payme javob berdi" }()
	go func() { time.Sleep(80 * time.Millisecond); click <- "Click javob berdi" }()

	for i := 0; i < 2; i++ {
		select {
		case m := <-payme:
			fmt.Println(m)
		case m := <-click:
			fmt.Println(m)
		}
	}
}
```

```
Click javob berdi
Payme javob berdi
```

Bir nechta kanal bir vaqtda tayyor bo'lsa, `select` **tasodifiy** birini tanlaydi. Bu ataylab: aks holda birinchi `case` doim ustunlik olib, qolganlari ochlikda qolardi (starvation).

### Timeout — eng ko'p ishlatiladigan naqsh

```go
package main

import (
	"fmt"
	"time"
)

func tashqiXizmat(kechikish time.Duration) <-chan string {
	ch := make(chan string, 1)
	go func() {
		time.Sleep(kechikish)
		ch <- "javob"
	}()
	return ch
}

func sorovYubor(kechikish time.Duration) {
	select {
	case javob := <-tashqiXizmat(kechikish):
		fmt.Println("Muvaffaqiyat:", javob)
	case <-time.After(200 * time.Millisecond):
		fmt.Println("Timeout: xizmat javob bermadi")
	}
}

func main() {
	sorovYubor(50 * time.Millisecond)
	sorovYubor(500 * time.Millisecond)
}
```

```
Muvaffaqiyat: javob
Timeout: xizmat javob bermadi
```

Diqqat: `tashqiXizmat` da kanal **buferlangan** (`make(chan string, 1)`). Bu muhim. Buferlanmagan bo'lsa, timeout bo'lganda goroutine abadiy yuborishga urinib qolib ketardi — **goroutine leak**. Bufer bo'lgani uchun u yozib, tinch tugaydi.

### `default` — bloklanmaydigan operatsiya

```go
select {
case xabar := <-ch:
	fmt.Println("oldim:", xabar)
default:
	fmt.Println("hozircha hech narsa yo'q")
}
```

`default` bo'lsa, `select` hech qachon bloklanmaydi. Bu polling uchun foydali, lekin ehtiyot bo'ling — sikl ichida `default` bilan `select` protsessorni 100% band qiladi (busy loop).

### To'xtatish signali

```go
package main

import (
	"fmt"
	"time"
)

func kuzatuvchi(done <-chan struct{}) {
	tick := time.NewTicker(50 * time.Millisecond)
	defer tick.Stop()

	for {
		select {
		case <-done:
			fmt.Println("kuzatuvchi to'xtadi")
			return
		case t := <-tick.C:
			fmt.Println("tekshiruv:", t.Format("15:04:05.000"))
		}
	}
}

func main() {
	done := make(chan struct{})
	go kuzatuvchi(done)

	time.Sleep(180 * time.Millisecond)
	close(done)                        // yopish — barcha kutuvchilarga signal
	time.Sleep(50 * time.Millisecond)
}
```

```
tekshiruv: 15:04:22.150
tekshiruv: 15:04:22.200
tekshiruv: 15:04:22.250
kuzatuvchi to'xtadi
```

`chan struct{}` — signal kanali. `struct{}` nol bayt egallaydi, ya'ni bu yerda ma'lumot emas, faqat hodisa muhim. `close(done)` esa **barcha** kutuvchilarga bir vaqtda signal beradi — bu yagona qiymat yuborishdan afzal.

Amaliyotda buning o'rniga `context.Context` ishlatiladi (Modul 8 da to'liq ko'ramiz), lekin uning ichida aynan shu mexanizm yotadi.

### 📝 O'zingizni sinang

**Test**

1. `select` da bir nechta case tayyor bo'lsa nima bo'ladi?
   A) Birinchisi tanlanadi
   B) Tasodifiy biri tanlanadi
   C) Hammasi bajariladi
   D) Panic

2. `default` bo'lgan `select` bloklanadimi?
   A) Ha
   B) Yo'q
   C) Faqat buferlanmagan kanalda
   D) Faqat timeout bo'lsa

3. `time.After` bilan timeout qo'yganda goroutine leak nima uchun bo'lishi mumkin?
   A) `time.After` goroutine yaratadi
   B) Ishchi goroutine buferlanmagan kanalga yozishga urinib qolib ketadi
   C) `select` xotira ushlaydi
   D) Bunday muammo yo'q

4. `close(done)` nima qiladi?
   A) Bitta kutuvchiga signal beradi
   B) Barcha kutuvchilarga bir vaqtda signal beradi
   C) Kanalni tozalaydi
   D) Panic qiladi

5. `chan struct{}` nima uchun ishlatiladi?
   A) Struct uzatish uchun
   B) Faqat signal uchun — `struct{}` nol bayt egallaydi
   C) Tezroq ishlaydi
   D) Buferlangan kanal uchun

**Amaliy topshiriq**

1. TezYetkaz uchun `EngTezGateway(ctx, orderID string, summa Tiyin) (string, error)` funksiyasini yozing: u uchta to'lov gateway'iga bir vaqtda so'rov yuborsin va **birinchi muvaffaqiyatli javobni** qaytarsin, qolganlarini bekor qilsin. `select` va timeout ishlating. Goroutine leak bo'lmasligiga alohida e'tibor bering.
2. `Ticker` bilan ishlaydigan monitoring goroutine'i yozing: u har 100 ms da TezYetkaz'ning ochiq buyurtmalar sonini tekshirsin, `done` kanali orqali to'xtatilsin, va to'xtaganda `defer` bilan yakuniy hisobot chiqarsin. Uni 1 soniya ishlatib, keyin to'xtating.

**Mulohaza savollari**

1. `select` tasodifiy tanlaydi. Agar tartib kafolatlangan bo'lsa, qanday muammo tug'ilardi? Sizga aniq ustuvorlik kerak bo'lsa qanday qilasiz?
2. Sikl ichida `default` bilan `select` protsessorni band qiladi. Qachon bu maqbul va qanday muqobillar bor?
3. `close(done)` naqshi va `context.Context` bir xil vazifani bajaradi. Nima uchun `context` standart bo'lib qoldi?

---

## 6.4 `sync` paketi

Kanallar hamma narsa uchun to'g'ri vosita emas. Oddiy hisoblagichni himoyalash uchun kanal ishlatish — bolg'a bilan mix qoqish o'rniga ekskavator ishlatishga o'xshaydi.

### `sync.Mutex`

```go
package main

import (
	"fmt"
	"sync"
)

type Hisoblagich struct {
	mu    sync.Mutex
	qiymat map[string]int64
}

func NewHisoblagich() *Hisoblagich {
	return &Hisoblagich{qiymat: make(map[string]int64)}
}

func (h *Hisoblagich) Oshir(kalit string) {
	h.mu.Lock()
	defer h.mu.Unlock()
	h.qiymat[kalit]++
}

func (h *Hisoblagich) Ol(kalit string) int64 {
	h.mu.Lock()
	defer h.mu.Unlock()
	return h.qiymat[kalit]
}

func main() {
	h := NewHisoblagich()

	var wg sync.WaitGroup
	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			h.Oshir("buyurtmalar")
		}()
	}
	wg.Wait()

	fmt.Println(h.Ol("buyurtmalar"))
}
```

```
1000
```

`Lock()` dan keyin darhol `defer Unlock()` yozing. Bu odat qilingan bo'lsa, `Unlock` ni unutish yoki xato yo'lda o'tkazib yuborish mumkin emas.

**Mutex'ni nusxalamang.** Modul 4 dagi ogohlantirishni eslang: `sync.Mutex` bor tipda doim pointer qabul qilgich ishlating.

### `sync.RWMutex`

O'qish yozishdan ancha ko'p bo'lsa:

```go
type Kesh struct {
	mu    sync.RWMutex
	items map[string]Order
}

func (k *Kesh) Ol(id string) (Order, bool) {
	k.mu.RLock()             // ko'p goroutine bir vaqtda o'qiy oladi
	defer k.mu.RUnlock()
	o, bor := k.items[id]
	return o, bor
}

func (k *Kesh) Qoy(id string, o Order) {
	k.mu.Lock()              // yozish — eksklyuziv
	defer k.mu.Unlock()
	k.items[id] = o
}
```

`RWMutex` faqat o'qish/yozish nisbati katta bo'lganda (masalan 10:1 dan yuqori) foyda beradi. Aks holda oddiy `Mutex` tezroq — `RWMutex` ning ichki hisob-kitobi qimmatroq.

### `sync.Once`

```go
package main

import (
	"fmt"
	"sync"
)

var (
	once sync.Once
	konf *Konfiguratsiya
)

type Konfiguratsiya struct{ DBURL string }

func Konf() *Konfiguratsiya {
	once.Do(func() {
		fmt.Println("konfiguratsiya yuklanmoqda...")
		konf = &Konfiguratsiya{DBURL: "postgres://localhost/tezyetkaz"}
	})
	return konf
}

func main() {
	var wg sync.WaitGroup
	for i := 0; i < 5; i++ {
		wg.Add(1)
		go func() { defer wg.Done(); Konf() }()
	}
	wg.Wait()
	fmt.Println(Konf().DBURL)
}
```

```
konfiguratsiya yuklanmoqda...
postgres://localhost/tezyetkaz
```

Nechta goroutine chaqirsa ham, funksiya **aynan bir marta** bajariladi va qolganlar uning tugashini kutadi.

> *Go 1.21+ da qulayroq shakllari qo'shildi*

```go
var Konf = sync.OnceValue(func() *Konfiguratsiya {
	return &Konfiguratsiya{DBURL: "postgres://localhost/tezyetkaz"}
})

// Xato ham qaytarish kerak bo'lsa:
var DB = sync.OnceValues(func() (*sql.DB, error) {
	return sql.Open("postgres", os.Getenv("DB_URL"))
})

// Faqat yon ta'sir uchun:
var initLog = sync.OnceFunc(func() { slog.SetDefault(...) })
```

Global o'zgaruvchi va `once` ni alohida e'lon qilish kerak emas — hammasi bir joyda.

### `atomic` paketi

Oddiy hisoblagichlar uchun mutex ham ortiqcha:

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

type Statistika struct {
	buyurtmalar atomic.Int64      // Go 1.19+ tipli atomiklar
	xatolar     atomic.Int64
	faol        atomic.Bool
}

func main() {
	var s Statistika
	s.faol.Store(true)

	var wg sync.WaitGroup
	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func(n int) {
			defer wg.Done()
			s.buyurtmalar.Add(1)
			if n%10 == 0 {
				s.xatolar.Add(1)
			}
		}(i)
	}
	wg.Wait()

	fmt.Println("Buyurtmalar:", s.buyurtmalar.Load())
	fmt.Println("Xatolar:", s.xatolar.Load())
	fmt.Println("Faol:", s.faol.Load())
}
```

```
Buyurtmalar: 1000
Xatolar: 100
Faol: true
```

> *Go 1.19 da `atomic.Int64`, `atomic.Bool`, `atomic.Pointer[T]` va boshqa tipli atomiklar qo'shildi*

Ilgari `atomic.AddInt64(&x, 1)` deb yozilardi va `x` ning oddiy `int64` ekanini unutib, uni to'g'ridan-to'g'ri o'qib qo'yish oson edi. Yangi tiplar buni imkonsiz qiladi: `atomic.Int64` ni faqat `Load`/`Store`/`Add`/`CompareAndSwap` orqali ishlatasiz.

Atomik operatsiya ~5 ns, mutex ~25 ns (kontensiyasiz). Faqat bitta sonni oshirayotgan bo'lsangiz — atomik.

### `sync.Map`

Bu maxsus holat uchun. `sync.Map` faqat ikki stsenariyda oddiy `map` + `RWMutex` dan tezroq:

1. Kalit bir marta yoziladi, ko'p marta o'qiladi
2. Turli goroutine'lar turli kalitlar bilan ishlaydi

Boshqa hollarda oddiy `map` + `RWMutex` yaxshiroq va o'qishga osonroq. Bundan tashqari `sync.Map` tipsiz (`any` ishlatadi), ya'ni har murojaatda type assertion kerak.

> *Go 1.24 da `sync.Map` ichki implementatsiyasi HashTrieMap ga almashtirildi — u ko'p holatlarda sezilarli tezroq*

### 📝 O'zingizni sinang

**Test**

1. `Lock()` dan keyin darhol nima yozish kerak?
   A) Ish kodi
   B) `defer Unlock()`
   C) `Unlock()`
   D) `return`

2. `RWMutex` qachon `Mutex` dan afzal?
   A) Har doim
   B) O'qish yozishdan ancha ko'p bo'lganda
   C) Yozish ko'p bo'lganda
   D) Hech qachon

3. `sync.Once.Do(f)` ni 100 goroutine chaqirsa, `f` necha marta bajariladi?
   A) 100
   B) 1
   C) Tasodifiy
   D) 0

4. `atomic.Int64` ning oddiy `int64` + atomik funksiyalardan afzalligi nima?
   A) Tezroq
   B) Tasodifan atomik bo'lmagan murojaatni imkonsiz qiladi
   C) Ko'proq operatsiya qo'llaydi
   D) Xotira tejaydi

5. `sync.Map` qachon ishlatiladi?
   A) Har doim map o'rniga
   B) Kalit bir marta yozilib ko'p o'qilganda yoki turli goroutine'lar turli kalitlar bilan ishlaganda
   C) Kichik map'lar uchun
   D) Faqat `string` kalitlar uchun

**Amaliy topshiriq**

1. TezYetkaz uchun concurrency-safe `Metrika` tipini yozing: `atomic.Int64` bilan buyurtmalar, muvaffaqiyatli to'lovlar, rad etilgan to'lovlar, o'rtacha javob vaqti (jami va son orqali). `Snapshot() MetrikaSnapshot` metodi barcha qiymatlarni bir vaqtda o'qisin. 10 000 goroutine bilan sinab ko'ring.
2. Bir xil vazifani uch usulda amalga oshiring: `map` + `Mutex`, `map` + `RWMutex`, `sync.Map`. Uch stsenariyda benchmark qiling: 90% o'qish, 50/50, 90% yozish. Natijalarni `docs/sync-benchmark.md` da jadval qilib yozing va qaysi holatda qaysi biri g'olib ekanini tahlil qiling.

**Mulohaza savollari**

1. `defer mu.Unlock()` funksiya oxirigacha qulfni ushlab turadi. Qachon bu muammo bo'ladi va qanday hal qilinadi?
2. Atomik operatsiyalar mutex'dan besh barobar tez. Nima uchun hamma joyda atomik ishlatib bo'lmaydi?
3. `sync.Map` tipsiz API'ga ega. Generics qo'shilgandan keyin nima uchun u generic qilinmadi? (Kompatibillik haqida o'ylang.)

---

## 6.5 GMP scheduler — kapot ostida

Endi Go concurrency'sining yuragiga tushamiz. Bu bo'limni tushunish shart emas, lekin tushunsangiz, ko'p narsa joyiga tushadi: nima uchun `GOMAXPROCS` muhim, nima uchun cheksiz sikl butun dasturni qotirib qo'yishi mumkin edi, va nima uchun bloklovchi tizim chaqiruvi qimmat.

> **🔧 Kapot ostida**
>
> Go scheduler'ida uchta harf bor:
>
> - **G (Goroutine)** — sizning `go f()` chaqiruvingiz. Uning stack'i, holati va dastur hisoblagichi bor.
> - **M (Machine)** — haqiqiy OS thread'i. Faqat M kod bajara oladi.
> - **P (Processor)** — mantiqiy protsessor, ya'ni "bajarish huquqi". Ularning soni `GOMAXPROCS` ga teng.
>
> Qoida sodda: **G ishlashi uchun M kerak, M ishlashi uchun P kerak.** P lar soni cheklangan, shuning uchun bir vaqtda faqat `GOMAXPROCS` ta goroutine haqiqatan parallel bajariladi.
>
> Har bir P ning **lokal navbati** bor — 256 tagacha goroutine sig'adi. Bundan tashqari umumiy **global navbat** bor.
>
> **Ish o'g'irlash (work stealing).** P ning lokal navbati bo'shab qolsa, u bo'sh turmaydi:
> 1. Global navbatdan oladi
> 2. Tarmoq pollerdan tayyor goroutine'larni tekshiradi
> 3. **Boshqa P dan yarmini o'g'irlaydi**
>
> Aynan shu 3-qadam yukni avtomatik muvozanatlashtiradi. Siz hech narsa sozlamaysiz.
>
> **Bloklanish holatlari:**
>
> - *Kanal/mutex'da bloklanish* — G `gopark` bilan uxlaydi, M darhol boshqa G ni oladi. Juda arzon.
> - *Tarmoq I/O* — G netpoller'ga (`epoll` Linux'da, `kqueue` BSD'da) ro'yxatdan o'tadi va uxlaydi. M bo'shaydi. Ma'lumot kelganda G qayta navbatga qo'yiladi.
> - *Fayl I/O yoki `syscall`* — bu haqiqatan M ni bloklaydi. Runtime 20 mikrosekunddan ko'p kutilsa, P ni M dan ajratib, boshqa M ga beradi (kerak bo'lsa yangisini yaratadi). Shuning uchun `runtime.NumThread` `GOMAXPROCS` dan katta bo'lishi mumkin.
>
> **Preemption tarixi — Go 1.14 dagi muhim tuzatish.**
>
> Go 1.13 va undan pastda scheduler **kooperativ** edi: goroutine faqat "xavfsiz nuqtalarda" (funksiya chaqiruvi, kanal operatsiyasi, allokatsiya) to'xtatilardi. Ya'ni bu kod butun dasturni qotirib qo'yardi:
>
> ```go
> go func() {
>     for {}          // hech qachon funksiya chaqirmaydi
> }()
> ```
>
> `GOMAXPROCS=1` bo'lsa, GC ham ishga tusholmasdi, chunki GC barcha goroutine'lar to'xtashini kutadi. Dastur muzlab qolardi.
>
> Go 1.14 da **asinxron preemption** qo'shildi. Endi runtime signal (`SIGURG`) yuboradi va goroutine'ni istalgan nuqtada to'xtatadi. Sikl 10 ms dan ko'p ishlasa — u majburan to'xtatiladi.
>
> Bu real muammoni yechdi: og'ir hisob-kitob qiladigan goroutine endi GC pauzasini uzaytirmaydi va boshqa goroutine'larni ochlikda qoldirmaydi.

### `GOMAXPROCS`

```go
package main

import (
	"fmt"
	"runtime"
)

func main() {
	fmt.Println("CPU yadrolari:", runtime.NumCPU())
	fmt.Println("GOMAXPROCS:", runtime.GOMAXPROCS(0))   // 0 = faqat o'qish
	fmt.Println("Goroutine'lar:", runtime.NumGoroutine())
}
```

```
CPU yadrolari: 8
GOMAXPROCS: 8
Goroutine'lar: 1
```

Go 1.5 dan beri `GOMAXPROCS` standart holda CPU yadrolari soniga teng.

### Go 1.25: konteynerni tushunadigan `GOMAXPROCS`

> *Go 1.25+ talab qiladi*

Bu Kubernetes'da ishlaydigan har bir Go xizmati uchun muhim yangilik.

Muammo shunda edi: Kubernetes pod'ida `resources.limits.cpu: "2"` deb yozasiz. Lekin node'da 64 yadro bor. Go 1.24 va undan pastda `runtime.NumCPU()` **64** ni qaytarardi, chunki u `/proc/cpuinfo` ni o'qirdi va cgroup cheklovini ko'rmasdi.

Natijada Go 64 ta P yaratardi, 64 ta goroutine'ni parallel ishga tushirishga urinardi, lekin CFS kvota ularni 2 yadrolik vaqtga siqardi. Oqibat: haddan tashqari kontekst almashtirish, CPU throttling, va **kutilganidan sekinroq** ishlash.

Yechim uchun har bir jamoa `uber-go/automaxprocs` kutubxonasini o'rnatardi:

```go
import _ "go.uber.org/automaxprocs"   // faqat yon ta'siri uchun
```

**Go 1.25 dan boshlab bu kerak emas.** Runtime cgroup CPU limitini o'qiydi va `GOMAXPROCS` ni avtomatik moslashtiradi. Bundan tashqari limit ish paytida o'zgarsa (Kubernetes VPA buni qiladi), Go buni ham kuzatib boradi va `GOMAXPROCS` ni yangilaydi.

```bash
# Konteyner ichida, limit 2 yadro:
# Go 1.24: GOMAXPROCS = 64  (noto'g'ri)
# Go 1.25: GOMAXPROCS = 2   (to'g'ri)
```

Qo'lda o'rnatish hali ham mumkin — `GOMAXPROCS` muhit o'zgaruvchisi yoki `runtime.GOMAXPROCS(n)` chaqiruvi avtomatik aniqlashni bekor qiladi.

### 📝 O'zingizni sinang

**Test**

1. GMP modelidagi P nimani anglatadi?
   A) Process
   B) Mantiqiy protsessor — bajarish huquqi
   C) Pointer
   D) Pool

2. P ning lokal navbati bo'sh qolsa nima qiladi?
   A) Uxlaydi
   B) Global navbat, netpoller va boshqa P lardan ish qidiradi
   C) Yangi goroutine yaratadi
   D) Panic

3. Go 1.14 da qanday muhim scheduler o'zgarishi bo'ldi?
   A) `GOMAXPROCS` standart qiymati
   B) Asinxron preemption — signal orqali goroutine'ni istalgan nuqtada to'xtatish
   C) Work stealing
   D) Netpoller

4. Tarmoq I/O da bloklangan goroutine OS thread'ini band qiladimi?
   A) Ha
   B) Yo'q — netpoller'ga ro'yxatdan o'tadi va thread bo'shaydi
   C) Faqat TLS bilan
   D) Faqat `GOMAXPROCS=1` da

5. Go 1.25 da `GOMAXPROCS` bilan nima o'zgardi?
   A) Standart qiymat 1 bo'ldi
   B) Konteyner cgroup CPU limitini hisobga oladigan bo'ldi
   C) Olib tashlandi
   D) Faqat qo'lda o'rnatiladigan bo'ldi

**Amaliy topshiriq**

1. CPU-bog'liq vazifani (masalan, katta massivni saralash yoki xesh hisoblash) `GOMAXPROCS` ni 1, 2, 4, 8 va `NumCPU()` qilib o'lchang. Natijalarni `docs/gomaxprocs.md` da grafik ko'rinishida yozing. Chiziqli tezlashuv bormi? Qayerda to'yinish boshlanadi?
2. Go 1.14 gacha bo'lgan muammoni simulyatsiya qiling: `runtime.GOMAXPROCS(1)` qo'ying, cheksiz bo'sh sikl bilan goroutine ishga tushiring va boshqa goroutine ishlaydimi tekshiring. Zamonaviy Go'da nima bo'lishini kuzating va nima uchun shunday ekanini tushuntiring.

**Mulohaza savollari**

1. Work stealing yukni avtomatik muvozanatlashtiradi. Bu qanday holatlarda samarasiz bo'ladi?
2. Asinxron preemption signal orqali ishlaydi. Bu qanday cheklovlar va murakkabliklar keltiradi (masalan, signal'lar bilan ishlaydigan C kutubxonalari bilan)?
3. Konteyner-xabardor `GOMAXPROCS` faqat 2025-yilda qo'shildi, garchi Kubernetes 2015 dan beri mavjud. Nima uchun bunchalik uzoq kutildi va bu vaqt ichida jamoalar qanday zarar ko'rdi?

---

## 6.6 Concurrency naqshlari

Endi amaliy naqshlarga o'tamiz. Bular TezYetkaz kabi real xizmatlarda kundalik ishlatiladi.

### Worker pool — cheklangan parallellik

Eng muhim naqsh. Cheksiz goroutine ochish — bu tashqi xizmatni yiqitish yoki xotirani tugatish yo'li.

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type Job struct {
	OrderID string
	Telefon string
}

type Result struct {
	OrderID string
	Xato    error
}

func ishchi(id int, jobs <-chan Job, results chan<- Result, wg *sync.WaitGroup) {
	defer wg.Done()
	for j := range jobs {
		fmt.Printf("  ishchi %d: %s ishlanmoqda\n", id, j.OrderID)
		time.Sleep(50 * time.Millisecond)   // SMS yuborish simulyatsiyasi
		results <- Result{OrderID: j.OrderID}
	}
}

func main() {
	const ishchilarSoni = 3
	const vazifalarSoni = 9

	jobs := make(chan Job, vazifalarSoni)
	results := make(chan Result, vazifalarSoni)

	var wg sync.WaitGroup
	for i := 1; i <= ishchilarSoni; i++ {
		wg.Add(1)
		go ishchi(i, jobs, results, &wg)
	}

	// Vazifalarni yuborish
	for i := 1; i <= vazifalarSoni; i++ {
		jobs <- Job{OrderID: fmt.Sprintf("ORD-%03d", i)}
	}
	close(jobs)                    // ishchilarga "boshqa vazifa yo'q" deymiz

	// Ishchilar tugashini kutib, natijalar kanalini yopamiz
	go func() {
		wg.Wait()
		close(results)
	}()

	n := 0
	for r := range results {
		n++
		_ = r
	}
	fmt.Println("Jami ishlangan:", n)
}
```

```
  ishchi 1: ORD-001 ishlanmoqda
  ishchi 3: ORD-002 ishlanmoqda
  ishchi 2: ORD-003 ishlanmoqda
  ishchi 1: ORD-004 ishlanmoqda
  ishchi 3: ORD-005 ishlanmoqda
  ishchi 2: ORD-006 ishlanmoqda
  ishchi 1: ORD-007 ishlanmoqda
  ishchi 2: ORD-008 ishlanmoqda
  ishchi 3: ORD-009 ishlanmoqda
Jami ishlangan: 9
```

Diqqat qiling: `close(results)` alohida goroutine ichida, `wg.Wait()` dan keyin. Bu klassik naqsh — bir nechta yuboruvchi bo'lganda kanalni kim yopishi kerakligi muammosini hal qiladi.

### `errgroup` — worker pool'ning zamonaviy shakli

`golang.org/x/sync/errgroup` rasmiy kengaytma paketi va u yuqoridagi boilerplate'ni yo'q qiladi:

```bash
go get golang.org/x/sync
```

```go
package main

import (
	"context"
	"fmt"
	"time"

	"golang.org/x/sync/errgroup"
)

func main() {
	ctx := context.Background()
	g, ctx := errgroup.WithContext(ctx)

	g.SetLimit(3)   // bir vaqtda maksimum 3 ta goroutine

	natijalar := make([]string, 9)

	for i := 0; i < 9; i++ {
		g.Go(func() error {
			select {
			case <-ctx.Done():
				return ctx.Err()
			case <-time.After(50 * time.Millisecond):
			}
			if i == 5 {
				return fmt.Errorf("buyurtma %d da xato", i)
			}
			natijalar[i] = fmt.Sprintf("ORD-%03d ok", i)
			return nil
		})
	}

	if err := g.Wait(); err != nil {
		fmt.Println("Xato:", err)
	}

	for _, r := range natijalar {
		if r != "" {
			fmt.Println(r)
		}
	}
}
```

```
Xato: buyurtma 5 da xato
ORD-000 ok
ORD-001 ok
ORD-002 ok
ORD-003 ok
ORD-004 ok
```

`errgroup` uchta ishni bir vaqtda qiladi: goroutine'larni kutadi, birinchi xatoni saqlaydi, va xato bo'lganda `ctx` ni bekor qilib qolganlariga to'xtash signalini beradi. `SetLimit` esa worker pool vazifasini o'taydi.

Bu Go'da eng ko'p ishlatiladigan tashqi paketlardan biri va uni bilish shart.

### Fan-out / fan-in

```go
package main

import (
	"fmt"
	"sync"
)

func generator(n int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for i := 1; i <= n; i++ {
			out <- i
		}
	}()
	return out
}

func kvadrat(in <-chan int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for v := range in {
			out <- v * v
		}
	}()
	return out
}

// Fan-in: bir nechta kanalni bittaga birlashtirish
func birlashtir(kanallar ...<-chan int) <-chan int {
	out := make(chan int)
	var wg sync.WaitGroup

	for _, ch := range kanallar {
		wg.Add(1)
		go func(c <-chan int) {
			defer wg.Done()
			for v := range c {
				out <- v
			}
		}(ch)
	}

	go func() {
		wg.Wait()
		close(out)
	}()

	return out
}

func main() {
	manba := generator(9)

	// Fan-out: bitta manbadan uchta ishchi
	w1 := kvadrat(manba)
	w2 := kvadrat(manba)
	w3 := kvadrat(manba)

	// Fan-in: uchtasini birlashtirish
	jami := 0
	for v := range birlashtir(w1, w2, w3) {
		jami += v
	}
	fmt.Println("Kvadratlar yig'indisi:", jami)
}
```

```
Kvadratlar yig'indisi: 285
```

### Goroutine leak — eng jimgina bug

```go
// SIZIB KETADIGAN KOD
func natijaOl() int {
	ch := make(chan int)      // buferlanmagan
	go func() {
		ch <- ogirHisob()     // agar hech kim o'qimasa — abadiy bloklanadi
	}()
	return <-ch
}

// Chaqiruvchi timeout bilan:
select {
case v := <-natijaOlKanal():
	return v
case <-time.After(time.Second):
	return 0                  // goroutine ABADIY qoladi
}
```

Timeout bo'lganda hech kim kanaldan o'qimaydi, goroutine esa yozishga urinib turaveradi. Har bir timeout — bitta abadiy goroutine. Sekundiga 100 timeout — soatiga 360 000 goroutine.

Ikkita yechim:

```go
// 1. Buferlangan kanal — yuboruvchi bloklanmaydi
ch := make(chan int, 1)

// 2. Context bilan bekor qilish
func natijaOl(ctx context.Context) (int, error) {
	ch := make(chan int, 1)
	go func() {
		ch <- ogirHisob()
	}()
	select {
	case v := <-ch:
		return v, nil
	case <-ctx.Done():
		return 0, ctx.Err()
	}
}
```

> **⚠️ Amaliyotda**
>
> Goroutine leak'ni topish uchun eng oddiy usul — `runtime.NumGoroutine()` ni monitoringga chiqarish. Sog'lom xizmatda bu raqam yuk bilan birga ko'tarilib, keyin qaytib tushadi. Sizadigan xizmatda esa u faqat o'sadi.
>
> Bir loyihada bu grafik uch kunda 200 dan 180 000 gacha ko'tarildi. Pod xotira limitiga yetib qayta ishga tushardi, keyin yana boshlanardi. Sabab — tashqi API'ga timeout qo'yilgan, lekin ichki goroutine'da context ishlatilmagan.
>
> Aniq joyni topish uchun:
>
> ```bash
> curl 'http://localhost:6060/debug/pprof/goroutine?debug=2' > goroutines.txt
> ```
>
> Bu fayl barcha goroutine'larning stack trace'ini beradi. 180 000 tasining 179 800 tasi bir xil stack'da turgan bo'lsa — muammo aynan o'sha qatorda.
>
> Testda tekshirish uchun `go.uber.org/goleak` kutubxonasi bor:
>
> ```go
> func TestMain(m *testing.M) {
>     goleak.VerifyTestMain(m)
> }
> ```
>
> U har bir testdan keyin qolib ketgan goroutine'larni tekshiradi va testni yiqitadi.

### 📝 O'zingizni sinang

**Test**

1. Worker pool naqshining asosiy maqsadi nima?
   A) Tezlikni oshirish
   B) Parallellik darajasini cheklash
   C) Xotira tejash
   D) Xatolarni ushlash

2. Bir nechta yuboruvchi bo'lgan kanalni kim yopishi kerak?
   A) Har bir yuboruvchi
   B) Qabul qiluvchi
   C) `WaitGroup` bilan hammasini kutgan alohida goroutine
   D) Hech kim

3. `errgroup.WithContext` xato bo'lganda nima qiladi?
   A) Panic
   B) Context'ni bekor qilib, qolgan goroutine'larga to'xtash signalini beradi
   C) Barcha xatolarni yig'adi
   D) Qayta urinadi

4. `g.SetLimit(3)` nima qiladi?
   A) Maksimum 3 ta xatoga ruxsat beradi
   B) Bir vaqtda maksimum 3 ta goroutine ishlaydi
   C) 3 soniya timeout qo'yadi
   D) 3 marta qayta urinadi

5. Goroutine leak'ni qanday aniqlash mumkin?
   A) `go vet`
   B) `runtime.NumGoroutine()` monitoringi va `/debug/pprof/goroutine`
   C) Kompilyator ogohlantirishi
   D) Aniqlab bo'lmaydi

**Amaliy topshiriq**

1. TezYetkaz uchun `XabarYuboruvchi` worker pool'ini yozing: 10 000 ta xabarni 20 ta ishchi bilan yuborsin, har biri xato qaytarishi mumkin, natijalar yig'ilsin. `errgroup` va qo'lda `WaitGroup` versiyalarini ikkalasini ham yozing va kod hajmini solishtiring.
2. Ataylab goroutine sizadigan funksiya yozing va `runtime.NumGoroutine()` bilan o'sishini ko'rsating. Keyin `go.uber.org/goleak` bilan test yozib, u sizishni topishini isbotlang. So'ng context bilan tuzating.

**Mulohaza savollari**

1. Fan-out/fan-in naqshi chiroyli, lekin xatolarni boshqarish qiyin. `errgroup` buni qanday hal qiladi va qanday cheklovlar qoladi?
2. Goroutine leak kompilyator tomonidan aniqlanmaydi. Nima uchun bu statik tahlil uchun qiyin masala?
3. `errgroup` standart kutubxonada emas, `x/sync` da. Nima uchun bunchalik keng ishlatiladigan narsa standart kutubxonaga kiritilmagan?

---

## 6.7 Race condition va `-race` detektori

Endi modulning boshidagi bug'ga qaytamiz.

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	hisoblagich := 0
	var wg sync.WaitGroup

	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			hisoblagich++       // RACE!
		}()
	}
	wg.Wait()

	fmt.Println("Natija:", hisoblagich)
}
```

```
Natija: 947
```

1000 emas, 947. Yoki 983. Yoki ba'zan haqiqatan 1000. Har ishga tushirishda boshqacha.

Sababi: `hisoblagich++` bitta amal emas, uchta:

```
1. hisoblagich ni xotiradan registrga o'qish
2. registrda 1 qo'shish
3. registrni xotiraga qaytarib yozish
```

Ikki goroutine 1-qadamni bir vaqtda bajarsa, ikkalasi ham `500` ni o'qiydi, ikkalasi ham `501` yozadi. Bitta oshirish yo'qoladi.

### `-race` detektori

Go'ning eng qimmatli vositalaridan biri:

```bash
go run -race main.go
```

```
==================
WARNING: DATA RACE
Read at 0x00c000012028 by goroutine 8:
  main.main.func1()
      /home/user/tezyetkaz/main.go:16 +0x44

Previous write at 0x00c000012028 by goroutine 7:
  main.main.func1()
      /home/user/tezyetkaz/main.go:16 +0x5a

Goroutine 8 (running) created at:
  main.main()
      /home/user/tezyetkaz/main.go:14 +0x9c
==================
Natija: 991
Found 1 data race(s)
exit status 66
```

Detektor aniq ko'rsatib turibdi: qaysi qatorda, qaysi ikki goroutine, va ular qayerda yaratilgan.

**Tuzatish uchun uch yo'l:**

```go
// 1. Atomik
var hisoblagich atomic.Int64
hisoblagich.Add(1)

// 2. Mutex
var mu sync.Mutex
mu.Lock()
hisoblagich++
mu.Unlock()

// 3. Kanal orqali yig'ish
natijalar := make(chan int, 1000)
// har goroutine natijalar <- 1 yozadi, keyin bittasi yig'adi
```

> **⚠️ Amaliyotda**
>
> Race detektori haqida uchta muhim narsani bilish kerak.
>
> **Birinchidan, u faqat haqiqatan sodir bo'lgan race'ni topadi.** Kod race'ga moyil bo'lsa-yu, testda ikki goroutine bir vaqtda tegmasa — detektor jim turadi. Shuning uchun `-race` bilan testlarni **ko'p marta** va **real yuk bilan** ishlatish kerak:
>
> ```bash
> go test -race -count=10 ./...
> ```
>
> **Ikkinchidan, u qimmat.** Dastur 2–20 barobar sekinlashadi va 5–10 barobar ko'proq xotira ishlatadi. Shuning uchun production'da ishlatilmaydi.
>
> **Uchinchidan — va bu eng muhimi — uni CI'da majburiy qiling.** Bir kompaniyada `-race` faqat "shubhali" o'zgarishlarda ishlatilardi. Uch oydan keyin CI'ga doimiy qo'shishdi va **birinchi ishga tushirishdayoq 11 ta mavjud race topildi**, ularning ikkitasi to'lov mantig'ida edi.
>
> Race'lar hech qachon "o'zidan" chiqmaydi. Ular jimgina noto'g'ri ma'lumot yozadi va oylab sezilmaydi.

### Race qayerda yashirinadi

Eng ko'p uchraydigan joylar:

**1. Bo'lishilgan map yoki slice:**
```go
kesh := map[string]Order{}
go func() { kesh["a"] = o }()    // parallel yozish
go func() { _ = kesh["b"] }()    // fatal error: concurrent map read and map write
```

Map'da race odatda `fatal error` beradi va uni `recover` bilan ushlab bo'lmaydi — runtime ataylab shunday qilgan, chunki buzilgan map bilan davom etish xavfliroq.

**2. Struct maydonlari:**
```go
type Kuryer struct{ Band bool }
go func() { k.Band = true }()
go func() { fmt.Println(k.Band) }()
```

**3. Closure ushlagan o'zgaruvchilar** — eng yashirin holat.

**4. Interfeys yoki slice header'ini yozish** — 16/24 baytlik yozish atomik emas, ya'ni yarim yangilangan qiymat o'qilishi mumkin.

### 📝 O'zingizni sinang

**Test**

1. `hisoblagich++` nechta mashina amalidan iborat?
   A) 1
   B) 2
   C) 3 (o'qish, qo'shish, yozish)
   D) 4

2. `-race` detektori qanday ishlaydi?
   A) Statik tahlil
   B) Haqiqatan sodir bo'lgan parallel murojaatlarni runtime'da kuzatadi
   C) Kompilyator ogohlantirishlari
   D) Test coverage'ga qaraydi

3. `-race` bilan dastur qancha sekinlashadi?
   A) Sezilmaydi
   B) 10-20%
   C) 2-20 barobar
   D) 1000 barobar

4. Map'ga parallel yozish nima beradi?
   A) Noto'g'ri qiymat
   B) `fatal error: concurrent map writes` — recover qilib bo'lmaydi
   C) Panic, recover qilish mumkin
   D) Hech narsa

5. `-race` qaysi holatda race'ni topa olmaydi?
   A) Hech qachon
   B) Test paytida ikki goroutine haqiqatan bir vaqtda tegmasa
   C) Mutex ishlatilsa
   D) Atomik operatsiyalarda

**Amaliy topshiriq**

1. TezYetkaz kodingizda ataylab beshta turli race yarating: bo'lishilgan hisoblagich, map'ga parallel yozish, struct maydoni, slice'ga `append`, va closure ushlagan o'zgaruvchi. Har birini `-race` bilan ishga tushirib, chiqishni `docs/race-report.md` da saqlang. Keyin har birini eng mos vosita bilan tuzating (atomik / mutex / kanal) va tanlovingizni asoslang.
2. CI uchun `Makefile` yozing: `make test` `go test -race -count=2 ./...` ni, `make lint` `go vet ./...` ni ishga tushirsin. Ikkalasi ham toza o'tsin.

**Mulohaza savollari**

1. Race detektori faqat sodir bo'lgan race'ni topadi. Bu qanday xavfli holat yaratadi va testlarni qanday yozish kerak?
2. Map'ga parallel yozish `fatal error` beradi va `recover` qilib bo'lmaydi, lekin `int` ga parallel yozish jim buziladi. Nima uchun bu farq?
3. Rust kompilyatsiya paytida data race'larni to'liq oldini oladi. Go bu yo'ldan bormagan. Bu qanday savdo va Go uchun to'g'ri tanlovmi?

---

## 6.8 `testing/synctest` — concurrency testlarining yangi davri

> *Go 1.25+ talab qiladi (1.24 da eksperiment sifatida edi)*

Concurrency kodini test qilish har doim og'riqli bo'lgan. Muammoning ildizi — **vaqt**.

```go
func TestTimeout(t *testing.T) {
	start := time.Now()
	err := Fetch(context.Background(), "http://slow-service")
	if time.Since(start) < 5*time.Second {
		t.Error("timeout ishlamadi")
	}
}
```

Bu test **5 soniya** ishlaydi. Yuzta shunday test — 8 daqiqa CI vaqti. Va ular flaky: sekin CI mashinasida vaqt hisob-kitobi bir necha millisekundga chetga chiqib, test tasodifan yiqiladi.

Go 1.25 `testing/synctest` paketi bilan bu muammoni tubdan yechdi.

```go
package main

import (
	"testing"
	"testing/synctest"
	"time"
)

func TestKechikish(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		start := time.Now()

		done := make(chan struct{})
		go func() {
			time.Sleep(5 * time.Second)   // SOXTA vaqt
			close(done)
		}()

		<-done

		if d := time.Since(start); d != 5*time.Second {
			t.Errorf("kutilgan 5s, olindi %v", d)
		}
	})
}
```

```
=== RUN   TestKechikish
--- PASS: TestKechikish (0.00s)
PASS
```

**0.00 soniya.** Test 5 soniyalik kutishni "boshdan kechirdi", lekin real vaqtda bir zumda tugadi.

Qanday? `synctest.Test` **soxta vaqt bilan izolyatsiyalangan pufak (bubble)** yaratadi. Ichkaridagi barcha goroutine'lar shu pufakka tegishli. Barcha goroutine'lar bloklanganda (kanal, mutex, `time.Sleep` da) — pufak "qotgan" deb hisoblanadi va soxta soat darhol keyingi taymer nuqtasiga siljiydi.

Natijada:

- Testlar **darhol** tugaydi
- Vaqt hisob-kitoblari **aniq** — `time.Since(start)` roppa-rosa `5s` qaytardi, `5.0003s` emas
- Flaky test yo'q — determinizm to'liq

Ikkinchi funksiya — `synctest.Wait()`:

```go
func TestIshchiPool(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		var hisob atomic.Int64

		for i := 0; i < 10; i++ {
			go func() {
				time.Sleep(100 * time.Millisecond)
				hisob.Add(1)
			}()
		}

		synctest.Wait()   // pufakdagi barcha goroutine bloklangunicha kutamiz

		if hisob.Load() != 0 {
			t.Error("hali hech biri tugamagan bo'lishi kerak edi")
		}

		time.Sleep(150 * time.Millisecond)
		synctest.Wait()

		if got := hisob.Load(); got != 10 {
			t.Errorf("kutilgan 10, olindi %d", got)
		}
	})
}
```

`synctest.Wait()` barcha goroutine'lar bloklangunicha kutadi. Bu `time.Sleep(200 * time.Millisecond)` deb "umid qilib kutish" o'rniga **aniq** sinxronizatsiya beradi.

**Nimalarni test qilish oson bo'ldi:**

- Timeout va retry mantig'i
- Rate limiter va circuit breaker
- Kesh TTL va eviction
- Graceful shutdown
- Ticker'ga asoslangan fon vazifalari
- Context bekor qilish zanjirlari

**Cheklovlar:** pufak ichida haqiqiy tarmoq I/O yoki fayl operatsiyasi qilib bo'lmaydi (ular pufakdan tashqarida bloklanadi va soxta vaqt siljimay qoladi). Ya'ni bu birlik testlar (unit test) uchun vosita, integratsiya testlari uchun emas.

> **🔧 Kapot ostida**
>
> `synctest` pufagi qanday ishlaydi?
>
> Har bir pufak o'z **soxta soati** va o'z goroutine'lar to'plamiga ega. `synctest.Test` ichida yaratilgan har bir goroutine avtomatik ravishda pufakka a'zo bo'ladi (va uning bolalari ham).
>
> Runtime pufakdagi goroutine'larning holatini kuzatadi. Barchasi "durably blocked" holatiga o'tganda — ya'ni faqat pufak ichidagi hodisa ularni uyg'ota oladigan holatda (kanal, mutex, `time.Sleep`, `select`) — soxta soat oldinga siljiydi va navbatdagi taymer ishga tushadi.
>
> "Durably blocked" ta'rifi muhim. Agar goroutine tarmoqdan o'qishda bloklansa, u pufakdan tashqaridagi hodisani kutyapti — bu **durable emas**, va soat siljimaydi. Shuning uchun haqiqiy I/O pufakda ishlamaydi.
>
> Bu Go 1.24 da `GOEXPERIMENT=synctest` ostida chiqdi, jamoa fikr-mulohazasidan keyin API o'zgardi (`synctest.Run` → `synctest.Test`), va 1.25 da barqarorlashdi. API'ning ehtiyotkorlik bilan pishitilishi Go jamoasining odatiy yondashuvi — kompatibillik va'dasi tufayli xato API'ni keyin tuzatib bo'lmaydi.

### 📝 O'zingizni sinang

**Test**

1. `testing/synctest` qaysi versiyada barqarorlashdi?
   A) 1.22
   B) 1.23
   C) 1.24
   D) 1.25

2. `synctest.Test` ichida `time.Sleep(5 * time.Second)` real qancha vaqt oladi?
   A) 5 soniya
   B) Deyarli nol
   C) 1 soniya
   D) Kompilyatsiya xatosi

3. Soxta soat qachon oldinga siljiydi?
   A) Har millisekundda
   B) Pufakdagi barcha goroutine'lar durably blocked bo'lganda
   C) `synctest.Wait()` chaqirilganda
   D) Test tugaganda

4. `synctest.Wait()` nima qiladi?
   A) 1 soniya kutadi
   B) Pufakdagi barcha goroutine'lar bloklangunicha kutadi
   C) Testni to'xtatadi
   D) Soatni orqaga suradi

5. Pufak ichida nima ishlamaydi?
   A) Kanallar
   B) Mutex
   C) Haqiqiy tarmoq I/O
   D) `time.Ticker`

**Amaliy topshiriq**

1. TezYetkaz'ning retry mantig'ini yozing: `RetryBilan(ctx, urinishlar int, kechikish time.Duration, f func() error) error` — eksponensial backoff bilan. Uni `synctest` bilan test qiling: 5 urinish, har biri 2 barobar uzunroq kutish, jami kutish vaqti aniq hisoblansin. Test 0.00s da o'tsin.
2. TTL keshini `synctest` bilan test qiling: element qo'ying, TTL o'tishini soxta vaqtda simulyatsiya qiling, elementning yo'qolganini tekshiring. Keyin xuddi shu testni `synctest` siz yozing va CI vaqtini solishtiring.

**Mulohaza savollari**

1. Soxta vaqt testlarni tezlashtiradi va determinizm beradi. Bu qanday xatolarni **yashirib** qo'yishi mumkin?
2. `synctest` haqiqiy I/O bilan ishlamaydi. Bu qanday test strategiyasini talab qiladi — kodni qanday tuzish kerak?
3. Go jamoasi `synctest` API'sini 1.24 da eksperiment qilib chiqarib, 1.25 da o'zgartirdi. Bu yondashuv Go 1 Compatibility Promise bilan qanday bog'liq va nima uchun muhim?

---

## Xulosa

- **Goroutine 2 KB stack bilan boshlanadi** va kerak bo'lganda o'sadi. Foydalanuvchi maydonidagi scheduler almashtirishni thread'dan ~10 barobar tez qiladi. Million goroutine ochish mumkin.
- `main` tugasa barcha goroutine'lar o'ldiriladi. `time.Sleep` bilan kutish — vaqtinchalik hiyla; to'g'ri vosita `sync.WaitGroup` yoki kanal.
- **Go 1.22 sikl o'zgaruvchisini tuzatdi**: endi har iteratsiya uchun yangi o'zgaruvchi. Bu Go tarixidagi eng ko'p bug keltirgan xatti-harakat edi. `go.mod` dagi `go` qatorini yangilashni unutmang.
- Kanal — tipli truba. Buferlanmagan sinxron (rendezvous), buferlangan esa to'lguncha bloklanmaydi. **Faqat yuboruvchi yopadi.** Yo'nalishli kanallar (`chan<-`, `<-chan`) kompilyator darajasida hujjatlashtirish beradi.
- `select` bir nechta kanalni kuzatadi va tayyorlaridan **tasodifiy** birini tanlaydi. `time.After` bilan timeout, `close(done)` bilan barcha kutuvchilarga signal.
- `sync.Mutex` (`defer Unlock` bilan), `RWMutex` (o'qish ko'p bo'lganda), `Once`/`OnceValue` (bir martalik ishga tushirish), `atomic` tiplari (Go 1.19 dan) — har birining o'z o'rni bor.
- **GMP scheduler**: G goroutine, M OS thread, P bajarish huquqi. Work stealing yukni avtomatik muvozanatlashtiradi. Go 1.14 dagi asinxron preemption cheksiz siklning dasturni qotirishini yo'q qildi.
- **Go 1.25 dan `GOMAXPROCS` konteyner cgroup limitini hisobga oladi** — Kubernetes'da `automaxprocs` kutubxonasi endi kerak emas.
- Worker pool parallellikni cheklaydi. `errgroup.WithContext` + `SetLimit` bu naqshning zamonaviy va eng qulay shakli.
- **Goroutine leak** — eng jimgina bug. Timeout bo'lganda yozishga urinib qolgan goroutine abadiy qoladi. Yechim: buferlangan kanal yoki context. `runtime.NumGoroutine()` ni monitoringga chiqaring.
- **`-race` ni CI'da majburiy qiling.** U faqat haqiqatan sodir bo'lgan race'ni topadi, shuning uchun `-count` bilan ko'p marta ishlating.
- **Go 1.25 dagi `testing/synctest`** soxta vaqt bilan concurrency testlarini bir zumda va deterministik qiladi. Timeout, retry, TTL, graceful shutdown — barchasi endi oson test qilinadi.

---

## 🏁 Modul yakuniy sinovi

**Test**

1. `go f()` dan keyin `main` darhol tugasa nima bo'ladi?
   A) `f` tugashini kutadi
   B) `f` o'ldiriladi
   C) Panic
   D) `f` fon rejimida qoladi

2. Buferlanmagan kanalda qiymat qayerdan qayerga ko'chadi?
   A) Yuboruvchi stack → bufer → qabul qiluvchi stack
   B) Yuboruvchi stack → to'g'ridan-to'g'ri qabul qiluvchi stack
   C) Heap orqali
   D) Global xotira orqali

3. `close(ch)` dan keyin `<-ch` nima qaytaradi?
   A) Panic
   B) Qolgan elementlar, keyin zero value
   C) `nil`
   D) Abadiy bloklanadi

4. `select` da hech bir case tayyor bo'lmasa va `default` yo'q bo'lsa?
   A) Panic
   B) Bloklanadi
   C) Birinchi case bajariladi
   D) Darhol qaytadi

5. `wg.Add(1)` ni goroutine ichida yozsa nima bo'lishi mumkin?
   A) Hech narsa, ishlaydi
   B) `wg.Wait()` goroutine boshlanishidan oldin bajarilib, hech nima kutmaydi
   C) Panic
   D) Deadlock

6. GMP modelida P lar soni nimaga teng?
   A) Goroutine'lar soniga
   B) `GOMAXPROCS` ga
   C) OS thread'lar soniga
   D) 1

7. Go 1.14 dagi asinxron preemption qaysi muammoni yechdi?
   A) Xotira sizishi
   B) Funksiya chaqirmaydigan cheksiz siklning butun dasturni qotirishi
   C) Deadlock
   D) Race condition

8. Timeout'dan keyin buferlanmagan kanalga yozishga urinayotgan goroutine nima bo'ladi?
   A) Avtomatik to'xtaydi
   B) Abadiy bloklanib qoladi — goroutine leak
   C) Panic qiladi
   D) Xato qaytaradi

9. `-race` detektori nimani topadi?
   A) Barcha potentsial race'larni
   B) Faqat ishga tushirish paytida haqiqatan sodir bo'lgan race'larni
   C) Deadlock'larni
   D) Goroutine leak'larni

10. `synctest.Test` ichida `time.Sleep(1 * time.Hour)` real qancha davom etadi?
    A) 1 soat
    B) 1 daqiqa
    C) Deyarli nol
    D) Timeout xatosi

**Mini-loyiha**

TezYetkaz uchun **concurrent buyurtma ishlash tizimini** yozing. Fayllar: `pipeline.go`, `dispatcher.go`, `metrics.go` va testlar.

1. **Metrika (`metrics.go`):**
   `atomic` tiplari bilan: qabul qilingan, ishlangan, muvaffaqiyatsiz buyurtmalar, o'rtacha ishlash vaqti, faol goroutine'lar soni. `Snapshot()` metodi barcha qiymatlarni bir vaqtda oqilona olsin.

2. **Quvur (`pipeline.go`):**
   To'rt bosqichli, har biri alohida goroutine guruhida:
   - `Qabul(ctx) <-chan Order` — buyurtmalarni generatsiya qiladi
   - `Tekshir(ctx, <-chan Order) (<-chan Order, <-chan error)` — validatsiya
   - `NarxHisobla(ctx, <-chan Order) <-chan Order` — narx hisoblash
   - `KuryerTayinla(ctx, <-chan Order) <-chan Order` — kuryer tanlash
   
   Har bosqichda `select` bilan `ctx.Done()` tekshirilsin. Barcha kanallar to'g'ri yopilsin.

3. **Dispetcher (`dispatcher.go`):**
   - `errgroup` bilan worker pool, `SetLimit` orqali parallellik cheklangan
   - Har bir buyurtma uchun to'lov + SMS parallel ketsin, ikkalasi ham timeout bilan
   - `RetryBilan` funksiyasi — eksponensial backoff bilan qayta urinish
   - Graceful shutdown: `context` bekor qilinganda joriy ishlar tugatilsin, yangilari qabul qilinmasin

4. **Talablar:**
   - `go test -race -count=5 ./...` toza o'tsin
   - `go.uber.org/goleak` bilan har bir testdan keyin goroutine leak tekshirilsin
   - Barcha timeout va retry testlari **`testing/synctest`** bilan yozilsin va 0.05s dan tez o'tsin
   - Hech bir joyda `time.Sleep` sinxronizatsiya uchun ishlatilmasin

5. **Yuk testi (`docs/load-test.md`):**
   - 100 000 buyurtmani 10, 50, 100, 500 ishchi bilan ishlang
   - Har biri uchun: jami vaqt, o'tkazuvchanlik (buyurtma/soniya), maksimal goroutine soni, xotira sarfi
   - `GOMAXPROCS` ni 1, 2, 4, `NumCPU()` qilib ham o'lchang
   - Natijalarni jadval qiling va nima uchun ma'lum bir ishchi sonidan keyin tezlik oshmasligini tushuntiring

Yakuniy talab: kodda hech qanday `time.Sleep` sinxronizatsiya vositasi sifatida ishlatilmasin, va `runtime.NumGoroutine()` yuk tugagandan keyin boshlang'ich qiymatiga qaytsin.
