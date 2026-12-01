# Endpoint Tablolari

Hazirlanma tarihi: 30 Kasim 2026 (Gun 1)

Bu dosyada iki uygulamanin API dokumanlarindan cikardigim endpoint, metot, parametre ve beklenen response bilgileri yer alir.
"Teyit" sutunu bilginin nereden dogrulandigini gosterir:

- **Dokuman**: resmi dokumandan okundu, henuz istek gonderilmedi.
- **Dokuman + Istek**: dokumandan okundu ve Postman'de gercek istekle denendi.
- **Teyit edilmedi**: dokumanda bu ayrintiya henuz bakilmadi.

---

## 1. Automation Exercise

- Dokuman: https://automationexercise.com/api_list
- Base URL: `https://automationexercise.com/api`
- Not: Dokumandaki "Response Code", HTTP durum kodu degil, response body icindeki `responseCode` alanidir (bkz. `gozlemler.md`, G-01).

| No | Endpoint | Metot | Parametre | Beklenen responseCode | Beklenen mesaj / icerik | Teyit |
|---|---|---|---|---|---|---|
| 1 | /productsList | GET | - | 200 | Urun listesi | Dokuman + Istek |
| 2 | /productsList | POST | - | 405 | This request method is not supported. | Dokuman + Istek |
| 3 | /brandsList | GET | - | 200 | Marka listesi | Dokuman |
| 4 | /brandsList | PUT | - | 405 | This request method is not supported. | Dokuman |
| 5 | /searchProduct | POST | search_product (ornek: top, tshirt, jean) | 200 | Aranan urun listesi | Dokuman + Istek |
| 6 | /searchProduct | POST | (search_product yok) | 400 | Bad request, search_product parameter is missing in POST request. | Dokuman |
| 7 | /verifyLogin | POST | email, password | 200 | User exists! | Dokuman |
| 8 | /verifyLogin | POST | sadece password | 400 | Bad request, email or password parameter is missing in POST request. | Dokuman |
| 9 | /verifyLogin | DELETE | - | 405 | This request method is not supported. | Dokuman |
| 10 | /verifyLogin | POST | email, password (gecersiz) | 404 | User not found! | Dokuman |
| 11 | /createAccount | POST | name, email, password, title, birth_date, birth_month, birth_year, firstname, lastname, company, address1, address2, country, zipcode, state, city, mobile_number | 201 | User created! | Dokuman |
| 12 | /deleteAccount | DELETE | email, password | 200 | Account deleted! | Dokuman |
| 13 | /updateAccount | PUT | createAccount ile ayni alanlar | 200 | User updated! | Dokuman |
| 14 | /getUserDetailByEmail | GET | email | 200 | Kullanici detayi | Dokuman |

Dokumanda belirtilmeyen konular (varsayim yapilmayacak):

- Parametrelerin hangi body tipiyle gonderilecegi yazmiyor. API 5'te `form-data` ile calistigini gordum; diger endpoint'ler istek gonderilince kaydedilecek.
- Zorunlu/opsiyonel alan ayrimi, alan uzunluklari ve format kurallari (ornegin e-posta formati) dokumanda tanimli degil.

---

## 2. Restful Booker

- Dokuman: https://restful-booker.herokuapp.com/apidoc/index.html
- Base URL: `https://restful-booker.herokuapp.com`
- Not: Sonuc dogrudan HTTP durum koduyla bildirilir; body'de `responseCode` alani yoktur.
- Kural: Yalnizca kendi olusturdugum kayitlari degistirir veya silerim.

| Grup | Ad | Endpoint | Metot | Parametre / body | Yetki | Beklenen basari | Teyit |
|---|---|---|---|---|---|---|---|
| Auth | CreateToken | /auth | POST | username, password (JSON); header: Content-Type | - | 200, `token` (String) | Dokuman |
| Booking | GetBookingIds | /booking | GET | query (hepsi opsiyonel): firstname, lastname, checkin, checkout | - | 200, `bookingid` nesnelerinden olusan dizi | Dokuman + Istek |
| Booking | GetBooking | /booking/:id | GET | path: id; header: Accept | - | 200, rezervasyon nesnesi | Dokuman |
| Booking | CreateBooking | /booking | POST | firstname, lastname, totalprice, depositpaid, bookingdates{checkin, checkout}, additionalneeds | - | 200, `bookingid` + `booking` | Dokuman |
| Booking | UpdateBooking | /booking/:id | PUT | tum alanlar | Cookie `token=<token>` veya `Authorization: Basic ...` | 200 | Dokuman |
| Booking | PartialUpdateBooking | /booking/:id | PATCH | degisen alanlar | Cookie `token=<token>` veya `Authorization: Basic ...` | 200 | Dokuman |
| Booking | DeleteBooking | /booking/:id | DELETE | path: id | Cookie `token=<token>` veya `Authorization: Basic ...` | 201 | Dokuman |
| Ping | HealthCheck | /ping | GET | - | - | 201 | Dokuman + Istek |

### 2.1 CreateBooking alan tipleri (dokumandaki "Success 200" bolumu)

JSON Schema ve request-response karsilastirmasi icin kullanilacak.

| Alan | Tip |
|---|---|
| bookingid | Number |
| booking | Object |
| booking.firstname | String |
| booking.lastname | String |
| booking.totalprice | Number |
| booking.depositpaid | Boolean |
| booking.bookingdates | Object |
| booking.bookingdates.checkin | Date (ornek: "2018-01-01") |
| booking.bookingdates.checkout | Date (ornek: "2019-01-01") |
| booking.additionalneeds | String |

### 2.2 GetBookingIds query parametreleri (dokumandan)

| Parametre | Tip | Dokumandaki aciklama |
|---|---|---|
| firstname | String | Belirli bir ada sahip rezervasyonlari dondurur. |
| lastname | String | Belirli bir soyada sahip rezervasyonlari dondurur. |
| checkin | Date (CCYY-MM-DD) | Checkin tarihi verilen tarihe esit veya ondan sonra olan rezervasyonlari dondurur. |
| checkout | Date (CCYY-MM-DD) | Checkout tarihi verilen tarihe esit veya ondan sonra olan rezervasyonlari dondurur. |

### 2.3 Header notlari

- `Content-Type`: application/json veya text/xml (varsayilan application/json).
- `Accept`: application/json veya application/xml (varsayilan application/json). Projede JSON kullanilacak.
- UpdateBooking, PartialUpdateBooking ve DeleteBooking icin `Cookie` ve `Authorization` header'lari birbirinin alternatifidir; en az biri gonderilmelidir.
- CreateToken icin dokumandaki varsayilan kullanici bilgileri herkese acik demo bilgileridir. Yine de request'e yazilmayacak; environment degiskeninin yalnizca current value alaninda tutulacak.
- `Authorization` degeri dokumanda `Basic` + Base64 kodlanmis kullanici adi:sifre olarak verilir. Bu deger request'e elle yazilmayacak; Postman Authorization sekmesinde Basic Auth ve degiskenlerle uretilecek.