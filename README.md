# Los Santos Polis Teşkilatı (LSPT)

GTA V için tek tuşla mod açma/kapama, Türk polis/112/itfaiye/zırhlı ve yüksek gerçekçilik LSPDFR mod kataloğu, görev arkadaşı / K9 paketleri, paralel indirme motoru, tuş çakışması denetleyicisi ve dahili otomatik güncelleme aracı.

## İndirme

En güncel sürüm (**v0.13.7**): [Releases](https://github.com/bylordwz/LSPT/releases/latest)

- `LSPT.exe` — tek dosya, kurulum gerektirmez (Windows 10/11, .NET Framework 4.7.2 hazır gelir).
- `LSPT-0.13.7.zip` — `LSPT.exe`, `KURULUM.md` ve `LISANSLAR.txt` birlikte paketlenmiş sürüm.
- **SHA-256 (`LSPT.exe`):** `06FB05544707A0FB4688E59DE6728A853CF98CBA35B81E2EDDB60319C2130BF3`

## Öne Çıkanlar

- **Arşiv sürüm seçimlerinin yanına açıklama ve `[Önerilen]` işareti (`v0.13.7`):** Birden çok sürüm içeren paketlerde (`Builds`, `Flags`, `update.rpf`, `update`, EUP parçaları vb.) her seçeneğin yanında ne içerdiği (tür, `+hi` yüksek çözünürlük, dosya sayısı, boyut) yazılır ve önerilen seçenek otomatik işaretli gelir.
- **Tek alt klasörde iç çakışma varsa kardeş klasörler korunur (`v0.13.7`):** Örneğin *Turkish Emergency Stations* paketinde `Builds` kendi içinde (`update` / `update.rpf`) çakışırken `Flags` bayrak klasörü atılmayıp ikisi birlikte kurulur.
- **EUP kıyafet çakışmalarında eski modu silmeden başka slot/dokuya aktarma (`v0.13.6`):** PÖH, JÖH, TSK gibi EUP paketleri aynı dosyaya denk geldiğinde önceki modu silmek yerine boş sonraki doku harfine (`_b_`, `_c_`, `_d_`…) ya da `.ydd`+`.ytd` birlikte EUP'taki boş kıyafet slotuna aktarılır; `plugins\EUP\wardrobe.ini` doku numaraları güncellenir ve `lspdfr\data\custom\outfits_lspt_<mod>.xml` üretilir.
- **Paralel indirme gücü ve site tavanı `5–8`'e çıkarıldı (`v0.13.6`):** Güçlü bilgisayarlarda (ör. 8 çekirdek / 16 GB RAM'de `5`, daha güçlü sistemlerde `6–8`) eşzamanlı indirme, `lcpdfr.com` site tavanı ve doğrulama penceresi yerleşimi `8` işçiye kadar çıkar (`Ayarlar → Genel` üzerinden `1–8` seçilebilir).
- **Katalog URL'leri düzeltildi (`v0.13.6`):** `112 Acil Sağlık Pedi` (`turkish-paramedic-ped`), `Turkish Emergency Stations` (`44256`), `Immersive Effects` (`39799`) ve `Immersive Callouts` (`44168`) canlı çalışan adreslerine güncellendi.
- **EUP çok parçalı kıyafet kurulumu (`v0.13.5`):** PÖH, Jandarma, TSK gibi EUP paketlerindeki her kıyafet parçası kendi `install.txt` dosyasında belirtilen EUP ped klasörüne ve `_diff_` ped dokusu yoluna yönlendirilir; kask, pantolon, tişört ve farklı hedefli yelekler birbirini ezmeden **hepsi aynı anda** kurulur.
- **Çakışan modlu araçları boş araca aktarma (`v0.13.4`):** İki LML araç modu aynı aracı değiştiriyorsa öncekini silmek yerine boş polis/acil araçlarına model/doku ve `ELS` ayarlarıyla aktarma seçeneği sunulur.
- **`gta5-mods.com`, LCPDFR Security Check `Download`, çoklu LCPDFR penceresi, ses paketleri, `acilan` kurtarma, tuş çakışması denetleyicisi, toplu indirme ve otomatik güncelleme.**

## Kurulum ve Lisanslar

- Ayrıntılı kurulum ve sürüm notları: [KURULUM.md](./KURULUM.md)
- Üçüncü taraf bileşen lisansları (Microsoft Edge WebView2 SDK vb.): [LISANSLAR.txt](./LISANSLAR.txt)