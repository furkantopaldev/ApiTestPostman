# Hafta Sonu Calisma Ozeti - 4. Hafta API Testleri

Hazirlayan: Furkan Topal
Tarih: 4 Aralik 2026

Bu hafta Automation Exercise (AE) ve Restful Booker (RB) API'leri icin Postman'de 40 test case, 2 uctan uca akis, 3 JSON Schema dogrulamasi ve 11 kombinasyonlu data driven calisma hazirladim; hepsini Newman ile komut satirindan calistirip raporladim. Asagida haftanin yedi sorusunu kendi projemden orneklerle yanitliyorum. G-xx numaralari `gozlemler.md`, test ID'leri `test-case-listesi.md` dosyasina karsilik gelir.

---

## 1. UI ve API testlerinin farki nedir? PUT ve PATCH nasil ayrilir?

**UI testi** kullanicinin gordugu ekrani test eder: buton, form, sayfa gecisi. **API testi** ise ekranin arkasindaki servisi dogrudan test eder: istek gonderir, donen durum kodunu, header'lari ve veriyi kontrol eder.

Bu hafta gordugum farklar:

- **Hiz ve kararlilik:** AE'nin 41 istekten olusan collection'i yaklasik 20 saniyede bitti. 3. haftadaki UI testlerindeki gibi eleman bekleme ve locator sorunlari yok.
- **Kesinlik:** API testinde donen her veriyi kodla tek tek kontrol edebiliyorum. 2. haftada "top" aramasini UI'da gozle kontrol edip "alakasiz urun yok" diye Pass vermistim (PROD-005). API testi (AE-P05) adinda "top" gecmeyen iki urunu ID ve adlariyla yakaladi; UI'da tekrar baktigimda gercekten oradaydilar (G-05).
- **Kapsam:** API testi yalnizca API'nin sundugu islevleri test edebilir. AE'de sepet, odeme ve yorum icin endpoint olmadigi icin 53 manuel case'in 27'si API'ye tasinamadi. Kullanicinin gordugu sey (yazi, yerlesim) de API testinde olculmez.

**PUT ve PATCH:** PUT kaydin tamamini degistirir ve tum alanlari ister; PATCH yalnizca gonderilen alanlari degistirir. RB'de yalnizca `firstname` ve `totalprice` iceren body'yi PUT ile gonderdigimde 400 Bad Request aldim; ayni body PATCH ile 200 dondu ve diger alanlar korundu (RB-P09). E2E akisinda da PATCH'ten sonra, PATCH'e dahil olmayan alanlarin PUT'taki degerlerini korudugunu dogruladim (RB-E2E-06).

## 2. HTTP 200 tek basina yeterli midir? 401 ile 403 arasindaki fark nedir?

**Hayir, yeterli degil.** HTTP 200 yalnizca istegin server'a ulastigini ve server'in bir cevap dondugunu soyler; islemin istedigim gibi gerceklestigini soylemez. Projemde iki ornek var:

- **AE:** Desteklenmeyen bir metot icin bile HTTP 200 donuyor; gercek sonuc body'deki `responseCode: 405` ve mesajda (G-01). Bu yuzden AE testlerinin hepsinde `responseCode` ve mesaji da kontrol ettim.
- **RB:** Yanlis sifreyle token isteginde HTTP 200 donuyor ama body'de token yerine `{"reason":"Bad credentials"}` var (G-13). E2E akisini yanlis sifreyle bilerek calistirdigimda "HTTP 200" testi gecti; akis yalnizca token alanini da kontrol ettigim icin durdu.

Bu yuzden her testte durum koduna ek olarak testin amacina uygun en az bir dogrulama yaptim: body'deki alan, mesaj, donen verinin gonderilenle ayni olmasi veya JSON Schema.

**401 ve 403:** Yaygin kullanimda 401, kimligin dogrulanamadigini (yetki bilgisi yok ya da gecersiz); 403 ise kimligin bilindigini ama bu isleme izin olmadigini anlatir. RB bu ayrimi yapmiyor: Hic yetki gondermedigimde de, gecersiz token gonderdigimde de 403 Forbidden donduruyor (RB-N03 - N06, G-10). Dokumanda kural olmadigi icin ilk surumde belirli bir kod beklemedim ("2xx degil" diye kontrol ettim). 7 Aralik revizyonunda bunun zayif oldugunu gordum: Sunucu yetkisiz istege 500 donse bile test gecerdi. Artik testler kesin olarak 403 ve "Forbidden" bekliyor ve kaydin degismedigini GET ile dogruluyor. Revizyonun ilk denemesinde environment yanlislikla AE sunucusunu gosteriyordu; yeni testler 404 HTML yaniti hemen yakaladi, eski testler ise gecerdi.

