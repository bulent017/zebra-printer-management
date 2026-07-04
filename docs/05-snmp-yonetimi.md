[← Dökümantasyon indeksi](index.md)

## SNMP ile Yönetim: MIB, OID'ler, v3 ve Trap

Zebra Link-OS yazıcıları, endüstri standardı SNMP (Simple Network Management Protocol) protokolü ile keşif, izleme ve yapılandırma için yönetilebilir. Yazıcı hem standart IETF MIB'lerini (Printer MIB, Host Resources MIB) hem de Zebra'ya özel (private) bir MIB'i destekler. Bu bölüm; kurumsal OID ağacını, kullanılan standart MIB'leri, SNMP sürümlerini, SGD üzerinden yapılandırmayı, SNMPv3'ü ve trap/alarm yönlendirmesini birebir komut ve OID düzeyinde belgeler.

### 1. Genel Mimari ve Portlar

SNMP servisi UDP port 161 üzerinde çalışır; yazıcı ayrıca SNMP trap (alarm) mesajları gönderebilir; trap alıcısı için standart hedef UDP port 162'dir. Servis, temel Printer MIB'in bir kısmını ve Zebra'ya özel ayarları içeren bir private MIB'i destekler. Varsayılan olarak `public` community name kullanılır; kullanılacaksa varsayılan community name mutlaka değiştirilmelidir (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf , "SNMP Service" bölümü, P1099957-12EN Sayfa 24).

| Amaç | Protokol / Port |
|---|---|
| SNMP sorgu/yapılandırma (GET/SET) | UDP 161 |
| SNMP trap gönderimi (alerts) | UDP 162 (varsayılan) |

SNMP kapasitesi `ip.snmp.enable` komutu ile kontrol edilir. Bu servis kapalıyken (`off`) SNMP hedefli alertler de çalışmaz (kaynak: PrintSecure Guide, "SNMP SERVICE").

### 2. Zebra Kurumsal (Enterprise) OID Ağacı: 1.3.6.1.4.1.10642

Zebra Technologies'in IANA kurumsal (private enterprise) numarası **10642**'dir. Tam kök:

```
1.3.6.1.4.1.10642 = { iso(1) identified-organization(3) dod(6) internet(1) private(4) enterprise(1) 10642 }  ->  zebra
```

