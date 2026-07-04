[← Dökümantasyon indeksi](index.md)

## Legacy/Non-Link-OS Zebra ve Çok-Vendor Etiket Yazıcı Yönetimi (2. Tur Derin Araştırma)

Bu bölüm iki konuyu resmi Zebra ve standart (IETF/PWG/SOTI) kaynaklarından derinlemesine ele alır: **(A)** Legacy/non-Link-OS Zebra filosunun yönetimi ve `ZebraNet Bridge Enterprise` sonrası geçiş, **(B)** Zebra + Honeywell + SATO + TSC + Brother karma filosunu tek panelden yönetmek için vendor-agnostik omurga.

---

## A. Legacy / Non-Link-OS Zebra Yönetimi

### A.1. `ZebraNet Bridge Enterprise` — EOL durumu ve yerine geçen

`ZebraNet Bridge Enterprise` (ZNB), IT ekibinin "centrally deploy, manage and monitor your Zebra printers from a single PC anywhere on your global network" yapmasını sağlayan Windows GUI aracıydı. **Zebra'nın resmi ürün sayfası artık açık bir "End of Sale notice" taşıyor:** ürünün *"going end of sale while supporting existing customers"* olduğu belirtiliyor ve Zebra kullanıcıları **`Zebra DNA for Printers`** ("Set Up. Secure. Manage. Optimize") çatısına yönlendiriyor.

Kritik nokta — kapsam farkı:

| Araç | Legacy/non-Link-OS destek | Link-OS destek | Durum |
|---|---|---|---|
| `ZebraNet Bridge Enterprise` (+ paketindeki `Link-OS Profile Manager`) | Evet (EPL/eski ZPL cihazlar dahil, LAN/local) | Evet | **End of Sale** (mevcut müşteri desteği sürüyor) |
| `Printer Profile Manager Enterprise` (PPME) | **Hayır** — sadece Link-OS | Evet (v5.0+) | Aktif, önerilen |
| `Zebra Setup Utilities` (ZSU) | Evet (ZPL/EPL/CPCL, non-Link-OS dahil) | Evet | Aktif, yerel/tekil kurulum aracı |

**Sonuç:** ZNB'nin yerini alan PPME, legacy/non-Link-OS yazıcıları **kapsamaz**. Bu, karma/eski filolar için gerçek bir yönetim boşluğudur: modern merkezî çözüm (PPME) yalnızca Link-OS cihazları onboard eder.

### A.2. `PPME` — teknik profil (resmi Installation/User Guide'dan birebir)

PPME On-Premise güncel sürüm **v4.3.x** (User Guide `P1139840-02EN Rev A`). Kaynak: PPME Installation Guide.

**Firmware/Link-OS eşikleri (birebir):**
- *"Printers must run **Link-OS 5.0 or later** in order to connect to PPME."*
- *"Printers must run **Link-OS 6.0 or later** in order to use the Certificate Management feature."*
- *"...**Link-OS 6.6 or later** ... to use the SGD escape syntax in a Certificate Management [item]."*
- *"...**Link-OS 7.0 or later** ... IPv6 network connectivity."*
- **`Zebra DNA Basic` yazıcılar PPME ile uyumlu değildir.**

**Port ve protokol matrisi (PPME):**

| Amaç | Port / Protokol |
|---|---|
| Yazıcı keşfi (discovery) | `UDP 4201` |
| İlk yazıcı konfigürasyonu | `TCP 9100`, `9200` veya `6101` |
| Server → yazıcı bağlantısı (Weblink) | Gelen **`TCP 8443`** (HTTPS) |
| Tarayıcı/istemci bağlantısı | Gelen **`TCP 443`** |
| Lisans (internet) | `https://zebratechnologies.prod.sentinelcloud.com:443/` |
| LDAP/AD (opsiyonel) | `389` (non-secure) / `636` (secure) |

Notlar (birebir doğrulanmış): *"Previous versions of PPME used port 80. **Port 443 is used in version 3.2 and later.**"* Weblink bağlantısı HTTPS + hostname doğrulaması yapar; **"Only Zebra-supplied certificates will be accepted by the printer."** Yazıcının `ip.firewall.whitelist_in` (PrintSecure Allowlist) ayarında PPME sunucusu bulunmalıdır (bkz. `Zebra PrintSecure Administration Guide`). CSV ile toplu ekleme sınırı: **7000 printers (rows)** ve **maksimum 30 farklı `Set-Get-Do (SGD)` kolonu**.

