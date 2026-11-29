# Park Ustası 3D — Final Proje 4 (Mobil Uygulama)

3D araba park etme oyunu. Tek dosyalık WebGL oyunu (`www/index.html`), **Capacitor** ile Android uygulamasına (APK/AAB) sarılır.
Dr. Parking türünden esinlenen bir oyundur, birebir kopya değildir: kendi seviyeleri, kendi araç/sahne tasarımı, kendi adı ve ikonu vardır. Araçlar özgün tasarımdır; gerçek marka veya model taklidi yoktur (mağaza incelemesinde fikri mülkiyet sorunu çıkmaması için).

## 1. Hocanın şartları — kontrol listesi

| Şart | Durum |
|---|---|
| Basit ve özelliksiz olmayan mobil uygulama | ✅ 100 seviye (8 harita şablonu, 10 dünya/tema), fizik, çarpışma/hasar, yıldız, coin, 8 arabalı mağaza + araba özelleştirme (renk/jant/neon/spoyler), kontrol düzenleme, ses, kayıt |
| Yapay zeka ile oluşturulabilir | ✅ Claude ile |
| Tüm promptlar + tüm ekranların kopyası proje dosyasında | ⬜ `PROMPTLAR.md` (gerçek promptlarınla doldur) + `ekran-goruntuleri/` |
| AppStore ve/veya Play Store'da yayınlanmalı | ⬜ Play Store (adımlar aşağıda) |
| Proje dosyasında mağazaya yüklenen dosyalar + APK | ⬜ `.aab` ve `.apk` dosyalarını `teslim/` klasörüne koy |
| Yayından sonra en az 3 güncelleme | ⬜ Plan aşağıda (v1.1, v1.2, v1.3) |
| Hakkında kısmı | ✅ Ana menü → HAKKINDA |
| Excel dosyasına proje adı | ⬜ **Park Ustası 3D** yaz |

## 2. Geliştirici bilgileri

`www/index.html` içinde en üstteki `APP` satırını düzenle:

```js
const APP={name:'Park Ustası 3D',ver:'1.0.0',dev:'Yusuf Habib Subaşı',mail:'hzniksflex01@gmail.com'};
```

## 3. Bilgisayarında APK / AAB üretme (Capacitor)

Gerekenler: Node.js, Android Studio (JDK dahil). Bu klasörde:

```bash
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Park Ustası 3D" com.SENINADIN.parkustasi --web-dir=www
npx cap add android
npx cap sync
npx cap open android
```

Android Studio açılınca:

1. `android/app/src/main/AndroidManifest.xml` → `<activity ...>` etiketine `android:screenOrientation="sensorLandscape"` ekle (oyun yatay oynanır).
2. İkon: **File → New → Image Asset** → `ikon-512.png` seç.
3. Test: telefonu USB ile bağla (USB hata ayıklama açık), ▶ Run.
4. **Build → Generate Signed Bundle / APK**
   - **Android App Bundle (.aab)** → Play Store'a yüklenecek dosya
   - **APK** → hocaya teslim edilecek dosya
   - Keystore'u (`.jks`) ve şifresini **kaybetme**; her güncellemede aynı anahtar gerekir. Yedekle.

Her güncellemede: `android/app/build.gradle` içinde `versionCode` +1 (2, 3, 4…) ve `versionName` yükselt (1.1.0…); `index.html` içindeki `ver` değerini de aynı yap; `npx cap sync` çalıştır, yeniden imzalı AAB/APK üret.

## 4. Play Store zaman planı (önemli!)

Teslim: **17 Ocak 2027**. Yeni kişisel Play Console hesapları, üretime çıkmadan önce **en az 12 test kullanıcısıyla 14 gün kesintisiz kapalı test** yapmak zorunda (Google kuralı). Bu yüzden bugün başlamak gerekiyor:

| Tarih | İş |
|---|---|
| 29 Kas – 2 Ara | Play Console hesabı aç (tek seferlik 25 $), kimlik doğrulaması, AAB üret, mağaza sayfasını doldur (aşağıdaki metinler), **Kapalı test** sürümü yükle |
| 2 – 5 Ara | En az 12 kişiyi (arkadaşlar/sınıf) test grubuna ekle; hepsi davet bağlantısıyla katılıp yüklesin. 15–20 kişi al, çünkü biri çıkarsa sayaç bozulur |
| ~19 Ara | 14 gün dolunca **Üretim erişimi için başvur** → Google incelemesi (birkaç gün) |
| ~Ara sonu | Üretimde **yayın** (v1.0.0) |
| Ocak başı | **v1.1, v1.2, v1.3** güncellemeleri (her biri inceleme bekler, aralarında 1–3 gün bırak) |
| 17 Ocak | Teslim |

