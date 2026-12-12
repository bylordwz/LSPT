# Los Santos Polis Teşkilatı (LSPT)

GTA V için tek tuşla mod açma/kapama, Türk polis/112/itfaiye/zırhlı ve yüksek gerçekçilik LSPDFR mod kataloğu, görev arkadaşı / K9 paketleri, paralel indirme motoru, tuş çakışması denetleyicisi ve dahili otomatik güncelleme aracı.

## İndirme

En güncel sürüm (**v0.13.6**): [Releases](https://github.com/bylordwz/LSPT/releases/latest)

- `LSPT.exe` — tek dosya, kurulum gerektirmez (Windows 10/11, .NET Framework 4.7.2 hazır gelir).
- `LSPT-0.13.6.zip` — `LSPT.exe`, `KURULUM.md` ve `LISANSLAR.txt` birlikte paketlenmiş sürüm.
- **SHA-256 (`LSPT.exe`):** `EAE46B54454CEE3F8F802B79E52D74FFBF543AC5A9EC8C4EA0DD7C1C43621635`

## Öne Çıkanlar

- **EUP kıyafet çakışmalarında eski modu silmeden başka slot/dokuya aktarma (`v0.13.6`):** PÖH, JÖH, TSK gibi EUP paketleri aynı dosyaya denk geldiğinde önceki modu silmek yerine boş sonraki doku harfine (`_b_`, `_c_`, `_d_`…) ya da `.ydd`+`.ytd` birlikte EUP'taki boş kıyafet slotuna aktarılır; `plugins\EUP\wardrobe.ini` doku numaraları güncellenir ve `lspdfr\data\custom\outfits_lspt_<mod>.xml` üretilir.
- **Paralel indirme gücü ve site tavanı `5–8`'e çıkarıldı (`v0.13.6`):** Güçlü bilgisayarlarda (ör. 8 çekirdek / 16 GB RAM'de `5`, daha güçlü sistemlerde `6–8`) eşzamanlı indirme, `lcpdfr.com` site tavanı ve doğrulama penceresi yerleşimi `8` işçiye kadar çıkar (`Ayarlar → Genel` üzerinden `1–8` seçilebilir).
- **Katalog URL'leri düzeltildi (`v0.13.6`):** `112 Acil Sağlık Pedi` (`turkish-paramedic-ped`), `Turkish Emergency Stations` (`44256`), `Immersive Effects` (`39799`) ve `Immersive Callouts` (`44168`) canlı çalışan adreslerine güncellendi.
- **EUP çok parçalı kıyafet kurulumu (`v0.13.5`):** PÖH, Jandarma, TSK gibi EUP paketlerindeki her kıyafet parçası kendi `install.txt` dosyasında belirtilen EUP ped klasörüne (`mp_m_freemode_01_...` / `mp_f_freemode_01_...`) ve `_diff_` ped dokusu yoluna yönlendirilir; böylece kask, pantolon, tişört, gömlek ve farklı hedefli yelekler birbirini ezmeden **hepsi aynı anda** kurulur.
- **Kısmi varyant seçimi ve `wardrobe.ini` birleştirme (`v0.13.5`):** Arşivde yalnız belirli iki parça bire bir aynı hedef dosyada çakışıyorsa yalnızca çakışanlar sorulur, çakışmayan diğer tüm parçalar kurulmaya devam eder. Paketlerdeki hazır `wardrobe.ini` kombinleri de oyunun `plugins\EUP\wardrobe.ini` dosyasına eklenir.
- **Çakışan modlu araçları boş araca aktarma (`v0.13.4`):** İki LML araç modu oyundaki aynı aracı (ör. `police3`) değiştiriyorsa öncekini silmek yerine kurulu olmayan boş polis/acil araçlarına (`police`, `police2`, `police4`, `fbi`, `fbi2`, `sheriff`, `sheriff2`, `pranger`, `policeold1/2`, `policet`, `riot`) model/doku ve `ELS` ayarlarıyla aktarma seçeneği sunulur.
- **`gta5-mods.com` kategori/alt alan adı yönlendirmesi düzeltildi (`v0.13.4`):** Sitede kategorisi `/paintjobs/.../download/...` veya `/player/.../download/...` olarak değişmiş modların `Download` düğmesi (`tr.gta5-mods.com` dahil) artık algılanıp otomatik tıklanır.
- **Aynı anda birden çok LCPDFR sitesi açabilme (`v0.13.3`–`v0.13.6`):** Birden çok doğrulama penceresi açıldığında ekranı kaplamak yerine yan yana ya da 2 satırlı ızgara düzeninde sıralanır.
- **Ses paketleri, `grammar-tr` ve `acilan` klasöründen kurtarma (`v0.13.2`):** `BetterDispatchAudio` benzeri ses paketleri stok `lspdfr\audio\scanner\` dosyalarını yedekleyerek kurar; **Türkçe sesli komut (Grammar Police)** doğrudan `plugins\LSPDFR\` altına kurulur.
- **LCPDFR Security Check `Download` düğmesi düzeltildi (`v0.13.1`):** Doğrulama tamamlandıktan sonra görünen `<button>` / `<input>` tabanlı yalın `Download` düğmesi algılanıp otomatik tıklanır.
- **Akıllı tek-örnek ve temiz kapanış (`v0.12.1`):** LSPT açıkken yeniden tıklandığında mevcut pencereyi öne getirir; penceresiz asılı kalmış eski bir süreç varsa otomatik temizler.
- **Doğrulama sonrası anında otomatik indirme (`v0.12.0`):** `lcpdfr.com` güvenlik kontrolü tamamlandığı anda panel bunu algılar ve indirme düğmesine kendisi basar.
- **Katalogda canlı arama & yerleşik tuş çakışması denetleyicisi (`v0.12.0`):** 109 mod arasında anlık arama (`Mod ara…`) ve **Modlar → Tuş çakışması** ile tüm eklenti `.ini` dosyalarındaki çakışan tuşları tek tıkla tarama.
- **Hepsi ve tüm kategorilerde toplu indirme (`v0.11.1`):** **Hepsi**, kategori sekmeleri veya **Önce bunlar** seçiliyken tek düğmeyle toplu indirme ve kurulum.
- **27 yeni gerçekçilik, ihbar ve Türk modu (`v0.11.0`):** Prowler Radar, RTS, Axon Signal, Realistic Taser, Better EMS, Immersive Effects, Damage Tracker Framework, Police Tape, Radio Realism FR, BetterDispatchAudio, SuperEvents, 6 yeni ihbar paketi ve 10 yeni Türk polis/112/itfaiye/zırhlı modu.
- **Detaylı günlükleme, Tek tuşla Modlar AÇ / KAPAT, GTA V başlatma koruması, Görev arkadaşı & K9, OpenIV olmadan `.oiv` kurulumu ve Otomatik güncelleme.**

## Kurulum ve Lisanslar

- Ayrıntılı kurulum ve sürüm notları: [KURULUM.md](./KURULUM.md)
- Üçüncü taraf bileşen lisansları (Microsoft Edge WebView2 SDK vb.): [LISANSLAR.txt](./LISANSLAR.txt)