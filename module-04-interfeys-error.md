# Modul 4 — Interfeys, method va xatolar bilan ishlash

Bir to'lov integratsiyasida shunday funksiya bor edi:

```go
func (p *PaymeClient) Tolov(...) (*Receipt, error) {
	// ...
	if resp.StatusCode != 200 {
		return nil, nil   // ← e'tibor bering
	}
	// ...
}
```

Xato holatida `nil, nil` qaytarilgan. Chaqiruvchi `if err != nil` bilan tekshirardi, xato yo'q edi, demak hammasi joyida — va keyingi qatorda `receipt.ID` deb yozardi. `nil` pointer dereference. Panic. Xizmat qulaydi.

Bu hali eng yomon variant emas. Yomonrog'i quyidagi kod edi:

```go
type MyError struct{ Code int }
func (e *MyError) Error() string { return fmt.Sprintf("xato %d", e.Code) }

func tekshir() error {
	var e *MyError = nil
	if xatoBor {
		e = &MyError{Code: 500}
	}
	return e            // ← e nil bo'lsa ham, qaytgan error nil EMAS
}

if err := tekshir(); err != nil {
	// BU YERGA HAR DOIM KIRADI
}
```

Xato yo'q bo'lsa ham `err != nil` rost bo'ladi. Kod xato yo'q joyda xato ko'radi.

Bu modul aynan shu ikki narsani — interfeyslarni va xatolarni — chuqur tushuntiradi. Ular Go'ning ikkita eng o'ziga xos jihati, va ularni yuzaki bilish yuqoridagi kabi bug'larga olib keladi.

---

## 4.1 Method va receiver

Method — bu qabul qilgichi (receiver) bo'lgan funksiya. Go'da klass yo'q, lekin istalgan tipga method biriktirish mumkin.

```go
package main

import (
	"fmt"
	"time"
)

type Order struct {
	ID        string
	Total     int64
	Status    OrderStatus
	CreatedAt time.Time
}

type OrderStatus int

const (
	StatusYangi OrderStatus = iota
	StatusYolda
	StatusYetkazildi
	StatusBekor
)

// Qiymat qabul qilgich — nusxa ustida ishlaydi
func (o Order) Yosh() time.Duration {
	return time.Since(o.CreatedAt)
}

func (o Order) Yakunlanganmi() bool {
	return o.Status == StatusYetkazildi || o.Status == StatusBekor
}

// Pointer qabul qilgich — aslini o'zgartiradi
func (o *Order) Bekor() {
	o.Status = StatusBekor
}

func main() {
	b := Order{ID: "ORD-1", Total: 4500000, CreatedAt: time.Now().Add(-2 * time.Hour)}

	fmt.Printf("Yoshi: %.0f soat\n", b.Yosh().Hours())
	fmt.Println("Yakunlanganmi:", b.Yakunlanganmi())

	b.Bekor()
	fmt.Println("Bekordan keyin:", b.Yakunlanganmi())
}
```

```
Yoshi: 2 soat
Yakunlanganmi: false
Bekordan keyin: true
```

`b.Bekor()` chaqirilganda `b` — qiymat, method esa pointer talab qiladi. Go avtomatik `(&b).Bekor()` ga aylantiradi. Teskarisi ham ishlaydi: pointer'da qiymat metodini chaqirsangiz, avtomatik dereferens bo'ladi.

Bu avtomatik konversiya faqat **adreslanadigan** (addressable) qiymatlar uchun ishlaydi:

```go
orders := map[string]Order{"a": {}}
orders["a"].Bekor()   // XATO: cannot call pointer method on map element
```

Map elementining manzilini olib bo'lmasligini Modul 3 da ko'rgan edik — mana shu yerda ham chiqadi.

### Qiymat yoki pointer qabul qilgich?

Bu Go'da eng ko'p bahs qilinadigan savol. Amaliy qoidalar:

**Pointer ishlating, agar:**
- Method qabul qilgichni o'zgartirsa
- Tip katta bo'lsa (nusxalash qimmat)
- Tipda `sync.Mutex` yoki boshqa nusxalanmaydigan narsa bo'lsa
- Tipning boshqa metodlaridan biri pointer ishlatsa

Oxirgi qoida eng muhimi: **bir tipda qiymat va pointer qabul qilgichlarni aralashtirmang.** Bu chalkashlik va nozik bug'lar manbai. Bittasini tanlang va butun tip bo'ylab shunga rioya qiling.

**Qiymat ishlating, agar:**
- Tip kichik va o'zgarmas bo'lsa (`time.Time`, `Point`, ID tiplar)
- Tip asosiy tipdan yasalgan bo'lsa (`type Tiyin int64`)

### Har qanday tipga method

Method faqat struct'ga emas, **o'z paketingizda e'lon qilingan har qanday tipga** biriktiriladi:

```go
package main

import "fmt"

type Tiyin int64

func (t Tiyin) Somga() float64 {
	return float64(t) / 100
}

func (t Tiyin) String() string {
	return fmt.Sprintf("%.2f so'm", t.Somga())
}

type KuryerRoyxati []string

func (k KuryerRoyxati) Bormi(ism string) bool {
	for _, v := range k {
		if v == ism {
			return true
		}
	}
	return false
}

func main() {
	narx := Tiyin(4500000)
	fmt.Println(narx)              // String() avtomatik chaqiriladi

	k := KuryerRoyxati{"Anvar", "Bobur"}
	fmt.Println(k.Bormi("Bobur"))
}
```

```
45000.00 so'm
true
```

`String() string` metodi maxsus: `fmt` paketi uni avtomatik topib ishlatadi. Bu `fmt.Stringer` interfeysining amalga oshirilishi — pastda tushuntiramiz.

`type Tiyin int64` — bu **yangi tip**, `int64` ning taxallusi emas. Ular orasida avtomatik konversiya yo'q:

```go
var t Tiyin = 100
var i int64 = t        // XATO
var i int64 = int64(t) // to'g'ri
```

Bu domen tiplarini yaratish uchun kuchli vosita: `Tiyin` va `Metr` ni tasodifan aralashtirib yubora olmaysiz.

Taxallus esa boshqacha yoziladi va butunlay bir xil tip degani:

```go
type Baytlar = []byte   // taxallus (alias), Go 1.9+
```

### 📝 O'zingizni sinang

**Test**

1. `func (o Order) X()` va `func (o *Order) Y()` orasidagi asosiy farq nima?
   A) `X` tezroq ishlaydi
   B) `Y` qabul qilgichni o'zgartira oladi
   C) `X` faqat `main` da chaqiriladi
   D) Farqi yo'q

2. Bir tipda qiymat va pointer qabul qilgichlarni aralashtirish nima uchun tavsiya etilmaydi?
   A) Kompilyatsiya xatosi beradi
   B) Chalkashlik va interfeys bilan bog'liq nozik bug'larga olib keladi
   C) Sekinlashtiradi
   D) `go vet` taqiqlaydi

3. `type Tiyin int64` nima yaratadi?
   A) `int64` uchun taxallus
   B) Yangi, alohida tip
   C) Konstanta
   D) Interfeys

4. `orders["a"].Bekor()` (pointer method) nima uchun ishlamaydi?
   A) Map faqat o'qish uchun
   B) Map elementi adreslanmaydi
   C) `Bekor` eksport qilinmagan
   D) Aslida ishlaydi

5. `String() string` metodi nima uchun maxsus?
   A) Kompilyator uni optimallashtiradi
   B) `fmt` paketi uni avtomatik ishlatadi
   C) U har doim kerak
   D) U GC'ga ta'sir qiladi

**Amaliy topshiriq**

1. TezYetkaz uchun `Tiyin` tipini to'liq yozing: `String()`, `Somga() float64`, `Qosh(Tiyin) Tiyin`, `FoizOl(foiz int) Tiyin` (yuqoriga yaxlitlash bilan). Barcha pul maydonlarini `int64` dan `Tiyin` ga o'zgartiring va kod baribir kompilyatsiya bo'lishiga erishing.
2. `Order` uchun metodlar to'plamini yozing: `Yosh()`, `Kechikkanmi(muddat time.Duration) bool`, `Yakunlanganmi()`, `StatusOzgartir(yangi OrderStatus) error`, `JamiVazn() float64`. Qaysilari qiymat, qaysilari pointer qabul qilgich bo'lishi kerakligini hal qiling va tanlovingizni izohda asoslang.

