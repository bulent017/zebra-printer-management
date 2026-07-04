[← Dökümantasyon indeksi](index.md)

## Ağdaki Zebra Yazıcılarının Keşfi (Network Discovery)

Bir yönetim/envanter uygulaması için ağdaki Zebra yazıcılarını otomatik bulmak birden çok tamamlayıcı yönteme dayanır: standart SNMP taraması, Zebra'nın kendi UDP keşif protokolü, Link-OS SDK keşif API'leri, mDNS/Bonjour ve LLDP gibi ağ standartları, ham TCP 9100 taraması ve son olarak yazıcının kendini buluta bildirdiği Weblink/Cloud Connect ("ters keşif"). Aşağıda her yöntem, resmi Zebra kaynağı ve pratik uygulanabilirlik notuyla birlikte belgelenmiştir.

---

### 1. SNMP Taraması ile Keşif (sysObjectID / sysDescr)

Bir alt ağ üzerinde SNMP `GET` sorgularıyla cihazları tarayıp önce üreticiyi, sonra model/seri bilgisini çıkarmak en taşınabilir yöntemdir. Zebra, IANA'da kayıtlı **private enterprise number 10642** (`Zebra Technologies Corporation`) ile tanımlanır; yani OID kökü `1.3.6.1.4.1.10642` (Link-OS / modern Zebra cihazları için).

Daha eski ZebraNet print server tabanlı cihazlar ise SNMP'de `1.3.6.1.4.1.683` kökü altında cevap verir. **Ancak bu ark Zebra'ya ait değildir:** IANA private enterprise number 683, **Extended Systems, Inc.** kuruluşuna kayıtlıdır. Eski ZebraNet print server firmware'i Extended Systems'ten OEM olarak alındığı için bu cihazlar SNMP'de 683 altında raporlar. Dolayısıyla `1.3.6.1.4.1.683`, eski ZebraNet cihazlarını keşfetmek için pratikte kullanılabilir olsa da, "Zebra'nın IANA private enterprise OID'i" değildir; Zebra'nın kendi arkı yalnızca `1.3.6.1.4.1.10642`'dir (kaynaklar: IANA enterprise-numbers registry — https://www.iana.org/assignments/enterprise-numbers/ ; https://oidref.com/1.3.6.1.4.1.683 ; https://oid-base.com/get/1.3.6.1.4.1.10642).

**Tespit adımı (üretici):** Standart MIB-II OID'leri sorgulanır:

| Amaç | OID | Örnek Dönen Değer |
|------|-----|-------------------|
| `sysDescr` (sistem açıklaması) | `1.3.6.1.2.1.1.1.0` | `Zebra Technologies ZD421-203dpi / internal wired` |
| `sysObjectID` (cihaz tipi) | `1.3.6.1.2.1.1.2.0` | `1.3.6.1.4.1.10642.1.1` (Link-OS yazıcı) |

