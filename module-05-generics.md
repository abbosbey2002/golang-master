# Modul 5 — Generics va zamonaviy til imkoniyatlari

2021-yilda bir Go loyihasining `utils` paketida shunday fayllar bor edi:

```
utils/
├── int_slice.go        // ContainsInt, FilterInts, MapInts, SumInts
├── int64_slice.go      // ContainsInt64, FilterInt64s, ...
├── string_slice.go     // ContainsString, FilterStrings, ...
├── float_slice.go      // ...
├── order_slice.go      // ...
└── courier_slice.go    // ...
```

Olti fayl, har birida bir xil beshta funksiya, faqat tip nomlari boshqa. 1200 qator kod, undagi mantiq esa 200 qatorga sig'adi. Kimdir `FilterInts` da bug topsa, uni oltita joyda tuzatishi kerak edi — va har safar birortasi unutilardi.

Muqobil yechim ham bor edi: `interface{}` ishlatish. Lekin unda tip xavfsizligi yo'qolardi, har bir chaqiruvda type assertion yozish kerak edi, va tezlik pasayardi.

2022-yilning martida Go 1.18 chiqdi va bu ikki yomon variantdan uchinchi, to'g'ri yo'lni ochdi. Bu modul aynan shu haqda — hamda undan keyingi to'rt yilda qo'shilgan barcha zamonaviy imkoniyatlar haqida: `slices`, `maps`, `min`/`max`, iteratorlar. Bularning barchasi 2022-2025 yillar orasida paydo bo'lgan, ya'ni internetdagi Go materiallarining katta qismida umuman yo'q.

---

## 5.1 Generics: nima uchun kerak bo'ldi

> *Bu bo'limdagi barcha kodlar Go 1.18+ talab qiladi*

Muammoni aniq ko'ramiz. TezYetkaz'da kuryerlar va do'konlar ro'yxatidan shart bo'yicha filtrlash kerak.

Generics'gacha ikkita yo'l bor edi.

**Yo'l 1 — har tip uchun alohida funksiya:**

```go
func FilterCouriers(s []Courier, f func(Courier) bool) []Courier {
	var natija []Courier
	for _, v := range s {
		if f(v) { natija = append(natija, v) }
	}
	return natija
}

func FilterMerchants(s []Merchant, f func(Merchant) bool) []Merchant {
	var natija []Merchant
	for _, v := range s {
		if f(v) { natija = append(natija, v) }
	}
	return natija
}
// ... va yana o'nlab
```

**Yo'l 2 — `interface{}`:**

```go
func Filter(s []interface{}, f func(interface{}) bool) []interface{} {
	// ...
}

// Chaqirish og'riqli:
kuryerlarIface := make([]interface{}, len(kuryerlar))
for i, k := range kuryerlar { kuryerlarIface[i] = k }

natija := Filter(kuryerlarIface, func(v interface{}) bool {
	return v.(Courier).Rating > 4.5   // type assertion, panic xavfi
})
```

Ikkalasi ham yomon. Endi generics bilan:

```go
package main

import "fmt"

func Filter[T any](s []T, f func(T) bool) []T {
	var natija []T
	for _, v := range s {
		if f(v) {
			natija = append(natija, v)
		}
	}
	return natija
}

type Courier struct {
	Name   string
	Rating float64
}

func main() {
	kuryerlar := []Courier{
		{"Anvar", 4.9}, {"Bobur", 4.2}, {"Dilshod", 4.7},
	}
	sonlar := []int{1, 2, 3, 4, 5, 6}

	yaxshi := Filter(kuryerlar, func(k Courier) bool { return k.Rating >= 4.5 })
	juftlar := Filter(sonlar, func(n int) bool { return n%2 == 0 })

	fmt.Println(yaxshi)
	fmt.Println(juftlar)
}
```

```
[{Anvar 4.9} {Dilshod 4.7}]
[2 4 6]
```

Bitta funksiya, har qanday tip uchun, to'liq tip xavfsizligi bilan. `Filter(kuryerlar, ...)` yozganingizda `T` ni kompilyator o'zi aniqlaydi — `[Courier]` deb yozish shart emas.

Va eng muhimi: `f` funksiyasining ichida `k` aynan `Courier` tipida. Type assertion yo'q, panic xavfi yo'q, IDE avtoto'ldirish ishlaydi.

### Sintaksis

```go
func Nomi[T1 Constraint1, T2 Constraint2](parametrlar) natija { }
```

Kvadrat qavs ichida **tip parametrlari** e'lon qilinadi. Har biriga **cheklov** (constraint) beriladi — bu tip qanday bo'lishi mumkinligini belgilaydi.

`any` — eng keng cheklov, `interface{}` ning taxallusi (Go 1.18 da qo'shilgan). Har qanday tip.

### 📝 O'zingizni sinang

**Test**

1. Generics qaysi Go versiyasida qo'shildi?
   A) 1.16
   B) 1.17
   C) 1.18
   D) 1.21

2. `func F[T any](s []T)` da `T` nima?
   A) O'zgaruvchi
   B) Tip parametri
   C) Interfeys
   D) Konstanta

3. `any` nima?
   A) Yangi tip
   B) `interface{}` ning taxallusi
   C) `nil` ning sinonimi
   D) Kalit so'z

4. `Filter(kuryerlar, f)` chaqirishda `[Courier]` yozish shartmi?
   A) Ha, doim
   B) Yo'q, kompilyator aniqlaydi
   C) Faqat struct'lar uchun
   D) Faqat bir nechta tip parametri bo'lsa

5. Generics'gacha bo'lgan `interface{}` yondashuvining asosiy kamchiligi nima edi?
   A) Sekin kompilyatsiya
   B) Tip xavfsizligi yo'qolishi va type assertion zarurati
   C) Ko'p xotira
   D) Sintaksis murakkabligi

**Amaliy topshiriq**

1. TezYetkaz uchun generic yordamchilar to'plamini yozing: `Filter[T]`, `Map[T, U]`, `Reduce[T, U]`, `Find[T]` (birinchi mos elementni va topilganini qaytarsin), `GroupBy[T, K]` (`map[K][]T` qaytarsin). Barchasini kuryerlar va buyurtmalar ustida sinab ko'ring.
2. Xuddi shu beshta funksiyani generics'siz — `Courier` va `Order` uchun alohida-alohida — yozing. Ikkala versiyaning umumiy qator sonini solishtiring va `docs/generics-lines.md` da yozing.

**Mulohaza savollari**

1. Go 2012-yildan 2022-yilgacha generics'siz yashadi. Nima uchun bunchalik uzoq kutildi deb o'ylaysiz? Til dizaynerlari nimadan qo'rqishgan?
2. `Filter` funksiyasi generic bo'lganda kompilyator qanday kod yasaydi? Har tip uchun alohida nusxami yoki bitta umumiy nusxami? Bu qaysi savdolar bilan bog'liq?
3. Generics qo'shilishi Go'ning "soddalik" falsafasiga zid emasmi? Qaysi chegara kesib o'tilmagan?

---

## 5.2 Cheklovlar (constraints)

`any` har qanday tipni qabul qiladi, lekin unda siz tip bilan deyarli hech narsa qila olmaysiz — `+` ham, `<` ham ishlamaydi, chunki kompilyator tipning nimaligini bilmaydi.

