# Degisken Kapsamlari ve Oncelik Denemesi

Hazirlanma tarihi: 1 Aralik 2026 (Gun 2)
Ortam: Postman 12.39.0, Windows

Bu dosyada Postman'deki degisken kapsamlarini, ayni isimli degiskenin farkli kapsamlarda tanimlandiginda hangisinin kullanildigini gosteren denememi ve projedeki her degiskeni hangi kapsamda neden tuttugumu yaziyorum.

---

## 1. Kapsamlar

| Kapsam | Nerede tanimlanir | Ne zaman kullanirim |
|---|---|---|
| Global | Sag alttaki Globals | Butun workspace'te gecerli. Bu projede kullanmiyorum; iki uygulamanin degerleri birbirine karismasin diye. |
| Collection | Collection > Variables sekmesi | O collection'daki tum request'lerde gecerli; ortam degisse de ayni kalan degerler icin. |
| Environment | Environments paneli | Secili environment'a bagli; ortam degisince degisen degerler (adres, kullanici bilgisi) icin. |
| Data | Collection Runner'a verilen CSV/JSON dosyasi | Her iterasyonda dosyadaki bir satirin degerleri. Data driven testlerde (Gun 3). |
| Local | Script icinde `pm.variables.set()` | Gecici; yalnizca o calistirma boyunca yasar, diger kapsamlari degistirmez. |
| Dynamic | Postman'in hazir urettigi degerler (ornek `{{$guid}}`, `{{$timestamp}}`) | Benzersiz veri icin; Gun 3'te pre-request script calismasiyla birlikte incelenecek. |

### Postman 12'deki deger saklama