**Mulohaza savollari**

1. Go'da klass yo'q, lekin method bor. Bu kompozitsiyani rag'batlantiradi. Amalda bu kod tuzilishiga qanday ta'sir qiladi?
2. `type Tiyin int64` domen tiplari yaratishga imkon beradi, lekin har bir operatsiyada konversiya yozishga majbur qiladi. Bu savdo qachon o'zini oqlaydi?
3. Qiymat qabul qilgichli metodlar tipni "o'zgarmas" qila olmaydi (chaqiruvchi baribir maydonni o'zgartira oladi). Go'da haqiqiy immutability qanday erishiladi?

---

## 4.2 Interfeys — Go'ning eng chiroyli g'oyasi

Boshqa tillarda interfeysni amalga oshirish uchun buni **e'lon qilish** kerak: `class PaymeClient implements PaymentGateway`. Go'da esa bunday e'lon yo'q. Agar tip interfeysning barcha metodlariga ega bo'lsa — u avtomatik shu interfeysni qanoatlantiradi.

Bu **structural typing** (yoki "duck typing, lekin kompilyatsiya paytida tekshiriladigan") deb ataladi.

```go
package main

import "fmt"

// Interfeys — faqat metodlar ro'yxati
type Notifier interface {
	Yubor(qabulQiluvchi, xabar string) error
}

// Uchta amalga oshirish. Hech biri "implements" deb yozmagan.
type SMSNotifier struct{ APIKey string }

func (s SMSNotifier) Yubor(qabulQiluvchi, xabar string) error {
	fmt.Printf("[SMS] %s -> %s\n", qabulQiluvchi, xabar)
	return nil
}

type TelegramNotifier struct{ BotToken string }

func (t TelegramNotifier) Yubor(qabulQiluvchi, xabar string) error {
	fmt.Printf("[Telegram] %s -> %s\n", qabulQiluvchi, xabar)
	return nil
}

type LogNotifier struct{}

func (LogNotifier) Yubor(qabulQiluvchi, xabar string) error {
	fmt.Printf("[LOG] %s: %s\n", qabulQiluvchi, xabar)
	return nil
}

// Funksiya interfeysni qabul qiladi — konkret tipni bilmaydi
func buyurtmaQabulQilindi(n Notifier, telefon, buyurtmaID string) error {
	return n.Yubor(telefon, "Buyurtmangiz qabul qilindi: "+buyurtmaID)
}

func main() {
	kanallar := []Notifier{
		SMSNotifier{APIKey: "xxx"},
		TelegramNotifier{BotToken: "yyy"},
		LogNotifier{},
	}

	for _, k := range kanallar {
		buyurtmaQabulQilindi(k, "+998901234567", "ORD-7781")
	}
}
```

```
[SMS] +998901234567 -> Buyurtmangiz qabul qilindi: ORD-7781
[Telegram] +998901234567 -> Buyurtmangiz qabul qilindi: ORD-7781
[LOG] +998901234567: Buyurtmangiz qabul qilindi: ORD-7781
```

Bu dizaynning kuchli tomoni: **interfeysni iste'molchi belgilaydi, ishlab chiqaruvchi emas.**

Java'da `PaymentGateway` interfeysi to'lov kutubxonasida e'lon qilinadi va sizning kodingiz unga moslashadi. Go'da esa siz o'z paketingizda o'zingizga kerak bo'lgan metodlarni ta'riflaysiz, va begona kutubxona — hech narsa bilmagan holda — sizning interfeysingizni qanoatlantiradi.

### Kichik interfeyslar

Go standart kutubxonasidagi eng mashhur interfeyslar bitta metoddan iborat:

```go
type Stringer interface { String() string }
type error interface  { Error() string }
type Reader interface { Read(p []byte) (n int, err error) }
type Writer interface { Write(p []byte) (n int, err error) }
type Closer interface { Close() error }
```

Rob Pike'ning qoidasi: *"Interfeys qanchalik katta bo'lsa, abstraksiya shunchalik zaif."*

Katta interfeys — bu bitta konkret tipni takrorlash. Kichik interfeys — bu haqiqiy abstraksiya. `io.Writer` bitta metodga ega, va shu tufayli fayl, tarmoq ulanishi, `strings.Builder`, HTTP javob, gzip siquvchi — barchasi uni qanoatlantiradi.

```go
package main

import (
	"bytes"
	"fmt"
	"io"
	"os"
	"strings"
)

// Bitta funksiya, har xil maqsad
func hisobotYoz(w io.Writer, buyurtmalar []string) error {
	for i, b := range buyurtmalar {
		if _, err := fmt.Fprintf(w, "%d. %s\n", i+1, b); err != nil {
			return err
		}
	}
	return nil
}

func main() {
	buyurtmalar := []string{"ORD-1", "ORD-2", "ORD-3"}

	hisobotYoz(os.Stdout, buyurtmalar)          // terminalga

	var buf bytes.Buffer
	hisobotYoz(&buf, buyurtmalar)               // xotiraga
	fmt.Println("buferda", buf.Len(), "bayt")

	var sb strings.Builder
	hisobotYoz(&sb, buyurtmalar)                // string'ga

	f, _ := os.Create("hisobot.txt")
	defer f.Close()
	hisobotYoz(f, buyurtmalar)                  // faylga
}
```

```
1. ORD-1
2. ORD-2
3. ORD-3
buferda 24 bayt
```

Bitta funksiya, to'rtta butunlay boshqa maqsad. Va uni test qilish oson — `bytes.Buffer` beriladi va natija tekshiriladi.

### Interfeys kompozitsiyasi

```go
type Reader interface { Read(p []byte) (int, error) }
type Writer interface { Write(p []byte) (int, error) }

type ReadWriter interface {
	Reader
	Writer
}
```

Interfeyslarni birlashtirish mumkin. Standart kutubxonada `io.ReadWriter`, `io.ReadCloser`, `io.ReadWriteCloser` shunday yasalgan.

### Kompilyatsiya paytida tekshirish

Tipingiz interfeysni qanoatlantirishini tekshirish uchun mashhur idioma bor:

```go
var _ Notifier = (*SMSNotifier)(nil)
var _ Notifier = SMSNotifier{}
```

Bu qatorlar hech narsa qilmaydi — lekin agar `SMSNotifier` `Notifier` ni qanoatlantirmasa, **kompilyatsiya xatosi** beradi. Katta kod bazasida bu juda foydali: metod imzosini o'zgartirganingizda, xato aynan shu joyda va tushunarli xabar bilan chiqadi.

### 📝 O'zingizni sinang

**Test**

1. Go'da tip interfeysni amalga oshirganini qanday e'lon qiladi?
   A) `implements` kalit so'zi bilan
   B) Hech qanday e'lon kerak emas — metodlari mos bo'lsa yetarli
   C) Struct tegi bilan
   D) `//go:implements` direktivasi bilan

2. "Interfeysni iste'molchi belgilaydi" degani nima?
   A) Interfeys kutubxonada e'lon qilinadi
   B) Siz o'z paketingizda kerakli metodlarni ta'riflaysiz, begona tip uni qanoatlantiradi
   C) Interfeys runtime'da yaratiladi
   D) Interfeys foydalanuvchi tomonidan sozlanadi

3. Rob Pike'ning interfeyslar haqidagi qoidasi nima?
   A) Interfeys qanchalik katta bo'lsa, shunchalik yaxshi
   B) Interfeys qanchalik katta bo'lsa, abstraksiya shunchalik zaif
   C) Har bir tip interfeys bo'lishi kerak
   D) Interfeyslar sekin ishlaydi

4. `var _ Notifier = (*SMSNotifier)(nil)` nima qiladi?
   A) Yangi obyekt yaratadi
   B) Kompilyatsiya paytida interfeys mosligini tekshiradi
   C) `nil` pointer bilan test qiladi
   D) Hech narsa, o'chirib tashlash mumkin

5. `io.Writer` ni nechta metod tashkil qiladi?
   A) 1
   B) 2
   C) 3
   D) 5

**Amaliy topshiriq**

