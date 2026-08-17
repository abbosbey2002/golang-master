# Modul 2 — Til asoslari: tiplar, funksiyalar, struct

Bir necha yil oldin bir jamoada shunday hodisa bo'lgan. Yetkazib berish narxini hisoblaydigan funksiya masofa va vaznni olib, summani qaytarardi. Kod ko'rinishidan benuqson, testlar yashil, review'dan o'tgan. Bir oy ishlagandan keyin buxgalteriya "bizda 340 ming so'm yetishmayapti" deb xabar berdi.

Sabab bitta qatorda edi:

```go
narx := masofaKm * 1500
```

`masofaKm` — `float64`, chunki masofa GPS'dan kelardi: `3.7`, `12.4`, `0.8`. `1500` — bir kilometr uchun so'm. Ko'paytma `float64` bo'lib chiqadi, keyin uni `int64` ga o'girishganda **kasr qism kesib tashlanadi**, yaxlitlanmaydi. Har bir buyurtmada bir necha so'm yo'qoladi. Bitta buyurtmada ahamiyatsiz. Oyiga 60 ming buyurtmada — jiddiy raqam.

Bu modul aynan shunday xatolarni oldini oladigan poydevorni quradi. Go'ning tip tizimi qattiq va hech qanday yashirin konversiya qilmaydi — bu boshida g'ashga tegadi, keyin esa sizni ko'p tunlardan asrab qoladi.

---

## 2.1 O'zgaruvchilar, konstantalar va zero value

Go'da o'zgaruvchi e'lon qilishning bir necha yo'li bor va ularning har biri o'z o'rniga ega.

```go
package main

import "fmt"

func main() {
	// To'liq shakl: tip aniq ko'rsatilgan
	var kuryerSoni int = 12

	// Tip chiqarilgan (inference)
	var restoranNomi = "Osh Markazi"

	// Faqat e'lon — qiymat berilmagan
	var jamiSumma int64

	// Qisqa shakl — eng ko'p ishlatiladigani
	buyurtmaID := "ORD-7781"

	// Bir nechta o'zgaruvchi bir vaqtda
	x, y := 41.311081, 69.240562 // Toshkent koordinatalari

	fmt.Println(kuryerSoni, restoranNomi, jamiSumma, buyurtmaID, x, y)
}
```

```
12 Osh Markazi 0 ORD-7781 41.311081 69.240562
```

E'tibor bering: `jamiSumma` hech qanday qiymat olmagan, lekin `0` chiqdi. Bu — Go'ning eng muhim va eng hayotni osonlashtiruvchi qoidalaridan biri.

### Zero value — bo'sh qiymat degan narsa yo'q

Go'da **initsializatsiya qilinmagan o'zgaruvchi bo'lmaydi**. Har bir tipning "nol qiymati" bor va o'zgaruvchi avtomatik shu qiymatni oladi:

| Tip | Zero value |
|---|---|
| `int`, `int64`, `uint`, ... | `0` |
| `float64`, `float32` | `0` |
| `bool` | `false` |
| `string` | `""` (bo'sh satr, `nil` emas!) |
| `pointer`, `slice`, `map`, `chan`, `func`, `interface` | `nil` |
| `struct` | Har bir maydoni o'z zero value'sida |

Bu C tilidagi "initsializatsiya qilinmagan xotirada nima bo'lsa shu" muammosini butunlay yo'q qiladi. Va `null` bilan bog'liq muammolarning katta qismini ham: Go'da `string` hech qachon `nil` bo'lmaydi, u faqat bo'sh bo'lishi mumkin.

Bundan kelib chiqadigan idioma: **zero value foydali bo'ladigan qilib dizayn qiling.**

```go
var buf strings.Builder   // ishlatishga tayyor, hech narsa qilish shart emas
buf.WriteString("salom")

var mu sync.Mutex          // ishlatishga tayyor
mu.Lock()

var wg sync.WaitGroup      // ishlatishga tayyor
```

Bu uchtasining hech biriga konstruktor kerak emas. Standart kutubxona qasddan shunday yozilgan, va sizning tiplaringiz ham imkon qadar shunday bo'lishi kerak.

### Konstantalar va ularning g'alati tabiati

```go
package main

import "fmt"

const (
	MaxKuryerYuki   = 15        // kg
	MinBuyurtmaSumma = 2000000  // 20 000 so'm tiyinda
	XizmatNomi      = "TezYetkaz"
)

// iota — avtomatik o'suvchi hisoblagich
type OrderStatus int

const (
	StatusYangi OrderStatus = iota // 0
	StatusQabulQilindi             // 1
	StatusTayyorlanmoqda           // 2
	StatusYolda                    // 3
	StatusYetkazildi               // 4
	StatusBekorQilindi             // 5
)

func main() {
	fmt.Println(MaxKuryerYuki, XizmatNomi)
	fmt.Println(StatusYolda, StatusBekorQilindi)
}
```

```
15 TezYetkaz
3 5
```

`iota` — konstanta blokidagi avtomatik hisoblagich. Har bir `const` blokida noldan boshlanadi va har qatorda bittaga oshadi. Status, bayroq va enum kabi narsalar uchun ideal.

Go'da konstantalar ikki xil bo'ladi va bu farq muhim:

```go
const kg = 15           // tipsiz (untyped) konstanta
const kg2 int = 15      // tipli (typed) konstanta

var vazn float64 = kg   // ISHLAYDI — tipsiz konstanta moslashadi
var vazn2 float64 = kg2 // XATO — int ni float64 ga bevosita berib bo'lmaydi
```

Tipsiz konstantalar ishlatilgan joyda kerakli tipga moslashadi. Bundan tashqari ular **ixtiyoriy aniqlikda** hisoblanadi — kompilyatsiya paytida, `int64` chegarasidan chiqib ketsa ham:

```go
const juda Katta = 1 << 100  // muammosiz, chunki hech qachon o'zgaruvchiga berilmaydi
```

> **🔧 Kapot ostida**
>
> Zero value qayerdan keladi? Kompilyator statik o'zgaruvchilarni binar faylning **BSS segmenti**ga joylashtiradi — bu diskda joy egallamaydigan, lekin dastur yuklanganda OS tomonidan nol bilan to'ldiriladigan xotira sohasi.
>
> Stack'dagi lokal o'zgaruvchilar uchun kompilyator kerak bo'lganda `MOVQ $0, (SP)` kabi aniq nollash ko'rsatmalarini qo'yadi. Katta struct'lar uchun `runtime.memclrNoHeapPointers` chaqiriladi — bu optimallashtirilgan, SIMD ishlatadigan nollash funksiyasi.
>
> Heap'da esa allokator sizga har doim nollangan xotira beradi. Bu bepul emas — bu Go'ning C ga nisbatan biroz sekinroq allokatsiya qilishining sabablaridan biri. Ammo evaziga siz "kimdir qoldirib ketgan axlat" bilan hech qachon to'qnashmaysiz.

### 📝 O'zingizni sinang

**Test**

1. `var s string` e'lonidan keyin `s` ning qiymati nima?
   A) `nil`
   B) `""`
   C) Aniqlanmagan
   D) Kompilyatsiya xatosi

2. `iota` har bir `const` blokida qanday boshlanadi?
   A) 1 dan
   B) 0 dan
   C) Oldingi blokdan davom etadi
   D) Tasodifiy

3. Tipsiz (untyped) konstantaning tipli konstantadan farqi nima?
   A) Tipsiz konstanta tezroq
   B) Tipsiz konstanta ishlatilgan joyda kerakli tipga moslashadi
   C) Tipsiz konstanta o'zgartirilishi mumkin
   D) Farqi yo'q

4. Quyidagilardan qaysi biri funksiya tashqarisida (paket darajasida) ishlamaydi?
   A) `var x int = 5`
   B) `const y = 10`
   C) `z := 15`
   D) `var a, b = 1, 2`

