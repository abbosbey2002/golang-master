# Modul 10 — Go versiyalari xronikasi va keyingi qadam

2023-yilda bir jamoa yangi loyihani boshladi. Ular tajribali dasturchilar edi, lekin Go bilan oxirgi marta 2019-yilda ishlashgan. Kodni o'sha paytdagi bilimlari bilan yozdilar.

Natijada loyihada shular bor edi: `gorilla/mux` router, har bir tsiklda `i := i` qatori, `interface{}` bilan yozilgan o'nlab yordamchi funksiyalar, `github.com/pkg/errors` bilan xato o'rash, `logrus` logger, va `sort.Slice` bilan qo'lda yozilgan taqqoslash funksiyalari.

Kod ishlardi. Lekin uning har bir qismini standart kutubxona allaqachon, ancha yaxshiroq qilib bajarardi. Ular to'rt tashqi bog'liqlikni va taxminan 900 qator ortiqcha kodni bekorga olib yurishardi.

**Go tez o'zgarmaydi, lekin u to'xtamaydi.** Har olti oyda yangi versiya chiqadi va har biri bir necha qatoringizni ortiqcha qiladi. Bu modul shu yo'lni boshdan oxirigacha bosib o'tadi — nafaqat "nima qo'shildi", balki **nima uchun qo'shildi va u sizga nima beradi**.

Modulning oxirida esa keyingi qadam haqida: Go'dan keyin qayerga borish kerak.

---

## 10.1 Go'ning evolyutsiya falsafasi

Har qanday tilning eng qiyin savoli: **qanday qilib rivojlanish, lekin eski kodni buzmaslik?**

Python 2 dan Python 3 ga o'tish 12 yil davom etdi va ekotizimni ikkiga bo'ldi. Java 8 dan 9 ga o'tish (modullar tufayli) ko'p loyihalarni yillar davomida eski versiyada qoldirdi. Node.js har major relizda nimadir buzadi.

Go boshqa yo'l tanladi va u ishladi.

### Go 1 Compatibility Promise

2012-yilning 28-martida, 1.0 relizi bilan birga, rasmiy va'da e'lon qilindi:

> *Go 1 spetsifikatsiyasiga mos yozilgan dasturlar Go 1.x ning butun umri davomida to'g'ri kompilyatsiya bo'lishi va ishlashi davom etadi.*

14 yil o'tdi. Va'da buzilmadi. 2012-yilda yozilgan Go dasturi bugungi kompilyator bilan quriladi.

Bu shunchaki xushmuomalalik emas — bu **strategik afzallik**. Go'da bog'liqlikni yangilash odatda hech narsani buzmaydi. Go'da versiya yangilash odatda `go.mod` dagi bitta raqamni o'zgartirish. Boshqa ekotizimlarga sarflanadigan "migratsiya" byudjeti Go'da mahsulot ishlab chiqishga ketadi.

### Lekin til qanday rivojlanadi?

Uch mexanizm bor.

**1. Faqat qo'shish, olib tashlamaslik.** Yangi paket (`slices`, `maps`, `log/slog`), yangi funksiya (`min`, `max`, `clear`), yangi sintaksis (generics, iteratorlar) — bularning hech biri eski kodni buzmaydi. `encoding/json` hech qachon o'chirilmaydi, `encoding/json/v2` **yonida** paydo bo'ladi.

**2. `go.mod` dagi til versiyasi.** Bu eng aqlli mexanizm. `go.mod` dagi `go 1.22` qatori **kompilyator qaysi til semantikasini ishlatishini** belgilaydi.

```
// go.mod
go 1.21    -> sikl o'zgaruvchisi eski semantika (butun sikl uchun bitta)
go 1.22    -> sikl o'zgaruvchisi yangi semantika (har iteratsiya uchun yangi)
```

Bitta kompilyator, ikki xil xatti-harakat, faylga qarab. Bu Go 1.22 dagi sikl o'zgaruvchisi o'zgarishini mumkin qildi: eski loyihalar tegilmadi, yangilari to'g'ri ishlaydi.

Bundan tashqari yangi til imkoniyatlarini ishlatish uchun `go.mod` da mos versiya bo'lishi kerak. `go 1.20` yozilgan modulda `min()` funksiyasi ishlamaydi, garchi kompilyator 1.25 bo'lsa ham.

**3. `GOEXPERIMENT` — xavfsiz sinov maydoni.** Katta o'zgarishlar avval eksperiment sifatida chiqadi:

```bash
GOEXPERIMENT=rangefunc go build ./...    # 1.22 da, 1.23 da standart bo'ldi
GOEXPERIMENT=synctest go test ./...      # 1.24 da, 1.25 da standart bo'ldi
GOEXPERIMENT=greenteagc go build ./...   # 1.25 da eksperiment
GOEXPERIMENT=jsonv2 go build ./...       # 1.25 da eksperiment
```

Bu jamoa fikr-mulohazasini yig'ish va API'ni pishitish imkonini beradi. `synctest` misolida API 1.24 dan 1.25 ga o'tishda o'zgardi (`synctest.Run` → `synctest.Test`) — agar u darhol barqaror bo'lganda, bu tuzatishni qilib bo'lmasdi.

> **🔧 Kapot ostida**
>
> `go.mod` dagi bitta qator qanday qilib kompilyatorning xatti-harakatini o'zgartiradi?
>
> `go` vositasi paketni kompilyatorga uzatayotganda unga `-lang=go1.22` bayrog'ini beradi. Bu qiymat modulning `go.mod` faylidan olinadi (yoki fayl darajasida `//go:build go1.22` bilan bekor qilinishi mumkin).
>
> Kompilyator ichida bu **har bir sintaksis daraxti tuguni uchun** tekshiriladi. Masalan, generics ishlatilgan joyda kompilyator "bu imkoniyat 1.18 dan mavjud, `-lang` esa 1.17 — xato" deb qaraydi:
>
> ```
> ./main.go:8:10: type parameter requires go1.18 or later (-lang was set to go1.17)
> ```
>
> Sikl o'zgaruvchisi holati boshqacharoq va ancha nozikroq: bu yerda **sintaksis o'zgarmadi, semantika o'zgardi**. Kompilyator `for` siklini kod generatsiyasiga tayyorlayotganda `-lang` qiymatiga qaraydi va ikkita turli kod yasaydi — 1.21 da o'zgaruvchi sikl kadrida bir marta ajratiladi, 1.22 da esa har iteratsiyada yangisi.
>
> Muhim tafsilot: **`-lang` har bir paket uchun alohida hisoblanadi.** Ya'ni sizning `go 1.25` yozilgan loyihangiz `go 1.19` yozilgan kutubxonani ishlatsa, o'sha kutubxona **eski semantika bilan** kompilyatsiya qilinadi. Ikkalasi bitta binarda tinch yashaydi.
>
> Aynan shu mexanizm Go 1.22 dagi kompatibillikni buzuvchi o'zgarishni xavfsiz qildi: yangilanmagan bog'liqliklaringiz eskicha ishlashda davom etdi, sizning kodingiz esa to'g'ri semantikaga o'tdi. Boshqa tillarda bunday narsa yo'q — u yerda til versiyasi butun dastur uchun global bo'ladi.

### Reliz jadvali

Go 1.6 dan beri (2016) qat'iy jadval: **fevral va avgust**, yiliga ikkita reliz.

Har bir versiya ikki reliz davomida qo'llab-quvvatlanadi — ya'ni xavfsizlik yamoqlari oxirgi ikki versiyaga chiqadi. Bugungi `1.N` bo'lsa, `1.N` va `1.N-1` qo'llab-quvvatlanadi.

**Amaliy maslahat: har doim oxirgi ikki versiyadan birida turing.** Yangilash odatda `go.mod` da bitta qatorni o'zgartirish va `go test ./...` ishga tushirish. O'n daqiqalik ish, evaziga xavfsizlik yamoqlari, tezlik yaxshilanishi va yangi imkoniyatlar.

### 📝 O'zingizni sinang

**Test**

1. Go 1 Compatibility Promise qachon e'lon qilingan?
   A) 2009
   B) 2012
   C) 2015
   D) 2018

2. `go.mod` dagi `go 1.22` qatori nimani belgilaydi?
   A) Minimal kompilyator versiyasini
   B) Kompilyator qaysi til semantikasini ishlatishini
   C) Bog'liqliklar versiyasini
   D) Faqat hujjatlashtirish

3. `GOEXPERIMENT` nima uchun kerak?
   A) Xatolarni topish
   B) Katta o'zgarishlarni barqarorlashtirishdan oldin sinash
   C) Tezlikni oshirish
   D) Debug qilish

4. Go relizlari qachon chiqadi?
   A) Har oy
   B) Fevral va avgust — yiliga ikkita
   C) Yiliga bir marta
   D) Tayyor bo'lganda

5. Nechta versiya qo'llab-quvvatlanadi?
   A) Faqat oxirgisi
   B) Oxirgi ikkitasi
   C) Oxirgi beshtasi
   D) Hammasi

**Amaliy topshiriq**