1. TezYetkaz uchun `Notifier` interfeysini va uchta amalga oshirishni yozing: `SMSNotifier`, `TelegramNotifier`, `EmailNotifier`. Keyin `MultiNotifier` yozing — u `[]Notifier` saqlaydi va `Yubor` ni barchasiga yuboradi, birortasida xato bo'lsa ham qolganlariga yuborishda davom etadi va oxirida barcha xatolarni birga qaytaradi.
2. `PaymentGateway` interfeysini `Tolov(orderID string, summa Tiyin) (txID string, err error)` va `Qaytar(txID string) error` metodlari bilan yozing. `PaymeGateway`, `ClickGateway` va `NaqdGateway` amalga oshirishlarini yasang. `NaqdGateway.Qaytar` "naqd to'lovni qaytarib bo'lmaydi" xatosini qaytarsin.

**Mulohaza savollari**

1. Implicit interfeys qanoatlantirish — kuchli, lekin tipning qaysi interfeyslarni qanoatlantirishini ko'rish qiyinlashadi. Bu qanday muammo tug'diradi va IDE/vositalar buni qanday hal qiladi?
2. Standart kutubxonadagi eng ko'p ishlatiladigan interfeyslar bitta metodli. Bu tasodifmi yoki dizayn tamoyilining natijasimi? O'z loyihangizda bunga qanday erishasiz?
3. Interfeysni iste'molchi tomonida e'lon qilish — Go'ning idiomasi. Lekin bu bir xil interfeysning bir necha paketda takrorlanishiga olib keladi. Bu takrorlanish qabul qilinarlimi?

---

## 4.3 Interfeys ichida nima bor va `nil` tuzoq

Endi modulning boshidagi ikkinchi bug'ga qaytamiz. Uni tushunish uchun interfeysning ichini ko'rish kerak.

> **🔧 Kapot ostida**
>
> Interfeys qiymati — bu **ikki so'zli (16 bayt) struct**. Runtime'da ikki xil ko'rinishi bor.
>
> Metodli interfeyslar uchun (`iface`):
>
> ```go
> type iface struct {
>     tab  *itab           // tip va metod jadvaliga pointer
>     data unsafe.Pointer  // haqiqiy qiymatga pointer
> }
> ```
>
> `itab` (interface table) — bu kesh: unda konkret tipning identifikatori va shu interfeysning metodlariga to'g'ri keladigan funksiya pointer'lari jadvali yotadi. `itab` runtime tomonidan bir marta yasaladi va keshlanadi — shuning uchun interfeys orqali metod chaqirish arzon: jadvaldan pointer olib, unga sakrash.
>
> Metodsiz interfeys (`any`, ya'ni `interface{}`) uchun `eface`:
>
> ```go
> type eface struct {
>     _type *_type
>     data  unsafe.Pointer
> }
> ```
>
> **Endi eng muhimi.** Interfeys `nil` deb hisoblanadi faqat va faqat **ikkala** maydon ham `nil` bo'lganda.
>
> ```go
> var e *MyError = nil     // konkret tipdagi nil pointer
> var err error = e        // interfeysga tayinlash
> ```
>
> Bu tayinlashda `iface` shunday to'ldiriladi: `tab` = `*MyError` uchun itab (nil emas!), `data` = `nil`. Ya'ni interfeysning yarmi to'ldirilgan. Shuning uchun `err != nil` **rost**.
>
> Bu Go'dagi eng mashhur tuzoq. Uning nomi ham bor: "typed nil".

Buni ko'rib chiqamiz:

```go
package main

import "fmt"

type ValidationError struct {
	Field string
}

func (e *ValidationError) Error() string {
	return "noto'g'ri maydon: " + e.Field
}

// XATO YONDASHUV
func tekshirYomon(vazn float64) error {
	var e *ValidationError    // nil
	if vazn < 0 {
		e = &ValidationError{Field: "vazn"}
	}
	return e                  // nil bo'lsa ham interfeys nil emas!
}

// TO'G'RI YONDASHUV
func tekshirYaxshi(vazn float64) error {
	if vazn < 0 {
		return &ValidationError{Field: "vazn"}
	}
	return nil                // aniq nil qaytaramiz
}

func main() {
	err1 := tekshirYomon(5)
	fmt.Printf("yomon: err == nil? %v  (tip: %T, qiymat: %v)\n", err1 == nil, err1, err1)

	err2 := tekshirYaxshi(5)
	fmt.Printf("yaxshi: err == nil? %v  (tip: %T)\n", err2 == nil, err2)
}
```

```
yomon: err == nil? false  (tip: *main.ValidationError, qiymat: <nil>)
yaxshi: err == nil? true  (tip: <nil>)
```

`%T` aniq ko'rsatib turibdi: birinchi holatda interfeysda tip ma'lumoti bor, qiymat esa `nil`.

> **⚠️ Amaliyotda**
>
> Bu tuzoqning eng ko'p uchraydigan ko'rinishi — konkret xato tipini qaytaradigan yordamchi funksiya:
>
> ```go
> func (r *OrderRepo) validate(o Order) *ValidationError {
>     if o.Total <= 0 {
>         return &ValidationError{Field: "total"}
>     }
>     return nil
> }
>
> func (r *OrderRepo) Save(o Order) error {
>     if err := r.validate(o); err != nil {   // ← *ValidationError bilan solishtiryapmiz
>         return err                          // ← bu yerda hammasi to'g'ri
>     }
>     return r.db.Insert(o)
> }
> ```
>
> Bu kod to'g'ri ishlaydi, chunki `err` bu yerda `*ValidationError` tipida, `error` emas. Lekin biroz refaktoring qiling:
>
> ```go
> func (r *OrderRepo) Save(o Order) error {
>     err := r.validate(o)   // err endi *ValidationError
>     if err != nil {
>         return err
>     }
>     return nil
> }
>
> // Chaqiruvchida:
> if err := repo.Save(o); err != nil {   // HAR DOIM rost bo'lmaydi — bu holat to'g'ri
> ```
>
> Yana biroz o'zgartiring va muammo paydo bo'ladi:
>
> ```go
> func (r *OrderRepo) Save(o Order) error {
>     var err error = r.validate(o)   // ← konkret nil ni interfeysga aylantirdik
>     return err                       // ← endi hech qachon nil emas
> }
> ```
>
> Bir loyihada shu tarzda barcha `Save` chaqiruvlari "muvaffaqiyatsiz" deb hisoblanardi, lekin ma'lumot bazaga yozilardi. Natijada retry mexanizmi ishga tushib, har bir buyurtma uch marta yozilardi.
>
> **Oltin qoida: funksiyalar hech qachon konkret xato tipini qaytarmasin — doim `error` interfeysini qaytaring.** `go vet` ning `nilness` tahlili ba'zi holatlarni topadi, `golangci-lint` dagi `nilnil` linteri esa `nil, nil` qaytarishni bloklaydi.

### Interfeysning narxi

Interfeys bepul emas. Uchta narx bor:

**1. Metod chaqirish bilvosita.** Konkret tipda metod chaqirish kompilyatsiya paytida hal qilinadi va inline bo'lishi mumkin. Interfeys orqali chaqirish `itab` dagi pointer'ga sakrash — inline qilib bo'lmaydi.

**2. Allokatsiya.** Qiymatni interfeysga solganingizda, u ko'pincha heap'ga ko'chadi (chunki `data` pointer bo'lishi kerak):

```go
var s fmt.Stringer = Tiyin(100)   // Tiyin heap'ga ko'chishi mumkin
```

Kichik qiymatlar uchun Go optimallashtirishga ega (kichik butun sonlar oldindan yaratilgan), lekin umumiy holda allokatsiya bo'ladi.

**3. Kesh samaradorligi.** `[]Notifier` da elementlar 16 baytlik interfeys header'lari, haqiqiy ma'lumot esa heap'da tarqoq yotadi. `[]SMSNotifier` da hamma narsa ketma-ket.

Bu narxlar odatda ahamiyatsiz. Lekin sekundiga million marta chaqiriladigan issiq yo'lda — muhim. Modul 7 da buni o'lchashni ko'ramiz.

### 📝 O'zingizni sinang

**Test**

1. Interfeys qiymati nechta so'zdan (64-bit tizimda) iborat?
   A) 1
   B) 2
   C) 3
   D) 4

2. Interfeys qachon `nil` bo'ladi?
   A) `data` `nil` bo'lganda
   B) Tip ma'lumoti `nil` bo'lganda
   C) Ikkala maydon ham `nil` bo'lganda
   D) Hech qachon