5. "Zero value foydali bo'lsin" tamoyiliga qaysi misol mos keladi?
   A) `var m map[string]int` — darhol yozish mumkin
   B) `var mu sync.Mutex` — darhol `Lock()` qilish mumkin
   C) `var p *Order` — darhol maydonga murojaat qilish mumkin
   D) `var c chan int` — darhol yuborish mumkin

**Amaliy topshiriq**

1. TezYetkaz uchun `status.go` faylini yarating. `OrderStatus` tipini `iota` bilan e'lon qiling (yangi, qabul qilindi, tayyorlanmoqda, yo'lda, yetkazildi, bekor qilindi). Keyin `CourierVehicle` tipini ham shunday qiling (piyoda, velosiped, mototsikl, avtomobil). Har ikkalasini ishlatib, konsolga barcha qiymatlarni raqami bilan chiqaring.
2. Bitta faylda har bir asosiy tip (`int`, `int64`, `float64`, `bool`, `string`, `*int`, `[]int`, `map[string]int`) uchun e'lon qilinmagan o'zgaruvchi yarating va `fmt.Printf("%T -> %#v\n", v, v)` bilan tipi va zero value'sini chiqaring. Chiqishni `docs/zero-values.txt` ga saqlang.

**Mulohaza savollari**

1. Zero value kontseptsiyasi `null pointer exception` muammosini to'liq yechadimi? Go'da hali ham `nil` bilan bog'liq qanday xatolar qolgan?
2. Har bir allokatsiya nollanadi — bu ma'lum bir narx. Qaysi holatlarda bu narx sezilarli bo'ladi va Go dasturchisi undan qanday qochishi mumkin?
3. `iota` bilan e'lon qilingan status'lar bazaga raqam sifatida yoziladi. Agar keyinchalik `const` blokining o'rtasiga yangi status qo'shsangiz nima bo'ladi? Bundan qanday himoyalanish mumkin?

---

## 2.2 Asosiy tiplar va konversiya

Bank kassasida navbat turasiz. Kassir sizdan 100 dollar oladi va so'm beradi. Bu almashtirish avtomatik bo'lmaydi — siz aniq iltimos qilasiz, kurs bo'yicha hisoblanadi, va qo'lingizga boshqa valyuta tegadi. Go'da tiplar bilan ham xuddi shunday: **hech qanday avtomatik konversiya yo'q.**

```go
var kunlar int = 7
var soatlar int64 = kunlar * 24   // XATO
```

```
cannot use kunlar * 24 (value of type int) as int64 value in variable declaration
```

Bu ko'pchilikni g'azablantiradi. C, Java, JavaScript — hammasi buni jimgina qiladi. Go qilmaydi, chunki jimgina konversiya jimgina ma'lumot yo'qotishga olib keladi.

To'g'ri yozilishi:

```go
var soatlar int64 = int64(kunlar) * 24
```

### Sonli tiplar

| Guruh | Tiplar | Diapazon eslatmasi |
|---|---|---|
| Ishorali butun | `int8`, `int16`, `int32`, `int64`, `int` | `int` — platformaga bog'liq, 64-bit tizimda 64 bit |
| Ishorasiz butun | `uint8`, `uint16`, `uint32`, `uint64`, `uint`, `uintptr` | Manfiy bo'lmaydi |
| Kasrli | `float32`, `float64` | IEEE-754 |
| Kompleks | `complex64`, `complex128` | Kamdan-kam kerak bo'ladi |
| Taxalluslar | `byte` = `uint8`, `rune` = `int32` | Ma'noni ifodalash uchun |

**Amaliy qoida:** butun son kerak bo'lsa `int` ishlating. Aniq o'lcham kerak bo'lganda (binar format, bazadagi ustun, tarmoq protokoli) aniq tipni yozing. `uint` ni "manfiy bo'lmasligi kerak" degani uchun ishlatmang — ayirish paytida noldan pastga tushsa, u eng katta songa "aylanib ketadi":

```go
var qolgan uint8 = 3
qolgan -= 5
fmt.Println(qolgan)
```

```
254
```

Xato yo'q, panic yo'q. Faqat butunlay noto'g'ri raqam. Bu — **integer underflow**, va u xavfsizlik zaifliklarining klassik manbai.

### Butun sonlar bo'linishi

```go
fmt.Println(7 / 2)      // 3   — butun bo'linish, kasr tashlanadi
fmt.Println(7.0 / 2.0)  // 3.5
fmt.Println(7 % 2)      // 1   — qoldiq
fmt.Println(-7 / 2)     // -3  — nolga qarab kesiladi
fmt.Println(-7 % 2)     // -1
```

```
3
3.5
1
-3
-1
```

Modulning boshidagi hikoyaga qayting. `float64` dan `int64` ga o'tkazish **kesadi, yaxlitlamaydi**:

```go
narxFloat := 3.9
fmt.Println(int64(narxFloat))              // 3
fmt.Println(int64(math.Round(narxFloat)))  // 4
```

```
3
4
```

> **⚠️ Amaliyotda**
>
> Pul bilan `float64` ishlatish — moliyaviy tizimlardagi eng qimmat xato. IEEE-754 ikkilik kasrlarda o'nlik sonlarni aniq ifodalay olmaydi:
>
> ```go
> a := 0.1
> b := 0.2
> fmt.Println(a + b)            // 0.30000000000000004
> fmt.Println(a+b == 0.3)       // false
> ```
>
> Ming marta qo'shsangiz, xato to'planadi. Bir to'lov tizimida kunlik hisobot summasi haqiqiy summadan 47 tiyinga farq qilib turardi va buxgalteriya har oy qo'lda tuzatardi.
>
> Yechim doim bitta: **pulni eng kichik birlikda butun sonda saqlang.** So'm emas — tiyin. Dollar emas — sent. `int64` tiyinda 92 kvintilliongacha yetadi, ya'ni bir necha million yillik davlat byudjeti uchun ham kifoya.
>
> Foizli hisob-kitob kerak bo'lsa (chegirma, komissiya), `float64` ga o'tmang — butun sonlarda hisoblang va yaxlitlash qoidasini aniq belgilang:
>
> ```go
> // 12% komissiya, yuqoriga yaxlitlash
> komissiya := (summa*12 + 99) / 100
> ```

### String, byte va rune

Go'da `string` — bu **o'zgarmas baytlar ketma-ketligi**, va u UTF-8 da kodlangan deb qabul qilinadi.

```go
s := "Salom, dunyo"
fmt.Println(len(s))   // 12 — baytlar soni

t := "Salom, o'zbegim"
fmt.Println(len(t))   // 16 — chunki ' bir bayt, lekin...
```

Endi qiziq holat:

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	s := "Ko'chа" // e'tibor: bu yerda kirillcha 'а' bor

	fmt.Println("len (bayt):", len(s))
	fmt.Println("RuneCount (belgi):", utf8.RuneCountInString(s))

	fmt.Println("s[0] =", s[0], "-> bu bayt, rune emas")

	fmt.Print("Baytlar: ")
	for i := 0; i < len(s); i++ {
		fmt.Printf("%d ", s[i])
	}
	fmt.Println()

	fmt.Print("Rune'lar: ")
	for _, r := range s {
		fmt.Printf("%c(%d) ", r, r)
	}
	fmt.Println()
}
```

```
len (bayt): 7
RuneCount (belgi): 6
s[0] = 75 -> bu bayt, rune emas
Baytlar: 75 111 39 99 209 130 97 
Rune'lar: K(75) o(111) '(39) c(99) а(1072) а? 
```

Asosiy xulosa: **`len(s)` baytlarni sanaydi, belgilarni emas.** Lotin harflari uchun ular bir xil, kirill, arab, xitoy yoki emoji uchun — yo'q. `s[i]` sizga `byte` (ya'ni `uint8`) qaytaradi, `for range` esa `rune` (ya'ni `int32`) beradi.

```go
// String -> baytlar va orqaga
b := []byte("Toshkent")
r := []rune("Toshkent")