1. TezYetkaz'ning `go.mod` dagi `go` qatorini 1.21 ga tushiring va loyihani qurishga urining. Qaysi imkoniyatlar ishlamay qoladi? Xatolarni `docs/language-version.md` da yozing, keyin qaytaring.
2. `GOEXPERIMENT=greenteagc` va `GOEXPERIMENT=jsonv2` bilan loyihani qurib, benchmark natijalarini oddiy qurish bilan solishtiring.

**Mulohaza savollari**

1. Compatibility Promise Go'ga qanday cheklovlar yuklaydi? Qaysi yaxshilanishlar shu tufayli qilinmagan deb o'ylaysiz?
2. `go.mod` dagi til versiyasi mexanizmi juda kuchli — u semantik o'zgarishlarni mumkin qiladi. Nima uchun boshqa tillar bunday narsani qilmagan?
3. Yiliga ikkita reliz — tez emas, sekin ham emas. Bu tempning afzalligi nimada?

---

## 10.2 Poydevor davri: Go 1.0 – 1.10 (2012–2018)

Bu davrda til deyarli o'zgarmadi — barcha ish **runtime, kompilyator va toolchain** ustida bo'ldi.

| Versiya | Sana | Asosiy yangilik | Nima uchun muhim |
|---|---|---|---|
| **1.0** | 2012 mart | Compatibility Promise, `go` vositasi | Barqarorlik va'dasi berildi |
| **1.1** | 2013 may | Metod qiymatlari, 64-bit `int` | Til va platforma kengaydi |
| **1.2** | 2013 dek | Three-index slicing (`s[a:b:c]`) | Slice `cap` ini cheklash imkoni (Modul 3) |
| **1.3** | 2014 iyun | Aniq (precise) GC, o'suvchi stack modeli | Xotira boshqaruvi ancha ishonchli bo'ldi |
| **1.4** | 2014 dek | Goroutine stack 8 KB → **2 KB** | Million goroutine ochish real bo'ldi |
| **1.5** | 2015 avg | **C kodi butunlay olib tashlandi**, concurrent GC, `GOMAXPROCS` = `NumCPU` | Eng katta ichki qayta yozish |
| **1.6** | 2016 fev | HTTP/2 avtomatik, `vendor/` standart | Zamonaviy tarmoq va bog'liqlik |
| **1.7** | 2016 avg | **`context` standart kutubxonada**, SSA kompilyator | Bekor qilish standartlashdi (Modul 8) |
| **1.8** | 2017 fev | GC pauzalari **1 ms dan kam**, `sort.Slice`, HTTP graceful shutdown | Production'ga jiddiy qadam |
| **1.9** | 2017 avg | Tip taxalluslari (`type A = B`), `sync.Map`, `math/bits` | Katta refaktoring mumkin bo'ldi |
| **1.10** | 2018 fev | **Build va test keshi** | `go build` bir zumda tugadigan bo'ldi |

### Bu davrning eng muhim uchtasi

**Go 1.5 — o'zini o'zi kompilyatsiya qilish.** 1.4 gacha Go kompilyatori C tilida yozilgan edi. 1.5 da u to'liq Go'ga ko'chirildi (avtomatik tarjima va keyin qo'lda tozalash orqali). Bu shunchaki ichki tafsilot emas: endi Go jamoasi kompilyatorni Go'ning o'z vositalari bilan tahlil qila oladi, va Go dasturchilari kompilyatorga hissa qo'sha oladi.

Xuddi shu relizda **concurrent GC** paydo bo'ldi va pauzalar o'nlab millisekunddan bir necha millisekundga tushdi. Bundan tashqari `GOMAXPROCS` standart holda yadrolar soniga tenglashtirildi — undan oldin u **1** edi, ya'ni Go dasturlari standart holda bitta yadroda ishlardi va ko'pchilik buni bilmasdi.

**Go 1.7 — `context`.** Bu paket avval `golang.org/x/net/context` da edi va Google ichida keng ishlatilardi. Standart kutubxonaga kirishi bilan u butun ekotizimning umumiy tiliga aylandi: `database/sql`, `net/http`, va deyarli har bir kutubxona `Context` qabul qila boshladi. Bugun Go'da timeout va bekor qilish haqida boshqa gapirish mumkin emas.

**Go 1.10 — build keshi.** Bu foydalanuvchi ko'radigan eng sezilarli yaxshilanishlardan biri edi. Ungacha har `go build` hamma narsani qaytadan qurardi. Keshdan keyin ikkinchi qurish bir zumda tugaydigan bo'ldi va `go test` o'zgarmagan paketlar uchun `(cached)` yozadigan bo'ldi.

### 📝 O'zingizni sinang

**Test**

1. Goroutine stack o'lchami qaysi versiyada 2 KB ga tushdi?
   A) 1.2
   B) 1.4
   C) 1.5
   D) 1.7

2. Go 1.5 gacha `GOMAXPROCS` standart qiymati qancha edi?
   A) 1
   B) 2
   C) Yadrolar soni
   D) 4

3. `context` paketi qaysi versiyada standart kutubxonaga kirdi?
   A) 1.5
   B) 1.7
   C) 1.9
   D) 1.11

4. Go 1.5 dagi eng katta ichki o'zgarish nima edi?
   A) Generics
   B) Kompilyator C dan Go'ga ko'chirildi
   C) Modullar
   D) HTTP/2

5. Three-index slicing (`s[a:b:c]`) qaysi versiyada qo'shildi?
   A) 1.0
   B) 1.2
   C) 1.5
   D) 1.9

**Amaliy topshiriq**

1. `runtime.GOMAXPROCS(1)` qo'yib TezYetkaz'ning yuk testini o'tkazing va standart sozlama bilan solishtiring. Go 1.5 gacha barcha Go dasturlari shunday ishlagan — bu qanday farq berardi?
2. Build keshini o'chirib (`go clean -cache`) va yoqilgan holda loyihani qurish vaqtini o'lchang. `go build -a` (keshni chetlab o'tish) bilan ham sinab ko'ring. Natijalarni `docs/build-cache.md` da yozing.

**Mulohaza savollari**

1. Go 1.0 dan 1.10 gacha til deyarli o'zgarmadi, faqat runtime va vositalar yaxshilandi. Bu qanday strategiya va u nimaga olib keldi?
2. `GOMAXPROCS` standart holda 1 bo'lishi olti yil davom etdi. Bu qancha yashirin tezlik yo'qotilishiga sabab bo'lgan bo'lishi mumkin?
3. Kompilyatorni Go'ga ko'chirish katta va xavfli ish edi. Uning qanday uzoq muddatli foydalari bo'ldi?

---

## 10.3 Modullar va xatolar davri: Go 1.11 – 1.17 (2018–2021)

Bu davrda ikkita katta muammo hal qilindi: **bog'liqliklar** va **xato ishlash**.

| Versiya | Sana | Asosiy yangilik | Nima uchun muhim |
|---|---|---|---|
| **1.11** | 2018 avg | **Modullar** (eksperimental), WebAssembly | `GOPATH` do'zaxining oxiri |
| **1.12** | 2019 fev | Modullar yaxshilandi, `go vet` kuchaydi | Migratsiya davom etdi |
| **1.13** | 2019 sen | **Xato o'rash (`%w`, `errors.Is/As`)**, `GOPROXY` standart, raqam literallari (`0b`, `0o`, `1_000_000`) | Xato ishlash zamonaviylashdi |
| **1.14** | 2020 fev | **Asinxron preemption**, tezroq `defer` (open-coded), modullar production'ga tayyor | Scheduler va `defer` tubdan yaxshilandi |
| **1.15** | 2020 avg | Kichik obyekt allokatsiyasi, linker yaxshilandi | Tezlik va binar hajmi |
| **1.16** | 2021 fev | **`//go:embed`**, `io/fs`, `GO111MODULE=on` standart | Bitta binarda hamma narsa |
| **1.17** | 2021 avg | **Registr asosidagi chaqiruv konventsiyasi**, `//go:build`, `unsafe.Slice`, modul grafigi kesish | ~5% tezlik, hech narsa yozmasdan |

### Go 1.11 — modullar

`GOPATH` davri qanday edi? Barcha loyihalaringiz `$GOPATH/src/github.com/username/project` yo'lida turishi **shart** edi. Boshqa joyda kod yozsangiz, importlar ishlamasdi. Bir loyihaning ikki versiyasi ustida bir vaqtda ishlash — imkonsiz. Bog'liqlik versiyasini qotirish — `dep`, `glide`, `govendor` kabi uchinchi tomon vositalari orqali, har biri o'zicha.

Modullar buni tugatdi. Loyiha istalgan joyda tura oladi, `go.mod` versiyalarni qotiradi, `go.sum` yaxlitlikni himoyalaydi.

Migratsiya og'riqli bo'ldi — 1.11 dan 1.16 gacha besh reliz davom etdi. Lekin natija: bugun Go'da bog'liqlik boshqaruvi haqida deyarli o'ylamaysiz.

### Go 1.13 — xato o'rash

Ungacha kontekst qo'shish xatoni **yo'q qilardi**:

```go
// Go 1.13 gacha
return fmt.Errorf("buyurtma saqlanmadi: %v", err)   // asl xato yo'qoldi
```

Chaqiruvchi endi `err == sql.ErrNoRows` deb tekshira olmasdi. Yechim — `github.com/pkg/errors` kutubxonasi, uni deyarli har bir loyiha ishlatardi.

`%w` fe'li va `errors.Is`/`errors.As`/`errors.Unwrap` bularning barchasini standart qildi (Modul 4). Bugun `pkg/errors` kerak emas.

Xuddi shu relizda `GOPROXY` standart holda `proxy.golang.org` ga o'rnatildi — bu bog'liqlik yuklab olishni tezlashtirdi va modullarni abadiy saqlab qolish kafolatini berdi.

Va kichik, lekin yoqimli narsa: raqam literallari.

```go
const million = 1_000_000        // o'qishga oson
const mask = 0b1010_1010         // ikkilik
const perm = 0o755               // sakkizlik (eski 0755 ham ishlaydi)
const hex = 0xFF_FF_FF
```

### Go 1.14 — asinxron preemption va tez `defer`

Ikkita jiddiy yaxshilanish bir relizda.

**Asinxron preemption** (Modul 6): 1.13 gacha funksiya chaqirmaydigan cheksiz sikl butun dasturni qotirib qo'yardi, chunki GC barcha goroutine'lar to'xtashini kutardi. 1.14 dan runtime signal orqali istalgan goroutine'ni istalgan nuqtada to'xtata oladi.

**Open-coded defers** (Modul 2): `defer` narxi ~35 nanosekunddan ~1 nanosekundga tushdi. Bu "defer sekin, tsiklda ishlatmang" degan maslahatni eskirtdi.

### Go 1.16 — `//go:embed`

```go
//go:embed migrations/*.sql templates/*.html static
var assets embed.FS
```

Bu paydo bo'lgunicha statik fayllarni binarga qo'shish uchun `go-bindata` yoki `packr` kabi vositalar ishlatilardi — ular kod generatsiya qilardi va build jarayoniga qo'shimcha bosqich qo'shardi.

`embed` bilan bu tilning bir qismiga aylandi. Natija: **butun xizmat bitta faylda** — migratsiyalar, shablonlar, statik fayllar, konfiguratsiya namunalari. Deploy = bitta faylni ko'chirish.

### Go 1.17 — bepul 5%

Registr asosidagi chaqiruv konventsiyasi (amd64 uchun; keyingi relizlarda arm64 va boshqalarga tarqaldi) funksiya argumentlarini stack orqali emas, **protsessor registrlari orqali** uzatadigan qildi.

Natija: barcha Go dasturlari ~5% tezlashdi. Siz hech narsa yozmadingiz. Faqat versiyani yangiladingiz.

Bu Go'ning ichki qismini erkin qayta yozish falsafasining natijasi: API o'zgarmagani uchun, ichkarida hamma narsani optimallashtirish mumkin.

### 📝 O'zingizni sinang

**Test**

1. Modullar qaysi versiyada paydo bo'ldi?
   A) 1.9
   B) 1.11
   C) 1.13
   D) 1.16

