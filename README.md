# Los Santos Polis Teşkilatı (LSPT)

GTA V için tek tuşla mod açma/kapama, Türk polis/112/itfaiye/zırhlı ve yüksek gerçekçilik LSPDFR mod kataloğu, görev arkadaşı / K9 paketleri, paralel indirme motoru, tuş çakışması denetleyicisi ve dahili otomatik güncelleme aracı.

## İndirme

En güncel sürüm (**v0.13.5**): [Releases](https://github.com/bylordwz/LSPT/releases/latest)

- `LSPT.exe` — tek dosya, kurulum gerektirmez (Windows 10/11, .NET Framework 4.7.2 hazır gelir).
- `LSPT-0.13.5.zip` — `LSPT.exe`, `KURULUM.md` ve `LISANSLAR.txt` birlikte paketlenmiş sürüm.
- **SHA-256 (`LSPT.exe`):** `CD1AD941FD2B6D95E91098D87C90CE7A26B1A7EFF601470623129618FDD4BF3C`

## Öne Çıkanlar

- **EUP çok parçalı kıyafet kurulumu (`v0.13.5`):** PÖH, Jandarma, TSK gibi EUP paketlerindeki her kıyafet parçası kendi `install.txt` dosyasında belirtilen EUP ped klasörüne (`mp_m_freemode_01_...` / `mp_f_freemode_01_...`) ve `_diff_` ped dokusu yoluna yönlendirilir; böylece kask, pantolon, tişört, gömlek ve farklı hedefli yelekler birbirini ezmeden **hepsi aynı anda** kurulur.
- **Kısmi varyant seçimi ve `wardrobe.ini` birleştirme (`v0.13.5`):** Arşivde yalnız belirli iki parça bire bir aynı hedef dosyada çakışıyorsa yalnızca çakışanlar sorulur, çakışmayan diğer tüm parçalar kurulmaya devam eder. Paketlerdeki hazır `wardrobe.ini` kombinleri de oyunun `plugins\EUP\wardrobe.ini` dosyasına eklenir.
- **Çakışan modlu araçları boş araca aktarma (`v0.13.4`):** İki LML araç modu oyundaki aynı aracı (ör. `police3`) değiştiriyorsa öncekini silmek yerine kurulu olmayan boş polis/acil araçlarına (`police`, `police2`, `police4`, `fbi`, `fbi2`, `sheriff`, `sheriff2`, `pranger`, `policeold1/2`, `policet`, `riot`) model/doku ve `ELS` ayarlarıyla aktarma seçeneği sunulur.
- **`gta5-mods.com` kategori/alt alan adı yönlendirmesi düzeltildi (`v0.13.4`):** Sitede kategorisi `/paintjobs/.../download/...` veya `/player/.../download/...` olarak değişmiş 13 modun `Download` düğmesi (`tr.gta5-mods.com` dahil) artık algılanıp otomatik tıklanır.
- **Aynı anda `3` LCPDFR sitesi açabilme (`v0.13.3`):** Toplu indirmede `lcpdfr.com` site tavanı, eşzamanlı sayfa etkileşimi ve doğrulama penceresi sınırı `3`'e çıkarıldı; birden çok doğrulama penceresi açıldığında yan yana dizilir (`1560 px` altı ekranlarda basamaklı).
- **Ses paketleri, `grammar-tr` ve `acilan` klasöründen kurtarma (`v0.13.2`):** `BetterDispatchAudio` (`NormalPitch\Police Scanner`) benzeri ses paketleri stok `lspdfr\audio\scanner\` dosyalarını yedekleyerek kurar; **Türkçe sesli komut (Grammar Police)** (`TurkishGrammar.dll` + `Turkish_GrammarPolice`) doğrudan `plugins\LSPDFR\` altına kurulur. Önceden `katalog\acilan\` içinde kalmış modlar da katalogdan ve kendiliğinden kurulumla alınıp temizlenir.
- **LCPDFR Security Check `Download` düğmesi düzeltildi (`v0.13.1`):** Doğrulama tamamlandıktan sonra görünen `<button>` / `<input>` tabanlı yalın `Download` düğmesi algılanıp otomatik tıklanır; düğme hemen etkinleşmezse panel doğrulama durumunu sıfırlamadan hazır olmasını bekleyip basar.
- **PC gücüne göre paralel çoklu indirme (`v0.13.0`):** İşlemci ve RAM gücüne göre `1–6` eşzamanlı işçiyle (ör. 8 çekirdek / 16 GB RAM'de 3 işçi, güçlü PC'lerde 4–6 işçi) aynı anda farklı modları ve siteleri indirir; kurulum aşaması bağımlılık sırasına göre tek güvenli kanalda ilerler. **Ayarlar → Genel** üzerinden elle de seçilebilir.
- **Akıllı tek-örnek ve temiz kapanış (`v0.12.1`):** LSPT açıkken yeniden tıklandığında uyarı verip takılı kalmak yerine mevcut pencereyi öne getirir; penceresiz asılı kalmış eski bir süreç varsa otomatik temizler ve açılır.
- **Doğrulama sonrası anında otomatik indirme (`v0.12.0`):** `lcpdfr.com` güvenlik kontrolü tamamlandığı anda panel bunu algılar, tıklama geçmişini sıfırlar ve `Download` / `Agree & Download` düğmesine kendisi basıp indirme başlayınca pencereyi gizler.
- **Katalogda canlı arama & yerleşik tuş çakışması denetleyicisi (`v0.12.0`):** 109 mod arasında anlık arama (`Mod ara…`) ve **Modlar → Tuş çakışması** ile `ELS.ini`, `lspdfr\keys.ini`, `RagePluginHook.ini` ve tüm eklenti `.ini` dosyalarındaki çakışan tuşları tek tıkla tarama.
- **Hepsi ve tüm kategorilerde toplu indirme (`v0.11.1`):** **Mod kataloğu** alt çubuğundaki düğme seçili sekmeye göre çalışır (**Hepsi** → *Tümünü indir ve kur*, kategori sekmeleri → *Bölümün tümünü indir ve kur*, **Önce bunlar** → *Önce bunları indir ve kur*); eksik bağımlılıkları öne alır, çakışan alternatifleri ayıklar ve kaydırılabilir seçim/onay penceresiyle tek tıkta kurulum başlatır.
- **27 yeni gerçekçilik, ihbar ve Türk modu (`v0.11.0`):**
  - *Gerçekçilik:* **Prowler Radar**, **Riskier Traffic Stops (RTS)**, **Axon Signal (Bodycam & Dashcam)**, **Realistic Taser**, **Better EMS**, **Immersive Effects**, **Damage Tracker Framework**, **Police Tape**, **Radio Realism FR**, **BetterDispatchAudio** ve **SuperEvents**.
  - *İhbar paketleri:* **UnitedCallouts**, **Regular Callouts**, **Lore Callouts**, **Immersive Callouts**, **Attempted Crime Callouts** ve **Simple Callouts**.
  - *Türk modları:* **Stop The Ped & CompuLite Türkçe Yama**, **Search Items Reborn Türkçe Lokalizasyon**, **Turkish Emergency Stations**, **112 Acil Sağlık Pedi**, **Mercedes-Benz Sprinter 112 Ambulans**, **Türk İtfaiye Aracı**, **TOMA**, **Ejder Yalçın Zırhlı Araç (PÖH / TEM / Jandarma)**, **Ford Transit 350L Jandarma (ELS)** ve **S-70 PÖH Helikopteri**.
- **Detaylı günlükleme:** Program açılış/kapanış, tüm katalog indirme/kurulum/antivirüs mesajları ve beklenmeyen hataların yığın izleri otomatik olarak `%LOCALAPPDATA%\LSPT\gunluk\anahtar-YYYY-AA-GG.log` dosyasına yazılır.
- **Tek tuşla Modlar AÇ / KAPAT:** FiveM'e ya da temiz GTA V'e geçmeden önce tüm modları anında profile taşır, geri dönünce tek tıkla yerine koyar.
- **GTA V başlatma koruması:** `GTA5.exe` açık değilken **LSPDFR'ı başlat** düğmesine basıldığında uyarı verir ve Epic Games kilitlenmesini önler; GTA V açıldığında düğme RAGE Plugin Hook'u doğrudan açık oyuna bağlar.
- **Görev arkadaşı & K9 kataloğu:** `Ultimate Backup`, **Beat Partners**, **LSPDFR Partners**, **1803 Police Partner**, **AdvanceK9**, **K9 Polis Köpeği Modeli (Alman Kurdu / Malinois)**, **K9 Callouts**, **Automatic Roadblocks** ve **Tactical Response Backup** tek sekmede, `Stop The Ped` ile çakışmadan kurulur.
- **OpenIV olmadan `.oiv` kurulumu:** Dosya değiştiren ve DLC `.oiv` paketleri (EUP dahil) doğrudan LML + RageOpenV üzerinden kurulur ve tek tıkla iz bırakmadan kaldırılır.
- **Otomatik güncelleme:** Program açılışında `bylordwz/LSPT` sürüm kanalını denetler; yeni sürüm çıktığında SHA-256 ve antivirüs doğrulamasıyla tek tıkla günceller.

## Kurulum ve Lisanslar

- Ayrıntılı kurulum ve sürüm notları: [KURULUM.md](./KURULUM.md)
- Üçüncü taraf bileşen lisansları (Microsoft Edge WebView2 SDK vb.): [LISANSLAR.txt](./LISANSLAR.txt)