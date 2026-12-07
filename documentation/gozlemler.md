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

## G-05: "top" aramasinda adinda "top" gecmeyen urunler donuyor (API ve UI ayni)

| Alan | Bilgi |
|---|---|
| Tarih | 1 Aralik 2026 (Gun 3) |
| Istek | AE-P05 - POST `{{baseUrl}}/searchProduct`, `search_product=top` |
| Ilgili manuel case | PROD-005 (beklenen: adinda "top" gecen urunler listelenir, alakasiz urun listelenmez) |
| Gercek HTTP status / responseCode | 200 / 200 |
| Adinda "top" gecmeyen urunler | 18 - Little Girls Mr. Panda Shirt (kategori: Tops & Shirts); 24 - Colour Blocked Shirt - Sky Blue (kategori: Tops & Shirts) |
| UI karsilastirmasi | Sitenin Products sayfasinda "top" aramasinda ayni iki urun listelendi; baska adinda "top" gecmeyen urun yok. |

Yorum:

- API ve UI ayni sonucu veriyor; UI ile API arasinda fark yok.
- Iki urunun de kategorisinde "Tops" geciyor. Aramanin urun adina ek olarak kategoriyi de kapsiyor olmasi muhtemel, ancak bu kanitlanmadi. API dokumani aramanin hangi alanlarda yapildigini tanimlamiyor.
- 2. haftadaki manuel PROD-005 kaydi (11.11.2026, Pass, "Alakasiz urunlere yer verilmedi") bugunku UI kontrolu ile celisiyor. Manuel testte bu iki urunu fark etmedim; yani hata manuel testin gercek sonuc kaydinda. (Site verisinin 11 Kasim'dan beri degisip degismedigini kanitlayamiyorum, ancak bugun hem UI hem API ayni iki urunu gosteriyor.)
- Bu fark API testinin faydasini gosteriyor: Manuel testte sonuclari gozle taradim ve iki urunu kacirdim. API testinde ise donen her urunun adi tek tek kodla kontrol edildi ve uymayan urunler ID ve adlariyla raporlandi.
- AE-P05'in Fail sonucu dogru bir tespittir; API testindeki bir hatadan kaynaklanmiyor. Beklenen sonuc manuel case'ten alindi ve degistirilmedi.
- AE-P05 sonucu manuel case'teki beklenen sonuca gore Fail olarak kaydedildi; beklenen sonuc degistirilmedi.
- Bunun bir hata mi yoksa kategoriyi de kapsayan bilincli bir arama tasarimi mi oldugu belirsiz. Gereksinim tanimli olmadigi icin bug olarak raporlanmadi; mentor ile degerlendirilecek.

## G-06: Data driven kosusunda bir iterasyonda JSON yerine HTML sayfasi dondu

| Alan | Bilgi |
|---|---|
| Tarih | 2 Aralik 2026 |
| Kosu | Newman, `04-Data Driven / DD-01`, `dd-login.csv`, 3. iterasyon ("gecersiz e-posta formati") |
| Gercek sonuc | HTTP 200, body `<html>...` ile baslayan bir HTML sayfasi; test script'i JSON okuyamadi (JSONError) |
| Tekrar | Ayni komut hemen ardindan 3 kez daha calistirildi; hata tekrarlanmadi, tum iterasyonlar JSON dondu |

Yorum:

- Ayni istek once ve sonra normal JSON (responseCode 404) dondurdu; istekte bir degisiklik yoktu.
- Automation Exercise sitesinin yogunluk aninda donduruldugu bilinen "heavy load" sayfasi olmasi muhtemel, ancak HTML'in icerigi kaydedilmedigi icin bu kanitlanmadi.
- Gecici ortam sorunu olarak kaydedildi; o iterasyon Blocked sayildi, beklenen sonuc degistirilmedi.

## G-07: Postman ucretsiz planinda Collection Runner veri dosyasi kabul etmiyor

| Alan | Bilgi |
|---|---|
| Tarih | 2 Aralik 2026 |
| Durum | Collection Runner'da "Iteration data" icin dosya secilince ucretli plana yukseltme penceresi acildi |
| Cozum | Data driven calisma Newman ile yapildi (`newman run ... -d test-data/<dosya>`) |

Yorum:

- PDF data driven testin Collection Runner ile yapilmasini istiyor; ucretsiz planda bu mumkun olmadigi icin Newman kullanildi. Mentora bildirilecek.
- Export edilen collection ve environment dosyalarinda degisken degerleri bos geliyor (Postman 12'de degerler yerel saklaniyor). Newman'da `baseUrl` ve `responseTimeLimit` komut satirindan `--env-var` ile verildi; vermeden calistirildiginda yanit suresi testi "responseTimeLimit tanimli degil" diye kaldi.

## G-08: Data driven (JSON) kosusunda yavas yanit ve 503 Service Unavailable

| Alan | Bilgi |
|---|---|
| Tarih | 2 Aralik 2026, yaklasik 11:25 |
| Kosu | Newman, `05-Data Driven JSON / DD-02`, `dd-search.json` |
| Iterasyon 1 (jeans) | HTTP 200, dogru sonuc (3 urun), ancak yanit suresi 7636 ms; 3000 ms test esigi asildi |
| Iterasyon 5 (asdasd) | HTTP 503 Service Unavailable, body HTML sayfasi; test script'i JSON okuyamadi |
| Tekrar | Birkac dakika sonra ayni komut 2 kez calistirildi; iki kosuda da hata yok |

Yorum:

- 503, sunucunun o an hizmet veremedigini bildiren bir HTTP kodudur; ayni dakikalarda yavas yanit da goruldu. Sitenin o sirada yogun oldugu dusunuluyor; kok nedeni bilinmiyor.
- G-06'daki HTML yanitinin da ayni turden olmasi muhtemel, ancak orada HTTP durum kodu kaydedilmedi.
- Iterasyon 5 Blocked olarak kaydedildi. Yanit suresi esigi degistirilmedi; esik asimi not edildi.

## G-09: Restful Booker gecici olarak 503 Service Unavailable dondu

| Alan | Bilgi |
|---|---|
| Tarih | 2 Aralik 2026, yaklasik 12:09 |
| Istek | RB klasor on kosulu POST `/auth` ve ardindan RB-P06 GET `/booking/` |
| Gercek sonuc | Iki istek de HTTP 503 ve HTML sayfa dondu (yaklasik 4.4 s); token alinamadi, on kosul basarisiz oldu |
| Tekrar | Birkac dakika sonra Ping 201 dondu; RB-P06 tekrar calistirildiginda gecti |

Yorum:

- Bir onceki /auth istegi 200 donmustu; istekte degisiklik yoktu. Gecici servis sorunu olarak kaydedildi, nedeni bilinmiyor.
- On kosul basarisiz oldugunda test, bos bookingId ile calisti. Bagimli adimlarin bu durumda atlanmasi E2E akisinda setNextRequest ile ele alinacak.

## G-10: Restful Booker yetkisiz istege 401 degil 403 donduruyor

| Alan | Bilgi |
|---|---|
| Tarih | 2 Aralik 2026 |
| Istekler | RB-N03 (PUT, yetki yok), RB-N04 (PUT, gecersiz token), RB-N05 (PATCH, yetki yok), RB-N06 (DELETE, yetki yok) |
| Gercek sonuc | Dordunde de HTTP 403, body duz metin "Forbidden" |
| Dokuman | Yetki hatasinda donecek kod tanimli degil |

Yorum:

- Yetki bilgisi hic gonderilmediginde de, gecersiz token gonderildiginde de ayni kod (403) donuyor; 401 hic gorulmedi.
- Yaygin kullanimda 401 "kimlik dogrulanamadi (yetki bilgisi yok ya da gecersiz)", 403 "kimlik biliniyor ama bu isleme izin yok" anlamina gelir. RB bu ayrimi yapmiyor. Dokumanda kural tanimli olmadigi icin bunu bug olarak raporlamiyorum. (Revizyon 7 Aralik: Testler artik kesin olarak 403 ve "Forbidden" bekliyor; once "2xx degil" kontrolu yapiliyordu.)
- Bu gozlem hafta sonu ozetindeki "401 ile 403 farki" sorusu icin kullanilacak.

## G-11: Restful Booker zorunlu alan eksik oldugunda 500 donduruyor (7 Aralik: BUG-002)

| Alan | Bilgi |
|---|---|
| Tarih | 2 Aralik 2026 |
| Istek | RB-N09 - POST `/booking`, `firstname` alani gonderilmedi, diger alanlar gecerli |
| Gercek sonuc | HTTP 500; rezervasyon olusturulmadi (bookingid yok) |
| Dokuman | `firstname` alani "opsiyonel" olarak isaretli degil; hata durumunda donecek kod tanimli degil |

Yorum:

- Islem beklendigi gibi gerceklesmedi, test Pass.
- Ancak eksik girdi icin "sunucu hatasi" (5xx) donmesi dikkat cekici; yaygin kullanimda istemci kaynakli hatalar 4xx ile bildirilir. Dokumanda kural olmadigi icin ilk degerlendirmede bug olarak raporlamamistim.
- Revizyon (7 Aralik 2026): 6. hafta odevi "sunucu hatasini beklenen validasyon hatasi olarak kabul etme" diyor. RB-N09 artik HTTP 400 bekliyor ve Fail. 7 Aralik'taki 3 kosuda da HTTP 500 "Internal Server Error" dondu. Bulgu BUG-002 olarak raporlandi (`bug-raporu-BUG-002.md`).

## G-12: Restful Booker gecersiz tipteki totalprice ile rezervasyon olusturuyor ve degeri null kaydediyor (dokumanla celisiyor)

| Alan | Bilgi |
|---|---|
| Tarih | 2 Aralik 2026 |
| Istek | RB-N10 - POST `/booking`, `"totalprice": "abc"` (Number yerine String), diger alanlar gecerli |
| Dokuman | CreateBooking'de `totalprice` tipi Number |
| Gercek sonuc | HTTP 200; rezervasyon olusturuldu (iki calistirmada bookingid 2643 ve 4505); donen kayitta `"totalprice": null` |
| Tekrar | 2 calistirmada da ayni davranis |
| Temizlik | Iki kayit da test icinde silindi (2643 ve 4505 icin DELETE yaniti 201 / "Created"). |

Yorum:

- Sunucu gecersiz degeri reddetmek yerine kabul ediyor ve sessizce null'a ceviriyor; istemciye hata bildirilmiyor, fiyat bilgisi kayboluyor.
- Dokumanda tipi Number olarak tanimlanan bir alana uymayan veri kabul edildigi icin bu, dokumanla celisen bir davranis. BUG-001 olarak raporlandi.
- Revizyon (7 Aralik 2026): RB-N10 olusan kaydin kalici durumunu GET ile de kontrol ediyor; kalici kayitta da `totalprice: null`. 7 Aralik'taki 3 kosuda ayni sonuc. Olusan kayitlar her seferinde silindi (201).
- RB-N10 Fail olarak kaydedildi; beklenen sonuc degistirilmedi.

## G-13: Restful Booker hatali giriste de HTTP 200 donuyor

| Alan | Bilgi |
|---|---|
| Tarih | 2 Aralik 2026 |
| Istek | RB-N01 - POST `/auth`, gecerli kullanici adi, yanlis sifre |
| Gercek sonuc | HTTP 200, body `{"reason":"Bad credentials"}`, token yok |

Yorum:

- Automation Exercise'teki G-01'e benzer sekilde hata sonucu HTTP kodunda degil body'de bildiriliyor.
- Yalnizca HTTP 200 kontrol eden bir test burada yanlislikla gecerdi; RB-N01 bu yuzden token alaninin yoklugunu da kontrol ediyor.

## G-14: Automation Exercise aralikli olarak JSON yerine HTML sayfa donduruyor (7 Aralik)

| Alan | Bilgi |
|---|---|
| Tarih | 7 Aralik 2026, yaklasik 13:55 - 14:00 |
| Kosu | Newman, AE `01 - Bagimsiz Testler` + `02 - E2E Akis` |
| Kesintili kosu A | AE-P08'in temizlik istegi, AE-N08 ve AE-N02 HTML sayfa aldi (`Unexpected token '<'`). Kosu 49 s surdu (normalde ~20-28 s), ortalama yanit 1162 ms. |
| Kesintili kosu B | AE-E2E-03 HTML sayfa aldi; script JSON okuyamadi. |
| Diger kosular | Yalnizca beklenen AE-P05 fail'i |

Yorum:

- HTML yanitin HTTP durum kodu bu kosularda kaydedilmedi. G-06 ve G-08 ile ayni turden, sunucu tarafli gecici bir sorun olmasi muhtemel; kok nedeni kanitlanmadi.
- Bu hatalar gercek bulgulardan ayri olarak "servis kesintisi" sinifinda kaydedildi; beklenen sonuclar degistirilmedi.
- Kesintili kosu A'da AE-P08'in temizlik istegi HTML aldigi icin o testin olusturdugu test kullanicisi silinemedi ve sitede kaldi. Temizlik hatasi raporda ayri bir assertion olarak gorundu (gizlenmedi). Kullanici, sonraki kosular her seferinde yeni e-posta urettigi icin testleri etkilemez.
- Kesintili kosu B'de AE-E2E-03'un script'i JSON okuyamadan coktugu icin "basarisizsa silmeye atla" satirina ulasilmadi; akis normal sirayla devam etti ve kullanici 06. adimda silindi. Otomasyon projesinde cleanup'in her durumda (finally/teardown) calismasi bu yuzden onemli.

---

## Acik kontroller

- Su an acik kontrol yok.

## Kapatilan kontroller (Gun 2)

- API 5 (searchProduct, `search_product=top`): HTTP 200, body'deki `responseCode` 200. Dokumanla uyumlu.
- Restful Booker PartialUpdateBooking ve DeleteBooking sayfalarinda `Cookie` ve `Authorization` header'lari var (dokumandan teyit edildi).
- Restful Booker GetBookingIds query parametreleri: firstname, lastname (String), checkin, checkout (Date, CCYY-MM-DD); hepsi opsiyonel (dokumandan teyit edildi).
- Restful Booker PartialUpdateBooking basari kodu: 200 (dokumandan teyit edildi).
- Restful Booker CreateToken: POST `/auth`, body `username` ve `password` (String), basari 200 ve `token` (String) (dokumandan teyit edildi).
