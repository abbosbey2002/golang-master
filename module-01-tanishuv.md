# Modul 1 — Go bilan tanishuv, toolchain va birinchi xizmat

2019-yilning bahorida Toshkentdagi bir yetkazib berish startapi jiddiy muammoga duch keldi. Ularning backend'i Node.js'da yozilgan edi va oddiy kunlarda hech qanday shikoyat yo'q edi. Lekin Ramazon oyining birinchi kuni, kechqurun soat 18:40 da, iftorlikka buyurtma bergan odamlar soni odatdagidan olti barobar oshdi. Serverdagi bitta process CPU'ni 100% ga yopishtirib oldi, `event loop` tiqilib qoldi, va keyingi qirq daqiqa davomida hech kim buyurtma bera olmadi. Yo'qotilgan pul — o'sha kechaning butun aylanmasi. Yo'qotilgan ishonch — undan qimmatroq.

Ular oxir-oqibat buyurtma qabul qiluvchi va kuryer taqsimlovchi qismlarni Go'ga ko'chirishdi. Nima o'zgardi? Sehr yo'q edi. Shunchaki Go'da bir vaqtning o'zida o'n minglab so'rovni parallel ishlashi uchun sizga alohida arxitektura kerak emas — til buni o'z ustiga oladi. Bitta binar fayl, hech qanday runtime o'rnatish, `node_modules` yo'q, va CPU'ning barcha yadrolari ishlaydi.

Bu modulda biz Go'ni o'rnatamiz, uning nima uchun tug'ilganini tushunamiz va TezYetkaz xizmatining birinchi qatorini yozamiz. Modul oxirida sizda brauzerdan ochib ko'rish mumkin bo'lgan ishlaydigan HTTP xizmat bo'ladi. Va u atigi 30 qator kod bo'ladi.

---

## 1.1 Go qaysi muammoni yechish uchun tug'ilgan

Tasavvur qiling: siz ulkan omborxonaning boshqaruvchisisiz. Ombor shu qadar katta-ki, bitta yangi javon qo'shsangiz, butun inventarizatsiyani qaytadan qilishga to'g'ri keladi — va bu ikki kun davom etadi. Xodimlaringiz kuniga bir marta kichik o'zgarish kiritadi, keyin ikki kun kutadi. Ish to'xtaydi.

2007-yilda Google'da C++ bilan aynan shunday bo'lgan. Ularning kod bazasi shunchalik kattaki, ba'zi servislarni to'liq qayta kompilyatsiya qilish soatlab davom etardi. Rob Pike, Ken Thompson va Robert Griesemer shu kutish paytida — tom ma'noda kompilyatsiya tugashini kutib o'tirganda — yangi til haqida gaplasha boshladilar.

Ular hal qilmoqchi bo'lgan uchta muammo bor edi:

**Kompilyatsiya sekinligi.** C++ da har bir `#include` fayl qaytadan o'qiladi va parse qilinadi. Yuzta fayl bitta header'ni include qilsa, u yuz marta parse qilinadi. Go'da bunday emas: paketning kompilyatsiya natijasi bir marta saqlanadi va qayta ishlatiladi. Katta Go loyihasi odatda soniyalar ichida quriladi.

**Concurrency og'irligi.** O'sha davrda parallel kod yozish degani — thread ochish, mutex bilan qulflash, va kechalari deadlock qidirish degani edi. Har bir OS thread'i 1–8 MB stack oladi, ya'ni 10 000 thread ochish mumkin emas. Go goroutine'lar bilan keldi: har biri 2 KB dan boshlanadi, million dona ochsangiz ham xotira yetadi.

**Bog'liqliklar tartibsizligi.** C++ va Java loyihalarida "qaysi kutubxonaning qaysi versiyasi kerak" degan savol alohida kasb edi. Go dastlab buni radikal soddalashtirdi (`GOPATH`), keyin esa 2018-yilda modullar bilan to'g'ri yechim topdi.

Go 2009-yilning noyabrida ochiq kodga aylandi, 1.0 versiyasi esa 2012-yilning martida chiqdi. O'sha 1.0 relizi bilan birga tarixdagi eng jiddiy va'dalardan biri berildi — **Go 1 Compatibility Promise**: 1.0 da yozilgan to'g'ri kod barcha keyingi 1.x versiyalarda ishlashda davom etadi. Bu va'da 14 yildan beri buzilmagan. 2012-yilda yozilgan dastur bugungi kompilyator bilan ham quriladi.

> **🔧 Kapot ostida**
>
> Go kompilyatsiyasi nima uchun tez? Uchta sabab bor, va ular tilning dizayniga qurilgan.
>
> Birinchidan, Go'da header fayllar yo'q. Paketni import qilganingizda kompilyator uning **export ma'lumotlari** (export data) deb ataladigan siqilgan metama'lumotini o'qiydi — funksiya imzolari, tip ta'riflari. Paketning ichki kodi qayta o'qilmaydi. Bu ma'lumot `$GOCACHE` da (odatda `~/.cache/go-build`) saqlanadi.
>
> Ikkinchidan, aylanma import (circular import) tilda **taqiqlangan**. `a` paketi `b` ni import qilsa, `b` hech qachon `a` ni import qila olmaydi. Bu kompilyatorga bog'liqlik grafigini bir marta topologik saralab, har bir paketni aniq bir marta qurish imkonini beradi.
>
> Uchinchidan, ishlatilmagan import — kompilyatsiya xatosi. Bu sizni g'ashga tegadi (hammani tegadi), lekin bu bog'liqlik grafigining shishib ketishiga yo'l qo'ymaydi.

Go bugun qayerda ishlatiladi? Docker, Kubernetes, Terraform, Prometheus, etcd, InfluxDB, CockroachDB, Grafana — bularning hammasi Go'da yozilgan. Ya'ni zamonaviy bulut infratuzilmasining katta qismi. Bundan tashqari backend API'lar, CLI vositalar, tarmoq proksilari, DevOps avtomatlashtirish.

Va nimaga ishlatilmaydi? GUI ilovalar (kutubxonalar zaif), o'yin dvigatellari (GC pauzalari real-time uchun noqulay), va matematik hisob-kitob talab qiladigan ilmiy dasturlar (bu yerda Python + C ekotizimi hukmron).

### 📝 O'zingizni sinang

**Test**

1. Go 1 Compatibility Promise nimani kafolatlaydi?
   A) Har qanday Go kutubxonasi versiyalar orasida buzilmaydi
   B) Go 1.x da yozilgan to'g'ri kod keyingi 1.x versiyalarda ham kompilyatsiya bo'ladi
   C) Go dasturlari boshqa tillar bilan mos keladi
   D) Kompilyator hech qachon o'zgarmaydi

2. Go'da aylanma import (circular import) nima uchun taqiqlangan?
   A) Xotirani tejash uchun
   B) Kompilyatorga bog'liqlik grafigini bir marta topologik saralash imkonini berish uchun
   C) Dasturchilarni chalkashtirmaslik uchun
   D) Aslida taqiqlanmagan, shunchaki tavsiya etilmaydi

3. Bitta OS thread'i odatda qancha stack xotira oladi?
   A) 2 KB
   B) 64 KB
   C) 1–8 MB
   D) 64 MB

4. Quyidagilardan qaysi biri Go'da yozilmagan?
   A) Kubernetes
   B) Docker
   C) Terraform
   D) PostgreSQL