3. `var e *MyError = nil; var err error = e; err == nil` nima qaytaradi?
   A) `true`
   B) `false`
   C) Panic
   D) Kompilyatsiya xatosi

4. `itab` nima?
   A) Interfeys ma'lumotlari
   B) Tip va metod jadvalini saqlovchi keshlangan struktura
   C) Xotira allokatori
   D) Goroutine jadvali

5. Xato qaytaradigan funksiya qanday tip qaytarishi kerak?
   A) Konkret xato tipini (`*ValidationError`)
   B) `error` interfeysini
   C) `any`
   D) `bool`

**Amaliy topshiriq**

1. "Typed nil" tuzog'ini o'zingiz takrorlang: `*ValidationError` qaytaradigan funksiya yozing, uni `error` ga aylantiring va `err != nil` har doim rost bo'lishini isbotlang. Keyin `%T` va `%v` bilan interfeys ichini ko'rsating. Natijani `docs/typed-nil.md` da hujjatlashtiring.
2. Interfeys narxini o'lchang: `Notifier` interfeysi orqali va to'g'ridan-to'g'ri konkret tip orqali 10 million marta metod chaqirib, `testing.B` bilan solishtiring. `-benchmem` bilan allokatsiyalarni ham ko'ring.

**Mulohaza savollari**

1. "Typed nil" muammosi tilning dizayn kamchiligimi yoki muqarrar natijami? Boshqa yechim (masalan, interfeysni `data == nil` bo'lganda ham `nil` deb hisoblash) qanday muammoga olib kelardi?
2. Interfeys allokatsiya keltirib chiqaradi. Bu qaysi holatlarda muhim va Go dasturchisi buni qanday aniqlaydi?
3. `go vet` "typed nil" ning barcha holatlarini topa olmaydi. Nima uchun bu statik tahlil uchun qiyin masala?

---

## 4.4 Type assertion va type switch

Interfeysdan konkret tipni ajratib olish kerak bo'lganda **type assertion** ishlatiladi.

```go
package main

import "fmt"

func main() {
	var qiymat any = "Toshkent"

	// Xavfli shakl — mos kelmasa panic
	s := qiymat.(string)
	fmt.Println(s)

	// Xavfsiz shakl — comma-ok
	n, ok := qiymat.(int)
	fmt.Println(n, ok)

	// Bu panic qilardi:
	// n2 := qiymat.(int)   // panic: interface conversion
}
```

```
Toshkent
0 false
```

**Deyarli har doim comma-ok shaklini ishlating.** Panic'ga arziydigan holat kam.

### Type switch

Bir nechta tipni tekshirish uchun:

```go
package main

import (
	"fmt"
	"time"
)

func tavsifla(v any) string {
	switch x := v.(type) {
	case nil:
		return "hech narsa"
	case string:
		return fmt.Sprintf("matn (%d belgi)", len(x))
	case int, int64:
		return fmt.Sprintf("butun son: %v", x)
	case float64:
		return fmt.Sprintf("kasr son: %.2f", x)
	case bool:
		if x {
			return "rost"
		}
		return "yolg'on"
	case time.Time:
		return "vaqt: " + x.Format(time.RFC3339)
	case []byte:
		return fmt.Sprintf("baytlar (%d ta)", len(x))
	case error:
		return "xato: " + x.Error()
	default:
		return fmt.Sprintf("noma'lum tip: %T", x)
	}
}

func main() {
	for _, v := range []any{
		"Toshkent", 42, 3.14, true, nil,
		time.Now(), []byte{1, 2, 3},
		fmt.Errorf("nimadir buzildi"),
		struct{ X int }{5},
	} {
		fmt.Println(tavsifla(v))
	}
}
```

```
matn (8 belgi)
butun son: 42
kasr son: 3.14
rost
hech narsa
vaqt: 2026-08-15T15:02:11+05:00
baytlar (3 ta)
xato: nimadir buzildi
noma'lum tip: struct { X int }
```

Diqqat: `case int, int64:` da bir nechta tip bo'lgani uchun `x` ning tipi `any` bo'lib qoladi. Bitta tipli `case` larda esa `x` aynan shu tipda bo'ladi.

### Kengaytirilgan interfeys tekshiruvi

Bu texnika standart kutubxonada keng ishlatiladi. Tip qo'shimcha imkoniyatga ega ekanini tekshirasiz:

```go
func nusxaKochir(dst io.Writer, src io.Reader) (int64, error) {
	// Agar src o'zi ko'chira olsa — undan foydalanamiz
	if wt, ok := src.(io.WriterTo); ok {
		return wt.WriteTo(dst)
	}
	// Agar dst o'zi o'qiy olsa
	if rf, ok := dst.(io.ReaderFrom); ok {
		return rf.ReadFrom(src)
	}
	// Aks holda oddiy bufer bilan
	return buferBilanNusxa(dst, src)
}
```

`io.Copy` aynan shunday ishlaydi. Agar manba fayl bo'lsa va maqsad socket bo'lsa, Linux'da `sendfile()` tizim chaqiruvi ishlatiladi — ma'lumot foydalanuvchi maydoniga umuman chiqmaydi. Buni siz ko'rmaysiz, lekin tezlik bir necha barobar oshadi.

### 📝 O'zingizni sinang

**Test**

1. `v.(string)` mos kelmasa nima bo'ladi?
   A) `nil` qaytaradi
   B) Bo'sh string qaytaradi
   C) Panic
   D) Kompilyatsiya xatosi

2. Qaysi shakl xavfsiz?
   A) `s := v.(string)`
   B) `s, ok := v.(string)`
   C) `s := string(v)`
   D) `s := v.String()`

3. `switch x := v.(type)` da `case int, int64:` bo'lsa, `x` ning tipi nima?
   A) `int`
   B) `int64`
   C) `any`
   D) Kompilyatsiya xatosi

4. Kengaytirilgan interfeys tekshiruvi nima uchun ishlatiladi?
   A) Xatolarni topish uchun
   B) Tip qo'shimcha, tezroq usulni qo'llashini aniqlash uchun
   C) Xotira tejash uchun
   D) Debug uchun

5. `io.Copy` fayl → socket holatida Linux'da nimadan foydalanadi?
   A) Oddiy bufer
   B) `sendfile()` tizim chaqiruvi
   C) `mmap`
   D) Goroutine'lar

**Amaliy topshiriq**

1. TezYetkaz uchun `JSONga(v any) (string, error)` funksiyasini yozing — u type switch bilan asosiy tiplarni (`string`, sonlar, `bool`, `nil`, `[]any`, `map[string]any`, `time.Time`, `Tiyin`) qo'lda JSON'ga aylantirsin. Rekursiv bo'lsin. Standart `encoding/json` bilan natijani solishtiring.
2. `Notifier` interfeysiga ixtiyoriy `BatchNotifier` interfeysini qo'shing (`YuborBatch([]string, string) error`). `MultiNotifier` type assertion bilan tekshirib, agar amalga oshirilgan bo'lsa batch metodni, aks holda birma-bir yuborishni ishlatsin.

**Mulohaza savollari**