### A.3. Legacy model haritası ve discontinuation tarihleri

Aşağıdaki modeller **non-Link-OS** kuşaktır (Link-OS 2014'te tanıtıldı; bu modeller onun öncesidir/geçiş kuşağıdır) ve PPME'ye alınamazlar:

| Model | Discontinued (End of Sale) | End of Service | Önerilen yerine geçen |
|---|---|---|---|
| `ZM400` (industrial) | 2014-09-30 | — | `ZT410` |
| `S4M` (industrial) | 2013-07-31 | — | `ZT230` |
| `GK420d` (G-serisi desktop) | 2022-01-31 | 2025-04-30 | `ZD220`/`ZD230` sınıfı |

Kesin ve güncel tarihler için resmi *"Printer End-of-Sale, End-of-Support Dates & Discontinuation Table"* referans alınmalıdır.

### A.4. Diller: ZPL vs EPL vs CPCL (legacy dil yönetimi)

- **`ZPL` (Zebra Programming Language):** yeni geliştirme için tercih edilen dil.
- **`EPL`/`EPL2` (Eltron Programming Language):** legacy. *"Despite it is not developed anymore, EPL2 is one of the 2 languages ... supported by ... desktop Zebra printers"*; yalnızca **203 DPI** direct-thermal desktop sınıfında geçerli. Örn. `LP2844` = EPL cihazı; `LP2844-Z` = ZPL cihazı. EPL komutları anında uygulanır/kaydedilir; çoğu ayar ZPL ile EPL arasında paylaşılır.
- **`CPCL` (Comtec Printer Control Language):** Zebra'nın 2000'de satın aldığı Comtec'ten gelen mobil dil; Link-OS mobil yazıcılarda **yalnızca geriye dönük uyumluluk (backward compatibility)** için tutulur, ZPL'e eklenen yeni özellikler CPCL'e taşınmaz. Resmi kılavuz: `CPCL Programming Guide for Link-OS-Enabled Printers` (`P1073699-001`).

**Dil değiştirme (Link-OS, SGD):** yazıcının dili `device.languages` SGD'si ile, PnP sürücü dili ise `device.pnp_option` ile ayarlanır. Legacy EPL dosyalarını ZPL'e çevirmek için Zebra **`Zebra Setup Utilities`** ve **`Label Conversion Tool`** sunar.

### A.5. SNMP — Link-OS vs legacy OID gerçeği

- **Zebra resmi Private Enterprise Number (PEN) = `10642`** → base OID `1.3.6.1.4.1.10642`.
- Link-OS yazıcı `sysObjectID.0 = enterprises.10642.1.1` yani **`1.3.6.1.4.1.10642.1.1.0`**; bu OID model string döner (ör. `"ZTC ZD421-203dpi ZPL"`, `"ZTC GK420d"`). MIB: **`ZEBRA-QL-MIB`**.
- Seri numarası OID'leri modele göre değişir: `1.3.6.1.4.1.10642.2.3.27.0`, alternatif `1.3.6.1.4.1.10642.1.4.0` veya `1.3.6.1.4.1.10642.1.9.0`. **Modele göre farklı OID gerektiği için önce `snmpwalk` ile doğrulama** önerilir.
- Görev hipotezindeki **"10642.683.*" bir yanılgıdır:** böyle birleşik bir dal yoktur. `1.3.6.1.4.1.683` Zebra'nın PEN'i **değildir** (başka bir kuruluşa aittir; üçüncü-taraf kaynaklarda "Transition Networks" veya "Emcom Corp" olarak farklı raporlanıyor). Bazı eski/harici `ZebraNet Print Server` SNMP ajanları Zebra-dışı bir `sysObjectID` (ör. `1.3.6.1.4.1.683.6.0`) raporlayabilir; kapsamlı keşifte hem `1.3.6.1.4.1.683` hem `1.3.6.1.4.1.10642` dallarını walk etmek pratik öneridir.
- **Legacy fallback:** Zebra-özel OID'ler tutmazsa standart **Printer MIB (RFC 3805)** + **Host Resources MIB** üzerinden en azından status/supply okunabilir (bkz. B.1).

---

## B. Çok-Vendor Strateji (Zebra + Honeywell + SATO + TSC + Brother)

### B.1. Vendor-agnostik omurga: standart SNMP MIB'leri

Gerçekten vendor-bağımsız olan tek katman **standart SNMP MIB'leridir**. İki temel doküman:

- **`Printer MIB v2` — `RFC 3805`** (RFC 1759'u obsolete eder). Öne çıkan managed object'ler:
  - `prtGeneralPrinterName`, `prtGeneralSerialNumber`, `prtGeneralReset`
  - `prtMarkerSuppliesLevel`, `prtMarkerSuppliesMaxCapacity` (sarf/consumable seviyesi — etiket/ribbon)
  - `prtAlertTable` (kritik/kritik-olmayan uyarılar)
  - `prtInterpreterLangFamily` (desteklenen dil ailesi)
  - `prtInputTray` (medya girişi)
- **`Host Resources MIB`** (RFC 3805'in zorunlu bağımlılığı). Öne çıkanlar:
  - `hrDeviceStatus` (running / warning / down)
  - `hrPrinterStatus` (idle / printing / warmup)
  - `hrPrinterDetectedErrorState` (bit-encoded: `noPaper`, `noToner`, `jammed`, …)

Bu objeleri **doğru implemente eden her vendor** (Zebra, Honeywell, SATO, TSC, Brother) tek bir SNMP tabanlı monitoring panelinden okunabilir. Ancak **write/config push** için standart yetersizdir; bu vendor-özel kalır. Kanıt: Brother `BRAdmin Professional 4` bile *"can also be used to view the status of other SNMP-compliant network printing devices"* diyerek SNMP'nin cross-vendor okuma katmanı olduğunu doğrular.

### B.2. IPP / IPP Everywhere — nerede işe yarar, nerede yaramaz

- **`IPP Everywhere` (PWG)** office/dokuman yazıcıları için driverless baskı+bazı yönetim özelliği sağlar; label/thermal dünyasında sınırlı role sahiptir.
- Termal etiket yazıcıları pratikte **raw `TCP 9100`** (doğrudan ZPL/SBPL/TSPL gönderimi), `LPR/LPD`, ve genelde **`IPP` (`TCP 631`)** + **`SNMP`** destekler. Zebra'da Base Raw Port web arayüzünden `Network → TCP/IP` altında `9100` olarak ayarlanır.
- **Pratik yargı:** IPP Everywhere'i "yazdırma taşıyıcısı" olarak kullanabilirsiniz, ama **filo yönetiminin (config/firmware/monitoring) omurgası** termal filo için SNMP Printer MIB + vendor/IoT platformudur, IPP değil.

### B.3. Vendor-özel yönetim araçları (federasyon seçeneği)

| Vendor | Yerel/tekil araç | Filo/uzak yönetim | Notlar |
|---|---|---|---|
| **Zebra** | `Zebra Setup Utilities` (ZSU) | `PPME` (Link-OS), `ZebraNet Bridge` (EOL), `Zebra DNA` | Legacy için ZSU/ZNB |
| **Honeywell** | `PrintSet 5` (web tabanlı config) | `Operational Intelligence` (cloud fleet, predictive), `Printer Management App`, `Honeywell Printer Edge` | SNMP destekli; PX45/PX65 "Smart Printer" |
| **SATO** | `All-In-One Tool (AIOT)` (+ Mobile AIOT) | `SOTI Connect` | AIOT USB/serial/LAN/Wi-Fi keşif+firmware broadcast |
| **TSC** | `TSC Console` / `TSC Console Web` | `TSC Console`, `SOTI Connect` | Onlarca–yüzlerce yazıcı için SMB odaklı |
| **Brother** | `BRAdmin Professional 4` (Windows) | `BRAdmin Professional 4` + SNMP; `IPP Everywhere` | Diğer SNMP-uyumlu yazıcıları da izleyebilir |

### B.4. Tek-panel çok-vendor omurga: `SOTI Connect`

Karma etiket-yazıcı filosunu **tek panelden** yönetmek için en geniş kapsamlı hazır çözüm **`SOTI Connect`** (SOTI ONE platformunun IoT bileşeni). Resmi **Certified Device List**'e göre desteklenen OEM'ler:

> **Avery Dennison, Bixolon, Brother, Cab, Honeywell, Microplex, Printronix Auto ID, SATO, Toshiba, TSC Auto ID Technology, Zebra** (+ Hikvision kameralar).

Vendor başına kullanılan protokoller (Certified Device List'ten):

| Vendor | Protokol(ler) | Örnek model aileleri |
|---|---|---|
| Zebra | `Zebra SNMP`, `Zebra MQTT RPC`, `Zebra Bluetooth` | iMZ, QLn, ZQ, ZR / ZT / ZD / ZE / RFD40-RFD90 |
| Honeywell | `SOTI MQTT` | RP2f/RP4f, PC/PD, PM/PX |
| SATO | `SATO HTTP`, `SOTI MQTT` | CL4NX/CL6NX, CT4-LX, PW2NX/PW4NX, S84NX/S86NX |
| Brother | `Brother HTTP` | RJ-2000/3000/4000, TD-2000/4D, TJ |
| TSC | `SOTI MQTT` | Alpha, DH/TH, MH/ML/MX/PEX |
| Toshiba / Printronix / Bixolon / Cab / Avery Dennison | `SOTI MQTT` | B-FP/BV/BA, T800/T4000-T8000, vb. |

SOTI Connect tüm bu cihazlarda config, firmware/OS update, güvenlik yaması ve monitoring (batarya, sıcaklık, memory, print speed) yapar; Zebra desteği 2022'de eklendi ve Zebra desktop/industrial/mobile/print-engine sınıflarını MQTT ile yönetir.

### B.5. Karma filo yöneten bir MDM için pratik mimari önerisi

1. **Monitoring omurgası = standart SNMP:** Tüm vendor'larda `RFC 3805 Printer MIB` + `Host Resources MIB` objelerini (`prtMarkerSuppliesLevel`, `prtAlertTable`, `hrPrinterStatus`, `hrPrinterDetectedErrorState`) poll et. Bu, read-only durum/sarf/hata için tek gerçek ortak dildir.
2. **Config + firmware push omurgası = çok-vendor IoT platformu:** Standart bu işi yapmaz. En pratik yol tek platform olarak **`SOTI Connect`** (en geniş OEM kapsamı) seçmek; alternatif olarak vendor araçlarını **federe** etmek (Zebra Link-OS→`PPME`, Honeywell→`Operational Intelligence`, SATO→`SOTI/AIOT`, TSC→`TSC Console`, Brother→`BRAdmin 4`).
3. **Legacy Zebra ayrık kulvar:** non-Link-OS (`ZM400`, `S4M`, `GK420d`, EPL desktop'lar) PPME'ye alınamaz — bunları `ZSU`/`ZebraNet Bridge` ile yönet ve **yenileme (refresh) planına** koy; ZNB'nin End-of-Sale olduğunu unutma.
4. **Yazdırma taşıması:** raw `TCP 9100` (ZPL/SBPL/TSPL doğrudan) ana kanal; ihtiyaç halinde `IPP`(`631`)/`LPR`. Dil düzeyinde vendor farkı (ZPL vs SATO `SBPL` vs TSC `TSPL2` vs Honeywell `Fingerprint`/`IPL` vs Brother `P-touch`) bir **etiket-üretim/sürücü soyutlama katmanıyla** yönetilmeli; birçok rakip yazıcı ZPL emülasyonu sunar.
5. **Güvenlik:** SNMPv3 + her vendor'da community string/trap hedefi standardize et; Zebra tarafında PPME/Weblink için `ip.firewall.whitelist_in` Allowlist ve Zebra-imzalı sertifika zorunluluğunu hesaba kat.


---

## Kaynaklar

- [Zebra — ZebraNet Bridge Enterprise (product page, End of Sale notice)](https://www.zebra.com/us/en/software/printer-software/zebranet-bridge-enterprise.html)
- [Zebra — Printer Profile Manager Enterprise (product page)](https://www.zebra.com/us/en/software/printer-software/profile-manager-enterprise.html)
- [Zebra — PPME v4.3 User Guide P1139840-02EN (PDF)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/ppme-ug-en.pdf)
- [Zebra — PPME Installation Guide (Link-OS versions & ports) (PDF)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/ppme-ig-en.pdf)
- [Zebra — Printer Setup Utilities (ZSU)](https://www.zebra.com/us/en/software/printer-software/zebra-setup-utility.html)
- [Zebra — CPCL Programming Guide for Link-OS Enabled Printers P1073699-001 (PDF)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/cpcl-link-os-pg-en.pdf)
- [Zebra — Printer End-of-Sale/End-of-Support Dates & Discontinuation Table](https://support.zebra.com/article/Printer-End-of-Sale-End-of-Support-Dates-Discontinuation-Table)
- [Zebra — Change Printer Language and Driver to ZPL, EPL or CPCL](https://support.zebra.com/article/Change-printer-language-and-driver-to-ZPL)
- [ServiceNow Community — SNMP Discovery for Zebra Printers (OIDs)](https://www.servicenow.com/community/itom-articles/how-to-successfully-set-up-snmp-discovery-for-zebra-printers-to/ta-p/3050532)
- [IETF — RFC 3805 Printer MIB v2](https://www.rfc-editor.org/rfc/rfc3805.html)
- [PWG — Internet Printing Protocol / IPP Everywhere workgroup](https://www.pwg.org/ipp/)
- [SOTI Connect — Certified Device List (OEMs & protocols)](https://pulse.soti.net/support/soti-connect/certified-device-list/?v=latest)
- [SOTI Connect — Zebra printer management (blog)](https://soti.net/resources/blog/2022/soti-connect-earns-its-stripes-with-zebra-printer-management/)
- [SATO — All-In-One Tool utility](https://www.satoamerica.com/resources/software/utilities/all-in-one-printer-utility-software)
- [TSC — TSC Console](https://usca.tscprinters.com/en/tsc-console)
- [Brother — BRAdmin Professional 4](https://support.brother.com/g/s/id/smb/pro4/pro4-b-function.html?c=us&lang=en)
- [Honeywell — Printer Management App / Operational Intelligence User Guide (PDF)](https://automation.honeywell.com/content/dam/honeywell-edam/sps/ppr/en-us/public/products/software/operational-intelligence/documents2/sps-ppr-hoi-pma-a-en-ug-01.pdf)
- [IANA — Private Enterprise Numbers (PEN) registry](https://www.iana.org/assignments/enterprise-numbers/)


> **Güven düzeyi:** Orta · **Kaynak sayısı:** 18
>
> **Doğrulanamayan / eksik noktalar:**
>  - PEN 683'ün kesin sahibi doğrulanamadı: IANA fetch'i (kısmi/truncated) '683 = Emcom Corp' derken üçüncü-taraf kaynak 'Transition Networks' diyor. Kesin sahiplik ve legacy ZebraNet print server'ın gerçek sysObjectID'si cihaz üzerinde snmpwalk ile teyit edilmeli.
>  - device.languages SGD'sinin tam kabul değerleri (ör. zpl / epl / epl_zpl / cpcl / hybrid_xml_zpl / line_print) çekilen bir resmi sayfadan birebir doğrulanamadı; ZPL II/ZBI 2/Set-Get-Do Programming Guide'dan teyit gerekir.
>  - PPME'nin sürüm-bazlı tam desteklenen model listesi (v4.3 User Guide'da açık liste yok); modelin PPME uyumluluğu Zebra support model matrisinden doğrulanmalı.
>  - Hangi legacy modellerin firmware ile Link-OS'a saha-yükseltilebildiği (upgradable) modele/kart tipine bağlı ve resmi olarak modelspesifik teyit gerektirir.
>  - SNMP seri-numarası ve model OID'leri modele göre değişir; production öncesi her model için snmpwalk ile doğrulama şarttır (cihaz gerektirir).
>  - SOTI Connect'in kesin sertifikalı model listeleri her sürümde değişir; canlı Certified Device List sürüm bazında yeniden kontrol edilmeli. Ayrıca Honeywell/SATO/TSC/Brother yazıcılarının RFC 3805 uyumluluk derinliği modele göre farklıdır ve cihazda snmpwalk ile doğrulanmalı.
