# Park Ustası 3D — Yapay Zekaya Verilen Promptlar

**Proje:** Park Ustası 3D (Final Proje 4 – Mobil Uygulama)
**Geliştirici:** Yusuf Habib Subaşı
**Kullanılan yapay zeka:** Claude (Anthropic)
**Ödev şartları (özet):** Mobil uygulama; yapay zeka ile yapılabilir; tüm promptlar ve ekran kopyaları proje dosyasında olmalı; Play Store ve/veya AppStore'da yayınlanmalı; mağazaya yüklenen dosyalar ve APK proje dosyasında olmalı; yayından sonra en az 3 güncelleme; Hakkında kısmı.

Bu dosya, projede yapay zekaya gerçekten verilen promptları sırasıyla ve her birinin sonucunu kaydeder. Sohbetin ekran görüntüleri `ekran-goruntuleri/prompt-sohbet/` klasöründe saklanır.

---

## 1. Gün — 29 Kasım 2026

### Prompt 1 (03:32) — İlk üretim
Ödev ekranının görüntüsüyle birlikte gönderildi:

> Kankam bana bir 3d araba park oyunu yapmamız lazım bu oyun Dr. Parking gibi olmalı ama birebir aynısı olmamalı ve hocanın şartlarına uygun olmalı

**Yapay zekanın yaptığı:**
- Ödev şartlarını çıkardı ve Play Store zaman planını hazırladı. Yeni geliştirici hesaplarında 12 kişiyle 14 günlük kapalı test kuralı olduğunu belirtti.
- Tek dosyalık WebGL 3D park oyunu yazdı: direksiyon, gaz, fren ve vites kontrolleri, çarpışma ve hasar sistemi, 3 yıldız puanı, ses ve kayıt.
- Uygulama ikonu, mağaza görseli, README ve Play Store metinlerini hazırladı.
- Oyunu tarayıcıda otomatik test etti ve ekran görüntülerini aldı.

### Prompt 2 (04:11) — Genişletme isteği
Hakkında ekranı görüntüsüyle birlikte gönderildi. Özet (tam metin için sohbet ekran görüntüsüne bak):

- Seviye sayısı 10'dan 50–100'e çıkarılsın.
- Ekran görüntüleri klasöründeki Hakkında görüntüsü, gönderilen görüntüyle değiştirilsin.
- Seviyeler geçildikçe coin kazanılsın, coinlerle mağazadan farklı arabalar alınabilsin.
- Çarpma sesi daha yumuşak ama duyulur olsun.
- Promptlar dosyasının nasıl hazırlanacağı konuşuldu. Yapay zeka, hocanın istediği şeyin gerçek geliştirme kaydı olduğunu belirterek gerçek promptların kaydedilmesini önerdi.

**Yapay zekanın yaptığı:**
- Oyunu 100 seviyeye çıkardı: ilk 10 seviye elle tasarlandı, 11–100 arası 5 şablonlu bir üretici ile oluşturuldu. 10 farklı dünya ve tema ekledi.
- Her seviyenin çözülebilir olduğunu rota arama testiyle doğruladı.
- Coin sistemi ve 8 arabalı mağaza ekledi. Her arabanın hızı, hızlanması ve manevrası farklı.
- Çarpma sesini yumuşak, alçak bir "tok" sese çevirdi.
- Gönderilen Hakkında görüntüsünü ekran görüntüleri klasörüne koydu. Geliştirici adını ve e-postayı oyundaki Hakkında ekranına yazdı.

### Prompt 3 (04:30) — Gelecek planı
> Anladım cano o zaman bu kısmı bari hoca görmesin sonra beni mi kandırmaya çalışıyordun der ve haklısın zaten daha çok şey ekleyip çıkaracağız ve oyunun ilerleyişi hakkında aklımda çok şey var mesela farklı modlar ekleyip oyunda drag yarışı, serbest dünya, araba sergisi ve daha birçok şey ekleyeceğiz oyunu online yapabiliriz ileride değil mi?

**Yapay zekanın yaptığı:** Online'ın mümkün olduğunu, ama ayrı bir iş olduğunu anlattı: sunucu, gizlilik metni ve Veri güvenliği formunun güncellenmesi, hesap ve içerik kuralları, sunucu maliyeti, hile riski.
**Önerilen sıra:**
1. v1.0'ı yayınla.
2. Tek kişilik modları güncellemelerle ekle (drag yarışı, araba sergisi, serbest dünya).
3. Online özellikleri en sona, isteğe bağlı olarak bırak.

### Prompt 4 (04:33) — Promptların düzenlenmesi
> şu anlık dursun bu şekilde iyi peki bizim o konuşmamızı yeniden düzenleyebilip bana atabilir misin o zaman promt dosyası ile değişirim ben

**Yapay zekanın yaptığı:** Bu dosyayı, gerçek sohbeti sırasıyla ve düzenli biçimde yeniden yazdı.

