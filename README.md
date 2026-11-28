# 🀄 Okey Masası

Tarayıcıda hiçbir kurulum gerektirmeden oynanabilen, mobil ve masaüstü uyumlu **4 kişilik klasik Türk Okey** oyunu. Tek bir `index.html` dosyası mimarisiyle hem çevrimdışı botlarla hem de Firebase üzerinden arkadaşlarla canlı (online) oynanabilir.

![Durum](https://img.shields.io/badge/sürüm-v0.4.3-e0a82e?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Mobil%20%7C%20PWA-1b6a45?style=flat-square)
![Teknoloji](https://img.shields.io/badge/teknoloji-HTML%20%7C%20CSS%20%7C%20JS%20%7C%20Firebase-1f5fbf?style=flat-square)

👉 **[Hemen Tarayıcıda Oyna](https://poguex1.github.io/poguex1okey/)**

---

## ✨ Mevcut Özellikler (`v0.4.3`)

- **VIP Giriş & Bulut Profili:** Firebase Authentication ile şifreli VIP girişi; profil adı, 12 farklı SVG avatar ve maç/galibiyet/oran/okeyle bitiş istatistiklerinin Cloud Firestore (`profiles`) ve `localStorage` üzerinden senkronizasyonu.
- **İsimli ve Gizli Kodlu Online Odalar:** Rastgele oda kimliği ve hash'lenmiş 4 haneli gizli giriş koduyla özel masa kurma, canlı **Açık Masalar** listesi, `?oda=XXXX` davet linkiyle tek tıkla katılma ve sayfa yenilemede otomatik koltuğa dönme (reconnect).
- **Esnek Online Lobi & Akıllı Çıkış:** Maç bitiminde aynı odayla lobiye dönüş, lobide boş koltuklar arasında **"Geç"** ile yer değiştirme, maç ortasında masa sahibi çıkınca hostluğun diğer oyuncuya devredilmesi ve ayrılan oyuncuların yerine bot geçmesi.
- **Senkron 50 sn Sayaç & 2 Tur AFK Kuralı:** Tüm cihazlarda ortak `turnAt` üzerinden işleyen üst durum barı sayacı; üst üste 2 tur oynamayan online oyuncunun koltuğunun otomatik bota devredilmesi.
- **Oyun İçi Emoji Tepkileri:** Online masada 8 farklı emojiyle koltuk yanında süzülen anlık tepki balonları (2.5 sn spam korumalı).
- **Akıllı Botlar & Bot Hızı:** Kolay, Orta ve atılan taşları takip ederek elini optimize eden Zor seviye botlar; `Normal` / `Hızlı` tempo seçimi ve `12-13-1` / okey seri desteği.
- **Açılıp Kapatılabilir Seri Diz & Çift Diz:** Menü ve lobiden açılabilen yerel ıstaka düzenleyici (`Seri Diz` / `Çift Diz`), okey taşına çift dokunarak ters çevirme ve kazanan elin mini ahşap ıstakada sergilenmesi.
- **Sıfır Dosyalı Sesler:** Web Audio API ile anlık üretilen taş çekme, atma, karıştırma, normal kazanma ve özel okeyle bitiş (`winOk`) melodileri.
- **Mobil, PC ve PWA Desteği:** Masaüstünde 2 sütunlu modern kahvehane paneli ve 16:9 geniş masa; mobilde tek ekran menü, dikey 3 sıralı ıstaka, PWA manifesti ve WhatsApp/Telegram bağlantı önizleme kartı.
- **Yönetici Paneli:** Yalnızca yönetici hesabına özel kullanıcı listesi, engelleme/kaldırma, canlı oda/hayalet oda temizleme ve son giriş logları ekranı.

---

## 🗺️ Yol Haritası

- [x] **v0.3.0** — Temel oyun motoru, bot zorlukları, sesler ve GitHub Pages yayını
- [x] **v0.3.1** — Maç içi ana menüye dönüş butonu, onay penceresi ve hata düzeltmeleri
- [x] **v0.3.2** — Tek seferlik profil sistemi ve rastgele SVG avatarlar
- [x] **v0.3.3** — 50 saniye hamle süresi, kazanan elin ekranda sergilenmesi ve `12-13-1` seri desteği
- [x] **v0.3.4** — Gelişmiş bot yapay zekâsı, yandan taş alma bildirimi ve yenilenmiş profil çubuğu
- [x] **v0.3.5** — Kazananın mini ahşap ıstakası, okeyle bitiş melodisi, profil istatistikleri ve bot hızı
- [x] **v0.4.0** — Firebase VIP girişi, bulut profil/istatistik senkronu ve oda kodlu canlı (online) oyun
- [x] **v0.4.1** — PC 2 sütunlu kahvehane paneli, ikonlu üst çubuk ve geliştirilmiş lobi arayüzü
- [x] **v0.4.2** — Senkron tur süresi, 2 tur AFK kuralı, gizli kodlu isimli açık masalar ve oyun içi emoji tepkileri
- [x] **v0.4.3** — Açılıp kapatılabilir Seri/Çift Diz, lobiye dönüş, koltuk değiştirme, host devri, PWA/OG önizleme ve admin paneli
- [ ] **v1.0.0** — Kararlı tam sürüm çıkışı ve son ince ayarlar

---

## 🚀 Yerelde Çalıştırma

1. Repoyu klonla veya ZIP olarak indir.
2. `index.html` dosyasını herhangi bir modern tarayıcıda aç.
3. Dosya doğrudan bilgisayardan açıldığında Firebase yapılandırması olmadan otomatik çevrimdışı bot modunda çalışır.

---

Geliştirici: **poguex1**