fmt.Println(len(b), len(r))   // 8 8
fmt.Println(string(b[:3]))    // Tos
```

Bunda muhim tuzoq bor:

```go
n := 65
fmt.Println(string(rune(n)))  // "A" — to'g'ri
fmt.Println(strconv.Itoa(n))  // "65" — sonni matnga aylantirish
```

`string(65)` yozmang — u sizga `"65"` emas, `"A"` beradi. Go 1.15 dan beri `go vet` bu haqda ogohlantiradi.

### Matn va son o'rtasida konversiya

```go
package main

import (
	"fmt"
	"strconv"
)

func main() {
	// String -> son
	summa, err := strconv.ParseInt("4500000", 10, 64)
	if err != nil {
		fmt.Println("xato:", err)
		return
	}
	fmt.Println(summa)

	// Xato holat
	_, err = strconv.ParseInt("45o0", 10, 64)
	fmt.Println("xato:", err)

	// Son -> string
	fmt.Println(strconv.FormatInt(summa, 10))
	fmt.Println(strconv.Itoa(42))

	// float
	masofa, _ := strconv.ParseFloat("12.4", 64)
	fmt.Println(masofa)
}
```

```
4500000
xato: strconv.ParseInt: parsing "45o0": invalid syntax
4500000
42
12.4
```

`strconv.Atoi` va `strconv.Itoa` — `int` uchun qisqa shakllari. `A` bu yerda "ASCII" degani, C tilidan qolgan.

### 📝 O'zingizni sinang

**Test**

1. `var x int32 = 5; var y int64 = x` nima bo'ladi?
   A) Ishlaydi
   B) Kompilyatsiya xatosi
   C) Runtime panic
   D) `y` 0 bo'ladi

2. `len("Ko'cha")` (o'zbekcha apostrof bilan) nima qaytaradi?
   A) Belgilar sonini
   B) Baytlar sonini
   C) Rune'lar sonini
   D) Har doim 6

3. `var u uint8 = 3; u -= 5` dan keyin `u` nima?
   A) `-2`
   B) `0`
   C) `254`
   D) Panic

4. `int64(3.9)` nima qaytaradi?
   A) `4`
   B) `3`
   C) Kompilyatsiya xatosi
   D) `3.9`

5. `for _, r := range "salom"` da `r` ning tipi nima?
   A) `byte`
   B) `rune`
   C) `string`
   D) `int`

**Amaliy topshiriq**

1. TezYetkaz uchun `pul.go` faylini yozing. Unda ikkita funksiya bo'lsin: `SomdanTiyinga(som float64) int64` (yaxlitlash bilan, kesish emas) va `TiyindanMatn(tiyin int64) string` — `"45 000,00 so'm"` ko'rinishida qaytarsin (mingliklar ajratilgan). Bir nechta qiymatda sinab ko'ring: 0, 100, 4500000, 123456789.
2. `float64` bilan pul ishlashning xavfini o'zingiz isbotlang: 0.01 ni 10 000 marta qo'shadigan sikl yozing va natijani `100.0` bilan solishtiring. Keyin xuddi shu narsani `int64` tiyinda qiling. Ikkala natijani `docs/float-muammosi.md` da yozing.

**Mulohaza savollari**

1. Go avtomatik tip konversiyasini taqiqlaydi. Bu qanday xatolarni oldini oladi va kod yozishni qanchalik sekinlashtiradi? Sizningcha, savdo o'zini oqlaydimi?
2. `string` UTF-8 deb qabul qilinadi, lekin bu majburlanmaydi — `[]byte` dan istalgan baytlarni `string` ga aylantirish mumkin. Bu qanday muammoga olib kelishi mumkin?
3. `int` ning o'lchami platformaga bog'liq. Bu qanday holatlarda muammo tug'diradi va uni qanday oldini olish kerak?

---

## 2.3 Funksiyalar

Go'da funksiya — birinchi darajali qiymat. Uni o'zgaruvchiga berish, argument sifatida uzatish, boshqa funksiyadan qaytarish mumkin.

```go
func yetkazishNarxi(masofaKm float64, vaznKg float64) int64 {
	asos := int64(500000) // 5000 so'm
	kmNarx := int64(masofaKm * 100000)
	vaznQoshimcha := int64(0)
	if vaznKg > 5 {
		vaznQoshimcha = int64((vaznKg - 5) * 50000)
	}
	return asos + kmNarx + vaznQoshimcha
}
```

Bir xil tipdagi ketma-ket parametrlarni qisqartirish mumkin:

```go
func yetkazishNarxi(masofaKm, vaznKg float64) int64 { ... }
```

### Bir nechta qaytish qiymati

Bu — Go'ning eng ko'p ishlatiladigan imkoniyati. Xato ishlash butun idiomasi shunga qurilgan.

```go
package main

import (
	"errors"
	"fmt"
)

var ErrJudaOgir = errors.New("yuk kuryer uchun juda og'ir")

func kuryerTanla(vaznKg float64) (string, error) {
	switch {
	case vaznKg <= 0:
		return "", errors.New("vazn musbat bo'lishi kerak")
	case vaznKg <= 3:
		return "piyoda", nil
	case vaznKg <= 8:
		return "velosiped", nil
	case vaznKg <= 25:
		return "mototsikl", nil
	case vaznKg <= 200:
		return "avtomobil", nil
	default:
		return "", ErrJudaOgir
	}
}

func main() {
	for _, v := range []float64{2, 7, 40, 500, -1} {
		tur, err := kuryerTanla(v)
		if err != nil {
			fmt.Printf("%.0f kg -> xato: %v\n", v, err)
			continue
		}
		fmt.Printf("%.0f kg -> %s\n", v, tur)
	}
}
```

```
2 kg -> piyoda
7 kg -> velosiped
40 kg -> avtomobil
500 kg -> xato: yuk kuryer uchun juda og'ir
-1 kg -> xato: vazn musbat bo'lishi kerak
```

Konventsiya qat'iy: **`error` doim oxirgi qaytish qiymati**, va xato bo'lganda qolgan qiymatlar zero value bo'ladi. Bu qoidani buzmang — butun ekotizim shunga tayanadi.

`_` (blank identifier) kerak bo'lmagan qiymatni tashlab yuboradi:

```go
tur, _ := kuryerTanla(5)  // xatoni e'tiborsiz qoldiryapmiz
```

Buni ishlatishdan oldin ikki marta o'ylang. `_` yozish — "men bu xato bo'lishi mumkinligini bilaman va ataylab e'tiborsiz qoldiryapman" degani. Agar shunday bo'lmasa, xatoni ishlang.

### Nomlangan qaytish qiymatlari

```go
func buyurtmaHisobla(mahsulotlar []int64, chegirmaFoiz int) (jami int64, chegirma int64, tolov int64) {
	for _, narx := range mahsulotlar {
		jami += narx
	}
	chegirma = jami * int64(chegirmaFoiz) / 100
	tolov = jami - chegirma
	return // "naked return" — nomlangan qiymatlar qaytariladi
}

func main() {
	j, c, t := buyurtmaHisobla([]int64{1500000, 2300000, 700000}, 15)
	fmt.Println(j, c, t)
}
```

```
4500000 675000 3825000
```

Nomlangan qaytish qiymatlari dokumentatsiya sifatida foydali — `(int64, int64, int64)` dan ko'ra `(jami, chegirma, tolov int64)` ancha tushunarli. Lekin **naked return** (`return` so'zidan keyin hech narsa yozmaslik) uzun funksiyalarda o'qishni qiyinlashtiradi. Qisqa funksiyalarda mayli, uzunlarida — aniq yozing.

Nomlangan qaytish qiymatlarining haqiqiy foydasi `defer` bilan birga ochiladi, buni pastda ko'ramiz.

### Variadic funksiyalar

```go
func jamla(summalar ...int64) int64 {
	var jami int64
	for _, s := range summalar {
		jami += s
	}
	return jami
}