5. Ishlatilmagan import Go'da nimaga olib keladi?
   A) Ogohlantirish (warning)
   B) Kompilyatsiya xatosi
   C) Hech narsaga
   D) Linter xabari

**Amaliy topshiriq**

1. TezYetkaz loyihasi uchun kompyuteringizda `tezyetkaz` degan papka yarating. Ichida `docs/` papkasi ochib, `nega-go.md` faylida o'z so'zlaringiz bilan yozing: agar sizga bugun yetkazib berish xizmatining backend'ini tanlash topshirilsa, Go'ni tanlaysizmi yoki yo'q, va nima uchun. Kamida uchta aniq sabab keltiring.
2. Docker, Kubernetes va Terraform loyihalarining GitHub sahifalariga kiring va ularning `go.mod` faylini toping. Har biri Go'ning qaysi minimal versiyasini talab qilishini yozib qo'ying.

**Mulohaza savollari**

1. Kompilyatsiya tezligi tilning dizaynidagi asosiy talablardan biri bo'lishi qanchalik oqlanadi? Bu qaysi boshqa imkoniyatlardan voz kechishga majbur qilgan bo'lishi mumkin?
2. "Har qanday narsani soddalashtiramiz" falsafasining teskari tomoni nima? Go'ning soddaligi qaysi holatlarda kamchilikka aylanadi deb o'ylaysiz?
3. Compatibility Promise 14 yil davomida buzilmagan bo'lsa, til qanday qilib rivojlanishda davom etyapti? Yangi imkoniyat qo'shish va eski kodni buzmaslik bir vaqtda qanday mumkin?

---

## 1.2 O'rnatish va toolchain

Go'ni o'rnatish — bu bitta arxiv yuklab olib, uni ochish. Boshqa hech narsa. Virtual muhit yo'q, versiya menejeri majburiy emas, paket menejeri o'rnatish shart emas.

**Linux / macOS:**

```bash
# https://go.dev/dl/ dan joriy versiyani yuklab oling, masalan:
wget https://go.dev/dl/go1.25.0.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.25.0.linux-amd64.tar.gz
```

Keyin `~/.bashrc` yoki `~/.zshrc` fayliga qo'shing:

```bash
export PATH=$PATH:/usr/local/go/bin
export PATH=$PATH:$(go env GOPATH)/bin
```

**Windows:** [go.dev/dl](https://go.dev/dl/) dan `.msi` faylni yuklab oling va o'rnating. PATH avtomatik sozlanadi.

Tekshiramiz:

```bash
go version
```

Kutilayotgan natija:

```
go version go1.25.0 linux/amd64
```

Endi muhitni ko'ramiz:

```bash
go env GOROOT GOPATH GOMODCACHE GOCACHE
```

```
/usr/local/go
/home/user/go
/home/user/go/pkg/mod
/home/user/.cache/go-build
```

Bu to'rttasi nimani anglatadi:

- **GOROOT** — Go'ning o'zi (kompilyator, standart kutubxona) qayerda turibdi. Bunga tegmang.
- **GOPATH** — sizning shaxsiy ish maydoningiz. Bugun uning yagona muhim vazifasi — `go install` qilingan binarlar `$GOPATH/bin` ga tushadi.
- **GOMODCACHE** — yuklab olingan barcha kutubxonalar shu yerda yotadi, versiyalari bo'yicha ajratilgan holda. Diskda joy tugasa, `go clean -modcache`.
- **GOCACHE** — kompilyatsiya va test natijalari keshi. Aynan shu narsa ikkinchi `go build` ni bir necha barobar tezlashtiradi.

Bu yerda tarixiy eslatma o'rinli. 2018-yilgacha `GOPATH` majburiy va og'riqli edi: barcha loyihalaringiz aynan `$GOPATH/src/github.com/username/project` yo'lida turishi shart edi. Boshqa joyda kod yozsangiz, import ishlamasdi. Go 1.11 modullarni keltirdi, 1.16 esa modul rejimini standart qildi. Endi loyihangiz Ish stolida ham, `/opt` da ham, istalgan joyda tura oladi.

### Toolchain boshqaruvi — Go 1.21 dagi ajoyib yangilik

> *Go 1.21+ talab qiladi*

2023-yilgacha shunday muammo bor edi: siz Go 1.20 o'rnatgansiz, hamkasbingiz esa 1.19. Loyiha 1.20 ning imkoniyatidan foydalansa, hamkasbingizda tushunarsiz xato chiqadi. Yechim — "iltimos yangilanib oling" deb Telegram'ga yozish.

Go 1.21 buni tilning o'ziga qurdi. `go.mod` faylida shunday qator bo'lishi mumkin:

```
go 1.25.0

toolchain go1.25.3
```

Agar sizda 1.24 o'rnatilgan bo'lsa va loyiha 1.25.3 ni talab qilsa, `go build` **avtomatik ravishda** kerakli toolchain'ni yuklab oladi va shuni ishlatadi. Siz hech narsa qilmaysiz. Bu Node.js dagi `nvm` yoki Python'dagi `pyenv` ni ortiqcha qiladi.

```bash
go env GOTOOLCHAIN
```

```
auto
```

`auto` — bu standart qiymat, avtomatik yuklab olishga ruxsat beradi. Agar buni xohlamasangiz, `go env -w GOTOOLCHAIN=local` deb qo'ying: unda Go faqat o'rnatilgan versiyani ishlatadi va yetmasa xato beradi.

> **🔧 Kapot ostida**
>
> `go build` ni ikkinchi marta ishga tushirsangiz nima uchun deyarli bir zumda tugaydi?
>
> Go har bir kompilyatsiya birligi uchun **action ID** hisoblaydi — bu manba kodi, kompilyator versiyasi, build flaglari, bog'liqliklarning natijalari va maqsadli platformadan olingan xesh. Bu xeshni `$GOCACHE` da izlaydi. Topilsa — kompilyatsiya umuman qilinmaydi, tayyor obyekt fayli keshdan olinadi.
>
> Aynan shu mexanizm test natijalarini ham keshlaydi. `go test ./...` ni o'zgarishsiz ikki marta ishga tushiring:
>
> ```
> ok    github.com/you/tezyetkaz/order   0.312s
> ok    github.com/you/tezyetkaz/order   (cached)
> ```
>
> Keshni chetlab o'tish kerak bo'lsa — `go test -count=1 ./...`. Bu `-count` ni 1 ga o'rnatadi va keshni bekor qiladi (ha, biroz g'alati usul, lekin rasmiy usul shu).

### Kundalik ishlatiladigan buyruqlar

| Buyruq | Nima qiladi |
|---|---|
| `go run main.go` | Kompilyatsiya qiladi va darhol ishga tushiradi, fayl qoldirmaydi |
| `go build` | Binar fayl yaratadi joriy papkada |
| `go install` | Binar yaratib `$GOPATH/bin` ga qo'yadi |
| `go test ./...` | Barcha paketlardagi testlarni ishga tushiradi |
| `go fmt ./...` | Kodni standart uslubga keltiradi |
| `go vet ./...` | Kompilyator ko'rmaydigan shubhali joylarni topadi |
| `go mod tidy` | Ishlatilmagan bog'liqliklarni olib tashlaydi, yetishmaganini qo'shadi |
| `go doc net/http Server` | Terminalda dokumentatsiya ko'rsatadi |

Oxirgisi haqida alohida gap. `go doc` internetga chiqmaydi — u sizning diskingizdagi manba kodidan dokumentatsiyani o'qiydi. Samolyotda ham ishlaydi.