2. `%w` fe'li qaysi versiyada qo'shildi?
   A) 1.11
   B) 1.13
   C) 1.16
   D) 1.20

3. `//go:embed` gacha statik fayllarni binarga qanday qo'shishardi?
   A) Qo'shib bo'lmasdi
   B) `go-bindata` kabi kod generatorlari bilan
   C) `vendor/` orqali
   D) Docker orqali

4. Go 1.14 dagi asinxron preemption qaysi muammoni yechdi?
   A) Xotira sizishi
   B) Funksiya chaqirmaydigan cheksiz siklning dasturni qotirishi
   C) Deadlock
   D) Race condition

5. Go 1.17 dagi registr konventsiyasi nima berdi?
   A) Yangi sintaksis
   B) Kod o'zgarishisiz ~5% tezlik
   C) Kichikroq binar
   D) Tezroq kompilyatsiya

**Amaliy topshiriq**

1. TezYetkaz'da `github.com/pkg/errors` uslubidagi (`errors.Wrap`) xato o'rashni yozing, keyin uni standart `%w` ga ko'chiring. Ikkala variantning imkoniyatlarini solishtiring: stack trace, `Is`/`As`, o'rash chuqurligi.
2. `//go:embed` bilan barcha migratsiyalar, OpenAPI spetsifikatsiyasi va HTML shablonlarini binarga qo'shing. Binar hajmining o'zgarishini o'lchang va `docs/embed.md` da yozing.

**Mulohaza savollari**

1. Modullarga o'tish besh reliz davom etdi va ko'p og'riq keltirdi. Bunday katta o'zgarishni qanday qilib yumshoqroq qilish mumkin edi?
2. `%w` qo'shilgach `pkg/errors` keraksiz bo'ldi, lekin u stack trace beradi — bu standart kutubxonada yo'q. Nima uchun Go stack trace qo'shmagan?
3. Go 1.17 dagi 5% tezlik — bu "bepul". Bunday yaxshilanishlar Go'ning qaysi dizayn qarorlari tufayli mumkin?

---

## 10.4 Generics davri: Go 1.18 – 1.21 (2022–2023)

Bu davr — Go tarixidagi eng katta til o'zgarishi.

| Versiya | Sana | Asosiy yangilik | Nima uchun muhim |
|---|---|---|---|
| **1.18** | 2022 mart | **Generics**, **fuzzing**, workspaces (`go.work`), `any` | O'n yillik kutish tugadi |
| **1.19** | 2022 avg | **`GOMEMLIMIT`**, tipli atomiklar (`atomic.Int64`), doc kommentlar formatlash | Konteynerlarda xotira nazorati |
| **1.20** | 2023 fev | **`errors.Join`**, PGO (preview), slice→massiv konversiyasi, `comparable` yumshatildi | Ko'p xatoni birlashtirish |
| **1.21** | 2023 avg | **`slices`, `maps`, `cmp`**, **`min`/`max`/`clear`**, **`log/slog`**, PGO barqaror, `toolchain` direktivasi, `sync.OnceValue` | Standart kutubxona sakrash qildi |

### Go 1.18 — generics

Generics haqida munozara 2010-yildan boshlangan. Bir necha taklif rad etildi (ular til murakkabligini haddan oshirardi). Yakuniy dizayn — **type parameters with constraints** — 2020-yilda qabul qilindi va 2022-yilda amalga oshirildi.

Nima uchun bunchalik uzoq? Go jamoasi uchta talabni bir vaqtda qondirishi kerak edi:

1. Til sodda qolsin (C++ template'lari yo'liga kirmasin)
2. Kompilyatsiya tez qolsin (monomorfizatsiya buni buzardi)
3. Kompatibillik saqlansin

Natija — GC shape stenciling (Modul 5): murosaviy, lekin uch talabni ham qondiradigan yechim.

Xuddi shu relizda **fuzzing** standart kutubxonaga kirdi (Modul 9) — bu ham kam e'tibor beriladigan, lekin juda qimmatli qo'shimcha.

### Go 1.19 — `GOMEMLIMIT`

Konteyner davrida Go'ning eng katta og'riq nuqtasi hal qilindi. `GOGC` nisbiy edi va konteyner limitini bilmasdi. Jamoalar "ballast" hiylasini ishlatardi — bir gigabaytlik foydasiz slice ajratib, GC'ni aldash.

`GOMEMLIMIT` (Modul 7) buni tugatdi. Endi GC xotira limitiga qaraydi va unga yaqinlashganda tez-tez ishlaydi.

Bu relizda **tipli atomiklar** ham paydo bo'ldi:

```go
// Eski uslub — xato qilish oson
var hisob int64
atomic.AddInt64(&hisob, 1)
fmt.Println(hisob)              // ATOMIK EMAS o'qish — race!

// Yangi uslub — xato qilib bo'lmaydi
var hisob atomic.Int64
hisob.Add(1)
fmt.Println(hisob.Load())
```

### Go 1.20 — `errors.Join`

Xato o'rash zanjiri chiziqli edi: bitta xato bitta xatoni o'rardi. `errors.Join` **daraxt** hosil qilish imkonini berdi — bir nechta mustaqil xatoni birlashtirish (Modul 4). Validatsiya uchun ideal.

Bundan tashqari `fmt.Errorf` bir nechta `%w` ni qo'llaydigan bo'ldi.

**PGO** (Modul 7) bu relizda preview sifatida chiqdi — profil asosida optimallashtirish.

### Go 1.21 — standart kutubxonaning eng katta relizi

Bu reliz kundalik Go kodini eng ko'p o'zgartirdi.

**`slices`, `maps`, `cmp`** — generics qo'shilgandan keyin tabiiy natija. Ungacha har bir loyihada `Contains`, `Index`, `Reverse`, `Keys`, `Values` ning o'z versiyasi yozilardi. Endi kerak emas.

**`min`, `max`, `clear`** — tilning o'rnatilgan funksiyalari. Kichik, lekin har kuni ishlatiladi.