1. Type assertion runtime'da tekshiriladi. Bu Go'ning statik tiplashtirilgan til degan da'vosiga zid emasmi? Qachon type assertion kod dizaynidagi muammo belgisi bo'ladi?
2. Kengaytirilgan interfeys tekshiruvi kuchli optimallashtirish beradi, lekin API'ni yashirin qiladi — foydalanuvchi qo'shimcha metodni amalga oshirmasa, tezlikni yo'qotadi va buni bilmaydi. Bu qabul qilinarlimi?
3. `any` (ya'ni `interface{}`) ishlatish tip xavfsizligini yo'qotadi. Generics (Modul 5) qaysi holatlarda uni almashtira oladi, qaysilarida yo'q?

---

## 4.5 Xatolar: asoslar va sentinel

Go'da xato — bu oddiy qiymat. `error` interfeysi eng soddasi:

```go
type error interface {
	Error() string
}
```

Xato yaratishning uch yo'li:

```go
package main

import (
	"errors"
	"fmt"
)

func main() {
	// 1. errors.New — oddiy, o'zgarmas xato
	e1 := errors.New("kuryer topilmadi")

	// 2. fmt.Errorf — formatlangan
	e2 := fmt.Errorf("buyurtma %s topilmadi", "ORD-7781")

	// 3. O'z tipingiz
	e3 := &ValidationError{Field: "vazn", Value: -5}

	fmt.Println(e1)
	fmt.Println(e2)
	fmt.Println(e3)
}

type ValidationError struct {
	Field string
	Value any
}

func (e *ValidationError) Error() string {
	return fmt.Sprintf("noto'g'ri qiymat: %s = %v", e.Field, e.Value)
}
```

```
kuryer topilmadi
buyurtma ORD-7781 topilmadi
noto'g'ri qiymat: vazn = -5
```

### Sentinel xatolar

Chaqiruvchi xatoning aynan qaysi turi ekanini bilishi kerak bo'lsa, oldindan e'lon qilingan xato qiymatlari — **sentinel errors** — ishlatiladi:

```go
package main

import (
	"errors"
	"fmt"
)

var (
	ErrBuyurtmaTopilmadi = errors.New("buyurtma topilmadi")
	ErrKuryerBand        = errors.New("kuryer band")
	ErrNoqonuniyStatus   = errors.New("status o'tishi noqonuniy")
	ErrYetarliMablagYoq  = errors.New("mablag' yetarli emas")
)

type Store struct {
	orders map[string]Order
}

func (s *Store) Ol(id string) (Order, error) {
	o, bor := s.orders[id]
	if !bor {
		return Order{}, ErrBuyurtmaTopilmadi
	}
	return o, nil
}

func main() {
	s := &Store{orders: map[string]Order{}}

	_, err := s.Ol("ORD-999")
	if errors.Is(err, ErrBuyurtmaTopilmadi) {
		fmt.Println("404 qaytaramiz")
	}
}

type Order struct{ ID string }
```

```
404 qaytaramiz
```

Konventsiya: sentinel xato nomlari `Err` bilan boshlanadi. Standart kutubxonada `io.EOF`, `sql.ErrNoRows`, `os.ErrNotExist` — barchasi shunday.

**Nima uchun `errors.Is`, oddiy `==` emas?** Chunki xato o'ralган (wrapped) bo'lishi mumkin — buni keyingi bo'limda ko'ramiz. `errors.Is` o'rash zanjirini butunlay tekshirib chiqadi, `==` esa faqat yuza qatlamni.

### O'z xato tipingiz

Xato bilan birga qo'shimcha ma'lumot uzatish kerak bo'lsa:

```go
package main

import (
	"errors"
	"fmt"
)

type YetarliMablagYoqError struct {
	Kerak    int64
	Mavjud   int64
	MijozID  string
}

func (e *YetarliMablagYoqError) Error() string {
	return fmt.Sprintf("mijoz %s: kerak %d tiyin, mavjud %d tiyin (yetishmaydi %d)",
		e.MijozID, e.Kerak, e.Mavjud, e.Kerak-e.Mavjud)
}

func (e *YetarliMablagYoqError) Yetishmaydi() int64 {
	return e.Kerak - e.Mavjud
}

func tolovAmalgaOshir(mijozID string, summa, balans int64) error {
	if balans < summa {
		return &YetarliMablagYoqError{Kerak: summa, Mavjud: balans, MijozID: mijozID}
	}
	return nil
}

func main() {
	err := tolovAmalgaOshir("CUS-1", 5000000, 3200000)

	var mErr *YetarliMablagYoqError
	if errors.As(err, &mErr) {
		fmt.Println("Xabar:", mErr)
		fmt.Printf("Yetishmaydigan summa: %d tiyin\n", mErr.Yetishmaydi())
		fmt.Println("Foydalanuvchiga: hisobingizni to'ldiring")
	}
}
```

```
Xabar: mijoz CUS-1: kerak 5000000 tiyin, mavjud 3200000 tiyin (yetishmaydi 1800000)
Yetishmaydigan summa: 1800000 tiyin
Foydalanuvchiga: hisobingizni to'ldiring
```

`errors.As` — bu type assertion, lekin o'rash zanjiri bo'ylab. Ikkinchi argument **pointer'ga pointer** bo'lishi kerak (`&mErr`, bu yerda `mErr` allaqachon pointer).

### 📝 O'zingizni sinang

**Test**

1. `error` interfeysi nechta metodga ega?
   A) 0
   B) 1
   C) 2
   D) 3

2. Sentinel xatolar konventsiya bo'yicha qanday nomlanadi?
   A) `Error` prefiksi bilan
   B) `Err` prefiksi bilan
   C) `E` prefiksi bilan
   D) Konventsiya yo'q

3. `errors.Is` ni `==` o'rniga nima uchun ishlatish kerak?
   A) Tezroq
   B) O'ralgan xatolar zanjirini ham tekshiradi
   C) `nil` bilan xavfsiz ishlaydi
   D) Kompilyator talab qiladi

4. `errors.As(err, &target)` da `target` nima bo'lishi kerak?
   A) Interfeys qiymati
   B) Konkret xato tipidagi o'zgaruvchining manzili
   C) String
   D) `any`

5. Qachon o'z xato tipingizni yozish kerak?
   A) Har doim
   B) Xato bilan birga qo'shimcha ma'lumot uzatish kerak bo'lganda
   C) Hech qachon
   D) Faqat kutubxonalarda

**Amaliy topshiriq**

1. TezYetkaz uchun to'liq xatolar to'plamini yozing: `ErrBuyurtmaTopilmadi`, `ErrKuryerTopilmadi`, `ErrKuryerBand`, `ErrDokonYopiq`, `ErrNoqonuniyStatus`. Plus ikkita boy xato tipi: `ValidationError` (maydon, qiymat, sabab) va `StatusOtishError` (joriy status, so'ralgan status, ruxsat etilganlar ro'yxati).
2. `StatusOzgartir` metodini shu xatolar bilan qayta yozing. Chaqiruvchi tomonda `errors.Is` va `errors.As` bilan har bir xato turini ajratib, HTTP status kodiga moslashtiruvchi funksiya yozing: `XatoHTTPKodi(err error) int`.

**Mulohaza savollari**

1. Sentinel xatolar global o'zgaruvchilar. Bu qanday xatarni tug'diradi (masalan, kimdir `ErrBuyurtmaTopilmadi = ...` deb qayta tayinlasa)? Qanday himoyalanish mumkin?
2. Xatoni matn sifatida solishtirish (`err.Error() == "not found"`) nima uchun yomon amaliyot? U qaysi holatda muqarrar bo'ladi?
3. Go'da xato — qiymat. Bu istisnolarga (exception) nisbatan qanday afzallik va kamchilik beradi? Qaysi holatda istisnolar aniqroq kod beradi?

---

## 4.6 Xatoni o'rash: `%w`, `errors.Is`, `errors.As`, `errors.Join`

Xato pastdan yuqoriga ko'tarilganda, har bir qatlam kontekst qo'shishi kerak. Aks holda logda "connection refused" degan xato paydo bo'ladi va uning qayerdan kelgani noma'lum qoladi.

### Go 1.13 dagi burilish nuqtasi

> *Go 1.13+ talab qiladi*

2019-yilgacha kontekst qo'shishning yagona yo'li shu edi:

```go
return fmt.Errorf("buyurtma saqlanmadi: %v", err)
```

Muammo: `%v` xatoni matnga aylantiradi va asl xato **yo'qoladi**. Chaqiruvchi endi `errors.Is(err, sql.ErrNoRows)` qila olmaydi.

Go 1.13 `%w` fe'lini keltirdi:

```go
return fmt.Errorf("buyurtma saqlanmadi: %w", err)
```

Farqi bitta harfda, lekin natija tubdan boshqa: `%w` asl xatoni **saqlaydi** va zanjir hosil qiladi.

```go
package main

import (
	"database/sql"
	"errors"
	"fmt"
)

// Qatlam 1 — repository
func repoOl(id string) error {
	return fmt.Errorf("orders jadvalidan o'qishda: %w", sql.ErrNoRows)
}

// Qatlam 2 — service
func servisOl(id string) error {
	if err := repoOl(id); err != nil {
		return fmt.Errorf("buyurtma %s ni olishda: %w", id, err)
	}
	return nil
}

// Qatlam 3 — HTTP handler
func handler(id string) {
	err := servisOl(id)
	if err == nil {
		return
	}

	fmt.Println("To'liq xabar:", err)
	fmt.Println()

	// Zanjirni bo'ylab tekshirish
	if errors.Is(err, sql.ErrNoRows) {
		fmt.Println("-> 404 Not Found qaytaramiz")
	}

	// Zanjirni ochib chiqish
	fmt.Println("\nZanjir:")
	for e := err; e != nil; e = errors.Unwrap(e) {
		fmt.Printf("  %T: %v\n", e, e)
	}
}

func main() {
	handler("ORD-7781")
}
```

