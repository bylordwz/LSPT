# Los Santos Polis Teşkilatı (LSPT)

GTA V için tek tuşla mod açma/kapama, Türk polis/112/itfaiye/zırhlı ve yüksek gerçekçilik LSPDFR mod kataloğu, görev arkadaşı / K9 paketleri, paralel indirme motoru, tuş çakışması denetleyicisi ve dahili otomatik güncelleme aracı.

## İndirme

En güncel sürüm (**v0.14.2**): [Releases](https://github.com/bylordwz/LSPT/releases/latest)

- `LSPT.exe` — tek dosya, kurulum gerektirmez (Windows 10/11, .NET Framework 4.7.2 hazır gelir).
- `LSPT-0.14.2.zip` — `LSPT.exe`, `KURULUM.md` ve `LISANSLAR.txt` birlikte paketlenmiş sürüm.
- **SHA-256 (`LSPT.exe`):** `44BFA276F488E66B9B394FD3C2766A8E5E4F0209019A25061880D5A238D4306D`

## Öne Çıkanlar

- **Koyu tema toplu seçim listeleri (`v0.14.2`):** Toplu mod seçimi penceresindeki açılır menüler koyu tema ile uyumlu hâle getirilerek açık zemin üstünde okunmayan yazı sorunu giderildi.
- **Her seçimde otomatik `[Önerilen]` seçimi ve akıllı sıralama (`v0.14.1`):** Varyant seçimlerinde (`patchday3ng` > `x64e`, `update.rpf` > `update`, `Replace` > `Add-On`, `4K`/`ELS`/`Builds` öncelikli), `.oiv` / çoklu LML paketlerinde, EUP aktarımında ve aynı araç çakışmalarında en uyumlu boş slota (ör. TOMA/Sprinter için `riot2`, Jandarma için `sheriff`, Sivil için `police4`) otomatik **`[Önerilen]`** etiketi eklenir, ilk sırada gösterilir ve varsayılan olarak seçili gelir.
- **Tek Toplu Seçim Penceresi (`v0.14.0`):** Toplu indirme/kurulum sırasında birden fazla mod seçim veya onay gerektiriyorsa (`araç slotu çakışması`, `sürüm seçimi` vb.) her mod için pencere kapanıp yeniden açılmaz; hepsi tek bir pencerede alt alta toplanır. Araç modlarına birbirinden farklı boş slotlar otomatik dağıtılır ve tek **"Seçilenleri kur"** tuşuyla hepsi kesintisiz kurulur.
- **Eski yanlış arşiv kalıntılarının otomatik temizliği (`v0.14.0`):** Önceki sürümlerdeki bozuk bağlantılardan inmiş `immersive-effects` (*MerrimackNH*) / `immersive-callouts` (*ACTPOL*) artıkları `indirilen\` ve `acilan\` klasörlerinden otomatik silinir.
- **Araç/kıyafet paketlerindeki bonus `visualsettings.dat` çakışmaları otomatik atlanır (`v0.13.9`):** *Mercedes Sprinter*, *Opel Insignia*, *Škoda Octavia* gibi araç paketleriyle gelen ek `visualsettings.dat` dosyaları yüzünden artık kurulu olan *Brighter Emergency Lights (MSTB)* (veya `gameconfig` / `kan`) modunun kaldırılması sorulmaz; mevcut özel ışık/veri modu korunup ek kopya atlanır.
- **Toplu kaldırda kurulum dosyalarını da temizleme (`v0.13.8`) & `[Önerilen]` arşiv açıklamaları (`v0.13.7`) & EUP ayrı slot/doku aktarma (`v0.13.6`).**

## Kurulum ve Lisanslar

- Ayrıntılı kurulum ve sürüm notları: [KURULUM.md](./KURULUM.md)
- Üçüncü taraf bileşen lisansları (Microsoft Edge WebView2 SDK vb.): [LISANSLAR.txt](./LISANSLAR.txt)