Cheklovlar ana shu muammoni yechadi.

```go
package main

import "fmt"

// Cheklov — interfeys, lekin metodlar emas, TIPLAR ro'yxati bilan
type Number interface {
	~int | ~int8 | ~int16 | ~int32 | ~int64 |
		~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 |
		~float32 | ~float64
}

func Sum[T Number](s []T) T {
	var jami T
	for _, v := range s {
		jami += v      // ISHLAYDI — kompilyator T sonli tip ekanini biladi
	}
	return jami
}

type Tiyin int64   // o'z tipimiz

func main() {
	fmt.Println(Sum([]int{1, 2, 3}))
	fmt.Println(Sum([]float64{1.5, 2.5}))
	fmt.Println(Sum([]Tiyin{1500000, 2300000}))   // ~int64 tufayli ishlaydi
}
```

```
6
4
3800000
```

### `~` belgisi nimani anglatadi

Bu eng ko'p savol tug'diradigan sintaksis. `~int64` degani — "asosiy tipi (underlying type) `int64` bo'lgan har qanday tip".

```go
type Number interface { int64 }    // faqat aynan int64
type Number interface { ~int64 }   // int64 va undan yasalgan barcha tiplar
```

`type Tiyin int64` ning asosiy tipi `int64`. Agar `~` bo'lmasa, `Tiyin` cheklovga tushmasdi. Amaliyotda deyarli har doim `~` yozish kerak — aks holda foydalanuvchilar o'z domen tiplarini ishlata olmaydi.

### Metodli cheklovlar

Cheklov oddiy interfeys ham bo'lishi mumkin:

```go
type Stringer interface {
	String() string
}

func BarchasiniMatnga[T Stringer](s []T) []string {
	natija := make([]string, len(s))
	for i, v := range s {
		natija[i] = v.String()
	}
	return natija
}
```

Va aralash ham bo'ladi — tiplar to'plami plus metodlar:

```go
type SonliStringer interface {
	~int | ~int64
	String() string
}
```

### `comparable` va `cmp.Ordered`

Go standart kutubxonasida ikkita muhim tayyor cheklov bor.

**`comparable`** — `==` va `!=` bilan solishtiriladigan tiplar. Map kalitlari uchun zarur:

```go
func Keys[K comparable, V any](m map[K]V) []K {
	natija := make([]K, 0, len(m))
	for k := range m {
		natija = append(natija, k)
	}
	return natija
}
```

> *Go 1.20+ da `comparable` cheklovi kengaytirildi*

Go 1.20 gacha `comparable` faqat qat'iy solishtiriladigan tiplarni qabul qilardi va interfeys tiplarini rad etardi. Go 1.20 da bu yumshatildi: endi `any` ham `comparable` ni qanoatlantiradi (garchi runtime'da solishtirish panic qilishi mumkin bo'lsa ham — masalan ichida slice bo'lgan struct'ni solishtirsa).

**`cmp.Ordered`** (Go 1.21 dan `cmp` paketida) — `<`, `>`, `<=`, `>=` bilan tartiblanadigan tiplar:

```go
package main

import (
	"cmp"
	"fmt"
)

func EngKatta[T cmp.Ordered](s []T) (T, bool) {
	var nol T
	if len(s) == 0 {
		return nol, false
	}
	eng := s[0]
	for _, v := range s[1:] {
		if v > eng {
			eng = v
		}
	}
	return eng, true
}

func main() {
	fmt.Println(EngKatta([]int{3, 7, 2}))
	fmt.Println(EngKatta([]string{"olma", "banan", "shaftoli"}))
	fmt.Println(EngKatta([]float64{}))
}
```

```
7 true
shaftoli true
0 false
```

`cmp` paketida yana foydali narsalar bor:

```go
cmp.Compare(a, b)    // -1, 0 yoki 1
cmp.Less(a, b)       // bool
cmp.Or(a, b, c)      // birinchi nol bo'lmagan qiymat (Go 1.22+)
```

`cmp.Or` ayniqsa qulay:

```go
port := cmp.Or(os.Getenv("PORT"), cfg.Port, "8080")
```

> **🔧 Kapot ostida**
>
> Kompilyator generic funksiyadan qanday mashina kodi yasaydi? Ikkita klassik yondashuv bor va Go uchinchisini tanladi.
>
> **Monomorfizatsiya** (C++, Rust): har bir tip uchun funksiyaning alohida nusxasi yasaladi. Eng tez kod, lekin binar fayl shishadi va kompilyatsiya sekinlashadi.
>
> **Boxing** (Java): hamma narsa pointer'ga o'raladi va bitta umumiy nusxa ishlatiladi. Kichik binar, lekin har chaqiruvda qo'shimcha yuklama.
>
> **Go: GC shape stenciling.** Kompilyator tiplarni **shakli** bo'yicha guruhlaydi. Shakl — bu tipning xotiradagi tuzilishi va undagi pointer'lar joylashuvi. Barcha pointer tiplari (`*Order`, `*Courier`, `*int`) bitta shaklga ega, shuning uchun ular uchun bitta nusxa yasaladi. `int64` va `float64` — ikkalasi ham 8 baytlik, pointer'siz, lekin **turli shakl** deb hisoblanadi, chunki ular ustidagi operatsiyalar boshqa.
>
> Har bir nusxa yashirin qo'shimcha argument oladi — **dictionary**. Unda tipga xos ma'lumot yotadi: metod pointer'lari, `itab` lar, o'lchamlar.
>
> Natija — o'rta yo'l. `[]int` va `[]int64` uchun alohida nusxa (tez), lekin `[]*Order` va `[]*Courier` uchun bitta (binar kichik). Amaliyotda bu shuni anglatadiki, **pointer tiplari bilan ishlaydigan generic kod konkret koddan biroz sekinroq bo'lishi mumkin** — dictionary orqali bilvosita murojaat tufayli. Qiymat tiplari uchun farq deyarli yo'q.
>
> Buni o'lchash mumkin: Modul 7 dagi benchmark texnikalari bilan generic va konkret versiyalarni solishtiring.

### 📝 O'zingizni sinang

**Test**

1. `~int64` nimani anglatadi?
   A) Faqat `int64`
   B) Asosiy tipi `int64` bo'lgan har qanday tip
   C) `int64` ga o'girish mumkin bo'lgan tiplar
   D) `int64` pointer'i

2. `comparable` cheklovi nimani talab qiladi?
   A) `<` operatorini
   B) `==` va `!=` operatorlarini
   C) `String()` metodini
   D) Sonli tip bo'lishni

3. `cmp.Ordered` qaysi paketda?
   A) `constraints`
   B) `cmp`
   C) `slices`
   D) `sort`

4. `cmp.Or("", "", "8080")` nima qaytaradi?
   A) `""`
   B) `"8080"`
   C) Xato
   D) `nil`

5. Go generics'ni qanday kompilyatsiya qiladi?
   A) To'liq monomorfizatsiya
   B) To'liq boxing
   C) GC shape stenciling — shakl bo'yicha guruhlash
   D) Runtime interpretatsiya

**Amaliy topshiriq**