**`log/slog`** — strukturalangan logging (Modul 8). Ungacha `zap`, `zerolog`, `logrus` orasida tanlash kerak edi, va kutubxonalar bir-biriga mos kelmasdi. Endi standart bor.

**`toolchain` direktivasi** — `go.mod` da kerakli Go versiyasini belgilash va uni avtomatik yuklab olish (Modul 1).

**`sync.OnceValue`, `sync.OnceValues`, `sync.OnceFunc`** — `sync.Once` bilan ishlashning ancha toza shakli.

**PGO barqarorlashdi** — `default.pgo` fayli avtomatik topiladi.

### 📝 O'zingizni sinang

**Test**

1. Generics qaysi dizayn yondashuvi bilan amalga oshirildi?
   A) To'liq monomorfizatsiya
   B) Boxing
   C) GC shape stenciling
   D) Runtime reflection

2. `GOMEMLIMIT` gacha jamoalar qanday hiylani ishlatardi?
   A) `GOGC=off`
   B) "Ballast" — katta foydasiz slice ajratish
   C) `runtime.GC()` qo'lda chaqirish
   D) Xotirani cheklamaslik

3. `errors.Join` nima qiladi?
   A) Xatolarni matn sifatida birlashtiradi
   B) Bir nechta mustaqil xatoni bitta xatoga birlashtiradi, `Is`/`As` daraxt bo'ylab ishlaydi
   C) Xatolarni o'chiradi
   D) Xatolarni saralaydi

4. Go 1.21 da qaysi paketlar standart kutubxonaga kirdi?
   A) `context`, `embed`
   B) `slices`, `maps`, `cmp`, `log/slog`
   C) `iter`, `unique`
   D) `sync`, `atomic`

5. `min`, `max`, `clear` nima?
   A) `math` paketi funksiyalari
   B) Tilning o'rnatilgan funksiyalari
   C) `slices` paketi funksiyalari
   D) Generic funksiyalar

**Amaliy topshiriq**

1. TezYetkaz kodidagi barcha qo'lda yozilgan slice/map yordamchilarini `slices` va `maps` paketlariga ko'chiring. Nechta qator olib tashlandi? `docs/stdlib-migration.md` da yozing.
2. Barcha `sync.Once` ishlatilishlarini `sync.OnceValue`/`OnceValues` ga ko'chiring va barcha `atomic.AddInt64` ni `atomic.Int64` ga. Kod qanchalik tozalandi?

**Mulohaza savollari**

1. Generics 12 yil kutildi. Agar u 1.0 da bo'lganda, Go qanday til bo'lardi? Kechikish foyda keltirdimi?
2. Go 1.21 bir vaqtda `slices`, `maps`, `cmp`, `slog`, `min`/`max`/`clear` qo'shdi. Nima uchun bularning barchasi bitta relizga to'plangan?
3. `log/slog` standart kutubxonaga kirgach, `zap` va `zerolog` ekotizimga nima bo'ldi? Standart kutubxonaga narsa qo'shishning ekotizimga ta'siri qanday?

---

## 10.5 Zamonaviy davr: Go 1.22 – 1.26 (2024–2026)

| Versiya | Sana | Asosiy yangilik | Nima uchun muhim |
|---|---|---|---|
| **1.22** | 2024 fev | **Sikl o'zgaruvchisi tuzatildi**, **yangi `ServeMux` routing**, `math/rand/v2`, `range` butun son ustida | Eng ko'p bug keltirgan xatti-harakat tugatildi |
| **1.23** | 2024 avg | **Iteratorlar (`range` funksiya ustida)**, `iter`, **`unique`**, taymer semantikasi, telemetriya | Yangi abstraksiya darajasi |
| **1.24** | 2025 fev | **Swiss Table map**, generic type alias, `tool` direktivasi, `os.Root`, `weak`, `testing.B.Loop`, `omitzero`, FIPS 140-3 | Tezlik va xavfsizlik |
| **1.25** | 2025 avg | **Konteyner-xabardor `GOMAXPROCS`**, **`testing/synctest`**, Green Tea GC (eksp.), `json/v2` (eksp.), Flight Recorder, `go doc -http` | Bulut va testing uchun katta qadam |
| **1.26** | 2026 fev | Green Tea GC va boshqa yaxshilanishlar — *rasmiy reliz izohlarini tekshiring* | Davom etayotgan rivojlanish |

### Go 1.22 — ikkita katta tuzatish

**Sikl o'zgaruvchisi** (Modul 6). Bu Go tarixidagi eng ko'p bug keltirgan xatti-harakat edi. Har bir Go tutorialida "`i := i` yozing" degan maslahat bor edi. Endi kerak emas.

Bu **kompatibillikni buzuvchi** o'zgarish, va u faqat `go.mod` da `go 1.22` yozilgan modullarda kuchga kiradi. Go jamoasi katta tahlil o'tkazdi: butun ochiq kodli ekotizimni skanerlab, eski xatti-harakatga tayanadigan **to'g'ri** kod topilmadi — faqat bug'lar topildi.

**Yangi `ServeMux` routing** (Modul 1, 8). `GET /orders/{id}` va `r.PathValue("id")`. Ungacha deyarli har bir loyiha `gorilla/mux`, `chi` yoki `gin` o'rnatardi. Endi ko'p holatlarda tashqi router kerak emas.

**`math/rand/v2`** — standart kutubxonadagi birinchi `/v2` paket. Global holatsiz, tezroq (PCG va ChaCha8 algoritmlari), toza API. Bu muhim pretsedent: eski paketni buzmasdan, yonida yangisini qo'yish.

**`for i := range 5`** — kichik, lekin yoqimli.

### Go 1.23 — iteratorlar

`range` funksiyalar ustida ishlaydigan bo'ldi (Modul 5). Bu generics'dan keyingi eng katta til o'zgarishi.

Nima berdi:
- O'z ma'lumot strukturalaringiz bo'ylab `for range`
- Dangasa baholash — `break` qilsangiz, ortiqcha ish qilinmaydi
- `slices.Collect`, `slices.Sorted`, `maps.Keys` kabi funksiyalar
- Zanjirlanadigan `Filter`/`Map`/`Take` naqshlari, oraliq slice'siz

**`unique` paketi** — interning (Modul 3). Ko'p takrorlanadigan qiymatlarni bitta nusxada saqlaydi va solishtirishni pointer taqqoslashiga aylantiradi.

**Taymer semantikasi o'zgardi:** endi `Stop` qilinmagan `Timer` va `Ticker` ham GC tomonidan yig'iladi (agar ularga havola qolmasa), va ularning kanali buferlanmagan bo'ldi. Bu keng tarqalgan xotira sizishi manbaini yo'q qildi.

### Go 1.24 — tezlik va xavfsizlik

**Swiss Table map** (Modul 3) — map implementatsiyasi butunlay almashtirildi. Qidiruv ~30% tezroq, xotira kamroq. **Sizning kodingizda bir harf ham o'zgarmadi.**

Bu Compatibility Promise'ning eng yaxshi namoyishi: eng ko'p ishlatiladigan ma'lumot strukturasini butunlay qayta yozish mumkin bo'ldi, chunki uning ichki tuzilishi hech qachon API'ning bir qismi bo'lmagan.

> **🔧 Kapot ostida**
>
> Map'ni butunlay almashtirish nima uchun mumkin bo'ldi-yu, boshqa tillarda bunday narsa qilib bo'lmaydi?
>
> Javob Go'ning boshidanoq qabul qilgan uchta qarorida.
>
> **1. Map'ning ichki tuzilishi hech qachon oshkor qilinmagan.** `map[K]V` — bu til konstruksiyasi, kutubxona tipi emas. Uning `Bucket` yoki `Entry` degan eksport qilingan tiplari yo'q, `unsafe` orqali ichkariga kirish esa hech qachon qo'llab-quvvatlanmagan. Java'da `HashMap` — bu ommaviy klass, uning `Node` ichki klassi, `table` maydoni, hatto seriyalash formati ham API'ning bir qismi.
>
> **2. Aylanish tartibi ataylab tasodifiy qilingan** (Modul 3). Bu Go 1.0 dan beri shunday. Agar tartib barqaror bo'lganda, o'n minglab dastur unga tayanib qolardi va implementatsiyani o'zgartirish butun ekotizimni buzardi. Tasodifiylik — bu **oldindan qo'yilgan cheklov**, bugungi erkinlikning narxi.
>
> **3. Map elementining manzilini olib bo'lmaydi** (`&m["k"]` — kompilyatsiya xatosi). Agar bunga ruxsat berilganda, elementlar xotirada qayerda yotishi API'ning bir qismiga aylanardi va Swiss Table'ga o'tish imkonsiz bo'lardi.
>
> Uchalasi ham 2012-yilda, kimdir Swiss Table haqida o'ylamasidan ancha oldin qabul qilingan. Bu yaxshi til dizaynining nimaligini ko'rsatadi: **kelajakda o'zgartirish kerak bo'ladigan narsalarni bugundan yashirish.**
>
> Xuddi shu tamoyil GC'ga ham tegishli. Go GC'si 1.0 dan beri bir necha marta tubdan qayta yozilgan (1.3 da precise, 1.5 da concurrent, 1.8 da qisqa pauzali, 1.25 da Green Tea), va hech kimning kodi buzilmagan — chunki `finalizer` va `runtime.GC()` dan boshqa hech narsa oshkor qilinmagan.

