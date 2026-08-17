# Modul 3 — Slice, map va string: ichki tuzilish

Bir jamoada kuryerlarni saralash funksiyasi bor edi. U kuryerlar ro'yxatini olib, reyting bo'yicha saralab qaytarardi. Ikkinchi funksiya esa xuddi shu ro'yxatni masofa bo'yicha saralardi. Har ikkalasi alohida-alohida to'g'ri ishlardi.

Muammo shu ediki, ikkalasi ham **bir xil xotira** ustida ishlardi. Birinchisi saralaganda, ikkinchisining natijasi jimgina o'zgarib ketardi. Kuryer tayinlash mantig'i buzildi: eng yaqin kuryer o'rniga tasodifiy kuryer tanlanadigan bo'ldi. Buyurtmalar Chilonzordan Sergeliga yuborilardi, kuryer esa Yunusoboddan chiqardi.

Kod ko'rinishidan hech qanday xato yo'q edi. Sabab — Go'da slice nusxalanmaydi, u ostidagi massivga havola qiladi.

Bu modul aynan shu haqda. Slice, map va string — Go'da eng ko'p ishlatiladigan uchta struktura, va ularning har biri sirtidan ko'ringanidan boshqacharoq ishlaydi. Bu modulni tashlab ketmang: kursning qolgan qismidagi ko'p narsa shu yerdan boshlanadi.

---

## 3.1 Massiv va slice — ikki xil narsa

Ko'pchilik Go'da massivni umuman ko'rmaydi, chunki hamma joyda slice ishlatiladi. Lekin farqni bilish shart, aks holda slice'ning xatti-harakati sehrga o'xshab tuyuladi.

**Massiv (array)** — belgilangan uzunlikdagi qiymat. Uzunlik tipning bir qismi.

```go
package main

import "fmt"

func main() {
	var haftaKunlari [7]int
	haftaKunlari[0] = 120  // dushanbadagi buyurtmalar

	oy := [3]string{"yanvar", "fevral", "mart"}
	yil := [...]int{2024, 2025, 2026}  // uzunlikni kompilyator sanaydi

	fmt.Println(len(haftaKunlari), len(oy), len(yil))
	fmt.Printf("%T\n%T\n", oy, yil)

	// Massiv nusxalanadi!
	nusxa := oy
	nusxa[0] = "O'ZGARDI"
	fmt.Println(oy[0], nusxa[0])
}
```

```
7 3 3
[3]string
[3]int
yanvar O'ZGARDI
```

`[3]string` va `[4]string` — bu **butunlay boshqa tiplar**. Biriga mo'ljallangan funksiyaga ikkinchisini uzata olmaysiz. Va massiv tayinlanganda to'liq nusxalanadi.

Aynan shu ikki xususiyat massivni amaliyotda noqulay qiladi. Shuning uchun Go'da **slice** bor.

**Slice** — uzunligi o'zgaruvchan, ostidagi massivga havola qiluvchi struktura.

```go
package main

import "fmt"

func main() {
	// Slice literal
	kuryerlar := []string{"Anvar", "Bobur", "Dilshod"}

	// make bilan
	buyurtmalar := make([]int64, 3)      // len=3, cap=3, hammasi 0
	navbat := make([]string, 0, 100)     // len=0, cap=100

	// nil slice
	var bosh []int

	fmt.Println(len(kuryerlar), cap(kuryerlar))
	fmt.Println(len(buyurtmalar), cap(buyurtmalar))
	fmt.Println(len(navbat), cap(navbat))
	fmt.Println(len(bosh), cap(bosh), bosh == nil)
}
```

```
3 3
3 3
0 100
0 0 true
```

Ikkita yangi tushuncha: `len` — hozir nechta element bor, `cap` — qayta allokatsiyasiz nechtasini sig'dirish mumkin.

`nil` slice bilan ishlash xavfsiz — bu Go'ning yoqimli tomonlaridan biri:

```go
var s []int
fmt.Println(len(s))       // 0
for range s { }           // shunchaki bajarilmaydi
s = append(s, 1)          // ISHLAYDI, append nil bilan ham ishlaydi
fmt.Println(s)            // [1]
```

Shuning uchun funksiyadan bo'sh natija qaytarayotganda `[]int{}` emas, `nil` qaytaring — ikkalasi ham bir xil ishlaydi, lekin `nil` allokatsiya qilmaydi.

### 📝 O'zingizni sinang

**Test**

1. `[3]int` va `[4]int` Go'da qanday munosabatda?
   A) Bir xil tip, uzunligi farq qiladi
   B) Butunlay boshqa tiplar
   C) Ikkinchisi birinchisining kengaytmasi
   D) Ikkalasi ham slice

2. `nusxa := massiv` nima qiladi?
   A) Havola beradi
   B) To'liq nusxa yaratadi
   C) Kompilyatsiya xatosi
   D) Faqat pointer nusxalanadi

3. `make([]string, 0, 100)` da `len` va `cap` nima?
   A) `len=100, cap=100`
   B) `len=0, cap=0`
   C) `len=0, cap=100`
   D) `len=100, cap=0`

4. `var s []int` (nil slice) ga `append` qilsa nima bo'ladi?
   A) Panic
   B) Ishlaydi, yangi slice qaytadi
   C) Kompilyatsiya xatosi
   D) Hech narsa qo'shilmaydi

5. `[...]int{1, 2, 3}` nimani anglatadi?
   A) Slice
   B) Uzunligi kompilyator tomonidan hisoblanadigan massiv
   C) Cheksiz massiv
   D) Xato sintaksis

**Amaliy topshiriq**

1. TezYetkaz uchun `hafta.go` yozing: `[7]int` massivida haftaning har kunidagi buyurtmalar sonini saqlang. Funksiya yozing — u massivni oladi va eng band kunni qaytaradi. Keyin funksiya ichida massivni o'zgartirib ko'ring va tashqaridagi qiymat o'zgarmaganini isbotlang.
2. Bir xil ishni bajaruvchi ikkita funksiya yozing: biri `[100]int` massiv qabul qilsin, ikkinchisi `[]int` slice. Ikkalasini ham 1 million marta chaqirib, `time.Since` bilan vaqtini o'lchang. Farqni `docs/array-vs-slice.md` da tushuntiring.

**Mulohaza savollari**

1. Massivning uzunligi tipning bir qismi ekani qanday afzallik beradi? Qaysi holatlarda massiv slice'dan afzalroq?
2. `nil` slice va bo'sh slice (`[]int{}`) deyarli bir xil ishlaydi. Ular qaysi bitta holatda farq qiladi? (Maslahat: JSON serializatsiyasi haqida o'ylang.)
3. Nima uchun Go dizaynerlari massiv va slice'ni ikki alohida tushuncha qilishgan, boshqa tillardagi kabi bitta "dinamik massiv" o'rniga?

---

## 3.2 Slice header — kapot ostida

Endi eng muhim qismga keldik. Slice'ning xatti-harakatini tushunish uchun uning ichida nima borligini bilish shart.