1. TezYetkaz uchun `Money` cheklovini yozing (`~int64` asosida) va unga `SumMoney`, `AvgMoney`, `MaxMoney` funksiyalarini yasang. `Tiyin` tipingiz bilan ishlashini isbotlang. Keyin `~` ni olib tashlab, nima bo'lishini ko'ring.
2. `Ordered` cheklovi bilan generic `Sort[T]`, `BinarySearch[T]` va `Median[T]` yozing. Ularni `int`, `string`, `float64` va o'z `Tiyin` tipingiz ustida sinab ko'ring.

**Mulohaza savollari**

1. `~` sintaksisi ko'p dasturchini chalkashtiradi. U nima uchun kerak va usiz cheklovlar qanchalik cheklangan bo'lardi?
2. GC shape stenciling monomorfizatsiya va boxing o'rtasidagi murosa. Bu qaysi holatlarda kutilmagan tezlik natijalariga olib kelishi mumkin?
3. Cheklovlar interfeys sintaksisidan foydalanadi, lekin ular oddiy interfeys emas (`Number` ni o'zgaruvchi tipi sifatida ishlatib bo'lmaydi). Bu bir sintaksisga ikki ma'no yuklashmi? Alternativa qanday bo'lishi mumkin edi?

---

## 5.3 `slices` va `maps` paketlari

> *Go 1.21+ talab qiladi*

Generics qo'shilgandan keyin standart kutubxonaga tabiiy ravishda yangi paketlar keldi. `slices` va `maps` — Go 1.21 da kirdi va ular kundalik kod yozishni sezilarli o'zgartirdi.

Ilgari har bir loyihada shu funksiyalarning o'z versiyasi yozilardi. Endi kerak emas.

```go
package main

import (
	"cmp"
	"fmt"
	"slices"
)

type Courier struct {
	Name   string
	Rating float64
	Orders int
}

func main() {
	k := []Courier{
		{"Dilshod", 4.7, 210},
		{"Anvar", 4.9, 340},
		{"Bobur", 4.2, 88},
		{"Elyor", 4.7, 150},
	}

	// Saralash — maxsus taqqoslash bilan
	slices.SortFunc(k, func(a, b Courier) int {
		return cmp.Compare(b.Rating, a.Rating)   // kamayish tartibida
	})
	fmt.Println("Reyting bo'yicha:", k)

	// Barqaror saralash — teng elementlar tartibi saqlanadi
	slices.SortStableFunc(k, func(a, b Courier) int {
		return cmp.Compare(b.Orders, a.Orders)
	})
	fmt.Println("Buyurtmalar bo'yicha:", k)

	// Qidirish
	i := slices.IndexFunc(k, func(c Courier) bool { return c.Name == "Bobur" })
	fmt.Println("Bobur indeksi:", i)

	// Shart bo'yicha tekshirish
	fmt.Println("4.8 dan yuqori bormi:",
		slices.ContainsFunc(k, func(c Courier) bool { return c.Rating > 4.8 }))

	// Min/max
	eng := slices.MaxFunc(k, func(a, b Courier) int {
		return cmp.Compare(a.Rating, b.Rating)
	})
	fmt.Println("Eng yaxshi:", eng.Name)
}
```

```
Reyting bo'yicha: [{Anvar 4.9 340} {Dilshod 4.7 210} {Elyor 4.7 150} {Bobur 4.2 88}]
Buyurtmalar bo'yicha: [{Anvar 4.9 340} {Dilshod 4.7 210} {Elyor 4.7 150} {Bobur 4.2 88}]
Bobur indeksi: 3
4.8 dan yuqori bormi: true
Eng yaxshi: Anvar
```

### `slices` paketining to'liq imkoniyatlari

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	s := []int{5, 2, 8, 2, 9, 1}

	// Saralash va qidirish
	slices.Sort(s)
	fmt.Println(s)
	fmt.Println(slices.IsSorted(s))
	i, topildi := slices.BinarySearch(s, 8)
	fmt.Println(i, topildi)

	// Qidirish
	fmt.Println(slices.Contains(s, 9))
	fmt.Println(slices.Index(s, 8))
	fmt.Println(slices.Min(s), slices.Max(s))

	// O'zgartirish
	s2 := slices.Clone(s)
	slices.Reverse(s2)
	fmt.Println(s2)

	s3 := slices.Insert(slices.Clone(s), 2, 100, 200)
	fmt.Println(s3)

	s4 := slices.Delete(slices.Clone(s3), 2, 4)
	fmt.Println(s4)

	// Takrorlarni olib tashlash (saralangan slice'da)
	s5 := slices.Compact(slices.Clone(s))
	fmt.Println(s5)

	// Solishtirish
	fmt.Println(slices.Equal([]int{1, 2}, []int{1, 2}))
	fmt.Println(slices.Compare([]int{1, 2}, []int{1, 3}))

	// Shart bo'yicha o'chirish (Go 1.21+)
	s6 := slices.DeleteFunc(slices.Clone(s), func(v int) bool { return v%2 == 0 })
	fmt.Println(s6)

	// Bo'laklarga bo'lish (Go 1.23+)
	for chunk := range slices.Chunk([]int{1, 2, 3, 4, 5}, 2) {
		fmt.Print(chunk, " ")
	}
	fmt.Println()
}
```

```
[1 2 2 5 8 9]
true
4 true
true
4
1 9
[9 8 5 2 2 1]
[1 2 100 200 2 5 8 9]
[1 2 2 5 8 9]
[1 2 5 8 9]
true
-1
[1 5 9]
[1 2] [3 4] [5] 
```

### `maps` paketi

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

func main() {
	narxlar := map[string]int64{
		"osh":    3500000,
		"manti":  2800000,
		"somsa":  1200000,
		"lagmon": 3000000,
	}

	// Tartiblangan kalitlar — eng ko'p kerak bo'ladigan narsa
	kalitlar := slices.Sorted(maps.Keys(narxlar))
	for _, k := range kalitlar {
		fmt.Printf("%-8s %d\n", k, narxlar[k])
	}

	// Qiymatlar bo'yicha
	fmt.Println("Jami:", jami(slices.Collect(maps.Values(narxlar))))

	// Nusxa va solishtirish
	nusxa := maps.Clone(narxlar)
	fmt.Println(maps.Equal(narxlar, nusxa))

	// Birlashtirish
	yangiNarxlar := map[string]int64{"osh": 4000000, "shashlik": 2500000}
	maps.Copy(nusxa, yangiNarxlar)
	fmt.Println(len(nusxa), nusxa["osh"])

	// Shart bo'yicha o'chirish
	maps.DeleteFunc(nusxa, func(k string, v int64) bool { return v < 2000000 })
	fmt.Println(slices.Sorted(maps.Keys(nusxa)))
}

func jami(s []int64) int64 {
	var j int64
	for _, v := range s {
		j += v
	}
	return j
}
```

```
lagmon   3000000
manti    2800000
osh      3500000
somsa    1200000
Jami: 10500000
true
5 4000000
[lagmon manti osh shashlik]
```

`slices.Sorted(maps.Keys(m))` — bu Go 1.23 dan boshlab eng ko'p ishlatiladigan idiomalardan biri. Map'ni tartiblangan holda aylanish uchun ilgari besh qator kod kerak edi, endi bitta.

