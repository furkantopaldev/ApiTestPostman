# API Test Case Listesi

Hazirlanma tarihi: 1 Aralik 2026 (Gun 2)
Durum: Taslak. "Gercek sonuc" ve "Durum" sutunlari testler calistirildikca (Gun 3-5) doldurulacak.

Kaynaklar: `endpoint-tablolari.md`, `api-uygunluk-analizi.md`, `Test_Case_Son_Surum.pdf`

## Kurallar

- Her test icin HTTP durum kodu + amaca uygun en az bir dogrulama yazilacak.
- Automation Exercise'te sonuc body'deki `responseCode` alaninda doner; HTTP status her durumda ayrica kaydedilecek (bkz. `gozlemler.md`, G-01).
- Restful Booker'da yalnizca kendi olusturdugum kayitlar degistirilir veya silinir.
- Test verisi her kosuda benzersiz uretilir (pre-request script); test sonunda olusturulan kayit silinir.
- Durum degerleri: Pass / Fail / Blocked. Ortam sorunu (servis erisilemez vb.) Blocked olarak kaydedilir; beklenen sonuc degistirilmez.

## Beklenen sonuc kaynagi

| Kod | Anlami |
|---|---|
| DOK | Resmi API dokumaninda acikca tanimli. |
| CIK | Dokumandan cikarim (dokumandaki ifade veya alan tanimlarindan turetildi). Gercek istekle teyit edilecek. |
| MAN | 2. haftadaki manuel case'in beklenen sonucundan alindi; API dokumaninda tanimli degil. |
| VAR | Test varsayimi. Dokumanda tanimli degil; yalnizca "islem gerceklesmemeli" beklenir. Donen kod ve mesaj gozlenip kaydedilir. Resmi gereksinim olarak sunulmaz. |

---

## 1. Automation Exercise (20 case)

Base URL: `{{baseUrl}}` = `https://automationexercise.com/api`

### 1.1 Pozitif (10)