> **🔧 Kapot ostida**
>
> Slice — bu sehrli narsa emas. Bu 24 baytlik (64-bit tizimda) oddiy struct:
>
> ```go
> type slice struct {
>     array unsafe.Pointer  // ostidagi massivning birinchi elementiga pointer
>     len   int             // hozirgi elementlar soni
>     cap   int             // ostidagi massivda joy
> }
> ```
>
> Ma'lumot slice'ning ichida emas. Ma'lumot **ostidagi massivda** (backing array), slice esa unga qaraydigan "oyna".
>
> Slice'ni funksiyaga uzatganingizda, bu 24 bayt nusxalanadi. `array` pointer'i esa **bir xil manzilni** ko'rsatishda davom etadi. Shuning uchun:
>
> - `s[0] = x` — ostidagi massivni o'zgartiradi, chaqiruvchi ham buni ko'radi
> - `s = append(s, x)` — mahalliy `slice` struct'ining `len` ini o'zgartiradi, chaqiruvchi buni **ko'rmaydi**
>
> Mana shu yerdan Go'dagi eng ko'p uchraydigan chalkashlik boshlanadi.

Buni ko'rib chiqamiz:

```go
package main

import "fmt"

func elementOzgartir(s []int) {
	if len(s) > 0 {
		s[0] = 999
	}
}

func elementQosh(s []int) {
	s = append(s, 777)
	fmt.Println("  funksiya ichida:", s, "len =", len(s))
}

func main() {
	asl := []int{1, 2, 3}

	fmt.Println("boshlanish:", asl)

	elementOzgartir(asl)
	fmt.Println("Ozgartirdan keyin:", asl)

	fmt.Println("Qosh chaqirilmoqda:")
	elementQosh(asl)
	fmt.Println("Qoshdan keyin:", asl, "len =", len(asl))
}
```

```
boshlanish: [1 2 3]
Ozgartirdan keyin: [999 2 3]
Qosh chaqirilmoqda:
  funksiya ichida: [999 2 3 777] len = 4
Qoshdan keyin: [999 2 3] len = 3
```

Bir funksiya asliyatni o'zgartirdi, ikkinchisi yo'q. Ikkalasi ham "slice o'zgartirdi", lekin natija boshqa.

Yechim oddiy: **`append` qilgan funksiya natijani qaytarishi kerak.**

```go
func elementQoshToGri(s []int) []int {
	return append(s, 777)
}

// Chaqirilishi:
asl = elementQoshToGri(asl)
```

Bu standart kutubxonada ham shunday: `append`, `strconv.AppendInt`, `slices.Insert` — barchasi yangi slice qaytaradi.

### Slice'ni kesish (slicing)

```go
package main

import "fmt"

func main() {
	kuryerlar := []string{"Anvar", "Bobur", "Dilshod", "Elyor", "Farrux"}

	fmt.Println(kuryerlar[1:3])   // [1, 3) — 3 kirmaydi
	fmt.Println(kuryerlar[:2])    // boshidan
	fmt.Println(kuryerlar[3:])    // oxirigacha
	fmt.Println(kuryerlar[:])     // to'liq

	qism := kuryerlar[1:3]
	fmt.Printf("qism: %v, len=%d, cap=%d\n", qism, len(qism), cap(qism))
}
```

```
[Bobur Dilshod]
[Anvar Bobur]
[Elyor Farrux]
[Anvar Bobur Dilshod Elyor Farrux]
qism: [Bobur Dilshod], len=2, cap=4
```

**`cap=4` ga e'tibor bering, `2` emas.** Kesilgan slice ostidagi massivning **oxirigacha** ko'ra oladi. `qism` 1-indeksdan boshlandi, massiv 5 elementli, demak 1-dan 4-gacha — 4 ta joy.

Bu esa quyidagi tuzoqni tug'diradi.

### 📝 O'zingizni sinang

**Test**

1. Slice struct'i nechta maydondan iborat?
   A) 1 (pointer)
   B) 2 (pointer, len)
   C) 3 (pointer, len, cap)
   D) 4

2. Funksiya ichida `s[0] = 5` qilinsa, chaqiruvchi buni ko'radimi?
   A) Ha
   B) Yo'q
   C) Faqat pointer bilan uzatilsa
   D) Faqat `cap` yetarli bo'lsa

3. Funksiya ichida `s = append(s, x)` qilinsa, chaqiruvchidagi `len` o'zgaradimi?
   A) Ha, doim
   B) Yo'q, hech qachon
   C) Faqat `cap` yetsa
   D) Tasodifiy

4. `s := []int{1,2,3,4,5}; q := s[1:3]` da `cap(q)` nima?
   A) 2
   B) 3
   C) 4
   D) 5

5. `append` qiladigan funksiya nima qilishi kerak?
   A) Pointer qabul qilishi
   B) Natijani qaytarishi
   C) Global o'zgaruvchi ishlatishi
   D) `copy` chaqirishi

**Amaliy topshiriq**

1. `unsafe` paketidan foydalanib slice header'ini o'zingiz ko'ring: `unsafe.Sizeof(s)`, va `unsafe.SliceData(s)` (Go 1.20+) bilan ostidagi massiv manzilini chiqaring. Ikkita slice yarating — biri ikkinchisidan kesilgan — va ular bir xil manzilni ko'rsatishini isbotlang.
2. TezYetkaz uchun `KuryerQosh(ro'yxat []Courier, yangi Courier) []Courier` funksiyasini yozing va uni to'g'ri (natija qaytarish bilan) va noto'g'ri (qaytarmasdan) versiyada sinab, farqni `docs/slice-append.md` da ko'rsating.

**Mulohaza savollari**

1. Slice header 24 bayt. Katta slice'ni funksiyaga uzatish har doim 24 bayt nusxalash degani. Bu qanday afzallik beradi va qanday chalkashlik tug'diradi?
2. Kesilgan slice ostidagi massivning oxirigacha ko'radi. Nima uchun Go shunday qilgan? Muqobil (cap'ni kesish uzunligiga tenglash) qanday oqibatlarga olib kelardi?
3. `append` natijani qaytarishi kerakligi tilning dizayn kamchiligimi yoki ongli tanlovmi? Muqobil dizayn qanday bo'lishi mumkin edi?

---

## 3.3 `append` va o'sish strategiyasi

`append` sig'im yetarli bo'lsa mavjud massivga yozadi, yetmasa **yangi, kattaroq massiv ajratadi va hammasini ko'chiradi**.

```go
package main

import "fmt"

func main() {
	var s []int
	oldingiCap := cap(s)

	for i := 0; i < 2000; i++ {
		s = append(s, i)
		if cap(s) != oldingiCap {
			fmt.Printf("len=%-5d cap: %-5d -> %d\n", len(s), oldingiCap, cap(s))
			oldingiCap = cap(s)
		}
	}
}
```

```
len=1     cap: 0     -> 1
len=2     cap: 1     -> 2
len=3     cap: 2     -> 4
len=5     cap: 4     -> 8
len=9     cap: 8     -> 16
len=17    cap: 16    -> 32
len=33    cap: 32    -> 64
len=65    cap: 64    -> 128
len=129   cap: 128   -> 256
len=257   cap: 256   -> 512
len=513   cap: 512   -> 848
len=849   cap: 848   -> 1280
len=1281  cap: 1280  -> 1792
len=1793  cap: 1792  -> 2560
```

Kichik slice'larda sig'im ikki barobar oshadi. Keyin — 512 dan boshlab — o'sish sur'ati sekinlashadi.