### `min`, `max`, `clear` — o'rnatilgan funksiyalar

> *Go 1.21+ talab qiladi*

Bular kutubxona emas, **tilning o'zida** — hech narsa import qilmaysiz:

```go
package main

import "fmt"

func main() {
	fmt.Println(min(3, 7, 1))
	fmt.Println(max(3, 7, 1))
	fmt.Println(min(2.5, 1.8))
	fmt.Println(max("olma", "banan"))   // string'lar ham

	s := []int{1, 2, 3}
	clear(s)               // barcha elementlar zero value
	fmt.Println(s)

	m := map[string]int{"a": 1, "b": 2}
	clear(m)               // map bo'shatiladi
	fmt.Println(len(m))
}
```

```
1
7
1.8
olma
[0 0 0]
0
```

`clear` slice va map uchun turlicha ishlaydi: slice'da elementlarni nol qiladi (uzunlik o'zgarmaydi), map'da esa barcha elementlarni o'chiradi.

`clear(m)` map'ni qayta yaratishdan (`m = make(map[K]V)`) afzalroq bo'lishi mumkin, chunki u ajratilgan xotirani saqlab qoladi — map'ni sikl ichida qayta-qayta tozalayotgan bo'lsangiz.

> **⚠️ Amaliyotda**
>
> `slices` paketining ko'p funksiyalari **manba slice'ni o'zgartiradi** — bu Modul 3 dagi aliasing tuzog'ining yangi ko'rinishi.
>
> ```go
> func (s *Store) TopKuryerlar(n int) []Courier {
>     k := s.kuryerlar                    // faqat header nusxalandi!
>     slices.SortFunc(k, byRating)        // ← ombordagi tartib buzildi
>     return k[:n]                        // ← va ichki massivga havola qaytdi
> }
> ```
>
> Bitta chaqiruv ombordagi kuryerlar tartibini o'zgartirib yuboradi. Agar boshqa joyda "qo'shilgan tartibda" ro'yxat kerak bo'lsa — u endi noto'g'ri.
>
> To'g'ri versiya:
>
> ```go
> func (s *Store) TopKuryerlar(n int) []Courier {
>     k := slices.Clone(s.kuryerlar)      // haqiqiy nusxa
>     slices.SortFunc(k, byRating)
>     return k[:min(n, len(k))]           // min bilan chegaradan chiqmaymiz
> }
> ```
>
> Qaysi funksiyalar o'zgartiradi: `Sort`, `SortFunc`, `SortStableFunc`, `Reverse`, `Compact`, `CompactFunc`, `Delete`, `DeleteFunc`, `Insert`, `Replace`. Qaysilari yo'q: `Clone`, `Equal`, `Compare`, `Contains`, `Index`, `Min`, `Max`, `BinarySearch`.
>
> Shubhalansangiz — `slices.Clone` yozing. Bir allokatsiya, ko'p asab tejaydi.

### 📝 O'zingizni sinang

**Test**

1. `slices` va `maps` paketlari qaysi versiyada standart kutubxonaga kirdi?
   A) 1.18
   B) 1.20
   C) 1.21
   D) 1.23

2. `min`, `max`, `clear` nima?
   A) `math` paketining funksiyalari
   B) `slices` paketining funksiyalari
   C) Tilning o'rnatilgan funksiyalari
   D) Generic funksiyalar

3. `clear(m)` map uchun nima qiladi?
   A) `nil` qiladi
   B) Barcha elementlarni o'chiradi
   C) Qiymatlarni nol qiladi, kalitlarni qoldiradi
   D) Panic

4. `slices.SortFunc` manba slice'ni o'zgartiradimi?
   A) Yo'q, nusxa qaytaradi
   B) Ha, joyida saralaydi
   C) Faqat `Clone` bilan
   D) Faqat kichik slice'larda

5. `slices.Sorted(maps.Keys(m))` nima qiladi?
   A) Map'ni saralaydi
   B) Map kalitlarini tartiblangan slice sifatida qaytaradi
   C) Qiymatlarni saralaydi
   D) Map'ni nusxalaydi

**Amaliy topshiriq**

1. `OrderStore` (Modul 3 dagi) ni `slices` va `maps` paketlariga ko'chiring: qo'lda yozilgan saralash, qidirish, nusxalash kodlarini standart funksiyalar bilan almashtiring. Qator sonining farqini `docs/slices-refactor.md` da yozing.
2. `TopKuryerlar(n int)` metodini ataylab xavfli (`Clone` siz) yozing va u ombordagi tartibni buzishini test bilan isbotlang. Keyin tuzating va testni qayta o'tkazing.

**Mulohaza savollari**

1. `slices` va `maps` paketlari faqat generics qo'shilgandan keyin mumkin bo'ldi. Ular qo'shilgunicha har bir loyihada shu kod takrorlanardi. Bu standart kutubxonaning rolini qanday ko'rsatadi?
2. `slices.Sort` joyida saralaydi, `slices.Sorted` esa yangi slice qaytaradi. Nomlashdagi bu farq yetarlicha aniqmi? Boshqa nomlash qanday bo'lishi mumkin edi?
3. `min` va `max` tilning o'rnatilgan funksiyalari, `slices.Min` esa kutubxonada. Nima uchun ikkalasi ham kerak?

---

## 5.4 Iteratorlar: `range` funksiya ustida

> *Go 1.23+ talab qiladi*

Bu — Go 1.23 ning eng katta til o'zgarishi va ehtimol generics'dan keyingi eng muhim yangilik.

Muammo shunda edi: Go'da o'z ma'lumot strukturangiz bo'ylab `for range` bilan aylanish mumkin emasdi. Faqat slice, map, kanal, string va butun son (1.22 dan) bo'ylab aylanish mumkin edi. Daraxt, bog'langan ro'yxat, bazadan oqim, sahifalangan API — bularning barchasi uchun callback yoki kursor obyekti yozish kerak edi.

Go 1.23 `range` ni funksiyalar ustida ham ishlaydigan qildi.

```go
package main

import "fmt"

// Iterator — bu shunchaki maxsus imzoli funksiya
func Sanoq(n int) func(func(int) bool) {
	return func(yield func(int) bool) {
		for i := 0; i < n; i++ {
			if !yield(i) {
				return      // iste'molchi to'xtadi — biz ham to'xtaymiz
			}
		}
	}
}

func main() {
	for v := range Sanoq(5) {
		fmt.Print(v, " ")
	}
	fmt.Println()

	// break ham ishlaydi
	for v := range Sanoq(100) {
		if v > 3 {
			break
		}
		fmt.Print(v, " ")
	}
	fmt.Println()
}
```

```
0 1 2 3 4 
0 1 2 3 
```

Sintaksis boshida g'alati tuyuladi. Uni bo'laklaymiz.

Iterator — `func(yield func(T) bool)` imzosidagi funksiya. `yield` ni kompilyator beradi: bu sizning `for` sikli tanangizga o'ralgan funksiya. Siz `yield(v)` chaqirasiz — sikl tanasi bajariladi. `yield` `false` qaytarsa — iste'molchi `break` qildi, siz to'xtashingiz kerak.

`iter` paketi bu imzolarga nom bergan:

