# Gizlilik Politikası

*Son güncelleme: 25 Aralık 2026*

Dilim, kendi WISECP kurulumunuzdaki bilgileri gösteren bir eklentidir. Panelinizde değiştirebildiği tek şey, siz izin verirseniz destek taleplerine yazdığınız yanıttır. Bu sayfa, eklentinin hangi bilgileri kullandığını ve bu bilgilerin nereye gittiğini anlatır.

## Eklentinin Sakladığı Bilgiler

| Bilgi | Nerede | Ne kadar süre |
| --- | --- | --- |
| Bağlantı adları ve WISECP adresleri | Bilgisayarınızda, `chrome.storage.local` içinde | Bağlantıyı silene veya eklentiyi kaldırana kadar |
| Dil, tema ve bildirim seçiminiz | Bilgisayarınızda, `chrome.storage.local` içinde | Siz değiştirene veya eklentiyi kaldırana kadar |
| WISECP yönetici anahtarları | Yalnızca bellekte, `chrome.storage.session` içinde | Oturumu kapatana veya tarayıcı kapanana kadar |
| Panelden gelen kayıtlar (müşteri, sipariş, fatura, hizmet, destek talebi) | Eklentinin arka planında, bellekte | 30 saniye ile 10 dakika arası veya arka plan durana kadar |
| Göndermediğiniz destek yanıtları ve son gönderdiğiniz yanıt | Yalnızca bellekte, `chrome.storage.session` içinde | Oturumu kapatana veya tarayıcı kapanana kadar |
| Bekleyen sipariş sayısı ve görülen son siparişin kayıt numarası | Yalnızca bellekte, `chrome.storage.session` içinde | Oturumu kapatana veya tarayıcı kapanana kadar |

## Bilgiler Nereye Gider

Eklenti, girdiğiniz anahtarı kullanarak **yalnızca sizin eklediğiniz WISECP adreslerine** istek gönderir. Adres `https://` ile başlıyorsa bağlantı şifrelidir. `http://` ile başlıyorsa anahtarınız ağda şifresiz gider, eklenti bunu bağlantıyı eklerken yazar. Geliştiriciye veya üçüncü bir tarafa bilgi göndermez. İçinde analiz, izleme, reklam veya uzaktan yüklenen kod yoktur. Dışarıdan yazı tipi veya betik yüklemez.

Yönetici anahtarınız girili olduğu sürece eklenti beş dakikada bir panelinize bekleyen ve son siparişleri sorar. Simgedeki sayı ve yeni sipariş bildirimi böyle çalışır. Bildirimde yalnızca sipariş numarası ve bağlantınızın adı yazar, müşteri bilgisi yazmaz. Bildirimi **Ayarlar**’dan kapatabilirsiniz.

Bir destek talebini açınca yazışması ve ekrana gelen fotoğrafları panelinizden istenir. Fotoğraflar diske yazılmaz, talebi kapatınca bellekten silinir. Müşterinin talebe eklediği parola gibi gizli bilgiler ve şifreli mesajlar gösterilmez, saklanmaz.

Yanıtınız yalnızca siz **Gönder**’e basınca panelinize gider. Müşteriye bildirimi WISECP kendi ayarlarıyla gönderir.

**Yeni Sürüme Bak** düğmesine basarsanız eklenti son sürümün numarasını GitHub’a sorar. Bu istekte anahtarınız, panelinizin adresi veya kayıtlarınız bulunmaz. GitHub yalnızca IP adresinizi görür. Düğmeye basmazsanız bu istek yapılmaz.

Demo, eklentinin içindeki örnek kayıtlarla çalışır ve ağa istek göndermez.

## İzinler

- **`storage`**: Bağlantılarınızı ve tercihlerinizi bilgisayarınızda saklar.
- **`alarms`**: Beş dakikada bir yeni sipariş olup olmadığına bakmayı sağlar.
- **`notifications`**: Yeni sipariş gelince bildirim gösterir.
- **Site erişimi (isteğe bağlı)**: Eklediğiniz her WISECP adresi için ayrıca istenir, eklenti o adresteki API'ye böyle bağlanır. Bağlantıyı silince erişim geri verilir.

## Kontrol Sizde

İstediğiniz zaman bağlantıları silebilir, oturumu kapatabilir veya eklentiyi kaldırabilirsiniz. Eklentiyi kaldırınca sakladığı her şey silinir.

## İletişim

merhaba@domatesli.com
