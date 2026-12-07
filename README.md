# 4. Hafta - API Testleri (Postman ve Newman)

Bu repoda Testinium stajimin 4. haftasinda iki demo API icin yazdigim Postman test projesi yer aliyor:

- **Automation Exercise API** - https://automationexercise.com/api_list
- **Restful Booker API** - https://restful-booker.herokuapp.com/apidoc/index.html

Testler yalnizca Postman icindeki JavaScript script'leriyle yazildi; kod tabanli bir API test framework'u kullanilmadi. Komut satirinda calistirma ve raporlama Newman ile yapildi.

## Ozet

| Kapsam | Sonuc |
|---|---|
| Test case | 40 (her uygulama icin 10 pozitif + 10 negatif): 37 Pass, 3 Fail (7 Aralik revizyonu sonrasi) |
| Uctan uca akis | 2 (RB rezervasyon yasam dongusu 8 adim, AE kullanici yasam dongusu 7 adim) |
| JSON Schema dogrulamasi | 3 endpoint (AE productsList, AE searchProduct, RB booking listesi) |
| Data driven | 2 endpoint, 11 kombinasyon (CSV 6 + JSON 5) |
| Art arda kosu | Her collection 3 kez; gercek bulgular her kosuda ayni, servis kesintileri ayri siniflandirildi |

Uc fail de bilincli olarak birakildi; beklenen sonuc testi gecirmek icin degistirilmedi:

- **AE-P05:** "top" aramasi adinda "top" gecmeyen iki urun donduruyor. 2. haftadaki manuel testte bu urunler fark edilmemisti; API testi bunu yakaladi (`documentation/gozlemler.md`, G-05).
- **RB-N09:** `firstname` eksikken API validasyon hatasi yerine HTTP 500 donduruyor. Sunucu hatasi beklenen validasyon hatasi kabul edilmedigi icin BUG-002 olarak raporlandi (G-11).
- **RB-N10:** `totalprice` alanina metin gonderildiginde rezervasyon yine olusturuluyor ve fiyat `null` kaydediliyor. Dokumanda alan tipi Number oldugu icin bu dokumanla celisiyor (G-12).

## Klasor yapisi

| Klasor / dosya | Icerik |
|---|---|
| `collections/` | Iki uygulamanin Postman collection dosyalari (Collection v2.1) |
| `environments/` | `AE-Test`, `RB-Test` ve ortam degistirme ornegi icin `RB-Ornek-Ortam-2` (degerler bos) |
| `test-data/` | Data driven veri dosyalari: `dd-login.csv`, `dd-search.json`, `dd-oncelik.json` |
| `documentation/` | Arastirma dokumani, uygunluk analizi, endpoint tablolari, 40 test case listesi, degisken kapsamlari, gozlemler |
| `reports/` | Newman JSON ve HTML raporlari (art arda kosular ve kontrollu fail) |

Collection icindeki klasorler:

| Klasor | Icerik |
|---|---|
| `01 - Bagimsiz Testler` | 20 test case; on kosulu olanlar kendi alt klasorunde (`Kullanici Gerektiren Testler`, `Rezervasyon Gerektiren Testler`) |
| `02 - E2E Akis` | Uctan uca akis; adimlar arasinda token ve ID degiskenle aktarilir |
| `03-Kapsam Denemesi` (AE) | Degisken kapsam onceligi ve dinamik veri denemeleri |
| `04-Data Driven`, `05-Data Driven JSON` (AE) | CSV ve JSON ile data driven testler |

## Kurulum

1. **Postman** masaustu uygulamasi (proje 12.39.0 ile hazirlandi).
2. **Node.js ve npm**.
3. Newman ve HTML reporter:

```powershell
npm install -g newman
npm install -g newman-reporter-htmlextra
```

Kurulumdan sonra terminali kapatip acin ve `newman -v` ile kontrol edin.

4. Collection ve environment dosyalarini Postman'e **Import** ile alin.

## Environment yapilandirmasi

Postman 12'de degiskenlerin degerleri yerel saklaniyor; bu yuzden export edilen environment dosyalarinda degerler bostur. Bu, sifrenin repoya girmemesini sagliyor (bkz. `documentation/degisken-kapsamlari.md`).

Postman'de import ettikten sonra degerleri doldurun:

| Environment | Degisken | Deger |
|---|---|---|
| AE-Test | `baseUrl` | `https://automationexercise.com/api` |
| RB-Test, RB-Ornek-Ortam-2 | `baseUrl` | `https://restful-booker.herokuapp.com` |
| RB-Test, RB-Ornek-Ortam-2 | `username`, `password` | Restful Booker dokumanindaki CreateToken sayfasinda yazan demo kullanici bilgileri |
| RB-Test, RB-Ornek-Ortam-2 | `accessToken`, `bookingId` | Bos birakin; script'ler doldurur |

Iki collection'da da Collection degiskeni olarak `responseTimeLimit = 3000` tanimlidir. Bu deger bir **test varsayimidir**, resmi performans gereksinimi degildir.

Newman'da ayni degerler `--env-var` ile verilir (asagidaki komutlar).

## Calistirma (Windows PowerShell)

