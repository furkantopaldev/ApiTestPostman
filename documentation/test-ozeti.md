# Test Ozeti - 4. Hafta API Testleri

Hazirlayan: Furkan Topal
Test donemi: 30 Kasim - 4 Aralik 2026
Ortam: Windows, Postman 12.39.0, Newman, newman-reporter-htmlextra

## 1. Kapsam

| Uygulama | API | Test edilen endpoint |
|---|---|---|
| Automation Exercise | https://automationexercise.com/api_list | 14 API'nin tamami (8 farkli endpoint) |
| Restful Booker | https://restful-booker.herokuapp.com/apidoc/index.html | auth, booking (GET, POST, PUT, PATCH, DELETE), ping |

2. haftadaki 53 manuel test case'i API'ye uygunluk acisindan inceledim: 8 Evet, 18 Kismen, 27 Hayir. Sepet, odeme, yorum ve abonelik islevlerinin API karsiligi olmadigi icin bunlar UI seviyesinde kalmali (`api-uygunluk-analizi.md`).

## 2. Sonuclar

| Calisma | Sonuc |
|---|---|
| 40 test case (AE 20, RB 20) | 38 Pass, 2 Fail, 0 Blocked |
| Uctan uca akislar | RB 8 adim, AE 7 adim: ikisi de Pass |
| JSON Schema | 3 endpoint: Pass |
| Data driven | 2 endpoint, 11 kombinasyon: Pass (gecici sunucu sorunu yasanan 2 iterasyon Blocked sayildi, tekrar kosularda gecti) |
| Art arda kosu | AE 3 x (41 request, 122 assertion, 1 fail); RB 3 x (75 request, 108 assertion, 1 fail) |
| Kontrollu fail | Bozulan assertion raporda goruldu, duzeltilince 0 fail |
| setNextRequest | Basarisiz on kosulda akisin durdugu Newman'da dogrulandi |

| Uygulama | Pozitif | Negatif | Pass | Fail |
|---|---|---|---|---|
| Automation Exercise | 10 | 10 | 19 | 1 (AE-P05) |
| Restful Booker | 10 | 10 | 19 | 1 (RB-N10) |

## 3. Fail olan testler

| Test | Sonuc | Degerlendirme |
|---|---|---|
| AE-P05 | "top" aramasi adinda "top" gecmeyen 2 urun donduruyor (ID 18 ve 24, kategori "Tops & Shirts") | API ve UI ayni sonucu veriyor. 2. haftadaki manuel PROD-005 testinde bu urunleri fark etmemisim; yani hata manuel test kaydinda. Aramanin kategoriyi de kapsamasi bilincli bir tasarim olabilir; gereksinim tanimli olmadigi icin bug olarak raporlamadim (G-05). |
| RB-N10 | `totalprice` metin gonderilince rezervasyon olusturuluyor, fiyat null kaydediliyor | Dokumandaki alan tipiyle celisiyor ve tekrarlanabilir: **BUG-001** olarak raporladim (`bug-raporu-BUG-001.md`). |

## 4. Bug raporlari

| ID | Baslik | Durum |
|---|---|---|
| BUG-001 | Restful Booker gecersiz tipteki totalprice ile rezervasyon olusturuyor ve fiyati null kaydediyor | Dogrulandi, tekrarlanabilir |

## 5. Bug olarak raporlamadigim gozlemler

Asagidaki davranislarin dokumanda kurali olmadigi icin bunlari bug degil gozlem olarak kaydettim (ayrintisi `gozlemler.md`):

| Gozlem | Ozet |
|---|---|
| G-01 | AE hata durumunda da HTTP 200 donuyor; gercek sonuc body'deki `responseCode` alaninda |
| G-02 | AE body'si JSON ama Content-Type `text/html` |
| G-03 | RB health check 201 donuyor (dokumanla uyumlu, alisilmadik) |
| G-10 | RB yetkisiz istege 401 degil 403 donuyor |
| G-11 | RB zorunlu alan eksik oldugunda 500 donuyor |
| G-13 | RB yanlis sifrede HTTP 200 + `{"reason":"Bad credentials"}` donuyor |

Ortam kaynakli gecici sorunlar: G-06, G-08, G-09 (503 ve yavas yanit). Hepsi tekrar kosularda kayboldu; beklenen sonuclar degistirilmedi.

Arac kisiti: Postman ucretsiz planinda Collection Runner veri dosyasi kabul etmedigi icin data driven testleri Newman ile calistirdim (G-07).

## 6. Sonuc

Iki demo API'de 40 test case, 2 uctan uca akis, 3 JSON Schema dogrulamasi ve 11 kombinasyonlu data driven calismayi dinamik test verisiyle ve temizlik adimlariyla calistirdim. Collection'lar art arda uc kez calistirildiginda her kosuda ayni sonucu verdi. Bir dogrulanmis bug (BUG-001) ve manuel testteki bir kacirilmis durum (G-05) tespit ettim.