func main() {
	fmt.Println(jamla(1000, 2000, 3000))

	narxlar := []int64{1500000, 2300000, 700000}
	fmt.Println(jamla(narxlar...)) // slice'ni yoyish
}
```

```
6000
4500000
```

Funksiya ichida `summalar` oddiy `[]int64` bo'ladi. Hech qanday argument berilmasa — `nil` slice, bu ham normal ishlaydi.

### Closure — o'z muhitini eslab qoladigan funksiya

```go
package main

import "fmt"

func buyurtmaRaqamlovchi(prefiks string) func() string {
	hisob := 0
	return func() string {
		hisob++
		return fmt.Sprintf("%s-%04d", prefiks, hisob)
	}
}

func main() {
	toshkent := buyurtmaRaqamlovchi("TSH")
	samarqand := buyurtmaRaqamlovchi("SMQ")

	fmt.Println(toshkent())
	fmt.Println(toshkent())
	fmt.Println(samarqand())
	fmt.Println(toshkent())
}
```

```
TSH-0001
TSH-0002
SMQ-0001
TSH-0003
```

`hisob` o'zgaruvchisi funksiya tugagandan keyin ham yashab qoladi, chunki qaytarilgan closure unga havola qiladi. Ikkita chaqiruv — ikkita mustaqil `hisob`. Bu kuchli, lekin ehtiyot bo'ling: closure o'zgaruvchini **qiymatini emas, o'zini** ushlaydi.

### `defer` — kechiktirilgan bajarish

```go
package main

import "fmt"

func hisobotYoz() {
	fmt.Println("1. Fayl ochildi")
	defer fmt.Println("4. Fayl yopildi")

	fmt.Println("2. Ma'lumot yozildi")
	defer fmt.Println("3. Bufer tozalandi")

	fmt.Println("Asosiy ish tugadi")
}

func main() {
	hisobotYoz()
}
```

```
1. Fayl ochildi
2. Ma'lumot yozildi
Asosiy ish tugadi
3. Bufer tozalandi
4. Fayl yopildi
```

`defer` qilingan chaqiruvlar funksiya tugaganda **teskari tartibda** (LIFO — stack kabi) bajariladi. Ular funksiya qanday tugashidan qat'i nazar ishlaydi: oddiy `return` bo'ladimi, `panic` bo'ladimi.

Asosiy foydalanish — resurs ozod qilish:

```go
f, err := os.Open("buyurtmalar.csv")
if err != nil {
	return err
}
defer f.Close()   // ochilgan zahoti yopishni rejalashtiring
```

Muhim tuzoq: **`defer` ning argumentlari e'lon qilingan paytda hisoblanadi**, bajarilgan paytda emas.

```go
func misol() {
	x := 10
	defer fmt.Println("defer ko'rgan x:", x)  // 10 shu yerda "muzlatiladi"
	x = 99
	fmt.Println("oxirgi x:", x)
}
```

```
oxirgi x: 99
defer ko'rgan x: 10
```

Agar oxirgi qiymat kerak bo'lsa — closure ishlating:

```go
defer func() { fmt.Println("defer ko'rgan x:", x) }()  // 99
```

Va mana `defer` + nomlangan qaytish qiymati kombinatsiyasi:

```go
func xavfsizBolish(a, b int) (natija int, err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("panic tutildi: %v", r)
		}
	}()
	natija = a / b
	return
}

func main() {
	fmt.Println(xavfsizBolish(10, 2))
	fmt.Println(xavfsizBolish(10, 0))
}
```

```
5 <nil>
0 panic tutildi: runtime error: integer divide by zero
```

`defer` ichidagi funksiya nomlangan `err` o'zgaruvchisini o'zgartira oladi — chunki u `return` bajarilgandan **keyin**, lekin funksiya haqiqatan qaytishidan **oldin** ishlaydi.

> **🔧 Kapot ostida**
>
> `defer` qanday amalga oshirilgan? Uning tarixi Go'ning optimallashtirish yo'lini yaxshi ko'rsatadi.
>
> **Go 1.12 gacha:** har bir `defer` heap'da `_defer` struct allokatsiya qilardi va uni goroutine'ning bog'langan ro'yxatiga qo'shardi. Narxi ~50 nanosekund. Sikl ichida `defer` yozish sezilarli sekinlik edi.
>
> **Go 1.13:** ko'p holatlarda `_defer` struct stack'da joylashtiriladigan bo'ldi — heap allokatsiyasi yo'q. ~35 ns.
>
> **Go 1.14:** **open-coded defers**. Agar kompilyator funksiyada `defer` lar soni statik aniq bo'lsa (siklda emas, shart ostida bo'lsa ham mayli), u `defer` chaqiruvini funksiyaning `return` joylariga to'g'ridan-to'g'ri **inline qilib qo'yadi**. Qaysi `defer` bajarilishini bit-maska hal qiladi. Narxi ~1 ns — deyarli oddiy funksiya chaqiruvi.
>
> Buning amaliy natijasi: **zamonaviy Go'da `defer` dan qo'rqmang.** 2019-yilda yozilgan "defer sekin, tsikl ichida ishlatmang" degan maslahatlar eskirgan. Bitta istisno qoladi: sikl ichidagi `defer` funksiya tugagunicha to'planib boradi, ya'ni 10 000 martalik siklda 10 000 ta ochiq fayl bo'ladi. Bu tezlik emas, resurs muammosi.

### 📝 O'zingizni sinang

**Test**

1. Go konventsiyasiga ko'ra `error` qaytish qiymatlari orasida qayerda turadi?
   A) Birinchi
   B) Oxirgi
   C) Ahamiyatsiz
   D) Alohida kanalda

2. `defer` qilingan chaqiruvlar qanday tartibda bajariladi?
   A) E'lon qilingan tartibda
   B) Teskari tartibda (LIFO)
   C) Tasodifiy
   D) Parallel

3. `defer fmt.Println(x)` da `x` ning qiymati qachon hisoblanadi?
   A) `defer` bajarilganda
   B) `defer` e'lon qilinganda
   C) Funksiya boshida
   D) Har ikkalasida

4. Go 1.14 da qo'shilgan "open-coded defers" nima berdi?
   A) `defer` ni sikl ichida ishlatish imkonini
   B) `defer` narxini ~35 ns dan ~1 ns ga tushirdi
   C) `recover` ni kuchaytirdi
   D) `defer` ni goroutine'lar orasida ishlatish imkonini

5. `func f(nums ...int)` funksiyasiga slice uzatish uchun nima yozish kerak?
   A) `f(s)`
   B) `f(s...)`
   C) `f(...s)`
   D) `f(&s)`

**Amaliy topshiriq**

1. TezYetkaz uchun `narx.go` faylini yozing: `YetkazishNarxi(masofaKm, vaznKg float64, shoshilinch bool) (narx int64, err error)` funksiyasi. Qoidalar: asos 5000 so'm, har km uchun 1000 so'm, 5 kg dan ortiq har kg uchun 500 so'm, shoshilinch bo'lsa jami 40% ga oshadi. Manfiy masofa yoki vazn uchun xato qaytarsin. Barcha pul hisoblari `int64` tiyinda bo'lsin.
2. `buyurtmaRaqamlovchi` closure'ini kengaytiring: u sana prefiksini ham qo'shsin (`TSH-20260815-0001`) va o'nta raqamdan keyin avtomatik qaytadan boshlansin. Uchta turli shahar uchun uchta hisoblagich yaratib, aralash chaqiring va natija to'g'ri ekaniga ishonch hosil qiling.

**Mulohaza savollari**

1. Nomlangan qaytish qiymatlari + naked return qulaylik beradi, lekin ko'p jamoalar uni taqiqlaydi. Nima uchun? Qaysi holatlarda ular haqiqatan foydali?
2. `defer` funksiya darajasida ishlaydi, blok darajasida emas. Ya'ni `if` bloki ichidagi `defer` blok tugaganda emas, funksiya tugaganda bajariladi. Bu qanday xatolarga olib kelishi mumkin va qanday qochish kerak?
3. Closure o'zgaruvchini qiymati bo'yicha emas, havola bo'yicha ushlaydi. Bu concurrency bilan birlashganda qanday muammo tug'diradi? (Modul 6 da bunga qaytamiz — hozir taxmin qilib ko'ring.)

---

## 2.4 Boshqaruv strukturalari

Go'da boshqaruv strukturalari kam va sodda. `while` yo'q, `do-while` yo'q, ternary yo'q. Bor narsa: `if`, `for`, `switch`, `goto` (deyarli ishlatilmaydi).

### `if` va uning maxsus shakli

```go
if narx > 5000000 {
	fmt.Println("Qimmat buyurtma")
} else if narx > 2000000 {
	fmt.Println("O'rtacha")
} else {
	fmt.Println("Arzon")
}
```

Qavslar yo'q (qo'ysangiz `gofmt` olib tashlaydi), figurali qavs majburiy — bitta qatorli `if` da ham.

Eng foydali shakl — **initsializatsiya bilan `if`**:

```go
if tur, err := kuryerTanla(7); err != nil {
	fmt.Println("xato:", err)
} else {
	fmt.Println("kuryer:", tur)
}
// tur va err bu yerda mavjud emas — ular faqat if bloki ichida yashadi
```

Bu o'zgaruvchining ko'rinish sohasini (scope) minimal qiladi. Go kodida bu idioma hamma joyda uchraydi:

```go
if err := db.Ping(); err != nil {
	return fmt.Errorf("baza javob bermayapti: %w", err)
}
```

### `for` — yagona sikl

```go
// Klassik shakl
for i := 0; i < 5; i++ { }

