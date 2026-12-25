# Dilim

![Dilim, açık ve koyu görünüm](ekran/kapak.png)

WISECP müşterilerinizi, siparişlerinizi, faturalarınızı, hizmetlerinizi ve destek taleplerinizi Chrome araç çubuğundan gösteren eklenti. Yalnızca okur, panelinizde hiçbir şeyi değiştirmez.

## Ne Yapar?

<table>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/bugun.png" width="100%" alt="Bugün ekranı">
            <h3>Bugünü Toplar</h3>
            <p>Bekleyen siparişler, yanıt bekleyen talepler, geciken faturalar ve biten hizmetler tek ekranda.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/arama.png" width="100%" alt="Arama sonuçları">
            <h3>Hızlı Bulur</h3>
            <p>Bir ad yazarsınız, her bölümde nerede geçtiği görünür.</p>
        </td>
    </tr>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/talep.png" width="100%" alt="Destek talebi">
            <h3>Ayrıntıyı Açar</h3>
            <p>Talebin son mesajı, müşterinin telefonu, faturanın kalanı tek dokunuşla gelir.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/paneller.png" width="100%" alt="Panel seçimi">
            <h3>Birden Fazla Paneli Tutar</h3>
            <p>Birkaç WISECP’niz varsa aralarında geçiş yaparsınız.</p>
        </td>
    </tr>
</table>

Görüntülerdeki kişiler ve kayıtlar uydurmadır.

## Kurulum

1. Sağdaki **Releases** (sürümler) bölümünden `Dilim-0.3.0.zip` dosyasını indirin ve bir klasöre çıkarın.
2. Chrome’da `chrome://extensions` sayfasını açın, **Geliştirici modu**’nu açın.
3. **Paketlenmemiş öğe yükle** ile klasörü seçin.

## Güncelleme

**Ayarlar**’ın altındaki **Yeni Sürüme Bak**’a basın. Yeni sürüm varsa indirip eski klasörün üzerine çıkarın, sonra `chrome://extensions` sayfasında eklentinin yenileme simgesine basın. Bağlantılarınız yerinde kalır, yönetici anahtarınız yeniden sorulur.

## Başlarken

1. WISECP’nin sağ üstündeki soru işaretine basın, **API Kimlik Bilgileri** sayfasından bir yönetici anahtarı oluşturun. Anahtar `wak_` ile başlar ve yalnızca bir kez gösterilir.
2. Anahtara şu izinleri verin: `Clients/GetClients`, `Clients/GetClient`, `Clients/GetClientsStats`, `Clients/GetClientSummary`, `Orders/GetOrders`, `Orders/GetOrder`, `Invoices/GetInvoices`, `Invoices/GetInvoice`, `Services/GetServices`, `Services/GetService`, `Tickets/GetTickets`, `Tickets/GetTicket`, `Reference/GetCurrencies`.
3. Dilim’de **Bağlantı Ekle**’ye basın, panel adresinizi ve anahtarı girin, Chrome’un sorduğu izni verin. Panelinizi bağlamadan denemek için **Demoyu Dene**’ye basın.

## Güvenlik

- Anahtar yalnızca tarayıcı açıkken bellekte durur. Diske yazılmaz, tarayıcı kapanınca silinir.
- İstekler yalnızca sizin panelinize, HTTPS üzerinden gider. İzleyici yoktur.
- Bağlı olduğunuz sürece beş dakikada bir panelinize yeni sipariş sorar. Bildirimde yalnızca sipariş numarası ve bağlantı adı yazar.
- **Yeni Sürüme Bak**’a basarsanız son sürüm GitHub’a sorulur. Panelinizle ilgili hiçbir bilgi gönderilmez.
- Ayrıntılar: [Gizlilik](PRIVACY.md)

Sorular için: merhaba@domatesli.com

WISECP, sahibinin tescilli markasıdır. Dilim bağımsız bir üründür, WISECP ile bağlantılı değildir.