## 3. Environment, Collection ve Global degiskenlerin farki ve oncelik sirasi nedir?

| Kapsam | Gecerli oldugu yer | Projede ne icin kullandim |
|---|---|---|
| Global | Tum workspace | Kullanmadim; iki uygulamanin degerleri karismasin diye |
| Collection | O collection'daki tum request'ler | Ortama bagli olmayan degerler: `responseTimeLimit`, `email` |
| Environment | Secili environment'a bagli | Ortama gore degisen degerler: `baseUrl`, `username`, `password`, `accessToken`, `bookingId` |
| Data | Veri dosyasindaki bir satir | Data driven testlerde arama kelimesi ve beklenen sonuc |
| Local | Yalnizca o calistirma | Tek request'te gereken gecici degerler |

**Oncelik sirasi (deneyerek gosterdim):** Local > Data > Environment > Collection > Global.

Ayni adli `oncelikTest` degiskenini farkli kapsamlarda tanimlayip tek tek kaldirdim: Uc kapsam doluyken `environment` kazandi, environment silinince `collection`, o da silinince `global` geldi. Script ile local deger verince `local` kazandi ve diger kapsamlardaki degerler degismedi. Data kapsamini Newman ile denedim: Veri dosyasi verilince `data` kazandi (`degisken-kapsamlari.md`).

Pratikteki faydasi: Yanlis environment secili oldugunda istek yanlis sunucuya gidiyor. Bunu yanlislikla iki kez yasadim; RB request'i AE sunucusuna gitti ve 404 HTML sayfasi dondu.

## 4. Pre-request ve Post-response script ne zaman calisir? Response ID'si nasil aktarilir?