// while ko'rinishi
n := 10
for n > 0 { n-- }

// cheksiz sikl
for { break }

// range bo'yicha
for indeks, qiymat := range slice { }
for kalit, qiymat := range mapa { }
for indeks, rune := range matn { }
for qiymat := range kanal { }
```

### `range` butun son bo'yicha — Go 1.22

> *Go 1.22+ talab qiladi*

```go
for i := range 5 {
	fmt.Print(i, " ")
}
```

```
0 1 2 3 4 
```

Kichik, lekin yoqimli yangilik. `for i := 0; i < 5; i++` yozishning uchdan bir qismi. Indeks kerak bo'lmasa:

```go
for range 3 {
	fmt.Println("qayta urinish")
}
```

### `switch` — Go'da kuchliroq

```go
package main

import "fmt"

func statusMatni(s int) string {
	switch s {
	case 0:
		return "yangi"
	case 1, 2:
		return "ishlanmoqda" // bir case'da bir nechta qiymat
	case 3:
		return "yo'lda"
	case 4:
		return "yetkazildi"
	default:
		return "noma'lum"
	}
}

func kuryerBahosi(reyting float64, buyurtmalar int) string {
	// shartsiz switch — if-else zanjirining o'rniga
	switch {
	case reyting >= 4.8 && buyurtmalar > 500:
		return "oltin kuryer"
	case reyting >= 4.5:
		return "ishonchli"
	case reyting >= 4.0:
		return "normal"
	default:
		return "tekshirish kerak"
	}
}

func main() {
	fmt.Println(statusMatni(2))
	fmt.Println(kuryerBahosi(4.9, 620))
	fmt.Println(kuryerBahosi(4.1, 30))
}
```

```
ishlanmoqda
oltin kuryer
normal
```

**Go'da `case` avtomatik `break` qiladi.** C dan kelganlar uchun bu katta yengillik — tasodifan keyingi case'ga "tushib ketish" (fallthrough) muammosi yo'q. Ataylab tushish kerak bo'lsa, `fallthrough` yozasiz (kamdan-kam kerak bo'ladi).

Shartsiz `switch` (`switch { case ... }`) — bu Go'dagi eng chiroyli idiomalardan biri. Uzun `if-else if` zanjirini ancha o'qiladigan qiladi.

### Label va sikldan chiqish

```go
package main

import "fmt"

func main() {
	kuryerlar := [][]string{
		{"Anvar", "Bobur"},
		{"Dilshod", "Elyor"},
		{"Farrux", "G'ayrat"},
	}

	qidirilayotgan := "Elyor"

Tashqi:
	for i, guruh := range kuryerlar {
		for j, ism := range guruh {
			if ism == qidirilayotgan {
				fmt.Printf("Topildi: guruh %d, o'rin %d\n", i, j)
				break Tashqi
			}
		}
	}
	fmt.Println("Qidiruv tugadi")
}
```

```
Topildi: guruh 1, o'rin 1
Qidiruv tugadi
```

Labelsiz `break` faqat ichki sikldan chiqardi. `break Tashqi` ikkalasidan ham chiqadi. `continue Tashqi` ham bor.

### 📝 O'zingizni sinang

**Test**

1. Go'da nechta sikl kalit so'zi bor?
   A) 3 (`for`, `while`, `do`)
   B) 2 (`for`, `while`)
   C) 1 (`for`)
   D) 4

2. `switch` da `case` bloki tugagandan keyin nima bo'ladi?
   A) Keyingi case'ga o'tadi
   B) Avtomatik `switch` dan chiqadi
   C) `break` yozish majburiy
   D) Xato beradi

3. `if v, err := f(); err != nil { }` da `v` qayerda ko'rinadi?
   A) Butun funksiyada
   B) Faqat `if` va uning `else` bloklarida
   C) Faqat `if` blokida
   D) Paket darajasida

4. `for i := range 5` qaysi versiyadan ishlaydi?
   A) 1.18
   B) 1.20
   C) 1.21
   D) 1.22

5. `break Tashqi` nima qiladi?
   A) `Tashqi` funksiyasidan chiqadi
   B) `Tashqi` label bilan belgilangan sikldan chiqadi
   C) Panic qiladi
   D) Faqat ichki sikldan chiqadi

**Amaliy topshiriq**

1. TezYetkaz uchun `StatusOtish(joriy, yangi OrderStatus) error` funksiyasini yozing: u status o'zgarishi qonuniy ekanini tekshirsin. Qoidalar: yangi → qabul qilindi → tayyorlanmoqda → yo'lda → yetkazildi. Har qanday statusdan "bekor qilindi" ga o'tish mumkin, lekin "yetkazildi" dan keyin hech qayerga o'tib bo'lmaydi. `switch` ishlating.
2. Kuryerlar ro'yxatidan (ism, reyting, joriy buyurtmalar soni) berilgan buyurtma uchun eng mos kuryerni topadigan funksiya yozing: reytingi 4.0 dan yuqori, joriy buyurtmalari 3 tadan kam bo'lganlar orasidan eng yuqori reytinglisi tanlansin. Ichma-ich sikl va label ishlating.

**Mulohaza savollari**

1. Go'da `while` yo'q, chunki `for` uning vazifasini bajaradi. Bu tilni soddalashtiradimi yoki kodni o'qishni qiyinlashtiradimi?
2. `switch` da avtomatik `break` — C ga nisbatan o'zgarish. C dizaynerlari nima uchun `fallthrough` ni standart qilishgan deb o'ylaysiz, va nima uchun bu yomon g'oya bo'lib chiqdi?
3. `if err := f(); err != nil` idiomasi o'zgaruvchi sohasini toraytiradi. Bu nima uchun muhim? Katta funksiyada keng sohali o'zgaruvchilar qanday xatolarga olib keladi?

---

## 2.5 Struct — ma'lumotni tuzish

Mahalla daftarini tasavvur qiling: har bir hovli uchun bir qator, qatorda ustunlar — xonadon raqami, egasining ismi, telefoni, necha kishi yashaydi. `struct` ana shu qatorning shakli.

```go
package main

import (
	"fmt"
	"time"
)

type Courier struct {
	ID          string
	FullName    string
	Phone       string
	Vehicle     string
	Rating      float64
	ActiveOrder int
	JoinedAt    time.Time
}