### Prompt 5 (04:49) — Gerçek araba fikri
> peki kanka bu arabaları gerçek arabalardan yapsak olmaz mı tabi aynısını yapamayız ama logosuz ve ismini değiştirip kullansak

**Yapay zekanın yaptığı:** Belirli bir gerçek modelin ismi değiştirilerek kopyalanmayacağını, bunun fikri mülkiyet itirazı riski taşıdığını açıkladı. Onun yerine gerçek araç sınıflarına (sedan, hatchback, coupe, SUV, pikap, süper spor) dayanan, kendi özgün tasarımlarını önerdi.

---

## 2. Gün — 29 Kasım 2026 (telefonda test sonrası)

### Prompt 6 (08:53) — Telefonda denenen sürümün geri bildirimi
> Kanka kontrol butonlarını direksiyonu falan bunlara özelleştirme, butonların boyutunu ve yerini ayarlama gelmesi lazım 100 bölümün tamamı aynı 10 bölümde bir yeni mape geçiyorsun ama her mapte park yeri şekli aynı bunları değiştirmek gerek şu an için 100 bölüm yeterli en önemli sorun da şu telefonda indirip denedim ve ekranı kaydıramıyorsun yani mağazaya geldiğinde polis arabası kısmının yarısı var kalanı gözükmüyor ve kaydırıp bakamıyorsun aynı şekilde hakkında kısmında da yazının bir kısmı var ama sonrasını okuyamıyorsun aşağı kaydıramadığın için hakkında kısmına geldiğinde oyunda geri dön tuşu olmadığı için oyunu kapatıp baştan girmen gerekiyor mağazaya falan da eklememiz lazım bunu ve oyunu biraz daha gerçekçi grafiklerle yapabilir miyiz gerçek arabaları kullansak ama logo olmadan ismini da mesela passat'ı possat yaparız falan hani o şekilde olursa daha güzel olur car parking multiplayerda ki araçlar yapsak böyle araç özelleştirme sistemi falan getiririz

**Yapay zekanın yaptığı:**
- **Kaydırma hatası:** Sebebi, CSS'te tüm öğelere "dokunmayla kaydırma yok" kuralı verilmiş olmasıydı. Bilgisayarda fareyle fark edilmemişti. Mağaza, Hakkında ve seviye listesi telefonda kaydırılabilir hale getirildi.
- **Geri tuşları:** Her alt ekrana sabit geri butonu eklendi. Android'in geri tuşu da çalışıyor: oyunda duraklatır, menülerde ana menüye döner.
- **Kontrol özelleştirme:** Ana menü ve duraklatma ekranında "Kontrol Düzeni" ekranı eklendi. Her buton sürükleyerek taşınıyor, kaydırıcıyla boyutlandırılıyor. Direksiyon yerine ◀ ▶ ok butonları seçilebiliyor. Ayarlar kaydediliyor.
- **Harita çeşitliliği:** 5 yerine 8 farklı şablon yazıldı: açılı (çapraz) park, garaj bölmeleri, ortada ada, L şeklinde koridor ve döndürülmüş haritalar eklendi. Her dünyanın kendi dekoru oldu: deniz ve palmiye, çöl ve kaktüs, karlı çam, liman konteynerleri, neon tabelalar vb. 100 seviyenin hepsi rota arama testiyle yeniden doğrulandı.
- **Gerçekçi arabalar:** Kutu yerine yumuşak gövdeli modeller yapıldı: eğimli cam, tavan, jant ve far. Parlama ve yansıma efekti, yumuşak gölge, asfalt dokusu ve gece far ışığı eklendi. 8 araba özgün tasarım ve özgün isimle yapıldı.
- **Araç özelleştirme:** Mağazaya RENK (12 renk), JANT (4 stil), NEON (4 renk) ve SPOYLER sekmeleri eklendi. Satın alınanlar kaydediliyor.
- **Gerçek marka taklidi yapılmadı:** Hem fikri mülkiyet riski hem de mağaza incelemesi sebebiyle, Prompt 5'teki gibi özgün tasarım yoluna gidildi.

---

## Sonraki promptlar (verildikçe eklenecek)

Her yeni promptu verdiğin gün buraya ekle: tarih ve saat, prompt metni, yapay zekanın yaptığı iş.

### Telefonda test ve hata düzeltme
- Tarih: ____  Prompt: ____  Sonuç: ____

### Yayın hazırlığı (mağaza sayfası, gizlilik politikası, ekran görüntüleri)
- Tarih: ____  Prompt: ____  Sonuç: ____

### v1.1.0 güncellemesi
- Tarih: ____  Prompt: ____  Sonuç: ____

### v1.2.0 güncellemesi
- Tarih: ____  Prompt: ____  Sonuç: ____

### v1.3.0 güncellemesi
- Tarih: ____  Prompt: ____  Sonuç: ____