> **🔧 Kapot ostida**
>
> `append` sig'imni qanday hisoblaydi? Algoritm `runtime/slice.go` dagi `nextslicecap` funksiyasida.
>
> Mantiq shunday: agar kerakli sig'im joriysining ikki barobaridan katta bo'lsa — aynan kerakli sig'im olinadi. Aks holda, joriy sig'im **256 dan kichik** bo'lsa — ikki barobar oshiriladi. 256 dan katta bo'lsa — har qadamda taxminan 1.25 barobar oshiriladi, `newcap += (newcap + 3*256) / 4` formulasi bo'yicha, kerakli hajmga yetguncha.
>
> Nima uchun ikki bosqichli? Kichik slice'larda ikki barobar o'sish ko'chirishlar sonini kamaytiradi. Katta slice'larda ikki barobar o'sish esa haddan tashqari isrofgarchilik bo'lardi — 1 GB slice'ni 2 GB ga oshirish o'rniga 1.25 GB ga oshirish ancha oqilona.
>
> Keyin bu raqam **size class** ga yaxlitlanadi. Go allokatori ixtiyoriy hajmni ajratmaydi — u oldindan belgilangan o'lchamlar to'plamiga ega (8, 16, 24, 32, 48, 64, 80, 96, 112, 128, ... bayt). Shuning uchun `512 -> 1024` emas, `512 -> 848` chiqdi: `1024 * 8 = 8192` bayt kerak edi, lekin oraliqdagi hisob boshqa size class'ga tushdi.
>
> **Bu raqamlar Go versiyalari orasida o'zgargan va yana o'zgarishi mumkin.** Go 1.18 gacha chegara 1024 edi va o'sish boshqacha hisoblanardi. Shuning uchun `cap` ning aniq qiymatiga hech qachon tayanmang — u dokumentlashtirilgan xatti-harakat emas.

### Nima uchun bu muhim: `make` bilan oldindan joy ajratish

```go
package main

import (
	"fmt"
	"time"
)

func sigimsiz(n int) []int {
	var s []int
	for i := 0; i < n; i++ {
		s = append(s, i)
	}
	return s
}

func sigimBilan(n int) []int {
	s := make([]int, 0, n)
	for i := 0; i < n; i++ {
		s = append(s, i)
	}
	return s
}

func main() {
	const n = 10_000_000

	t := time.Now()
	sigimsiz(n)
	fmt.Println("sig'imsiz:", time.Since(t))

	t = time.Now()
	sigimBilan(n)
	fmt.Println("sig'im bilan:", time.Since(t))
}
```

```
sig'imsiz: 62.4ms
sig'im bilan: 21.8ms
```

Uch barobar farq. Sababi: birinchi holatda ~30 marta yangi massiv ajratildi va jami ~20 million element ko'chirildi. Ikkinchisida — bitta allokatsiya, nol ko'chirish.

**Amaliy qoida:** natijaning taxminiy hajmini bilsangiz, `make([]T, 0, n)` yozing. Bu Go'dagi eng arzon optimallashtirish.

```go
// Baza natijasini slice'ga yig'ish
rows, _ := db.Query("SELECT ... FROM orders WHERE ...")
buyurtmalar := make([]Order, 0, 100)  // odatdagi natija hajmi
```

### `copy`

```go
manba := []int{1, 2, 3, 4, 5}
maqsad := make([]int, 3)

n := copy(maqsad, manba)
fmt.Println(maqsad, n)
```

```
[1 2 3] 3
```

`copy` ikkalasining kichigi qadar element ko'chiradi va nechtasini ko'chirganini qaytaradi. U hech qachon o'sib ketmaydi — bu xavfsizlik xususiyati.

Chinakam mustaqil nusxa olish uchun:

```go
mustaqil := make([]int, len(manba))
copy(mustaqil, manba)

// yoki Go 1.21+ da:
mustaqil := slices.Clone(manba)
```

### 📝 O'zingizni sinang

**Test**

1. `append` sig'im yetmaganda nima qiladi?
   A) Panic
   B) Yangi, kattaroq massiv ajratib, hammasini ko'chiradi
   C) Faqat `len` ni oshiradi
   D) Mavjud massivni kengaytiradi

2. Kichik slice'larda (256 dan kam) sig'im qanday o'sadi?
   A) Bittaga
   B) Taxminan ikki barobar
   C) 1.25 barobar
   D) Har doim 1024 ga

3. `make([]int, 0, 1000)` yozishning asosiy foydasi nima?
   A) Kod o'qish qulayligi
   B) Qayta allokatsiya va ko'chirishlarni oldini olish
   C) `len` ni 1000 qilish
   D) GC'ni tezlashtirish

4. `copy(dst, src)` da `len(dst)=2`, `len(src)=5` bo'lsa, nechta element ko'chadi?
   A) 5
   B) 2
   C) 0
   D) Panic

5. `cap` ning aniq qiymatiga tayanish nima uchun xavfli?
   A) U har doim 0
   B) U dokumentlashtirilmagan va versiyalar orasida o'zgaradi
   C) U faqat `nil` slice'da ishlaydi
   D) U runtime'da hisoblanmaydi

**Amaliy topshiriq**

