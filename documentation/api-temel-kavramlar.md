# API Temel Kavramlari - Arastirma Dokumani

Hazirlayan: Furkan Topal
Tarih: 4 Aralik 2026

Bu dokumanda API testleri icin gereken temel kavramlari kendi cumlelerimle anlatiyorum. Her kavrami, bu hafta Automation Exercise (AE) ve Restful Booker (RB) API'leri uzerinde yaptigim calismadan bir ornekle destekliyorum. Orneklerdeki G-xx numaralari `gozlemler.md`, test ID'leri `test-case-listesi.md` dosyasina karsilik gelir.

---

## 1. API ve client-server iletisimi

**Kendi ifademle:**

API (Application Programming Interface), iki yazilimin birbiriyle konusmasini saglayan arayuzdur. Bir taraf (client) istek gonderir, diger taraf (server) bu istegi isler ve bir cevap dondurur. Client'in server'in icinde nasil calistigini bilmesine gerek yoktur; sadece hangi adrese, hangi metotla ve hangi veriyle istek atacagini bilmesi yeterlidir. Bu kurallari API dokumani anlatir.

**Endpoint:** API'de belirli bir isi yapan adres ve metot ikilisidir. Adres, sabit kalan base URL ile isi belirten yolun birlesimidir: `https://automationexercise.com/api` + `/productsList`. Metot da endpoint'in parcasidir; ayni adres farkli metotla farkli sonuc verir.

**Projemden ornek:**

Postman client, automationexercise.com server rolundeydi. `GET {{baseUrl}}/productsList` istegi gonderdigimde server urun listesini JSON olarak dondurdu. Ayni adrese `POST` gonderdigimde ise body'de `responseCode: 405` ve "This request method is not supported." mesaji geldi (AE-P01, AE-N01).

Site ile API ayni sey degildir. AE sitesinde sepet, odeme ve yorum islevleri var ama sitenin yayimladigi API listesinde bunlarin endpoint'i yok. Bu yuzden 2. haftadaki 53 manuel test case'in 27'si API seviyesinde test edilemiyor (`api-uygunluk-analizi.md`).

## 2. REST prensipleri ve SOAP ile REST farki

**Kendi ifademle:**

REST, web uzerinden API tasarlamak icin kullanilan bir mimari yaklasimdir. Bu calismada gordugum temel prensipleri:

- **Kaynak ve adres:** Her sey bir kaynaktir ve bir adresle gosterilir. Ornegin bir rezervasyon `/booking/2276` adresindeki kaynaktir.
- **Standart metotlar:** Kaynak uzerindeki islem, HTTP metoduyla belirtilir (GET okur, POST olusturur, PUT/PATCH gunceller, DELETE siler).
- **Stateless (durumsuz):** Server, istekler arasinda client'i hatirlamaz. Her istek gereken her bilgiyi (ornegin token'i) kendi tasir.

**SOAP ile REST farki:**

| Konu | SOAP | REST |
|---|---|---|
| Ne oldugu | Kurallari sikica tanimlanmis bir protokol | Bir mimari yaklasim (kurallar daha esnek) |
| Veri formati | Yalnizca XML (zarf yapisi icinde) | Genellikle JSON; XML ve duz metin de olabilir |
| Sozlesme | WSDL dosyasi ile kesin tanimlanir | Genellikle dokumanla (ornegin OpenAPI) anlatilir |
| Islem ifadesi | Islem, mesajin icinde yazilir | Islem, HTTP metoduyla ifade edilir |
| Kullanim alani | Daha cok kurumsal ve eski sistemler | Web ve mobil uygulamalarin cogu |

**Projemden ornek:**

Iki API de REST yaklasimina uyuyor. RB'de `/booking/:id` tek bir kaynak; ayni adres GET ile kaydi getiriyor, PUT ile tamamen, PATCH ile kismen guncelliyor, DELETE ile siliyor. Stateless yapiyi da gordum: Her guncelleme isteginde token'i yeniden `Cookie` header'iyla gondermem gerekti; server onceki istegimi hatirlamiyor. Bir istisna: RB dokumani Content-Type ve Accept icin XML secenegi de sunuyor (bkz. bolum 6); yani REST JSON'a bagli degil.

## 3. HTTP metotlari, CRUD ve idempotency

**Kendi ifademle:**

CRUD, bir kayit uzerindeki dort temel islemdir: Create (olustur), Read (oku), Update (guncelle), Delete (sil). HTTP metotlari bu islemlere karsilik gelir.