```go
package iter

type Seq[V any] func(yield func(V) bool)
type Seq2[K, V any] func(yield func(K, V) bool)
```

`Seq` — bitta qiymatli, `Seq2` — ikki qiymatli (map'dagi kalit-qiymat kabi).

### Amaliy misol: sahifalangan API

TezYetkaz'da tashqi xizmatdan buyurtmalarni sahifa-sahifa olish kerak. Iterator'siz bu shunday ko'rinardi:

```go
sahifa := 1
for {
	natija, err := api.Ol(sahifa)
	if err != nil { return err }
	if len(natija) == 0 { break }
	for _, o := range natija {
		// ishlash
	}
	sahifa++
}
```

Iterator bilan sahifalash mantig'i yashiriladi:

```go
package main

import (
	"fmt"
	"iter"
)

type Order struct {
	ID   string
	Page int
}

type API struct{ sahifalarSoni int }

// Sahifalashni yashiruvchi iterator
func (a *API) BarchaBuyurtmalar() iter.Seq[Order] {
	return func(yield func(Order) bool) {
		for sahifa := 1; sahifa <= a.sahifalarSoni; sahifa++ {
			partiya := a.sahifaOl(sahifa)
			for _, o := range partiya {
				if !yield(o) {
					return   // iste'molchi to'xtadi — keyingi sahifani SO'RAMAYMIZ
				}
			}
		}
	}
}

func (a *API) sahifaOl(n int) []Order {
	fmt.Printf("  [tarmoq so'rovi: sahifa %d]\n", n)
	return []Order{
		{ID: fmt.Sprintf("ORD-%d1", n), Page: n},
		{ID: fmt.Sprintf("ORD-%d2", n), Page: n},
	}
}

func main() {
	api := &API{sahifalarSoni: 5}

	fmt.Println("Hammasini aylanamiz:")
	for o := range api.BarchaBuyurtmalar() {
		fmt.Println("   ", o.ID)
	}

	fmt.Println("\nFaqat birinchi 3 tasi:")
	n := 0
	for o := range api.BarchaBuyurtmalar() {
		fmt.Println("   ", o.ID)
		n++
		if n == 3 {
			break
		}
	}
}
```

```
Hammasini aylanamiz:
  [tarmoq so'rovi: sahifa 1]
    ORD-11
    ORD-12
  [tarmoq so'rovi: sahifa 2]
    ORD-21
    ORD-22
  [tarmoq so'rovi: sahifa 3]
    ORD-31
    ORD-32
  [tarmoq so'rovi: sahifa 4]
    ORD-41
    ORD-42
  [tarmoq so'rovi: sahifa 5]
    ORD-51
    ORD-52

Faqat birinchi 3 tasi:
  [tarmoq so'rovi: sahifa 1]
    ORD-11
    ORD-12
  [tarmoq so'rovi: sahifa 2]
    ORD-21
```

Ikkinchi holatda diqqat qiling: `break` qilgach, 3, 4, 5-sahifalar uchun **tarmoq so'rovi umuman yuborilmadi**. Iterator dangasa (lazy) — kerakligicha ishlaydi. Bu callback yondashuvida erishish qiyin bo'lgan xususiyat.

### Iteratorlarni zanjirlash

```go
package main

import (
	"fmt"
	"iter"
	"slices"
)

func Filter[T any](s iter.Seq[T], f func(T) bool) iter.Seq[T] {
	return func(yield func(T) bool) {
		for v := range s {
			if f(v) && !yield(v) {
				return
			}
		}
	}
}

func Map[T, U any](s iter.Seq[T], f func(T) U) iter.Seq[U] {
	return func(yield func(U) bool) {
		for v := range s {
			if !yield(f(v)) {
				return
			}
		}
	}
}

func Take[T any](s iter.Seq[T], n int) iter.Seq[T] {
	return func(yield func(T) bool) {
		i := 0
		for v := range s {
			if i >= n || !yield(v) {
				return
			}
			i++
		}
	}
}

func main() {
	sonlar := slices.Values([]int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10})

	natija := Take(
		Map(
			Filter(sonlar, func(n int) bool { return n%2 == 0 }),
			func(n int) string { return fmt.Sprintf("#%d", n) },
		),
		3,
	)

	for v := range natija {
		fmt.Print(v, " ")
	}
	fmt.Println()

	// Yig'ib olish
	fmt.Println(slices.Collect(natija))
}
```

```
#2 #4 #6 
[#2 #4 #6]
```

Bu funksional uslub, lekin **hech qanday oraliq slice yaratilmaydi**. Har bir element zanjir bo'ylab bittalab o'tadi. Million elementli manbadan uchtasini olsangiz — faqat uchtasi ishlanadi.

### Standart kutubxonadagi iteratorlar

```go
// slices
slices.Values(s)         // iter.Seq[V]
slices.All(s)            // iter.Seq2[int, V] — indeks va qiymat
slices.Collect(seq)      // iter.Seq[V] -> []V
slices.Sorted(seq)       // iter.Seq[V] -> saralangan []V
slices.SortedFunc(seq, cmp)
slices.Chunk(s, n)       // iter.Seq[[]V]
slices.Backward(s)       // teskari tartibda

// maps
maps.Keys(m)             // iter.Seq[K]
maps.Values(m)           // iter.Seq[V]
maps.All(m)              // iter.Seq2[K, V]
maps.Collect(seq2)       // iter.Seq2[K,V] -> map[K]V

// strings (Go 1.24+)
strings.Lines(s)         // qatorlar bo'ylab
strings.SplitSeq(s, sep) // Split, lekin slice yaratmasdan
strings.FieldsSeq(s)
```

`strings.SplitSeq` alohida e'tiborga loyiq: `strings.Split` butun natijani slice sifatida ajratadi, `SplitSeq` esa hech narsa ajratmaydi. Katta matnlarni ishlashda bu sezilarli farq.

> **🔧 Kapot ostida**
>
> `for v := range iterator` ni kompilyator nimaga aylantiradi?
>
> Sikl tanasi alohida funksiyaga (closure) o'raladi va u `yield` sifatida iteratorga uzatiladi. `break`, `return`, `continue`, `goto` — bularning barchasi shu closure'dan qandaydir tarzda chiqishni talab qiladi, shuning uchun kompilyator holat o'zgaruvchisi qo'shadi: closure `false` qaytaradi va tashqi kodda haqiqiy `break`/`return` bajariladi.
>
> Bu qaytish qiymatlari, nomlangan natijalar va `defer` bilan to'g'ri ishlashi uchun kompilyator ancha murakkab transformatsiya qiladi. Aynan shuning uchun bu imkoniyat 1.22 da eksperiment sifatida (`GOEXPERIMENT=rangefunc`) chiqib, faqat 1.23 da barqarorlashdi.
>
> **Xavfsizlik kafolatlari.** Runtime iteratorning noto'g'ri ishlatilishini aniqlaydi va tushunarli panic beradi:
>
> - `yield` `false` qaytargandan keyin yana chaqirilsa: `runtime error: range function continued iteration after loop body exit`
> - Iterator tugagandan keyin `yield` saqlanib chaqirilsa — xuddi shunday
>
> Bu muhim, chunki bunday xatolar aks holda jimgina buzilgan ma'lumotga olib kelardi.
>
> **Tezlik.** Iterator zanjiri konkret siklga qaraganda biroz sekinroq — har bir element uchun bir necha closure chaqiruvi. Lekin oraliq slice yaratmaslik ko'pincha bu farqni qoplaydi va undan oshib ketadi. Katta ma'lumotlarda iterator deyarli har doim yutadi; kichik slice'da oddiy `for` yozgan ma'qul.

### 📝 O'zingizni sinang

**Test**

1. Iterator funksiyasining imzosi qanday?
   A) `func() (T, bool)`
   B) `func(yield func(T) bool)`
   C) `func() chan T`
   D) `func() []T`