> *Go 1.25+ talab qiladi*

Go 1.25 da `go doc -http` qo'shildi: u lokal veb-server ko'taradi va dokumentatsiyani brauzerda pkg.go.dev ko'rinishida ochadi, sizning loyihangiz va uning barcha bog'liqliklari bilan birga.

```bash
go doc -http
```

### 📝 O'zingizni sinang

**Test**

1. `GOROOT` nimani ko'rsatadi?
   A) Loyihangiz papkasini
   B) Go o'rnatilgan papkani
   C) Yuklab olingan modullar keshini
   D) Binar fayllar papkasini

2. `go.mod` dagi `toolchain` qatori nima qiladi?
   A) Kompilyator flaglarini belgilaydi
   B) Kerakli Go versiyasini avtomatik yuklab olishga ruxsat beradi
   C) Linter sozlamasi
   D) Test tezligini oshiradi

3. Test natijalari keshini chetlab o'tish uchun qaysi flag ishlatiladi?
   A) `-no-cache`
   B) `-fresh`
   C) `-count=1`
   D) `-force`

4. `go run` va `go build` orasidagi asosiy farq nima?
   A) `go run` tezroq kompilyatsiya qiladi
   B) `go build` testlarni ham ishga tushiradi
   C) `go run` diskda binar fayl qoldirmaydi
   D) Farqi yo'q

5. Modullar rejimi qaysi versiyada standart bo'lib qoldi?
   A) 1.11
   B) 1.13
   C) 1.16
   D) 1.18

**Amaliy topshiriq**

1. Go'ni o'rnating va `go env` buyrug'ining to'liq chiqishini `docs/go-env.txt` fayliga saqlang: `go env > docs/go-env.txt`. `GOOS`, `GOARCH`, `CGO_ENABLED` qiymatlari nima ekanini toping.
2. `go doc strings Builder` va `go doc time Duration` buyruqlarini ishga tushiring. Keyin `go doc -all strings` ni ishlating va chiqishning uzunligini solishtiring.

**Mulohaza savollari**

1. `GOTOOLCHAIN=auto` internetdan avtomatik binar yuklab oladi. Bu xavfsizlik nuqtai nazaridan qanday xatarlarni tug'diradi va Go jamoasi buni qanday yumshatgan bo'lishi mumkin?
2. Kompilyatsiya keshi manba kodining xeshiga asoslangan. Agar siz faylni o'zgartirmasdan faqat modifikatsiya vaqtini o'zgartirsangiz (`touch main.go`), kesh ishlaydimi? Nima uchun bu muhim?
3. GOPATH davridan modullar davriga o'tish nima uchun bunchalik og'riqli bo'lgan deb o'ylaysiz? Ekotizimda katta o'zgarish kiritishning narxi nimadan iborat?

---

## 1.3 Birinchi dastur va uning anatomiyasi

Endi kod yozamiz. `tezyetkaz` papkasida `main.go` yarating:

```go
package main

import "fmt"

func main() {
	fmt.Println("TezYetkaz ishga tushdi")
}
```

Ishga tushiring:

```bash
go run main.go
```

```
TezYetkaz ishga tushdi
```

Uch qator kod, lekin har bir so'zning ma'nosi bor.

**`package main`** — har bir Go fayli qaysidir paketga tegishli. `main` alohida paket: kompilyator uni ko'rganda "bu ishga tushiriladigan dastur" deb tushunadi va binar fayl yasaydi. Boshqa har qanday nom (`order`, `courier`, `httpapi`) — bu kutubxona paketi, uni import qilish mumkin, lekin o'zi ishga tushmaydi.

**`import "fmt"`** — `fmt` (formatting deb o'qiladi) standart kutubxonaning matn kiritish-chiqarish paketi. Go'da import yo'llari — bu satrlar, va tashqi paketlar uchun ular URL ko'rinishida bo'ladi: `github.com/google/uuid`.

**`func main()`** — dasturning kirish nuqtasi. `main` paketidagi `main` funksiyasi. Argument qabul qilmaydi, hech narsa qaytarmaydi. U tugagan zahoti dastur to'xtaydi — hatto boshqa goroutine'lar ishlab turgan bo'lsa ham (buni Modul 6 da chuqurroq ko'ramiz).

**`fmt.Println`** — bosh harf bilan boshlangan. Go'da eksport qoidasi ajoyib darajada sodda: **identifikator bosh harf bilan boshlansa — u paketdan tashqarida ko'rinadi, kichik harf bilan boshlansa — yo'q.** `public`, `private`, `protected` kalit so'zlari yo'q. Faqat harf registri.

Endi ozgina boyitamiz:

```go
package main

import (
	"fmt"
	"runtime"
	"time"
)

func main() {
	ishgaTushganVaqt := time.Now()

	fmt.Println("TezYetkaz API")
	fmt.Println("Go versiyasi:", runtime.Version())
	fmt.Println("Platforma:", runtime.GOOS, "/", runtime.GOARCH)
	fmt.Println("CPU yadrolari:", runtime.NumCPU())
	fmt.Printf("Ishga tushish vaqti: %s\n", ishgaTushganVaqt.Format("2006-01-02 15:04:05"))
}
```

```
TezYetkaz API
Go versiyasi: go1.25.0
Platforma: linux / amd64
CPU yadrolari: 8
Ishga tushish vaqti: 2026-08-15 14:23:07
```

Bu yerda ikkita narsa e'tiborni tortadi.

Birinchisi — `:=`. Bu **qisqa e'lon operatori** (short variable declaration). `var ishgaTushganVaqt time.Time = time.Now()` yozish o'rniga shunchaki `:=` yozasiz, kompilyator tipni o'ngdagi ifodadan o'zi aniqlaydi. Faqat funksiya ichida ishlaydi.

Ikkinchisi — o'sha g'alati `"2006-01-02 15:04:05"`. Bu tasodifiy sana emas. Go'da vaqt formati **namuna orqali** beriladi: siz aynan shu bir lahzani (`Jan 2 15:04:05 2006 MST`) qanday ko'rsatmoqchi bo'lsangiz, shunday yozasiz. Sababi — bu raqamlar tartib bilan ketadi: 1=oy, 2=kun, 3=soat, 4=daqiqa, 5=soniya, 6=yil, 7=vaqt zonasi. `%Y-%m-%d` kabi kodlarni yodlashdan ko'ra oson, deb hisoblashgan. Odatlanish uchun bir hafta ketadi.

> **⚠️ Amaliyotda**
>
> Yangi boshlaganlar eng ko'p qiladigan xato — sana formatini o'zicha yozish:
>
> ```go
> t.Format("YYYY-MM-DD")   // XATO
> ```
>
> Bu kompilyatsiya xatosi bermaydi. Panic ham bermaydi. U shunchaki so'zma-so'z `YYYY-MM-DD` deb chiqaradi — chunki Go bu belgilarni namuna sifatida tanimadi va literal matn deb qabul qildi.
>
> ```
> YYYY-MM-DD
> ```
>
> Bir startapda buyurtma cheklari shu tarzda bosilib chiqib, mijozlar hammasida sana o'rniga `YYYY-MM-DD` yozuvini ko'rishgan. Test qilishmagan, chunki "sana formatlash — bu shunchaki string, unda xato bo'lmaydi" deb o'ylashgan.
>
> Doim `time.RFC3339` kabi tayyor konstantalardan foydalaning yoki formatni test bilan qoplang.