```
To'liq xabar: buyurtma ORD-7781 ni olishda: orders jadvalidan o'qishda: sql: no rows in result set

-> 404 Not Found qaytaramiz

Zanjir:
  *fmt.wrapError: buyurtma ORD-7781 ni olishda: orders jadvalidan o'qishda: sql: no rows in result set
  *fmt.wrapError: orders jadvalidan o'qishda: sql: no rows in result set
  *errors.errorString: sql: no rows in result set
```

Uchta qatlam kontekst qo'shdi, va eng pastdagi `sql.ErrNoRows` hali ham topilishi mumkin.

> **🔧 Kapot ostida**
>
> `fmt.Errorf` `%w` ni ko'rganda oddiy `*errorString` emas, maxsus tip qaytaradi:
>
> ```go
> type wrapError struct {
>     msg string
>     err error      // o'ralgan xato
> }
>
> func (e *wrapError) Error() string { return e.msg }
> func (e *wrapError) Unwrap() error { return e.err }
> ```
>
> `errors.Is(err, target)` shunday ishlaydi: `err == target` ni tekshiradi; teng bo'lmasa, `err` da `Is(error) bool` metodi bormi deb qaraydi (bu maxsus solishtirish yozish imkonini beradi); keyin `Unwrap()` chaqirib, bitta pastga tushadi va takrorlaydi. Zanjir tugaguncha davom etadi.
>
> `errors.As(err, target)` xuddi shunday yuradi, lekin har bosqichda tipni `target` ning tipiga tayinlash mumkinmi deb tekshiradi (reflection orqali).
>
> **Muhim nuans:** `Unwrap()` metodi ikki xil imzoga ega bo'lishi mumkin. `Unwrap() error` — bitta xato. `Unwrap() []error` — bir nechta (Go 1.20 dan). `errors.Is` va `errors.As` ikkalasini ham tushunadi va ikkinchi holatda **butun daraxtni** aylanadi.

### `errors.Join` — Go 1.20 dagi qo'shimcha

> *Go 1.20+ talab qiladi*

Ba'zan bir nechta mustaqil xato bo'ladi. Masalan, forma validatsiyasida barcha xatolarni bir vaqtda ko'rsatish kerak — birinchisida to'xtab, foydalanuvchini bir-bir tuzatishga majburlash yomon UX.

```go
package main

import (
	"errors"
	"fmt"
)

var (
	ErrVaznNotogri   = errors.New("vazn noto'g'ri")
	ErrManzilBosh    = errors.New("manzil bo'sh")
	ErrTelefonNotogri = errors.New("telefon raqami noto'g'ri")
)

type OrderRequest struct {
	Vazn    float64
	Manzil  string
	Telefon string
}

func (r OrderRequest) Tekshir() error {
	var xatolar []error

	if r.Vazn <= 0 || r.Vazn > 200 {
		xatolar = append(xatolar, fmt.Errorf("%w: %.1f kg", ErrVaznNotogri, r.Vazn))
	}
	if r.Manzil == "" {
		xatolar = append(xatolar, ErrManzilBosh)
	}
	if len(r.Telefon) != 13 {
		xatolar = append(xatolar, fmt.Errorf("%w: %q", ErrTelefonNotogri, r.Telefon))
	}

	return errors.Join(xatolar...)   // hech narsa bo'lmasa nil qaytaradi
}

func main() {
	r := OrderRequest{Vazn: -3, Manzil: "", Telefon: "998901"}

	err := r.Tekshir()
	fmt.Println("Barcha xatolar:")
	fmt.Println(err)

	fmt.Println("\nAlohida tekshiruvlar:")
	fmt.Println("vazn muammosi:", errors.Is(err, ErrVaznNotogri))
	fmt.Println("manzil muammosi:", errors.Is(err, ErrManzilBosh))
	fmt.Println("telefon muammosi:", errors.Is(err, ErrTelefonNotogri))

	// Toza so'rov
	toza := OrderRequest{Vazn: 3, Manzil: "Chilonzor 12", Telefon: "+998901234567"}
	fmt.Println("\nToza so'rov xatosi:", toza.Tekshir())
}
```

```
Barcha xatolar:
vazn noto'g'ri: -3.0 kg
manzil bo'sh
telefon raqami noto'g'ri: "998901"

Alohida tekshiruvlar:
vazn muammosi: true
manzil muammosi: true
telefon muammosi: true

Toza so'rov xatosi: <nil>
```

`errors.Join` xatolarni yangi qator bilan ajratib birlashtiradi va `Unwrap() []error` metodini beradi. Barcha `nil` argumentlar tashlab yuboriladi; hech narsa qolmasa — `nil` qaytadi. Bu ayniqsa qulay: shartsiz `return errors.Join(xatolar...)` yozish mumkin.

`fmt.Errorf` ham Go 1.20 dan bir nechta `%w` ni qo'llaydi:

```go
return fmt.Errorf("ikkalasi ham buzildi: %w, %w", err1, err2)
```

### Qachon o'rash, qachon yo'q

Bu ham muhim savol. `%w` xatoni **API'ning bir qismiga aylantiradi**: chaqiruvchi endi ichki xatoga tayanishi mumkin, va siz uni o'zgartira olmaysiz.

**O'rang, agar:**
- Xato turini chaqiruvchi bilishi kerak bo'lsa (`sql.ErrNoRows` → 404)
- Bu sizning modulingiz ichida qolsa

**O'ramang (`%v` ishlating), agar:**
- Ichki implementatsiya tafsilotini yashirmoqchi bo'lsangiz
- Kutubxona chegarasida bo'lsangiz va ichki xatolarni qotirib qo'ymoqchi bo'lmasangiz

```go
// Ichki: to'liq kontekst bilan o'raymiz
func (r *repo) Ol(id string) (*Order, error) {
	// ...
	return nil, fmt.Errorf("orders.Ol(%s): %w", id, err)
}

// Ommaviy API chegarasi: pgx yoki sqlite tafsilotini oshkor qilmaymiz
func (s *Service) Ol(id string) (*Order, error) {
	o, err := s.repo.Ol(id)
	if errors.Is(err, sql.ErrNoRows) {
		return nil, ErrBuyurtmaTopilmadi   // o'z sentinelimiz
	}
	if err != nil {
		s.log.Error("repo xatosi", "err", err)   // to'liq xato logga
		return nil, ErrIchkiXato                  // chaqiruvchiga umumiy
	}
	return o, nil
}
```

> **⚠️ Amaliyotda**
>
> Xatolarni o'rashda takroriy kontekst — keng tarqalgan kasallik:
>
> ```go
> // repo
> return fmt.Errorf("failed to get order: %w", err)
> // service
> return fmt.Errorf("failed to get order: %w", err)
> // handler
> return fmt.Errorf("failed to get order: %w", err)
> ```
>
> Natija logda:
>
> ```
> failed to get order: failed to get order: failed to get order: sql: no rows in result set
> ```
>
> Foydasi nol. Har bir qatlam **o'zi qo'shadigan yangi ma'lumotni** yozishi kerak: qaysi ID, qaysi foydalanuvchi, qaysi operatsiya.
>
> ```
> handler POST /orders (user=CUS-42): service.CreateOrder: repo.InsertOrder(ORD-7781): sql: no rows in result set
> ```
>
> Va yana bir qoida: **xatoni ham log qilib, ham qaytarmang.** Aks holda bitta xato besh marta logga tushadi va logni o'qish mumkin bo'lmay qoladi. Qoida: xatoni **yo** ishlang (log qilib, javob qaytarib), **yo** yuqoriga uzating. Ikkalasini birga emas.

### 📝 O'zingizni sinang

**Test**

1. `%w` va `%v` orasidagi farq nima?
   A) `%w` tezroq
   B) `%w` asl xatoni saqlab, zanjir hosil qiladi
   C) `%v` xatoni o'chiradi
   D) Farqi yo'q