func main() {
	// 1-usul: maydon nomlari bilan (TAVSIYA ETILADI)
	k1 := Courier{
		ID:       "CUR-001",
		FullName: "Anvar Rasulov",
		Phone:    "+998901234567",
		Vehicle:  "mototsikl",
		Rating:   4.9,
		JoinedAt: time.Now(),
	}

	// 2-usul: tartib bo'yicha (MO'RT — maydon qo'shilsa buziladi)
	k2 := Courier{"CUR-002", "Bobur Aliyev", "+998907654321", "velosiped", 4.6, 1, time.Now()}

	// 3-usul: bo'sh, keyin to'ldirish
	var k3 Courier
	k3.ID = "CUR-003"
	k3.FullName = "Dilshod Ergashev"

	fmt.Printf("%s — %s (%.1f)\n", k1.ID, k1.FullName, k1.Rating)
	fmt.Printf("%s — %s (%.1f)\n", k2.ID, k2.FullName, k2.Rating)
	fmt.Printf("%s — %s (%.1f)\n", k3.ID, k3.FullName, k3.Rating)

	fmt.Printf("%+v\n", k3)
}
```

```
CUR-001 — Anvar Rasulov (4.9)
CUR-002 — Bobur Aliyev (4.6)
CUR-003 — Dilshod Ergashev (0.0)
{ID:CUR-003 FullName:Dilshod Ergashev Phone: Vehicle: Rating:0 ActiveOrder:0 JoinedAt:0001-01-01 00:00:00 +0000 UTC}
```

**Doim maydon nomlari bilan yozing.** Ikkinchi usulda kimdir struct'ga o'rtaga yangi maydon qo'shsa, sizning kodingiz jimgina noto'g'ri ishlay boshlaydi yoki kompilyatsiya xatosi beradi. Birinchi usulda hech narsa buzilmaydi.

`%+v` — struct'ni maydon nomlari bilan chiqaradi. Debug uchun eng foydali format. `%#v` esa Go sintaksisida chiqaradi.

### Struct — bu qiymat (value)

Bu Go'ni tushunish uchun kalit tushuncha:

```go
package main

import "fmt"

type Order struct {
	ID    string
	Total int64
}

func chegirmaBer(o Order) {
	o.Total = o.Total / 2   // NUSXAni o'zgartiryapmiz
}

func chegirmaBerToGri(o *Order) {
	o.Total = o.Total / 2   // ASLINI o'zgartiryapmiz
}

func main() {
	buyurtma := Order{ID: "ORD-1", Total: 4000000}

	chegirmaBer(buyurtma)
	fmt.Println("qiymat bo'yicha:", buyurtma.Total)

	chegirmaBerToGri(&buyurtma)
	fmt.Println("pointer bo'yicha:", buyurtma.Total)

	// Tayinlash ham nusxalaydi
	nusxa := buyurtma
	nusxa.ID = "ORD-2"
	fmt.Println(buyurtma.ID, nusxa.ID)
}
```

```
qiymat bo'yicha: 4000000
pointer bo'yicha: 2000000
ORD-1 ORD-2
```

Go'da struct funksiyaga uzatilganda **to'liq nusxalanadi**. Bu Java yoki Python'dan kelganlar uchun katta farq — u yerda obyektlar havola bo'yicha uzatiladi.

### Embedding — kompozitsiya

Go'da meros yo'q, lekin **embedding** bor:

```go
package main

import (
	"fmt"
	"time"
)

type Audit struct {
	CreatedAt time.Time
	UpdatedAt time.Time
	CreatedBy string
}

type Order struct {
	Audit               // embedded — nomsiz maydon
	ID       string
	Total    int64
}

type Merchant struct {
	Audit
	ID   string
	Name string
}

func main() {
	o := Order{
		Audit: Audit{CreatedAt: time.Now(), CreatedBy: "admin"},
		ID:    "ORD-1",
		Total: 4500000,
	}

	// Embedded maydonlarga to'g'ridan-to'g'ri murojaat
	fmt.Println(o.CreatedBy)
	fmt.Println(o.Audit.CreatedBy) // xuddi shu narsa, to'liq yo'l bilan

	o.UpdatedAt = time.Now()
	fmt.Println(o.UpdatedAt.IsZero())
}
```

```
admin
admin
false
```

`Audit` struct'i `Order` ichiga "singdirilgan". Uning maydonlari `Order` ning o'z maydonlaridek ko'rinadi. Bu meros emas — `Order` `Audit` "emas", u shunchaki `Audit` ni **o'z ichiga oladi** va uning maydonlarini yuqoriga ko'taradi (promotion).

Nom to'qnashsa, tashqi struct'niki ustun keladi:

```go
type Order struct {
	Audit
	ID        string
	CreatedBy string  // Audit.CreatedBy ni "soyalaydi"
}

// o.CreatedBy       -> Order.CreatedBy
// o.Audit.CreatedBy -> Audit.CreatedBy
```

### Struct'ni solishtirish

```go
type Point struct{ X, Y int }

a := Point{1, 2}
b := Point{1, 2}
fmt.Println(a == b)   // true
```

Barcha maydonlari solishtiriladigan bo'lsa, struct ham solishtiriladi va `map` da kalit sifatida ishlatiladi. Ammo agar ichida `slice`, `map` yoki `func` bo'lsa — `==` kompilyatsiya xatosi beradi.

```go
type Order struct {
	ID    string
	Items []string   // slice!
}
// a == b  ->  invalid operation: struct containing []string cannot be compared
```

Bunday holatda `reflect.DeepEqual` yoki qo'lda yozilgan `Equal` metodidan foydalaniladi.

> **🔧 Kapot ostida**
>
> Struct xotirada qanday joylashadi? Maydonlar e'lon tartibida ketma-ket yotadi, lekin ular orasiga **padding** — bo'sh baytlar qo'shiladi, chunki protsessor ma'lumotni tabiiy chegaralarda o'qishni afzal ko'radi (`int64` 8 baytga karrali manzilda bo'lishi kerak).
>
> ```go
> type Yomon struct {
>     a bool   // 1 bayt
>     b int64  // 8 bayt
>     c bool   // 1 bayt
> }  // unsafe.Sizeof = 24
>
> type Yaxshi struct {
>     b int64  // 8 bayt
>     a bool   // 1 bayt
>     c bool   // 1 bayt
> }  // unsafe.Sizeof = 16
> ```
>
> Ikkalasida ham bir xil ma'lumot, lekin birinchisi 50% ko'proq joy oladi: `a` dan keyin 7 bayt padding, `c` dan keyin yana 7 bayt "tail padding" qo'yiladi.
>
> Bir dona struct uchun bu ahamiyatsiz. Ammo 10 million buyurtmani xotirada saqlasangiz — 80 MB farq qiladi, va bu kesh samaradorligiga ham urib, dasturni sekinlashtiradi.
>
> **Amaliy qoida:** maydonlarni kattadan kichikka tartiblang (`int64`, `float64`, pointer, `string`, `int32`, `int16`, `bool`). `fieldalignment` linteri (`go vet -vettool`, yoki `golangci-lint` ichida) buni avtomatik topadi.
>
> `unsafe.Sizeof()` bilan o'zingiz tekshirib ko'rishingiz mumkin — bu `unsafe` paketining zararsiz, kompilyatsiya paytida hisoblanadigan qismi.

### 📝 O'zingizni sinang

**Test**

1. Struct funksiyaga qiymat bo'yicha uzatilganda nima bo'ladi?
   A) Havola uzatiladi
   B) To'liq nusxa yaratiladi
   C) Faqat pointer nusxalanadi
   D) Kompilyatsiya xatosi

2. `%+v` formati nima ko'rsatadi?
   A) Faqat qiymatlarni
   B) Maydon nomlari bilan qiymatlarni
   C) Go sintaksisida
   D) Tipni

3. Embedding merosdan nimasi bilan farq qiladi?
   A) Hech nima bilan
   B) Embedded tip maydonlari yuqoriga ko'tariladi, lekin bu "is-a" munosabati emas
   C) Embedding faqat interfeyslar uchun ishlaydi
   D) Embedding sekinroq

4. Ichida `[]string` maydoni bor struct'ni `==` bilan solishtirsa nima bo'ladi?
   A) Ishlaydi, slice'lar element-element solishtiriladi
   B) Ishlaydi, slice pointer'lari solishtiriladi
   C) Kompilyatsiya xatosi
   D) Runtime panic