### `go build` va binar fayl

```bash
go build -o tezyetkaz
ls -lh tezyetkaz
```

```
-rwxr-xr-x 1 user user 2.1M Aug 15 14:25 tezyetkaz
```

2 megabayt. "Hello world uchun ko'pmi?" — ha, ko'p. Lekin bu faylning ichida Go runtime (scheduler, garbage collector, xotira allokatori) va ishlatilgan barcha standart kutubxona kodi bor. Bu faylni ishlab chiqarish serveriga ko'chirsangiz, u yerda Go o'rnatilgan bo'lishi shart emas. `libc` ham kerak emas (agar CGO o'chirilgan bo'lsa). Bu — Go'ning deploy borasidagi eng katta afzalligi.

Kichraytirish mumkin:

```bash
go build -ldflags="-s -w" -o tezyetkaz
```

`-s` symbol jadvalini, `-w` DWARF debug ma'lumotini olib tashlaydi. Hajm 30% ga kamayadi, lekin stack trace'lardagi ma'lumot ham kamayadi — production'da bu savdoni ehtiyotkorlik bilan qiling.

Boshqa platforma uchun qurish esa bir qatorlik ish:

```bash
GOOS=linux GOARCH=arm64 go build -o tezyetkaz-arm64
```

macOS'dagi noutbukda o'tirib, Linux ARM serveri uchun binar yasadingiz. Docker kerak emas, cross-compiler toolchain o'rnatish kerak emas.

### 📝 O'zingizni sinang

**Test**

1. Go'da identifikator paketdan tashqarida ko'rinishi uchun nima qilish kerak?
   A) `export` kalit so'zini yozish
   B) `public` deb belgilash
   C) Bosh harf bilan boshlash
   D) `.go` faylni maxsus papkaga qo'yish

2. `:=` operatori qayerda ishlatilishi mumkin?
   A) Faqat paket darajasida
   B) Faqat funksiya ichida
   C) Ikkalasida ham
   D) Faqat `main` funksiyasida

3. `time.Format("2006-01-02")` dagi raqamlar nimani anglatadi?
   A) Tasodifiy tanlangan namuna sana
   B) Go tug'ilgan sana
   C) Format elementlarining tartib raqamlari asosidagi namuna
   D) Unix timestamp

4. `GOOS=windows GOARCH=amd64 go build` nima qiladi?
   A) Windows'da ishlash uchun binar yasaydi
   B) Xato beradi, chunki Linux'da Windows uchun qurib bo'lmaydi
   C) Windows virtual mashinasini ishga tushiradi
   D) Faqat sintaksisni tekshiradi

5. `package main` ning boshqa paket nomlaridan farqi nima?
   A) Undan boshqa paketlarni import qilib bo'lmaydi
   B) Kompilyator undan ishga tushadigan binar yasaydi
   C) Uni test qilib bo'lmaydi
   D) Farqi yo'q, shunchaki kelishuv

**Amaliy topshiriq**

1. `main.go` ni shunday o'zgartiring: dastur ishga tushganda TezYetkaz xizmatining nomi, versiyasi (`v0.1.0`), ishga tushgan vaqti RFC3339 formatida va ishlab turgan platformasi chiqsin. Versiya raqamini alohida konstantada saqlang.
2. Loyihani uchta platforma uchun quring: `linux/amd64`, `darwin/arm64`, `windows/amd64`. Uchta binarning hajmini solishtiring va `docs/build-sizes.md` da jadval qilib yozing. Keyin `-ldflags="-s -w"` bilan qayta quring va farqni o'sha jadvalga qo'shing.

**Mulohaza savollari**

1. Go binar fayli 2 MB. Xuddi shu vazifani bajaradigan C dasturi 20 KB bo'lishi mumkin. Bu farq nimadan? Va qaysi holatlarda bu farq muhim, qaysilarida umuman ahamiyatsiz?
2. Eksport qoidasi harf registriga bog'langan. Bu yechimning afzalligi va kamchiligi nimada? Masalan, `HTTPServer` va `httpServer` nomlari bilan ishlaganda qanday noqulaylik tug'ilishi mumkin?
3. Cross-compilation Go'da nima uchun bunchalik oson? Bu qanday cheklovlar evaziga qo'lga kiritilgan deb o'ylaysiz?

---

## 1.4 Modullar: loyihaning pasporti

Mahallada har bir hovlining daftari bor: kim yashaydi, qachon ko'chib kelgan, qaysi xonadonga tegishli. Kimdir mehmonga kelsa, daftarga yoziladi. Go modullari — loyihangizning ana shunday daftari: kim (`module` nomi), qaysi Go versiyasi bilan (`go`), va qaysi begona kodlar ichkariga kiritilgan (`require`).

Modul yaratamiz:

```bash
cd tezyetkaz
go mod init github.com/username/tezyetkaz
```

```
go: creating new go.mod: module github.com/username/tezyetkaz
go: to add module requirements and sums:
	go mod tidy
```

`go.mod` fayli paydo bo'ldi:

```
module github.com/username/tezyetkaz

go 1.25.0
```

**Modul nomi nima uchun URL ko'rinishida?** Chunki agar kimdir sizning paketingizni ishlatmoqchi bo'lsa, Go uni aynan shu manzildan yuklab oladi. Loyihangiz hech qachon ochiq bo'lmasa ham, shu konventsiyaga rioya qiling — nomlar to'qnashuvining oldini oladi va keyinchalik ochiq qilmoqchi bo'lsangiz, hech narsani o'zgartirish kerak bo'lmaydi.

Endi tashqi kutubxona qo'shamiz. TezYetkaz'da har bir buyurtmaga noyob ID kerak bo'ladi:

```bash
go get github.com/google/uuid
```

```
go: downloading github.com/google/uuid v1.6.0
go: added github.com/google/uuid v1.6.0
```

`go.mod` o'zgardi:

```
module github.com/username/tezyetkaz

go 1.25.0

require github.com/google/uuid v1.6.0
```

Va yangi fayl paydo bo'ldi — `go.sum`:

```
github.com/google/uuid v1.6.0 h1:NIvaJDMOsjHA8n1jAhLSgzrAzy1Hgr+hNrb57e+94F0=
github.com/google/uuid v1.6.0/go.mod h1:TIyPZe4MgqvfeYDBFedMoGGpEw/LqOeaOT+nhxU+yHo=
```

Bu — kriptografik nazorat summalari. Har safar modul yuklanganda, uning SHA-256 xeshi shu ro'yxatdagi bilan solishtiriladi. Mos kelmasa — build to'xtaydi. Ya'ni kimdir GitHub'dagi tegni jimgina almashtirib qo'ysa, siz buni darhol bilasiz.