1. Sig'imning o'sishini o'zingiz o'lchang: `[]byte`, `[]int64` va `[]Order` (sizning struct'ingiz) uchun 0 dan 5000 gacha `append` qilib, `cap` o'zgarishlarini jadval qilib chiqaring. Uch tip uchun o'sish nuqtalari bir xilmi? Farq bo'lsa, nima uchun?
2. TezYetkaz'da bazadan buyurtmalar o'qishni simulyatsiya qiling: 100 000 ta `Order` struct'ini slice'ga yig'ing. Uch usulni benchmark qiling: (a) `var s []Order`, (b) `make([]Order, 0, 100_000)`, (c) `make([]Order, 100_000)` va indeks bo'yicha yozish. Natijalarni `docs/append-benchmark.md` da solishtiring.

**Mulohaza savollari**

1. O'sish strategiyasi 256 dan keyin sekinlashadi. Nima uchun ikki chegarali strategiya, bitta koeffitsiyent o'rniga? Xotira va tezlik o'rtasidagi savdo qanday?
2. Size class mexanizmi ba'zan siz so'raganingizdan ko'proq xotira beradi. Bu "isrof" nima uchun oqlanadi?
3. `copy` hech qachon maqsad slice'ni kengaytirmaydi. Muqobil dizayn (avtomatik kengaytirish) qanday muammolarga olib kelardi?

---

## 3.4 Slice tuzoqlari

Endi eng qiziq va eng xavfli qismi. Bu bo'limdagi har bir tuzoq real loyihalarda inqirozga sabab bo'lgan.

### Tuzoq 1: Aliasing — bir massivni ikki slice bo'lishishi

Modulning boshidagi hikoya aynan shu.

```go
package main

import "fmt"

func main() {
	hammasi := []string{"Anvar", "Bobur", "Dilshod", "Elyor", "Farrux"}

	birinchiUch := hammasi[:3]
	oxirgiUch := hammasi[2:]

	fmt.Println("birinchiUch:", birinchiUch)
	fmt.Println("oxirgiUch:", oxirgiUch)

	birinchiUch[2] = "O'ZGARTIRILDI"

	fmt.Println("--- o'zgartirishdan keyin ---")
	fmt.Println("birinchiUch:", birinchiUch)
	fmt.Println("oxirgiUch:", oxirgiUch)
	fmt.Println("hammasi:", hammasi)
}
```

```
birinchiUch: [Anvar Bobur Dilshod]
oxirgiUch: [Dilshod Elyor Farrux]
--- o'zgartirishdan keyin ---
birinchiUch: [Anvar Bobur O'ZGARTIRILDI]
oxirgiUch: [O'ZGARTIRILDI Elyor Farrux]
hammasi: [Anvar Bobur O'ZGARTIRILDI Elyor Farrux]
```

Bitta o'zgartirish — uch joyda ko'rindi. Chunki uchalasi ham bir xil ostidagi massivning oynasi.

### Tuzoq 2: `append` yashirin ravishda begona ma'lumotni bosib ketishi

Bu birinchisidan ham xavfliroq, chunki bu yerda `append` — ya'ni "qo'shish", buzuvchi emas — ma'lumotni yo'q qiladi.

```go
package main

import "fmt"

func main() {
	hammasi := []string{"Anvar", "Bobur", "Dilshod", "Elyor", "Farrux"}

	guruh := hammasi[:2]                        // len=2, cap=5
	fmt.Printf("guruh: %v (len=%d cap=%d)\n", guruh, len(guruh), cap(guruh))

	guruh = append(guruh, "YANGI")

	fmt.Println("guruh:", guruh)
	fmt.Println("hammasi:", hammasi)   // "Dilshod" qani?
}
```

```
guruh: [Anvar Bobur] (len=2 cap=5)
guruh: [Anvar Bobur YANGI]
hammasi: [Anvar Bobur YANGI Elyor Farrux]
```

`Dilshod` yo'qoldi. `guruh` da `cap=5` bo'lgani uchun `append` yangi massiv ajratmadi — u bor massivning 3-o'rniga yozdi. O'sha o'rin esa `hammasi` ga tegishli edi.

**Yechim: to'liq slice ifodasi (three-index slicing).**

```go
guruh := hammasi[:2:2]   // low : high : max
fmt.Printf("guruh: %v (len=%d cap=%d)\n", guruh, len(guruh), cap(guruh))
guruh = append(guruh, "YANGI")
fmt.Println("hammasi:", hammasi)
```

```
guruh: [Anvar Bobur] (len=2 cap=2)
hammasi: [Anvar Bobur Dilshod Elyor Farrux]
```

Uchinchi indeks `cap` ni cheklaydi. Endi `cap=2` va `append` majburan yangi massiv ajratadi. Asl ma'lumot xavfsiz.

> **⚠️ Amaliyotda**
>
> Bu tuzoqning eng xavfli ko'rinishi — **kutubxona chegarasida**.
>
> ```go
> // Sizning kutubxonangiz
> func (c *Cache) TopSotuvchilar() []Merchant {
>     return c.hammaSotuvchilar[:10]   // XAVFLI
> }
> ```
>
> Chaqiruvchi olingan slice'ga `append` qilsa, sizning keshingizning 11-elementini bosib ketadi. Chaqiruvchi buni bilmaydi, siz ham bilmaysiz, va bug oyiga bir marta tushunarsiz ma'lumot buzilishi ko'rinishida chiqadi.
>
> Bir e-commerce loyihasida "tavsiya etilgan mahsulotlar" ro'yxati shu tarzda asosiy katalogni buzardi. Bug topilguncha to'rt oy o'tdi.
>
> **Qoida: tashqariga slice qaytarayotganda yo `[:n:n]` yozing, yo nusxa qaytaring.**
>
> ```go
> func (c *Cache) TopSotuvchilar() []Merchant {
>     return slices.Clone(c.hammaSotuvchilar[:10])   // xavfsiz
> }
> ```

### Tuzoq 3: Xotira ushlab qolish (memory leak)

```go
func birinchiQator(mazmun []byte) []byte {
	for i, b := range mazmun {
		if b == '\n' {
			return mazmun[:i]
		}
	}
	return mazmun
}
```

Ko'rinishidan zararsiz. Lekin `mazmun` 500 MB lik fayl bo'lsa va birinchi qator 40 bayt bo'lsa — qaytarilgan slice hali ham **o'sha 500 MB lik massivga havola qiladi**. GC uni ozod qila olmaydi, chunki unga havola bor.

Yechim:

```go
func birinchiQator(mazmun []byte) []byte {
	for i, b := range mazmun {
		if b == '\n' {
			return bytes.Clone(mazmun[:i])   // Go 1.20+
		}
	}
	return bytes.Clone(mazmun)
}
```

Endi 40 bayt ajratiladi va 500 MB ozod bo'ladi.

### Tuzoq 4: Sikl ichidagi element pointer'i

```go
package main

import "fmt"

type Courier struct {
	Name   string
	Rating float64
}

func main() {
	kuryerlar := []Courier{
		{"Anvar", 4.9},
		{"Bobur", 4.2},
		{"Dilshod", 4.7},
	}

	// range NUSXA beradi
	for _, k := range kuryerlar {
		k.Rating = 5.0   // nusxani o'zgartiryapmiz — foydasiz
	}
	fmt.Println("range bilan:", kuryerlar)

	// To'g'ri usul — indeks orqali
	for i := range kuryerlar {
		kuryerlar[i].Rating = 5.0
	}
	fmt.Println("indeks bilan:", kuryerlar)
}
```

```
range bilan: [{Anvar 4.9} {Bobur 4.2} {Dilshod 4.7}]
indeks bilan: [{Anvar 5} {Bobur 5} {Dilshod 5}]
```

`for _, k := range` da `k` — elementning nusxasi. Uni o'zgartirish asliga ta'sir qilmaydi. Bu Go'da eng ko'p uchraydigan "nima uchun kodim ishlamayapti" savolining javobi.

Va katta struct'lar uchun bu nusxalash sezilarli narx: har iteratsiyada butun struct ko'chiriladi. Katta struct slice'ini aylanayotganda `for i := range s` ishlating.

### 📝 O'zingizni sinang

**Test**

1. `s := []int{1,2,3,4,5}; a := s[:2]; a = append(a, 99)` dan keyin `s[2]` nima?
   A) `3`
   B) `99`
   C) `0`
   D) Panic

2. `s[:2:2]` ifodasidagi uchinchi raqam nimani belgilaydi?
   A) Qadamni (step)
   B) `cap` ni
   C) Elementlar sonini
   D) Boshlang'ich indeksni

3. Katta faylning kichik qismini qaytarish nima uchun xotira ushlab qolishga olib keladi?
   A) GC noto'g'ri ishlaydi
   B) Qaytarilgan slice butun ostidagi massivga havola saqlaydi
   C) `string` immutable
   D) Bu muammo mavjud emas

4. `for _, v := range structSlice { v.Field = x }` nima qiladi?
   A) Asl elementlarni o'zgartiradi
   B) Nusxani o'zgartiradi, asliga ta'sir qilmaydi
   C) Kompilyatsiya xatosi
   D) Panic

5. Tashqariga slice qaytarayotganda nima qilish tavsiya etiladi?
   A) Hech narsa, xavfsiz
   B) `[:n:n]` yozish yoki nusxa qaytarish
   C) Pointer qaytarish
   D) `nil` qaytarish

**Amaliy topshiriq**