Komutlari repo ana klasorunden ve **PowerShell**'de calistirin. Iki Windows tuzagi:

- CMD satir sonundaki devam isaretini (`) tanimaz; komutlar tek satir olarak ve PowerShell'de calistirilmalidir.
- PowerShell `cli,json,htmlextra` degerini liste olarak yorumlar; `-r` degeri tirnak icinde verilmelidir.

**Automation Exercise - bagimsiz testler ve E2E:**

```powershell
newman run collections\Automation_Exercise_API.postman_collection.json --folder "01 - Bagimsiz Testler" --folder "02 - E2E Akis" --env-var "baseUrl=https://automationexercise.com/api" --env-var "responseTimeLimit=3000" -r "cli,json,htmlextra" --reporter-json-export "reports\AE-kosu.json" --reporter-htmlextra-export "reports\AE-kosu.html"
```

**Restful Booker - bagimsiz testler ve E2E:**

```powershell
newman run collections\Restful_Booker_API.postman_collection.json --folder "01 - Bagimsiz Testler" --folder "02 - E2E Akis" --env-var "baseUrl=https://restful-booker.herokuapp.com" --env-var "responseTimeLimit=3000" --env-var "username=<KULLANICI_ADI>" --env-var "password=<SIFRE>" -r "cli,json,htmlextra" --reporter-json-export "reports\RB-kosu.json" --reporter-htmlextra-export "reports\RB-kosu.html"
```

**Data driven (CSV ve JSON):**

```powershell
newman run collections\Automation_Exercise_API.postman_collection.json --folder "04-Data Driven" -d test-data\dd-login.csv --env-var "baseUrl=https://automationexercise.com/api" --env-var "responseTimeLimit=3000"
newman run collections\Automation_Exercise_API.postman_collection.json --folder "05-Data Driven JSON" -d test-data\dd-search.json --env-var "baseUrl=https://automationexercise.com/api" --env-var "responseTimeLimit=3000"
```

Postman'in ucretsiz planinda Collection Runner veri dosyasi kabul etmedigi icin data driven calisma Newman ile yapildi (G-07).

**Art arda 3 kosu (ornek, AE):**

```powershell
1..3 | ForEach-Object { newman run collections\Automation_Exercise_API.postman_collection.json --folder "01 - Bagimsiz Testler" --folder "02 - E2E Akis" --env-var "baseUrl=https://automationexercise.com/api" --env-var "responseTimeLimit=3000" -r "cli,json,htmlextra" --reporter-json-export "reports\AE-kosu-$_.json" --reporter-htmlextra-export "reports\AE-kosu-$_.html" }
```

Not: Uctan uca akislardaki `pm.execution.setNextRequest()` yalnizca akis calistirildiginda (Runner veya Newman) devreye girer; tek tek **Send** ile calismaz. Newman'da calistigi dogrulandi.

## Raporlar

| Dosya | Icerik |
|---|---|
| `reports/AE-kosu-1..3.json/.html` | AE, 3 art arda kosu (7 Aralik): 41 request; temiz kosularda yalnizca AE-P05 fail. Bazi kosularda servis kesintisi nedeniyle HTML yanit (G-14) |
| `reports/RB-kosu-1..3.json/.html` | RB, 3 art arda kosu (7 Aralik): her biri 76 request, 112 assertion, 4 fail (RB-N09, RB-N10) |
| `reports/DD-login.*`, `reports/DD-search.*` | Data driven kosulari (7 Aralik): 6 ve 5 iterasyon, 0 fail |
| `reports/kontrollu-fail-1-hatali.*` | AE-E2E-07'de bilerek bozulan assertion: 23 assertion, 1 fail |
| `reports/kontrollu-fail-2-duzeltilmis.*` | Ayni akis duzeltildikten sonra: 23 assertion, 0 fail |

**Hassas veri notu:** Restful Booker raporlarinda, Restful Booker'in kendi dokumaninda herkese acik yazan demo kullanici bilgileri ve bu demo servisin kisa omurlu token'lari yer aliyor. Bunlar gercek bir sisteme ait bilgiler degildir; bilerek raporlarda birakildi.

## Revizyon (7 Aralik 2026)

6. hafta odevindeki geri bildirim uzerine negatif testler kesin kod ve icerik bekleyecek sekilde duzeltildi, JSON parse hatalari ve eksik alanlar artik varsayilan degerlerle gizlenmiyor, data driven beklenenleri tamamlandi ve temizlik dogrulamasi eklendi. Ayrinti: `documentation/test-case-listesi.md`, 6. bolum.

## Kurallar

- Restful Booker'da yalnizca kendi olusturdugum rezervasyonlar degistirildi ve silindi; her test olusturdugu kaydi sonunda temizler.
- Test verisi her kosuda dinamik uretilir (zaman damgali e-posta, rastgele ad, dinamik tarih); collection'lar art arda calistirilabilir.
- URL, token ve ID'ler request'lere sabit yazilmadi; degiskenlerle kullanildi.
- Dokumanla celisen sonuclar `documentation/gozlemler.md` dosyasina kaydedildi; beklenen sonuclar testleri gecirmek icin degistirilmedi.