Xuddi shu relizda `sync.Map` ham HashTrieMap ga almashtirildi.

**`os.Root`** (Modul 8) — path traversal hujumidan symlink darajasida himoya. Bu 30 yillik zaiflik sinfiga standart javob.

**Generic type alias** (Modul 5) — katta kod bazalarini migratsiya qilish uchun.

**`tool` direktivasi** (Modul 1) — `tools.go` hiylasining o'rniga rasmiy mexanizm.

**`testing.B.Loop`** (Modul 7) — benchmark yozishni soddalashtiradi va kompilyator optimallashtirishidan himoyalaydi.

**`omitzero`** (Modul 8) — `omitempty` ning 14 yillik chalkashligiga yechim.

**`weak` paketi va `runtime.AddCleanup`** — kesh yozayotganlar uchun: kuchsiz havola GC'ga obyektni yig'ishga to'sqinlik qilmaydi.

**FIPS 140-3 rejimi** — kriptografiyaning sertifikatlangan rejimi. Bu davlat va moliya sektoriga Go'ni olib kirish uchun zarur bo'lgan narsa.

### Go 1.25 — bulut va testing

**Konteyner-xabardor `GOMAXPROCS`** (Modul 6). Kubernetes'da ishlaydigan har bir Go xizmati uchun muhim. `uber-go/automaxprocs` kutubxonasi endi kerak emas, va limit ish paytida o'zgarsa ham runtime moslashadi.

**`testing/synctest`** (Modul 6) — concurrency testlarini soxta vaqt bilan bir zumda va deterministik qiladi. Timeout, retry, TTL, graceful shutdown testlari endi millisekundlarda o'tadi.

**Green Tea GC** (eksperiment, Modul 7) — sahifa asosidagi belgilash, kesh promahlarini kamaytiradi.

**`encoding/json/v2`** (eksperiment, Modul 8) — sezilarli tezlik va aniqroq semantika.

**Flight Recorder** (Modul 7) — nodir anomaliyalarni ushlash uchun doimiy trace buferi.

**`go doc -http`** — lokal dokumentatsiya serveri.

**`t.Attr`, `t.Output`** (Modul 9) — testlar uchun strukturalangan metama'lumot.

### Go 1.26 va undan keyin

Go 1.26 2026-yilning fevralida chiqdi. Bu kurs yozilayotgan paytda uning to'liq ta'siri hali baholanmagan, shuning uchun bu yerda ehtiyotkorlik bilan yozamiz.

**Kutilayotgan yo'nalishlar** (rasmiy reliz izohlarini albatta tekshiring):

- **Green Tea GC** ning barqarorlashuvi va standart bo'lishi
- **`encoding/json/v2`** ning barqarorlashuvi tomon harakat
- Kompilyator va runtime optimallashtirishlari
- `testing/synctest` atrofidagi vositalar (goroutine leak aniqlash)

**Rasmiy manbani tekshiring:**
- Reliz izohlari: [go.dev/doc/devel/release](https://go.dev/doc/devel/release)
- Har bir versiya uchun: [go.dev/doc/go1.26](https://go.dev/doc/go1.26)
- Takliflar: [github.com/golang/go/issues?q=label:Proposal](https://github.com/golang/go/issues)

Bu kursning maqsadi sizga baliq berish emas, baliq tutishni o'rgatish edi. Yangi versiya chiqqanda reliz izohlarini o'qing va o'zingizdan so'rang: **"Mening kodimdagi qaysi qator endi ortiqcha bo'ldi?"**

### 📝 O'zingizni sinang

**Test**

1. Sikl o'zgaruvchisi semantikasi qaysi versiyada tuzatildi?
   A) 1.20
   B) 1.21
   C) 1.22
   D) 1.23

2. Bu o'zgarish qanday qilib eski kodni buzmadi?
   A) Eski kod avtomatik yangilandi
   B) `go.mod` dagi til versiyasiga bog'landi
   C) Faqat yangi loyihalarda ishlaydi
   D) Buzdi

3. `math/rand/v2` qanday pretsedent yaratdi?
   A) Birinchi generic paket
   B) Standart kutubxonada `/v2` paket — eskisini buzmasdan yangisini qo'shish
   C) Birinchi eksperimental paket
   D) Birinchi olib tashlangan paket

4. Go 1.24 da map nimaga almashtirildi va kod o'zgardimi?
   A) B-tree ga, kod o'zgardi
   B) Swiss Table ga, kod o'zgarmadi
   C) Skip list ga, kod o'zgardi
   D) O'zgarmadi

5. `os.Root` (Go 1.24) qanday himoya beradi?
   A) Fayl shifrlash
   B) Path traversal, symlink orqali ham chiqib bo'lmaydi
   C) Ruxsatlar boshqaruvi
   D) Fayl zaxirasi

**Amaliy topshiriq**

1. TezYetkaz'ni Go 1.21 dan 1.25 ga to'liq migratsiya qiling. Har bosqichda `go.mod` ni yangilang, testlarni o'tkazing va qaysi kodni soddalashtirish mumkin bo'lganini qayd eting. Natijani `docs/migration-log.md` da bosqichma-bosqich yozing.
2. Go 1.22–1.25 yangiliklarining har biri uchun TezYetkaz'da bittadan amaliy qo'llash toping va uni amalga oshiring: yangi routing, iteratorlar, `unique`, `os.Root`, `synctest`, `b.Loop`, `omitzero`, `tool` direktivasi.

**Mulohaza savollari**

1. Go 1.22 dagi sikl o'zgaruvchisi o'zgarishi rasman kompatibillikni buzdi. Bu pretsedent kelajakda qanday o'zgarishlarni mumkin qiladi va bu xavflimi?
2. Go 1.24 da map implementatsiyasi butunlay almashtirildi va hech kim sezmadi. Qaysi boshqa standart kutubxona qismlari shunday almashtirilishi mumkin?
3. `encoding/json/v2` eski paketni almashtirmaydi, yonida turadi. Uzoq muddatda bu standart kutubxonani qanday holga keltiradi? Bu barqaror strategiyami?

---

## 10.6 Migratsiya: amaliy qo'llanma

Loyihangiz eski versiyada bo'lsa, nima qilish kerak?

### Yangilash tartibi

```bash
# 1. Yangi Go o'rnating (yoki toolchain direktivasi orqali)
go install golang.org/dl/go1.25.0@latest
go1.25.0 download

# 2. go.mod ni yangilang — BITTA versiya oldinga
# go 1.21 -> go 1.22
go mod edit -go=1.22

# 3. Testlar
go test -race -count=2 ./...

# 4. Vet va linter
go vet ./...
golangci-lint run ./...

# 5. Bog'liqliklarni yangilang
go get -u ./...
go mod tidy
go test -race ./...

# 6. Keyingi versiyaga o'ting va takrorlang
```

**Bir versiyadan sakramang.** 1.19 dan 1.25 ga to'g'ridan-to'g'ri o'tsangiz, nimadir buzilsa, sababni topish qiyin. Bosqichma-bosqich yurish har bosqichda kichik va tushunarli o'zgarishlar beradi.

> **⚠️ Amaliyotda**
>
> Migratsiyada eng ko'p uchraydigan xato — **toolchain'ni yangilab, `go.mod` ni unutish**.
>
> Bir jamoa Go 1.25 ni o'rnatdi, CI obrazini yangiladi, testlar o'tdi, deploy qilishdi. Hammasi joyida ko'rindi. Lekin `go.mod` da hali ham `go 1.21` yozilgan edi.
>
> Natijada ular Go 1.25 ning **hech qanday til yangiligini olmadilar**. Sikl o'zgaruvchisi eski semantikada qoldi, ya'ni ular tuzatilgan deb hisoblagan bug'lar sinfi hali ham mavjud edi. `for i := range 5` yozishga urinishganda kompilyatsiya xatosi chiqdi va "Go 1.25 da bu ishlamas ekan" degan xulosaga kelishdi.
>
> Uch oydan keyin production'da goroutine'lardagi klassik "hammasi oxirgi elementni oldi" bug'i chiqdi. Jamoa hayron qoldi — axir ular 1.25 da edi-ku.
>
> Ikkinchi, kamroq uchraydigan lekin qimmatroq xato — **`go get -u ./...` ni testlarsiz ishlatish**. Bu barcha bog'liqliklarni eng yangi minor versiyaga ko'taradi va ba'zan xatti-harakat jimgina o'zgaradi. Bir loyihada JSON kutubxonasining yangi versiyasi bo'sh massivni `[]` o'rniga `null` qilib chiqara boshladi, va mobil ilova buni parse qila olmay qoldi.
>
> **Ikkita qoida:**
> 1. Toolchain'ni yangilaganingizda `go.mod` dagi `go` qatorini ham yangilang — va `go vet ./...` ni qayta ishlating.
> 2. `go get -u` dan keyin **doim** `go test -race ./...` va imkon bo'lsa integratsiya testlari. Bog'liqliklarni bir-bir yangilash esa undan ham xavfsizroq.

