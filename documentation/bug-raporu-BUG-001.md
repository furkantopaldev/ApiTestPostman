# BUG-001: Restful Booker gecersiz tipteki totalprice ile rezervasyon olusturuyor ve fiyati null kaydediyor

| Alan | Bilgi |
|---|---|
| Uygulama | Restful Booker API - https://restful-booker.herokuapp.com |
| Endpoint | POST `/booking` (CreateBooking) |
| Ilgili test | RB-N10 - Create Booking Invalid Totalprice |
| Ilgili gozlem | `gozlemler.md`, G-12 |
| Raporlayan | Furkan Topal |
| Ilk tespit | 2 Aralik 2026 |
| Ortam | Postman 12.39.0 ve Newman (Windows) |
| Durum | Dogrulandi (tekrarlanabilir). Onem derecesi mentor ile degerlendirilecek. |

## Ozet

`totalprice` alanina sayi yerine metin (`"abc"`) gonderdigimde API istegi reddetmiyor: HTTP 200 donuyor, rezervasyonu olusturuyor ve `totalprice` degerini `null` olarak kaydediyor. Istemciye bir hata bildirilmiyor.

## Dayanak

Restful Booker dokumaninda CreateBooking icin `totalprice` alaninin tipi **Number** olarak tanimli. Gonderdigim deger bu tipe uymuyor; buna ragmen kayit olusturuluyor ve gonderilen deger sessizce degistiriliyor.

Not: Dokuman gecersiz veri icin donecek hata kodunu tanimlamiyor. Bu yuzden belirli bir hata kodu beklemiyorum; bulgu, tipe uymayan verinin kabul edilip kaydin olusturulmasidir.

## On kosul

Yok. CreateBooking yetki gerektirmiyor.

## Tekrarlama adimlari

1. Asagidaki body ile istek gonder:

```
POST https://restful-booker.herokuapp.com/booking
Content-Type: application/json
Accept: application/json
```

```json
{
  "firstname": "Furkan",
  "lastname": "Test",
  "totalprice": "abc",
  "depositpaid": true,
  "bookingdates": { "checkin": "2027-03-01", "checkout": "2027-03-03" },
  "additionalneeds": "Breakfast"
}
```

2. Yaniti incele.

## Beklenen sonuc

Tipe uymayan veri reddedilmeli ve rezervasyon olusturulmamali (yanitta `bookingid` olmamali). (Dokumandaki alan tipinden cikarim.)

## Gercek sonuc

HTTP 200. Rezervasyon olusturuluyor ve fiyat `null` kaydediliyor:

```json
{
  "bookingid": 4505,
  "booking": {
    "firstname": "Furkan",
    "lastname": "Test",
    "totalprice": null,
    "depositpaid": true,
    "bookingdates": { "checkin": "2027-03-01", "checkout": "2027-03-03" },
    "additionalneeds": "Breakfast"
  }
}
```

## Tekrarlanabilirlik

| Tarih | Calistirma | Sonuc |
|---|---|---|
| 2 Aralik 2026 | Postman, 2 kez | Iki seferde de olusturuldu (bookingid 2643 ve 4505), totalprice null |
| 4 Aralik 2026 | Newman, 3 art arda kosu | Uc kosuda da ayni davranis; RB-N10 her kosuda fail (ornek: bookingid 2377) |
| 7 Aralik 2026 | Postman ve Newman, 3 art arda kosu | Her kosuda kayit olustu; GET ile sorgulanan kalici kayitta da totalprice null (ornek: bookingid 4629, 1323) |

## Kalici durumun dogrulanmasi (7 Aralik 2026)

RB-N10, kayit olustugunda yanitla yetinmeden kaydi `GET /booking/:id` ile tekrar sorguluyor. Kalici kayitta da `"totalprice": null` donuyor; yani deger yalnizca yanitta degil, sunucuda da null olarak saklaniyor. Ardindan yalnizca bu kayit siliniyor; silme, dogrulama fail olsa da calisiyor ve ayri bir test olarak raporlaniyor.

RB-N10'un 7 Aralik revizyonundaki beklentileri: HTTP 400 (gercek: 200), yanitta bookingid yok (gercek: var), kalici kayitta totalprice Number (gercek: null). Ucu de Fail.

## Etkisi

- Fiyat bilgisi kayboluyor; kayit eksik veriyle sistemde kaliyor.
- Istemci hata almadigi icin islemin basarili oldugunu dusunuyor.

## Kanit

- `reports/RB-kosu-1.html`, `RB-kosu-2.html`, `RB-kosu-3.html` (ve ayni adli JSON raporlar): RB-N10 assertion hatasi ve yanit
- `documentation/test-case-listesi.md`: RB-N10 satiri ve 6. bolum

## Temizlik

Test, beklenmedik sekilde olusan kaydi her calistirmada kendi silmektedir (DELETE yaniti 201). Testler sirasinda bu bug nedeniyle olusan tum kayitlar silindi.