> **🔧 Kapot ostida**
>
> `go get` qilganingizda nima sodir bo'ladi? Zanjir shunday:
>
> 1. Go `GOPROXY` ga so'rov yuboradi. Standart qiymati `https://proxy.golang.org,direct` — ya'ni avval Google'ning proksi-serveriga, u topmasa to'g'ridan-to'g'ri manbaga (GitHub).
> 2. Proksi modulning `.zip` faylini va `.info` metama'lumotini qaytaradi. **Muhimi:** proksi modullarni abadiy saqlaydi. GitHub'dagi repozitoriy o'chirib tashlansa ham, sizning build'ingiz ishlashda davom etadi. `left-pad` fojiasi Go'da takrorlanmaydi.
> 3. Yuklangan zipning xeshi hisoblanadi va `GOSUMDB` (`sum.golang.org`) — global, faqat qo'shiladigan (append-only) shaffof jurnal — bilan tekshiriladi. Bu jurnalga bir marta yozilgan xeshni o'zgartirib bo'lmaydi.
> 4. Zip `$GOMODCACHE` ga ochiladi, `go.sum` ga xeshlar yoziladi.
>
> Ichki, yopiq kutubxonalar bilan ishlasangiz, `GOPRIVATE=github.com/kompaniya/*` deb qo'ying — u holda bu modullar proksi va sumdb'ni chetlab o'tadi.

### Versiya tanlash: MVS

Go bog'liqliklar versiyasini boshqa ekotizimlardan tubdan farqli tanlaydi. npm yoki Cargo "mos keladigan eng yangi versiyani" oladi. Go **Minimal Version Selection** (MVS) ishlatadi: **talab qilingan versiyalarning eng kattasi, undan yuqorisi emas.**

Misol: sizning loyihangiz `uuid v1.3.0` ni talab qiladi, ishlatayotgan kutubxonangiz `uuid v1.6.0` ni. Go `v1.6.0` ni oladi — chunki bu ikkalasining talabini qondiradigan eng past versiya. `v1.7.0` chiqqan bo'lsa ham, u olinmaydi.

Natija: **bugungi build ertaga ham xuddi shunday bo'ladi.** `go.mod` ni o'zgartirmasangiz, ishlatilgan versiyalar hech qachon o'z-o'zidan siljimaydi. `package-lock.json` kabi qo'shimcha fayl kerak emas — `go.mod` ning o'zi lock fayl.

### `go mod tidy`

Bu buyruqni odat qiling:

```bash
go mod tidy
```

U kodingizni skanerdan o'tkazadi, `require` ro'yxatini haqiqiy importlarga moslaydi: ortiqchasini o'chiradi, yetishmayotganini qo'shadi, `go.sum` ni tozalaydi. Har bir commit'dan oldin ishga tushiring.

> *Go 1.24+ talab qiladi*

Go 1.24 da `go.mod` ga `tool` direktivasi qo'shildi. Ilgari `golangci-lint`, `mockgen`, `protoc-gen-go` kabi vositalarni loyihaga bog'lash uchun `tools.go` degan soxta fayl yozib, ichiga `_` bilan import qilish kerak edi — hiyla, lekin barcha shunday qilardi. Endi rasmiy yo'l bor:

```bash
go get -tool go.uber.org/mock/mockgen
```

`go.mod` da:

```
tool go.uber.org/mock/mockgen
```

Ishlatish:

```bash
go tool mockgen -source=order/repo.go
```

Vosita loyiha bilan birga versiyalanadi, jamoadagi hamma bir xil versiyani ishlatadi, `tools.go` hiylasi tarixga aylandi.

### 📝 O'zingizni sinang

**Test**

1. `go.sum` fayli nima uchun kerak?
   A) Bog'liqliklar ro'yxatini saqlash
   B) Modullarning kriptografik xeshlarini saqlab, ularning o'zgarmaganini tekshirish
   C) Kompilyatsiya keshini saqlash
   D) Versiya tarixini yuritish

2. Minimal Version Selection nima qiladi?
   A) Eng yangi mos versiyani tanlaydi
   B) Eng eski versiyani tanlaydi
   C) Talab qilingan versiyalarning eng kattasini tanlaydi, undan yuqorisini emas
   D) Tasodifiy tanlaydi

3. `GOPRIVATE` o'zgaruvchisi nima uchun ishlatiladi?
   A) Kodni shifrlash uchun
   B) Ichki modullarni proksi va sumdb'ni chetlab o'tishga majburlash uchun
   C) Parolni saqlash uchun
   D) Xususiy kalitlarni boshqarish uchun

4. Go 1.24 dagi `tool` direktivasi qaysi eski hiylani almashtirdi?
   A) `vendor/` papkasi
   B) `tools.go` fayli
   C) `Makefile`
   D) `//go:generate`

5. `go mod tidy` nima qilmaydi?
   A) Ishlatilmagan bog'liqliklarni olib tashlash
   B) Yetishmayotgan bog'liqliklarni qo'shish
   C) Kodni formatlash
   D) `go.sum` ni tozalash

**Amaliy topshiriq**

1. TezYetkaz modulini yarating va `github.com/google/uuid` ni qo'shing. Buyurtma uchun ID generatsiya qiluvchi dastur yozing: dastur 5 ta UUID chiqarsin, har biri oldiga `ORD-` prefiksi bilan. `go.mod` va `go.sum` fayllarini ochib ko'ring.
2. `go get github.com/google/uuid@v1.3.0` bilan versiyani orqaga qaytaring, keyin `go get github.com/google/uuid@latest` bilan yangilang. Har bosqichda `go.mod` va `go.sum` qanday o'zgarayotganini kuzating va `docs/modules.md` da yozib boring.

**Mulohaza savollari**

1. proxy.golang.org modullarni abadiy saqlaydi — hatto muallif o'chirsa ham. Bu qanday muammolarni yechadi va qanday muammolarni tug'diradi? (Masalan, kod tasodifan sirni oshkor qilgan bo'lsa nima bo'ladi?)
2. MVS "eng yangi versiyani olmaslik" tamoyiliga asoslangan. Bu xavfsizlik yamoqlari (security patch) nuqtai nazaridan qanday xatarni tug'diradi va uni qanday boshqarish kerak?
3. Modul nomi URL ko'rinishida bo'lishi majburiy emas, lekin barcha shunday qiladi. Agar `tezyetkaz` deb nomlab qo'ysangiz, kelajakda qanday muammoga duch kelishingiz mumkin?

---

## 1.5 TezYetkaz: birinchi HTTP endpoint

Endi eng qiziq qismi. Go'da HTTP xizmat yozish uchun **hech qanday framework kerak emas** — standart kutubxonaning `net/http` paketi to'liq yetarli, va u production'da yuk ostida ishlashga mo'ljallangan.

`main.go` ni to'liq almashtiring:

```go
package main

import (
	"encoding/json"
	"log"
	"net/http"
	"time"
)

const version = "v0.1.0"

// Order — TezYetkaz tizimidagi bitta buyurtma.
type Order struct {
	ID        string    `json:"id"`
	Customer  string    `json:"customer"`
	Merchant  string    `json:"merchant"`
	Total     int64     `json:"total_tiyin"`
	Status    string    `json:"status"`
	CreatedAt time.Time `json:"created_at"`
}

func main() {
	mux := http.NewServeMux()

	mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(map[string]string{
			"status":  "ok",
			"version": version,
		})
	})

	mux.HandleFunc("GET /orders/{id}", func(w http.ResponseWriter, r *http.Request) {
		id := r.PathValue("id")

		order := Order{
			ID:        id,
			Customer:  "Anvar Rasulov",
			Merchant:  "Osh Markazi",
			Total:     4500000,
			Status:    "yetkazilmoqda",
			CreatedAt: time.Now(),
		}

		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(order)
	})

	log.Println("TezYetkaz", version, "— :8080 portida tinglayapti")
	if err := http.ListenAndServe(":8080", mux); err != nil {
		log.Fatal(err)
	}
}
```

Ishga tushiring:

```bash
go run main.go
```