- **Pre-request (Postman 12'de "Before request"):** Istek gonderilmeden once calisir. Dinamik veri uretmek ve on kosul hazirlamak icin kullandim (benzersiz e-posta, rastgele ad, dinamik tarih).
- **Post-response ("After response"):** Cevap geldikten sonra calisir. Assertion'lari, degisken kaydini ve temizligi burada yaptim.

Script'ler collection, folder ve request seviyesinde yazilabilir ve **collection > folder > request** sirasiyla calisir. Bunu Test Results'ta gordum: AE-P07'de collection'daki yanit suresi testi en once, klasordeki "Temizlik" testi sonra, request'in kendi testleri en son listelendi. Ortak kodu bu yuzden ust seviyelere koydum:

- **Collection:** her request icin yanit suresi kontrolu
- **Folder:** "Kullanici Gerektiren Testler" ve "Rezervasyon Gerektiren Testler" klasorlerinde, her testten once kullanici/rezervasyon olusturan ve sonra silen kod
- **Request:** o teste ozgu assertion'lar

**ID aktarimi:** Bir cevaptaki degeri script ile bir degiskene kaydedip sonraki isteklerde `{{degisken}}` olarak kullandim. RB E2E akisinda:

```javascript
// RB-E2E-02 After response
pm.environment.set("bookingId", body.bookingid);
```

Sonraki adimlarda adres `{{baseUrl}}/booking/{{bookingId}}` oldu. Token da ayni sekilde `/auth` cevabindan `accessToken` degiskenine yazildi ve `Cookie: token={{accessToken}}` olarak kullanildi. Hicbir ID'yi veya token'i elle kopyalamadim.

## 5. JSON Schema ve data driven testing hangi faydalari saglar?

**JSON Schema:** Cevabin yapisini tek seferde dogrular: hangi alanlar zorunlu, tipleri ne, listelerin icinde ne var. Tek tek `pm.expect` yazmak yerine cevabin kalibini tanimliyorum. AE `productsList` cevabinda 30'dan fazla urunun her birinde `id` integer, `name`, `price`, `brand` string ve `category` object olmali diye tek bir semayla kontrol ettim. API bir gun bir alanin tipini degistirirse veya bir alani kaldirirsa test bunu yakalar. Toplam 3 endpoint icin sema yazdim.

**Data driven testing:** Ayni request'i farkli verilerle calistirmaktir. Her kombinasyon icin ayri request olusturmak yerine verileri ve beklenen sonuclari bir dosyada tutuyorum. Giris dogrulama icin tek bir request'i CSV dosyasindaki 6 senaryoyla (gecerli bilgi, hatali sifre, gecersiz e-posta, bos e-posta, bos sifre, ikisi de bos), urun aramasi icin baska bir request'i JSON dosyasindaki 5 senaryoyla calistirdim. Yeni bir senaryo eklemek icin dosyaya bir satir eklemek yetiyor.

Kisit: Postman'in ucretsiz planinda Collection Runner veri dosyasi kabul etmedi; data driven testleri Newman'in `-d` parametresiyle calistirdim (G-07).

## 6. Test verisi temizligi, dinamik veri ve tekrar calistirilabilirlik neden onemlidir?

- **Dinamik veri:** Sabit bir e-postayla kayit testi ikinci calistirmada "Email already exists!" hatasi verir (bunu AE-N10'da bilerek test ettim). Bu yuzden her calistirmada zaman damgali yeni bir e-posta urettim (ornek: `furkan.test.1796364810233.4774@example.com`).
- **Temizlik:** Test olusturdugu kaydi silmezse sistemde gereksiz veri birikir ve sonraki testler etkilenebilir. RB ortak bir demo sunucu; PDF de yalnizca kendi kayitlarimi degistirmemi istiyor. Her test olusturdugu kullaniciyi veya rezervasyonu sonunda sildi. Bir testin temizliginin calistigini Console'dan kontrol edip dogruladim (RB-N10'un olusturdugu 2643 numarali kayit).
- **Tekrar calistirilabilirlik:** Bir test, onceki calistirmadan kalan veriye bagli olmamalidir. Her iki collection'i art arda 3 kez calistirdim; her kosu birebir ayni sonucu verdi (AE 41 request / 1 fail, RB 75 request / 1 fail).

Bir ders de aldim: Ayni test bir kez on kosulda kalip sonra gecerse (AE-N09), bunu saklamadim; art arda 5 temiz kosuyla kararliligini gosterip kaydettim.

## 7. Newman ne ise yarar? Basarisiz bir API istegini nasil analiz edersin?

**Newman**, Postman collection'larini komut satirindan calistiran aractir. Bu projede su islerde kullandim:

- Collection'lari art arda 3 kez otomatik calistirmak (PowerShell dongusuyle)
- CSV ve JSON veri dosyalariyla data driven testler
- Terminal ciktisi, JSON raporu ve HTML raporu (newman-reporter-htmlextra) uretmek
- `setNextRequest` ile akis yonetimini denemek
- Ileride CI/CD'de (ornegin her kod degisikliginde) testleri otomatik calistirmak icin uygun

Rapor her kosuda request ve assertion sayilarini, basarili/basarisiz sayisini, sureyi ve her hatanin ayrintisini gosteriyor.

**Basarisiz bir istegi analiz etme adimlarim:**

1. **Hata mesajini okurum.** `expected 404 to deeply equal 200` "gelen 404, beklenen 200" demektir. Kontrollu fail calismasinda bunu raporda gordum.
2. **Istegin gercekte nasil gittigine bakarim** (Postman Console, Request Headers ve Body): Adres dogru mu, header'lar dogru mu, body gitti mi? RB-P07'deki 403'un nedeni `Cookie` yerine yanlislikla `token` adli bir header gondermemdi; RB-P08'deki 400'un nedeni ise `Content-Length: 0` olmasi, yani body'nin hic gitmemesiydi.
3. **Ortami kontrol ederim:** Dogru environment secili mi? Newman komutunda degiskenler verilmis mi?
4. **Tekrar calistiririm:** Gecici bir sorun mu (503, yavas yanit), yoksa her seferinde mi oluyor? 503 ve HTML cevaplar tekrar kosularda kayboldu (G-08, G-09); RB-N10 ise 5 calistirmada da ayni sonucu verdi.
5. **Dokumanla karsilastiririm:** Tekrarlanan ve dokumanla celisen bir davranissa bug olarak raporlarim (BUG-001). Sunucu hatasini (5xx) beklenen validasyon hatasi olarak kabul etmem: Eksik zorunlu alanda 500 donmesi bu yuzden BUG-002 oldu. Dokumanda kurali olmayan bir davranissa gozlem olarak kaydederim.

Bu hafta en cok ogrendigim sey: Bir test fail oldugunda once **kendi istegimi** kontrol etmem gerekiyor. Fail'lerin cogu kopyalanan body ve header'lardan, yanlis environment seciminden veya kaydedilmeden gonderilen request'lerden cikti. Beklenen sonucu degistirmeden once nedeni buldum.