1. Modul boshidagi hikoyani takrorlang: kuryerlar slice'ini oling, ikkita funksiya yozing — biri reyting bo'yicha, ikkinchisi masofa bo'yicha saralasin (`slices.SortFunc` ishlating). Ikkalasini bir slice'ga qo'llab, muammoni ko'ring. Keyin `slices.Clone` bilan tuzating.
2. TezYetkaz keshi uchun `TopKuryerlar(n int) []Courier` metodini yozing. Avval xavfli versiyani (`c.hammasi[:n]`) yozing va chaqiruvchi tomonidan `append` qilinganda kesh buzilishini isbotlang. Keyin uchta xavfsiz variantni yozing (`[:n:n]`, `slices.Clone`, va yangi slice'ga `copy`) va ularning allokatsiya xarajatini `testing.B` bilan solishtiring.

**Mulohaza savollari**

1. Bu tuzoqlarning barchasi bitta dizayn qaroridan kelib chiqadi — slice'ning ostidagi massivni bo'lishishi. Bu qaror qanday afzallik beradiki, bunday narxga arziydi?
2. `[:n:n]` sintaksisi juda kam ishlatiladi va ko'p Go dasturchi u haqda bilmaydi. Til buni standart xatti-harakat qilishi mumkin edimi? Nima yo'qotilardi?
3. Kutubxona API'si slice qaytarganda, nusxa qaytarish xavfsiz lekin qimmat. Qanday holatlarda hujjatlashtirish (\"bu slice'ni o'zgartirmang\") yetarli, qachon nusxa majburiy?

---

## 3.5 Map — ichki tuzilish va Swiss Table

Chorsu bozorida ming xil mahsulot bor. Sizga zira kerak. Har bir do'konni birma-bir aylanib chiqasizmi? Yo'q — ziravorlar rastasiga borasiz, chunki mahsulot turi uning qayerda turishini belgilaydi. Hash map aynan shunday ishlaydi: kalitdan hisoblangan raqam qiymat qayerda yotishini aytadi.

```go
package main

import "fmt"

func main() {
	// make bilan
	narxlar := make(map[string]int64)
	narxlar["osh"] = 3500000
	narxlar["manti"] = 2800000

	// literal bilan
	kuryerHolat := map[string]bool{
		"CUR-001": true,
		"CUR-002": false,
	}

	// Comma-ok idiomasi — MUHIM
	narx, bor := narxlar["osh"]
	fmt.Println(narx, bor)

	narx, bor = narxlar["lagmon"]
	fmt.Println(narx, bor)   // 0 false — 0 haqiqiy qiymat emas!

	// O'chirish
	delete(narxlar, "manti")

	// Uzunlik
	fmt.Println(len(narxlar), len(kuryerHolat))

	// Aylanish — TARTIB TASODIFIY
	for k, v := range narxlar {
		fmt.Println(k, v)
	}
}
```

```
3500000 true
0 false
1 2
osh 3500000
```

**Comma-ok idiomasi hal qiluvchi.** Map'dan yo'q kalitni so'rasangiz, xato emas — zero value qaytadi. `narxlar["lagmon"]` sizga `0` beradi. Bu "lagmon bepul" degani emas, "lagmon yo'q" degani. Ikkinchi qaytish qiymati bu farqni ko'rsatadi.

### `nil` map — o'qish mumkin, yozish mumkin emas

```go
var m map[string]int

fmt.Println(m["yoq"])    // 0 — o'qish xavfsiz
fmt.Println(len(m))      // 0
for range m { }          // xavfsiz

m["yangi"] = 1           // PANIC: assignment to entry in nil map
```

```
0
0
panic: assignment to entry in nil map
```

Slice'dan farqli o'laroq, `nil` map'ga yozib bo'lmaydi. `make` yoki literal bilan yaratish shart.

### Aylanish tartibi ataylab tasodifiy

```go
m := map[int]string{1: "a", 2: "b", 3: "c", 4: "d", 5: "e"}
for i := 0; i < 3; i++ {
	for k := range m {
		fmt.Print(k, " ")
	}
	fmt.Println()
}
```

```
3 4 5 1 2 
5 1 2 3 4 
2 3 4 5 1 
```

Go runtime har `range` da tasodifiy o'rindan boshlaydi. Bu **ataylab** qilingan: dasturchilar tartibga tayanib qolmasin. Go 1.0 gacha tartib barqarorroq edi va odamlar unga tayanardi, keyin map implementatsiyasi o'zgarganda kodlari buzilardi.

Tartiblangan chiqish kerak bo'lsa:

```go
import (
	"maps"
	"slices"
)

kalitlar := slices.Sorted(maps.Keys(m))   // Go 1.23+
for _, k := range kalitlar {
	fmt.Println(k, m[k])
}
```

> **🔧 Kapot ostida**
>
> Go 1.24 gacha map bucket'lar (chelaklar) massivi sifatida amalga oshirilgan edi. Har bir bucket aniq **8 ta** kalit-qiymat juftini saqlardi va yonida 8 baytlik `tophash` massivi bo'lardi — bu har bir kalit xeshining yuqori 8 biti.
>
> Qidiruv shunday ketardi: kalit xeshlanadi, xeshning quyi bitlari bucket raqamini beradi, keyin o'sha bucketning 8 ta `tophash` bayti tekshiriladi. `tophash` mos kelsa — to'liq kalit solishtiriladi. Bucket to'lsa, zanjirband qo'shimcha bucket (`overflow bucket`) ochilardi.
>
> **Go 1.24 buni butunlay almashtirdi.** Endi map **Swiss Table** algoritmiga qurilgan (Google'ning `absl` kutubxonasidan olingan). Asosiy farq — metadata baytlari SIMD ko'rsatmalari bilan bir vaqtda tekshiriladi: bitta protsessor ko'rsatmasi 16 ta slotni parallel skanerlaydi. Bundan tashqari map bir nechta mustaqil guruhga bo'lingan, bu esa o'sish paytidagi pauzani kamaytiradi.
>
> Natija: mavjud kalitni qidirish ~30% tezroq, yo'q kalitni aniqlash ba'zi holatlarda ikki barobar tezroq, xotira sarfi ham kamroq. **Va siz buni olish uchun hech narsa yozmadingiz** — shunchaki Go 1.24 ga o'tdingiz. Bu Go'ning kompatibillik va'dasining amaliy ko'rinishi: ichki qism butunlay qayta yozilishi mumkin, sizning kodingiz esa tegilmaydi.
>
> Yana bir muhim nuqta: **map elementining manzilini olib bo'lmaydi.**
>
> ```go
> m := map[string]int{"a": 1}
> p := &m["a"]   // KOMPILYATSIYA XATOSI
> ```
>
> Sababi — map o'sganda elementlar xotirada boshqa joyga ko'chadi. Agar manzil olishga ruxsat berilsa, o'sishdan keyin u manzil noto'g'ri joyni ko'rsatardi. Shuning uchun map'da struct saqlasangiz, uning maydonini to'g'ridan-to'g'ri o'zgartira olmaysiz:
>
> ```go
> type K struct{ Rating float64 }
> m := map[string]K{"a": {4.5}}
> m["a"].Rating = 5.0   // XATO: cannot assign
>
> // To'g'ri usullar:
> k := m["a"]; k.Rating = 5.0; m["a"] = k    // olish-o'zgartirish-qaytarish
> // yoki map[string]*K ishlatish
> ```

### Map'ni oldindan o'lchamlash

`make` ga ikkinchi argument berish mumkin:

```go
m := make(map[string]int64, 10000)
```

Bu map'ni darhol 10 000 elementga tayyorlaydi. Aks holda u o'sish davomida bir necha marta qayta qurilardi (rehashing), bu esa qimmat operatsiya.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	const n = 1_000_000

	t := time.Now()
	m1 := make(map[int]int)
	for i := 0; i < n; i++ {
		m1[i] = i
	}
	fmt.Println("o'lchamsiz:", time.Since(t))

	t = time.Now()
	m2 := make(map[int]int, n)
	for i := 0; i < n; i++ {
		m2[i] = i
	}
	fmt.Println("o'lcham bilan:", time.Since(t))
}
```

```
o'lchamsiz: 118ms
o'lcham bilan: 71ms
```

### Map'ni to'plam (set) sifatida ishlatish

Go'da alohida `set` tipi yo'q, lekin map bu ishni bajaradi:

```go
bandKuryerlar := map[string]struct{}{}

bandKuryerlar["CUR-001"] = struct{}{}
bandKuryerlar["CUR-003"] = struct{}{}

if _, band := bandKuryerlar["CUR-001"]; band {
	fmt.Println("CUR-001 band")
}
```

Nima uchun `struct{}` va `bool` emas? Chunki `struct{}` **nol bayt** egallaydi. Million elementli to'plamda bu 1 MB tejash. `map[string]bool` ham to'g'ri va o'qishga osonroq — kichik to'plamlarda uni ishlating.

> *Go 1.21+ da `maps` va `slices` paketlari standart kutubxonaga kirdi*

```go
import "maps"

// Kalitlar va qiymatlar iteratori (1.23+)
for k := range maps.Keys(m) { }
for v := range maps.Values(m) { }

// Nusxa
n := maps.Clone(m)

// Solishtirish
teng := maps.Equal(m1, m2)

// Birlashtirish
maps.Copy(dst, src)

// Shart bo'yicha o'chirish (1.21+)
maps.DeleteFunc(m, func(k string, v int64) bool { return v == 0 })
```

Bu paketlar kirgunicha har bir loyihada shu funksiyalarning o'z versiyasi yozilardi. Endi kerak emas.

### 📝 O'zingizni sinang

**Test**

1. `m["yoq"]` (map'da bo'lmagan kalit) nima qaytaradi?
   A) `nil`
   B) Panic
   C) Qiymat tipining zero value'si
   D) Xato

2. `nil` map bilan nima qilish mumkin emas?
   A) O'qish
   B) `len` olish
   C) Yozish
   D) `range` qilish

3. Map aylanish tartibi nima uchun tasodifiy?
   A) Algoritm shunday chiqadi
   B) Dasturchilar tartibga tayanib qolmasligi uchun ataylab
   C) Xavfsizlik uchun
   D) Tezlik uchun

4. Go 1.24 da map implementatsiyasi nimaga almashtirildi?
   A) B-tree
   B) Swiss Table
   C) Skip list
   D) Red-black tree

5. `&m["kalit"]` yozish nima uchun mumkin emas?
   A) Sintaksis xatosi
   B) Map o'sganda elementlar ko'chadi, manzil yaroqsiz bo'lardi
   C) Xavfsizlik cheklovi
   D) Aslida mumkin

**Amaliy topshiriq**

1. TezYetkaz uchun `MerchantKatalog` tipini yozing: `map[string][]MenuItem` — har bir do'kon uchun menyu. Metodlar: `Qosh(merchantID string, item MenuItem)`, `Ochir(merchantID, itemID string) error`, `Qidir(nom string) []MenuItem` (barcha do'konlar bo'ylab qidirsin). Natijalar do'kon ID bo'yicha tartiblangan holda qaytsin (`slices.Sorted(maps.Keys(...))`).
2. `map[string]bool` va `map[string]struct{}` to'plamlarini 1 million element bilan to'ldiring va `runtime.ReadMemStats` bilan xotira sarfini solishtiring. Natijani `docs/set-memory.md` da yozing.

**Mulohaza savollari**

1. Map'da yo'q kalit xato emas, zero value qaytaradi. Bu qanday chalkashliklarga olib keladi va nima uchun Go dizaynerlari shunday qilishgan deb o'ylaysiz?
2. Go 1.24 da map ichki tuzilishi butunlay almashtirildi va hech kimning kodi buzilmadi. Bu qanday dizayn qarorlari tufayli mumkin bo'ldi? Boshqa tillarda bunday narsa qilish nima uchun qiyinroq?
3. Map concurrency uchun xavfsiz emas — parallel yozish `fatal error` beradi. Nima uchun Go map'ni avtomatik himoyalamagan (`sync.Map` alohida tip sifatida bor bo'lsa ham)?

---

## 3.6 String, `strings.Builder` va `unique`

Go'da `string` — bu ikki maydonli struct: ma'lumotga pointer va uzunlik. **O'zgarmas** (immutable): `s[0] = 'x'` yozib bo'lmaydi.

```go
type stringStruct struct {
	str unsafe.Pointer
	len int
}
```

O'zgarmaslik muhim natijalar beradi. String'ni funksiyaga uzatish arzon — 16 bayt nusxalanadi, ma'lumot emas. String'ni map kaliti sifatida ishlatish xavfsiz. Bir nechta goroutine bir string'ni parallel o'qishi mutlaqo xavfsiz.

Lekin string'ga qo'shish qimmat:

```go
package main

import (
	"fmt"
	"strings"
	"time"
)

func sekin(n int) string {
	s := ""
	for i := 0; i < n; i++ {
		s += "buyurtma;"
	}
	return s
}

func tez(n int) string {
	var b strings.Builder
	b.Grow(n * 9)
	for i := 0; i < n; i++ {
		b.WriteString("buyurtma;")
	}
	return b.String()
}

func main() {
	const n = 50_000

	t := time.Now()
	sekin(n)
	fmt.Println("+= bilan:", time.Since(t))

	t = time.Now()
	tez(n)
	fmt.Println("Builder bilan:", time.Since(t))
}
```

```
+= bilan: 1.847s
Builder bilan: 1.2ms
```

**Ming barobardan ko'proq farq.** Sababi: `s += x` har safar yangi string ajratadi va eskisini to'liq ko'chiradi. 50 000 iteratsiyada bu O(n²) — jami ~11 GB ko'chirish.

`strings.Builder` esa ichida `[]byte` saqlaydi va `append` mantig'i bilan o'sadi. `Grow` bilan oldindan joy ajratsangiz — bitta allokatsiya.

Amaliy qoida: sikl ichida `+=` yozayotgan bo'lsangiz, `strings.Builder` ga o'ting. Sikldan tashqarida bir-ikki marta qo'shish — muammo emas.

### Ko'p ishlatiladigan `strings` funksiyalari

```go
package main

import (
	"fmt"
	"strings"
)

func main() {
	manzil := "  Toshkent, Chilonzor tumani, 12-kvartal  "

	fmt.Printf("%q\n", strings.TrimSpace(manzil))
	fmt.Println(strings.Contains(manzil, "Chilonzor"))
	fmt.Println(strings.Split(strings.TrimSpace(manzil), ", "))
	fmt.Println(strings.ToUpper("toshkent"))
	fmt.Println(strings.ReplaceAll(manzil, "tumani", "t."))
	fmt.Println(strings.HasPrefix("+998901234567", "+998"))
	fmt.Println(strings.Join([]string{"Osh", "Manti", "Somsa"}, " | "))
	fmt.Println(strings.Count("aaa", "a"))
	fmt.Println(strings.Index("buyurtma", "urt"))

	// Go 1.20+
	fmt.Println(strings.CutPrefix("+998901234567", "+998"))
	before, after, found := strings.Cut("kalit=qiymat", "=")
	fmt.Println(before, after, found)
}
```

```
"Toshkent, Chilonzor tumani, 12-kvartal"
true
[Toshkent Chilonzor tumani 12-kvartal]
TOSHKENT
  Toshkent, Chilonzor t., 12-kvartal  
true
Osh | Manti | Somsa
3
3
901234567 true
kalit qiymat true
```

`strings.Cut` (Go 1.18 da qo'shilgan) — `Split` ning aniqroq muqobili. `Split` sizga slice beradi va uzunligini tekshirishga majbur qiladi; `Cut` esa aniq uch qiymat qaytaradi.

### String va `[]byte` konversiyasi — yashirin narx

```go
s := "buyurtma"
b := []byte(s)     // NUSXA — 8 bayt ko'chiriladi
s2 := string(b)    // YANA NUSXA
```

Har ikkala konversiya ham xotira ajratadi va ko'chiradi. Chunki `string` o'zgarmas, `[]byte` esa o'zgaruvchan — ular bir xotirani bo'lisha olmaydi.

Kompilyator ba'zi holatlarda buni optimallashtiradi. Masalan:

```go
m := map[string]int{"a": 1}
b := []byte("a")
fmt.Println(m[string(b)])   // NUSXA YO'Q — kompilyator biladi
```

va

```go
for _, r := range string(byteSlice) {   // NUSXA YO'Q
}
```

Lekin bunga tayanmang. Issiq yo'lda (hot path) konversiyalarni umuman qilmaslikka harakat qiling — `bytes` paketi `strings` ning barcha funksiyalarini `[]byte` uchun taqdim etadi.

### `unique` paketi — Go 1.23 ning tejamkor yangiligi

> *Go 1.23+ talab qiladi*

Tasavvur qiling: TezYetkaz bir kunda 200 000 buyurtma qabul qiladi va har birida shahar nomi saqlanadi. Shaharlar atigi 14 ta, lekin xotirada 200 000 ta alohida string yotadi — har biri o'z nusxasi.

`unique` paketi buni hal qiladi:

```go
package main

import (
	"fmt"
	"unique"
)

type Order struct {
	ID    string
	Shahar unique.Handle[string]   // string o'rniga handle
}

func main() {
	h1 := unique.Make("Toshkent")
	h2 := unique.Make("Toshkent")
	h3 := unique.Make("Samarqand")

	// Bir xil qiymatlar — bir xil handle
	fmt.Println(h1 == h2)   // true — POINTER solishtirish, string emas
	fmt.Println(h1 == h3)   // false

	fmt.Println(h1.Value()) // asl qiymatni olish
}
```

```
true
false
Toshkent
```

Ikki foyda bor. Birinchisi — xotira: qancha marta `unique.Make("Toshkent")` qilsangiz ham, xotirada bitta `"Toshkent"` yotadi. Ikkinchisi — tezlik: `unique.Handle` larni solishtirish bu pointer solishtirish, ya'ni bitta protsessor ko'rsatmasi. String solishtirish esa uzunlikni tekshirib, keyin baytma-bayt taqqoslaydi.

Bu texnika **interning** deb ataladi va Java'da (`String.intern()`), Python'da azaldan bor. Go'ga kech, lekin to'g'ri shaklda keldi: `unique` GC bilan integratsiyalashgan, ya'ni hech kim ishlatmaydigan qiymat avtomatik ozod bo'ladi (Java'dagi klassik `intern()` muammosidan farqli).

Qachon ishlatish kerak: ko'p takrorlanadigan, kam sonli qiymatlar — shahar nomlari, status kodlari, tarmoq protokoli sarlavhalari, tillar. Har xil bo'lgan qiymatlar (buyurtma ID'lari) uchun `unique` faqat zarar keltiradi.

> **⚠️ Amaliyotda**
>
> UTF-8 bilan bog'liq bir tuzoq. Bir loyihada mijoz ismini qisqartirish funksiyasi shunday edi:
>
> ```go
> func qisqartir(ism string, n int) string {
>     if len(ism) <= n {
>         return ism
>     }
>     return ism[:n] + "..."
> }
> ```
>
> Lotincha ismlarda ideal ishladi. Keyin kirill yozuvidagi ismlar keldi va SMS xabarlar `Дилшо?...` ko'rinishida chiqa boshladi — chunki `ism[:n]` ikki baytli belgining o'rtasidan kesib tashladi. Natijada yaroqsiz UTF-8 ketma-ketligi hosil bo'ldi.
>
> To'g'ri yechim rune'lar bilan ishlash:
>
> ```go
> func qisqartir(ism string, n int) string {
>     r := []rune(ism)
>     if len(r) <= n {
>         return ism
>     }
>     return string(r[:n]) + "..."
> }
> ```
>
> Yoki allokatsiyasiz variant `utf8.RuneCountInString` va `utf8.DecodeRuneInString` bilan.
>
> Bundan ham to'g'rirog'i — emoji va murakkab yozuvlar bo'lsa, `golang.org/x/text` dagi grapheme cluster segmentatsiyasini ishlating. Chunki bitta ko'rinadigan belgi bir nechta rune'dan iborat bo'lishi mumkin (masalan, bayroq emojilari yoki teri rangi modifikatori bor emojilar).

### 📝 O'zingizni sinang

**Test**

1. Go'da `string` o'zgaruvchanmi?
   A) Ha
   B) Yo'q, o'zgarmas
   C) Faqat `[]byte` ga aylantirilsa
   D) Faqat ASCII bo'lsa

2. Sikl ichida `s += "x"` nima uchun sekin?
   A) `+` operatori sekin
   B) Har safar yangi string ajratilib, eskisi to'liq ko'chiriladi
   C) GC ko'p ishlaydi
   D) String o'zgarmas emas

3. `[]byte(s)` konversiyasi nima qiladi?
   A) Pointer beradi
   B) Ma'lumotni nusxalaydi
   C) Hech narsa, bepul
   D) String'ni o'zgartiradi

4. `unique.Make("x") == unique.Make("x")` nima qaytaradi?
   A) `false`
   B) `true`
   C) Kompilyatsiya xatosi
   D) Tasodifiy

5. `ism[:5]` kirillcha matnda nima uchun xavfli?
   A) Panic beradi
   B) Ko'p baytli belgining o'rtasidan kesib, yaroqsiz UTF-8 hosil qilishi mumkin
   C) Sekin ishlaydi
   D) Xavfli emas

**Amaliy topshiriq**

1. TezYetkaz uchun `HisobotYarat(buyurtmalar []Order) string` funksiyasini yozing — u CSV formatida hisobot qaytarsin. Ikki versiya yozing: `+=` bilan va `strings.Builder` bilan. 100 000 buyurtma uchun ikkalasini `testing.B` bilan benchmark qiling. Natijani `docs/string-builder.md` da yozing.
2. `Order` struct'ida `Shahar string` maydonini `unique.Handle[string]` ga o'zgartiring. 500 000 buyurtma yarating (14 ta shahardan tasodifiy) va ikkala versiyada `runtime.ReadMemStats` bilan xotirani o'lchang. Farqni hujjatlashtiring.

**Mulohaza savollari**

1. String'ning o'zgarmasligi qanday afzalliklar beradi? Qaysi vazifalarda bu cheklov halaqit beradi va Go'da undan qanday chetlab o'tiladi?
2. `unique` paketi GC bilan integratsiyalashgan. Java'ning `String.intern()` esa an'anaviy ravishda xotira sizishiga sabab bo'lardi. Bu farq qanday dizayn qaroridan kelib chiqadi?
3. UTF-8 bilan ishlashda "bayt", "rune" va "grapheme cluster" — uch xil "belgi" tushunchasi bor. Qaysi holatda qaysi birini ishlatish kerak? Foydalanuvchi interfeysida "matn uzunligi" nimani anglatishi kerak?

---

## Xulosa

- **Massiv** — uzunligi tipning bir qismi bo'lgan qiymat, tayinlanganda nusxalanadi. **Slice** — 24 baytlik struct: ostidagi massivga pointer, `len` va `cap`.
- Slice funksiyaga uzatilganda header nusxalanadi, lekin **ostidagi massiv bo'lishiladi**. Shuning uchun `s[0] = x` chaqiruvchiga ko'rinadi, `s = append(...)` esa yo'q. `append` qiladigan funksiya natijani qaytarishi shart.
- `append` sig'im yetmaganda yangi massiv ajratadi. Kichik slice'larda sig'im ikki barobar, 256 dan keyin ~1.25 barobar o'sadi, keyin size class'ga yaxlitlanadi. Bu raqamlar versiyalar orasida o'zgaradi — ularga tayanmang.
- **Hajmni bilsangiz `make([]T, 0, n)` yozing.** Bu Go'dagi eng arzon va eng samarali optimallashtirish.
- Slice tuzoqlari: aliasing (bir massivni bo'lishish), `append` ning begona ma'lumotni bosib ketishi, katta massivni ushlab qolish, va `range` ning nusxa berishi. Tashqariga slice qaytarganda `[:n:n]` yoki `slices.Clone` ishlating.
- **Map**: yo'q kalit zero value qaytaradi — `comma-ok` idiomasini ishlating. `nil` map'dan o'qish mumkin, yozish — panic. Aylanish tartibi ataylab tasodifiy.
- **Go 1.24 da map Swiss Table ga o'tdi** — ~30% tezroq qidiruv, kamroq xotira, va sizdan bir qator kod ham talab qilmadi. Kompatibillik va'dasining amaliy ko'rinishi.
- `string` — o'zgarmas baytlar. Sikl ichidagi `+=` O(n²) — `strings.Builder` ishlating, farq ming barobar bo'lishi mumkin.
- **Go 1.23 dagi `unique` paketi** ko'p takrorlanadigan qiymatlarni bitta nusxada saqlaydi va solishtirishni pointer taqqoslashiga aylantiradi. Shahar nomlari, status kodlari uchun ideal.
- UTF-8 da `s[:n]` belgi o'rtasidan kesishi mumkin. Kirill, arab, emoji bilan ishlaganda `[]rune` yoki `utf8` paketiga o'ting.

---

## 🏁 Modul yakuniy sinovi

**Test**

1. `s := make([]int, 5, 10)` da `s[7] = 1` nima qiladi?
   A) Ishlaydi, `len` 8 bo'ladi
   B) Panic: index out of range
   C) Jimgina e'tiborsiz qoldiriladi
   D) `cap` ni oshiradi

2. `a := []int{1,2,3,4,5}; b := a[1:3]; b = append(b, 99)` dan keyin `a` nima?
   A) `[1 2 3 4 5]`
   B) `[1 2 3 99 5]`
   C) `[1 2 99 4 5]`
   D) `[1 2 3 4 99]`

3. `a[1:3:3]` ifodasida `cap` nima bo'ladi?
   A) 5
   B) 4
   C) 2
   D) 3

4. `var m map[string]int; m["x"]++` nima qiladi?
   A) `m["x"]` 1 bo'ladi
   B) Panic
   C) Kompilyatsiya xatosi
   D) Hech narsa

5. Map aylanish tartibi bir xil dasturning ikki ishga tushishida bir xilmi?
   A) Ha
   B) Yo'q, tasodifiy
   C) Faqat kichik map'larda bir xil
   D) Faqat `int` kalitlarda bir xil

6. `for _, v := range []BigStruct{...}` da har iteratsiyada nima bo'ladi?
   A) Pointer olinadi
   B) Butun struct nusxalanadi
   C) Faqat birinchi maydon nusxalanadi
   D) Hech narsa nusxalanmaydi

7. `strings.Builder` ning `+=` dan afzalligi nimada?
   A) Sintaksis qulayligi
   B) Ichida `[]byte` saqlab, `append` mantig'i bilan o'sadi — ko'chirishlar kamayadi
   C) Goroutine-safe
   D) Xotira kamroq ishlatadi, lekin sekinroq

8. Go 1.24 dagi Swiss Table map nima berdi?
   A) Tartiblangan aylanish
   B) Concurrency xavfsizligi
   C) Tezroq qidiruv va kamroq xotira, kodni o'zgartirmasdan
   D) Yangi API

9. `unique.Handle[string]` ni solishtirish nima?
   A) String'larni baytma-bayt taqqoslash
   B) Pointer taqqoslash
   C) Xesh taqqoslash
   D) Uzunlik taqqoslash

10. Katta faylning ilk 50 baytini qaytaradigan funksiya nima uchun butun faylni xotirada ushlab qolishi mumkin?
    A) GC xatosi
    B) Qaytarilgan slice ostidagi butun massivga havola qiladi
    C) Fayl yopilmagan
    D) Bu muammo mavjud emas

**Mini-loyiha**

TezYetkaz uchun **xotirada ishlaydigan buyurtmalar ombori** (in-memory store) yozing. Fayl — `store.go`.

1. **Struktura.** `OrderStore` tipini yozing:
   - `orders []Order` — barcha buyurtmalar
   - `byID map[string]int` — buyurtma ID → `orders` dagi indeks
   - `byCourier map[string][]string` — kuryer ID → uning buyurtmalari ID'lari
   - `byStatus map[OrderStatus]map[string]struct{}` — status bo'yicha to'plam

2. **Metodlar:**
   - `NewOrderStore(kutilayotganHajm int) *OrderStore` — barcha ichki strukturalarni oldindan o'lchamlab yaratsin
   - `Qosh(o Order) error` — takroriy ID bo'lsa xato
   - `Ol(id string) (Order, bool)` — comma-ok uslubida
   - `StatusOzgartir(id string, yangi OrderStatus) error` — barcha indekslarni yangilasin
   - `KuryerBuyurtmalari(courierID string) []Order` — **xavfsiz nusxa qaytarsin**
   - `StatusBoyicha(s OrderStatus) []Order` — buyurtma ID bo'yicha tartiblangan holda
   - `Ochir(id string) error` — barcha indekslardan tozalasin

3. **Xavfsizlik talablari:**
   - Hech qaysi metod ichki slice'ga to'g'ridan-to'g'ri havola qaytarmasin
   - `KuryerBuyurtmalari` natijasiga chaqiruvchi `append` qilsa, ombor buzilmasin — buni test bilan isbotlang

4. **Optimallashtirish:**
   - `Order.Shahar` va `Order.Status` uchun `unique.Handle` ishlatib ko'ring va xotira farqini o'lchang
   - `HisobotCSV() string` metodini `strings.Builder` bilan yozing

5. **Benchmark.** 500 000 buyurtma bilan quyidagilarni o'lchang: `Qosh` (oldindan o'lchamlangan va o'lchamlanmagan), `Ol`, `StatusBoyicha`, `HisobotCSV`. Natijalarni `docs/store-benchmark.md` da jadval qilib yozing va har bir raqamni tushuntiring.

Tekshirish: `go vet ./...` toza, `go test -race ./...` (agar test yozgan bo'lsangiz) muammosiz o'tsin.