2. `errors.Is` zanjir bo'ylab qanday yuradi?
   A) `Error()` matnini solishtirib
   B) `Unwrap()` metodini chaqirib
   C) Reflection bilan
   D) Yurmaydi, faqat yuzani tekshiradi

3. `errors.Join` barcha argumentlari `nil` bo'lsa nima qaytaradi?
   A) Bo'sh xato
   B) `nil`
   C) Panic
   D) `errors.New("")`

4. Go 1.20 da `fmt.Errorf` ga nima qo'shildi?
   A) `%w` fe'li
   B) Bir nechta `%w` ni qo'llash
   C) `%q` fe'li
   D) Stack trace

5. Xatoni ham log qilib, ham qaytarish nima uchun yomon?
   A) Tezlikni pasaytiradi
   B) Bir xato bir necha marta logga tushadi
   C) Kompilyatsiya xatosi
   D) Xato yo'qoladi

**Amaliy topshiriq**

1. TezYetkaz'da uch qatlamli xato o'rashni amalga oshiring: `repo` → `service` → `handler`. Har bir qatlam **o'ziga xos** kontekst qo'shsin. Yakuniy log xabari qanday ko'rinishini `docs/error-chain.md` da ko'rsating. Keyin `errors.Unwrap` bilan zanjirni ochib chiqadigan yordamchi funksiya yozing.
2. `OrderRequest.Tekshir()` ni to'liq yozing: kamida 6 ta tekshiruv (vazn, manzil, telefon, mijoz ID, do'kon ID, mahsulotlar bo'sh emasligi), `errors.Join` bilan hammasini qaytarsin. Keyin HTTP handler yozing — u barcha validatsiya xatolarini JSON massiv sifatida qaytarsin (`errors.Is` bilan har birini aniqlab).

**Mulohaza savollari**

1. `%w` xatoni API'ning bir qismiga aylantiradi. Bu Go 1 Compatibility Promise nuqtai nazaridan qanday majburiyat yuklaydi? Kutubxona muallifi buni qanday boshqarishi kerak?
2. Go'da stack trace standart xatolarda yo'q (`github.com/pkg/errors` yoki boshqa kutubxonalar qo'shadi). Nima uchun standart kutubxona buni qo'shmagan? Bu to'g'ri qarormi?
3. `errors.Join` bilan yasalgan xato daraxti chuqur bo'lishi mumkin. `errors.Is` uni to'liq aylanadi. Bu qanday tezlik muammosini tug'dirishi mumkin va qachon bu ahamiyatli bo'ladi?

---

## 4.7 `panic` va `recover` — qachon va nima uchun

Go'da istisnolar yo'q, lekin `panic` bor. Farqi: `panic` — bu **kutilmagan, dastur mantig'i buzilgan** holat uchun, oddiy xato uchun emas.

```go
package main

import "fmt"

func main() {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("Tutildi:", r)
		}
	}()

	fmt.Println("Boshlandi")
	panic("hamma narsa buzildi")
	// bu yerga yetib bormaydi
}
```

```
Boshlandi
Tutildi: hamma narsa buzildi
```

`panic` chaqirilganda: joriy funksiya to'xtaydi, uning `defer` lari bajariladi, keyin chaqiruvchi funksiyaga qaytiladi va u yerda ham shu takrorlanadi. `main` gacha yetsa — dastur stack trace bilan yiqiladi.

`recover` faqat `defer` ichida ishlaydi va panic'ni to'xtatib, uning qiymatini qaytaradi.

### Qachon `panic` ishlatish mumkin

**Mumkin:**
- Dastur ishga tushishida, tuzatib bo'lmaydigan konfiguratsiya xatosida (`log.Fatal` ham shu maqsadda)
- `MustXxx` funksiyalarda (`regexp.MustCompile`, `template.Must`) — bu konventsiya: "bu yerda xato bo'lsa, dasturchi xatosi"
- Mantiqan yetib bo'lmaydigan holatda (`default:` bo'limida "bu bo'lishi mumkin emas")

**Mumkin emas:**
- Oddiy ish oqimidagi xatolarda (foydalanuvchi noto'g'ri ma'lumot kiritdi, tarmoq uzildi, fayl topilmadi)
- Kutubxona API'sida — kutubxonangiz hech qachon foydalanuvchi kodiga panic tashlamasin

### Serverda panic'ni ushlash

HTTP serverda bitta so'rovdagi panic butun xizmatni yiqitmasligi kerak:

```go
package main

import (
	"log/slog"
	"net/http"
	"runtime/debug"
)

func RecoverMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			if rec := recover(); rec != nil {
				slog.Error("handler panic qildi",
					"panic", rec,
					"yol", r.URL.Path,
					"metod", r.Method,
					"stack", string(debug.Stack()),
				)
				http.Error(w, `{"error":"ichki xato"}`, http.StatusInternalServerError)
			}
		}()
		next.ServeHTTP(w, r)
	})
}
```

`net/http` ning o'zi ham panic'ni ushlaydi va ulanishni yopadi — lekin u sizga log yozmaydi va chiroyli javob qaytarmaydi. Shuning uchun o'z middleware'ingiz kerak.

> **⚠️ Amaliyotda**
>
> `recover` **faqat o'z goroutine'ida ishlaydi.** Bu Go'dagi eng qimmat tushunmovchiliklardan biri.
>
> ```go
> func handler(w http.ResponseWriter, r *http.Request) {
>     defer func() {
>         if rec := recover(); rec != nil {
>             http.Error(w, "xato", 500)
>         }
>     }()
>
>     go yuborXabar(r.FormValue("telefon"))   // ← BU YERDAGI PANIC USHLANMAYDI
>
>     w.Write([]byte("ok"))
> }
> ```
>
> Agar `yuborXabar` ichida panic bo'lsa, u boshqa goroutine'da sodir bo'ladi va handler'ning `recover` i uni ko'rmaydi. Natija: **butun process yiqiladi.**
>
> Bir loyihada SMS yuborish goroutine'i telefon raqami bo'sh bo'lganda nil pointer'ga tegib panic qilardi. Har bir bo'sh telefonli buyurtma butun serverni qayta ishga tushirardi. Kubernetes uni qayta ko'tarardi, shuning uchun monitoring "hammasi joyida" deb ko'rsatardi — faqat restart soni g'alati yuqori edi.
>
> **Qoida: har bir `go` bilan ishga tushirilgan funksiyaning o'z `recover` i bo'lsin.** Buni yordamchi funksiya bilan qiling:
>
> ```go
> func XavfsizGo(fn func()) {
>     go func() {
>         defer func() {
>             if rec := recover(); rec != nil {
>                 slog.Error("goroutine panic", "panic", rec, "stack", string(debug.Stack()))
>             }
>         }()
>         fn()
>     }()
> }
> ```

### 📝 O'zingizni sinang

**Test**

1. `recover` qayerda ishlaydi?
   A) Har qanday joyda
   B) Faqat `defer` qilingan funksiya ichida
   C) Faqat `main` da
   D) Faqat `panic` dan keyin

2. Panic bir goroutine'da bo'lsa, boshqa goroutine'dagi `recover` uni ushlaydimi?
   A) Ha
   B) Yo'q
   C) Faqat `sync.WaitGroup` bilan bog'langan bo'lsa
   D) Faqat kanal orqali

3. `regexp.MustCompile` nima uchun panic qiladi?
   A) Bu bug
   B) Konventsiya: noto'g'ri regexp — dasturchi xatosi, ishga tushishda topilishi kerak
   C) Xato qaytarish qimmat
   D) Kompilyator talab qiladi

4. Kutubxona API'si panic tashlashi kerakmi?
   A) Ha, tezroq
   B) Yo'q, `error` qaytarish kerak
   C) Faqat kritik xatolarda
   D) Ahamiyatsiz

5. `panic` bo'lganda `defer` lar bajariladimi?
   A) Yo'q
   B) Ha, stack bo'ylab yuqoriga chiqib borib
   C) Faqat `main` dagilar
   D) Faqat `recover` bo'lsa

**Amaliy topshiriq**