5. Struct maydonlarini kattadan kichikka tartiblash nimaga yordam beradi?
   A) Kod o'qishga
   B) Padding tufayli yo'qoladigan xotirani kamaytirishga
   C) Kompilyatsiya tezligiga
   D) JSON serializatsiyaga

**Amaliy topshiriq**

1. TezYetkaz'ning to'liq domen modelini `models.go` da yozing: `Audit` (yaratilgan/o'zgartirilgan vaqt, kim tomonidan), `Customer`, `Merchant`, `Courier`, `OrderItem`, `Order`. `Order` ichida `[]OrderItem` bo'lsin va u `Customer`, `Merchant`, `Courier` ID'lariga havola qilsin. Barchasida `Audit` embedded bo'lsin va JSON teglari to'liq bo'lsin.
2. Har bir struct uchun `unsafe.Sizeof` ni chiqaruvchi dastur yozing. Keyin maydonlarni kattadan kichikka qayta tartiblang va o'lchamlarni solishtiring. Natijani `docs/struct-alignment.md` da jadval qilib yozing.

**Mulohaza savollari**

1. Struct'ning qiymat semantikasi (nusxalanishi) qanday afzallik beradi? Katta struct'larni tez-tez uzatish qanday muammo tug'diradi va uni qanday hal qilasiz?
2. Embedding "is-a" emas, "has-a" munosabati. Lekin sintaktik jihatdan u merosga juda o'xshaydi. Bu chalkashtirishi mumkinmi? Qaysi holatda embedding o'rniga oddiy nomlangan maydon ishlatgan ma'qul?
3. Struct maydonlarini xotira uchun optimallashtirish o'qish qulayligini buzishi mumkin (mantiqan bog'liq maydonlar ajralib qoladi). Bu savdoni qachon qilish kerak, qachon kerak emas?

---

## 2.6 Pointer va qiymat semantikasi

Pointer — bu boshqa qiymatning xotiradagi **manzili**. C dan farqli o'laroq, Go'da pointer arifmetikasi yo'q (`p++` qilib bo'lmaydi), shuning uchun ular ancha xavfsiz.

```go
package main

import "fmt"

func main() {
	narx := int64(4500000)

	p := &narx           // narx ning manzilini olamiz
	fmt.Println(p)       // manzil, masalan 0xc000012345
	fmt.Println(*p)      // dereferens — qiymatni olamiz

	*p = 5000000         // pointer orqali o'zgartiramiz
	fmt.Println(narx)

	var bosh *int64      // e'lon qilingan, lekin hech narsani ko'rsatmayapti
	fmt.Println(bosh == nil)
	// fmt.Println(*bosh)  // PANIC: nil pointer dereference
}
```

```
0xc0000140a0
4500000
5000000
true
```

`&` — manzil olish, `*` — manzil bo'yicha qiymatga murojaat qilish (dereferens).

### `new` va `&Struct{}`

```go
p1 := new(Order)              // *Order, barcha maydonlar zero value
p2 := &Order{ID: "ORD-1"}     // *Order, boshlang'ich qiymat bilan

fmt.Println(p1.ID == "")      // true
fmt.Println(p2.ID)            // ORD-1
```

Amaliyotda `&Order{...}` deyarli har doim ishlatiladi, `new` kamdan-kam.

Diqqat qiling: `p2.ID` deb yozdik, `(*p2).ID` emas. Go pointer orqali maydonga murojaat qilishda **avtomatik dereferens** qiladi. Bu qulaylik uchun.

### Qachon pointer, qachon qiymat?

Bu savol Go'da eng ko'p beriladigan savollardan biri. Amaliy javob:

**Pointer ishlating, agar:**
- Funksiya qabul qilgan qiymatni o'zgartirishi kerak bo'lsa
- Struct katta bo'lsa (taxminan 4-5 mashina so'zidan katta, ya'ni ~40 baytdan yuqori)
- "Yo'q" holatini ifodalash kerak bo'lsa (`nil` — qiymat berilmagan)
- Tip `sync.Mutex` yoki uni o'z ichiga olgan bo'lsa — nusxalanishi mumkin emas

**Qiymat ishlating, agar:**
- Struct kichik bo'lsa (`time.Time`, `Point`, ID-lar)
- O'zgarmas (immutable) bo'lishini xohlasangiz
- Concurrency bor va nusxa berish xavfsizroq bo'lsa

Ikkilanib qolsangiz — qiymatdan boshlang. Profiling ko'rsatsa, pointer'ga o'tasiz.

> **⚠️ Amaliyotda**
>
> Bir loyihada shunday kod bor edi:
>
> ```go
> type Cache struct {
>     mu    sync.Mutex
>     items map[string]*Order
> }
>
> func (c Cache) Get(id string) *Order {   // ← QIYMAT qabul qilgich!
>     c.mu.Lock()
>     defer c.mu.Unlock()
>     return c.items[id]
> }
> ```
>
> Ko'rinishidan hammasi joyida — mutex bor, `defer Unlock` bor. Lekin `Get` metodi `Cache` ni **qiymat bo'yicha** oladi, ya'ni har chaqiruvda `sync.Mutex` ning nusxasi yaratiladi. Har bir goroutine o'zining shaxsiy qulfini qulflaydi. Himoya nolga teng.
>
> Bu race condition oyiga bir-ikki marta buzilgan ma'lumot ko'rinishida chiqardi, takrorlab bo'lmasdi, va sabab olti oy topilmadi.
>
> Ikkita himoya bor. Birinchisi: `sync.Mutex` bor tipda **doim pointer qabul qilgich** ishlating. Ikkinchisi: `go vet` buni `copylocks` tekshiruvi bilan topadi — CI'da `go vet ./...` majburiy bo'lsin.

### Pointer va slice/map

Slice va map allaqachon ichida pointer saqlaydi. Shuning uchun ularni pointer bilan uzatish odatda kerak emas:

```go
func qoshimchaQosh(items []string) {
	if len(items) > 0 {
		items[0] = "o'zgartirildi"   // ASLI o'zgaradi
	}
	items = append(items, "yangi")   // asliga TA'SIR QILMASLIGI mumkin
}
```

Nima uchun birinchisi ishlaydi-yu, ikkinchisi yo'q — bu Modul 3 ning asosiy mavzusi. Hozircha shuni eslab qoling: **slice elementini o'zgartirish asliga ta'sir qiladi, `append` qilish esa har doim ham qilmaydi.**

### 📝 O'zingizni sinang

**Test**

1. Go'da pointer arifmetikasi bormi?
   A) Ha, C dagi kabi
   B) Yo'q, taqiqlangan
   C) Faqat `unsafe` paketi orqali
   D) Faqat slice'lar uchun

2. `p := &Order{}; p.ID = "x"` — nima uchun `(*p).ID` yozish shart emas?
   A) Bu xato, `(*p).ID` yozish kerak
   B) Go avtomatik dereferens qiladi
   C) `p` aslida pointer emas
   D) Faqat `struct` uchun shunday

3. `sync.Mutex` bor struct uchun metod qabul qilgichi qanday bo'lishi kerak?
   A) Qiymat
   B) Pointer
   C) Ahamiyatsiz
   D) Interfeys

4. `nil` pointer'ni dereferens qilsangiz nima bo'ladi?
   A) `nil` qaytadi
   B) Zero value qaytadi
   C) Runtime panic
   D) Kompilyatsiya xatosi

5. Qaysi holatda pointer ishlatish tavsiya etiladi?
   A) Kichik `Point{X, Y int}` struct'ini uzatishda
   B) Funksiya struct'ni o'zgartirishi kerak bo'lganda
   C) Har doim, tezlik uchun
   D) Faqat interfeys bilan ishlaganda

**Amaliy topshiriq**