Postman 12'de environment tablosunda eski "Initial value / Current value" sutunlari yok, yalnizca "Value" sutunu var. Bu sutuna yazilan degerler varsayilan olarak yerel saklaniyor; paylasilan degerlerin yaninda bulut simgesi gorunuyor (kaynak: Postman blog, "A simpler and local-first variables experience").
Export denemesi (Gun 2): `RB-Test` environment'ini export ettim ve dosyada `password123` aradim. Bulunamadi; `password` anahtari dosyada var ama degeri bos. Yani yerel degerler export dosyasina girmiyor.
Bunun sonucu: Newman ile calistirirken `username` ve `password` export dosyasinda olmayacagi icin komut satirindan verilmesi gerekecek (Gun 5'te denenecek).

---

## 2. Oncelik denemesi

### 2.1 Kurulum

- Degisken adi: `oncelikTest`
- Global degeri: `global`
- Collection degeri (Automation Exercise API): `collection`
- Environment degeri (AE -Test): `environment`
- Request: `03-Kapsam Denemesi / Kapsam Onceligi`, GET `{{baseUrl}}/productsList`
- After response script:

```javascript
console.log("oncelikTest =", pm.variables.get("oncelikTest"));
```

`pm.variables.get()` degiskeni tum kapsamlarda arar ve oncelikli olani dondurur. Sonucu Postman Console'dan okudum.

### 2.2 Adimlar ve sonuclar

| Adim | Yaptigim | Tanimli kapsamlar | Console sonucu |
|---|---|---|---|
| 1 | Hicbir sey degistirmeden gonderdim | Global, Collection, Environment | `environment` |
| 2 | AE -Test'teki `oncelikTest` satirini sildim | Global, Collection | `collection` |
| 3 | Collection'daki `oncelikTest` satirini da sildim | Global | `global` |
| 4 | Silinen iki degeri geri ekledim; Before request script'ine `pm.variables.set("oncelikTest", "local");` yazdim | Local, Environment, Collection, Global | `local` |
| 5 | 4. adimdan sonra Collection ve AE -Test'teki degerlere baktim | - | Collection: `collection`, Environment: `environment` (degismedi) |

### 2.3 Sonuc

- Denemede dogrulanan sira (soldaki kazanir): **Local > Data > Environment > Collection > Global** (Data'nin yeri 2.4'teki Newman denemesiyle eklendi)
- Ayni isimli degisken birden fazla kapsamda varsa en dar kapsamdaki deger kullaniliyor.
- Local degisken yalnizca o calistirmada gecerli; Environment ve Collection'daki kalici degerleri degistirmedi.
- Data kapsami Postman arayuzunde denenemedi: ucretsiz planda Collection Runner veri dosyasi kabul etmiyor (bkz. gozlemler.md G-07). Deneme Newman ile yapildi (2.4).

### 2.4 Data kapsami denemesi (Newman, 2 Aralik 2026)

- Veri dosyasi: `test-data/dd-oncelik.json` (`oncelikTest` = `data`)
- Environment degeri komuttan: `--env-var "oncelikTest=environment"`
- Global degeri komuttan: `--global-var "oncelikTest=global"`
- Calistirilan klasor: `03-Kapsam Denemesi`

| Deneme | Tanimli kapsamlar | Console sonucu |
|---|---|---|
| 1 | Data, Environment, Global (Before request'teki local satiri `//` ile kapali) | `data` |
| 2 | Environment, Global (veri dosyasi verilmedi) | `environment` |
| 3 | Local, Data, Environment, Global (local satiri acik) | `local` |

Sonuc: Data, Environment'i geciyor; Local ise Data'yi geciyor. Boylece tam sira **Local > Data > Environment > Collection > Global** deneyerek gosterildi.

---

## 3. Projedeki degiskenler ve kapsam secimleri

Durum sutunu: **Uygulandi** = Postman'de tanimli ve kullanildi; **Planlandi** = ilgili gunde eklenecek.

| Degisken | Uygulama | Kapsam | Gerekce | Durum |
|---|---|---|---|---|
| baseUrl | AE, RB | Environment | Ortama gore degisen bir deger; ortam degistirmek icin yalnizca secili environment'i degistirmek yetsin. Request'lere sabit adres yazilmaz. | Uygulandi (AE -Test, RB-Test, RB-Ornek Ortam 2) |
| username | RB | Environment (yerel Value) | Ortama gore degisebilen kimlik bilgisi; hassas oldugu icin paylasilmaz ve export dosyasina girmemeli. | Uygulandi |
| password | RB | Environment (yerel Value) | username ile ayni gerekce. | Uygulandi |
| accessToken | RB | Environment | `/auth` cevabindan script ile yazilacak. Token o sunucuya ait oldugu icin environment'ta tutuluyor; request'e elle yazilmaz. | Planlandi (Gun 4) |
| bookingId | RB | Environment | Olusturulan rezervasyonun ID'si o sunucuda var oldugu icin environment'a bagli. Script ile yazilir, temizlik adiminda silinir. | Planlandi (Gun 4) |
| email | AE | Collection (Gun 2'de onaylandi) | Her kosuda pre-request script ile benzersiz uretilecek. Ayni akistaki birden fazla request'te kullanilacagi icin tek request'lik Local kapsam yetmez. Ortama bagli bir deger degil. | Planlandi (Gun 3) |
| productId | AE | Collection | Urun listesinden alinip sonraki dogrulamalarda kullanilacak test verisi; ortama bagli degil. Kullanilacagi yer Gun 3'te kesinlesecek. | Planlandi (Gun 3) |
| responseTimeLimit | AE, RB | Collection | Yanit suresi icin koydugum test esigi. Resmi bir performans gereksinimi degil, test varsayimi. Collection'daki tum testler ayni esigi kullansin diye collection'da. | Planlandi (Gun 3) |
| oncelikTest | AE | Global, Collection, Environment, Local | Yalnizca oncelik denemesi icin. | Uygulandi (deneme) |

### 3.1 Ikinci ornek environment

`RB-Ornek Ortam 2`, Restful Booker icin ortam degistirmeyi gostermek amaciyla olusturuldu. Ikinci gercek bir sunucu olmadigi icin `baseUrl` ayni. Ayni collection, sag ustteki environment secimi degistirilerek her iki ortamda da calistirilabilecek.

### 3.2 Acik konular

- (Kapandi, Gun 2) Collection Variables'taki `baseUrl` Gun 1'de gecici olarak tanimlanmisti. Environment onceligi kazandigi icin kullanilmiyordu; karisiklik olmasin diye iki collection'dan da sildim. Sonrasinda AE -Test seciliyken API 1 `https://automationexercise.com/api/productsList` adresine, RB-Test seciliyken Ping `https://restful-booker.herokuapp.com/ping` adresine gitti.
- Gozlem: Yanlis environment seciliyken istek yanlis sunucuya gider. RB-Test seciliyken API 1 gonderildiginde istek `https://restful-booker.herokuapp.com/productsList` adresine gitti ve 404 dondu. Collection calistirilirken dogru environment'in secili oldugu kontrol edilmeli.