(kaynak: https://oid-base.com/get/1.3.6.1.4.1.10642). Bu kök altında birden fazla alt ağaç bulunur; hangi OID'lerin döndüğü **model ve firmware'e göre değişir**, bu nedenle kesin ve eksiksiz liste için MIB dosyasının yazıcının kendisinden alınması tavsiye edilir (bkz. Bölüm 8).

Gözlemlenen ve resmî belgelerde/kayıtlarda geçen başlıca alt ağaçlar:

| OID (alt ağaç) | Anlamı / MIB |
|---|---|
| `1.3.6.1.4.1.10642.1` | ZebraNet PrintServer envanter düğümü (model/firmware/seri no burada). sysObjectID genellikle `1.3.6.1.4.1.10642.1.1` veya `...10642.1.1.0` değerini döndürür. |
| `1.3.6.1.4.1.10642.200` | `ZEBRA-QL-MIB` modülü (mobil/QL serisi; cihaz, bellek, güç, odometre nesneleri) |
| `1.3.6.1.4.1.10642.2`, `.6`, `.20` | Link-OS private MIB alt ağaçları (SGD ayarlarının OID karşılıkları) |

Demo taramasında görülen `sysObjectID = 1.3.6.1.4.1.10642.1.1` ve envanterin `10642.1.x` altında olması, ZebraNet PrintServer düğümü ile tutarlıdır (kaynak: https://www.servicenow.com/community/itom-articles/how-to-successfully-set-up-snmp-discovery-for-zebra-printers-to/ta-p/3050532 — topluluk kaynağı; kesin numaralar model/firmware'e bağlıdır).

**Gözlemlenen envanter OID'leri (10642.1.x — modele göre değişir, doğrulanmalı):**

| OID | İçerik | Örnek dönüş |
|---|---|---|
| `1.3.6.1.4.1.10642.1.1.0` | Model / device description | — |
| `1.3.6.1.4.1.10642.1.2.0` | Firmware version | — |
| `1.3.6.1.4.1.10642.1.4.0` | Serial number | `ZBR4652561` |
| `1.3.6.1.4.1.10642.2.3.27.0` | Serial number (bazı Link-OS modellerinde) | `31422GCI4143RHH` |

**ZEBRA-QL-MIB (10642.200.x) örnek nesneler:**

| OID | Nesne adı | Açıklama |
|---|---|---|
| `1.3.6.1.4.1.10642.200.19.6` | zql-device-company-name | Üretici adı |
| `1.3.6.1.4.1.10642.200.19.7` | zql-device-product-name | Ürün/model adı |
| `1.3.6.1.4.1.10642.200.19.8` | zql-device-status | Cihaz durumu |
| `1.3.6.1.4.1.10642.200.13.2` | zql-memory-ram-size | RAM boyutu |
| `1.3.6.1.4.1.10642.200.14.3` | zql-power-status | Güç/pil durumu |
| `1.3.6.1.4.1.10642.200.17.2` | zql-odometer-total-label-count | Toplam etiket sayacı |

(kaynak: ZEBRA-QL-MIB dosyası, OID kayıt tabloları). Ayrıca Link-OS SDK'daki `SnmpPrinter` sınıfı, herhangi bir SGD/ayarı ilgili private OID üzerinden `GetOidValue()`/`SetOidValue()` ile okuyabilir/yazabilir (örn. `1.3.6.1.4.1.10642.6.4.0` print adjustment, `1.3.6.1.4.1.10642.20.3.5.0` friendly name) (kaynak: https://techdocs.zebra.com/link-os/2-14/pc_net/content/html/4d81b8b7-cdb0-67dc-4c1e-701d26496a5b).

> Not (Non-Link-OS): Eski/legacy yazıcılarda envanter için `1.3.6.1.4.1.683` (base) ve `1.3.6.1.4.1.683.6.0` gibi OID'ler kullanılır; bunlar model bağımlı ve güvenilirliği düşüktür, keşif için SNMP walk önerilir.

### 3. Standart MIB'ler

#### 3.1 MIB-II / SNMPv2-MIB — Keşif (Discovery)

Keşif için standart system grubu (`1.3.6.1.2.1.1`) kullanılır:

| OID | Nesne | Açıklama |
|---|---|---|
| `1.3.6.1.2.1.1.1.0` | sysDescr | Cihaz tanımı (model/firmware metni) |
| `1.3.6.1.2.1.1.2.0` | sysObjectID | Üretici ürün OID'i (Zebra'da `1.3.6.1.4.1.10642...` döner) |
| `1.3.6.1.2.1.1.3.0` | sysUpTime | Çalışma süresi |
| `1.3.6.1.2.1.1.4.0` | sysContact | İletişim |
| `1.3.6.1.2.1.1.5.0` | sysName | Cihaz adı |
| `1.3.6.1.2.1.1.6.0` | sysLocation | Konum |

`sysDescr` + `sysObjectID` kombinasyonu, cihazın Zebra olduğunu ve modelini tespit etmenin standart yoludur.

#### 3.2 Host Resources MIB (RFC 2790) — 1.3.6.1.2.1.25

Base OID: `1.3.6.1.2.1.25` (kaynak: https://www.rfc-editor.org/rfc/rfc2790.txt).

| OID | Nesne | Değerler |
|---|---|---|
| `1.3.6.1.2.1.25.3.2.1.5` | hrDeviceStatus | 1=unknown, 2=running, 3=warning, 4=testing, 5=down |
| `1.3.6.1.2.1.25.3.5.1.1` | hrPrinterStatus | 1=other, 2=unknown, 3=idle, 4=printing, 5=warmup |
| `1.3.6.1.2.1.25.3.5.1.2` | hrPrinterDetectedErrorState | OCTET STRING (bit maskesi, aşağıda) |

**hrPrinterDetectedErrorState bit anlamları** (bit 0 = ilk baytın en anlamlı biti; 1 = koşul tespit edildi):

| Bit | Koşul | Bit | Koşul |
|---|---|---|---|
| 0 | lowPaper | 8 | inputTrayMissing |
| 1 | noPaper | 9 | outputTrayMissing |
| 2 | lowToner | 10 | markerSupplyMissing |
| 3 | noToner | 11 | outputNearFull |
| 4 | doorOpen | 12 | outputFull |
| 5 | jammed | 13 | inputTrayEmpty |
| 6 | offline | 14 | overduePreventMaint |
| 7 | serviceRequested | | |

(kaynak: RFC 2790, hrPrinterDetectedErrorState). Örnek: `noPaper` (bit 1) için ilk baytta `0100 0000` = 0x40 set edilir.

#### 3.3 Printer MIB v2 (RFC 3805) — 1.3.6.1.2.1.43

Base OID: `1.3.6.1.2.1.43` (kaynak: https://www.rfc-editor.org/rfc/rfc3805.html).

| OID | Tablo/nesne | Açıklama |
|---|---|---|
| `1.3.6.1.2.1.43.5.1.1` | prtGeneralTable | Genel yazıcı yapılandırma ve durumu |
| `1.3.6.1.2.1.43.12.1.1` | prtMarkerSuppliesTable | Sarf malzemeleri (toner/ribbon vb.) |
| `1.3.6.1.2.1.43.18.1.1` | prtAlertTable | Aktif yazıcı olayları/alarmları |
| `1.3.6.1.2.1.43.18.1.1.x` | prtAlertSeverityLevel / prtAlertCode | Alarm önem düzeyi ve kodu |

Not: Zebra "temel Printer MIB'in bir kısmını" destekler (kaynak: PrintSecure Guide, SNMP Service); dolayısıyla tüm RFC 3805 tabloları her modelde dolu olmayabilir.

#### 3.4 HP-JetDirect uyumlu ağaç (1.3.6.1.4.1.11)

ZebraNet print server'lar geçmişte bazı yönetim araçlarıyla uyum için HP JetDirect benzeri nesneleri emüle edebilmiştir; ancak bu ağacın (`1.3.6.1.4.1.11`) güncel Link-OS yazıcılarda desteği resmî Zebra dokümanından bu araştırmada birebir teyit edilememiştir (bkz. gaps).

### 4. Desteklenen SNMP Sürümleri ve Varsayılan Community

- Yazıcı **SNMP v1, v2c ve v3**'ü destekler. Varsayılan mod yalnızca **v1/2c**'dir; SNMPv3 ayrıca yapılandırılana kadar kapalıdır (kaynak: PrintSecure Guide, "SNMPv3 and v1/2c Interactions").
- Varsayılan community name (get/set/trap için) `public`'tir (kaynak: ZPL/SGD Programming Guide P1134473-10EN, `ip.snmp.get_community_name` / `set_community_name` / `trap_community_name`).

**v1/2c ile v3 etkileşimi:**

| Durum | Davranış |
|---|---|
| Yalnızca v1/2c (varsayılan) | get/set community erişimi normal; v3 MIB'lere erişim yok |
| v3 etkin, v1/2c erişimi | get community read-only; set community (farklıysa) devre dışı |
| v3 erişimi (yapılandırılmış) | v3 kullanıcısı read-write; v3 MIB'leri read-only (KeyChanges hariç) |

### 5. SNMP'yi SGD ile Açma / Yapılandırma (v1/2c)

Aşağıdaki `ip.snmp.*` SGD komutları ile SNMP açılır ve community name'ler ayarlanır:

```
# SNMP servisini aç/kapat
! U1 setvar "ip.snmp.enable" "on"
! U1 setvar "ip.snmp.enable" "off"
! U1 getvar "ip.snmp.enable"

# GET community name (sorgular için) - maks. 19 alfasayısal karakter
! U1 setvar "ip.snmp.get_community_name" "public"
! U1 getvar "ip.snmp.get_community_name"   # koruma için "*" döner

# SET community name (uzaktan değişiklik için) - maks. 19 alfasayısal karakter
! U1 setvar "ip.snmp.set_community_name" "public"
! U1 getvar "ip.snmp.set_community_name"   # koruma için "*" döner

# TRAP community name - maks. 20 alfasayısal karakter
! U1 setvar "ip.snmp.trap_community_name" "public"
! U1 getvar "ip.snmp.trap_community_name"
```

| SGD komutu | Varsayılan | Sınır |
|---|---|---|
| `ip.snmp.enable` | `on` (aşağıdaki EMEA istisnası hariç) | on/off |
| `ip.snmp.get_community_name` | `public` | maks. 19 alfasayısal |
| `ip.snmp.set_community_name` | `public` | maks. 19 alfasayısal |
| `ip.snmp.trap_community_name` | `public` | maks. 20 alfasayısal |

**ÖNEMLİ (EU RED / güvenli varsayılan):** `ip.snmp.enable` varsayılanı, **1 Ağustos 2025 sonrasında EMEA bölgesinde satın alınan yazıcılarda `off`**, diğer tüm yazıcılarda `on`'dur (kaynak: ZPL/SGD Programming Guide P1134473-10EN, `ip.snmp.enable`). Bu, Link-OS 7.4.2 ile gelen Advanced Security Mode (ASM) / "secure by default" durumu ile ilişkilidir; AB'de satılan yazıcılar bu modda gelir ve `device.advanced_security_mode` "advanced" bildirir (kaynak: PrintSecure Guide, "Best Practices – Secure by Default", Sayfa 57).

### 6. SNMP SET ile Yapılandırma Değiştirme ve SNMP Üzerinden SGD Gönderme

- Uzaktan SNMP SET yapabilmek için SNMP client'ın, yazıcının **set community name**'i ile eşleşen değeri sağlaması gerekir (kaynak: `ip.snmp.set_community_name`).
- Zebra private MIB, SGD ayarlarını OID karşılıkları üzerinden okumaya/yazmaya izin verir. Link-OS SDK `SnmpPrinter` sınıfı bu amaçla `GetOidValue()` / `SetOidValue()` metodlarını sunar; böylece ayarlar SNMP SET ile değiştirilebilir (kaynak: https://techdocs.zebra.com/link-os/2-14/pc_net/content/html/4d81b8b7-cdb0-67dc-4c1e-701d26496a5b).
- **Protected Mode etkinken**, korumalı ayarlara yazma işlemleri protokol sürümünden bağımsız olarak engellenir; tüm güvenlik yapılandırması "protect" JSON operasyonları ile yapılmalıdır (kaynak: PrintSecure Guide, "IMPORTANT: When Protected Mode is enabled...").

### 7. SNMPv3 Yapılandırması (Protected Mode + JSON)

SNMPv3'ü kullanabilmek için yazıcıda önce **Protected Mode** etkinleştirilmeli (Protected Mode admin parolası ayarlanmalı) ve yapılandırma JSON ile yapılmalıdır. `setup-snmpv3-user` operasyonu ile admin veya monitor kullanıcısı oluşturulur/güncellenir/silinir; **bir kullanıcı oluşturulur oluşturulmaz SNMPv3 otomatik etkinleşir**. Kullanıcı yoksa SNMPv3 otomatik devre dışıdır. Değişikliklerin etkili olması için network/device reset gerekir (kaynak: PrintSecure Guide, "Best Practices – Configuring SNMPv3", Sayfa 63; ayrıca https://www.zebra.com/content/dam/zebra_dam/en/white-paper/printers-white-paper-snmpv3-en-us.pdf).

- **2 kullanıcı** desteklenir: bir **admin** (read-write) ve bir **monitor** (read-only).
- Kullanıcı oluşturulduktan sonra yalnızca authentication/privacy parametreleri güncellenebilir; username veya access değiştirmek için kullanıcı silinip yeniden oluşturulmalıdır.

**`setup-snmpv3-user` parametreleri:**

| Parametre | Aralık / değer | Açıklama |
|---|---|---|
| `action` | `create`, `update`, `delete` | İşlem türü |
| `access` | `read-write` (Admin), `read-only` (Monitor) | Varsayılan `read-write` |
| `username` | — | SNMPv3 kullanıcı adı |
| `auth-passphrase` | — | Authentication passphrase (create/update'te gerekli) |
| `auth-protocol` | `SHA`, `MD5` | Authentication protokolü |
| `priv-passphrase` | — | Privacy passphrase (create/update'te gerekli) |
| `priv-protocol` | `AES`, `DES` | Privacy protokolü |

**Admin kullanıcısı oluşturma (birebir örnek):**

```json
{}{
   "protect":{
      "authentication":{
         "username":"admin",
         "password":"<your-strong-password-here>",
         "type":"basic"
      },
      "operation":"setup-snmpv3-user",
      "setup-snmpv3-user":{
         "action":"create",
         "access":"read-write",
         "username":"<YourSNMPv3AdminName>",
         "auth-passphrase":"<your-strong-auth-passphrase>",
         "auth-protocol":"SHA",
         "priv-passphrase":"<your-strong-priv-passphrase>",
         "priv-protocol":"AES"
      }
   }
}
```

**SNMPv3'ü devre dışı bırakma (kullanıcı kimlik bilgilerini koruyarak):**

```json
{}{
   "protect":{
      "authentication":{"username":"admin","password":"<password>","type":"basic"},
      "operation":"configure-one",
      "configure-one":{"snmpv3-enable":"off"}
   }
}
```

Yeniden etkinleştirmek için aynı komutta `"snmpv3-enable":"on"` kullanılır.

**SNMPv3 durumunu SGD ile okuma (getvar):**

```
! U1 getvar "ip.snmpv3.enable"                  # on / off
! U1 getvar "ip.snmpv3.admin.name"
! U1 getvar "ip.snmpv3.admin.auth_protocol"     # MD5 / SHA
! U1 getvar "ip.snmpv3.admin.priv_protocol"     # AES / DES
! U1 getvar "ip.snmpv3.monitor.name"
! U1 getvar "ip.snmpv3.monitor.auth_protocol"
! U1 getvar "ip.snmpv3.monitor.priv_protocol"
```

**SNMPv3 Protected Mode yanıt kodları (seçilmiş):**

| Kod | Anlam |
|---|---|
| 107 | Protected Mode password must be set |
| 306 | setup-snmpv3-user object missing elements |
| 307 / 308 | Authentication password too short / too long |
| 309 / 310 | Privacy password too short / too long |
| 311 / 312 | Authentication / Privacy protocol invalid |
| 319 / 320 | User already exists / User does not exist |
| 321 | User table full |
| 506 | (configure-one) No SNMPv3 user configured |

(kaynak: PrintSecure Guide, "SNMPv3 Response Codes", Sayfa 67-68).

### 8. Trap / Alarm Gönderimi ve Bir Trap Alıcısına Yönlendirme

Zebra ZebraNet Alert System, olayları (paper out, head open vb.) SNMP trap olarak bir yönetim istasyonuna gönderebilir. Yapılandırma; ZPL `^SX` komutu veya `alerts.add` SGD komutu ile yapılır. Trap community name `ip.snmp.trap_community_name` ile belirlenir (varsayılan `public`, maks. 20 karakter).

**`alerts.add` sözdizimi (kaynak: ZPL/SGD Programming Guide, `alerts.add`; https://docs.zebra.com/content/tcm/us/en/printers/software/zpl-pg/sgd-command-reference/alerts-add.html):**

```
! U1 setvar "alerts.add" "[condition],[destination],[set],[clear],[destination_address],[port],[quelling],[SGD_name]"
```

- `condition`: `alerts.conditions` listesinden (örn. PAPER OUT, RIBBON OUT, HEAD OPEN, HEAD TOO HOT, COLD START, ALL MESSAGES ...).
- `destination`: `alerts.destinations` listesinden — SNMP dahil: `SERIAL, PARALLEL, E-MAIL, TCP, UDP, SNMP, USB, HTTP-POST, BLUETOOTH, SDK, MQTT`.
- `set` = olay oluştuğunda gönder (Y), `clear` = olay temizlendiğinde gönder (Y).
- `destination_address`: SNMP dahil (maks. 255 karakter) — trap alıcısının IP adresi. `255.255.255.255` yayın (broadcast) anlamına gelir.
- `port`: SNMP trap için tipik değer `162`.

**Örnek — tüm mesajları belirli bir trap alıcısına SNMP ile gönderme:**

```
! U1 setvar "alerts.add" "ALL MESSAGES,SNMP,Y,Y,10.0.0.50,162,N,"
```

Varsayılan bir alert tanımı şu biçimdedir (kaynak: `alerts.configured`):

```
"COLD START,SNMP,Y,N,255.255.255.255,162,N"
```

Yapılandırılmış alertleri toplu görüntüleme/ayarlama:

```
! U1 getvar "alerts.configured"
! U1 setvar "alerts.configured" "<'|' ile ayrılmış alert listesi>"   # eskileri temizler
```

Not: SNMP hedefli alertler yalnızca SNMP servisi (`ip.snmp.enable` = `on`) açıkken çalışır (kaynak: PrintSecure Guide, "SNMP SERVICE"). Broadcast (255.255.255.255) trapleri istenmiyorsa nokta hedef IP kullanılmalıdır.

### 9. Zebra MIB Dosyasının İndirilmesi

- **Link-OS yazıcılar:** MIB dosyası, ilgili yazıcı modelinin destek sayfasındaki firmware/downloads bölümünden indirilir (örn. ilgili model support sayfası) (kaynak: https://developer.zebra.com/thread/30887 — Zebra Developer Portal yönlendirmesi).
- **Non-Link-OS / eski yazıcılar:** MIB, ZebraNet 10/100 Print Server destek sayfasından indirilir.
- **Yazıcıdan doğrudan üretme:** Zebra Setup Utilities kullanılarak tam ve modele özgü MIB, yazıcının kendisinden alınabilir; bu, harici yayınlanan sürümlere göre en güncel yöntemdir (kaynak: Zebra Support Community — "Creating an SNMP MIB File on a QLn Printer using Zebra Setup Utilities").

En doğru OID listesi için MIB'in yazıcının kendisinden alınması önerilir; çünkü desteklenen nesneler firmware/modele göre değişir.

### 10. Hızlı Referans — Örnek snmpwalk/snmpget Sorguları

```
# Keşif
snmpget  -v2c -c public <ip> 1.3.6.1.2.1.1.1.0     # sysDescr
snmpget  -v2c -c public <ip> 1.3.6.1.2.1.1.2.0     # sysObjectID -> 1.3.6.1.4.1.10642...

# Durum
snmpget  -v2c -c public <ip> 1.3.6.1.2.1.25.3.5.1.1.1   # hrPrinterStatus
snmpget  -v2c -c public <ip> 1.3.6.1.2.1.25.3.5.1.2.1   # hrPrinterDetectedErrorState

# Zebra private (envanter - modele göre değişebilir)
snmpget  -v2c -c public <ip> 1.3.6.1.4.1.10642.1.4.0    # serial number

# SNMPv3 (yapılandırıldıktan sonra)
snmpget  -v3 -l authPriv -u <YourSNMPv3AdminName> -a SHA -A <auth-pass> -x AES -X <priv-pass> <ip> 1.3.6.1.2.1.1.1.0
```


---

## Kaynaklar

- [Link-OS PrintSecure Printer Administration Guide P1099957-12EN (SNMP Service, SNMPv3, Protected Mode, Secure by Default)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf)
- [ZPL II, ZBI 2, Set-Get-Do, Mirror, WML Programming Guide P1134473-10EN (ip.snmp.*, ip.snmpv3.*, alerts.add, alerts.configured)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf)
- [Zebra White Paper: Introduction to SNMPv3 (Configuring and Enabling SNMPv3)](https://www.zebra.com/content/dam/zebra_dam/en/white-paper/printers-white-paper-snmpv3-en-us.pdf)
- [Zebra TechDocs — SnmpPrinter Class (Link-OS SDK, GetOidValue/SetOidValue, CommunityNameGet/Set)](https://techdocs.zebra.com/link-os/2-14/pc_net/content/html/4d81b8b7-cdb0-67dc-4c1e-701d26496a5b)
- [Zebra docs — ip.snmp.set_community_name (SGD Network Commands)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-ip-snmp-set-community-name.html)
- [Zebra docs — alerts.add (SGD Command Reference)](https://docs.zebra.com/content/tcm/us/en/printers/software/zpl-pg/sgd-command-reference/alerts-add.html)
- [Zebra Support — Zebra Label Printers: Enabling SNMPv3 (KB 000031511)](https://support.zebra.com/article/000031511)
- [RFC 2790 — Host Resources MIB (hrDeviceStatus, hrPrinterStatus, hrPrinterDetectedErrorState)](https://www.rfc-editor.org/rfc/rfc2790.txt)
- [RFC 3805 — Printer MIB v2 (prtGeneralTable, prtAlertTable, prtMarkerSuppliesTable)](https://www.rfc-editor.org/rfc/rfc3805.html)
- [OID Repository — 1.3.6.1.4.1.10642 (Zebra Technologies enterprise assignment)](https://oid-base.com/get/1.3.6.1.4.1.10642)
- [ServiceNow Community — Setting Up SNMP Discovery for Zebra Printers (10642.1.x envanter OID'leri, ikincil dogrulama)](https://www.servicenow.com/community/itom-articles/how-to-successfully-set-up-snmp-discovery-for-zebra-printers-to/ta-p/3050532)


> **Güven düzeyi:** Orta · **Kaynak sayısı:** 11
>
> **Doğrulanamayan / eksik noktalar:**
>  - 10642.1.x altindaki envanter OID'lerinin (model .1.1.0, firmware .1.2.0, serial .1.4.0) birebir eslesmesi resmi bir Zebra OID tablosundan tam olarak teyit edilemedi; degerler model/firmware'e gore degisir. Bunlar ServiceNow topluluk makalesi ve OID kayit tablolarindan alindi. Kesin liste icin yazicidan uretilen MIB kullanilmali.
>  - sysObjectID = 1.3.6.1.4.1.10642.1.1 (veya .1.1.0) resmi Zebra dokumaninda birebir 'sysObjectID budur' seklinde bulunamadi; ZebraNet PrintServer dugumu ile tutarli ancak model bazinda farkli olabilir.
>  - HP-JetDirect uyumlu agacin (1.3.6.1.4.1.11) guncel Link-OS yazicilardaki kullanimi/emulasyonu resmi Zebra kaynagindan bu arastirmada dogrulanamadi.
>  - SNMP SET/GET veya SNMPv3 ile bir ZPL/SGD komut betiginin dogrudan 'gonderilmesi' (calistirilmasi) icin ayrilmis tek bir standart 'command execution' OID'i resmi belgeden teyit edilemedi; SDK SnmpPrinter yalnizca ayar OID'lerini GetOidValue/SetOidValue ile okur/yazar.
>  - MIB dosyasinin tam ve guncel resmi indirme URL'si (model destek sayfasi) developer.zebra.com sayfasi 403/redirect verdigi icin birebir link olarak alinamadi; yonerge search snippet'lerinden ozetlendi.
>  - ip.snmp.trap_community_name icin PDF'deki setvar orneginde bir yazim hatasi var ('ip.snmp.get_community_name' yazilmis); dogru komut ip.snmp.trap_community_name'dir (metinde duzeltildi).
>  - prtAlertTable icindeki prtAlertSeverityLevel/prtAlertCode kolon indekslerinin tam sayisal OID sonlari (or. 43.18.1.1.2, .1.6) RFC 3805'ten birebir kolon-kolon dogrulanmadi.
>  - SNMPv3 auth/priv passphrase uzunluk sinirlarinin (min/max karakter) kesin sayilari yanit kodlarindan (307-310) cikarilabiliyor ama birebir rakam olarak belgede bulunamadi.