1. `Order` struct'i uchun ikkita funksiya yozing: `StatusOzgartirQiymat(o Order, yangi OrderStatus)` va `StatusOzgartirPointer(o *Order, yangi OrderStatus)`. Ikkalasini chaqirib, natijani chiqaring va farqni tushuntiruvchi izoh yozing.
2. `Cache` struct'ini `sync.Mutex` bilan yozing va ataylab qiymat qabul qilgichli metod qo'shing. `go vet ./...` ishga tushiring va u nima deyishini `docs/copylocks.txt` ga yozing. Keyin tuzating.

**Mulohaza savollari**

1. Go'da pointer arifmetikasi yo'qligi qanday xatolarni oldini oladi? Buning evaziga qanday imkoniyat yo'qotilgan?
2. "Ikkilansangiz qiymatdan boshlang" maslahati qanchalik universal? Qaysi domenda (masalan, yuqori yuklamali tarmoq xizmatida) bu maslahat noto'g'ri bo'lishi mumkin?
3. `nil` pointer dereference — Go'da hali ham eng ko'p uchraydigan runtime panic. Til uni kompilyatsiya paytida topa olishi uchun nima kerak bo'lardi va nima uchun Go bu yo'ldan bormagan?

---

## Xulosa

- Go'da har bir o'zgaruvchi **zero value** oladi: sonlar `0`, `string` `""`, pointer/slice/map/chan `nil`. Initsializatsiya qilinmagan xotira degan tushuncha yo'q. Tiplaringizni zero value'si darhol ishlatishga yaroqli bo'ladigan qilib dizayn qiling.
- Hech qanday **yashirin tip konversiyasi** yo'q — `int` dan `int64` ga ham qo'lda o'tkazasiz. Bu g'ashga tegadi, lekin jimgina ma'lumot yo'qotishning oldini oladi.
- **Pulni hech qachon `float64` da saqlamang.** `int64` da eng kichik birlikda (tiyin, sent) saqlang. `int64(3.9)` yaxlitlamaydi, kesadi — bu bilan real pul yo'qoladi.
- `string` — o'zgarmas baytlar ketma-ketligi. `len()` baytlarni sanaydi, `for range` esa rune'larni beradi. Kirill, arab, emoji bilan ishlaganda bu farq hal qiluvchi.
- Funksiyalar bir nechta qiymat qaytaradi va `error` doim oxirgi bo'ladi. `defer` resurs ozod qilish uchun ishlatiladi va Go 1.14 dan beri deyarli bepul (~1 ns) — undan qo'rqmang.
- `switch` avtomatik `break` qiladi va shartsiz shakli (`switch { case ... }`) uzun `if-else` zanjirlarini almashtiradi. Go 1.22 dan `for i := range 5` yozish mumkin.
- **Struct — qiymat.** Funksiyaga uzatilganda to'liq nusxalanadi. Embedding meros emas, kompozitsiya: maydonlar yuqoriga ko'tariladi, lekin "is-a" munosabati yo'q.
- Maydonlar tartibi struct hajmiga ta'sir qiladi (padding). Millionlab obyekt bilan ishlaganda kattadan kichikka tartiblash sezilarli xotira tejaydi.
- `sync.Mutex` bor tipda **doim pointer qabul qilgich** ishlating. `go vet` ning `copylocks` tekshiruvi bu xatoni topadi — CI'da majburiy qiling.

---

## 🏁 Modul yakuniy sinovi

**Test**

1. `var m map[string]int` e'lonidan keyin `m["a"] = 1` nima qiladi?
   A) Ishlaydi
   B) Panic: assignment to entry in nil map
   C) Kompilyatsiya xatosi
   D) Jimgina e'tiborsiz qoldiriladi

2. `const ( A = iota; B; C )` da `C` ning qiymati nima?
   A) 0
   B) 1
   C) 2
   D) 3

3. `fmt.Println(int64(7) / int64(2))` nima chiqaradi?
   A) `3.5`
   B) `3`
   C) `4`
   D) Kompilyatsiya xatosi

4. `defer` qilingan `fmt.Println(x)` da `x` keyinchalik o'zgarsa, nima chop etiladi?
   A) O'zgargan qiymat
   B) `defer` e'lon qilingan paytdagi qiymat
   C) Zero value
   D) Panic

5. `for i, c := range "олма"` (kirillcha) da `i` qanday o'sadi?
   A) 0, 1, 2, 3
   B) 0, 2, 4, 6
   C) Har rune'ning bayt uzunligiga qarab
   D) Doim 1 ga

6. Embedded struct maydoni bilan tashqi struct maydoni nomi to'qnashsa, `o.X` qaysini beradi?
   A) Embedded'nikini
   B) Tashqi struct'nikini
   C) Kompilyatsiya xatosi
   D) Ikkalasini

7. `var u uint = 0; u--` dan keyin `u` qanday qiymat oladi?
   A) `-1`
   B) `0`
   C) Tipning maksimal qiymati
   D) Panic

8. Qaysi holatda struct'ni `==` bilan solishtirib bo'lmaydi?
   A) Ichida `time.Time` bo'lsa
   B) Ichida `[]int` bo'lsa
   C) Ichida pointer bo'lsa
   D) Ichida embedded struct bo'lsa

9. `func f() (n int, err error)` da `defer func() { n = 100 }()` yozilsa va funksiya `return 5, nil` qilsa, nima qaytadi?
   A) `5, nil`
   B) `100, nil`
   C) `0, nil`
   D) Kompilyatsiya xatosi

10. Go 1.14 dagi "open-coded defers" nima o'zgartirdi?
    A) `defer` sikl ichida ishlaydigan bo'ldi
    B) `defer` narxi ~35 ns dan ~1 ns ga tushdi
    C) `recover` ishonchli bo'ldi
    D) `defer` goroutine'lar orasida ishlaydigan bo'ldi

**Mini-loyiha**

TezYetkaz'ning hisob-kitob yadrosini yozing. Yangi fayl — `pricing.go`, plus unga tegishli `models.go`:

1. **Modellar.** `Audit`, `Customer`, `Merchant`, `Courier`, `OrderItem`, `Order` struct'larini yozing. `Order` ichida `Items []OrderItem`, status (`OrderStatus` tipi, `iota` bilan), masofa (`float64` km), umumiy vazn (`float64` kg) bo'lsin. Barcha pul maydonlari `int64` tiyinda.

2. **Narx hisoblash.** `func (o Order) Hisobla(chegirmaFoiz int) (mahsulotlar, yetkazish, chegirma, jami int64, err error)` — nomlangan qaytish qiymatlari bilan. Qoidalar:
   - Mahsulotlar summasi = barcha `OrderItem` larning narx × miqdor yig'indisi
   - Yetkazish = 5000 so'm asos + har km uchun 1000 so'm + 5 kg dan ortiq har kg uchun 500 so'm
   - Chegirma faqat mahsulotlar summasiga qo'llaniladi, yetkazishga emas
   - Chegirma foizi 0–50 oralig'ida bo'lsin, aks holda xato
   - Buyurtmada mahsulot bo'lmasa — xato

3. **Status mashinasi.** `func (o *Order) StatusOzgartir(yangi OrderStatus) error` — ruxsat etilgan o'tishlarni `switch` bilan tekshirsin va noqonuniy o'tishda tushunarli xato qaytarsin.

4. **Formatlash.** `func TiyinFormat(t int64) string` — `4500000` ni `"45 000,00 so'm"` ga aylantirsin. Manfiy qiymatlarni ham to'g'ri ishlasin.

5. **Tekshirish.** `main.go` da kamida beshta turli buyurtma yarating (bo'sh buyurtma, katta chegirma, og'ir yuk, uzoq masofa, noqonuniy status o'tishi) va har birining natijasini chiqaring.

6. **Optimallashtirish.** `unsafe.Sizeof` bilan barcha struct'larning hajmini o'lchang, maydonlarni qayta tartiblab optimallashtiring, natijani `docs/struct-alignment.md` da hujjatlashtiring.

Yakunda `go vet ./...` toza o'tishi va `go fmt ./...` hech narsani o'zgartirmasligi kerak.
