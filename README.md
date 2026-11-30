# ⚽ Eşit Takım Kurucu — Halı Saha Kadro & Diziliş Uygulaması

Halı saha ve takım sporları için **tek dosya (HTML)** halinde çalışan, kurulum gerektirmeyen, puan bazlı **otomatik eşit takım kurucu**, **etkileşimli halı saha diziliş tahtası**, **sosyal medya afiş oluşturucu** ve **maç merkezi** uygulaması.

🌐 **Canlı Demo (GitHub Pages):** [https://cysemih.github.io/esit-takim-kurucu/](https://cysemih.github.io/esit-takim-kurucu/)

---

## ✨ Özellikler

### ⚖️ Akıllı Eşit Takım Algoritması
- **2 ile 6 takım** arasında otomatik ve en dengeli kadro dağıtımı.
- **2-Opt Yerel Arama (Local Search) Optimizasyonu:** Çoklu başlangıçlı optimizasyonla takımlar arası toplam puan farkını, ortalama farkını ve varyansı minimuma indirir.
- **Mevki Dengeleme:** Özellikle kaleciler ve diğer mevkiler (`Kaleci`, `Defans`, `Orta Saha`, `Forvet`, `Genel`) takımlara dengeli dağıtılır.
- **Özel Kurallar:** İki oyuncunun mutlaka **Aynı Takımda** veya **Karşı Takımda** olmasını sağlayan kısıtlar eklenebilir.
- **Alternatif Bul:** Benzer denge skoruna sahip farklı kadro kombinasyonları üretir.

### 🏟️ Etkileşimli Halı Saha Dizilişi
- **Kişi Sayısına Göre Hazır Dizilişler:** `5v5` (`1-2-1-1`, `1-1-2-1 Elmas`, `1-2-2`), `6v6` (`1-2-2-1`, `1-2-1-2`, `1-3-1-1`), `7v7` (`1-2-3-1`, `1-3-2-1`), `8v8` – `11v11` (`1-4-3-3`, `1-4-4-2`, `1-4-2-3-1` vb.) veya `Otomatik (Mevkiye Göre)`.
- **Sürükle-Bırak (Mouse + Dokunmatik):** Sahadaki oyuncuları dilediğin noktaya sürükleyerek taktik dizilişi özelleştirebilirsin.
- **Forma Numarası & Oyuncu Fotoğrafı:** Her oyuncuya `1–99` arası forma numarası ve profil fotoğrafı yüklenebilir (fotoğraflar tarayıcıda otomatik kare kırpılıp hafif JPEG boyutuna sıkıştırılır).
- **Puansız Temiz Saha Görünümü:** Sahadaki karakterlerde ve paylaşılan afişlerde puanlar gizlenir; yalnızca fotoğraf, forma numarası, isim ve kaptan (`★`) göstergesi yer alır.
- **Canlı Takas & Forma Renkleri:** Sahadaki veya listedeki iki oyuncuya tıklayarak anında takas yapabilir, takım forma renklerini (7 renk paleti) değiştirebilirsin.

### 📱 Sosyal Medya & Hatıra Bilet Stüdyosu
- **Canlı Önizleme Stüdyosu:** Paylaşmadan önce görseli canlı önizle, tema değiştir ve tek tıkla indir/paylaş.
- **🎫 Hatıra Maç Bileti (Dikey Story 9:16 & Yatay 16:9):** Delikli bilet kenarları, barkod, bilet seri numarası, dizilişler ve tam kadro listesiyle stadyum tarzı hatıra maç bileti.
- **Kişiye Özel VIP Bilet:** Herhangi bir oyuncuyu seçerek o oyuncunun fotoğrafı, forma numarası ve adıyla kişiye özel VIP hatıra bileti oluştur.
- **🏆 Maç Sonucu & MVP Kartı (4:5):** Maç bittikten sonra skoru, kazananı ve MVP'yi (fotoğrafıyla birlikte) yayın kalitesinde paylaşım kartına dönüştür.
- **4 Afiş Teması:** `Gece Stadyum`, `Şampiyonlar Altın`, `Çim & Zümrüt` ve `Açık Editorial`.
- **Halı Saha Diziliş Afişleri:** `Instagram Story (9:16)`, `Gönderi / WhatsApp (4:5)` ve `Sadece Saha (PNG)`.
- **Tek Tıkla Paylaşım:** Mobil tarayıcılarda `Web Share API` ile doğrudan Instagram Story / WhatsApp paylaşımı, masaüstünde PNG indirme + hazır sosyal medya açıklaması kopyalama.

### 🏆 Lig & Turnuva Merkezi
- **Lig & Eleme Turnuvası:** `2–8` takım arası **Tek Devreli Lig**, **Çift Devreli Lig** veya **Eleme Turnuvası (Çeyrek Final → Yarı Final → Final)** oluştur. İstersen mevcut kurduğun takımları tek tıkla aktar.
- **Tarih, Gün ve Saat Fikstür Planlayıcı:** Başlangıç tarihini, oynanacak günleri (`Pzt–Paz`) ve maç saatlerini (`20:00, 21:00`) seç; tüm fikstür tarih ve saatleriyle otomatik hazırlansın.
- **Detaylı Maç İstatistikleri (Kalıcı Kayıt):** Her maç için skor, **⚽ Gol**, **🎯 Asist**, **🟨 Sarı Kart**, **🟥 Kırmızı Kart** ve **★ MVP** kayıtlarını gir; tüm veriler tarayıcıya ve yedeklere otomatik kaydedilir.
- **Otomatik Puan Durumu & Krallık Tabloları:** `O, G, B, M, AG, YG, AV, P` + son 5 maç form grafiği, eleme ağacı & şampiyon kartı, **Gol Krallığı**, **Asist Krallığı**, **MVP** ve **Disiplin** tabloları anında güncellenir.
- **Lig Sosyal Medya Afişleri:** Fikstür ve Puan Durumu + Gol/Asist Krallığı tablolarını 4 farklı temayla yüksek çözünürlüklü PNG afiş olarak indir veya sosyal medyada paylaş.

### 🧰 Maç Merkezi
- **Maç Sonucu & Otomatik ELO Güncelleme:** Maç skorunu ve MVP'yi kaydet; isteğe bağlı olarak kazanan takım oyuncularının puanı `+1`, kaybeden takımınki `−1`, MVP'nin puanı ekstra `+1` otomatik güncellensin.
- **Saha Ücreti (₺) & Ödeme Takibi:** Toplam ücreti kişi başına böler, **"Kaleciler ücretsiz"** seçeneğini destekler, ödeme yapanları (`✓ / ○`) takip eder ve kişi başı tutarı WhatsApp kadro metnine otomatik ekler.
- **Santra Kurası & Maç Kronometresi:** Animasyonlu kura çekimi ve sesli düdük uyarılı `30 / 50 / 60 dk` geri sayım sayacı.

### 💾 Çift Katmanlı Otomatik Kayıt & Yedekleme Merkezi
- **LocalStorage + IndexedDB:** Her değişiklik tarayıcıya çift katmanlı otomatik kaydedilir; sayfa kapatılıp açılsa da veriler korunur.
- **Otomatik Geri Yükleme Noktaları:** Son 6 otomatik yedek saklanır; yanlışlıkla sıfırlama yapıldığında tek tıkla geri dönülebilir.
- **Tam Yedek (JSON) & Verili HTML İndir:** Verilerini `.json` olarak yedekleyebilir veya başka bir telefon/bilgisayara taşımak için **tüm kadro ve fotoğrafların içine gömülü olduğu yeni bir `.html` dosyası** indirebilirsin.

---

## 🚀 Nasıl Kullanılır?

### Seçenek 1: Tarayıcıdan Doğrudan Kullan (Önerilen)
GitHub Pages bağlantısını açman yeterli:
👉 **[https://cysemih.github.io/esit-takim-kurucu/](https://cysemih.github.io/esit-takim-kurucu/)**

### Seçenek 2: Bilgisayarında / Telefonunda Çevrimdışı Çalıştır
1. Bu depoyu indir (`Code → Download ZIP`) veya klonla:
   ```bash
   git clone https://github.com/cySemih/esit-takim-kurucu.git
   ```
2. `index.html` dosyasına çift tıkla — hiçbir sunucu, Node.js veya kurulum gerekmeden doğrudan tarayıcında açılır.

---

## 📋 Adım Adım Kullanım Rehberi

1. **Oyuncuları Ekle:**
   - Sol üstten isim, forma numarası (`#`), mevki, güç puanı (`1–100`) ve isteğe bağlı fotoğraf ekleyerek oyuncuları kaydet.
   - Çok sayıda oyuncuyu tek seferde eklemek için **Toplu Yükle** butonunu kullan veya repodaki [`ornek-kadro.csv`](./ornek-kadro.csv) dosyasını içe aktar.
   - Desteklenen metin satır formatları:
     ```text
     Ahmet, 88, Forvet
     Mehmet, 76, Defans
     Can - 82
     Emre 91 Kaleci
     ```
2. **Maça Katılacakları Seç:**
   - Havuzda 25+ oyuncun olabilir; sadece o gün oynayacakların kutucuğunu işaretle (veya **Hızlı rastgele seçim** ile örneğin 12 kişi seç).
3. **Eşit Takım Kur:**
   - Takım sayısını seç (`2–6`), istersen **Özel Kurallar** ekle ve **Eşit Takım Kur** butonuna bas.
4. **Dizilişi Özelleştir & Paylaş:**
   - Her takım için uygun dizilişi seç (`1-2-2-1`, `1-2-3-1` vb.), gerekirse sahada oyuncuları sürükle veya iki oyuncuya tıklayıp takas et.
   - **Instagram Story (9:16)**, **Gönderi (4:5)** veya **Metin / WhatsApp Kopyala** ile kadroyu gruba gönder.
5. **Maç Sonrası:**
   - **Maç Merkezi**'nden skoru ve MVP'yi kaydet, saha ücretini bölüştür ve ödemeleri işaretle.

---

## 🛠️ Teknoloji

- Saf **HTML5 + Vanilla JavaScript + SVG + Canvas API** (sıfır build aracı, tek dosya)
- **Tailwind CSS** (CDN) + yerleşik Açık / Koyu tema desteği
- **IndexedDB + LocalStorage** çift katmanlı yerel veri kalıcılığı
- **Web Audio API** (maç süresi bitiş düdüğü) ve **Web Share API** (mobil sosyal paylaşım)

---

## 📄 Lisans

Bu proje [MIT Lisansı](./LICENSE) ile açık kaynak olarak lisanslanmıştır. Dilediğin gibi kullanabilir, geliştirebilir ve paylaşabilirsin.