Çok kritik: AppStore için Apple Developer hesabı yıllık 99 $ ve Mac gerekir. Şartta "ve/veya" yazdığı için yalnızca Play Store yeterli.
Hocana, kapalı test sürecini yayın sürecinin parçası sayıp saymadığını sor; zaman çok dar.

## 5. Planlı 3 güncelleme (yayından sonra)

- **v1.1.0 — Yeni seviyeler:** 11–15. seviyeler (örn. çok katlı otopark rampası, dar paralel park, yağmurlu hava).
- **v1.2.0 — Garaj:** araba rengi seçimi, park sensörü bip sesi, titreşim geri bildirimi.
- **v1.3.0 — Gece modu + dil:** gece sahnesi (far ışıkları), İngilizce/Türkçe seçeneği, "Hakkında" ekranına sürüm notları.

Her güncellemeyi AI'a gerçekten yeni bir prompt olarak ver ve o promptu, verdiğin gün `PROMPTLAR.md`'ye ekle. Telefonda denedikçe bulduğun hataları ve fikirleri de ayrı promptlar olarak ver: hem oyun gelişir hem de günlük gerçekten dolar.

## 6. Mağaza sayfası metinleri (Türkçe)

**Başlık:** Park Ustası 3D

**Kısa açıklama (80):** Arabanı dar park yerlerine sığdır, çarpmadan ustalaş!

**Tam açıklama:**
Park Ustası 3D'de direksiyonu çevir, gaz ve frene bas, arabanı sarı çerçeveli park yerine yerleştir. 100 farklı seviyede dik park, paralel park, dar otoparklar ve engelli sokaklar seni bekliyor.

Özellikler: 100 seviye, 10 farklı dünya, 8 farklı araba (coinle satın al), gerçekçi sürüş hissi, 3 kamera açısı, çarpma ve hasar sistemi, 3 yıldızlı değerlendirme, internet gerektirmez, reklam yok.

**Gizlilik:** Uygulama kişisel veri toplamaz. Play Console'da "Veri güvenliği" bölümünde "Veri toplanmıyor" seç. Gizlilik politikası URL'i istenirse GitHub Pages / Google Sites'ta tek sayfalık bir metin yayınla ("Bu uygulama kişisel veri toplamaz.").

Grafikler: `ikon-512.png` (uygulama simgesi), `ozellik-gorseli-1024x500.png` (öne çıkan görsel). Telefon ekran görüntüleri: gerçek cihazdan al.

## 7. Dosya yapısı

```
www/index.html            oyunun tamamı
ikon-512.png              uygulama simgesi
ozellik-gorseli-1024x500.png
ekran-goruntuleri/        ekran görüntüleri (03-hakkinda.png senin gönderdiğin görüntü)
PROMPTLAR.md              AI'a verilen promptlar (sen doldur)
teslim/                   .apk ve .aab buraya
```

Ekran görüntülerini, uygulama telefonda çalışırken kendi cihazından da **tüm ekranlar için** (menü, seviye seçimi, oyun, duraklat, bitiş, hakkında) yeniden al.

## 8. Tarayıcıda hızlı deneme

`www/index.html` dosyasını Chrome'da aç. Klavye: ↑/↓ gaz (ileri/geri), ←/→ direksiyon, Boşluk fren, C kamera, Esc duraklat.

## 9. Notlar

- Seviyeler 1–10 elle tasarlandı, 11–100 şablonlardan üretildi. Her seviyenin çözülebilirliği otomatik rota aramasıyla doğrulandı (araba biraz şişirilerek, yani gerçekte biraz daha rahat). Zorluğu telefonda dene; çok zor/kolay gelen seviyeleri AI'a söyle.
- Coin: her seviyede 20 + yıldız×10 + seviye/2. Araba fiyatları 150 – 3500 coin.
- `03-hakkinda.png` oyunun ilk sürümünden; metin değiştiği için yayın öncesi telefondan yeniden al.

- Kontroller: Ana menü → KONTROL'den butonların yeri/boyutu ve direksiyon yerine ok butonları ayarlanır. Android geri tuşu desteklenir (oyunda duraklatır, menülerde geri döner).
- Harita şablonları: karşılıklı sıra, paralel, açık otopark/slalom, duvarın ardı, açılı park, garaj bölmeleri, ortada ada, L koridor. Çözülebilirlik testi için araç boyutu biraz şişirilmiştir.
- Dokunmatik kaydırma tarayıcıda simüle edilen dokunma olaylarıyla test edildi; gerçek telefonda da denemeni öneririm.
