# Los Santos Polis Teşkilatı (LSPT)

GTA V için tek tuşla mod açma/kapama, Türk polis/112/itfaiye/zırhlı ve yüksek gerçekçilik LSPDFR mod kataloğu, görev arkadaşı / K9 paketleri, tuş çakışması denetleyicisi ve dahili otomatik güncelleme aracı.

## İndirme

En güncel sürüm (**v0.12.0**): [Releases](https://github.com/bylordwz/LSPT/releases/latest)

- `LSPT.exe` — tek dosya, kurulum gerektirmez (Windows 10/11, .NET Framework 4.7.2 hazır gelir).
- `LSPT-0.12.0.zip` — `LSPT.exe`, `KURULUM.md` ve `LISANSLAR.txt` birlikte paketlenmiş sürüm.
- **SHA-256 (`LSPT.exe`):** `7061E4855B2F2E91E5107E0B7FD2A9957C31D4EA2115D158BA09EE56D4A6CD9E`

## Öne Çıkanlar

- **Doğrulama sonrası anında otomatik indirme (`v0.12.0`):** `lcpdfr.com` insan doğrulaması tamamlandığı anda panel bunu algılar, tıklama geçmişini sıfırlar ve `Download` / `Agree & Download` düğmesine kendisi basıp indirme başlayınca pencereyi gizler.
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