### Har bir versiyada nimani ko'rib chiqish kerak

**1.13 ga o'tganda:** barcha `fmt.Errorf("...: %v", err)` ni `%w` ga o'zgartiring (agar chaqiruvchi xato turini bilishi kerak bo'lsa). `github.com/pkg/errors` ni standart `errors` ga ko'chiring.

**1.16 ga o'tganda:** `go-bindata`/`packr` ni `//go:embed` ga ko'chiring.

**1.18 ga o'tganda:** `interface{}` bilan yozilgan takrorlanuvchi funksiyalarni generics'ga ko'chiring. Lekin shoshilmang — faqat uch va undan ortiq tip uchun ishlatilayotganlarini.

**1.19 ga o'tganda:** `atomic.AddInt64(&x, 1)` uslubini `atomic.Int64` ga ko'chiring. Konteynerda ishlasangiz — `GOMEMLIMIT` qo'ying.

**1.21 ga o'tganda:** eng katta tozalash. Qo'lda yozilgan `Contains`, `Index`, `Reverse`, `Keys`, `Values`, `Min`, `Max` funksiyalarini `slices`/`maps` ga ko'chiring. Logger'ni `slog` ga. `go.mod` ga `toolchain` qo'shing.

**1.22 ga o'tganda:** `i := i` qatorlarini olib tashlang (`copyloopvar` linteri ularni topadi). Tashqi router'ni standart `ServeMux` ga ko'chirishni ko'rib chiqing. `math/rand` ni `math/rand/v2` ga.

**1.23 ga o'tganda:** `Keys()`/`Values()` metodlarini iteratorlarga aylantiring. Ko'p takrorlanadigan string'lar uchun `unique` ni ko'rib chiqing.

**1.24 ga o'tganda:** `tools.go` ni `tool` direktivasiga. Fayl bilan ishlaydigan joylarni `os.Root` ga. Benchmark'larni `b.Loop` ga. `omitempty` ni struct maydonlarida `omitzero` ga.

**1.25 ga o'tganda:** Kubernetes'dan `automaxprocs` ni olib tashlang. Timeout/retry testlarini `synctest` ga ko'chiring. `greenteagc` ni sinab ko'ring.

### Eskirgan naqshlarning ro'yxati

Agar kodingizda bular bo'lsa — u eskirgan:

| Eskirgan | Zamonaviy | Qaysi versiyadan |
|---|---|---|
| `interface{}` | `any` | 1.18 |
| `ioutil.ReadFile` | `os.ReadFile` | 1.16 |
| `ioutil.ReadAll` | `io.ReadAll` | 1.16 |
| `ioutil.TempDir` | `os.MkdirTemp` / `t.TempDir()` | 1.16 |
| `github.com/pkg/errors` | `%w` + `errors.Is/As` | 1.13 |
| `i := i` tsiklda | kerak emas | 1.22 |
| `gorilla/mux`, `chi` (oddiy holatda) | `http.ServeMux` | 1.22 |
| `logrus`, `zap` (oddiy holatda) | `log/slog` | 1.21 |
| Qo'lda `Contains`/`Index`/`Reverse` | `slices` paketi | 1.21 |
| Qo'lda `Keys`/`Values` | `maps` paketi | 1.21 |
| `sort.Slice` | `slices.SortFunc` | 1.21 |
| `atomic.AddInt64(&x, n)` | `atomic.Int64` | 1.19 |
| `uber-go/automaxprocs` | avtomatik | 1.25 |
| `tools.go` hiylasi | `tool` direktivasi | 1.24 |
| `go-bindata`, `packr` | `//go:embed` | 1.16 |
| `math/rand` global funksiyalari | `math/rand/v2` | 1.22 |
| `time.Sleep` testlarda | `testing/synctest` | 1.25 |
| `// +build` teglari | `//go:build` | 1.17 |
| Qo'lda path tozalash | `os.Root` | 1.24 |

Bu jadval — kodingizni auditdan o'tkazish uchun tayyor ro'yxat.

### 📝 O'zingizni sinang

**Test**

1. Versiyalar orasida qanday o'tish tavsiya etiladi?
   A) To'g'ridan-to'g'ri oxirgisiga
   B) Bosqichma-bosqich, bir versiyadan
   C) Ikki versiyadan sakrab
   D) Ahamiyatsiz

2. `ioutil` paketi nimaga almashtirildi?
   A) `os` va `io` paketlariga
   B) `fs` paketiga
   C) `bufio` ga
   D) Almashtirilmagan

3. `i := i` qatorlarini qaysi linter topadi?
   A) `errcheck`
   B) `copyloopvar`
   C) `govet`
   D) `staticcheck`

4. `sort.Slice` ning zamonaviy muqobili nima?
   A) `sort.Sort`
   B) `slices.SortFunc`
   C) `slices.Sort`
   D) `cmp.Compare`

5. Migratsiyadan keyin birinchi navbatda nima qilish kerak?
   A) Deploy
   B) `go test -race` va linterlar
   C) Yangi imkoniyatlarni ishlatish
   D) Bog'liqliklarni yangilash

**Amaliy topshiriq**

1. Yuqoridagi "eskirgan naqshlar" jadvalini TezYetkaz kodiga qo'llang: har bir qatorni tekshirib, topilgan joylarni tuzating. Nechtasi topildi? `docs/deprecation-audit.md` da yozing.
2. Ochiq kodli Go loyihasini tanlang (kamida 5000 qator) va uning `go.mod` versiyasini hamda eskirgan naqshlarini tahlil qiling. Loyiha qanchalik zamonaviy? Qaysi yaxshilanishlarni taklif qilgan bo'lardingiz?

**Mulohaza savollari**

1. "Eskirgan" degani "buzilgan" degani emas — `sort.Slice` hali ham mukammal ishlaydi. Qachon eski kodni yangilashga arziydi, qachon tegmagan ma'qul?
2. Go'da yangilash arzon, shuning uchun jamoalar tez-tez yangilaydi. Bu qanday madaniy ta'sir ko'rsatadi?
3. Standart kutubxonaga narsa qo'shilgach, mavjud kutubxonalar (`gorilla/mux`, `logrus`) nima qiladi? Ular hali ham foydali bo'lgan holatlar bormi?

---

## 10.7 Ko'prik: Go'dan keyin qayerga

Kursning oxiriga keldik. Endi savol — keyingi qadam nima?

### Ekotizim: nimani o'rganish kerak

**Ma'lumotlar bazasi bilan ishlash.** `database/sql` past darajali. Real loyihalarda bularning biri ishlatiladi:

- **`sqlc`** — SQL yozasiz, u tipli Go kodini generatsiya qiladi. Go falsafasiga eng mos yechim: sehr yo'q, SQL to'liq nazoratingizda, lekin `Scan` boilerplate'i yo'qoladi.
- **`pgx`** — PostgreSQL uchun eng tez driver, `database/sql` dan tashqarida ham ishlatiladi.
- **`sqlx`** — `database/sql` ustidagi yupqa qatlam, struct'ga scan qilishni soddalashtiradi.
- **`GORM`** — to'liq ORM. Boshlash oson, lekin katta loyihalarda uning generatsiya qiladigan so'rovlari muammo bo'ladi. Go jamoasida munozarali.
- **`goose`, `golang-migrate`** — migratsiyalar uchun.

**gRPC va Protocol Buffers.** Mikroservislar orasidagi aloqa uchun sanoat standarti. Go — gRPC'ning birinchi darajali tili.

```protobuf
service OrderService {
  rpc Yarat(YaratRequest) returns (Order);
  rpc Ol(OlRequest) returns (Order);
  rpc Kuzat(KuzatRequest) returns (stream OrderEvent);
}
```

`protoc` dan Go kodi generatsiya qilinadi: tipli klient, server interfeysi, serializatsiya. REST'ga nisbatan afzalliklari: qat'iy kontrakt, ikki tomonlama stream, binar format (tezroq va kichikroq).

Zamonaviy muqobil — **ConnectRPC**: gRPC bilan mos, lekin oddiy HTTP orqali ham ishlaydi va brauzerdan chaqirilishi mumkin.

