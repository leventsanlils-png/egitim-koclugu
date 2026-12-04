# Eğitim Koçluğu – LGS Öğrenci Takip

8. sınıf öğrencileri ve eğitim koçları için LGS 2027 hazırlık takip uygulaması. Tek bir `index.html` dosyasıdır; kurulum gerektirmez, telefonda ve bilgisayarda tarayıcıda çalışır.

## Özellikler
- **Panel:** LGS 2027'ye (13 Haziran 2027) kalan gün, deneme net/puan grafiği, haftalık soru özeti ve hızlı erişim butonları
- **Öğrenci bilgi formu** ve koç notları, birden çok öğrenci
- **Hedef:** en iyi 100 lise listesi (taban puan, yüzdelik dilim), hedef netler ve tahmini puan, aylık hedefler, azaltmam/artırmam gerekenler
- **Günlük plan ve Pomodoro** zamanlayıcı (25/5, 4 turda bir uzun mola)
- **Soru takip, deneme ve branş deneme** çizelgeleri (net = D − Y/3)
- **Kitap ve paragraf** takibi, **okul notları** (ölçme değerlendirme)
- **"Ben nasıl ders çalışırım?"** alışkanlık testi ve öneriler
- **LGS konu dağılımı** (2020–2026) ve sınav taktikleri
- **Otomatik kayıt:** her değişiklik anında kaydedilir; yarım kalan formlar ve çalışan zamanlayıcı da korunur. Yedek sekmesinden veriler kopyalanıp geri yüklenebilir.

## Giriş
- **Koç** kendi kullanıcı adı ve şifresiyle girer; tüm öğrencileri görür, öğrenci ekler, *Hesaplar* bölümünden giriş bilgilerini yönetir.
- **Öğrenci**, koçun verdiği kullanıcı adı ve şifreyle girer ve yalnızca kendi sayfasını görür.
- Öğrenci şifreleri uygulama tarafından otomatik oluşturulur. Koç şifresi kodda yalnızca özet (SHA-256) olarak tutulur.
- Not: Veriler tarayıcıda saklandığı için giriş, aynı cihazı kullananlar arasında bir ayrım sağlar; ortak bir sunucu (ör. Firebase) bağlanmadan öğrenciler kendi telefonlarından koçun verilerine ulaşamaz.

## Kullanım
GitHub Pages açıksa uygulama şu adreste çalışır: `https://leventsanlils-png.github.io/egitim-koclugu/`

Ya da `index.html` dosyasını indirip tarayıcıda açın.

> Not: GitHub Pages sürümünde veriler kullanılan tarayıcıda (localStorage) saklanır. Cihaz değiştirirken Yedek sekmesindeki kopyala / yükle özelliğini kullanın.

> Puan hesabı ağırlık katsayılarıyla yapılan **tahmindir**; gerçek LGS puanı standart puan yöntemine göre hesaplanır.

Kaynak: Kocatepe Ortaokulu öğrenci koçluğu ajandası.