1. TezYetkaz'ga `RecoverMiddleware` qo'shing: u panic'ni ushlab, `slog` bilan stack trace yozsin va mijozga JSON xato qaytarsin. Ataylab panic qiladigan endpoint (`GET /panic`) qo'shib, serverning yiqilmasligini tekshiring.
2. `XavfsizGo` yordamchisini yozing va uni TezYetkaz'dagi barcha fon vazifalarida (SMS yuborish, hisobot yozish) ishlating. Ataylab panic qiladigan fon vazifasini ishga tushirib, dastur ishlashda davom etishini isbotlang.

**Mulohaza savollari**

1. `recover` goroutine chegarasidan o'tmaydi. Bu dizayn qarori qanday asosga ega? Muqobil (panic'ni ota-goroutine'ga uzatish) qanday muammoga olib kelardi?
2. `net/http` panic'ni ushlaydi va serverni tirik saqlaydi. Bu to'g'ri qarormi, yoki "fail fast" tamoyiliga zidmi?
3. `MustXxx` konventsiyasi qachon oqlanadi? Sizning loyihangizda qaysi funksiyalar `Must` variantiga ega bo'lishi mumkin?

---

## Xulosa

- **Method** — qabul qilgichi bo'lgan funksiya. Har qanday nomlangan tipga (faqat struct emas) biriktiriladi. Bir tipda qiymat va pointer qabul qilgichlarni aralashtirmang.
- **Interfeys implicit qanoatlantiriladi**: `implements` yozish kerak emas, metodlari mos bo'lsa yetarli. Va interfeysni **iste'molchi** e'lon qiladi — bu Go'ning eng kuchli dizayn tamoyillaridan biri.
- Kichik interfeyslar kuchli abstraksiya beradi. `io.Writer` bitta metodga ega va shu tufayli fayl, socket, bufer, HTTP javob — hammasi unga to'g'ri keladi.
- **Interfeys — 16 baytlik ikki so'zli struct** (tip + ma'lumot). U `nil` bo'ladi faqat ikkala maydon ham `nil` bo'lganda. Shuning uchun konkret tipdagi `nil` pointer'ni `error` ga aylantirsangiz, `err != nil` rost bo'ladi — "typed nil" tuzog'i.
- **Hech qachon konkret xato tipini qaytarmang** — doim `error` interfeysini qaytaring, va `nil, nil` yozmang.
- Xato — oddiy qiymat. `errors.New`, `fmt.Errorf`, yoki o'z tipingiz. Sentinel xatolar `Err` prefiksi bilan nomlanadi.
- **Go 1.13 dagi `%w`** xatoni o'rab, zanjir hosil qiladi. `errors.Is` sentinel'ni zanjir bo'ylab qidiradi, `errors.As` esa konkret tipni ajratib oladi.
- **Go 1.20 dagi `errors.Join`** bir nechta mustaqil xatoni birlashtiradi — validatsiya uchun ideal. `fmt.Errorf` ham bir nechta `%w` ni qo'llaydi.
- Har bir qatlam **o'ziga xos** kontekst qo'shsin, takrorlanmasin. Xatoni **yo** ishlang, **yo** yuqoriga uzating — ikkalasini emas.
- `panic` faqat tuzatib bo'lmaydigan, dasturchi xatosi bo'lgan holatlar uchun. `recover` faqat o'z goroutine'ida ishlaydi — har bir `go` chaqiruvida o'z himoyasi bo'lsin.

---

## 🏁 Modul yakuniy sinovi

**Test**

1. `type Tiyin int64` uchun `func (t Tiyin) String() string` yozilsa, `fmt.Println(Tiyin(100))` nima chiqaradi?
   A) `100`
   B) `String()` metodining natijasini
   C) `Tiyin(100)`
   D) Manzilni

2. Tip interfeysni qanoatlantirishini kompilyatsiya paytida qanday tekshirasiz?
   A) `implements Notifier`
   B) `var _ Notifier = (*T)(nil)`
   C) `go vet`
   D) Runtime'da type assertion bilan

3. `var e *MyErr = nil; var err error = e` dan keyin `err == nil` nima?
   A) `true`
   B) `false`
   C) Panic
   D) Kompilyatsiya xatosi

4. `errors.As(err, &target)` mos keluvchi xatoni topsa nima qiladi?
   A) `true` qaytaradi va `target` ni to'ldiradi
   B) Faqat `true` qaytaradi
   C) Xatoni o'chiradi
   D) Panic qiladi

5. `fmt.Errorf("x: %v", err)` va `fmt.Errorf("x: %w", err)` farqi nima?
   A) Formatlash
   B) `%w` asl xatoni saqlaydi, `errors.Is/As` uni topa oladi
   C) `%v` tezroq
   D) Farqi yo'q

6. `errors.Join(nil, nil, nil)` nima qaytaradi?
   A) Bo'sh xato
   B) `nil`
   C) 3 ta xato
   D) Panic

7. `switch v := x.(type)` da `case int, string:` bo'lsa, `v` ning tipi nima?
   A) `int`
   B) `string`
   C) `any`
   D) Ikkalasi

8. `recover()` `defer` dan tashqarida chaqirilsa nima qaytaradi?
   A) Panic qiymatini
   B) `nil`
   C) Panic qiladi
   D) Kompilyatsiya xatosi

9. `go doSomething()` ichidagi panic ota-funksiyaning `recover` i bilan ushlanadimi?
   A) Ha
   B) Yo'q — process yiqiladi
   C) Faqat `WaitGroup` bo'lsa
   D) Faqat kanal orqali

10. Interfeys orqali metod chaqirishning qo'shimcha narxi nimadan iborat?
    A) Reflection
    B) `itab` orqali bilvosita sakrash va inline qilib bo'lmaslik
    C) Xotira nusxalash
    D) GC yuklamasi

**Mini-loyiha**

TezYetkaz uchun **to'lov va xabarnoma qatlamini** to'liq yozing. Fayllar: `payment.go`, `notify.go`, `errors.go`.

1. **Xatolar (`errors.go`):**
   - Sentinel'lar: `ErrBuyurtmaTopilmadi`, `ErrKuryerBand`, `ErrDokonYopiq`, `ErrTolovRad`, `ErrNoqonuniyStatus`, `ErrTashqiXizmat`
   - Boy tiplar: `ValidationError{Maydon, Qiymat, Sabab}`, `StatusOtishError{Joriy, Sorаlgan, Ruxsat []OrderStatus}`, `TolovXatosi{Gateway, KodRaqam, Xabar, QaytaUrinishMumkin bool}`
   - `XatoHTTPKodi(err error) int` — `errors.Is`/`errors.As` bilan HTTP kodga moslashtirsin

2. **To'lov (`payment.go`):**
   - `PaymentGateway` interfeysi: `Tolov(ctx, orderID string, summa Tiyin) (txID string, err error)`, `Qaytar(ctx, txID string) error`, `Nomi() string`
   - Uchta amalga oshirish: `PaymeGateway`, `ClickGateway`, `NaqdGateway`
   - `NaqdGateway.Qaytar` `ErrTolovRad` ni o'ragan xato qaytarsin
   - `PaymentRouter` — bir nechta gateway'ni saqlaydi, birinchisi ishlamasa keyingisiga o'tadi, barcha urinishlar xatosini `errors.Join` bilan qaytaradi

3. **Xabarnoma (`notify.go`):**
   - `Notifier` interfeysi va `SMSNotifier`, `TelegramNotifier`, `EmailNotifier`
   - Ixtiyoriy `BatchNotifier` interfeysi — `MultiNotifier` type assertion bilan uni aniqlab, mavjud bo'lsa ishlatsin
   - Barcha yuborishlar `XavfsizGo` orqali fonda ketsin, panic ushlansin

4. **Talablar:**
   - Hech bir funksiya konkret xato tipini qaytarmasin — faqat `error`
   - Hech bir joyda `nil, nil` qaytarilmasin
   - Har bir qatlam o'ziga xos kontekst qo'shsin, takrorlanmasin
   - `var _ Interface = (*Tip)(nil)` tekshiruvlari barcha amalga oshirishlar uchun bo'lsin

5. **Namoyish (`main.go`):** kamida oltita ssenariyni ishga tushiring — muvaffaqiyatli to'lov, birinchi gateway ishlamasligi, barcha gateway'lar ishlamasligi, naqd to'lovni qaytarishga urinish, validatsiya xatolari to'plami, va fon goroutine'idagi panic. Har birining chiqishini `docs/payment-scenarios.md` da yozib qo'ying.

`go vet ./...` toza o'tishi shart.
