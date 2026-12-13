# Los Santos Polis Teşkilatı (LSPT) 0.14.11 — Kurulum

Bu klasörde üç dosya var:

- `LSPT.exe` — programın kendisi. Kurulum istemez, tek dosyadır.
- `KURULUM.md` — bu not.
- `LISANSLAR.txt` — programın içindeki Microsoft bileşeninin (Edge WebView2) lisansı.

**Ne işe yarar:** GTA V'in LSPDFR polis modunu iki kişi Radmin VPN üzerinden birlikte oynamak için.
Odaya katılınca oda sahibinin ek modları (eklentilerin ve çağrıların `lspdfr\audio` sesleri dahil) sana iner;
oyunda birbirinizi görürsünüz (karakter, araç, siren, ateş). Şimdilik çağrılar herkese ayrı gelir; ortak çağrı
ve kovalamaca sonraki sürümlerde.

**Mod kataloğu.** Programın solundaki **Mod kataloğu** sayfasında Türk polis, PÖH, JÖH ve jandarma
kıyafetleri, Türk polis araçları, siren ve plakalar, gerçekçi grafik ve en sevilen LSPDFR eklentileri var.
Bir modun **İndir ve kur** düğmesine basınca program dosyayı resmi sitesinden kendisi indirir, virüs
taramasından geçirir (Kaspersky ya da Windows Defender) ve doğru yere kurar; gerektirdiği modları da sorup
önce onları kurar. Alttaki **Önce bunları indir ve kur**, "Önce bunlar" listesinde eksik olanların hepsini
sırayla kurar (EUP gibi büyük paketler uzun sürer; **Vazgeç** ile durdurabilirsin). Programın indiremediklerini
(NaturalVision, OpenIV gibi) **Sayfayı aç**'tan kendin indirirsin; program onu İndirilenler'de bulur ve **Kur**'a
basınca kurar. **Kaldır** her şeyi eski hâline getirir. Bir odaya bağlıyken katalog kapalıdır; oda sahibinin
kurduğu modlar sana zaten iner.

**Yeni (0.14.11):**
- **RAGE Plugin Hook çift enjeksiyon / günlük dosyası kilidi çökme koruması:** `RAGEPluginHook.exe` GTA V'e bağlandıktan sonra yükleyici işlemini kapatıp oyun içinde çalışmaya devam ettiğinde, önceden **"LSPDFR'ı başlat"**a ikinci kez basılınca `Hook:InitializeLog()` açık olan `RagePluginHook.log` dosyasını silemeyip oyunu çökertiyordu (`0xe0434352`). Panel artık `RagePluginHook.log` kilidini de denetleyerek ikinci başlatmayı engelleyip uyarı verir.

**Yeni (0.14.10):**
- **Toplu indirme içinde "Alternatif Mod Seçimi" kutusu (`Siren` ve `Polislik & MDT`):** `Türk Siren Sesleri 2.0` ↔ `ARMAS Expert-W100 siren` ile `Stop The Ped + Ultimate Backup + CompuLite` ↔ `Policing Redefined + External Police Computer` artık sarı *"Çakıştığı için atlananlar"* uyarısı olarak kenara atılmaz; toplu indirme penceresinde koyu açılır seçim kutusuyla sunulur ve diğer tarafa geçildiğinde mevcut eski alternatif otomatik kaldırılıp seçilen mod grubu kurulur.

**Yeni (0.14.9):**
- **`Çarşı ve Mahalle Bekçisi`, `Fiat Egea Polis ve Jandarma`, `Opel Insignia 2016 Yeni Türk Polisi` artık atlanmaz:** Önceden çakışma nedeniyle atlanan bu Türk ped ve araçları artık *Trafik Polisi*, *Fiat Egea Polis (V3)* ve *Opel Insignia Türk Polisi* ile birlikte farklı boş birimlere / boş araç slotlarına veya otomatik Add-On'a (`egeajnd`, `insignia2`) taşınarak birlikte kurulur. `Çakıştığı için atlananlar` listesinde yalnız gerçekten uyumsuz olan siren/STP/MDT alternatifleri (`ARMAS Siren`, `Policing Redefined`, `External Police Computer`) kalır.