2. `yield` `false` qaytarsa nima demak?
   A) Xato bo'ldi
   B) Iste'molchi to'xtadi (`break`), iterator ham to'xtashi kerak
   C) Element o'tkazib yuborildi
   D) Iterator tugadi

3. `iter.Seq2[K, V]` nima uchun kerak?
   A) Ikki barobar tez
   B) Ikki qiymatli iteratsiya uchun (kalit-qiymat)
   C) Parallel iteratsiya uchun
   D) Xatolarni qaytarish uchun

4. `strings.SplitSeq` ning `strings.Split` dan afzalligi nima?
   A) Tezroq algoritm
   B) Natija slice'ini ajratmaydi
   C) UTF-8 ni to'g'ri ishlaydi
   D) Concurrency-safe

5. `yield` `false` qaytargandan keyin yana chaqirilsa nima bo'ladi?
   A) Jimgina e'tiborsiz qoldiriladi
   B) Runtime panic
   C) Iterator qayta boshlanadi
   D) Kompilyatsiya xatosi

**Amaliy topshiriq**

1. TezYetkaz uchun `OrderStore` ga iteratorlar qo'shing: `Barchasi() iter.Seq[Order]`, `StatusBoyicha(s OrderStatus) iter.Seq[Order]`, `KuryerBoyicha(id string) iter.Seq[Order]`. Ularni `slices.Collect`, `slices.Sorted` bilan ishlatib ko'ring va `break` qilganda iterator to'xtashini isbotlang.
2. Generic iterator yordamchilarini yozing: `Filter`, `Map`, `Take`, `Skip`, `Chunk`, `Zip` (ikkita iteratorni juftlaydi). Ularni zanjirlab, 1 million elementli manbadan birinchi 5 ta mos elementni oling va nechta element haqiqatan ishlanganini hisoblagich bilan ko'rsating.

**Mulohaza savollari**

1. Iteratorlar Go'ga faqat 1.23 da keldi, garchi ular boshqa tillarda uzoq vaqtdan beri bor. Nima uchun bunchalik kech? Callback yondashuvi (`ForEach(func(T))`) nimasi bilan yetarli emas edi?
2. Iterator zanjiri o'qishga chiroyli, lekin debug qilish qiyin — stack trace closure'lardan iborat bo'ladi. Bu savdo qachon o'zini oqlaydi?
3. Iterator xato qaytara olmaydi (`yield` faqat `bool` qaytaradi). Bazadan o'qiyotgan iterator xato bo'lsa nima qilishi kerak? Qanday shakllar mumkin?

---

## 5.5 Generic tiplar va type alias'lar

Generics faqat funksiyalar uchun emas — tiplar ham generic bo'ladi.

```go
package main

import (
	"fmt"
	"sync"
)

// Concurrency-safe generic kesh
type Cache[K comparable, V any] struct {
	mu    sync.RWMutex
	items map[K]V
}

func NewCache[K comparable, V any]() *Cache[K, V] {
	return &Cache[K, V]{items: make(map[K]V)}
}

func (c *Cache[K, V]) Qoy(k K, v V) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.items[k] = v
}

func (c *Cache[K, V]) Ol(k K) (V, bool) {
	c.mu.RLock()
	defer c.mu.RUnlock()
	v, bor := c.items[k]
	return v, bor
}

func (c *Cache[K, V]) Ochir(k K) {
	c.mu.Lock()
	defer c.mu.Unlock()
	delete(c.items, k)
}

func (c *Cache[K, V]) Uzunlik() int {
	c.mu.RLock()
	defer c.mu.RUnlock()
	return len(c.items)
}

type Order struct{ ID string; Total int64 }

func main() {
	buyurtmalar := NewCache[string, Order]()
	buyurtmalar.Qoy("ORD-1", Order{ID: "ORD-1", Total: 4500000})

	o, bor := buyurtmalar.Ol("ORD-1")
	fmt.Println(o, bor)

	hisoblagich := NewCache[string, int]()
	hisoblagich.Qoy("kunlik", 1420)
	fmt.Println(hisoblagich.Ol("kunlik"))
}
```

```
{ORD-1 4500000} true
1420 true
```

**Muhim cheklov:** Go'da **metodlar o'z tip parametrlariga ega bo'la olmaydi.**

```go
func (c *Cache[K, V]) MapTo[U any](f func(V) U) []U { }   // XATO
```

Bu ataylab qilingan cheklov. Sababi murakkab (interfeys va metod jadvallar bilan bog'liq), lekin natija shu: bunday funksiyani metod emas, oddiy funksiya qilib yozasiz:

```go
func CacheMap[K comparable, V, U any](c *Cache[K, V], f func(V) U) []U { }
```

### Generic type alias — Go 1.24

> *Go 1.24+ talab qiladi*

Go 1.24 gacha taxalluslar generic bo'la olmasdi:

```go
type Set[T comparable] = map[T]struct{}   // Go 1.24 gacha XATO
```

Endi ishlaydi. Bu ayniqsa katta kod bazasini migratsiya qilishda foydali:

```go
// Eski paket
package eski
type Xarita[K comparable, V any] map[K]V

// Yangi paket
package yangi
type Xarita[K comparable, V any] map[K]V

// Eski paketda muvofiqlikni saqlash uchun:
package eski
type Xarita[K comparable, V any] = yangi.Xarita[K, V]   // Go 1.24+
```

Eski kod ishlashda davom etadi, yangi kod yangi paketni ishlatadi, va ikkalasi bir xil tip.

### 📝 O'zingizni sinang

**Test**

1. `Cache[K comparable, V any]` da `K` uchun nima uchun `comparable` kerak?
   A) Tezlik uchun
   B) U map kaliti sifatida ishlatiladi
   C) Konventsiya
   D) `V` bilan solishtirish uchun

2. Metod o'z tip parametriga ega bo'la oladimi?
   A) Ha
   B) Yo'q
   C) Faqat pointer qabul qilgichda
   D) Faqat Go 1.24 dan

3. Generic type alias qaysi versiyada mumkin bo'ldi?
   A) 1.18
   B) 1.21
   C) 1.23
   D) 1.24

4. `NewCache[string, Order]()` da tip argumentlarini yozish shartmi?
   A) Yo'q, aniqlanadi
   B) Ha — funksiya argumentlaridan aniqlab bo'lmaydi
   C) Faqat birinchisini
   D) Faqat struct tiplarda

