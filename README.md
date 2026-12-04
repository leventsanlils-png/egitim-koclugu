# Eğitim Koçluğu – LGS Öğrenci Takip

8. sınıf öğrencileri ve eğitim koçları için **LGS 2027** hazırlık takip uygulaması.
Bilgisayarda, tablette ve telefonda çalışır; cihaza uygulama olarak yüklenebilir (PWA). Kurulum, sunucu ya da üyelik gerektirmez.

**▶ Uygulamayı aç:** https://leventsanlils-png.github.io/egitim-koclugu/

<p align="center">
  <img src="docs/ekran-goruntuleri/bilgisayar.png" alt="Bilgisayarda panel" width="720"><br>
  <img src="docs/ekran-goruntuleri/tablet.png" alt="Tablette panel" width="300">
  <img src="docs/ekran-goruntuleri/telefon.png" alt="Telefonda panel" width="180">
</p>

## Özellikler

| Bölüm | Ne yapar? |
|---|---|
| **Panel** | LGS'ye (13 Haziran 2027) kalan gün, hızlı erişim butonları, deneme net/puan grafiği, haftalık soru özeti |
| **Yönetici Paneli** | Öğrenci hesabı oluşturma (kullanıcı adı ve şifre otomatik), şifre yenileme, tüm girişleri kopyalama |
| **Profil** | Öğrenci bilgi formu ve koç notları |
| **Hedef** | En iyi 100 lise (taban puan, yüzdelik dilim), hedef netler ve tahmini puan, aylık hedefler |
| **Plan · Pomodoro** | Günlük görev listesi, 25/5 dakika zamanlayıcı, 4 turda bir uzun mola |
| **Soru takip / Deneme / Branş deneme** | Doğru-yanlış girişi, net (D − Y÷3), aylık başarı yüzdesi, Türkiye ortalamasıyla karşılaştırma |
| **Okuma** | Kitap takibi (veli onayı) ve paragraf soru kitapları |
| **Okul notları** | Sınav ve sözlü notları, dönem ortalamaları |
| **Çalışma alışkanlığı** | "Ben nasıl ders çalışırım?" testi ve kişisel öneriler |
| **Konu dağılımı** | 2020–2026 LGS soru dağılımı, tamamlanan konuları işaretleme |
| **Taktikler** | Sınav öncesi ve sınav sırasında uygulanacak öneriler |
| **Yedek** | Tüm verileri kopyalama ve geri yükleme |

## Giriş

- **Yönetici girişi** (koç/öğretmen): Giriş ekranında *Yönetici girişi*ni seçip şifreyi yazın. Yönetici tüm öğrencileri görür ve hesapları yönetir. Yönetici şifresi depoda yer almaz; koda yalnızca SHA-256 özeti yazılıdır. İlk girişten sonra *Yönetici Paneli → Yönetici (koç) hesabı* bölümünden şifrenizi değiştirebilirsiniz.
- **Öğrenci girişi:** Yöneticinin oluşturduğu kullanıcı adı ve şifreyle girilir. Öğrenci yalnızca kendi sayfasını görür.
- Giriş, büyük-küçük harfe ve Türkçe karakterlere (ç/c, ş/s …) duyarsızdır.

## Cihaza yükleme

| Cihaz | Nasıl? |
|---|---|
| **Bilgisayar (Chrome / Edge)** | Adres çubuğundaki *Yükle* simgesine ya da uygulamadaki **⤓ Yükle** butonuna tıklayın |
| **Android** | Uygulamadaki **⤓ Yükle** butonu ya da Chrome menüsü → *Ana ekrana ekle* |
| **iPhone / iPad** | Safari'de *Paylaş* → *Ana Ekrana Ekle* |

Yüklenen uygulama internet yokken de açılır; yeni sürüm yayınlandığında kendini otomatik günceller.

## Veriler nerede saklanır?

Veriler, uygulamanın açıldığı **tarayıcıda** (localStorage) saklanır ve her değişiklikte otomatik kaydedilir.
Bu nedenle bir cihazda girilen veriler başka bir cihazda görünmez. Cihaz değiştirirken *Yedek* bölümündeki **kopyala / yükle** özelliğini kullanın.
Öğrencilerin kendi cihazlarından ortak verilere ulaşması için ileride bir sunucu veritabanı (ör. Firebase) bağlanabilir.

> Puan hesabı ağırlık katsayılarıyla (Türkçe, Matematik, Fen ×4; diğerleri ×1) yapılan bir **tahmindir**; resmî LGS puanı standart puan yöntemiyle hesaplanır.

## Dosyalar

```
index.html               Uygulamanın tamamı (HTML, CSS, JavaScript tek dosyada)
manifest.webmanifest     Cihaza yükleme bilgileri (ad, ikon, renkler, kısayollar)
sw.js                    Çevrimdışı çalışma ve otomatik güncelleme
icons/                   Uygulama ikonları
docs/ekran-goruntuleri/  README görselleri
```

## Kendi bilgisayarınızda çalıştırma

```bash
git clone https://github.com/leventsanlils-png/egitim-koclugu.git
cd egitim-koclugu
python3 -m http.server 8000
# tarayıcıda http://localhost:8000 adresini açın
```

## Kaynak

İçerik, Kocatepe Ortaokulu öğrenci koçluğu ajandasından (öğrenci bilgi formu, hedef çizelgeleri, Pomodoro, soru ve deneme takip çizelgeleri, LGS konu dağılımları, sınav taktikleri) uyarlanmıştır.

## Lisans

[MIT](LICENSE)
