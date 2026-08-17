# Go (Golang) — noldan professional darajagacha

Bu kurs Go tilini nol bilimdan boshlab, ishlab chiqarishda (production) mas'uliyat oladigan daraja­gacha olib chiqadi. Faqat sintaksis emas — **kapot ostida nima sodir bo'layotgani** ham bor: scheduler goroutine'larni qanday taqsimlaydi, garbage collector qachon ishga tushadi, slice `append` qilganda xotirada aslida nima bo'ladi.

Kursning alohida urg'usi — **Go versiyalari evolyutsiyasi**. Har bir modulda "bu narsa qaysi versiyada paydo bo'lgan va nima uchun qo'shilgan" degan izohlar bor, oxirgi modul esa to'liq 1.0 dan 1.26 gacha bo'lgan yo'lni bosib o'tadi. Sababi oddiy: internetdagi Go materiallarining yarmi 2019-yilda yozilgan va ular sizga `interface{}` yozishni, `for i := range` da o'zgaruvchini qo'lda ko'chirib olishni, `gorilla/mux` o'rnatishni o'rgatadi. Bularning uchalasi ham bugun eskirgan.

## Demo-loyiha: TezYetkaz

Butun kurs davomida bitta loyiha ustida ishlaymiz — **TezYetkaz**, Toshkent bo'ylab ovqat va tovar yetkazib beruvchi xizmatning backend API'si. Modul 1 da u bitta `main.go` fayldan iborat bo'ladi; Modul 9 ga borib, Docker'da ishlaydigan, testlari yashil, graceful shutdown qiladigan, PostgreSQL bilan gaplashadigan xizmatga aylanadi.

Domen shunday:

- **Mijoz** (`Customer`) buyurtma beradi
- **Restoran/do'kon** (`Merchant`) buyurtmani tayyorlaydi
- **Kuryer** (`Courier`) uni yetkazadi
- **Buyurtma** (`Order`) shu uchalasini bog'laydi va status bo'ylab harakatlanadi

Har bir moduldagi amaliy topshiriqlar shu loyihaning ustiga qo'shiladi. Ya'ni oxirida sizda o'zingiz yozgan, ishlaydigan xizmat qoladi — portfolio uchun ham, keyingi ish suhbatida gapirish uchun ham.

## Modullar

| # | Modul | Fayl |
|---|---|---|
| 01 | Go bilan tanishuv, toolchain va birinchi xizmat | [module-01-tanishuv.md](module-01-tanishuv.md) |
| 02 | Til asoslari: tiplar, funksiyalar, struct | [module-02-til-asoslari.md](module-02-til-asoslari.md) |
| 03 | Slice, map va string — ichki tuzilish | [module-03-slice-map-string.md](module-03-slice-map-string.md) |
| 04 | Interfeys, method va xatolar bilan ishlash | [module-04-interfeys-error.md](module-04-interfeys-error.md) |
| 05 | Generics va zamonaviy til imkoniyatlari | [module-05-generics.md](module-05-generics.md) |
| 06 | Concurrency: goroutine, channel, scheduler | [module-06-concurrency.md](module-06-concurrency.md) |
| 07 | Xotira, garbage collector va profiling | [module-07-xotira-gc.md](module-07-xotira-gc.md) |
| 08 | HTTP xizmat, standart kutubxona va context | [module-08-http-stdlib.md](module-08-http-stdlib.md) |
| 09 | Testing, loyiha tuzilishi va production | [module-09-testing-production.md](module-09-testing-production.md) |
| 10 | Go versiyalari xronikasi va keyingi qadam | [module-10-versiyalar.md](module-10-versiyalar.md) |

## Kimga mo'ljallangan

Dasturlashda umuman tajribasi yo'q odam ham bu kursni boshlashi mumkin — Modul 1 va 2 hech narsani bilishingizni talab qilmaydi. Boshqa tilda (PHP, Python, JavaScript, Java) yozgan bo'lsangiz, Modul 2 ni tez o'qib o'tib ketasiz, lekin Modul 3 dan tashlab ketmang: Go'da slice va map boshqa tillardagi massiv/lug'atdan jiddiy farq qiladi va aynan shu joyda ko'pchilik birinchi jiddiy xatosini qiladi.

Talab qilinadigan narsalar: terminal bilan minimal tanishlik (`cd`, `ls`, fayl yaratish), matn muharriri (VS Code + Go extension yoki GoLand), va internet — modullarni yuklab olish uchun.

## Qanday o'qish kerak

Bu kursni o'qib chiqib bo'lmaydi. Uni **yozib** chiqish kerak. Har bir kod bloki ishga tushiriladigan qilib yozilgan — nusxa ko'chirmang, qo'lda tering. Barmoq xotirasi ko'z xotirasidan kuchliroq.

Har bo'limning oxirida **📝 O'zingizni sinang** bloki bor: test savollari, amaliy topshiriq va mulohaza savollari. Modul oxirida esa **🏁 Modul yakuniy sinovi**.

Javoblar kursning hech joyida yo'q. Bu ataylab shunday. Test savolining javobini pastdan topib olsangiz, miyangiz uni izlashni to'xtatadi va siz hech narsa o'rganmaysiz. Javobni bilmoqchi bo'lsangiz — kod yozing va ishga tushiring. Go'da buning uchun ikki daqiqa yetadi, `go run main.go` va tamom. Aynan shu — Go'ni o'rganishning eng to'g'ri usuli.

Bir modulni bir kunda "yopib" qo'yishga urinmang. Realistik temp: haftasiga bir modul, kuniga bir soatdan. Modul 6 va 7 (concurrency va GC) sekinroq ketadi — bu normal, ular kursning eng og'ir joyi.

## Versiya haqida eslatma

Kurs **Go 1.25** ni asos qilib oladi va undan oldingi barcha muhim o'zgarishlarni qamrab oladi. Kodlar 1.21 va undan yuqorida ishlaydi; agar biror namuna aniq bir versiyani talab qilsa, kod ustida shunday belgi turadi:

> *Go 1.23+ talab qiladi*

Go 1.26 va undan keyingi relizlar haqidagi ma'lumot Modul 10 da bor, lekin har doim rasmiy manbani tekshirib turing: [go.dev/doc/devel/release](https://go.dev/doc/devel/release).

## Foydali havolalar

- Rasmiy dokumentatsiya: [go.dev/doc](https://go.dev/doc/)
- Standart kutubxona ma'lumotnomasi: [pkg.go.dev/std](https://pkg.go.dev/std)
- Effective Go: [go.dev/doc/effective_go](https://go.dev/doc/effective_go)
- Go Playground (brauzerda kod ishga tushirish): [go.dev/play](https://go.dev/play/)
- Reliz izohlari: [go.dev/doc/devel/release](https://go.dev/doc/devel/release)
