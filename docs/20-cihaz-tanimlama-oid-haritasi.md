[← Dökümantasyon indeksi](index.md)

## Cihaz Tanımlama: Model→OID ve Yetenek Haritaları

Bu bölüm, uzaktan güvenilir cihaz-tanımlama (identification) ve yetenek (capability) çıkarımı için Zebra Link-OS yazıcılarının **SNMP OID** ve **SGD (Set-Get-Do)** yüzeyini derinlemesine haritalar. Tüm teknik ifadeler (OID, komut, port, değer) orijinal/İngilizce ve birebir verilmiştir. Kesin değerlerin model/firmware'e göre değiştiği yerler açıkça işaretlenmiştir.

---

### 1. `sysObjectID` ve `sysDescr` / Device ID formatı

**Kritik bulgu — `sysObjectID` model ayırt etmez.** Tüm **gerçek Link-OS** yazıcılar (ör. `ZD421-203dpi`, `ZT411-203dpi`) standart `sysObjectID` (`1.3.6.1.2.1.1.2.0`) olarak **aynı** değeri döndürür:

```
sysObjectID.0 = 1.3.6.1.4.1.10642.1.1
```

Yani `sysObjectID` yalnızca "bu bir Zebra Link-OS yazıcısı" bilgisini verir; **model ayrımı için `zbrGeneralModel` (`1.3.6.1.4.1.10642.1.1.0`) leaf'i okunmalıdır.** ([servicenow.com](https://www.servicenow.com/community/itom-articles/how-to-successfully-set-up-snmp-discovery-for-zebra-printers-to/ta-p/3050532), [mibbrowser.online](https://mibbrowser.online/mibdb_search.php?mib=ZEBRA-QL-MIB))

