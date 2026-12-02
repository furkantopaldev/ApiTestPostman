# API Temel Kavramlari - Arastirma Dokumani

Hazirlayan: Furkan Topal
Durum: Iskelet (Gun 1). Bolumler kendi ifademle ve kendi projemden orneklerle doldurulacak.

Her bolumde iki alan var:

- **Kendi ifademle**: Kavrami kendi cumlelerimle anlatiyorum.
- **Projemden ornek**: Postman'de gonderdigim gercek bir istek veya gordugum bir sonuc. Parantez icindeki notlar ornek icin ipucudur, doldurunca silinecek.

---

## 1. API ve client-server iletisimi

**Kendi ifademle:**

Doldurulacak

**Projemden ornek:**

Doldurulacak (ipucu: Postman = client, automationexercise.com = server; API 1 isteginde ne gonderdim, ne aldim?)

(ipucu - endpoint: API'de belirli bir isi yapan adres + metot ikilisi. Adres = base URL + endpoint yolu, ornek `https://automationexercise.com/api` + `/productsList`. Metot da endpoint'in parcasi: GET /productsList urun listesi dondu, POST /productsList responseCode 405 dondu.)

(ipucu - site ile API ayni sey degil: AE sitesinde sepet ve odeme var ama API listesinde bunlarin endpoint'i yok; bu yuzden sepet API seviyesinde test edilemiyor. Bkz. api-uygunluk-analizi.md.)

## 2. REST prensipleri ve SOAP ile REST farki

**Kendi ifademle:**

Doldurulacak (REST prensipleri: kaynak ve URL, stateless, standart metotlar)

**SOAP ile REST farki:**

| Konu | SOAP | REST |
|---|---|---|
| Veri formati | Doldurulacak | Doldurulacak |
| Kurallar / sozlesme | Doldurulacak | Doldurulacak |
| Kullanim alani | Doldurulacak | Doldurulacak |

**Projemden ornek:**

Doldurulacak (ipucu: Restful Booker'da `/booking/:id` bir kaynak; ayni adres GET ile getirir, PUT ile tamamen gunceller, PATCH ile kismen gunceller, DELETE ile siler)

## 3. HTTP metotlari, CRUD ve idempotency

**Kendi ifademle:**

Doldurulacak

| Metot | CRUD karsiligi | Idempotent mi? | Projemden ornek endpoint |
|---|---|---|---|
| GET | Doldurulacak | Doldurulacak | Doldurulacak |
| POST | Doldurulacak | Doldurulacak | Doldurulacak |
| PUT | Doldurulacak | Doldurulacak | Doldurulacak |
| PATCH | Doldurulacak | Doldurulacak | Doldurulacak |
| DELETE | Doldurulacak | Doldurulacak | Doldurulacak |

**PUT ve PATCH farki (kendi ifademle):**

Doldurulacak (Gun 4'teki E2E akista gercek ornekle doldurulacak)

(ipucu - Gun 4 gozlemi: RB'de ayni rezervasyona yalnizca firstname ve totalprice iceren body ile PUT gonderilince sunucu 400 Bad Request dondu; ayni body PATCH ile gonderilince 200 dondu; gonderilen iki alan degisti, digerleri korundu (RB-P09). PUT tum kaydi ister, PATCH yalnizca gonderilen alanlari degistirir.)

## 4. HTTP durum kodlari

**Kendi ifademle:**

Doldurulacak

| Grup | Anlami | Projemden gordugum ornek |
|---|---|---|
| 2xx | Doldurulacak | Doldurulacak (ipucu: RB Ping 201, gozlemler.md G-03) |
| 3xx | Doldurulacak | Doldurulacak |
| 4xx | Doldurulacak | Doldurulacak |
| 5xx | Doldurulacak | Doldurulacak |

**HTTP status ile body'deki responseCode farki:**

Doldurulacak (ipucu: gozlemler.md G-01; API 2'de HTTP 200 ama responseCode 405)

**401 ile 403 farki:**

Doldurulacak (Gun 4'te yetki testleriyle doldurulacak)

## 5. Request ve response yapisi

**Kendi ifademle:**

Doldurulacak

| Parca | Request'te | Response'ta |
|---|---|---|
| Satir (metot + URL / status) | Doldurulacak | Doldurulacak |
| Header'lar | Doldurulacak | Doldurulacak |
| Body | Doldurulacak | Doldurulacak |

**Projemden ornek:**

Doldurulacak (ipucu: API 5 searchProduct; Postman'de request ve response parcalari nerede gorunuyor?)

## 6. Header'lar: Content-Type, Accept, Authorization

**Kendi ifademle:**

Doldurulacak

| Header | Ne ise yarar | Projemden ornek |
|---|---|---|
| Content-Type | Doldurulacak | Doldurulacak (ipucu: AE text/html doner ama body JSON, gozlemler.md G-02) |
| Accept | Doldurulacak | Doldurulacak (ipucu: RB GetBooking, application/json veya application/xml) |
| Authorization | Doldurulacak | Doldurulacak (ipucu: RB UpdateBooking, Basic) |

## 7. Query ve path parametreleri

**Kendi ifademle:**

Doldurulacak

| Tur | Nerede durur | Projemden ornek |
|---|---|---|
| Path parametresi | Doldurulacak | Doldurulacak (ipucu: RB `/booking/:id`) |
| Query parametresi | Doldurulacak | Doldurulacak (ipucu: RB `/booking?firstname=...`, AE `getUserDetailByEmail?email=...`) |

## 8. JSON: object, array, veri tipleri ve null

**Kendi ifademle:**

Doldurulacak

| Kavram | Projemden ornek |
|---|---|
| Object | Doldurulacak (ipucu: RB CreateBooking response icindeki `booking`) |
| Array | Doldurulacak (ipucu: AE `products`, RB GetBookingIds) |
| String | Doldurulacak |
| Number | Doldurulacak (ipucu: `totalprice`) |
| Boolean | Doldurulacak (ipucu: `depositpaid`) |
| null | Doldurulacak |

## 9. Kimlik dogrulama: Basic Auth, Bearer Token, API Key

**Kendi ifademle:**

Doldurulacak

| Yontem | Nasil gonderilir | Projede var mi? |
|---|---|---|
| Basic Auth | Doldurulacak | Doldurulacak (ipucu: RB Authorization header; Base64 bir sifreleme degil, kodlamadir) |
| Bearer Token | Doldurulacak | Doldurulacak |
| API Key | Doldurulacak | Doldurulacak |
| Cookie ile token | Doldurulacak | Doldurulacak (ipucu: RB `Cookie: token=...`) |

## 10. Swagger / OpenAPI dokumantasyonunu okuma

**Kendi ifademle:**

Doldurulacak

**Dokumanda nereye bakiyorum:**

Doldurulacak (ipucu: endpoint, metot, parametre, header, basari ve hata response'lari; RB CreateBooking sayfasindaki "Success 200" bolumu)

**Not:** Projedeki iki uygulamanin dokumani Swagger/OpenAPI formatinda degil (AE duz bir liste sayfasi, RB baska bir dokuman araci). Bu bolum icin ornek kaynak secimi acik bir konu.

---

## Kaynaklar

- Automation Exercise API listesi: https://automationexercise.com/api_list
- Restful Booker API dokumani: https://restful-booker.herokuapp.com/apidoc/index.html
- Doldurulacak (kendi okudugum diger kaynaklar)
