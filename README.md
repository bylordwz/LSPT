# Los Santos Polis Teşkilatı (LSPT)

GTA V için tek tuşla mod açma/kapama, Türk polis/112/itfaiye/zırhlı ve yüksek gerçekçilik LSPDFR mod kataloğu, görev arkadaşı / K9 paketleri, paralel indirme motoru, tuş çakışması denetleyicisi ve dahili otomatik güncelleme aracı.

## İndirme

En güncel sürüm (**v0.14.1**): [Releases](https://github.com/bylordwz/LSPT/releases/latest)

- `LSPT.exe` — tek dosya, kurulum gerektirmez (Windows 10/11, .NET Framework 4.7.2 hazır gelir).
- `LSPT-0.14.1.zip` — `LSPT.exe`, `KURULUM.md` ve `LISANSLAR.txt` birlikte paketlenmiş sürüm.
- **SHA-256 (`LSPT.exe`):** `DD7AC6332AAE19BF59D066CA4E8FEC5CA25F1686BBDC62FBEDD8AE7CCB322B5F`

## Öne Çıkanlar

- **Her seçimde otomatik `[Önerilen]` seçimi ve akıllı sıralama (`v0.14.1`):** Varyant seçimlerinde (`patchday3ng` > `x64e`, `update.rpf` > `update`, `Replace` > `Add-On`, `4K`/`ELS`/`Builds` öncelikli), `.oiv` / çoklu LML paketlerinde, EUP aktarımında ve aynı araç çakışmalarında en uyumlu boş slota (ör. TOMA/Sprinter için `riot2`, Jandarma için `sheriff`, Sivil için `police4`) otomatik **`[Önerilen]`** etiketi eklenir, ilk sırada gösterilir ve varsayılan olarak seçili gelir.
- **Tek Toplu Seçim Penceresi (`v0.14.0`):** Toplu indirme/kurulum sırasında birden fazla mod seçim veya onay gerektiriyorsa (`araç slotu çakışması`, `sürüm seçimi` vb.) her mod için pencere kapanıp yeniden açılmaz; hepsi tek bir pencerede alt alta toplanır. Araç modlarına birbirinden farklı boş slotlar otomatik dağıtılır ve tek **"Seçilenleri kur"** tuşuyla hepsi kesintisiz kurulur.
- **Eski yanlış arşiv kalıntılarının otomatik temizliği (`v0.14.0`):** Önceki sürümlerdeki bozuk bağlantılardan inmiş `immersive-effects` (*MerrimackNH*) / `immersive-callouts` (*ACTPOL*) artıkları `indirilen\` ve `acilan\` klasörlerinden otomatik silinir.
- **Araç/kıyafet paketlerindeki bonus `visualsettings.dat` çakışmaları otomatik atlanır (`v0.13.9`):** *Mercedes Sprinter*, *Opel Insignia*, *Škoda Octavia* gibi araç paketleriyle gelen ek `visualsettings.dat` dosyaları yüzünden artık kurulu olan *Brighter Emergency Lights (MSTB)* (veya `gameconfig` / `kan`) modunun kaldırılması sorulmaz; mevcut özel ışık/veri modu korunup ek kopya atlanır.
- **Toplu kaldırda kurulum dosyalarını da temizleme (`v0.13.8`):** *Toplu kaldır* penceresinde varsayılan olarak işaretli gelen seçenekle kaldırılan modların (veya artık kurulu mod kalmadıysa birikmiş tüm artıkların) panel tarafından indirilen arşivleri ve geçici açılan/taranan dosyaları (`katalog\indirilen\`, `acilan\`, `tarama\`, `gecici\`) doğrudan silinir; kurulu mod yokken bile bekleyen kurulum dosyaları temizlenebilir.
- **Arşiv sürüm seçimlerinin yanına açıklama ve `[Önerilen]` işareti (`v0.13.7`):** Birden çok sürüm içeren paketlerde (`Builds`, `Flags`, `update.rpf`, `update`, EUP parçaları vb.) her seçeneğin yanında ne içerdiği (tür, `+hi` yüksek çözünürlük, dosya sayısı, boyut) yazılır ve önerilen seçenek otomatik işaretli gelir.
- **Tek alt klasörde iç çakışma varsa kardeş klasörler korunur (`v0.13.7`):** Örneğin *Turkish Emergency Stations* paketinde `Builds` kendi içinde (`update` / `update.rpf`) çakışırken `Flags` bayrak klasörü atılmayıp ikisi birlikte kurulur.
- **EUP kıyafet çakışmalarında eski modu silmeden başka slot/dokuya aktarma (`v0.13.6`):** PÖH, JÖH, TSK gibi EUP paketleri aynı dosyaya denk geldiğinde önceki modu silmek yerine boş sonraki doku harfine (`_b_`, `_c_`, `_d_`…) ya da `.ydd`+`.ytd` birlikte EUP'taki boş kıyafet slotuna aktarılır.
- **Paralel indirme gücü `5–8`'e çıkarıldı (`v0.13.6`) & Katalog URL'leri düzeltildi (`v0.13.6`) & EUP çok parçalı kurulum (`v0.13.5`) & Çakışan araçları boş araca aktarma (`v0.13.4`).**

## Kurulum ve Lisanslar

- Ayrıntılı kurulum ve sürüm notları: [KURULUM.md](./KURULUM.md)
- Üçüncü taraf bileşen lisansları (Microsoft Edge WebView2 SDK vb.): [LISANSLAR.txt](./LISANSLAR.txt)