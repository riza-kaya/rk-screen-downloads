# RK Screen

Windows için ekran paylaşımı ve kullanıcı onayıyla uzaktan destek uygulaması.

**Beta 1 · 1.0.0-beta.1 · Yapı 20270101.1 · Windows x64 · Kurulum**

İki bilgisayara da yeni setup'ı kurun. Bağlantı protokolü 10'dur; `20261218.2` ve öncesiyle ekran paylaşımı veya dosya aktarımı kurulamaz. `20270101.1`; görüntüyü hiçbir profilde küçültmeyen, FPS tabanı 24 olan kademeli uyarlamalı kaliteyi, yükseltilmiş profil bit hızlarını, kurulumda ve uygulama içinde eklenebilen Windows Güvenlik Duvarı kuralını ve engel kuralı algılamayı, mutlak `SendInput` fare hareketini ve genişletilmiş tuşları, isteğe bağlı "Yönetici olarak yeniden başlat" seçeneğini, daha hızlı dosya aktarımını (32 parçalık pencere) ve sohbette tıklanabilir `http`/`https` bağlantılarını getirir. Riskli dosya uyarısı, Windows Defender ile sonradan tarama, son oturum kartı ve ağ testi önceki yapıdan devralınmıştır.

**Windows 11 uyumluluk notu (6 Ekim 2026):** Mevcut Beta 1 imzasızdır. Akıllı Uygulama Denetimi uygulamanın açılmasını tamamen engelleyebilir; imzalı paket henüz yayımlanmadı. Yeniden indirme veya güvenli mod bu engeli çözmez. Windows güvenlik korumalarını açık bırakın.

[Windows kurulumunu indir](https://github.com/meruem-sma/rk-screen-downloads/releases/download/v1.0.0-beta.1/RK-Screen-Setup-1.0.0-beta.1.exe?rk=a636e574df537d5b) · [Sürüm notları](https://github.com/meruem-sma/rk-screen-downloads/releases/tag/v1.0.0-beta.1) · [Web sitesi](https://rkscreen.com.tr)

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

## Beta sınırları

Bu sürüm test amaçlıdır. İki fiziksel bilgisayarda farklı ağlarda uzun süreli kullanım doğrulaması tamamlanmadı. Gerçek çözünürlük, FPS ve gecikme ağ ile donanım koşullarına bağlıdır; sabit FPS garantisi yoktur. Yerel IP adaylarının tercih edilmesi aynı ağdaki doğrudan bağlantıyı kolaylaştırabilir; yerel IP adresleri sinyal üzerinden karşı tarafa görünür (genel IP eklenmez).

Uygulama henüz kod imzalama sertifikasına sahip değildir; Windows tanınmayan yayıncı uyarısı gösterebilir. Yönetici uygulamaları ve UAC güvenli masaüstü normal kullanıcı yetkisiyle kontrol edilemeyebilir. "Yönetici olarak yeniden başlat" aynı kullanıcının yükseltilmiş pencerelerine yardımcı olur; UAC istemlerini ve güvenli masaüstünü kapsamaz.

Bağlantı kurulumu genel PeerJS/STUN hizmetlerine bağlıdır; çalışan varsayılan TURN yoktur. Ayarlar'daki ağ testi doğrudan (STUN) ve ayarlanmışsa aktarmalı (TURN) adayları dener; bağlantıyı garanti etmez. İsteğe bağlı TURN yapılandırılabilir. Güvenlik duvarı kuralı bazı ağlarda yardımcı olur, her ağda bağlantı garantisi değildir. Özel bağlantı altyapısı ve kalıcı doğrulanmış cihaz kimliği henüz sunulmaz. Bağlantı isteğini yalnızca tanıdığınız kişiler için onaylayın. Bağımsız güvenlik denetimi tamamlanmış değildir.

## Dosya doğrulama

Yayınla birlikte verilen `SHA256SUMS.txt` dosyası EXE'nin SHA-256 değerini içerir. PowerShell'de indirdiğiniz dosyayı kontrol edebilirsiniz:

```powershell
Get-FileHash .\RK-Screen-Setup-1.0.0-beta.1.exe -Algorithm SHA256
```

Bu yapı için beklenen değer: `a636e574df537d5b32860f7d8350bfa89afedd7717ba81b9af6c9cd9a1c04c2b` (112.718.563 bayt).

## Bu depo hakkında

Bu depo yalnızca yayın dosyaları ve sürüm açıklamaları içindir. Uygulamanın güncel kaynakları [MIT lisansıyla ayrı kaynak deposunda](https://github.com/meruem-sma/rk-screen) yayımlanır. GitHub'ın bu indirme deposunda otomatik oluşturduğu "Source code" arşivleri yalnızca belgeleri içerir.

### Code signing policy

[Kod imzalama politikası](https://github.com/meruem-sma/rk-screen/blob/main/CODE-SIGNING-POLICY.md) ve [gizlilik bilgileri](https://github.com/meruem-sma/rk-screen/blob/main/PRIVACY.md) kaynak deposundadır. Güncel yapı **20270101.1**; bakım sorumlusunun kararıyla ücretsiz imzasız setup dağıtımı sürer. Ücretli hizmet veya başvuru yapılmaz. Kurulum biçimini değiştirmek Windows güven değerlendirmesini kaldırmaz.

Hata bildirirken uygulama sürümünü, Windows sürümünü ve sorunu yeniden oluşturma adımlarını yazın. Özel dosyalarınızı, cihaz kimliğinizi veya oturum bilgilerinizi herkese açık paylaşımlara eklemeyin.
