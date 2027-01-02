# RK Screen

Windows için ekran paylaşımı ve kullanıcı onayıyla uzaktan destek uygulaması.

**Sürüm 1.0.0 · Yapı 20270102.1 · Windows x64 · İmzasız topluluk sürümü**

İki bilgisayara da yeni setup'ı kurun. Bağlantı protokolü 10'dur; `20261218.2` ve öncesiyle ekran paylaşımı veya dosya aktarımı kurulamaz. `1.0.0` (yapı `20270102.1`), `20270101.1`'in tüm özelliklerini korur: çözünürlüğü hiçbir profilde küçültmeyen, FPS tabanı 24 olan kademeli uyarlamalı kalite; kurulumda ve uygulama içinde eklenebilen Windows Güvenlik Duvarı kuralı ve engel kuralı algılama; mutlak `SendInput` fare hareketi ve genişletilmiş tuşlar; isteğe bağlı "Yönetici olarak yeniden başlat"; 32 parçalık pencereli daha hızlı dosya aktarımı; sohbette tıklanabilir `http`/`https` bağlantıları. Bu sürüm ayrıca Electron'u 44.13.4'e, electron-builder'ı 26.18.0'a yükseltir, `tar` bağımlılığını 8.2.5'e sabitler ve imzasız yayın araçlarını beta etiketinden çıkarır. Riskli dosya uyarısı, Windows Defender ile sonradan tarama, son oturum kartı ve ağ testi korunur.

**Windows uyarıları:** Bu topluluk sürümü ücretsiz kod imzalama sertifikası olmadan imzasız yayımlanır (`signed: false`, `installVerified: false`). SmartScreen "Bilinmeyen yayımcı" veya antivirüs yazılımı imza/itibar eksikliği nedeniyle uyarı gösterebilir; bu bir zararlı yazılım tespiti değildir. Windows güvenlik korumalarını kapatmayın; dosyayı yalnızca bu resmî sürüm sayfasından indirin ve SHA-256 özetini doğrulayın. Akıllı Uygulama Denetimi imzasız uygulamayı engelleyebilir; imzalı paket henüz yayımlanmadı. Uzun vadeli çözüm güvenilir kod imzalama ve Microsoft'a dosya itibarı bildirimidir.

