# Los Santos Polis Teşkilatı (LSPT) 0.14.13

GTA V LSPDFR polis modunu Radmin VPN üzerinden birlikte oynamak, Türk polis/jandarma/acil durum modlarını tek tıkla kurmak ve güncel tutmak için masaüstü aracı.

## Güncel Sürüm: v0.14.13

**Yeni (0.14.13):**
- **`ERR_GEN_ZLIB_2` çökme koruması:** `EUP Vest & Earpiece` gibi EUP paketlerinde GTA V 16 MB akış/zlib sınırını aşan `.ydd`/`.ytd` dosyaları ve eşleri kurulumda otomatik ayıklanır.
- **Polis karakolu karma/bozuk kıyafet düzeltmesi:** `lspd`, `lssd`, `lspd_swat` ve `noose` ajansları `agency_lspt_tr.xml` üzerinden Türk Polisi / Jandarma / PÖH ile eşlenir (Amerikan LSPD memurları ve 112 sağlıkçı karışmaz); 53 dokulu ve tam şapkalı *Yeni Türk Polisleri* birincil `s_m_y_cop_01` önceliğine alındı.
- **Tek seferde tam toplu kurulum:** Paralel kurulumda bağımlılığı seçim ekranına düşen alt modlar artık atlanmadan aynı turda otomatik kurulur; OpenIV gerektiren `EUP Serve & Rescue` OpenIV yokken boşuna hata döngüsüne girmez.
- **Windows Defender Platform uyumu:** Kaspersky olmayan Windows 10/11 bilgisayarlarda `ProgramData\Microsoft\Windows Defender\Platform\*\MpCmdRun.exe` de otomatik bulunur.

## Doğrulama (v0.14.13)
- `LSPT.exe` boyut: `1777152` bayt
- `LSPT.exe` SHA-256: `832A760DE4FBF2E0B8809D96A4A1445B49794B2EA410A802F334FCF55A724D7E`