```
2026/08/15 14:31:02 TezYetkaz v0.1.0 — :8080 portida tinglayapti
```

Boshqa terminalda:

```bash
curl -s localhost:8080/health
```

```json
{"status":"ok","version":"v0.1.0"}
```

```bash
curl -s localhost:8080/orders/ORD-7781
```

```json
{"id":"ORD-7781","customer":"Anvar Rasulov","merchant":"Osh Markazi","total_tiyin":4500000,"status":"yetkazilmoqda","created_at":"2026-08-15T14:31:19.442Z"}
```

Yetmish qatordan kam kodda ishlaydigan JSON API. Endi buni bo'laklab ko'ramiz.

### Struct teglari

```go
Total int64 `json:"total_tiyin"`
```

Maydondan keyingi teskari qo'shtirnoq ichidagi matn — **struct tag**. Bu metama'lumot: `encoding/json` paketi uni o'qib, maydonni JSON'da qanday nomlashni biladi. Tegsiz bo'lsa, maydon nomi qanday bo'lsa shunday (`Total`) chiqadi — bu esa JSON konventsiyasiga (`snake_case` yoki `camelCase`) to'g'ri kelmaydi.

**Pulni `int64` da tiyinda saqlaganimizga e'tibor bering.** `float64` da so'mda saqlash — moliyaviy tizimlardagi klassik xato. `0.1 + 0.2 != 0.3` muammosi haqiqiy va u haqiqiy pulni yo'qotadi. 45 000 so'm = 4 500 000 tiyin, butun son, hech qanday yaxlitlash xatosi yo'q.

### Yangi routing — Go 1.22 ning eng foydali sovg'asi

> *Go 1.22+ talab qiladi*

Mana bu qatorga diqqat qiling:

```go
mux.HandleFunc("GET /orders/{id}", handler)
```

Go 1.22 gacha bu ishlamasdi. Eski `ServeMux` faqat prefiks bo'yicha moslashtira olardi — metodni ham, yo'ldagi parametrni ham tushunmasdi. Shuning uchun hamma `gorilla/mux`, `chi` yoki `gin` o'rnatardi.

Eski usulda shu kod shunday ko'rinardi:

```go
// Go 1.21 va undan pastda — eski uslub
mux.HandleFunc("/orders/", func(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}
	id := strings.TrimPrefix(r.URL.Path, "/orders/")
	if id == "" || strings.Contains(id, "/") {
		http.NotFound(w, r)
		return
	}
	// ...
})
```

O'n qator boilerplate, har bir handler'da takrorlanadi, va har birida xato qilish imkoni bor. Go 1.22 buni bitta satrga siqdi. Endi ko'pchilik loyihalar uchun tashqi router umuman kerak emas.

Yangi `ServeMux` nimalarni qo'llaydi:

| Namuna | Ma'nosi |
|---|---|
| `GET /orders/{id}` | Faqat GET, `{id}` ni `r.PathValue("id")` orqali olish |
| `POST /orders` | Faqat POST |
| `/orders/{id}/items/{itemID}` | Bir nechta parametr, har qanday metod |
| `GET /static/{path...}` | Qolgan butun yo'lni ushlaydi (wildcard) |
| `GET /orders/{$}` | Aynan `/orders/` — prefiks emas, to'liq moslik |

> **🔧 Kapot ostida**
>
> Yangi `ServeMux` namunalarni qanday saralaydi? Qoida — **eng aniq (specific) namuna g'olib**, ro'yxatdagi tartib ahamiyatsiz.
>
> Ikkita namuna bir xil so'rovga mos kelsa, biri ikkinchisidan aniqroq bo'lsa (ya'ni birinchisi mos keladigan barcha so'rovlar to'plami ikkinchisining ichki to'plami bo'lsa), aniqrog'i tanlanadi. `GET /orders/{id}` va `/orders/{id}` ikkalasi ham GET so'rovga mos, lekin birinchisi aniqroq — metod belgilangan.
>
> Agar ikkita namuna bir-birini qamramasa, lekin kesishsa — masalan `/a/{x}/c` va `/a/b/{y}` `/a/b/c` da to'qnashadi — `ServeMux` ro'yxatdan o'tkazish paytida **panic qiladi**. Bu ataylab: bunday holatda "qaysi biri to'g'ri" degan savolga aniq javob yo'q, shuning uchun Go sizni darhol ogohlantiradi. Ishga tushishda yiqilish, production'da tushunarsiz 404 olishdan yaxshiroq.

### `log.Fatal` haqida ogohlantirish

```go
if err := http.ListenAndServe(":8080", mux); err != nil {
	log.Fatal(err)
}
```

`log.Fatal` — xabarni yozadi va `os.Exit(1)` chaqiradi. **`os.Exit` esa `defer` larni bajarmaydi.** Ya'ni ochiq fayllar yopilmaydi, DB ulanishlari uzilmaydi, buferlar tozalanmaydi. `main` funksiyasining eng oxirida — mayli. Kutubxona kodida yoki biror handler ichida — hech qachon. Modul 9 da buni to'g'ri graceful shutdown bilan almashtiramiz.

### 📝 O'zingizni sinang

**Test**

1. Struct tag `json:"total_tiyin"` nima qiladi?
   A) Maydon tipini o'zgartiradi
   B) JSON serializatsiyada maydon nomini belgilaydi
   C) Maydonni majburiy qiladi
   D) Maydonni validatsiya qiladi

2. Pul summasini saqlash uchun qaysi yondashuv to'g'ri?
   A) `float64` da so'mda
   B) `int64` da tiyinda
   C) `string` da
   D) `float32` da tiyinda

3. `GET /orders/{$}` namunasi nimaga mos keladi?
   A) Har qanday `/orders/...` yo'liga
   B) Aynan `/orders/` yo'liga
   C) Faqat `/orders` (slashsiz)
   D) `{$}` degan literal yo'lga

4. Ikkita `ServeMux` namunasi kesishsa, lekin biri ikkinchisini qamramasa, nima bo'ladi?
   A) Birinchi ro'yxatga olingani ishlaydi
   B) Oxirgisi ishlaydi
   C) `ServeMux` panic qiladi
   D) 404 qaytariladi

5. `log.Fatal` ning xavfli tomoni nima?
   A) Sekin ishlaydi
   B) `defer` larni bajarmaydi
   C) Xabarni yozmaydi
   D) Faqat `main` da ishlaydi

**Amaliy topshiriq**