**Yeni (0.14.8):**
- **Eşzamanlı (`5`–`8` işçili) virüs tarama & arşiv açma havuzu:** Toplu kurulumda yalnızca indirmeler değil, indirilen veya depoda hazır bekleyen arşivlerin virüs taraması ve `acilan\` içine açılması da bilgisayarın donanım gücüne göre (`5` işçiyle, güçlü PC'de `8`'e kadar) eşzamanlı çalışır; tekil oyun kopyalayıcısı beklemeden hazır modları art arda oyun klasörüne yerleştirir.

**Yeni (0.14.7):**
- **Çakışan Türk Polis Pedlerini silmeden farklı polis birimine aktarma (`s_m_y_cop_01` → `s_m_y_ranger_01`, `s_m_m_fibsec_01`, `s_m_m_ciasec_01` vb.):** *Yeni Türk Polisleri (TEM / Narkotik / Asayiş)* ve *Polis Asayiş Şube* gibi aynı `s_m_y_cop_01` karakterini kullanan Türk polis pedlerinden biri kurulu iken diğerini kurduğunuzda artık "eski ped kaldırılsın mı?" diye sormaz; ikincisi boş bir polis/birim karakterine otomatik aktarılır (toplu indirmede **Toplu mod seçimi** içinde farklı boş birimler dağıtılır) ve `lspdfr\data\custom\agency_lspt_tr.xml` her iki pedi birlikte oyuna bağlar.

**Yeni (0.14.6):**
- **`ScriptHookVDotNet (nightly)` → `ScriptHookVDotNet Enhanced` otomatik yükseltmesi ve `GunShot Wound 2 (GSW2)` kilidinin açılması:** Oyun klasöründe zaten `ScriptHookVDotNet (nightly)` kuruluysa bile **Türk LSPD Paketi** / **Hepsi** toplu indirmelerinde artık `ScriptHookVDotNet Enhanced` ve `GunShot Wound 2 (GSW2)` çakışma listesinde atlanmaz; `ScriptHookVDotNet Enhanced` kurulumda eski nightly sürümünü (`ScriptHookVDotNet-Loader.asi` dahil) kendiliğinden temizleyip yükseltir ve `GSW2` sorunsuz kurulur.

**Yeni (0.14.5):**
- **`686 Callouts` dahili Türkçe desteği & `Safer Chases` bağlantısı düzeltildi:** `686 Callouts — Türkçe Yama` (`44709`) bağlantısından başka bir texture arşivi (`hwyvf_sign_1.dds`) geldiği ve 686 Callouts'ın kendi içinde `Translations\tr\` Türkçe çeviri barındırdığı doğrulandı; artık ayrı yama indirilmez ve `686 Callouts` kurulduğunda `686CalloutsCustom.ini` içindeki `Language = TURKISH` ayarı otomatik açılır. Ayrıca yanlış dosyaya (`SRU Riot`) giden `Safer Chases` bağlantısı çalışan `gta5-mods.com` (`Eddlm`) sayfasına taşındı ve eski yanlış indirilen arşiv kalıntıları (`c686-tr`, `safer-chases`) açılışta otomatik temizlenir.

**Yeni (0.14.4):**
- **`lcpdfr.com` bozuk bağlantılar düzeltildi ve ölü sayfa algılama eklendi:** `686 Callouts — Türkçe Yama` (`datafile/44709`), `Safer Chases Redux` (`45233`) ve `Enhanced Weapon Control` bağlantıları güncellendi; siteden kaldırılmış olan `Immersive Dispatch` (`28322`) ve `DeLuca's County Callouts — Türkçe Yama` (`38317`) kaldırıldı. Ayrıca `lcpdfr.com` `2D161/1` veya `404` hatası veren sayfalar artık tarayıcı penceresini bekletmeden temiz hata ile atlar.

