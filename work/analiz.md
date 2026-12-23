# Proje Analizi

## Özet ve amaç
Eski bir bilgisayar olan ZX Spectrum'a dosya aktarmak zahmetlidir. ZX.TR, telefondaki `.tap` / `.sna` dosyasını sunucuya yükletir; Spectrum, Spectranet cihazıyla bu sunucuya bağlanıp dosyayı çalıştırır.

## Hedef kitle
Spectranet sahibi retro bilgisayar meraklıları. Genellikle evde, Spectrum'un başında, telefonu tek elle tutarak, bazen loş ışıkta kullanırlar. Bu yüzden ana eylemler ekranın alt kısmından erişilebilir.

## Kullanıcı senaryoları
- Kullanıcı olarak dosya seçip yüklemek istiyorum.
- Giriş yapmadan dosya seçersem, giriş sonrasında yüklemeye devam etmek istiyorum.
- Bağlantı komutlarını kopyalamak istiyorum.
- ZX Vault'taki dosyaları görmek istiyorum.
- Yüklenen bir dosyanın silinmesine kaç gün kaldığını görmek istiyorum.
- Sunulan dosya sayısını ve son bağlantıları görmek istiyorum.

## Gereken veriler
Google hesap kimliği, dosya (ad, uzantı, içerik), Vault dosya listesi, her dosyanın silinmesine kalan gün sayısı, sunulan dosya sayacı, tarih, son 10 bağlantı saati.

## İşlevsel gereksinimler
1. Google ile giriş.
2. Yalnızca `.tap` ve `.sna` kabul etme; dosya seçme veya sürükleyip bırakma.
3. Giriş yapılmadıysa yüklemeyi kilitleme ve giriş panelini gösterme.
4. Vault listesini ve her dosyanın silinmesine kalan gün sayısını gösterme.
5. Komutları panoya kopyalama.
6. İstatistikleri gösterme.

## İşlevsel olmayan gereksinimler
- Android 14+ desteği, dikey ve yatay düzen.
- Dokunma hedefleri en az 48 × 48 dp.
- HTTPS ile iletişim; oturum bilgisinin güvenli saklanması.
- Okunabilir kontrast ve ekran okuyucu etiketleri.
- Ağ veya yükleme hatasında anlaşılır mesaj ve yeniden deneme.

## Cihaz özellikleri
İnternet, sistem dosya seçici (geniş depolama izni gerekmez), sürükle-bırak, pano, oturum için yerel depolama. Kamera, konum ve bildirim kullanılmaz.

## MVP
Google ile giriş, `.tap` / `.sna` yükleme, Vault listesi ve bağlantı komutlarını kopyalama. İstatistikler ve sürükle-bırak MVP sonrasına bırakılabilir.