1. TezYetkaz'ga uchta yangi endpoint qo'shing: `GET /couriers/{id}` (kuryer ma'lumotini qaytarsin), `GET /merchants/{id}` (do'kon ma'lumoti) va `GET /version` (faqat versiya matni, JSON emas). Har biri uchun mos `Courier` va `Merchant` struct'larini yozing, struct teglari bilan.
2. `GET /orders/{id}/items/{itemID}` endpoint'ini qo'shing va u ikkala parametrni ham JSON'da qaytarsin. Keyin ataylab to'qnashadigan ikkita namuna yozib ko'ring (masalan `/orders/{id}/items/{itemID}` va `/orders/{a}/{b}/{c}`) va dastur ishga tushganda nima bo'lishini kuzating.

**Mulohaza savollari**

1. Go 1.22 gacha deyarli har bir loyiha tashqi router o'rnatardi. Standart kutubxonaga bunday imkoniyat kech qo'shilishining sababi nima bo'lishi mumkin? Standart kutubxonaga narsa qo'shishning narxi nimadan iborat?
2. `ServeMux` to'qnashuvda panic qiladi — ya'ni dastur ishga tushmaydi. Muqobil yechim "birinchi mos kelgan namunani ishlat" bo'lishi mumkin edi. Nima uchun panic yaxshiroq tanlov deb hisoblaysiz?
3. Pulni `int64` tiyinda saqlash 92 kvintillion tiyingacha yetadi. Qaysi holatlarda bu ham yetmay qolishi mumkin va unda nima qilinadi?

---

## 1.6 Formatlash, `go vet` va Go falsafasi

Boshqa tillar jamoalarida bitmas-tuganmas bahs bor: tab yoki probel? Qavs qaysi qatorda? Qator uzunligi 80 mi, 120 mi? Bu bahslarga sarflangan vaqtni jamlasa, bir nechta yaxshi mahsulot yozish mumkin edi.

Go'da bu bahs birinchi kunning o'zida yopildi. **Yagona to'g'ri format bor va uni `gofmt` belgilaydi.** Tab bilan chekinish, qavs shu qatorda, va tamom. Sizning fikringiz so'ralmaydi.

```bash
go fmt ./...
```

Ko'p muharrirlar (VS Code + Go extension, GoLand) buni faylni saqlaganingizda avtomatik qiladi. Yoqib qo'ying va shu haqda boshqa o'ylamang.

Bu qaror boshida g'alati tuyuladi. Bir hafta o'tgach — ozodlik kabi tuyuladi. Chunki har qanday Go kodi — sizniki, hamkasbingizniki, GitHub'dagi begona loyihaniki — bir xil ko'rinadi. Ko'zingiz forma emas, mazmunni o'qishga o'rganadi. Code review'da "bu yerda probel qo'shing" degan izoh butunlay yo'qoladi.

### `go vet` — kompilyator ko'rmaydigan xatolar

Kompilyator tipni tekshiradi, lekin mantiqiy g'alizlikni ko'rmaydi. `go vet` ana shu bo'shliqni to'ldiradi:

```go
package main

import "fmt"

func main() {
	buyurtmaSoni := 42
	fmt.Printf("Buyurtmalar: %s\n", buyurtmaSoni)
}
```

Bu kod muvaffaqiyatli kompilyatsiya bo'ladi. Ishga tushirilganda esa:

```
Buyurtmalar: %!s(int=42)
```

Xato yo'q, panic yo'q — shunchaki noto'g'ri chiqish. Endi:

```bash
go vet ./...
```

```
./main.go:7:2: fmt.Printf format %s has arg buyurtmaSoni of wrong type int
```

`go test` ni ishga tushirganingizda `vet` ning bir qismi avtomatik ishlaydi. Lekin CI'da alohida qadam qilib qo'shish odat qiling.

`vet` topadigan boshqa narsalar: unreachable kod, o'zi-o'ziga tayinlash (`x = x`), `sync.Mutex` ni nusxalash (bu jimgina buziladigan dahshatli xato), noto'g'ri struct teglari, `defer` ichidagi shubhali `Close()`.

> **⚠️ Amaliyotda**
>
> Bir jamoada `%v` ni hamma joyda ishlatish odat bo'lgan edi — "universal, xato qilib bo'lmaydi" deb. Bir kuni logda mijoz raqamlari `%v` bilan chiqarilib, `*string` pointer'i berilgan bo'lib qoldi. Logda `0xc000123456` degan manzillar paydo bo'ldi.
>
> Uch oy davomida hech kim sezmadi, chunki loglarga hech kim qaramasdi. Sezishdi — mijoz shikoyat qilib, "mening buyurtmam qayerda" deganda, va support xodimi logdan hech narsa topa olmaganda.
>
> `%v` xato bermaydi degani — u to'g'ri deganini anglatmaydi. `go vet` bunday holatda ham jim turadi, chunki `%v` texnik jihatdan har qanday tipni qabul qiladi. Yagona himoya — pointer'ni log qilishdan oldin dereferens qilish odati va logda haqiqatan foydali ma'lumot borligini vaqti-vaqti bilan tekshirib turish.

### Go falsafasi: nima yo'q va nega

Go'da bir qancha narsa **ataylab** yo'q. Boshqa tildan kelgan odam buni birinchi haftada kamchilik deb qabul qiladi.

**Klasslar va meros yo'q.** Struct va interfeys bor. Kompozitsiya merosdan afzal deb hisoblanadi — va o'n yillik amaliyot buni tasdiqladi: chuqur meros ierarxiyalari qo'llab-quvvatlanishi eng qiyin kod turlaridan biri.

**Istisnolar (exceptions) yo'q.** Xato oddiy qiymat sifatida qaytariladi. Bu kodni gapiruvchan qiladi (`if err != nil` ni ming marta yozasiz), lekin har bir xato qayerda paydo bo'lganini va kim uni ushlaganini ko'rib turasiz. Yashirin `try/catch` orqali sakrash yo'q.

**Ternary operator yo'q.** `a ? b : c` o'rniga to'liq `if`. Sabab: ternary'lar ichma-ich joylashib, o'qib bo'lmaydigan holga keladi.

**Funksiya overloading yo'q.** `Print`, `Printf`, `Println` — uchta alohida nom. Chunki bir nomdagi o'nta funksiyadan qaysi biri chaqirilayotganini aniqlash — kompilyator uchun ham, o'quvchi uchun ham qo'shimcha yuk.

Ushbu ro'yxat "Go zaif til" degani emas. Bu — **kod o'qish yozishdan ko'ra ko'proq marta sodir bo'ladi** degan tamoyilning natijasi. Katta jamoada, uzoq yashaydigan loyihada, bu savdo o'zini oqlaydi.

Rob Pike'ning mashhur gapi bor: *"Aniqlik yashirin abstraksiyadan yaxshiroq."* Go kodini o'qiyotganda deyarli har doim nima sodir bo'layotganini ko'rib turasiz. Sehr yo'q.

### 📝 O'zingizni sinang

**Test**

1. `gofmt` sozlanadimi?
   A) Ha, `.gofmt.yaml` fayli orqali
   B) Ha, flaglar bilan
   C) Yo'q, yagona standart format bor
   D) Faqat chekinish belgisini o'zgartirish mumkin

2. `fmt.Printf("%s", 42)` nima chiqaradi?
   A) `42`
   B) Kompilyatsiya xatosi
   C) `%!s(int=42)`
   D) Panic

3. `go vet` quyidagilardan qaysi birini topa olmaydi?
   A) Noto'g'ri `Printf` formati
   B) `sync.Mutex` nusxalanishi
   C) Nil pointer dereference runtime'da
   D) Noto'g'ri struct tegi

4. Go'da xatolar qanday qaytariladi?
   A) Exception tashlash orqali
   B) Oddiy qiymat sifatida, odatda oxirgi qaytish qiymati
   C) Global o'zgaruvchi orqali
   D) Callback funksiya orqali

5. Nima uchun Go'da funksiya overloading yo'q?
   A) Kompilyatorni yozish qiyin bo'lgani uchun
   B) Kod o'qish va kompilyatsiyani soddalashtirish uchun
   C) Xotira tejash uchun
   D) Tarixiy sabab, keyinchalik qo'shiladi

**Amaliy topshiriq**