5. Generic type alias asosan nima uchun foydali?
   A) Tezlik
   B) Paketlarni migratsiya qilishda muvofiqlikni saqlash
   C) Xotira tejash
   D) Kompilyatsiya tezligi

**Amaliy topshiriq**

1. `Cache[K, V]` ni kengaytiring: TTL (yashash muddati), `GetOrSet(k K, f func() V) V`, `Keys() iter.Seq[K]` va `Cleanup()` (muddati o'tganlarni tozalash) qo'shing. TezYetkaz'da kuryerlar holatini keshlash uchun ishlating.
2. Generic `Result[T]` tipini yozing: `Ok(v T) Result[T]`, `Err[T](e error) Result[T]`, metodlari — `IsOk()`, `Unwrap() (T, error)`, `UnwrapOr(default T) T`. Keyin uni TezYetkaz'ning to'lov qatlamida ishlatib ko'ring va Go'ning oddiy `(T, error)` uslubi bilan solishtiring — qaysi biri o'qishga qulayroq?

**Mulohaza savollari**

1. Metodlar tip parametriga ega bo'la olmasligi qanday cheklovlar yaratadi? Sizning `Cache` ga qanday metod qo'sha olmaysiz?
2. `Result[T]` tipi Rust va boshqa tillardan tanish. Go'da u idiomatik emas. Nima uchun? Go'ning `(T, error)` uslubi qanday afzallikka ega?
3. Generic type alias'lar Go 1.24 gacha imkonsiz edi va bu til dizaynida jiddiy muammo hisoblanardi. Nima uchun ularni qo'shish qiyin bo'lgan deb o'ylaysiz?

---

## 5.6 Qachon generics ishlatmaslik kerak

Yangi imkoniyat paydo bo'lganda, uni hamma joyga tiqishtirish tabiiy istak. Generics bilan bu ayniqsa xavfli, chunki generic kod ko'rinishidan aqlli, lekin o'qishga ancha qiyinroq.

Go jamoasining rasmiy maslahati aniq: **generics'ni faqat takrorlanish haqiqatan mavjud bo'lganda ishlating.**

**Ishlatmang, agar:**

```go
// KERAKSIZ — interfeys yetarli
func Yoz[T io.Writer](w T, s string) { w.Write([]byte(s)) }

// To'g'ri:
func Yoz(w io.Writer, s string) { w.Write([]byte(s)) }
```

Agar funksiya tip bilan **metodlar orqali** ishlasa — interfeys ishlating. Generics faqat tip bilan **operatorlar** (`+`, `<`) yoki **tip strukturasi** (`[]T`, `map[K]V`) darajasida ishlash kerak bo'lganda kerak.

```go
// KERAKSIZ — bitta tip uchun ishlatilyapti
func Jamla[T int](s []T) T { }

// KERAKSIZ — mantiq tipga bog'liq emas, lekin murakkabroq bo'ldi
func Birinchi[T any](s []T) T { return s[0] }   // faqat bir joyda ishlatilsa
```

**Ishlating, agar:**

- Bir xil mantiq uch va undan ortiq tip uchun kerak bo'lsa
- Ma'lumot strukturasi yozayotgan bo'lsangiz (stack, queue, tree, cache)
- Slice/map ustidagi umumiy operatsiyalar (`slices`, `maps` uslubida)

**Amaliy qoida:** avval konkret tip bilan yozing. Ikkinchi tip kerak bo'lganda — nusxa ko'chiring. Uchinchisi kerak bo'lganda — generic qiling. Bu "uch marta qoidasi" generics'ni haddan tashqari ishlatishdan asraydi.

> **⚠️ Amaliyotda**
>
> Bir jamoa generics chiqqandan keyin butun `utils` paketini generic qilib qayta yozdi. Natija:
>
> ```go
> func Process[T any, U any, K comparable](
>     items []T,
>     keyFn func(T) K,
>     transformFn func(T) U,
>     filterFn func(T) bool,
>     sortFn func(U, U) int,
> ) map[K][]U { }
> ```
>
> Bu funksiya texnik jihatdan to'g'ri va juda "umumiy". Lekin uni chaqirish kodi o'qib bo'lmaydigan bo'lib qoldi, va yangi kelgan dasturchi u nima qilishini tushunish uchun yarim soat sarflardi.
>
> Olti oydan keyin uni uchta oddiy, konkret funksiyaga bo'lishdi. Kod uzunroq bo'ldi, o'qish esa besh barobar oson.
>
> Generic kod yozayotganda o'zingizdan so'rang: **"Bu abstraksiya nechta haqiqiy chaqiruvchini xizmat qiladi?"** Javob "bitta" bo'lsa — abstraksiya kerak emas.

### 📝 O'zingizni sinang

**Test**

1. Funksiya tip bilan faqat metodlar orqali ishlasa, nima ishlatish kerak?
   A) Generics
   B) Interfeys
   C) `any`
   D) Reflection

2. "Uch marta qoidasi" nima deydi?
   A) Har funksiyani uch marta yozish kerak
   B) Uchinchi tip kerak bo'lganda generic qiling
   C) Uchta tip parametridan ko'p bo'lmasin
   D) Uch marta test qiling

3. Generics qachon haqiqatan kerak?
   A) Har doim, zamonaviy uslub
   B) Tip bilan operatorlar yoki strukturasi darajasida ishlaganda
   C) Interfeys sekin bo'lganda
   D) Kod qisqaroq bo'lishi uchun

4. `func Yoz[T io.Writer](w T, s string)` bilan `func Yoz(w io.Writer, s string)` orasidagi to'g'ri tanlov qaysi?
   A) Birinchisi — tezroq
   B) Ikkinchisi — soddaroq va yetarli
   C) Farqi yo'q
   D) Birinchisi — tip xavfsizroq

5. Generic funksiyaga besh-oltita funksional parametr qo'shish nimaga olib keladi?
   A) Yaxshi abstraksiyaga
   B) O'qib bo'lmaydigan API'ga
   C) Tezlik yo'qotishiga
   D) Kompilyatsiya xatosiga

**Amaliy topshiriq**

1. Kodingizdagi (yoki tanish ochiq kodli loyihadagi) uchta generic funksiyani ko'rib chiqing va har biri uchun baholang: (a) nechta konkret tip bilan chaqiriladi, (b) interfeys bilan almashtirsa bo'ladimi, (c) generic bo'lmasa qancha kod takrorlanardi. Xulosalarni `docs/generics-audit.md` da yozing.
2. Yuqoridagi "Amaliyotda" blokidagi haddan tashqari generic `Process` funksiyasini uchta oddiy, konkret funksiyaga bo'ling va ikkala versiyani chaqirish kodini solishtiring.

**Mulohaza savollari**