| ID | Manuel case | Endpoint | Metot | On kosul | Test verisi | Beklenen sonuc | Kaynak | Gercek sonuc | Durum |
|---|---|---|---|---|---|---|---|---|---|
| AE-P01 | PROD-001 | /productsList | GET | - | - | responseCode 200; `products` bos olmayan bir dizi; her urunde id, name, price, brand, category alanlari var | DOK | Gun 3: HTTP 200, responseCode 200, products dizisi dolu, alan tipleri beklenenle ayni ; JSON Schema dogrulamasi gecti | Pass |
| AE-P02 | - | /brandsList | GET | - | - | responseCode 200; `brands` bos olmayan bir dizi | DOK | Gun 3: HTTP 200, responseCode 200, brands dizisi dolu | Pass |
| AE-P03 | PROD-003 | /searchProduct | POST | - | search_product=jeans | responseCode 200; listede Soft Stretch Jeans, Regular Fit Straight Jeans ve Grunt Blue Slim Fit Jeans var | DOK + MAN | Gun 3: HTTP 200, responseCode 200, uc jeans urunu listede (ilk denemede body'de eski deger kaldigi icin yanlis veriyle gonderildi; duzeltilip tekrar calistirildi) ; JSON Schema dogrulamasi gecti | Pass |
| AE-P04 | PROD-004 | /searchProduct | POST | - | search_product=JEANS ve JeAnS | responseCode 200; donen urun listesi AE-P03 (jeans) ile ayni | MAN | Gun 3: JEANS, jeans ve JeAnS ayni urun ID'lerini dondurdu; liste bos degil | Pass |
| AE-P05 | PROD-005 | /searchProduct | POST | - | search_product=top | responseCode 200; donen her urunun adinda "top" geciyor (buyuk/kucuk harf duyarsiz) | MAN | Gun 3: HTTP 200, responseCode 200; adinda "top" gecmeyen 2 urun dondu (ID 18 ve 24). Bkz. gozlemler.md G-05 | Fail |
| AE-P06 | AUTH-001 | /createAccount | POST | E-posta daha once kayitli degil | Dinamik benzersiz e-posta ve kullanici bilgileri | responseCode 201; mesaj "User created!" | DOK | Gun 3: HTTP 200, responseCode 201, "User created!"; temizlik adiminda kullanici silindi (responseCode 200) | Pass |
| AE-P07 | AUTH-013 | /verifyLogin | POST | Kullanici olusturulmus (AE-P06 ile ayni yontem) | Olusturulan e-posta ve sifre | responseCode 200; mesaj "User exists!" | DOK | Gun 4 (2 Aralik): HTTP 200, responseCode 200, "User exists!"; on kosul ve temizlik basarili | Pass |
| AE-P08 | - | /getUserDetailByEmail | GET | Kullanici olusturulmus | query: email=olusturulan e-posta | responseCode 200; donen kullanicinin e-posta, ad ve diger bilgileri gonderilenle ayni | DOK + CIK | Gun 4: HTTP 200, responseCode 200; donen user.email ve user.name gonderilenle ayni | Pass |
| AE-P09 | - | /updateAccount | PUT | Kullanici olusturulmus | Ayni e-posta ve sifre, degistirilmis ad/adres bilgileri | responseCode 200; mesaj "User updated!" | DOK | Gun 4: HTTP 200, responseCode 200, "User updated!"; on kosul ve temizlik basarili | Pass |
| AE-P10 | - | /deleteAccount | DELETE | Kullanici olusturulmus | Olusturulan e-posta ve sifre | responseCode 200; mesaj "Account deleted!" | DOK | Gun 4: HTTP 200, responseCode 200, "Account deleted!"; klasor temizligi beklendigi gibi atlandi (ilk denemede script'teki beklenen mesajda unlem eksikti; duzeltilip tekrar calistirildi) | Pass |

### 1.2 Negatif (10)

| ID | Manuel case | Endpoint | Metot | On kosul | Test verisi | Beklenen sonuc | Kaynak | Gercek sonuc | Durum |
|---|---|---|---|---|---|---|---|---|---|
| AE-N01 | - | /productsList | POST | - | - | responseCode 405; mesaj "This request method is not supported." | DOK | Gun 3: HTTP 200, responseCode 405, mesaj dokumanla ayni | Pass |
| AE-N02 | - | /brandsList | PUT | - | - | responseCode 405; mesaj "This request method is not supported." | DOK | Gun 3: HTTP 200, responseCode 405, mesaj dokumanla ayni | Pass |
| AE-N03 | PROD-007 (kismen) | /searchProduct | POST | - | search_product parametresi gonderilmez | responseCode 400; mesaj "Bad request, search_product parameter is missing in POST request." | DOK | Gun 3: HTTP 200, responseCode 400, mesaj dokumanla ayni (ilk denemede body'de kopyalanan search_product satiri kaldigi icin responseCode 200 dondu; satir silinip tekrar calistirildi) | Pass |
| AE-N04 | PROD-006 | /searchProduct | POST | - | search_product=asdasd | responseCode 200; `products` bos dizi | MAN | Gun 3: HTTP 200, responseCode 200, products bos dizi | Pass |
| AE-N05 | AUTH-018 (kismen) | /verifyLogin | POST | - | Yalnizca password gonderilir | responseCode 400; mesaj "Bad request, email or password parameter is missing in POST request." | DOK | Gun 3: HTTP 200, responseCode 400, mesaj dokumanla ayni | Pass |
| AE-N06 | AUTH-017 (kismen) | /verifyLogin | POST | - | Yalnizca email gonderilir | responseCode 400; ayni mesaj | CIK (dokumandaki mesaj "email or password" diyor) | Gun 3: HTTP 200, responseCode 400, mesaj API 8 mesajiyla ayni (cikarim dogrulandi) | Pass |
| AE-N07 | - | /verifyLogin | DELETE | - | - | responseCode 405; mesaj "This request method is not supported." | DOK | Gun 3: HTTP 200, responseCode 405, mesaj dokumanla ayni | Pass |
| AE-N08 | AUTH-015 | /verifyLogin | POST | E-posta kayitli degil | Dinamik, kayitli olmayan e-posta ve herhangi bir sifre | responseCode 404; mesaj "User not found!" | DOK | Gun 3: HTTP 200, responseCode 404, "User not found!" | Pass |
| AE-N09 | AUTH-014 | /verifyLogin | POST | Kullanici olusturulmus | Olusturulan e-posta, yanlis sifre | responseCode 404; mesaj "User not found!" | CIK (dokumandaki "invalid details" senaryosu) | Gun 4: HTTP 200, responseCode 404, "User not found!" (cikarim dogrulandi). Ilk calistirmada klasordeki on kosul (createAccount) basarisiz oldu, nedeni kanitlanmadi; o calistirma gecerli sayilmadi. Sonraki 5 art arda calistirmada on kosul, test ve temizlik basarili | Pass |
| AE-N10 | AUTH-002 | /createAccount | POST | Kullanici olusturulmus | Ayni e-postayla ikinci kayit istegi | responseCode 201 degil; mesaj "User created!" degil. Donen kod ve mesaj kaydedilecek | VAR | Gun 4: HTTP 200, responseCode 400, mesaj "Email already exists!"; ikinci kayit olusmadi | Pass |

---

## 2. Restful Booker (20 case)

Base URL: `{{baseUrl}}` = `https://restful-booker.herokuapp.com`
Restful Booker icin 2. haftada manuel case yok; case'ler yalnizca API dokumanindan tasarlandi.

### 2.1 Pozitif (10)

| ID | Endpoint | Metot | On kosul | Test verisi | Beklenen sonuc | Kaynak | Gercek sonuc | Durum |
|---|---|---|---|---|---|---|---|---|
| RB-P01 | /ping | GET | - | - | HTTP 201 | DOK | Gun 4: HTTP 201, body "Created" | Pass |
| RB-P02 | /auth | POST | - | Gecerli username ve password (environment degiskeninden) | HTTP 200; `token` alani bos olmayan bir string | DOK | Gun 4: HTTP 200, token bos olmayan string; accessToken environment'a yazildi | Pass |
| RB-P03 | /booking | GET | - | - | HTTP 200; her elemaninda Number tipinde `bookingid` olan bir dizi | DOK | Gun 4: HTTP 200; JSON Schema dogrulamasi gecti (her eleman integer tipinde bookingid). Ilk denemede AE -Test environment'i secili kaldigi icin istek AE sunucusuna gitti (404, HTML); RB-Test secilip tekrar calistirildi | Pass |
| RB-P04 | /booking?firstname=...&lastname=... | GET | Kendi rezervasyonum olusturulmus | Olusturdugum kaydin dinamik ad ve soyadi | HTTP 200; donen dizide kendi `bookingid` degerim var | DOK | Gun 4: HTTP 200; ad-soyad filtresi sonucunda kendi bookingId'im var | Pass |
| RB-P05 | /booking | POST | - | Dinamik ad, soyad, fiyat, tarihler | HTTP 200; `bookingid` Number; `booking` icindeki her alan gonderilenle ayni | DOK | Gun 4: HTTP 200, bookingid number, donen booking gonderilenle ayni; olusturulan kayit test sonunda silindi (201) | Pass |
| RB-P06 | /booking/:id | GET | Kendi rezervasyonum olusturulmus | Path: kendi bookingId | HTTP 200; donen alanlar olusturma sirasinda gonderilenle ayni | DOK | Gun 4: HTTP 200; donen rezervasyon gonderilenle birebir ayni (ilk denemede RB 503 dondu, bkz. G-09) | Pass |
| RB-P07 | /booking/:id | PUT | Kendi rezervasyonum ve token mevcut | Header: Cookie token; tum alanlar yeni degerlerle | HTTP 200; donen tum alanlar gonderilen yeni degerlerle ayni | DOK | Gun 4: HTTP 200; donen alanlar gonderilenle ayni (ilk denemelerde header adi `Cookie` yerine `token` girildigi icin 403, body bos gittigi icin 400 alindi; kurulum hatasi duzeltildi) | Pass |
| RB-P08 | /booking/:id | PUT | Kendi rezervasyonum mevcut | Basic Auth (environment degiskenlerinden); tum alanlar yeni degerlerle | HTTP 200; donen alanlar gonderilenle ayni (Cookie yerine Authorization header'i ile) | DOK | Gun 4: HTTP 200; donen alanlar gonderilenle ayni | Pass |
| RB-P09 | /booking/:id | PATCH | Kendi rezervasyonum ve token mevcut | Yalnizca firstname ve totalprice | HTTP 200; degisen alanlar yeni degerde, digerleri onceki degerinde | DOK | Gun 4: HTTP 200; firstname ve totalprice degisti, diger alanlar korundu. Ayni kismi body PUT ile gonderildiginde 400 dondu (PUT/PATCH farki) | Pass |
| RB-P10 | /booking/:id | DELETE | Kendi rezervasyonum ve token mevcut | Path: kendi bookingId | HTTP 201 | DOK | Gun 4: HTTP 201 | Pass |

### 2.2 Negatif (10)

| ID | Endpoint | Metot | On kosul | Test verisi | Beklenen sonuc | Kaynak | Gercek sonuc | Durum |
|---|---|---|---|---|---|---|---|---|
| RB-N01 | /auth | POST | - | Gecerli username, yanlis password | Yanitta `token` alani yok. Donen kod ve mesaj kaydedilecek | VAR | Gun 4: HTTP 200, body {"reason":"Bad credentials"}; token uretilmedi (bkz. G-13) | Pass |
| RB-N02 | /auth | GET | - | - | Token uretilmiyor. Donen kod ve mesaj kaydedilecek (yanlis HTTP metodu) | VAR | Gun 4: HTTP 404; token uretilmedi | Pass |
| RB-N03 | /booking/:id | PUT | Kendi rezervasyonum mevcut | Cookie ve Authorization header'i gonderilmez | Islem reddediliyor (HTTP 2xx degil); ardindan GET ile kaydin degismedigi dogrulaniyor | DOK (header'lardan en az biri gerekli) + VAR (donen kod) | Gun 4: HTTP 403, body "Forbidden"; GET ile kaydin degismedigi dogrulandi; temizlik 201 (ilk denemelerde body Text olarak ve kopyalanan gecerli Cookie header'i ile gitti; kurulum hatasi duzeltildi) | Pass |
| RB-N04 | /booking/:id | PUT | Kendi rezervasyonum mevcut | Cookie: token=gecersiz-bir-deger | Islem reddediliyor (HTTP 2xx degil); kayit degismiyor | VAR | Gun 4: HTTP 403, body "Forbidden"; kayit degismedi; temizlik 201 | Pass |
| RB-N05 | /booking/:id | PATCH | Kendi rezervasyonum mevcut | Yetki header'i gonderilmez | Islem reddediliyor (HTTP 2xx degil); kayit degismiyor | DOK + VAR | Gun 4: HTTP 403, body "Forbidden"; kayit degismedi; temizlik 201 (ilk denemelerde yanlis body degiskeni ve kopyalanan gecerli Cookie header'i ile gitti; duzeltildi) | Pass |
| RB-N06 | /booking/:id | DELETE | Kendi rezervasyonum mevcut | Yetki header'i gonderilmez | Islem reddediliyor (HTTP 2xx degil); GET ile kaydin hala var oldugu dogrulaniyor | DOK + VAR | Gun 4: HTTP 403, body "Forbidden"; GET ile kaydin hala var ve degismemis oldugu dogrulandi; temizlik 201 | Pass |
| RB-N07 | /booking/:id | GET | Kendi olusturup sildigim bir rezervasyon | Path: silinmis kendi bookingId | Kayit donmuyor (HTTP 200 degil). Donen kod kaydedilecek | VAR (PDF E2E adim 8 ile ayni beklenti) | Gun 4: HTTP 404; silinen kendi rezervasyonum donmedi | Pass |
| RB-N08 | /booking/:id | GET | - | Path: abc (sayi olmayan ID) | Rezervasyon donmuyor (HTTP 200 degil). Donen kod kaydedilecek | VAR | Gun 4: HTTP 404; rezervasyon donmedi | Pass |
| RB-N09 | /booking | POST | - | `firstname` alani gonderilmez, diger alanlar gecerli | Rezervasyon olusturulmuyor (yanitta `bookingid` yok). Donen kod kaydedilecek | CIK (dokumanda alan "opsiyonel" isaretli degil) + VAR (donen kod) | Gun 4: HTTP 500; rezervasyon olusturulmadi (bkz. G-11) | Pass |
| RB-N10 | /booking | POST | - | totalprice = "abc" (Number yerine String) | Rezervasyon olusturulmuyor ya da totalprice Number olarak kaydedilmiyor. Donen kod ve kayit kaydedilecek | CIK (dokumanda totalprice tipi Number) + VAR | Gun 4: HTTP 200; rezervasyon OLUSTURULDU, totalprice null olarak kaydedildi (bkz. G-12). Olusan kayit test icinde silindi (201) | Fail |

---

## Ozet

| Uygulama | Pozitif | Negatif | Toplam |
|---|---|---|---|
| Automation Exercise | 10 | 10 | 20 |
| Restful Booker | 10 | 10 | 20 |
| Toplam | 20 | 20 | 40 |

| Kaynak | AE | RB | Toplam |
|---|---|---|---|
| Yalnizca DOK | 12 | 10 | 22 |
| DOK ile birlikte CIK/MAN/VAR | 2 | 3 | 5 |
| CIK, MAN veya VAR (DOK yok) | 6 | 7 | 13 |

## PDF'teki hata turlerinin karsilanmasi

| Hata turu | Case'ler |
|---|---|
| Eksik parametre | AE-N03, AE-N05, AE-N06, RB-N09 |
| Bos deger | Data driven calismasinda (Gun 3) giris dogrulama icin |
| Gecersiz veri tipi | RB-N08, RB-N10 |
| Gecersiz ID | RB-N07, RB-N08 |
| Yanlis HTTP metodu | AE-N01, AE-N02, AE-N07, RB-N02 |
| Yetkilendirme hatalari | RB-N03, RB-N04, RB-N05, RB-N06 |

---

## 3. Uctan uca (E2E) akislar

### 3.1 RB-E2E - Rezervasyon yasam dongusu

Klasor: `Restful Booker API / 02 - E2E Akis`. Token ve bookingId bir onceki adimdan degiskenle aktarilir (accessToken, bookingId: Environment; gonderilen veriler: Collection). Calistirma Newman ile (setNextRequest yalnizca akis calistirilinca devreye girer).

| Adim | Request | Dogrulanan |
|---|---|---|
| 01 | POST /auth | HTTP 200, token alindi ve accessToken'a yazildi |
| 02 | POST /booking (dinamik veri) | HTTP 200, bookingid number, donen booking gonderilenle ayni; bookingId'ye yazildi |
| 03 | GET /booking/:id | HTTP 200, kayit gonderilen verilerle ayni |
| 04 | PUT /booking/:id (Cookie token) | HTTP 200, tum alanlar yeni degerlerle ayni |
| 05 | PATCH /booking/:id | HTTP 200, firstname ve totalprice degisti |
| 06 | GET /booking/:id | PATCH alanlari kalici; diger alanlar PUT'taki degerlerini korudu |
| 07 | DELETE /booking/:id | HTTP 201, kendi rezervasyonum silindi |
| 08 | GET /booking/:id | HTTP 200 degil (gercek: 404) |

Akis yonetimi (`pm.execution.setNextRequest`):

- 01'de token alinamazsa veya 02'de rezervasyon olusturulamazsa akis durur (`setNextRequest(null)`); silinecek kayit yoktur.
- 03, 04 veya 05 basarisiz olursa dogrudan 07'ye (DELETE) gecilir; kendi kaydim yine temizlenir.

| Kosu (2 Aralik 2026) | Sonuc |
|---|---|
| Normal kosu | 8 request, 24 assertion, 0 fail. Durum: Pass |
| Kontrollu basarisizlik: `--env-var "password=yanlis-sifre"` | Yalnizca 01 calisti (requests: 1); "01: token alindi" fail, Console: "E2E durdu". 02-08 calismadi. setNextRequest(null) Newman'da calisiyor (dogrulandi). Not: 01'deki "HTTP durum kodu 200" testi yanlis sifrede de gecti (bkz. gozlemler.md G-13); token kontrolu olmasaydi akis yanlislikla devam ederdi. |

Acik: 03-05 basarisizliginda 07'ye atlama dali henuz denenmedi.

### 3.2 AE-E2E - Kullanici yasam dongusu

Klasor: `Automation Exercise API / 02 - E2E Akis`. E-posta, sifre ve ad 01'de uretilip Collection degiskenleriyle (e2eEmail, e2ePassword, e2eName, e2eYeniName) sonraki adimlara aktarilir. Calistirma Newman ile.

| Adim | Request | Dogrulanan |
|---|---|---|
| 01 | POST /createAccount (benzersiz kullanici) | responseCode 201, "User created!" |
| 02 | POST /verifyLogin | responseCode 200, "User exists!" |
| 03 | GET /getUserDetailByEmail | responseCode 200; user.email ve user.name olusturulanla ayni |
| 04 | PUT /updateAccount (name ve city degisti) | responseCode 200, "User updated!" |
| 05 | GET /getUserDetailByEmail | user.name guncellenen degerle ayni; Console'da user.city "Ankara" goruldu |
| 06 | DELETE /deleteAccount | responseCode 200, "Account deleted!" |
| 07 | POST /verifyLogin | responseCode 404, "User not found!" |

Akis yonetimi: 01 basarisiz olursa akis durur (`setNextRequest(null)`); 02-04 basarisiz olursa dogrudan 06'ya (silme) gecilir.

| Kosu (2 Aralik 2026) | Sonuc |
|---|---|
| Normal kosu | 7 request, 23 assertion, 0 fail. Durum: Pass |

Not: getUserDetailByEmail yanitindaki alan adlari createAccount parametrelerinden farkli: `birth_date` yerine `birth_day`, `firstname` yerine `first_name`, `lastname` yerine `last_name`. Yanitta `password` ve `mobile_number` alanlari yok.

---

## 4. Art arda kosular ve raporlar (4 Aralik 2026)

PDF kurali: her collection en az uc kez art arda calistirilir; onceki calistirmadan kalan veri yeni testleri etkilememeli. Calistirma Newman ile, PowerShell dongusuyle (`1..3 | ForEach-Object { newman run ... }`). Kapsam: `01 - Bagimsiz Testler` ve `02 - E2E Akis` klasorleri.

| Collection | Kosu | requests | assertions | failed | Fail olan |
|---|---|---|---|---|---|
| Automation Exercise | 1, 2, 3 | 41 | 122 | 1 | AE-P05 (beklenen, G-05) |
| Restful Booker | 1, 2, 3 | 75 | 108 | 1 | RB-N10 (beklenen, G-12) |

- Bir kosunun tam ciktisi incelendi; diger iki kosu ayni sonucu verdi.
- Uc kosuda da her test yeni dinamik veriyle calisti ve olusturdugu kullaniciyi/rezervasyonu sildi; onceki kosudan kalan veri sonraki kosuyu etkilemedi.
- Raporlar: `reports/AE-kosu-1..3.json/.html`, `reports/RB-kosu-1..3.json/.html` (reporter: newman-reporter-htmlextra).

Kosu oncesi duzeltilenler:

- AE collection'inda GET metoduyla kalmis eski bir kopya (`AE-N02 PUT To All Brands List`) vardi ve fail veriyordu; 40 case'ten biri olmadigi icin silindi. Asil AE-N02 (PUT) her kosuda gecti.
- PowerShell'de `-r cli,json,htmlextra` tirnaksiz yazilinca liste olarak yorumlaniyor ve reporter bulunamiyor; `-r "cli,json,htmlextra"` seklinde tirnak icinde verilmeli.
- Komut CMD'de calistirilirsa satir devam isareti (`) taninmiyor ve parametreler gitmiyor; komutlar PowerShell'de calistirilmali.

---

## 5. Kontrollu basarisiz assertion (4 Aralik 2026)

Amac: Bir assertion'i bilerek fail ettirip raporda nasil gorundugunu incelemek, sonra duzeltip tekrar calistirmak.

| Adim | Yapilan | Sonuc | Rapor |
|---|---|---|---|
| 1 | AE-E2E-07'de beklenen responseCode bilerek 404 yerine 200 yapildi | 7 request, 23 assertion, 1 fail: "07: silinen kullaniciyla giris yapilamiyor" - `expected 404 to deeply equal 200` | `reports/kontrollu-fail-1-hatali.json/.html` |
| 2 | Beklenen deger tekrar 404 yapildi, collection yeniden export edildi | 7 request, 23 assertion, 0 fail | `reports/kontrollu-fail-2-duzeltilmis.json/.html` |

- Hata mesajinin okunusu: `expected <gelen deger> to deeply equal <beklenen deger>`. Rapor testin adini, request'i (`02 - E2E Akis / AE-E2E-07`) ve iki degeri birlikte gosteriyor.
- Siranin kaniti: 1. kosuda olusturulan e-posta `furkan.e2e.1796365850327@example.com`, 2. kosuda `furkan.e2e.1796365974952@example.com`; zaman damgasi duzeltilmis kosunun sonra yapildigini gosteriyor.
- Not: Ilk denemede export yeni bir dosyaya (`...collection1.json`) yapilmisti; bu dosya silindi, asil collection dosyasi duzeltilmis surumu iceriyor.