**Xabar navbatlari.** **Kafka** (`segmentio/kafka-go` yoki `confluent-kafka-go`), **NATS** (Go'da yozilgan, juda tez), **RabbitMQ**. TezYetkaz kabi xizmatda buyurtma hodisalari shular orqali tarqatiladi.

**Kuzatuvchanlik (observability).** Uchta ustun:
- **Metrikalar** — Prometheus + Grafana
- **Loglar** — `slog` + Loki yoki Elasticsearch
- **Tracing** — OpenTelemetry + Jaeger

OpenTelemetry ayniqsa muhim: mikroservislar arxitekturasida bitta so'rov o'nta xizmatdan o'tadi, va tracing bo'lmasa "nima uchun sekin" savoliga javob topib bo'lmaydi.

**Kesh va sessiya.** Redis (`redis/go-redis`), lokal kesh uchun `ristretto` yoki `otter`.

**Vositalar.** `golangci-lint` (majburiy), `air` yoki `wgo` (hot reload), `mockgen`, `swag` (OpenAPI generatsiyasi), `goreleaser` (reliz avtomatlashtirish).

### Arxitektura bilimlari

Til bilish yetarli emas. Keyingi bosqich — tizimlarni loyihalash.

- **Domain-Driven Design** — domen bo'yicha paketlash (Modul 9) shundan keladi
- **Clean/Hexagonal architecture** — bog'liqliklarni ichkariga yo'naltirish. Go'da bu tabiiy: interfeyslarni iste'molchi e'lon qiladi.
- **Mikroservislar naqshlari** — circuit breaker, retry, bulkhead, saga, outbox
- **Event-driven arxitektura** — CQRS, event sourcing
- **Ma'lumotlar bazasi chuqurroq** — indekslar, so'rov rejalari, transaksiya izolyatsiya darajalari, replikatsiya

Oxirgisi ayniqsa muhim: ko'p Go xizmatlarida vaqtning 90% i bazani kutishga ketadi. Baza bilimi Go bilimidan ko'ra ko'proq tezlik beradi.

### Ochiq kodli loyihalarni o'qish

Bu — o'rganishning eng samarali usullaridan biri. Yaxshi Go kodini o'qish o'z kodingizni yaxshilaydi.

**Boshlash uchun (o'qishga oson):**
- `golang.org/x/sync` — `errgroup`, `semaphore`, `singleflight`. Kichik, chiroyli, o'qib chiqish mumkin.
- `spf13/cobra` — CLI framework, keng ishlatiladi
- `redis/go-redis` — yaxshi tuzilgan klient kutubxona

**O'rta daraja:**
- Standart kutubxonaning o'zi — `net/http`, `encoding/json`, `sync`. Bular Go'ning eng yaxshi namunalari.
- `prometheus/client_golang`
- `grpc/grpc-go`

**Chuqur:**
- Go runtime (`runtime/` papkasi) — scheduler, GC, allokator
- `kubernetes/kubernetes` — juda katta, lekin real dunyo miqyosidagi Go
- `cockroachdb/cockroach` — taqsimlangan baza, murakkab concurrency

### Amaliyot: nima qurish kerak

Bilim amaliyotsiz unutiladi. Bir necha g'oya:

1. **TezYetkaz'ni tugallang.** Bu kursdagi barcha topshiriqlarni bajarib, uni haqiqiy, deploy qilingan xizmatga aylantiring. gRPC qo'shing, Kafka orqali hodisalar chiqaring, OpenTelemetry ulang.

2. **CLI vosita yozing.** Go CLI uchun ideal: bitta binar, cross-compile oson. Masalan, ma'lumotlar bazasi migratsiya vositasi yoki log tahlilchisi.

3. **Ochiq kodga hissa qo'shing.** Ishlatayotgan kutubxonangizda bug topsangiz — tuzating. Hujjatlashtirish yaxshilash ham hissa.

4. **Standart kutubxona qismini qayta yozing.** `net/http` ning soddalashtirilgan versiyasini yoki `encoding/json` ning o'zingizniki. Bu ularni chuqur tushunishning eng yaxshi usuli.

### Manbalar

**Rasmiy:**
- [go.dev/doc/effective_go](https://go.dev/doc/effective_go) — asosiy uslub qo'llanmasi
- [go.dev/blog](https://go.dev/blog/) — jamoaning o'z maqolalari, ayniqsa GC va scheduler haqidagilari
- [go.dev/ref/spec](https://go.dev/ref/spec) — til spetsifikatsiyasi, hayratlanarli darajada qisqa va o'qishga oson
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments) — code review uchun konventsiyalar

**Kitoblar:**
- *The Go Programming Language* (Donovan & Kernighan) — klassika, lekin 2015-yilda yozilgan (generics yo'q)
- *Learning Go* (Jon Bodner) — zamonaviyroq, generics va yangi imkoniyatlar bilan
- *100 Go Mistakes and How to Avoid Them* (Teiva Harsanyi) — amaliy, ko'p narsani o'rgatadi
- *Concurrency in Go* (Katherine Cox-Buday) — concurrency bo'yicha eng yaxshisi

**Podcast va konferensiyalar:** Go Time podcast, GopherCon ma'ruzalari (YouTube'da bepul).

### Yakuniy so'z

Go'ni o'rganish oson. Uni **yaxshi** bilish qiyin.

Sintaksis bir haftada o'zlashtiriladi — til ataylab kichik. Lekin nima uchun `[]*Order` `[]Order` dan GC uchun qimmatroq, nima uchun buferlanmagan kanal ba'zan buferlangan kanaldan tezroq, nima uchun interfeys allokatsiya keltirib chiqaradi, qachon `sync.Pool` foyda beradi va qachon zarar — bularning barchasi tajriba talab qiladi.

Bu kurs sizga xarita berdi. Yo'lni o'zingiz bosib o'tasiz.

Uchta maslahat bilan yakunlaymiz.

**Birinchisi: o'lchang, taxmin qilmang.** Go'da profiling shu qadar oson-ki, taxmin qilishning hech qanday bahonasi yo'q. "Menimcha bu sekin" degan gap `pprof` chiqishi oldida hech narsa emas.

**Ikkinchisi: soddalikni tanlang.** Har safar ikki yechim orasida ikkilanganingizda, oddiyrog'ini oling. Go'ning butun falsafasi shu. Aqlli kod yozish oson, aqlli kodni olti oydan keyin tushunish qiyin.

**Uchinchisi: reliz izohlarini o'qing.** Har olti oyda yangi versiya chiqadi va u sizning kodingizning bir qismini ortiqcha qiladi. Bu kursning boshidagi jamoa — 2019-yilgi bilim bilan 2023-yilda yozganlar — bir necha ming qator ortiqcha kod olib yurishardi.

Endi siz ularning o'rnida bo'lmaysiz.

Omad tilaymiz. Yaxshi kod yozing.

### 📝 O'zingizni sinang

**Test**

1. `sqlc` nima qiladi?
   A) SQL'ni Go'ga tarjima qiladi
   B) SQL'dan tipli Go kodini generatsiya qiladi
   C) ORM
   D) Migratsiya vositasi

2. gRPC'ning REST'ga nisbatan asosiy afzalligi nima?
   A) Oddiyroq
   B) Qat'iy kontrakt, ikki tomonlama stream, binar format
   C) Brauzerdan chaqirish oson
   D) Kamroq kod

3. Kuzatuvchanlikning uch ustuni nima?
   A) Test, log, deploy
   B) Metrikalar, loglar, tracing
   C) CPU, xotira, disk
   D) Frontend, backend, baza

4. Nima uchun baza bilimi Go bilimidan ko'ra ko'proq tezlik berishi mumkin?
   A) Baza sekinroq
   B) Ko'p xizmatlarda vaqtning 90% i bazani kutishga ketadi
   C) Go tez ishlaydi
   D) Baza muhimroq

5. O'rganish uchun eng samarali usullardan biri nima?
   A) Faqat kitob o'qish
   B) Yaxshi ochiq kodli Go loyihalarini o'qish va o'z loyihangizni qurish
   C) Video ko'rish
   D) Sintaksisni yodlash

**Amaliy topshiriq**

1. TezYetkaz'ga gRPC interfeysini qo'shing: `.proto` faylini yozing, kod generatsiya qiling, va mavjud HTTP API bilan yonma-yon ishlaydigan gRPC server yozing. Ikkalasining tezligini benchmark qiling.
2. `golang.org/x/sync/errgroup` ning manba kodini to'liq o'qing (u ~150 qator). Har bir qatorni tushuning va uning `sync.WaitGroup` ustiga nima qo'shayotganini `docs/errgroup-analysis.md` da tushuntiring.

**Mulohaza savollari**

1. Go'ni "yaxshi bilish" nima degani? Sintaksisdan tashqari qaysi bilimlar buni belgilaydi?
2. Go ekotizimida ORM munozarali. Nima uchun Go jamoasi ORM'larga shubha bilan qaraydi va bu munosabat oqlanganmi?
3. Ushbu kursni tugatgandan keyin sizning kuchli va zaif tomonlaringiz nimada? Keyingi uch oyda nimani o'rganishni rejalashtirasiz?

---

## Xulosa

