# Gozlemler

Bu dosyada Postman ile gonderdigim isteklerde gordugum, dokumanla celisen ya da test tasarimini etkileyen davranislari kaydediyorum.
Neden kaynaklandigini kanitlayamadigim durumlari "bug" olarak degil, "gozlenen davranis" olarak yaziyorum.

Ortam: Postman 12.39.0, Windows. Tarih: 30 Kasim 2026 (Gun 1).

---

## G-01: Automation Exercise hata durumunda da HTTP 200 donuyor

| Alan | Bilgi |
|---|---|
| Istek | API 2 - POST `{{baseUrl}}/productsList` |
| Dokumandaki beklenen | Response Code: 405, mesaj: "This request method is not supported." |
| Gercek HTTP status | 200 OK |
| Gercek body | `{"responseCode": 405, "message": "This request method is not supported."}` |
| Karsilastirma | API 1 (GET /productsList): HTTP 200, `responseCode` 200 |

Yorum:

- HTTP status iletisim seviyesindeki sonucu, body'deki `responseCode` ise uygulamanin kendi sonucunu gosteriyor.
- Dokumandaki "Response Code" body'deki `responseCode` alanina karsilik geliyor.
- Yalnizca HTTP 200 kontrol eden bir test API 2'de yanlislikla gecer. Bu yuzden Automation Exercise testlerinde `responseCode` ve mesaj da dogrulanacak.
- Bu davranisin hata mi yoksa bilincli tasarim mi oldugu kanitlanmadi.

## G-02: Automation Exercise JSON body donuyor ama Content-Type text/html

| Alan | Bilgi |
|---|---|
| Istek | API 1 - GET `{{baseUrl}}/productsList` |
| Dokumandaki beklenen | Response JSON: All products list |
| Gercek Content-Type | `text/html; charset=utf-8` |
| Gercek body | JSON formatinda (`responseCode` ve `products` alanlari) |
| Gercek sure | 966 ms (tek olcum) |

Yorum:

- Body icerigi JSON, header ise HTML diyor; dokumandaki "Response JSON" ifadesiyle header celisiyor.
- Postman bu nedenle body'yi varsayilan olarak HTML gorunumunde aciyor.
- Content-Type assertion'i yazarken bu durum dikkate alinacak; testi gecirmek icin beklenen sonuc degistirilmeyecek.
- Diger endpoint'lerde de ayni header'in donup donmedigi henuz kontrol edilmedi.

## G-03: Restful Booker Health Check 201 Created donuyor

| Alan | Bilgi |
|---|---|
| Istek | Ping - Health Check: GET `{{baseUrl}}/ping` |
| Dokumandaki beklenen | 201 |
| Gercek HTTP status | 201 |
| Gercek Content-Type | `text/plain; charset=utf-8` |
| Gercek body | `Created` |

Yorum:

- Sonuc dokumanla uyumlu.
- Health check icin 201 alisilmadik bir kod; ancak beklenen sonuc dokumana gore 201 olarak alinacak, kendi beklentime gore degistirilmeyecek.
- Body JSON degil, duz metin.

## G-04: Restful Booker booking listesi ortak ve degisken veri

| Alan | Bilgi |
|---|---|
| Istek | Booking - Get Booking Ids: GET `{{baseUrl}}/booking` |
| Gercek HTTP status | 200 |
| Gercek Content-Type | `application/json; charset=utf-8` |
| Gercek body | `bookingid` alanli nesnelerden olusan uzun bir dizi (gozlemde ilk ID 2, son ID 4145) |

Yorum:

- Bu veri herkesin kullandigi ortak sunucuda; baskalari kayit ekleyip siliyor. Eleman sayisi, ID'ler ve sira her kosuda degisebilir.
- Testlerde sabit bir ID ya da eleman sayisi beklenmeyecek; yalnizca kendi olusturdugum kayitlar uzerinde dogrulama yapilacak.

---

## Acik kontroller

- Su an acik kontrol yok.

## Kapatilan kontroller (Gun 2)

- API 5 (searchProduct, `search_product=top`): HTTP 200, body'deki `responseCode` 200. Dokumanla uyumlu.
- Restful Booker PartialUpdateBooking ve DeleteBooking sayfalarinda `Cookie` ve `Authorization` header'lari var (dokumandan teyit edildi).
- Restful Booker GetBookingIds query parametreleri: firstname, lastname (String), checkin, checkout (Date, CCYY-MM-DD); hepsi opsiyonel (dokumandan teyit edildi).
- Restful Booker PartialUpdateBooking basari kodu: 200 (dokumandan teyit edildi).
- Restful Booker CreateToken: POST `/auth`, body `username` ve `password` (String), basari 200 ve `token` (String) (dokumandan teyit edildi).