> **DİKKAT — legacy G-Series (GK420d/GK420t) Link-OS DEĞİLDİR.** `GK420d`, Link-OS multiplatform SDK'nın desteklenen-yazıcı listesinde yer almayan eski nesil (legacy) bir **ZPL/EPL masaüstü** yazıcısıdır; Zebra bunun için ayrı bir *"Use the Link-OS SDK with Non-Link-OS Printers"* makalesi yayımlar. Bu cihazların SNMP'si opsiyonel **ZebraNet 10/100 internal print server** tarafından, enterprise **683** ağacı / bir print-server `sysObjectID` altında sunulur — `sysObjectID.0 = 1.3.6.1.4.1.10642.1.1` **değildir**. Dolayısıyla `10642.1.1` eşitliği yalnızca gerçek Link-OS yazıcılar (ör. `ZD421`, `ZT411`) için geçerlidir; GK-serisi bu tespit kuralına dahil edilmemelidir. ([supportcommunity.zebra.com — GK420d / Link-OS SDK Q&A](https://supportcommunity.zebra.com/s/), [developer.zebra.com — Use the Link-OS SDK with Non-Link-OS Printers](https://developer.zebra.com/blog/use-link-os-sdk-non-link-os-printers), [developer.zebra.com — Link-OS SDK Printer Compatibility](https://developer.zebra.com/content/link-os-sdk-printer-compatibility))

**IEEE-1284 Device ID string** (model, komut seti, sınıf) `1.3.6.1.4.1.10642.1.3.0`'da bulunur ve şu birebir formattadır (gerçek `ZD421` snmpwalk çıktısı):

```
MANUFACTURER:Zebra Technologies ;COMMAND SET:ZPL;MODEL:ZTC ZD421-203dpi ZPL;CLASS:PRINTER;OPTIONS:XML;
```

Standart `sysDescr` (`1.3.6.1.2.1.1.1.0`) sınıflandırma için "Zebra" alt dizesini içerir (`sysdescr.indexOf('Zebra') > -1`). ([servicenow.com](https://www.servicenow.com/community/itom-articles/how-to-successfully-set-up-snmp-discovery-for-zebra-printers-to/ta-p/3050532), [gist/fproperzi](https://gist.github.com/fproperzi/5269baf2e493046b05ff341029e8e5f5))

> Model string biçimi: `ZTC <model>-<dpi>dpi <dil>` (ör. `ZTC ZD421-203dpi ZPL`, `ZTC QLn320-203dpi CPCL`). Aynı biçim USB tarafında da `usb.device.product_string` ile döner.

---

### 2. Zebra kurumsal OID ağacı (enterprise 10642)

`oid-base.com` kaydına göre `1.3.6.1.4.1.10642` altındaki üst düğümler (birebir): ([oid-base.com](https://oid-base.com/get/1.3.6.1.4.1.10642))

| Node | Ad | Not |
|---|---|---|
| `10642.1` | `zbrGeneralInfo` | Model, firmware, Link-OS sürümü (aşağıda) |
| `10642.2` | `zbrPlatform` | Bazı firmware'lerde seri no burada |
| `10642.3` | `zbrOptions` | |
| `10642.10` | `zbrDevice` | |
| `10642.21` | `zbrSerialNumbers` | Adanmış seri-no ağacı |
| `10642.31` | `zbrDataCapture` | Tracked alerts tablosu |
| `10642.200` | `zql-zebra-ql` | **ZEBRA-QL-MIB** (aşağıda) |

#### 2a. `ZEBRA-MIB` / `zbrGeneralInfo` (10642.1.*) — pratik tanımlama OID'leri

| OID | Object / Alan | Örnek değer (gerçek cihaz) |
|---|---|---|
| `1.3.6.1.4.1.10642.1.1.0` | `zbrGeneralModel` (model) | `ZTC ZD421-203dpi ZPL` |
| `1.3.6.1.4.1.10642.1.2.0` | `zbrGeneralFirmwareVersion` | (firmware sürümü) |
| `1.3.6.1.4.1.10642.1.3.0` | 1284 Device ID string | (yukarıdaki `MANUFACTURER:...` bloğu) |
| `1.3.6.1.4.1.10642.1.18.0` | `zbrGeneralLINKOSVersion` | (Link-OS sürümü) |

`zbrGeneralModel`/`zbrGeneralFirmwareVersion`/`zbrGeneralLINKOSVersion` adları netdata resmi SNMP profilinde de doğrulanmıştır. ([netdata zebra-printer.yaml](https://raw.githubusercontent.com/netdata/netdata/master/src/go/plugin/go.d/config/go.d/snmp.profiles/default/zebra-printer.yaml))

**Seri numarası — birden çok OID adayı vardır ve model/firmware'e göre değişir (DİKKAT):**

| OID | Kaynak / Bağlam | Örnek |
|---|---|---|
| `1.3.6.1.4.1.10642.200.25.1.6` | `zql-device-serial-string` (ZEBRA-QL-MIB, RO) | — |
| `1.3.6.1.4.1.10642.2.3.27.0` | ServiceNow: "newer Link OS models" | `31422GCI4143RHH` |
| `1.3.6.1.4.1.10642.1.9.0` | Topluluk snmpwalk (ZD421) | `D6J211701128` |

Aynı topluluk kaynağı `10642.1.4.0`→isim (`Z203037`) ve `10642.1.7.0`→firmware (`N93_21_07P55716-v15`) gözlemler; ancak bu `.1.4/.1.7/.1.9` eşlemeleri **resmi MIB adlarıyla değil, gözlemle** verilmiştir; resmi netdata profili firmware'i `.1.2.0`'da tanımlar. Bu tutarsızlık fiziksel cihazda doğrulanmalıdır. ([gist/fproperzi](https://gist.github.com/fproperzi/5269baf2e493046b05ff341029e8e5f5), [servicenow.com](https://www.servicenow.com/community/itom-articles/how-to-successfully-set-up-snmp-discovery-for-zebra-printers-to/ta-p/3050532))

#### 2b. `ZEBRA-QL-MIB` (10642.200.*) — cihaz kimlik OID'leri

| OID | Object | Erişim |
|---|---|---|
| `1.3.6.1.4.1.10642.200.25.1.6` | `zql-device-serial-string` (seri no) | read-only |
| `1.3.6.1.4.1.10642.200.25.1.8` | `zql-device-unique-id` | **read-write** |
| `1.3.6.1.4.1.10642.200.25.1.2` | `zql-device-product-id` | read-only |
| `1.3.6.1.4.1.10642.200.25.1.4` | `zql-device-product-string` | read-only |
| `1.3.6.1.4.1.10642.200.25.1.5` | `zql-device-manufacturer-string` | read-only |
| `1.3.6.1.4.1.10642.200.25.1.1` | `zql-device-vendor-id` | read-only |
| `1.3.6.1.4.1.10642.200.25.1.3` | `zql-device-device-version` | read-only |
| `1.3.6.1.4.1.10642.200.19.7` | `zql-device-product-name` | read-only |
| `1.3.6.1.4.1.10642.200.19.5/.6` | `zql-device-company-name` | read-only |
| `1.3.6.1.4.1.10642.200.18.3` | `zql-appl-version` (uygulama/firmware) | read-only |
| `1.3.6.1.4.1.10642.200.11.24` | `zql-wlan-firmware-version` | read-only |
| `1.3.6.1.4.1.10642.200.4.1` | `zql-head-latch` (printhead latch durumu) | read-only |

> ZEBRA-QL-MIB'de açık bir "printhead serial/resistance" OID'i **yoktur**; printhead için yalnızca `zql-head-latch` (kapak durumu) bulunur. Printhead çözünürlüğü SGD (`head.resolution.in_dpi`, aşağıda) ile alınır. ([mibbrowser.online](https://mibbrowser.online/mibdb_search.php?mib=ZEBRA-QL-MIB), [github kmalinich ZEBRA-QL-MIB.mib](https://github.com/kmalinich/snmp-mibs/blob/master/ZEBRA-QL-MIB.mib))

> **Not:** `zql-device-unique-id` (`10642.200.25.1.8`) **read-write**'tır; SGD `device.unique_id` bununla eşleşir ve varsayılanı seri no olsa da kullanıcı değiştirebilir → seri no yerine güvenilmez.

---

### 3. Uzaktan model & yetenek tespiti — SGD `getvar` (ZPL/Weblink)

Aşağıdakiler resmi **ZPL/SGD Programming Guide P1134473-10EN Rev A**'dan birebir alınmıştır.

| SGD komutu | Ne döner (birebir) | Değerler / Not |
|---|---|---|
| `getvar "appl.name"` | Yazıcının **firmware version**'ı | — |
| `getvar "head.resolution.in_dpi"` | Print head çözünürlüğü (integer) | `"200"`, `"300"`, `"600"` — **203 dpi cihaz `"200"` döner, `"203"` değil** |
| `getvar "device.product_name_submodel"` | PCC/SKU'dan türetilen alt-model | `"hc"` (QLn Healthcare) · `"none"` (QLn Standard ve diğer tüm yazıcılar) |
| `getvar "device.unique_id"` | Yazıcı tanımlayıcı (printer identifier) | Varsayılan seri no; değiştirilebilir |
| `getvar "usb.device.product_string"` | USB ürün dizesi | Örn. `"ZTC QLn320-203dpi CPCL"` |

**`device.product_name` hakkında (DİKKAT):** ZPL kılavuzunda **ayrı bir komut sayfası olarak belgelenmemiştir**; yalnızca `ip.dhcp.vendor_class_id` dizesinin bileşeni olarak geçer:

```
(device.company_name)(device.product_name)–(head.resolution.in_dpi) (device.pnp_option)
```

Weblink/JSON raporlarında `"device.product_name"` alanı olarak yer alır ve pratikte `getvar "device.product_name"` taban model adını (ör. `ZD621`) döndürür. Belgelenmiş, garantili model-tespit yolu ise: **SNMP `zbrGeneralModel` (`10642.1.1.0`)** + SGD `device.product_name_submodel`. `device.product_name`'in birebir çıktı formatı fiziksel cihazda doğrulanmalıdır. ([ZPL PG P1134473-10EN](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf), [docs.zebra.com weblink basic-configuration](https://docs.zebra.com/us/en/printers/software/zpl-pg/using-weblink/configuring-weblink/basic-configuration.html))

**Önerilen tespit stratejisi:** (1) SNMP `sysObjectID` = `10642.1.1` ile "Zebra Link-OS" doğrula → (2) `10642.1.1.0` (`zbrGeneralModel`) ile model+dpi+dil string'i al → (3) `head.resolution.in_dpi` + `appl.name` (firmware) + `device.product_name_submodel` ile yetenekleri daralt → (4) seri no için `10642.200.25.1.6` (ZEBRA-QL-MIB) veya model'e uygun alternatif OID.

---

### 4. `media.speed` geçerli aralıkları (model / dpi'ye göre)

**SGD tanımı (birebir, ZPL PG):**

```
! U1 setvar "media.speed" "value"     ; Values: "2" to "12" ips
                                       ;  "up"  = +1 birim, "down" = -1 birim
                                       ; Default: "2"
! U1 getvar "media.speed"
```
İlgili ZPL komutu: `^PR`. Kılavuzdaki `"2" to "12"` **genel** ifadedir; **gerçek min/max her model ve dpi'ye göre değişir** ve model kullanım kılavuzunda/teknik spec sheet'inde tanımlıdır: ([ZPL PG P1134473-10EN, s.884](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf))

| Aile / Model | 203 dpi | 300 dpi | 600 dpi | Kaynak |
|---|---|---|---|---|
| **ZD621** (Desktop) | 2 to 8 ips | 2 to 6 ips | — | [docs.zebra.com ZD421/ZD621 UG](https://docs.zebra.com/us/en/printers/desktop/zd421-and-zd621-desktop-printers-user-guide/color-touch-display-and-controls/print-menu/print-print-quality-print-speed.html) |
| **ZT510** (Industrial) | **2.4 to 12 ips** | **2.4 to 10 ips** | — | [zebra.com ZT510 tech-spec sheet](https://www.zebra.com/content/dam/zebra_dam/en/tech-specs/zt510-technical-spec-sheet-a4-en-us.pdf) |
| **ZT411** (Industrial) | 2.4 to 14 ips (`61–356 mm/s`) | 2.4 to 10 ips (`61–254 mm/s`) | 1.5 to 4 ips (`38–102 mm/s`) | [docs.zebra.com ZT411/ZT421 UG](https://docs.zebra.com/us/en/printers/industrial/zt411-zt421-industrial-printer-user-guide/c-zt4x1-specs/r-zt4x1-printing-specifications.html) |
| **ZT421** (Industrial) | 2.4 to 12 ips (`61–305 mm/s`) | 2.4 to 10 ips | (yok) | (aynı) |
| **ZQ511 / ZQ521** (Mobile) | ~5 ips maks (`127 mm/s`) | — | — | [zebra.com ZQ511/ZQ521 spec](https://www.zebra.com/us/en/products/spec-sheets/printers/mobile/zq511-zq521.html) |

> **ZT510 kaynak notu (DİKKAT):** Zebra **ZT510 teknik spec sheet**'i programlanabilir hızları birebir `2.4, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12` (203 dpi) ve `2.4, 3, 4, 5, 6, 7, 8, 9, 10` (300 dpi) olarak listeler → **minimum 2.4 ips** (jenerik SGD "2"nin değil). ZT510 user guide'ın "Printing Specifications" sayfası aynı aralığı `2 to 12 / 2 to 10` (25.4 mm artışlı) olarak yazar; iki resmi Zebra kaynağı arasındaki bu min-hız tutarsızlığı fiziksel cihazda `media.speed` `getvar`/`setvar` ile doğrulanmalıdır. ([zebra.com ZT510 tech-spec](https://www.zebra.com/content/dam/zebra_dam/en/tech-specs/zt510-technical-spec-sheet-a4-en-us.pdf), [docs.zebra.com ZT510 UG printing-specifications](https://docs.zebra.com/us/en/printers/industrial/zt510-ug/specifications/printing-specifications.html))

> Gözlemler: (a) `media.speed` adımları `25.4 mm/s` (= 1 ips) artışlıdır (ZT4x1/ZT510). (b) ZT411 203 dpi'de max **14 ips** olup jenerik SGD "2–12" ifadesini aşar → jenerik aralığa güvenilmemeli. (c) 600 dpi kafalarda tavan belirgin düşer (ZT411: 4 ips). (d) Mobil (ZQ) değerleri spec-sheet **maksimum** hızıdır; `media.speed` setvar aralığı cihaza göre değişir ve fiziksel doğrulama gerektirir.

---

### 5. `device.advanced_security_mode` (ASM) davranışı

**SGD tanımı (birebir, ZPL PG s.666):**

```
! U1 getvar "device.advanced_security_mode"
    Values:
      "advanced"  -> ASM enabled
      "none"      -> ASM disabled
```
Yalnızca **getvar** (salt-okuma raporu); ayrıntı için **Link-OS PrintSecure Printer Administration Guide** referans gösterilir. ([ZPL PG P1134473-10EN](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf))

**PrintSecure Administration Guide P1099957-12EN (s.56–58) — birebir davranış:** ([PrintSecure P1099957-12EN](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf))

- ASM **Link-OS 7.4.2** ile tanıtıldı; yazıcıyı "secure by default" duruma alır ve **Protected Mode**'u etkinleştirir.
- **Avrupa Birliği'nde satılan yazıcılar kutudan ASM modunda gelir** → `device.advanced_security_mode` = `"advanced"`. Diğer bölgelerdeki kullanıcılar aynı güvenliği manuel ayarlayabilir.
- ASM ilk kurulduğunda Protected Mode açıktır; güvenlik ayarlarını değiştirmek için bir **password** tanımlanmalıdır.

**ASM'de varsayılan olarak KAPATILAN servisler (yeni default değerleriyle) — cihaz tanımlamayı doğrudan etkiler:**

| SGD | ASM default | Tespit etkisi |
|---|---|---|
| `ip.snmp.enable` | `off` | **SNMP tabanlı tespit çalışmaz** |
| `ip.tcp.enable` | `off` | **Raw TCP (9100) kapalı** |
| `ip.udp.enable` | `off` | UDP keşif kapalı |
| `ip.http.enable` / `ip.https.enable` | `off` | Web arayüzü kapalı |
| `ip.ftp.enable` / `ip.lpd.enable` | `off` | — |
| `ip.pop3/smtp.enable` | `off` | — |
| `ip.dhcp.auto_provision` | `off` | — |
| `ip.ipp.mode` | `ipps` | Yalnızca IPPS |
| `wlan.enable` | `off` | — |
| `usb.mirror.enable` | `off` | — |
| `zbi.enable` | `off` | — |
| `device.allow_firmware_downloads` | `no` | — |
| `bluetooth.minimum_security_mode` | `2` (ekransız), diğerleri `3` | — |
| `ip.http.admin_password` / `display.password.current` | `""` | — |

**ASM'de varsayılan AÇIK kalan servisler:** `bluetooth.enable=on`, `internal_wired.enable=on`, `ip.discovery.enable=on`, `ip.ipp.enable=on`, `ip.tls.enable=on`.

> **Sonuç (identification için kritik):** EU'da satılan ve ASM'de olan bir yazıcıda `ip.snmp.enable=off` ve `ip.tcp.enable=off` olduğundan, standart SNMP/9100 keşfi **başarısız olur**. Bu cihazlarda tanımlama için `ip.discovery.enable` (Zebra keşif) veya **IPPS** (`631/TCP over TLS`) kullanılmalı, ya da yazıcı yeniden yapılandırılmalıdır. Ayrıca EMEA'da 1 Ağustos 2025 sonrası alınan yazıcılarda `device.allow_firmware_downloads` varsayılanı `"no"`dur.

---

### 6. Kısmi Yetenek Haritası — SGD Command Support matrisi (aile sütunları)

ZPL PG'deki "SGD Command Support" matrisi komutları **üç sınıf** ve aşağıdaki aile-sütunlarına göre listeler (X = destekli). `appl.name` ve `media.speed` üç sınıfta da tüm sütunlarda X'lidir. ([ZPL PG P1134473-10EN, SGD Command Support](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf))

| Sınıf | Sütun (aile) başlıkları — birebir |
|---|---|
| **Industrial** | `105SL` · `110Xi4/140Xi4/170Xi4/220Xi4` · `ZM400/ZM600` · `ZT210/ZT220/ZT230` · `ZT410/ZT420` · `ZT510` · `ZT610/ZT620` |
| **Desktop** | `GK420` · `GK888t` · `GT800` · `GX420d` · `HC100` · `ZD220/ZD230` · `ZD410/ZD420` · `ZD500/ZD510` · `ZD620` · `ZD888` |
| **Mobile** | `iMZ220/iMZ320` · `KR403` · `QLn220/QLn320/QLn420` · `ZQ112/ZQ120/ZQ220` · `ZQ310/ZQ320` · `ZQ510/ZQ520` · `ZQ610/ZQ620/ZQ630` · `ZR138` · `ZR318/ZR328/ZR338` · `ZR628/ZR638/ZR658/ZR668` |

> Not: Bu matriste yer alan `GK420`/`GK888t`/`GX420d` gibi G-serisi masaüstü modelleri **legacy (non-Link-OS)** yazıcılardır (bkz. §1 DİKKAT); ZPL PG matrisi ZPL komut desteğini listeler, Link-OS SNMP `sysObjectID` kimliğini değil. `device.advanced_security_mode` bu (görece eski) matriste yer almaz; ASM firmware'e bağlıdır (Link-OS ≥ 7.4.2). Matris yeni modelleri (ör. `ZD621`, `ZT411/ZT421`) içermez → matris kesin destek referansı değil, ailelere göre kaba haritadır; her komutun cihazda `getvar` ile `"?"` (desteklenmiyor) yanıtı test edilerek doğrulanmalıdır.

---

### 7. Özet çıkarım kuralları

1. **Zebra mı?** `sysObjectID.0 == 1.3.6.1.4.1.10642.1.1` veya `sysDescr` içinde "Zebra". (Not: legacy G-serisi GK420d/GK420t bu `10642.1.1` kuralına uymaz; SNMP'leri ZebraNet print-server / enterprise 683 ağacındandır.)
2. **Model?** `10642.1.1.0` (`zbrGeneralModel`) → `ZTC <model>-<dpi>dpi <dil>` string'ini ayrıştır. `sysObjectID` model vermez.
3. **DPI/yetenek?** `head.resolution.in_dpi` (`"200"/"300"/"600"`), `appl.name` (firmware), `device.product_name_submodel` (`hc`/`none`).
4. **Hız aralığı?** `media.speed` jenerik `"2"–"12"` değil; model+dpi kılavuz/spec değerini kullan (yukarıdaki tablo; ör. ZT510 = `2.4–12` / `2.4–10` ips).
5. **Güvenlik durumu / erişilebilirlik?** `device.advanced_security_mode` = `advanced` ise SNMP/9100 muhtemelen kapalı; IPPS/discovery kullan.

---

## Kaynaklar

- [ServiceNow — Set up SNMP Discovery for Zebra printers](https://www.servicenow.com/community/itom-articles/how-to-successfully-set-up-snmp-discovery-for-zebra-printers-to/ta-p/3050532)
- [MIB Browser — ZEBRA-QL-MIB](https://mibbrowser.online/mibdb_search.php?mib=ZEBRA-QL-MIB)
- [gist/fproperzi — Zebra ZD421 snmpwalk çıktısı](https://gist.github.com/fproperzi/5269baf2e493046b05ff341029e8e5f5)
- [oid-base.com — 1.3.6.1.4.1.10642 (Zebra enterprise ağacı)](https://oid-base.com/get/1.3.6.1.4.1.10642)
- [netdata — zebra-printer.yaml SNMP profili](https://raw.githubusercontent.com/netdata/netdata/master/src/go/plugin/go.d/config/go.d/snmp.profiles/default/zebra-printer.yaml)
- [github kmalinich — ZEBRA-QL-MIB.mib](https://github.com/kmalinich/snmp-mibs/blob/master/ZEBRA-QL-MIB.mib)
- [Zebra ZPL/SGD Programming Guide P1134473-10EN](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf)
- [docs.zebra.com — Weblink basic configuration](https://docs.zebra.com/us/en/printers/software/zpl-pg/using-weblink/configuring-weblink/basic-configuration.html)
- [docs.zebra.com — ZD421/ZD621 UG print speed](https://docs.zebra.com/us/en/printers/desktop/zd421-and-zd621-desktop-printers-user-guide/color-touch-display-and-controls/print-menu/print-print-quality-print-speed.html)
- [Zebra ZT510 technical spec sheet (PDF) — programmable print speeds 2.4-12 / 2.4-10](https://www.zebra.com/content/dam/zebra_dam/en/tech-specs/zt510-technical-spec-sheet-a4-en-us.pdf)
- [docs.zebra.com — ZT510 UG Printing Specifications](https://docs.zebra.com/us/en/printers/industrial/zt510-ug/specifications/printing-specifications.html)
- [docs.zebra.com — ZT411/ZT421 UG Printing Specifications](https://docs.zebra.com/us/en/printers/industrial/zt411-zt421-industrial-printer-user-guide/c-zt4x1-specs/r-zt4x1-printing-specifications.html)
- [zebra.com — ZQ511/ZQ521 spec sheet](https://www.zebra.com/us/en/products/spec-sheets/printers/mobile/zq511-zq521.html)
- [Zebra PrintSecure Administration Guide P1099957-12EN](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf)
- [developer.zebra.com — Use the Link-OS SDK with Non-Link-OS Printers](https://developer.zebra.com/blog/use-link-os-sdk-non-link-os-printers)
- [developer.zebra.com — Link-OS SDK Printer Compatibility](https://developer.zebra.com/content/link-os-sdk-printer-compatibility)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 16
>
> **Doğrulanamayan / eksik noktalar:**
>  - ZT510 min-hız için iki resmi Zebra kaynağı çelişiyor: teknik spec sheet '2.4 to 12/10' derken user guide 'Printing Specifications' sayfası '2 to 12/10' diyor. Düzeltme spec sheet'e göre 2.4 alındı; kesin değer fiziksel cihazda media.speed getvar/setvar ile doğrulanmalı.
>  - GK420d için verilen Zebra Support Community Q&A sayfasının kalıcı derin-linki bulunamadı; genel supportcommunity.zebra.com kökü verildi. GK420d'nin non-Link-OS statüsü developer.zebra.com 'Use the Link-OS SDK with Non-Link-OS Printers' makalesi ve Link-OS SDK Printer Compatibility sayfasıyla desteklenmiştir.
>  - GK420d SNMP'sinin enterprise 683 ağacı / print-server sysObjectID altında sunulduğu bilgisi düzeltmede belirtilmiştir; fiziksel bir ZebraNet 10/100 print-server takılı GK420d üzerinde snmpwalk ile birebir doğrulanmadı.