- **Go 1 Compatibility Promise** (2012) 14 yildan beri buzilmagan. Bu strategik afzallik: migratsiyaga sarflanadigan byudjet mahsulot ishlab chiqishga ketadi.
- Til uch mexanizm orqali rivojlanadi: **faqat qo'shish**, **`go.mod` dagi til versiyasi** (semantik o'zgarishlarni mumkin qiladi), va **`GOEXPERIMENT`** (barqarorlashtirishdan oldin sinash).
- **1.0–1.10 (2012–2018)** — poydevor: til deyarli o'zgarmadi, runtime va vositalar yaxshilandi. Eng muhimlari: 1.5 (kompilyator Go'ga ko'chdi, concurrent GC, `GOMAXPROCS`), 1.7 (`context`), 1.10 (build keshi).
- **1.11–1.17 (2018–2021)** — modullar va xatolar: 1.11 (modullar), 1.13 (`%w`, `errors.Is/As`), 1.14 (asinxron preemption, tez `defer`), 1.16 (`//go:embed`), 1.17 (registr konventsiyasi — bepul 5%).
- **1.18–1.21 (2022–2023)** — generics davri: 1.18 (generics, fuzzing), 1.19 (`GOMEMLIMIT`, tipli atomiklar), 1.20 (`errors.Join`, PGO), 1.21 (`slices`/`maps`/`cmp`, `min`/`max`/`clear`, `log/slog`, `toolchain`).
- **1.22–1.26 (2024–2026)** — zamonaviy davr: 1.22 (sikl o'zgaruvchisi tuzatildi, yangi routing, `rand/v2`), 1.23 (iteratorlar, `unique`), 1.24 (Swiss Table map, `os.Root`, `tool`, `b.Loop`, `omitzero`), 1.25 (konteyner-xabardor `GOMAXPROCS`, `testing/synctest`, Green Tea GC).
- Migratsiya **bosqichma-bosqich**, bir versiyadan. Har bosqichda `go test -race` va linterlar.
- Eskirgan naqshlar jadvali — kodingizni auditdan o'tkazish uchun tayyor ro'yxat. `interface{}`, `ioutil`, `pkg/errors`, `i := i`, `sort.Slice`, `automaxprocs` — bularning hammasi endi ortiqcha.
- Keyingi qadam: `sqlc`/`pgx`, gRPC, Kafka/NATS, OpenTelemetry, va eng muhimi — **arxitektura va ma'lumotlar bazasi bilimlari**.
- Uchta yakuniy maslahat: **o'lchang, taxmin qilmang**; **soddalikni tanlang**; **reliz izohlarini o'qing**.

---

## 🏁 Modul yakuniy sinovi

**Test**

1. Go 1 Compatibility Promise nechchi yildan beri buzilmagan?
   A) 5
   B) 10
   C) 14
   D) Buzilgan

2. `go.mod` dagi til versiyasi mexanizmi nimani mumkin qildi?
   A) Tezroq kompilyatsiya
   B) Sikl o'zgaruvchisi kabi semantik o'zgarishlarni eski kodni buzmasdan kiritish
   C) Bog'liqlik boshqaruvi
   D) Cross-compilation

3. `context` qaysi versiyada standart kutubxonaga kirdi?
   A) 1.5
   B) 1.7
   C) 1.11
   D) 1.13

4. Go 1.16 dagi `//go:embed` qaysi vositalarni almashtirdi?
   A) `dep`, `glide`
   B) `go-bindata`, `packr`
   C) `mockgen`
   D) `golangci-lint`

5. Go 1.17 dagi registr chaqiruv konventsiyasi nima berdi?
   A) Yangi sintaksis
   B) Kod o'zgarishisiz ~5% tezlik
   C) Generics
   D) Modullar

6. `GOMEMLIMIT` qaysi versiyada va nima uchun qo'shildi?
   A) 1.16, xavfsizlik uchun
   B) 1.19, konteynerlarda xotira limitini hisobga olish uchun
   C) 1.21, tezlik uchun
   D) 1.24, GC uchun

7. Go 1.21 da qaysi paket to'plami qo'shildi?
   A) `iter`, `unique`
   B) `slices`, `maps`, `cmp`, `log/slog`
   C) `context`, `embed`
   D) `weak`, `synctest`

8. Go 1.22 dagi sikl o'zgaruvchisi o'zgarishi qanday faollashadi?
   A) Avtomatik
   B) `go.mod` da `go 1.22` yozilganda
   C) Flag bilan
   D) `GOEXPERIMENT` bilan

9. Go 1.24 da map nimaga almashtirildi?
   A) B-tree
   B) Swiss Table
   C) Skip list
   D) Hash trie

10. Go 1.25 da Kubernetes uchun eng muhim yangilik qaysi?
    A) `testing/synctest`
    B) Konteyner cgroup CPU limitini hisobga oladigan `GOMAXPROCS`
    C) Green Tea GC
    D) `json/v2`

**Mini-loyiha — kursning yakuniy ishi**

Bu topshiriq butun kursni bir joyga to'playdi. Uni bajarish uchun bir necha kun kerak bo'ladi.

**1-qism: Versiya auditi**

TezYetkaz kodini to'liq auditdan o'tkazing va `docs/version-audit.md` hujjatini yozing:

- Loyihada ishlatilayotgan har bir Go imkoniyati uchun: u qaysi versiyada paydo bo'lgan
- "Eskirgan naqshlar" jadvalidagi har bir qatorni tekshirib, topilganlarni ro'yxatlang
- Har bir tashqi bog'liqlik uchun: uni standart kutubxona bilan almashtirish mumkinmi?
- Loyihaning `go.mod` versiyasi va uni oshirishning foydalari

**2-qism: Modernizatsiya**

Auditda topilgan har bir eskirgan naqshni tuzating. Har bir tuzatish uchun:
- Nima o'zgardi (oldin/keyin kod)
- Nechta qator olib tashlandi
- Qanday foyda (tezlik, o'qishga qulaylik, xavfsizlik)

Minimal maqsad: **kamida 3 ta tashqi bog'liqlikdan xalos bo'ling** va **kamida 200 qator ortiqcha kodni olib tashlang**.

**3-qism: Zamonaviy imkoniyatlarni qo'llash**

Go 1.21–1.25 ning har bir muhim yangiligini TezYetkaz'da amaliy ishlating:

| Imkoniyat | Versiya | TezYetkaz'da qayerda |
|---|---|---|
| `slices`/`maps`/`cmp` | 1.21 | ? |
| `min`/`max`/`clear` | 1.21 | ? |
| `log/slog` + `LogValuer` | 1.21 | ? |
| `toolchain` direktivasi | 1.21 | ? |
| Yangi `ServeMux` routing | 1.22 | ? |
| `math/rand/v2` | 1.22 | ? |
| Iteratorlar (`iter.Seq`) | 1.23 | ? |
| `unique` | 1.23 | ? |
| `tool` direktivasi | 1.24 | ? |
| `os.Root` | 1.24 | ? |
| `testing.B.Loop` | 1.24 | ? |
| `omitzero` | 1.24 | ? |
| `testing/synctest` | 1.25 | ? |
| Konteyner `GOMAXPROCS` | 1.25 | ? |

Har bir qator uchun aniq fayl va funksiya nomini yozing.

**4-qism: Ko'prik — yangi qatlam**

TezYetkaz'ga quyidagilardan **kamida ikkitasini** qo'shing:

- **gRPC interfeysi** — `.proto`, generatsiya qilingan kod, HTTP bilan yonma-yon ishlaydigan server, benchmark
- **OpenTelemetry tracing** — so'rov handler'dan bazagacha kuzatiladi, Jaeger'da ko'rinadi
- **Kafka yoki NATS** — buyurtma hodisalari chiqariladi, alohida consumer ularni ishlaydi
- **Prometheus metrikalari** — asosiy biznes va texnik ko'rsatkichlar, Grafana dashboard bilan
- **`sqlc`** — barcha SQL so'rovlarni generatsiya qilingan tipli kodga ko'chirish

**5-qism: Yakuniy hujjat**

`README.md` ni to'liq qayta yozing:

- Loyiha nima qiladi va qanday tuzilgan
- Arxitektura qarorlari va ularning asosi
- Ishga tushirish: lokal, Docker, Kubernetes
- API hujjati
- Performance ko'rsatkichlari (yuk testi natijalari)
- Qanday hissa qo'shish mumkin
- Ishlatilgan Go imkoniyatlari va ularning versiyalari

**Yakuniy tekshiruv ro'yxati:**

- [ ] `go vet ./...` va `golangci-lint run` toza
- [ ] `go test -race -count=2 ./...` o'tadi
- [ ] `go test -tags=integration ./...` o'tadi
- [ ] Kamida 3 ta fuzz test bor va 60 soniya fuzzing bug topmaydi
- [ ] Docker obrazi 25 MB dan kichik
- [ ] Yuk testi: 500 RPS da p99 latency 100 ms dan kam
- [ ] `runtime.NumGoroutine()` yukdan keyin boshlang'ich qiymatiga qaytadi
- [ ] `SIGTERM` da graceful shutdown ishlaydi
- [ ] PGO qo'llanilgan va foyda o'lchangan
- [ ] Barcha maxfiy ma'lumot loglarda niqoblangan

Bu ishni tugatganingizda sizda haqiqiy, zamonaviy, production darajasidagi Go xizmati bo'ladi — va uni yozgan odam sifatida siz Go'ni "bilaman" degan darajadan "ishlata olaman" darajasiga o'tgan bo'lasiz.