**Yeni (0.14.3):**
- **Otomatik Add-On Araç Dönüştürme (Sınırsız Türk Aracı + `TOMA` / `Türk İtfaiye Aracı` Çakışma Çözümü):** 16 acil/polis araç slotunun tamamı doluyken gelen tam araç modelleri (`Dacia Duster`, `Ford Connect` vb.) otomatik olarak Add-On ek araca (`stream\` + `vehicles.meta` + `carvariations.meta`) dönüştürülür (`[Önerilen]`). Üstelik **Türk İtfaiye Aracı** gibi yalnızca doku (`.ytd`) içeren bir mod, `firetruk` slotundaki **TOMA** ile çakışırsa eski `TOMA` silinmeden otomatik olarak **`toma` Add-On** aracına taşınır; **TOMA + Türk İtfaiye Aracı** birlikte çalışır.
- **"Türk LSPD Paketi" Filtresi ve 25 Yeni Gerçekçilik / Türk Modu:** Katalogda **"Türk LSPD Paketi"** sekmesi eklendi (`GunShot Wound 2 v1.0.3` + `ScriptHookVDotNet Enhanced`, `Realistic Euphoria Reactions`, `Enhanced Weapon Control`, `Safer Chases`, `ClearTheWayV`, `Custom Pullover`, `Restrain The Deceased`, `Keep Calm`, `Immersive Dispatch`, `Policing Redefined` + `External Police Computer` alternatifi, `EUP Vest & Earpiece`, `EUP Serve & Rescue`, `Jandarma Ped`, `Bekçi Ped`, `Dacia Duster`, `Hyundai Accent Admire`, `Ford Connect`, `686 Callouts Türkçe Yama`, `Yobbin Callouts`, `MCCallouts`, `DeLuca's County Callouts` + Türkçe yaması).
- **Police Locker & Garage Türk Teşkilatı Entegrasyonu:** Kurulu Türk EUP/Ped/Araç (Add-On dahil) modlarından otomatik `lspdfr\data\custom\agency_lspt_tr.xml` ve `duty_selection_lspt.xml` (`Emniyet Genel Müdürlüğü (EGM)`, `Polis Özel Harekât (PÖH)`, `Jandarma Genel Komutanlığı (JGK)`) üretilir.

**Yeni (0.14.2):**
- **Toplu seçim penceresi koyu tema açılır listesi:** Seçim kutularındaki açık renk açılır menü arka planı nedeniyle beyaz yazıların okunmama sorunu düzeltildi; açılır listeler koyu tema (`#151B23` arka plan, yüksek kontrastlı açık yazı ve mavi seçili vurgusu) ile yenilendi.

**Yeni (0.14.1):**
- **Her seçim ekranında otomatik `[Önerilen]` seçimi ve akıllı sıralama:** Varyant seçimlerinde (`patchday3ng` > `x64e`, `update.rpf` > `update`, `Replace` > `Add-On`, `4K`/`ELS`/`Builds` öncelikli), `.oiv` / çoklu LML paketlerinde, EUP çakışma aktarımında ve aynı araç çakışmalarında en uyumlu boş slota (ör. TOMA/Sprinter için `riot2`, Jandarma için `sheriff`, Sivil için `police4`) otomatik **`[Önerilen]`** etiketi eklenir, ilk sırada gösterilir ve varsayılan olarak seçili gelir. Toplu seçim penceresinde de her mod kartı kendi dağıttığı `[Önerilen]` seçeneğiyle hazır gelir; yeni oyuncuların tek tek tahmin etmesi gerekmez.

**Yeni (0.14.0):**
- **Tek Toplu Seçim Penceresi (`Toplu mod seçimi`):** Toplu indirme/kurulum sırasında birden fazla mod seçim veya onay gerektiriyorsa (`araç slotu çakışması`, `sürüm seçimi` vb.) her mod için pencere kapanıp yeniden açılmaz; hepsi tek bir pencerede alt alta toplanır. Araç modlarına birbirinden farklı boş slotlar otomatik dağıtılır ve tek **"Seçilenleri kur"** tuşuyla hepsi kesintisiz kurulur.
- **Eski yanlış arşiv kalıntılarının otomatik temizliği:** Önceki sürümlerdeki bozuk bağlantılardan inmiş `immersive-effects` (*MerrimackNH*) / `immersive-callouts` (*ACTPOL*) artıkları `indirilen\` ve `acilan\` klasörlerinden otomatik silinir.

**Yeni (0.13.9):**
- **Araç/kıyafet paketlerindeki bonus `visualsettings.dat` (ve oyun veri dosyası) çakışmaları otomatik atlanır:** *Mercedes Sprinter*, *Opel Insignia*, *Škoda Octavia* gibi araç paketleriyle birlikte gelen ek `visualsettings.dat` dosyaları yüzünden artık kurulu olan *Brighter Emergency Lights (MSTB)* (veya `gameconfig` / `kan`) modunun kaldırılması sorulmaz; mevcut özel ışık/veri modu korunup paket içindeki bonus kopya atlanır ve araç kurulumu normal devam eder.

**Yeni (0.13.8):**
- **Toplu kaldırda kurulum dosyalarını da temizleme:** *Toplu kaldır* penceresinde varsayılan olarak işaretli gelen seçenekle kaldırılan modların (veya artık kurulu mod kalmadıysa birikmiş tüm artıkların) panel tarafından indirilen arşivleri ve geçici açılan/taranan dosyaları (`katalog\indirilen\`, `acilan\`, `tarama\`, `gecici\`) doğrudan silinir; kurulu mod yokken bile bekleyen kurulum dosyaları temizlenebilir.

**Yeni (0.13.7):**
- **Arşiv sürüm seçimlerinin yanına açıklama ve `[Önerilen]` işareti eklendi:** Birden çok sürüm içeren paketlerde (`Builds`, `Flags`, `update.rpf`, `update`, EUP parçaları vb.) her seçeneğin yanında ne içerdiği (tür, `+hi` yüksek çözünürlük, dosya sayısı, boyut) yazılır ve önerilen seçenek otomatik işaretli gelir.
- **Tek alt klasörde iç çakışma varsa kardeş klasörler korunur:** Örneğin *Turkish Emergency Stations* paketinde `Builds` kendi içinde (`update` / `update.rpf`) çakışırken `Flags` bayrak klasörü atılmayıp ikisi birlikte kurulur.

**Yeni (0.13.6):**
- **EUP kıyafet çakışmalarında eski modu silmeden başka slot/dokuya aktarma:** PÖH, JÖH, TSK gibi EUP paketleri aynı dosyaya (`jbib_diff_000_a_uni.ytd`, `lowr_diff_000_a_whi.ytd`, `task_diff_002_a_uni.ytd` vb.) denk geldiğinde önceki modu silmek yerine boş sonraki doku harfine (`_b_`, `_c_`, `_d_`…) ya da `.ydd`+`.ytd` birlikte EUP'taki boş kıyafet slotuna aktarılır; `plugins\EUP\wardrobe.ini` doku numaraları güncellenir ve `lspdfr\data\custom\outfits_lspt_<mod>.xml` üretilir.
- **Paralel indirme gücü ve site tavanı `5–8`'e çıkarıldı:** Güçlü bilgisayarlarda (ör. 8 çekirdek / 16 GB RAM'de `5`, daha güçlü sistemlerde `6–8`) eşzamanlı indirme, `lcpdfr.com` site sınırı ve doğrulama penceresi yerleşimi `8` eşzamanlı işçiye kadar desteklenir (`Ayarlar → Genel` üzerinden `1–8` seçilebilir).
- **Katalog URL'leri düzeltildi:** `112 Acil Sağlık Pedi` (`turkish-paramedic-ped`), `Turkish Emergency Stations` (`44256`), `Immersive Effects` (`39799`) ve `Immersive Callouts` (`44168`) canlı çalışan adreslerine güncellendi.

**Yeni (0.13.5):**
- **EUP çok parçalı kıyafet kurulumu (`install.txt` hedef ped ayrımı):** PÖH, Jandarma, TSK gibi EUP paketlerindeki her kıyafet parçası kendi `install.txt` dosyasında belirtilen EUP ped klasörüne (`mp_m_freemode_01_...` / `mp_f_freemode_01_...`) ve `_diff_` ped dokusu yoluna yönlendirilir; böylece kask, pantolon, tişört, gömlek ve farklı hedefli yelekler birbirini ezmeden **hepsi aynı anda** kurulur.
- **Kısmi varyant seçimi ve `wardrobe.ini` birleştirme:** Arşivde yalnız belirli iki parça bire bir aynı hedef dosyada çakışıyorsa yalnızca çakışanlar sorulur, çakışmayan diğer tüm parçalar kurulmaya devam eder. Paketlerdeki `wardrobe.ini` hazır EUP menü kombinleri de varsa oyunun `plugins\EUP\wardrobe.ini` dosyasına eklenir.

**Yeni (0.13.4):**
- **Çakışan modlu araçları farklı boş araca aktarma:** İki LML araç modu oyundaki aynı aracı (ör. `police3`) değiştiriyorsa önceki modu silmek yerine kurulu olmayan boş polis/acil araçlarına (`police`, `police2`, `police4`, `fbi`, `fbi2`, `sheriff`, `sheriff2`, `pranger`, `policeold1/2`, `policet`, `riot`) model/doku (`.yft`/`.ytd`/`_hi`/`+hi`) ve `ELS` ayarlarıyla birlikte aktarma seçeneği sunulur.
- **`gta5-mods.com` kategori/alt alan adı yönlendirmesi düzeltildi:** Katalogda `/vehicles/...` ya da `/misc/...` görünen ama sitede `/paintjobs/.../download/...` veya `/player/.../download/...` bağlantısına (ve `tr.gta5-mods.com` alt alan adına) dönen 13 modun `Download` düğmesi artık algılanıp otomatik tıklanır.

**Yeni (0.13.3):**
- **Aynı anda `3` LCPDFR sitesi açabilme:** Toplu indirmede `lcpdfr.com` site tavanı, eşzamanlı sayfa etkileşimi ve doğrulama penceresi sınırı `3`'e çıkarıldı; birden çok doğrulama penceresi açıldığında ekranı kaplamak yerine yan yana dizilir (`1560 px` altı ekranlarda basamaklı).

**Yeni (0.13.2):**
- **Ses paketleri ve yapısız `plugins\LSPDFR` modları artık kendiliğinden kurulur:** `BetterDispatchAudio` (`NormalPitch\Police Scanner`) benzeri ses paketleri oyunun `lspdfr\audio\scanner\` klasörünü yedekleyerek kurar; **Türkçe sesli komut (Grammar Police)** (`TurkishGrammar.dll` + `Turkish_GrammarPolice`) doğrudan `plugins\LSPDFR\` altına kurulur.
- **`acilan` klasöründen kurtarma ve temizlik:** Önceki sürümlerde açılamayıp `katalog\acilan\<mod>` içine bırakılan modlar artık katalogda **Kur** ve kendiliğinden kurulum tarafından tanınır, kurulunca klasör temizlenir; kurulmamış bir arşivin indirilen kopyası da erken silinmez. Kurulu modların eski `acilan` artıkları kendiliğinden temizlenir ve sürüm güncellenince önceden tanınamayan arşivler yeniden denenir.

**Yeni (0.13.1):**
- **LCPDFR Security Check `Download` düğmesi düzeltildi:** Doğrulama (Cloudflare) tamamlandıktan sonra görünen `<button>` / `<input>` tabanlı yalın **`Download`** düğmesi artık algılanıp otomatik tıklanır; düğme hemen etkinleşmezse panel doğrulama durumunu sıfırlamadan hazır olmasını bekleyip basar.

**Yeni (0.13.0):**
- **PC gücüne göre paralel çoklu indirme (`1–6` eşzamanlı işçi):** Program işlemci çekirdek sayısı ve RAM miktarını ölçerek eşzamanlı indirme işçisi sayısını otomatik seçer (zayıf PC'de `1`, 8 çekirdek + 16 GB RAM'de `3`, 12–24 çekirdek + 16–64 GB RAM sistemlerde `4–6` işçi). İstersen **Ayarlar → Genel → Toplu indirmede eşzamanlı işçi sayısı** altından elle de seçebilirsin.
- **Akıllı site dağıtımı ve bağımlılık sıralı kurulum:** İşçiler modları farklı sitelere (`GitHub`, `bejoijo`, `lcpdfr`, `gta5-mods`) dengeli dağıtır (`lcpdfr`/`gta5-mods` 429 hız sınırına karşı site başına tavan korunur). İndirmeler paralel yürürken kurulum tek güvenli kanaldan bağımlılık sırasına göre yapılır; her işçinin canlı durumu ayrı satırda ve ilerleme çubuğunda görünür.

**Yeni (0.12.1):**
- **Akıllı tek-örnek uyandırma ve hayalet süreç koruması:** LSPT zaten açıkken simgesine yeniden bastığında "zaten açık" uyarısıyla takılı kalmak yerine mevcut pencereyi öne getirir/küçültülmüşse büyütür. Eğer eski `LSPT.exe` süreci penceresiz şekilde arka planda asılı kaldıysa otomatik olarak temizler ve programı temizden açar.
- **Temiz kapanış:** Ana pencere kapandığında tüm zamanlayıcılar, indirme izleyicisi ve tek-örnek kilidi (`Mutex`) eksiksiz bırakılır.

**Yeni (0.12.0):**
- **Doğrulama sonrası anında otomatik indirme:** `lcpdfr.com` insan doğrulaması (CAPTCHA) ekranı çıktığında doğrulamayı tamamladığın anda panel bunu algılar, tıklama geçmişini sıfırlar ve `Download` / `Agree & Download` düğmesine kendisi basıp indirme başlayınca pencereyi gizler.
- **Mod kataloğunda canlı arama kutusu:** 109 mod arasında ad, açıklama, site, bölüm ya da yapımcıya göre anında süzme (`Mod ara…`).
- **Yerleşik klavye tuş çakışması denetleyicisi:** **Modlar → Tuş çakışması** düğmesi `ELS.ini` (sanal tuş kodları dahil), `lspdfr\keys.ini`, `RagePluginHook.ini` ve tüm eklenti `.ini` dosyalarını tarayıp üst üste binen tuşları listeler.
- **Katalog hata düzeltmeleri:** `ScriptHookVDotNet (nightly)` için yeni `ScriptHookVDotNet-Loader.asi` desteği eklendi ve `Regular Callouts` bağlantısı güncel resmi adresine (`43654-regular-callouts`) taşındı.

**Yeni (0.11.1):**
- **Hepsi ve tüm kategorilerde toplu indirme:** **Mod kataloğu** alt çubuğundaki toplu indirme düğmesi artık seçili sekmeye göre çalışır: **Hepsi** sekmesinde **Tümünü indir ve kur (N)**, kategori sekmelerinde **Bölümün tümünü indir ve kur (N)**, **Önce bunlar** sekmesinde **Önce bunları indir ve kur (N)**.
- **Çakışma ayıklama ve kaydırılabilir seçim penceresi:** Toplu indirmede eksik bağımlılıklar otomatik öne alınır, çakışan alternatifler (ör. iki farklı Egea/Insignia/Siren paketi) otomatik ayıklanıp bildirilir, tüm modlar kaydırılabilir onay penceresinde önceden seçili gelir ve indirme sırasında `[sıra/toplam]` ilerleme sayacı gösterilir.

**Yeni (0.11.0):**
- **27 yeni gerçekçilik, ihbar ve Türk modu eklendi:**
  - *Yüksek gerçekçilik (11 paket):* **Prowler Radar** (Stalker Dual DSR çift şerit polis radarı), **Riskier Traffic Stops (RTS)**, **Axon Signal (Bodycam & Dashcam)**, **Realistic Taser**, **Better EMS**, **Immersive Effects**, **Damage Tracker Framework**, **Police Tape**, **Radio Realism FR**, **BetterDispatchAudio** ve **SuperEvents**.
  - *Gerçekçi ihbar paketleri (6 paket):* **UnitedCallouts**, **Regular Callouts**, **Lore Callouts**, **Immersive Callouts**, **Attempted Crime Callouts** (doğrudan iner) ve **Simple Callouts** (doğrudan iner).
  - *Türk modları (10 paket):* **Stop The Ped & CompuLite Türkçe Yama**, **Search Items Reborn Türkçe Lokalizasyon**, **Turkish Emergency Stations** (Türk karakol & istasyonları), **112 Acil Sağlık Pedi (Paramedik)**, **Mercedes-Benz Sprinter 112 Türk Ambulansı**, **Türk İtfaiye Aracı**, **TOMA**, **Ejder Yalçın Zırhlı Araç (PÖH / TEM / Jandarma)**, **Ford Transit 350L Jandarma (ELS)** ve **S-70 Polis Özel Harekât Helikopteri**.
- **Çakışmasız arşiv tanıma:** Türkçe yama ve acil durum paketlerinin temel modlarla (`Stop The Ped`, `CompuLite`, `Grammar Police`, `Sprinter Çevik Kuvvet`) dosya adı çakışması önlendi.

**Yeni (0.10.8):**
- **Detaylı günlükleme ve hata kaydı:** Program açılış/kapanış bilgisi, tüm katalog indirme/kurulum/antivirüs mesajları, LSPDFR başlatma uyarıları ve beklenmeyen UI/arka plan hatalarının tam yığın izleri artık otomatik olarak `%LOCALAPPDATA%\LSPT\gunluk\anahtar-YYYY-AA-GG.log` dosyasına yazılır.

**Yeni (0.10.7):**
- **GTA V açılmadan LSPDFR başlatma koruması:** **LSPDFR'ı başlat** düğmesine `GTA5.exe` açık değilken basıldığında `RAGEPluginHook.exe` başlatılmaz ve önce GTA V'i açmanı hatırlatan uyarı çıkar (Epic Games'in oyunu "Çalışıyor" sanıp kilitlenmesini önler). GTA V açıldığında düğme etkin kalır ve RAGE Plugin Hook'u doğrudan açık oyuna bağlar.

**Yeni (0.10.6):**
- **Görev arkadaşı & K9 bölümü:** Mod kataloğuna özel **Görev arkadaşı & K9** sekmesi eklendi. `Ultimate Backup` (ana araçlı/yaya partner ve K9 desteği) yanına `Stop The Ped` ile uyumlu 8 yeni paket eklendi: **Beat Partners** (otonom devriye ortakları), **LSPDFR Partners** (yapay zekâ ortakları), **1803 Police Partner** (hafif görev arkadaşı), **AdvanceK9** (akıllı K9 polis köpeği), **K9 Polis Köpeği Modeli** (Alman Kurdu / Malinois, LML), **K9 Callouts** (`F5` K9 menüsü ve ihbarlar), **Automatic Roadblocks** (doğrudan GitHub'dan inen otomatik barikat ve kapan ekibi) ve **Tactical Response Backup** (telsizle akıllı ekip sevki).

**Yeni (0.10.5):**
- **Tam LSPT adlandırması:** Programın tüm dosya adları, yerel veri klasörü (`%LOCALAPPDATA%\LSPT\`), proje dizini, uygulama bildirimi (`LSPT.app`) ve dahili bileşenleri `LSPT` olarak birleştirildi.

**Yeni (0.10.4):**
- **Sadeleştirilmiş Ayarlar & Kilitli Ortak Oyun:** Ayarlar'dan geliştiriciye özel "Güncelleme yayınla" bölümü kaldırıldı (yalnızca güncelleme denetleme ve uygulama kaldı). Geliştirme aşamasındaki ortak oyun (`Oda aç`, `Odaya katıl`) kilitlendi ve `LSPT.Eklenti.dll` eklentisi halka açık dağıtımdan çıkarıldı.

**Yeni (0.10.3):**
- **Dahili otomatik güncelleme (`bylordwz/lspt`):** Program açılışında GitHub Releases üzerinden yeni sürüm olup olmadığını kendiliğinden denetler, yeni sürüm çıktığında SHA-256 ve antivirüs doğrulamasıyla tek tıkla günceller.
- **`lcpdfr.com` yeni arayüz desteği:** Yeni `lcpdfr.com` indirme düğmesi (`Download this file`) ve dosya seçim penceresi (`Download your files` — ör. EUP'ta `EUP_L_O_8.3_LML_Package.zip`) otomatik seçilir; yalnızca site CAPTCHA (Security Check) çıkarırsa pencere öne gelir, indirme başlayınca kendiliğinden gizlenir.

**Yeni (0.10.0):**
- **OpenIV olmadan EUP Law & Order ve DLC `.oiv` kurulumu:** Altyapı listesinde **OpenIV** yerine açık kaynaklı **RageOpenV** (`RageOpenV.asi`, GitHub'dan tek tıkla iner) eklendi. Hazır `dlc.rpf` + `dlclist.xml` ekleyen `.oiv` paketleri (ör. **EUP Law & Order**) artık OpenIV kurmadan doğrudan LML'e (`<DlcRpf>`) dönüştürülüp kurulur, `mods\` klasörü için gigabaytlarca `update.rpf` kopyalamaz ve **Kaldır** ile tek tuşla temizlenir.
- **LML algılama ve temizlik düzeltmesi:** Yalnız `lml\mods.xml` kalmış ama `vfs.dll` eksik olan oyun klasörleri artık yanlışlıkla "LML kurulu" sayılmaz; LML modları kaldırılırken `lml\mods.xml` kaydı da eksiksiz temizlenir.

**Yeni (0.9.0):**
- **Toplu mod kaldırma:** **Mod kataloğu** sayfasının sağ üstüne **Toplu kaldır…** eklendi. Panelden kurulu modları tek pencerede işaretleyip (tümü ya da yalnızca ilgili bölüm) bağımlılık sırasına göre tek seferde doğrudan silebilirsin.
- **Daha fazla Türk polis ve TR aracı:** **Mod kataloğu → Araçlar** bölümüne 16 yeni resmi mod eklendi (toplam 21 araç): Fiat Doblo 2017 Polis (ELS), VW Amarok Jandarma, VW Touran Polis, Škoda Octavia Polis, BMW Türk Polisi, BMW X1 Asayiş, Yunus Polisi Motosikleti, Türk Polis Akrep, Otokar Kobra (PÖH), Türk Trafik Polisi, Opel Insignia 2016 Yeni Polis, Mitsubishi L200 UMKE (ELS), Togg T10X, Togg T10F, Tofaş Doğan SLX ve Tofaş Kartal.
- **Yerel araç klasörü taşıma (kopyalamadan):** **Mod kataloğu → Klasörden araç taşı…** ile bilgisayarındaki add-on araç klasörlerini (FiveM/GTA V `data/*.meta` + `stream/*.yft,*.ytd`) kopyalamadan doğrudan `lml\` altına taşıyıp `.meta` dosyalarını çakışmasız tek pakette birleştirebilirsin; paket **Mod kataloğu → Araçlar** altında görünür ve tek tıkla kaldırılabilir.

**Yeni (0.8.0):**
- **Yeni ad:** Programın adı artık **Los Santos Polis Teşkilatı (LSPT)** (`LSPT.exe`). Veriler, profiller ve ayarlar `%LOCALAPPDATA%\LSPT\` altında saklanır.
- **Katalogda doğrudan silme:** Mod kataloğundan bir modu **Kaldır** dediğinde dosyaları artık yedeğe ya da Geri Dönüşüm Kutusu'na atılmadan doğrudan silinir (üzerine yazılan eski kullanıcı dosyaları varsa geri konur).
- **Ayarlar ve uygulama güncellemeleri:** Sol menüde **Temizlik** altına **Ayarlar** sekmesi eklendi (**Güncelleme**, **Genel**, **Oyun ve Ağ**, **Hakkında**). Geliştirici **Ayarlar → Güncelleme** içinden GitHub Releases'ta yeni sürüm yayınladığında (ya da `surum.json` güncellendiğinde), aynı kaynağı kullanan diğer LSPT kullanıcılarının sol alt sürüm numarasının yanında tıklanabilir güncelleme uyarı rozeti çıkar. Yeni sürüm indirilirken SHA-256 ve antivirüs (Kaspersky / Defender) doğrulamasından geçer.

**Yeni (0.7.0):**
- **OpenIV olmadan .oiv kurulumu:** Dosya değiştiren `.oiv` paketlerini (ör. MSTB parlak lambalar, Realistic Blood V) program OpenIV gerekmeden doğrudan LML paketine çevirip kurar ve **Kaldır** ile iz bırakmadan siler. Yalnız oyuna yeni DLC paketi (`dlc.rpf` / `dlclist.xml`) ekleyen paketler (EUP, NaturalVision gibi) için OpenIV gerekir.
- **Türk Siren Sesleri otomatik kurulumu:** OpenIV ses biçiminde (`.oac` + `.wav`) gelen siren paketleri artık doğrudan GTA V'in `.awc` ses bankasına derlenip LML ile tek tuşla kurulur.
- **Oyun sürümü uyumluluğu:** Program kurulu `GTA5.exe` sürümünü kendisi okur; Script Hook V ve Gameconfig'te oyunun sürümüne uygun olanı seçer, eski/uyumsuz sürüm varsa uyarır. Gameconfig artık giriş gerektirmeden resmi GitHub sayfasından iner; RDE paketindeki bilinen `install.xml` hatası ve Heap Adjuster'ın bellek sınırı (1500 MB) otomatik ayarlanır.
- **Tek tık indirme düzeltmesi:** Script Hook V (`dev-c.com`) ve `gta5-mods.com`'da yeni sekme açtığı için tarayıcı penceresine düşen indirmeler artık doğrudan arka planda iner.

**Yeni (0.6.0): Program modları kendisi indirir.**
- GitHub, bejoijo.com ve gtainside.com'daki dosyaları doğrudan; lcpdfr.com, gta5-mods.com ve dev-c.com'dakileri
  programın içindeki küçük tarayıcıyla, sitenin kendi indirme düğmesine basarak indirir. Bu tarayıcı Windows'taki
  Microsoft Edge WebView2'dir (Windows 10/11'de hazır gelir); yoksa program söyler, **Sayfayı aç** ile devam edersin.
- **lcpdfr.com girişi:** lcpdfr dosyaları ücretsiz üyelik ister. İlk lcpdfr indirmesinde programın içinde lcpdfr'ın
  kendi giriş sayfası açılır; şifreni oraya sen yazarsın. Program şifreni görmez ve kaydetmez. "Remember me"yi
  işaretlersen bir daha sorulmaz. Katalogdaki **Çıkış yap** bu oturumu siler.
- Bilmen gereken: lcpdfr'ın kuralları otomatik programların indirme sayfalarına girmesini istemiyor. Program
  kendini tanıtır, acele etmez (adımlar arasında bekler) ve yalnız senin seçtiğin ya da kurulu modlarını indirir;
  yine de hesabına bir yaptırım gelme ihtimali düşük de olsa var. İstemezsen giriş yapma; lcpdfr modlarını
  **Sayfayı aç**'tan kendin indirirsin.
- gtainside.com'dan indirmek sitenin kullanım şartlarını kabul etmek sayılıyor; program ilk seferde sorar.
- Bir site "robot musun" doğrulaması isterse program onu çözmez: pencereyi gösterir, düğmeye sen basarsın.

**Kendiliğinden kurma ve güncelleme.** Katalogdaki "Modlar AÇIK'ken kendiliğinden kur ve güncelle" kutusu
işaretliyken (ilk açılışta işaretli) ve modlar **AÇIK**'ken program:
- kurulu modların yeni sürümü çıktı mı diye 6 saatte bir resmi sitelerine bakar (lcpdfr.com, github.com,
  gta5-mods.com, bejoijo.com, dev-c.com); yalnız sürüm numarasını okur, senden hiçbir bilgi göndermez;
- yenisini ve başka bir modun gerektirdiklerini (ör. RAGENativeUI) kendisi indirip kurar; lcpdfr modları için
  bir kez giriş yapmış olman gerekir;
- senin İndirilenler'e indirdiğin katalog dosyalarını **Kur**'a basmadan kurar;
- her dosyayı önce virüs taramasından geçirir; senin seçmen gereken bir şey varsa (OpenIV paketi, aynı aracı
  değiştiren iki mod) kurmaz, katalogda sana bırakır.

Modlar **KAPALI**'yken hiçbir şey kurulmaz. İstemezsen kutuyu kaldır.

---

## Senin yapacakların (kısa)

1. Yapay zekâna bu dosyayı okut: "KURULUM.md'yi oku ve adımları uygula" de. Aşağıdaki "Yapay zekâ için"
   bölümü onun için yazıldı.
2. LSPDFR 0.4.9'u **lcpdfr.com**'dan indir. Ücretsiz üyelik ister; siteye giriş yapıp indirmeyi sen yaparsın.
3. Radmin VPN'de oda sahibinin ağına katıl. Ağ adını ve şifresini o verecek.
4. `LSPT.exe`'yi aç → **Odaya katıl** → oda sahibinin gönderdiği **adres, kapı, oda kodu**nu yaz,
   adını yaz → **Bağlan** → **İndir ve yerleştir** → **LSPDFR'ı başlat**.
5. RAGE Plugin Hook ilk açılışta "Settings" penceresi açar: hiçbir şeyi değiştirme, **Save and launch**'a bas.
6. Oyunda her zamanki gibi göreve çık. Oda sahibi haritada işaretle görünür; yaklaşınca karakteri belirir.

**Bilmen gerekenler**

- Windows "Windows kişisel bilgisayarınızı korudu" derse: **Ek bilgi → Yine de çalıştır**. Program imzasız
  olduğu için çıkar.
- Antivirüsü ya da güvenlik duvarını kapatma; gerek yok. Sen odaya dışarıya doğru bağlanırsın.
- Oyun `Program Files` içindeyse ve program "erişim reddedildi" derse: exe'ye sağ tık → **Yönetici olarak çalıştır**.
- "Ortak oyunu tek başıma dene" kutusu tek bilgisayarda deneme içindir; arkadaşla oynarken işaretleme.
- Oyun boyunca program açık kalsın; **Odadan ayrıl**'a basma (basarsan oyunda birbirinizi göremezsiniz).
  Bağlantı koparsa oyunu kapatmadan programda yeniden **Bağlan**'a basman yeter.
- Ortak oyunda ESC ve P oyunu durdurmasın diye kapalıdır; menü gerekirse **Shift+ESC** (o sırada oyun durur).
- Alt-Tab yapınca da oyun durmasın: GTA ayarlarında **Pause Game On Focus Loss** kapalı olsun.
- Sorun çıkarsa bakılabilsin diye program, odadayken günlüklerini (programın, oyun içi eklentinin ve RAGE
  Plugin Hook'un kayıtları) oda sahibine gönderir. İstemezsen **Odaya katıl** sayfasındaki "günlüklerimi oda
  sahibine gönder" kutusunu kaldır.
- FiveM'e girmeden önce programda **Modlar → KAPAT**'a bas (LSPDFR oyun klasöründen çekilir).
  LSPDFR'a dönmek için **AÇ**.
- Modların `%LOCALAPPDATA%\LSPT\profiller` içinde durabilir; bu klasörü silme.

---

## Yapay zekâ (Antigravity vb.) için adımlar

Kullanıcının bilgisayarında aşağıdakileri sırayla yap ve her adımın sonucunu kullanıcıya kısaca bildir.
Yapmaman gerekenler bölümün sonunda.

1. **Exe'yi doğrula.** `Get-FileHash ".\LSPT.exe" -Algorithm SHA256` sonucu şu olmalı:
   `511721BB5CAEEE3419832675EE8883A3D85FE7208C752590C56FF78F2CF2626E`
   Farklıysa dur ve kullanıcıya söyle (dosya bozulmuş ya da değiştirilmiş olabilir).
2. **Klasörü yerine koy.** Bu klasörü (exe + KURULUM.md + LISANSLAR.txt) kullanıcının istediği yere kopyala; varsayılan
   `Masaüstü\LSPT\`. Eski bir sürüm varsa önce o programı kapat, sonra yenisini
   kullan; ayarlar ve modlar `%LOCALAPPDATA%\LSPT\` içinde kalır, yeni sürüm onları aynen kullanır. İstersen masaüstüne exe için kısayol oluştur. Başka bir şey kurmak gerekmez
   (.NET Framework 4.7.2 Windows 10/11'de hazır gelir).
3. **GTA V Legacy klasörünü bul.** İçinde `GTA5.exe` olan klasör:
   - Steam: `HKCU\Software\Valve\Steam` → `SteamPath`; diğer kitaplıklar `steamapps\libraryfolders.vdf`
     içinde; klasör `steamapps\common\Grand Theft Auto V`.
   - Epic: `C:\ProgramData\Epic\EpicGamesLauncher\Data\Manifests\*.item` dosyalarından "Grand Theft Auto V"
     geçeninin `InstallLocation` değeri.
   - Rockstar: `HKLM\SOFTWARE\WOW6432Node\Rockstar Games\Grand Theft Auto V` → `InstallFolder`.

   Klasörde `GTA5.exe` yok da yalnız `GTA5_Enhanced.exe` varsa bu Enhanced sürümüdür: LSPDFR onda çalışmaz,
   Legacy sürümü gerekir. Kullanıcıya söyle.
4. **Oyun sürümünü denetle.** `(Get-Item "<oyun klasörü>\GTA5.exe").VersionInfo.FileVersion` sonucu
   `1.0.3889.0` olmalı (oda sahibininkiyle aynı). Farklıysa kullanıcıya söyle: iki tarafın oyun
   güncellemesi aynı olmalı.
5. **LSPDFR 0.4.9 kurulu mu?** Oyun klasöründe şunlar olmalı:
   - `RAGEPluginHook.exe`, dosya sürümü `1.131.1424.17745`
   - `plugins\LSPD First Response.dll`, dosya sürümü `0.4.9`

   İkisi de varsa 6. adıma geç. Yoksa:
   - Kullanıcıdan https://www.lcpdfr.com/downloads/gta5mods/g17media/7792-lspd-first-response/ adresinden
     **LSPDFR 0.4.9 Manual Install** zipini indirmesini iste. Siteye giriş ve indirme kullanıcının işidir;
     onun yerine şifre girme.
   - Beklenen dosya: `lspdfr_049_9695_Manual_Install.zip`, 87.754.190 bayt,
     SHA-256 `05C4116C7D9B7B7E07F92BAF07A690F8583FC8BB19E5EB929CEEF1B761E28EE1`.
     Karma farklıysa kullanıcıya söyle: sürüm oda sahibininkinden farklı olabilir, o zaman ortak oyun
     bağlanmaz.
   - GTA V, RAGE Plugin Hook ve oyun başlatıcısı (Epic/Steam/Rockstar'da oyun) kapalıyken zipin içindekileri
     **doğrudan oyun klasörüne** aç: zipin kökündeki `RAGEPluginHook.exe`, `plugins\`, `lspdfr\` ve diğerleri
     oyun klasörünün köküne gelir. Üzerine yazma sorulursa evet.
   - Açtıktan sonra yukarıdaki iki dosyanın sürümlerini yeniden denetle.
6. **Radmin VPN.** `C:\Program Files (x86)\Radmin VPN\RvRvpnGui.exe` var mı bak. Yoksa kullanıcıya resmi
   siteden (https://www.radmin-vpn.com/) kurmasını söyle. Ağa katılmayı kullanıcı yapar; ağ adı ve şifresi
   oda sahibinden gelir.
7. **Edge WebView2 var mı?** (Programın modları kendisi indirmesi için.) Şu iki kayıttan birinde `pv` değeri
   dolu olmalı (boş ya da `0.0.0.0` değil):
   `HKLM:\SOFTWARE\WOW6432Node\Microsoft\EdgeUpdate\Clients\{F3017226-FE2A-4295-8BDF-00C3A9A7E4C5}` ya da
   `HKCU:\Software\Microsoft\EdgeUpdate\Clients\{F3017226-FE2A-4295-8BDF-00C3A9A7E4C5}`. İkisi de yoksa
   kullanıcıya söyle: Microsoft'un resmi sayfasından (https://developer.microsoft.com/microsoft-edge/webview2/)
   ücretsiz kurulur. Kurulumu kullanıcı yapar. Kurmazsa program modları yine kurar; yalnız dosyaları kullanıcı
   **Sayfayı aç**'tan kendisi indirir.
8. **Bitir.** Kullanıcıya hangi adımların tamam olduğunu söyle ve "Senin yapacakların" bölümündeki
   3-6. adımları hatırlat.

**Yapmaman gerekenler**

- Antivirüsü, Windows Defender'ı, SmartScreen'i ya da güvenlik duvarını kapatma; istisna ya da kural ekleme.
  Misafir dışarıya bağlanır; kapı açmak gerekmez.
- LSPDFR'ı resmi site dışından indirme; LSPDFR ya da RAGE Plugin Hook dosyalarını başka yerden kopyalama.
- Mod kataloğundaki modları ayna sitelerden indirme; indirmeyi ve kurulumu program yapar, düğmeye kullanıcı basar.
- Kullanıcının yerine lcpdfr.com'a (ya da başka bir siteye) giriş yapma, şifre yazma; programın giriş
  penceresinde şifreyi kullanıcı kendisi yazar.
- `LSPT.exe`'yi değiştirme ya da yamamaya çalışma.
- Oyunun kendi dosyalarını (`x64*.rpf`, `update\` vb.) silme ya da taşıma. Modları program kendisi taşır.
- `%LOCALAPPDATA%\LSPT\` klasörünü silme; kullanıcının modları orada durabilir.

---

## Sorun çıkarsa

- **"LSPDFR ya da RAGE Plugin Hook sende kurulu değil ya da sürümü farklı (… dosya: …)"**: iletide adı geçen
  dosyalar oda sahibininkinden farklı ya da sende yok. Program ve oyun kapalıyken LSPDFR 0.4.9 zipini (karması
  5. adımdakiyle aynı) oyun klasörüne yeniden aç, üzerine yaz; sonra programda yeniden **Bağlan**.
- **"Bağlanamadı"**: iki taraf da Radmin'de aynı ağda ve çevrimiçi mi, oda sahibinin programında oda açık mı?
  Bunlar tamamsa oda sahibinin güvenlik duvarı bağlantıyı engelliyordur; o ayarı oda sahibi yapar.
- Program ne olduğunu kendi penceresinde yazar; ayrıntılı kayıtlar programdaki **Günlükleri aç** düğmesinde.
