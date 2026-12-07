# BUG-002: Restful Booker zorunlu alan eksik oldugunda validasyon hatasi yerine 500 Internal Server Error donduruyor

| Alan | Bilgi |
|---|---|
| Uygulama | Restful Booker API - https://restful-booker.herokuapp.com |
| Endpoint | POST `/booking` (CreateBooking) |
| Ilgili test | RB-N09 - Create Booking Missing Firstname |
| Ilgili gozlem | `gozlemler.md`, G-11 |
| Raporlayan | Furkan Topal |
| Ilk tespit | 2 Aralik 2026 (gozlem olarak); 7 Aralik 2026'da bug olarak degerlendirildi |
| Ortam | Postman 12.39.0 ve Newman (Windows) |
| Durum | Dogrulandi (tekrarlanabilir). Onem derecesi mentor ile degerlendirilecek. |

## Ozet

CreateBooking istegini `firstname` alani olmadan gonderdigimde API istegi bir validasyon hatasiyla (4xx) reddetmek yerine **HTTP 500 Internal Server Error** donduruyor. Kayit olusmuyor, ancak istemciye neyin eksik oldugu bildirilmiyor ve hata sunucu hatasi gibi gorunuyor.

## Dayanak

- Restful Booker dokumaninda CreateBooking body alanlari arasinda `firstname` yer aliyor ve "opsiyonel" olarak isaretli degil; yani zorunlu bir alan.
- Zorunlu bir alanin eksik olmasi istemci kaynakli bir hatadir; HTTP'de istemci hatalari 4xx koduyla bildirilir. 5xx, sunucunun istegi isleyemedigini anlatir.
- 6. hafta odevi: "Sunucu hatasini beklenen validasyon hatasi olarak kabul etme."

Not: Dokuman eksik alan durumunda donecek kodu tanimlamiyor. Beklenen 400 kodu yukaridaki gerekceye dayanan bir gereksinimdir (test listesinde kaynak: CIK + GRK).

## On kosul

Yok. CreateBooking yetki gerektirmiyor.

## Tekrarlama adimlari

```
POST https://restful-booker.herokuapp.com/booking
Content-Type: application/json
Accept: application/json
```

```json
{
  "lastname": "Test",
  "totalprice": 100,
  "depositpaid": true,
  "bookingdates": { "checkin": "2027-03-01", "checkout": "2027-03-03" },
  "additionalneeds": "Breakfast"
}
```

## Beklenen sonuc

Istek bir validasyon hatasiyla reddedilmeli: HTTP 400 (veya baska bir 4xx) ve rezervasyon olusturulmamali.

## Gercek sonuc

HTTP 500, body: `Internal Server Error`. Rezervasyon olusturulmuyor.

## Tekrarlanabilirlik

| Tarih | Calistirma | Sonuc |
|---|---|---|
| 2 Aralik 2026 | Postman ve Newman | HTTP 500 (o tarihte test 500'u "kayit olusmadi" diye Pass sayiyordu) |
| 4 Aralik 2026 | Newman, 3 art arda kosu | Her kosuda HTTP 500 |
| 7 Aralik 2026 | Postman ve Newman, 3 art arda kosu | Her kosuda HTTP 500; RB-N09 "HTTP 400 bekleniyor" testiyle Fail |

## Etkisi

- Istemci, istegindeki hatayi (eksik alan) anlayamiyor; hata sunucu kaynakli gibi gorunuyor.
- Izleme ve alarm sistemlerinde istemci hatalari sunucu hatasi olarak sayilir; gercek sunucu sorunlarini ayirt etmek zorlasir.

## Kanit

- `reports/RB-kosu-1.html`, `RB-kosu-2.html`, `RB-kosu-3.html` (ve ayni adli JSON raporlar): RB-N09 assertion hatasi (`expected response to have status code 400 but got 500`)
- `documentation/test-case-listesi.md`: RB-N09 satiri ve 6. bolum

## Temizlik

Bu istekte kayit olusmadigi icin silinecek kayit yok. Test, beklenmedik sekilde kayit olusursa (HTTP 200) yalnizca kendi kaydini silecek sekilde yazildi.