**Idempotency:** Ayni istegi bir kez de gondersem, bes kez de gondersem server'daki sonuc durumun ayni kalmasidir. Ornegin ayni rezervasyonu ayni verilerle iki kez PUT ile guncellemek, bir kez guncellemekle ayni sonucu verir. POST ise her gonderimde yeni bir kayit olusturur; bu yuzden idempotent degildir. Not: Idempotency server'daki durumla ilgilidir; donen cevap ayni olmak zorunda degildir (ornegin ikinci DELETE'te kayit zaten silinmis oldugu icin farkli bir kod donebilir).

| Metot | CRUD karsiligi | Idempotent mi? | Projemden ornek endpoint |
|---|---|---|---|
| GET | Read | Evet | AE GET /productsList, RB GET /booking/:id |
| POST | Create | Hayir | AE POST /createAccount, RB POST /booking |
| PUT | Update (tamami) | Evet | AE PUT /updateAccount, RB PUT /booking/:id |
| PATCH | Update (kismi) | Garanti degil (uygulamaya bagli) | RB PATCH /booking/:id |
| DELETE | Delete | Evet | AE DELETE /deleteAccount, RB DELETE /booking/:id |

Not: AE bazi okuma ve dogrulama islemlerinde de POST kullaniyor (ornegin POST /searchProduct, POST /verifyLogin). Yani metotlarin CRUD'a karsiligi bir kural degil, yaygin bir kullanimdir; asil kaynak API'nin kendi dokumanidir.

**PUT ve PATCH farki:**

PUT kaydin **tamamini** gonderdigim yeni haliyle degistirir; bu yuzden tum alanlari gondermem gerekir. PATCH ise **yalnizca gonderdigim alanlari** degistirir, digerlerine dokunmaz.

Bunu kendi projemde yanlislikla gordum: RB'de ayni rezervasyona yalnizca `firstname` ve `totalprice` iceren body'yi PUT ile gonderdigimde server 400 Bad Request dondu. Ayni body'yi PATCH ile gonderdigimde 200 dondu; gonderdigim iki alan degisti, `lastname`, `depositpaid`, `bookingdates` ve `additionalneeds` korundu (RB-P09). RB E2E akisinda da once PUT ile tum alanlari, sonra PATCH ile iki alani degistirip PATCH'e dahil olmayan alanlarin PUT'taki degerlerini korudugunu dogruladim (RB-E2E-06).

## 4. HTTP durum kodlari

**Kendi ifademle:**

Durum kodu, server'in istegi nasil sonuclandirdigini bildiren uc haneli sayidir. Ilk hane, kodun hangi gruba ait oldugunu gosterir.

| Grup | Anlami | Projemden gordugum ornek |
|---|---|---|
| 2xx | Basarili | 200 OK (cogu istek), 201 Created (RB DELETE ve Ping, G-03) |
| 3xx | Yonlendirme: istenen kaynak baska bir yerde | Bu projede gormedim |
| 4xx | Istemci hatasi: istekte bir sorun var | 400 (PUT'a eksik body), 403 (yetkisiz istek, G-10), 404 (silinmis veya olmayan kayit) |
| 5xx | Sunucu hatasi: server istegi isleyemedi | 500 (RB'de eksik `firstname`; validasyon hatasi olmasi gerekirken sunucu hatasi donuyor, BUG-002), 503 (gecici servis sorunu, G-08 ve G-09) |

**HTTP status ile body'deki responseCode farki:**

HTTP status, istegin iletisim seviyesindeki sonucunu gosterir. Bazi API'ler ise asil is sonucunu body'de ayrica bildirir. AE bunun ornegi: `POST /productsList` istegine HTTP 200 OK donuyor, ama body'de `responseCode: 405` ve "This request method is not supported." yaziyor (G-01). Yani istek server'a ulasti, ama islem reddedildi.

Bu yuzden **HTTP 200 tek basina yeterli degildir.** Yalnizca status kontrol eden bir test burada yanlislikla gecerdi. AE testlerimde her zaman body'deki `responseCode` ve mesaji da kontrol ettim. Ayni durum RB'de de var: Yanlis sifreyle `/auth` istegi HTTP 200 donuyor, ama body'de token yerine `{"reason":"Bad credentials"}` geliyor (G-13). E2E akisinda yalnizca status'a baksaydim, token olmadan sonraki adimlara gecilirdi; token alanini da kontrol ettigim icin akis durdu.

**401 ile 403 farki:**

Yaygin kullanimda:
- **401 Unauthorized:** Kimlik dogrulanamadi; yetki bilgisi hic yok ya da gecersiz. "Sen kimsin?"
- **403 Forbidden:** Kimlik belli, ama bu isleme izin yok. "Seni tanidim ama bunu yapamazsin."

RB bu ayrimi yapmiyor: Hic yetki gondermedigimde de (RB-N03, N05, N06), gecersiz token gonderdigimde de (RB-N04) 403 Forbidden donduruyor; 401 hic gormedim (G-10). Dokumanda bir kural olmadigi icin bunu bug olarak degil gozlem olarak kaydettim. Ilk surumde testlerimde belirli bir kod beklememistim ("2xx degil"). 7 Aralik revizyonunda bu kontrolu, herhangi bir hata kodunu (500 dahil) basari kabul ettigi icin degistirdim: Testler artik kesin olarak 403 ve "Forbidden" bekliyor.

## 5. Request ve response yapisi

**Kendi ifademle:**

Bir HTTP istegi ve cevabi uc parcadan olusur: bir baslangic satiri, header'lar ve body.

| Parca | Request'te | Response'ta |
|---|---|---|
| Baslangic satiri | Metot + adres (ornek: `POST /api/searchProduct`) | Durum kodu (ornek: `200 OK`) |
| Header'lar | Istekle ilgili ek bilgi: Content-Type, Accept, Cookie, Authorization | Cevapla ilgili ek bilgi: Content-Type, Content-Length, Date |
| Body | Gonderilen veri (form-data, raw JSON vb.); GET isteklerinde genelde yok | Donen veri (JSON, HTML, duz metin) |

**Projemden ornek:**

`POST {{baseUrl}}/searchProduct` isteginde (AE-P03) body'yi form-data olarak `search_product = jeans` ile gonderdim. Cevapta durum kodu 200, Content-Type header'i `text/html; charset=utf-8` ve body'de `responseCode` ile `products` dizisi olan bir JSON vardi. Postman'de request parcalari ust taraftaki sekmelerde (Params, Headers, Body), response parcalari alt panelde (Body, Headers, durum kodu, sure, boyut) gorunuyor. Postman Console'da ise gercekte giden header'lari da gorebiliyorum.

Console bana bir hatayi bulmamda da yardim etti: RB-P08'de 400 aldigimda Request Headers'ta `Content-Length: 0` gordum; yani body hic gitmemisti. Ayni yerde `Cookie` yerine yanlislikla `token` adli bir header gittigini de gordum.

## 6. Header'lar: Content-Type, Accept, Authorization

**Kendi ifademle:**

Header'lar istege ve cevaba eklenen anahtar-deger bilgileridir. Body'nin ne oldugunu, hangi formatta cevap istendigini ve kimin istek attigini anlatirlar.

| Header | Ne ise yarar | Projemden ornek |
|---|---|---|
| Content-Type | Gonderilen (request) veya donen (response) body'nin formatini soyler | RB'ye raw JSON gonderirken `application/json`. AE ise JSON body'yi `text/html` Content-Type ile donduruyor (G-02); bu yuzden Postman cevabi once HTML gorunumunde acti. |
| Accept | Client'in cevabi hangi formatta istedigini soyler | RB dokumanina gore `application/json` veya `application/xml`; ben `application/json` kullandim. |
| Authorization | Yetki bilgisini tasir | RB-P08'de Basic Auth: `Authorization: Basic ...` header'ini Postman uretti. |

RB'de yetki icin ikinci bir yol var: `Cookie: token=<token>`. Iki header birbirinin alternatifi; en az biri gonderilmeli.

## 7. Query ve path parametreleri

**Kendi ifademle:**

- **Path parametresi:** Adresin bir parcasidir ve belirli bir kaynagi gosterir. Genellikle zorunludur.
- **Query parametresi:** Adresin sonuna `?` ile eklenir, `&` ile coklanir. Genellikle filtreleme veya arama icindir ve cogunlukla opsiyoneldir.

| Tur | Nerede durur | Projemden ornek |
|---|---|---|
| Path parametresi | Adresin icinde | RB `/booking/{{bookingId}}`: hangi rezervasyon oldugunu soyler |
| Query parametresi | `?` isaretinden sonra | RB `/booking?firstname=...&lastname=...` (RB-P04), AE `/getUserDetailByEmail?email=...` (AE-P08) |

RB-P04'te kendi olusturdugum rezervasyonun ad ve soyadiyla filtreledim ve donen listede kendi `bookingId`'imin oldugunu dogruladim.

## 8. JSON: object, array, veri tipleri ve null

**Kendi ifademle:**

JSON, veriyi anahtar-deger ciftleriyle tasiyan bir metin formatidir. Object `{ }`, array `[ ]` icinde yazilir.

| Kavram | Anlami | Projemden ornek |
|---|---|---|
| Object | Anahtar-deger ciftlerinden olusan grup | RB CreateBooking cevabindaki `booking`; icinde `bookingdates` adli ic object var |
| Array | Sirali liste | AE `products`, RB GetBookingIds cevabi (`[{"bookingid": 2}, ...]`) |
| String | Metin, tirnak icinde | `firstname`, AE'de `price` (`"Rs. 500"`; fiyat sayi degil metin) |
| Number | Sayi, tirnaksiz | RB `totalprice`, `bookingid` |
| Boolean | true / false | RB `depositpaid` |
| null | "Deger yok" anlamina gelir; bos metin ("") veya 0 ile ayni degildir | RB'ye `totalprice: "abc"` gonderdigimde kayit `totalprice: null` ile olusturuldu (G-12, BUG-001) |

Veri tiplerini JSON Schema ile toplu olarak dogruladim. Ornegin AE `productsList` icin her urunde `id` integer, `name`, `price`, `brand` string ve `category` object olmali diye bir sema yazdim.

## 9. Kimlik dogrulama: Basic Auth, Bearer Token, API Key

**Kendi ifademle:**

Kimlik dogrulama, server'in istegi kimin gonderdigini anlamasidir.

| Yontem | Nasil gonderilir | Projede var mi? |
|---|---|---|
| Basic Auth | `Authorization: Basic <kullanici:sifre'nin Base64 hali>` | Var: RB-P08. Base64 bir sifreleme degil, sadece kodlamadir; kolayca geri cevrilebilir. Bu yuzden HTTPS ile kullanilmali. |
| Bearer Token | `Authorization: Bearer <token>`; token once bir giris isteginden alinir | Bu projede yok |
| API Key | Header'da (ornek `x-api-key`) veya query parametresinde sabit bir anahtar | Bu projede yok |
| Cookie ile token | `Cookie: token=<token>` | Var: RB-P07 ve E2E. Token'i `/auth` cevabindan alip `accessToken` degiskenine kaydettim. |

Token'i request'lere elle yazmadim. Script ile `pm.environment.set("accessToken", body.token)` diye kaydettim ve request'lerde `{{accessToken}}` olarak kullandim. Sifre ve kullanici adi da environment degiskenlerinde duruyor; Postman 12'de bu degerler yerel saklandigi icin export dosyalarina girmedi.

## 10. Swagger / OpenAPI dokumantasyonunu okuma

**Kendi ifademle:**

OpenAPI, REST API'leri tanimlamak icin kullanilan standart bir formattir (YAML veya JSON). Swagger ise bu formatla calisan araclarin adidir; Swagger UI, OpenAPI dosyasini tarayicida okunabilir ve denenebilir bir sayfa olarak gosterir.

**Dokumanda nereye bakiyorum:**

Bir API dokumaninda her endpoint icin su bilgileri ariyorum:

1. **Metot ve adres**
2. **Parametreler:** path, query ve body alanlari; tipleri ve zorunlu olup olmadiklari
3. **Header'lar:** Content-Type, Accept, yetki
4. **Basarili cevap:** durum kodu ve donen alanlar
5. **Hata cevaplari:** hangi durumda hangi kod doner

Ornegin RB CreateBooking sayfasinda Header, Request body ve "Success 200" bolumlerinden alan adlarini ve tiplerini aldim; JSON Schema ve request-response karsilastirmasini bu bilgilere dayandirdim.

**Dokumanda olmayani varsaymamak:** Iki dokumanda da hata cevaplari cogunlukla tanimli degildi (ornegin RB yetkisiz istekte veya gecersiz veride ne doner). Bu durumlarda belirli bir hata kodu beklemedim; "islem gerceklesmemeli" diye kontrol edip gercek kodu kaydettim.

**Not:** Projedeki iki API'nin dokumani OpenAPI formatinda degil. AE duz bir liste sayfasi; RB ise baska bir dokuman araciyla hazirlanmis. Yukaridaki okuma adimlari iki formatta da ayni sekilde uygulanabiliyor.

---

## Kaynaklar

- Automation Exercise API listesi: https://automationexercise.com/api_list
- Restful Booker API dokumani: https://restful-booker.herokuapp.com/apidoc/index.html
- MDN - HTTP durum kodlari: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status
- MDN - HTTP istek metotlari: https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods
- OpenAPI Specification: https://swagger.io/specification/
- Postman - degiskenler: https://learning.postman.com/docs/sending-requests/variables/variables/
- Postman blog - Postman 12'deki yerel degisken degerleri: https://blog.postman.com/engineering/a-simpler-and-local-first-variables-experience/
