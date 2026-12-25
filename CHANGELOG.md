# Sürüm Notları

## 0.4.0, 25 Aralık 2026

- **Yazışma:** Destek talebinde bütün mesajlar, kimin ne zaman yazdığıyla.
- **Fotoğraflar** mesajın altında görünür, basınca büyür. Öbür dosyaların adı ve boyutu yazar.
- **Yanıt yazma:** İzin verirseniz müşteriye doğrudan Dilim’den yanıt yazarsınız.
- Bağlantı kopsa bile aynı yanıt iki kez gitmez, yazdığınız kaybolmaz.
- Yazışma ve fotoğraflar için anahtarınıza `Tickets/GetTicketMessages` ve `Tickets/GetTicketAttachment`, yanıt yazmak için `Tickets/AddTicketMessage` iznini ekleyin.

### Düzeltme, 25 Aralık 2026

- Panel adresi artık `http://` ile de başlayabilir, `localhost` da kabul edilir. İnternetteki bir adreste `http://` yazılırsa eklenti uyarır.
- Fatura numarası iki kez `#` ile yazılmaz.
- Müşterinin toplam geliri para birimiyle görünür.
- Bitiş tarihi olmayan hizmette yanlış tarih yazmaz.
- Ödeme dönemi ve ödeme yöntemi seçtiğiniz dilde yazar.
- Destek talebindeki dosyalar yüklendikleri adla görünür.

## 0.3.0, 25 Aralık 2026

- **Bugün** ekranı: bekleyen siparişler, yanıt bekleyen talepler, geciken faturalar ve yedi gün içinde biten hizmetler.
- **Destek** bölümü: talepler, durumu, önceliği ve son mesajı.
- Dilim simgesinin üstünde bekleyen sipariş sayısı.
- Yeni sipariş gelince Chrome bildirimi. **Ayarlar**’dan kapatılır.
- Siparişlerdeki **İşlemde** süzgeci artık boş dönmez.
- Hizmet listesi son yenileme tarihini değil bitiş tarihini gösterir.
- Destek bölümü için anahtarınıza `Tickets/GetTickets` ve `Tickets/GetTicket` izinlerini ekleyin.

## 0.2.0, 25 Aralık 2026

- **Ayarlar**’da **Yeni Sürüme Bak** düğmesi. Yalnızca siz basınca çalışır.

## 0.1.0, 25 Aralık 2026

İlk sürüm.

- Müşteriler, siparişler, faturalar ve hizmetler tek pencerede, sayıları menüde.
- Bütün bölümlerde tek arama, durum süzgeci ve kayıt ayrıntısı.
- Birden fazla WISECP paneli.
- Ağa çıkmayan örnek veri.
- Türkçe ve İngilizce, açık ve koyu görünüm.

### Düzeltme, 25 Aralık 2026

- Bağlantı ekranı, anahtarın WISECP’de hangi sayfada oluşturulacağını doğru yazar.