[Windows kurulumunu indir](https://github.com/riza-kaya/rk-screen-downloads/releases/download/v1.0.0/RK-Screen-Setup-1.0.0.exe?rk=ec4332cc5cb62d3f) · [Sürüm notları](https://github.com/riza-kaya/rk-screen-downloads/releases/tag/v1.0.0) · [Web sitesi](https://rkscreen.com.tr)

## Kullanım

1. Releases bölümünden setup dosyasını iki Windows bilgisayarına indirin ve sihirbazda dil, lisans onayı, kurulum dizini ve masaüstü kısayolu tercihlerinizi seçip kurulumu tamamlayın. Kurulum sırasında yönetici izni (UAC) istenirse güvenlik duvarı için gelen izin kuralı eklenir; izin vermezseniz uygulamadaki uyarı şeridinden sonradan ekleyebilirsiniz.
2. Masaüstündeki RK Screen kısayolunu açın; ekranını paylaşacak kişinin cihaz kimliğini bağlantı alanına girin.
3. Ekranını paylaşan kişi isteği ve izinleri onayladığında oturum başlar.
4. İşiniz bittiğinde uygulamadaki bağlantıyı bitirme düğmesini kullanın.

## Özellikler

- Ekran paylaşımı ve izin verilen oturumlarda klavye/fare kontrolü; fare için mutlak sanal masaüstü hareketi, genişletilmiş tuş desteği ve isteğe bağlı yönetici olarak yeniden başlatma.
- Çözünürlüğü koruyan, FPS tabanı 24 olan kademeli kalite profilleri (Otomatik 28 Mbps/60 FPS, Dengeli 18/30, Net metin 32/30, Akıcı hareket 40/60, Düşük veri 5/30; 60 Mbps üst sınır).
- Adlandırılmış işaretçiler, sohbet (tıklanabilir `http`/`https` bağlantılar) ve 32 parçalık pencereyle daha hızlı ikili kanal dosya aktarımı; riskli uzantı uyarısı ve Windows Defender ile sonradan tarama.
- Kurulumda gelen izin kuralı ekleme; Ayarlar'da Windows Güvenlik Duvarı durumu, engelleme kurallarını algılama, izin kuralı ekleme (yönetici izniyle) ve ağ testi.
- Beklenmedik kopmada son oturum özeti, rapor kaydetme ve yeniden bağlanma isteği.
- Kullanıcı tarafından yönetilen pano ve kontrol izinleri.
- Açık arayüz, bağlantı durum göstergeleri, bağlantı ayrıntıları paneli ve son oturum özetli tanılama raporu.

## Sürüm sınırları

Bu sürüm imzasız bir topluluk sürümüdür; üretim ortamı için kararlı ilan edilmedi. Temiz Windows kurulum/yükseltme kabulü, iki fiziksel bilgisayarda farklı ağlarda uzun süreli kullanım, yönetici onaylı (UAC) güvenlik duvarı kuralı ve yönetici olarak yeniden başlatma akışı henüz tamamlanmadı. Gerçek çözünürlük, FPS ve gecikme ağ ile donanım koşullarına bağlıdır; sabit FPS garantisi yoktur. Yerel IP adaylarının tercih edilmesi aynı ağdaki doğrudan bağlantıyı kolaylaştırabilir; yerel IP adresleri sinyal üzerinden karşı tarafa görünür (genel IP eklenmez).

Windows SmartScreen veya antivirüs yazılımı uyarı gösterebilir; bu bir zararlı yazılım tespiti değil, imza/itibar eksikliğidir. Yönetici uygulamaları ve UAC güvenli masaüstü normal kullanıcı yetkisiyle kontrol edilemeyebilir. "Yönetici olarak yeniden başlat" aynı kullanıcının yükseltilmiş pencerelerine yardımcı olur; UAC istemlerini ve güvenli masaüstünü kapsamaz.

Bağlantı kurulumu genel PeerJS/STUN hizmetlerine bağlıdır; çalışan varsayılan TURN yoktur. Ayarlar'daki ağ testi doğrudan (STUN) ve ayarlanmışsa aktarmalı (TURN) adayları dener; bağlantıyı garanti etmez. İsteğe bağlı TURN kullanıcı tarafından yapılandırılır. Güvenlik duvarı kuralı bazı ağlarda yardımcı olur, her ağda bağlantı garantisi değildir. Özel bağlantı altyapısı ve kalıcı doğrulanmış cihaz kimliği henüz sunulmaz. Bağlantı isteğini yalnızca tanıdığınız kişiler için onaylayın. Bağımsız güvenlik denetimi tamamlanmış değildir.

## Dosya doğrulama

Yayınla birlikte verilen `SHA256SUMS.txt` dosyası EXE'nin SHA-256 değerini içerir. PowerShell'de indirdiğiniz dosyayı kontrol edebilirsiniz:

```powershell
Get-FileHash .\RK-Screen-Setup-1.0.0.exe -Algorithm SHA256
```

Bu yapı için beklenen değer: `ec4332cc5cb62d3f1701a4cd9ca21bcea695979bd82b88244225e23e3aecdf8b` (121.550.096 bayt).

## Bu depo hakkında

Bu depo yalnızca yayın dosyaları ve sürüm açıklamaları içindir. Uygulamanın güncel kaynakları [MIT lisansıyla ayrı kaynak deposunda](https://github.com/riza-kaya/rk-screen) yayımlanır. GitHub'ın bu indirme deposunda otomatik oluşturduğu "Source code" arşivleri yalnızca belgeleri içerir.

### Code signing policy

[Kod imzalama politikası](https://github.com/riza-kaya/rk-screen/blob/main/CODE-SIGNING-POLICY.md) ve [gizlilik bilgileri](https://github.com/riza-kaya/rk-screen/blob/main/PRIVACY.md) kaynak deposundadır. Güncel yapı **20270102.1**; bakım sorumlusunun 2 Ocak 2027 kararıyla ücretsiz imzasız 1.0.0 topluluk sürümü dağıtılır (`signed: false`, `installVerified: false`). Ücretli hizmet veya başvuru yapılmaz; Windows güvenlik korumaları kapatılmaz. Kurulum biçimini değiştirmek Windows güven değerlendirmesini kaldırmaz.

Hata bildirirken uygulama sürümünü, Windows sürümünü ve sorunu yeniden oluşturma adımlarını yazın. Özel dosyalarınızı, cihaz kimliğinizi veya oturum bilgilerinizi herkese açık paylaşımlara eklemeyin.