1. Go jamoasi generics'ni ehtiyotkorlik bilan tavsiya qiladi. Bu qaysi tajribadan kelib chiqadi (masalan, C++ template'lari yoki Java generics tarixi)?
2. "Uch marta qoidasi" DRY (Don't Repeat Yourself) tamoyiliga qisman ziddek tuyuladi. Bu ikkovi qanday muvozanatlashtiriladi?
3. Generic abstraksiya bir marta yozilib, ko'p marta o'qiladi. Bu qanday hisob-kitobni talab qiladi? Kutubxona va ilova kodida javob boshqacha bo'ladimi?

---

## Xulosa

- **Generics Go 1.18 da (2022-yil mart) qo'shildi** va ikkita yomon variantni — har tip uchun nusxa ko'chirish va `interface{}` — almashtirdi.
- Sintaksis: `func F[T Cheklov](...)`. `any` — eng keng cheklov. Tip argumentlari odatda avtomatik aniqlanadi.
- Cheklovlar tiplar to'plami (`~int | ~string`) yoki metodlar orqali beriladi. **`~` belgisi** "asosiy tipi shunday bo'lgan barcha tiplar" degani — o'z domen tiplaringiz ishlashi uchun deyarli har doim kerak.
- `comparable` (map kalitlari uchun) va `cmp.Ordered` (tartiblash uchun) — ikkita eng ko'p ishlatiladigan tayyor cheklov.
- Kompilyator **GC shape stenciling** ishlatadi: monomorfizatsiya va boxing o'rtasidagi murosa. Pointer tiplari bitta nusxani bo'lishadi, qiymat tiplari alohida nusxa oladi.
- **Go 1.21 da `slices`, `maps`, `cmp` paketlari** va `min`/`max`/`clear` o'rnatilgan funksiyalari qo'shildi. Ular har bir loyihada takrorlanadigan kodni yo'q qildi. `slices` funksiyalarining ko'pi manbani joyida o'zgartiradi — `slices.Clone` ni unutmang.
- **Go 1.23 dagi iteratorlar** (`range` funksiya ustida) o'z ma'lumot strukturalaringiz bo'ylab `for range` yozish imkonini beradi. Ular dangasa: `break` qilsangiz, keyingi ma'lumot umuman olinmaydi.
- `iter.Seq[V]` va `iter.Seq2[K, V]` — iterator imzolarining nomlari. `slices.Collect`, `slices.Sorted`, `maps.Keys` bular bilan ishlaydi. `slices.Sorted(maps.Keys(m))` — eng ko'p ishlatiladigan yangi idioma.
- Generic tiplar mumkin, lekin **metodlar o'z tip parametriga ega bo'la olmaydi**. Go 1.24 da generic type alias'lar qo'shildi.
- **Generics'ni haddan oshirmang.** Metodlar orqali ishlasangiz — interfeys yetarli. "Uch marta qoidasi": uchinchi tip kerak bo'lgandagina generic qiling.

---

## 🏁 Modul yakuniy sinovi

**Test**

1. `func F[T ~int](s []T)` ga `type Tiyin int64` uzatilsa nima bo'ladi?
   A) Ishlaydi
   B) Kompilyatsiya xatosi — asosiy tip `int64`, `int` emas
   C) Runtime panic
   D) Avtomatik konversiya

2. `cmp.Or(0, 0, 42)` nima qaytaradi?
   A) `0`
   B) `42`
   C) `84`
   D) Xato

3. `clear(s)` slice uchun nima qiladi?
   A) `len` ni 0 qiladi
   B) Elementlarni zero value qiladi, `len` o'zgarmaydi
   C) `nil` qiladi
   D) `cap` ni 0 qiladi

4. `slices.Sort` va `slices.Sorted` farqi nima?
   A) Birinchisi tezroq
   B) `Sort` joyida saralaydi, `Sorted` iteratordan yangi saralangan slice yasaydi
   C) `Sorted` faqat sonlar uchun
   D) Farqi yo'q

5. Iterator ichida `yield` `false` qaytargandan keyin nima qilish kerak?
   A) Davom etish
   B) Darhol `return` qilish
   C) Panic qilish
   D) Xato qaytarish

6. `iter.Seq2[string, int]` qanday `for range` shaklini beradi?
   A) `for v := range seq`
   B) `for k, v := range seq`
   C) `for range seq`
   D) Ishlamaydi

7. Metod o'z tip parametriga ega bo'la olmasligining sababi nima?
   A) Sintaksis cheklovi
   B) Interfeys va metod jadvallari bilan bog'liq murakkablik
   C) Tezlik
   D) Aslida ega bo'la oladi

8. `strings.SplitSeq` ning asosiy afzalligi nima?
   A) Tezroq algoritm
   B) Natija slice'ini ajratmaydi
   C) Unicode'ni yaxshiroq ishlaydi
   D) Parallel ishlaydi

9. Go generics'ni qanday kompilyatsiya qiladi?
   A) Har tip uchun to'liq alohida nusxa
   B) Hamma narsani `interface{}` ga o'rab
   C) GC shape bo'yicha guruhlab, dictionary bilan
   D) Runtime'da JIT bilan

10. Generic type alias qaysi versiyada mumkin bo'ldi?
    A) 1.18
    B) 1.21
    C) 1.23
    D) 1.24

**Mini-loyiha**

TezYetkaz uchun **generic ma'lumot qatlamini** yozing. Fayllar: `generic/store.go`, `generic/iter.go`, `generic/cache.go`.

1. **Generic repository (`store.go`):**
   ```go
   type Identifiable interface{ GetID() string }
   type Store[T Identifiable] struct { ... }
   ```
   Metodlar: `Qosh(T) error`, `Ol(id string) (T, bool)`, `Ochir(id string) error`, `Uzunlik() int`, `Barchasi() iter.Seq[T]`. `Order`, `Courier`, `Merchant` — uchalasi `Identifiable` ni qanoatlantirsin.

2. **Generic iterator yordamchilari (`iter.go`):**
   `Filter`, `Map`, `Take`, `Skip`, `Chunk`, `Reduce`, `GroupBy`, `Zip`. Barchasi `iter.Seq` bilan ishlasin va **hech qanday oraliq slice yaratmasin**. Har birini test bilan qoplab, dangasa ekanini isbotlang (manba nechta element bergani hisoblagich bilan).

3. **Generic TTL kesh (`cache.go`):**
   `Cache[K comparable, V any]` — `sync.RWMutex` bilan himoyalangan, TTL'li. Metodlar: `Qoy(k, v, ttl)`, `Ol(k) (V, bool)`, `GetOrSet(k, ttl, f func() (V, error)) (V, error)`, `Tozala()`, `Kalitlar() iter.Seq[K]`.

4. **Amaliy qo'llash (`main.go`):**
   - 100 000 buyurtma yarating
   - Iterator zanjiri bilan: faqat "yetkazildi" statusdagilar → summa bo'yicha → eng katta 10 tasi. Nechta element haqiqatan ishlanganini o'lchang.
   - Xuddi shu natijani `slices` paketi bilan (oraliq slice'lar orqali) oling va ikkala usulning vaqti hamda allokatsiyalarini `testing.B` bilan solishtiring.

5. **Hujjatlashtirish (`docs/generics-report.md`):**
   - Har bir generic tip/funksiya uchun: nechta konkret tip bilan ishlatiladi, generic bo'lmasa qancha kod takrorlanardi
   - Iterator zanjiri va `slices` yondashuvining benchmark natijalari
   - Qaysi funksiyalar generic bo'lishi shart emasligi haqidagi xulosangiz

Yakuniy talab: `go vet ./...` toza, barcha kod Go 1.23+ da kompilyatsiya bo'lsin, va `go.mod` da to'g'ri `go` versiyasi ko'rsatilgan bo'lsin.