`sysObjectID` değerinin `1.3.6.1.4.1.10642.*` (Link-OS) ile başlaması, cihazın Zebra olduğunun kesin işaretidir. `1.3.6.1.4.1.683.*` (Extended Systems arkı) ile başlaması ise pratikte eski ZebraNet print server tabanlı Zebra cihazlarına işaret eder — ancak bu arkın Zebra'ya değil Extended Systems, Inc.'e ait olduğu unutulmamalıdır. `sysDescr` ise "ZTC ..." / "Zebra Technologies ..." metniyle üreticiyi ve model adını serbest metin olarak verir (kaynak: https://www.servicenow.com/community/itom-articles/how-to-successfully-set-up-snmp-discovery-for-zebra-printers-to/ta-p/3050532).

**Model / seri / envanter çıkarımı (Zebra enterprise OID'leri):**

| Bilgi | OID | Not |
|-------|-----|-----|
| Model adı | `1.3.6.1.4.1.10642.1.1.0` | Ör. `ZTC ZD420-300DPI ZPL`, `ZTC GK420d` |
| Sistem açıklaması | `1.3.6.1.4.1.10642.1.3.0` | Üretici detayları |
| Cihaz/friendly adı | `1.3.6.1.4.1.10642.1.4.0` | Ör. `ZBR4652561` |
| Seri numarası (yeni Link-OS, ör. ZD420) | `1.3.6.1.4.1.10642.1.9.0` | **Modele göre değişir** |
| Seri numarası (eski, ör. ZM400) | `1.3.6.1.4.1.10642.200.19.28.0` | **Modele göre değişir** |
| Basılan uzunluk (cm) | `1.3.6.1.4.1.10642.200.17.4.0` | Zebra'da "sayfa sayısı" yerine kullanılır |

(kaynak: https://gist.github.com/fproperzi/5269baf2e493046b05ff341029e8e5f5)

ZEBRA-QL-MIB içinde ayrıca şu tanımlı OID'ler bulunur: model adı `1.3.6.1.4.1.10642.200.28.5.1` (`zql_avalanche_model_name`), seri `1.3.6.1.4.1.10642.200.25.1.6` (`zql_device_serial_string`), benzersiz kimlik `1.3.6.1.4.1.10642.200.25.1.8` (`zql_device_device_unique_id`), friendly ad `1.3.6.1.4.1.10642.200.19.5` (`zql_device_friendly_name`) (kaynak: https://mibbrowser.online/mibdb_search.php?mib=ZEBRA-QL-MIB).

**Portlar:** SNMP sorgu = **UDP 161**, SNMP trap = **UDP 162**. Varsayılan community string genelde `public` (get). Zebra hem SNMPv1/v2c hem SNMPv3 destekler.

**Örnek komutlar (net-snmp):**

```bash
# Üretici tespiti
snmpget -v2c -c public <IP> 1.3.6.1.2.1.1.2.0    # sysObjectID -> .10642.1.1 ise Zebra
snmpget -v2c -c public <IP> 1.3.6.1.2.1.1.1.0    # sysDescr

# Model ve seri
snmpget -v2c -c public <IP> 1.3.6.1.4.1.10642.1.1.0   # model
snmpget -v2c -c public <IP> 1.3.6.1.4.1.10642.1.9.0   # seri (modele göre .200.19.28.0 dene)

# Bilinmeyen modelde doğru OID'i bulmak için tüm Zebra alt ağacını walk et
snmpwalk -v2c -c public <IP> 1.3.6.1.4.1.10642
```

**Link-OS SDK karşılığı:** SDK'daki `SnmpPrinter` sınıfı yalnızca SNMP işlemleri yapan bir yazıcı örneğini temsil eder; **ham port bağlantısı açmaz**. `GetOidValue()` / `SetOidValue()` metotlarıyla OID okur/yazar; kurucuya IP adresi ve isteğe bağlı get/set community adları verilir (kaynak: https://techdocs.zebra.com/link-os/2-14/pc_net/content/html/4d81b8b7-cdb0-67dc-4c1e-701d26496a5b).

**Pratik not:** SNMP, alt ağlar arasında (L3) yönlendirilebildiği için en ölçeklenebilir yöntemdir; ancak seri numarası OID'i modelden modele değiştiğinden, bilinmeyen cihazlarda önce `snmpwalk` ile doğru OID'i tespit edin. SNMP yazıcıda kapalıysa veya PrintSecure/güvenlik duvarı UDP 161'i engelliyorsa keşif başarısız olur.

---

### 2. Zebra Yerel Keşif Protokolü — UDP Broadcast/Multicast (Port 4201)

Zebra yazıcılar, ağ yönetim araçlarının (ZSU, ZebraNet Bridge, Printer Profile Manager) kullandığı kendi keşif protokolünü **UDP port 4201** üzerinden çalıştırır. İstemci, alt ağa broadcast (veya hedefe unicast) bir keşif paketi gönderir; Zebra yazıcılar unicast bir cevap paketiyle kimliklerini bildirir.

**Link-OS SDK keşif metotları** (`com.zebra.sdk.printer.discovery.NetworkDiscoverer` — statik yardımcı sınıf) bu protokolü kullanır (kaynak: https://techdocs.zebra.com/link-os/2-14/pc_net/content/html/f0bd72a6-c982-2f1f-f4d3-d54caefae70c.htm):

| Metot | Yaptığı iş | Kullanım senaryosu |
|-------|-----------|--------------------|
| `Multicast(...)` | Multicast keşif paketi gönderir; `hops` parametresi TTL/atlama sayısını belirler | Aynı ağ segmentinde hızlı keşif; Android'de multicast lock gerekir |
| `LocalBroadcast(...)` | Yerel ağ segmentine broadcast paketi gönderir | Yerel alt ağ |
| `DirectedBroadcast(ipAddress,...)` | Belirtilen alt ağa yönlendirilmiş broadcast gönderir | Uzak/başka alt ağ (router'ın directed broadcast'e izin vermesi gerekir) |
| `SubnetSearch(subnetRange,...)` | Verilen IP aralığındaki adreslere tek tek keşif paketi gönderir | Broadcast engelliyse alt ağ tarama |
| `FindPrinters(...)` | Yukarıdaki yöntemleri birleştirerek arar (kolaylık metodu; DNS adı/IP listesi ve timeout alan overload'ları var) | Genel amaçlı |

`Multicast` metodu her bulunan yazıcı için `FoundPrinter`, bittiğinde `DiscoveryFinished`, hata olduğunda `DiscoveryError` çağırır; bir yazıcı birden çok kez cevap verse de handler yalnızca ilkinde tetiklenir (kaynak: https://techdocs.zebra.com/link-os/2-14/pc_net/content/html/aa13aac1-fed2-601b-10b9-3b201332d91e.htm).

**Protokol detayı (port 4201):** İstemci UDP 4201'e keşif paketi (`0x2e2c3a010000`) gönderir; güvenilirlik için 3'er paketten 3 tur (toplam 9 paket) atar. Yazıcılar `0x3a2c2e` ile başlayan unicast cevap döner; cevabın içinde Product Number, Device Name (ör. `ZebraNet Wired PS`), Date Code, Firmware Version, Serial Number, IP/Netmask/Gateway ve hostname (ör. `ZBR4262077`) bulunur (kaynak — resmi olmayan, tersine mühendislik: https://jfr.im/blog/2024/09/zebra-network-discovery-protocol/). Paket biçiminin bayt düzeyi ayrıntıları Zebra tarafından resmî olarak yayımlanmamıştır; UDP 4201'in keşif portu olduğu ise araç/güvenlik duvarı dokümantasyonlarınca teyit edilmektedir.

**Pratik not:** Bu yöntem, SNMP kapalı olsa bile çalışabilir ve modeli/seriyi tek pakette getirir. En büyük kısıtı **broadcast/multicast paketlerinin router'lar tarafından alt ağlar arası iletilmemesidir**; farklı VLAN/alt ağdaki yazıcılar için `DirectedBroadcast` (router desteği gerekir) veya `SubnetSearch` (aralık taraması) kullanılmalıdır. iOS 14.5+ üzerinde multicast keşif için "multicast networking entitlement" gerekir (kaynak: https://developer.zebra.com/blog/link-os-sdk-ios-printer-network-discovery-api-impacted-ios-145-and-higher).

---

### 3. ZSU / ZebraNet Bridge / PPME Keşfi Nasıl Çalışır

Zebra'nın masaüstü ve kurumsal araçları keşfi **SNMP + UDP 4201 kombinasyonu** ile yapar:

- **Zebra Setup Utilities (ZSU)** — sertifikalı sürücüler, ağ keşfi, firmware güncelleme ve bağlantı sihirbazlarını (Connectivity Wizard) paketler. Ağ yazıcısı eklerken Advanced TCP/IP Port Configuration üzerinden IP girilir; Bluetooth cihazlar BLE ile keşfedilir. ZSU artık **Nucleus Connector** adıyla da sunulmaktadır (kaynak: https://www.zebra.com/us/en/software/printer-software/zebra-setup-utility.html).
- **ZebraNet Bridge** — ağdaki yazıcıların TCP/IP ayarlarını keşfeder ve yapılandırır (kaynak: https://support.zebra.com/article/000031643 üzerinden erişilen resmi destek makaleleri).
- **Printer Profile Manager Enterprise (PPME)** — yalnızca ping kullanmaz; keşif için SNMP sorgusu ve UDP 4201 aktif keşif yayınlarını birlikte kullanır; sunucu keşif paketi gönderir, Link-OS yazıcılar bilgileriyle cevap verir.

**Keşif/yönetim için açılması gereken portlar:**

| Port | Protokol | Amaç |
|------|----------|------|
| 4201 | UDP | Zebra keşif trafiği (sunucudan yazıcıya) |
| 161 | UDP | SNMP sorgu (bilgi/durum okuma) |
| 9100 / 9200 / 6101 / 9101 | TCP | Baskı ve yapılandırma kanalları (modele göre) |
| 443 / 8443 | TCP | Güvenli (HTTPS) yazıcı-sunucu iletişimi |

Windows Firewall, ağ güvenlik duvarı veya PrintSecure kuralları SNMP'yi ya da bu portları engelliyorsa, ping başarılı olsa bile PPME keşfi "no printers" döner (kaynak: https://whizz-tech.com/support/printers/zebra-printer-profile-manager-not-seeing-printer/).

**Pratik not:** Kurumsal ortamlarda perimeter güvenlik duvarında UDP 4201 ve UDP 161'in sunucu ile yazıcı segmentleri arasında çift yönlü açık olması, keşfin çalışması için en kritik gereksinimdir.

---

### 4. mDNS/Bonjour ve LLDP

**mDNS / Bonjour:** Yerelde sıfır-yapılandırmalı keşif için mDNS kullanılır; **UDP port 5353**, IPv4 multicast adresi **224.0.0.251**, IPv6 **ff02::fb**. Ağ yazıcıları tipik olarak `_pdl-datastream._tcp` (AppSocket/JetDirect, port 9100) ve `_ipp._tcp` servis tiplerini yayınlar; istemci PTR kaydını sorgulayarak yazıcıları listeler (kaynak: https://developer.apple.com/bonjour/printing-specification/). Link-OS SDK'nın "Network Discovery API"si yerel ağa multicast UDP mesajı gönderir (kaynak: https://developer.zebra.com/blog/link-os-sdk-ios-printer-network-discovery-api-impacted-ios-145-and-higher).

> Not: Link-OS SDK'nın `NetworkDiscoverer.Multicast` metodu Zebra'ya özgü bir multicast keşiftir; standart mDNS/Bonjour (5353) ile Zebra Link-OS yazıcılarının hangi servis tiplerini (`_pdl-datastream._tcp`, `_ipp._tcp` vb.) yayınladığı resmî Zebra dokümanından **birebir teyit edilememiştir** (bkz. gaps). AirPrint/IPP destekleyen modellerde mDNS keşfi çalışabilir.

**Pratik not:** mDNS **link-local**'dir; router'lar 5353 multicast'ini alt ağlar arası iletmez. Farklı VLAN'lardaki yazıcıları bulmak için mDNS reflector/gateway (ör. Avahi reflector, Bonjour Gateway) gerekir.

**LLDP:** Link Layer Discovery Protocol, cihazların bağlı oldukları switch portunda kimlik/kapasitelerini yayınladığı L2 protokolüdür; destekleyen cihazlar switch üzerinden (LLDP-MED / switch neighbor tablosu) envantere alınabilir. Ancak Zebra Link-OS yazıcılarının LLDP'yi resmen desteklediğine dair birincil Zebra dokümantasyonu bulunamamıştır (bkz. gaps); bu nedenle LLDP, Zebra keşfi için birincil değil, tamamlayıcı/koşullu bir yöntem olarak değerlendirilmelidir.

---

### 5. Ham TCP 9100 Portu Taraması

En basit erişilebilirlik testi, yazıcının **ham baskı portu TCP 9100** (raw / AppSocket / JetDirect) üzerinde dinleyip dinlemediğini kontrol etmektir. Zebra dokümantasyonu bunu doğrular: Weblink "Raw" kanalı tipik olarak **port 9100'de** dinleyen TCP raw portuna, "Configuration" kanalı ise **port 9200'e** karşılık gelir (kaynak: https://techdocs.zebra.com/link-os/2-13/webservices/content/Weblink%20WebSocket%20Endpoint%20Configuration.pdf).

| Port | Protokol | Amaç |
|------|----------|------|
| 9100 | TCP | Ham baskı (raw / AppSocket) — ana veri kanalı |
| 9200 | TCP | Durum (status) / yapılandırma kanalı |
| 6101 | TCP | Zebra **mobil** yazıcılarda varsayılan ham port |
| 515 | TCP | LPR/LPD baskı (Line Printer Daemon) — Link-OS'ta desteklenir |
| 631 | TCP | IPP (destekleyen modellerde) |

9100 açıksa, port üzerinden ZPL host-status komutu `~HS` gönderilerek yazıcı durumu (mürekkep/kağıt/tampon/hata bayrakları) okunabilir; bu hem Zebra olduğunu doğrular hem de canlılık bilgisini verir. `! U1 getvar "device.friendly_name"` gibi SGD komutları da aynı ham kanaldan çalışır.

**Pratik not:** 9100 taraması, üreticiden bağımsız çalışır ve alt ağlar arası yönlendirilebilir; ancak tek başına 9100 açık olması cihazın Zebra olduğunu **kanıtlamaz** (birçok üretici 9100 kullanır). Kesin tespit için 9100 taramasını SNMP `sysObjectID` doğrulaması veya `~HS`/SGD cevabıyla birlikte kullanın. Mobil yazıcılarda portun 6101 olabileceğini unutmayın.

---

### 6. Weblink / Cloud Connect ile Ters Keşif (Yazıcı Kendini Buluta Bildirir)

Klasik keşif yöntemleri ağ tarafından **yazıcıya doğru** çalışır. Weblink (Cloud Connect) bunu tersine çevirir: **yazıcı, dışa doğru (outbound)** güvenli bir bağlantı başlatarak sunucuya/buluta kendini bildirir; böylece yazıcıya gelen (inbound) port açmaya gerek kalmaz — NAT/güvenlik duvarı arkasındaki yazıcılar için idealdir (kaynak: https://www.zebra.com/us/en/software/printer-software/cloud-connect.html).

**Protokol:** Bağlantı, **RFC 6455 uyumlu WebSocket** üzerinden ve **yalnızca HTTPS/TLS** ile kurulur (yazıcı yalnızca binary frame kabul eder; text frame gelirse 1003 koduyla kapatır). Sunucunun TLS v1.x ve `TLS_RSA_WITH_AES_128_CBC_SHA` veya `TLS_RSA_WITH_AES_256_CBC_SHA` cipher'larından birini desteklemesi ve Zebra Certificate Authority tarafından imzalı sertifika kullanması gerekir. Örnek el sıkışmada `Sec-WebSocket-Protocol: v1.weblink.zebra.com` ve `Host: your-host:8443` görülür; varsayılan güvenli port **443**'tür (kaynak: https://techdocs.zebra.com/link-os/2-13/webservices/content/Weblink%20WebSocket%20Endpoint%20Configuration.pdf).

**Ters keşfin özü — "Zebra Discovery Packet":** Main kanal bağlandığı anda yazıcı, sunucuya JSON içinde bir **Zebra Discovery Packet** gönderir; bu paket yazıcının yapılandırmasını, OS sürümünü ve güncel durum bilgisini taşır:

```json
{
  "discovery_b64" : "OiwuBAIBAAFaQlIAAFgAAAA ..."
}
```

Sonrasında Main kanal üzerinden Raw kanal (`v1.raw.zebra.com`, TCP 9100 karşılığı) veya Configuration kanal (`v1.config.zebra.com`, TCP 9200 karşılığı) açılabilir. Yazıcı ~60 saniyede bir **PING** gönderir; sunucu **PONG** dönmezse üç denemeden sonra yazıcı bağlantıyı kapatıp yeniden bağlanır. Alertler `unique_id` (yazıcı seri no) ile gelir (kaynak: aynı Application Note).

**Yapılandırma (SGD):** Cloud Connect, `weblink.cloud_connect.enable` SGD komutuyla etkinleştirilir (kaynak: https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-weblink-cloud-connect-enable.html). Endpoint, `weblink.ip.conn1.location` ayarına WebSocket URL'i yazılarak belirtilir; DNS adının sunucu SSL sertifikasındaki Common Name ile eşleşmesi zorunludur. Zebra'nın kendi bulut endpoint'i **savanna-device.zpc.zebra.com** biçimindedir (ör. `https://savanna-device.zpc.zebra.com/weblink/connect?r=<enrollment_code>`).

```text
! U1 setvar "weblink.ip.conn1.location" "https://<sunucu-DNS>:443/<endpoint>"
! U1 setvar "weblink.cloud_connect.enable" "on"
```

**Pratik not:** Weblink, keşfi "envanter tarama" modelinden "cihazın kendini kaydettirmesi" modeline dönüştürür; VisibilityIQ / PPME / Savanna gibi bulut yönetim platformlarının temelidir. Yazıcının önceden bir endpoint'e yönlendirilmiş olması (provisioning) gerekir; keşif, ağ taramasıyla değil enrollment ile başlar. Yalnızca giden 443 açık olması yeterlidir.

---

### Özet: Keşif Portları Tablosu

| Port | Proto | Yöntem | Yön |
|------|-------|--------|-----|
| 161 | UDP | SNMP sorgu (üretici/model/seri) | Araç → Yazıcı |
| 162 | UDP | SNMP trap | Yazıcı → Araç |
| 4201 | UDP | Zebra yerel keşif (broadcast/multicast/unicast) | Araç ↔ Yazıcı |
| 5353 | UDP | mDNS/Bonjour (224.0.0.251) | Multicast (link-local) |
| 9100 | TCP | Ham baskı / erişilebilirlik + `~HS`, SGD | Araç → Yazıcı |
| 9200 | TCP | Durum/yapılandırma kanalı | Araç → Yazıcı |
| 6101 | TCP | Mobil yazıcı varsayılan ham port | Araç → Yazıcı |
| 515 | TCP | LPR/LPD | Araç → Yazıcı |
| 443 / 8443 | TCP | Weblink/Cloud Connect (WebSocket over TLS) | **Yazıcı → Bulut/Sunucu (outbound)** |

---

## Kaynaklar

- [IANA Private Enterprise Numbers registry (PEN 683 = Extended Systems, Inc.; PEN 10642 = Zebra Technologies)](https://www.iana.org/assignments/enterprise-numbers/)
- [OIDref — 1.3.6.1.4.1.683 (Extended Systems, Inc. enterprise arc)](https://oidref.com/1.3.6.1.4.1.683)
- [OID-base — 1.3.6.1.4.1.10642 (Zebra Technologies)](https://oid-base.com/get/1.3.6.1.4.1.10642)
- [ServiceNow — How to set up SNMP discovery for Zebra printers](https://www.servicenow.com/community/itom-articles/how-to-successfully-set-up-snmp-discovery-for-zebra-printers-to/ta-p/3050532)
- [Zebra SNMP OID list (fproperzi gist)](https://gist.github.com/fproperzi/5269baf2e493046b05ff341029e8e5f5)
- [MIB Browser Online — ZEBRA-QL-MIB](https://mibbrowser.online/mibdb_search.php?mib=ZEBRA-QL-MIB)
- [Zebra Link-OS Multiplatform SDK — SnmpPrinter class](https://techdocs.zebra.com/link-os/2-14/pc_net/content/html/4d81b8b7-cdb0-67dc-4c1e-701d26496a5b)
- [Zebra Link-OS SDK — NetworkDiscoverer class](https://techdocs.zebra.com/link-os/2-14/pc_net/content/html/f0bd72a6-c982-2f1f-f4d3-d54caefae70c.htm)
- [Zebra Link-OS SDK — NetworkDiscoverer.Multicast method](https://techdocs.zebra.com/link-os/2-14/pc_net/content/html/aa13aac1-fed2-601b-10b9-3b201332d91e.htm)
- [Zebra Network Discovery Protocol (unofficial reverse engineering, jfr.im)](https://jfr.im/blog/2024/09/zebra-network-discovery-protocol/)
- [Zebra Developer Blog — Link-OS SDK iOS Network Discovery API impacted by iOS 14.5+](https://developer.zebra.com/blog/link-os-sdk-ios-printer-network-discovery-api-impacted-ios-145-and-higher)
- [Zebra Setup Utilities (ZSU / Nucleus Connector)](https://www.zebra.com/us/en/software/printer-software/zebra-setup-utility.html)
- [Zebra Support — ZebraNet Bridge / discovery support articles](https://support.zebra.com/article/000031643)
- [Whizz-Tech — Zebra Printer Profile Manager not seeing printer (ports/firewall)](https://whizz-tech.com/support/printers/zebra-printer-profile-manager-not-seeing-printer/)
- [Apple Bonjour Printing Specification (_pdl-datastream._tcp, _ipp._tcp, mDNS 5353)](https://developer.apple.com/bonjour/printing-specification/)
- [Zebra Weblink WebSocket Endpoint Configuration (Application Note PDF)](https://techdocs.zebra.com/link-os/2-13/webservices/content/Weblink%20WebSocket%20Endpoint%20Configuration.pdf)
- [Zebra Cloud Connect](https://www.zebra.com/us/en/software/printer-software/cloud-connect.html)
- [Zebra SGD — weblink.cloud_connect.enable](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-weblink-cloud-connect-enable.html)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 18
>
> **Doğrulanamayan / eksik noktalar:**
>  - Zebra Link-OS yazıcılarının standart mDNS/Bonjour (UDP 5353) üzerinden hangi servis tiplerini (_pdl-datastream._tcp, _ipp._tcp vb.) yayınladığı resmî bir Zebra dokümanından birebir teyit edilememiştir; NetworkDiscoverer.Multicast Zebra'ya özgü bir multicast keşiftir, standart mDNS değildir.
>  - Zebra Link-OS yazıcılarının LLDP'yi (Link Layer Discovery Protocol) resmen desteklediğine dair birincil Zebra dokümantasyonu bulunamamıştır; LLDP tamamlayıcı/koşullu bir yöntem olarak kalır.
>  - UDP 4201 keşif protokolünün bayt düzeyi paket biçimi Zebra tarafından resmî olarak yayımlanmamıştır; paket detayları (0x2e2c3a010000 istek / 0x3a2c2e cevap, 3x3 paket) yalnızca resmi olmayan tersine mühendislik kaynağına dayanır.
>  - Eski ZebraNet print server firmware'inin Extended Systems'ten OEM alındığı ve bu nedenle 683 arkı altında raporladığı ilişkisi güçlü şekilde gözlemlenmekle birlikte, bu OEM ilişkisini açıkça belgeleyen tek bir birincil Zebra/Extended Systems kaynağı ayrıca teyit edilmelidir.
