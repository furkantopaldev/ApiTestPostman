# Test Ozeti - 4. Hafta API Testleri

Hazirlayan: Furkan Topal
Test donemi: 30 Kasim - 4 Aralik 2026 (revizyon: 7 Aralik 2026)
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
| 40 test case (AE 20, RB 20) | 37 Pass, 3 Fail, 0 Blocked (7 Aralik revizyonu sonrasi; 4 Aralik'ta 38 / 2) |
| Uctan uca akislar | RB 8 adim, AE 7 adim: ikisi de Pass |
| JSON Schema | 3 endpoint: Pass |
| Data driven | 2 endpoint, 11 kombinasyon: Pass. 7 Aralik: tum beklenen sonuclar dolduruldu, temizlik dogrulandi, raporlar `reports/DD-*` |
| Art arda kosu (7 Aralik) | RB 3 x (76 request, 112 assertion, 4 fail: RB-N09, RB-N10). AE: temiz kosularda yalnizca AE-P05; iki kosuda servis kesintisi (G-14) |
| Kontrollu fail | Bozulan assertion raporda goruldu, duzeltilince 0 fail |
| setNextRequest | Basarisiz on kosulda akisin durdugu Newman'da dogrulandi |

| Uygulama | Pozitif | Negatif | Pass | Fail |
|---|---|---|---|---|
| Automation Exercise | 10 | 10 | 19 | 1 (AE-P05) |
| Restful Booker | 10 | 10 | 18 | 2 (RB-N09, RB-N10) |

## 3. Fail olan testler

| Test | Sonuc | Degerlendirme |
|---|---|---|
| AE-P05 | "top" aramasi adinda "top" gecmeyen 2 urun donduruyor (ID 18 ve 24, kategori "Tops & Shirts") | API ve UI ayni sonucu veriyor. 2. haftadaki manuel PROD-005 testinde bu urunleri fark etmemisim; yani hata manuel test kaydinda. Aramanin kategoriyi de kapsamasi bilincli bir tasarim olabilir; gereksinim tanimli olmadigi icin bug olarak raporlamadim (G-05). |
| RB-N09 | `firstname` eksikken HTTP 500 donuyor (400 bekleniyor) | Sunucu hatasi beklenen validasyon hatasi olarak kabul edilmez: **BUG-002** (`bug-raporu-BUG-002.md`). 4 Aralik'a kadar bu test 500'u Pass sayiyordu; revizyonla duzeltildi. |
| RB-N10 | `totalprice` metin gonderilince rezervasyon olusturuluyor, fiyat null kaydediliyor; GET ile kalici kayitta da null | Dokumandaki alan tipiyle celisiyor ve tekrarlanabilir: **BUG-001** olarak raporladim (`bug-raporu-BUG-001.md`). |

## 4. Bug raporlari

| ID | Baslik | Durum |
|---|---|---|
| BUG-001 | Restful Booker gecersiz tipteki totalprice ile rezervasyon olusturuyor ve fiyati null kaydediyor | Dogrulandi, tekrarlanabilir |
| BUG-002 | Restful Booker zorunlu alan eksikken validasyon hatasi yerine 500 donduruyor | Dogrulandi, tekrarlanabilir |

## 5. Bug olarak raporlamadigim gozlemler

Asagidaki davranislarin dokumanda kurali olmadigi icin bunlari bug degil gozlem olarak kaydettim (ayrintisi `gozlemler.md`):

| Gozlem | Ozet |
|---|---|
| G-01 | AE hata durumunda da HTTP 200 donuyor; gercek sonuc body'deki `responseCode` alaninda |
| G-02 | AE body'si JSON ama Content-Type `text/html` |
| G-03 | RB health check 201 donuyor (dokumanla uyumlu, alisilmadik) |
| G-10 | RB yetkisiz istege 401 degil 403 donuyor |
| G-13 | RB yanlis sifrede HTTP 200 + `{"reason":"Bad credentials"}` donuyor |

Ortam kaynakli gecici sorunlar (servis kesintisi): G-06, G-08, G-09, G-14 (503, HTML yanit ve yavas yanit). Hepsi tekrar kosularda kayboldu; beklenen sonuclar degistirilmedi.

Arac kisiti: Postman ucretsiz planinda Collection Runner veri dosyasi kabul etmedigi icin data driven testleri Newman ile calistirdim (G-07).

## 6. Revizyon (7 Aralik 2026)

6. hafta odevindeki geri bildirim uzerine:

- Herhangi bir hata kodunu basari kabul eden negatif kontroller ("2xx degil", "200 degil", "5xx degil") kesin kod ve icerikle degistirildi (RB-N01 - N10, AE-N10).
- JSON parse hatalari ve eksik alanlar artik varsayilan degerlerle gizlenmiyor.
- Data driven beklenen sonuclari tamamlandi, temizlik dogrulamasi eklendi, kosu raporlari alindi.
- Sonuc: RB-N09 Fail oldu ve BUG-002 olarak raporlandi.
- Ayrinti: `test-case-listesi.md`, 6. bolum.

## 7. Sonuc

Iki demo API'de 40 test case, 2 uctan uca akis, 3 JSON Schema dogrulamasi ve 11 kombinasyonlu data driven calismayi dinamik test verisiyle ve temizlik adimlariyla calistirdim. Collection'lar art arda uc kez calistirildiginda gercek bulgular her kosuda ayni cikti; servis kesintileri ayri siniflandirildi. Iki dogrulanmis bug (BUG-001, BUG-002) ve manuel testteki bir kacirilmis durum (G-05) tespit ettim.