1. `main.go` faylini ataylab buzing: chekinishlarni olib tashlang, qatorlarni birlashtiring, ortiqcha bo'sh qatorlar qo'shing. Keyin `gofmt -d main.go` bilan farqni ko'ring (`-d` diff ko'rsatadi, faylni o'zgartirmaydi), so'ng `go fmt` bilan tuzating.
2. TezYetkaz kodiga ataylab uchta `go vet` topadigan xato kiritng: noto'g'ri `Printf` formati, ishlatilmagan natija, va noto'g'ri struct tegi (masalan `json:id` — qo'shtirnoqsiz). `go vet ./...` chiqishini `docs/vet-output.txt` ga saqlang, keyin hammasini tuzating.

**Mulohaza savollari**

1. Yagona majburiy format — bu dasturchining erkinligini cheklash. Bu chеklov qaysi holatlarda foyda keltiradi va qachon halaqit berishi mumkin?
2. `if err != nil` ni har uch qatorda yozish Go'ning eng ko'p tanqid qilinadigan tomoni. Sizningcha, bu haqiqiy muammomi yoki odatlanish masalasimi? Muqobil yechimlar (exception, `Result` tipi, `?` operatori) qanday narxga ega?
3. "Aniqlik yashirin abstraksiyadan yaxshiroq" tamoyili katta loyihalarda ko'p takrorlanadigan kodga olib keladi. Bu takrorlanishning narxi abstraksiyaning narxidan qachon oshib ketadi?

---

## Xulosa

- Go 2007-yilda Google'da uchta muammoni yechish uchun tug'ilgan: sekin kompilyatsiya, og'ir concurrency va tartibsiz bog'liqliklar. Uning har bir dizayn qarorini shu uchtalikning konteksti tushuntiradi.
- **Go 1 Compatibility Promise** — 1.x da yozilgan to'g'ri kod barcha keyingi 1.x versiyalarda ishlaydi. Bu va'da 2012-yildan beri buzilmagan va tilning barcha yangiliklari shu cheklov ostida qilingan.
- Toolchain bitta `go` buyrug'idan iborat: build, test, format, vet, dokumentatsiya, bog'liqliklar. Go 1.21 dan boshlab `go.mod` dagi `toolchain` qatori kerakli Go versiyasini avtomatik yuklab oladi — versiya menejeri kerak emas.
- Modullar (`go mod init`, `go get`, `go mod tidy`) bog'liqliklarni boshqaradi. `go.sum` xeshlar orqali yaxlitlikni himoya qiladi, MVS esa build'ning takrorlanuvchi bo'lishini kafolatlaydi. Go 1.24 dan `tool` direktivasi `tools.go` hiylasini almashtirdi.
- Eksport qoidasi harf registriga bog'langan: bosh harf — tashqarida ko'rinadi, kichik harf — yo'q. Boshqa kalit so'z yo'q.
- **Go 1.22 dagi yangi `ServeMux`** metod va yo'l parametrlarini qo'llaydi (`GET /orders/{id}`, `r.PathValue("id")`). Ko'p loyihalar uchun tashqi router endi keraksiz.
- `gofmt` yagona formatni majburlaydi, `go vet` kompilyator ko'rmaydigan mantiqiy g'alizliklarni topadi. Ikkalasini ham CI'ga qo'ying.
- Til ataylab kichik: meros yo'q, istisnolar yo'q, overloading yo'q. Bu — kod o'qish yozishdan ko'p marta sodir bo'ladi degan tamoyilning bahosi.

---

## 🏁 Modul yakuniy sinovi

**Test**

1. Go'ning yaratilishiga turtki bo'lgan asosiy muammolardan biri nima edi?
   A) Xotira sarfi
   B) Katta C++ loyihalarining sekin kompilyatsiyasi
   C) Sintaksisning murakkabligi
   D) Grafik interfeys yo'qligi

2. `$GOCACHE` nimani saqlaydi?
   A) Yuklab olingan modullarni
   B) Kompilyatsiya va test natijalarini
   C) Go'ning o'zini
   D) Loyiha manba kodini

3. `go build` ni CGO o'chirilgan holda qilsangiz, natijaviy binar nimaga bog'liq bo'ladi?
   A) `libc` ga
   B) Go runtime o'rnatilishiga
   C) Deyarli hech narsaga — statik bog'langan
   D) `$GOPATH` ga

4. Qaysi Go versiyasida modullar standart rejim bo'lib qoldi?
   A) 1.11
   B) 1.14
   C) 1.16
   D) 1.21

5. `mux.HandleFunc("GET /orders/{id}", h)` da `{id}` qiymatini qanday olasiz?
   A) `r.URL.Query().Get("id")`
   B) `r.PathValue("id")`
   C) `mux.Var(r, "id")`
   D) `r.Param("id")`

6. Minimal Version Selection'ning asosiy natijasi nima?
   A) Har doim eng yangi kutubxona ishlatiladi
   B) Build takrorlanuvchi bo'ladi — bugungi natija ertaga ham bir xil
   C) Xotira tejaladi
   D) Kompilyatsiya tezlashadi

7. `time.Format` uchun to'g'ri namuna qaysi?
   A) `"YYYY-MM-DD"`
   B) `"%Y-%m-%d"`
   C) `"2006-01-02"`
   D) `"yyyy/mm/dd"`

8. `log.Fatal` chaqirilganda nima bajarilmaydi?
   A) Xabar yozilishi
   B) `defer` qatoridagi funksiyalar
   C) Dasturdan chiqish
   D) Stderr'ga yozish

9. Go 1.24 da qo'shilgan `tool` direktivasi qayerda yoziladi?
   A) `main.go` da
   B) `go.mod` da
   C) `Makefile` da
   D) `.gitignore` da

10. `ServeMux` da ikkita namuna kesishib, biri ikkinchisini qamramasa, nima sodir bo'ladi?
    A) Birinchisi tanlanadi
    B) Panic
    C) 500 xatosi
    D) Ikkalasi ham chaqiriladi

**Mini-loyiha**

TezYetkaz xizmatining birinchi versiyasini to'liq quring:

1. `github.com/username/tezyetkaz` modulini yarating, `google/uuid` bog'liqligini qo'shing.
2. Uchta struct yozing: `Order` (ID, mijoz, do'kon, summa tiyinda, status, yaratilgan vaqt), `Courier` (ID, ism, telefon, transport turi, band-yo'qligi), `Merchant` (ID, nom, manzil, ish vaqti). Barchasida to'g'ri JSON teglari bo'lsin.
3. Quyidagi endpoint'larni yozing, hammasi Go 1.22 routing sintaksisida:
   - `GET /health` — status va versiya
   - `GET /orders/{id}` — bitta buyurtma
   - `GET /couriers/{id}` — bitta kuryer
   - `GET /merchants/{id}` — bitta do'kon
   - `GET /couriers` — kuryerlar ro'yxati (kodda 3–4 ta oldindan yozilgan kuryer bo'lsin)
4. Har bir so'rovga UUID orqali `X-Request-ID` sarlavhasini qo'shing.
5. Loyihani uchta platforma uchun quring va binarlarning hajmini `docs/build-sizes.md` da qayd eting.
6. `go vet ./...` toza o'tsin, `go fmt ./...` hech narsa o'zgartirmasin.

Tekshirish uchun: har bir endpoint'ni `curl` bilan chaqiring va javoblarni `docs/api-examples.md` fayliga yozib qo'ying. Bu fayl keyingi modullarda API qanday o'zgarayotganini kuzatish uchun asqotadi.
