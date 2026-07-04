[← Dökümantasyon indeksi](index.md)

## Bulut Yönetimi: Weblink, Cloud Connect ve PPME

Zebra Link-OS yazıcıları, geleneksel "sunucudan yazıcıya GELEN (inbound) bağlantı" modelinin tersine, **yazıcının kendisinin bir sunucuya GİDEN (outbound) şifreli bir bağlantı açması** prensibine dayanan bir bulut/uzak yönetim mimarisi kullanır. Bu mimarinin çekirdeği **Weblink** teknolojisidir; pazarlama adıyla **Cloud Connect** olarak da anılır ve **Printer Profile Manager Enterprise (PPME)**, VisibilityIQ, SendFileToPrinter gibi Zebra çözümlerinin altyapısını oluşturur. Bu bölüm; Weblink'in çalışma şeklini, `weblink.*` SGD değişkenlerini, sertifika/endpoint yapılandırmasını, PPME mimarisini, Savanna/DNA ve MDM entegrasyonunu ve bulut/on-prem karşılaştırmasını belgeler.

---

### 1. Weblink / Cloud Connect Nedir ve NAT/Firewall'u Nasıl Aşar

Cloud Connect (Weblink), Link-OS yazıcı firmware'ine gömülü bir özelliktir ve yazıcı ile on-premise veya bulut tabanlı uygulamalar arasında **doğrudan, şifreli, çift yönlü (bi-directional)** iletişim sağlar (kaynak: https://www.zebra.com/ap/en/software/printer-software/cloud-connect.html).

Temel çalışma mantığı:

- Bağlantıyı **her zaman yazıcı başlatır** (outbound). Yazıcı, yapılandırılan URL'ye doğru **HTTPS** üzerinden çıkış yapar ve bu bağlantıyı bir **WebSocket** tüneline yükseltir (upgrade).
- Bağlantı yazıcıdan dışarı doğru açıldığı için, kurumsal ağdaki **NAT ve firewall** yapılarının içeri doğru port açması (inbound port forwarding) gerekmez. Standart giden HTTPS trafiği (443) çoğu ağda zaten açık olduğundan protokoller "firewall-friendly" olarak tanımlanır (kaynak: https://www.zebra.com/ap/en/software/printer-software/cloud-connect.html).
- Cloud Connect **tüm Link-OS yazıcılarında** mevcuttur; yalnızca **Link-OS Basic** modelleri hariçtir (kaynak: https://www.zebra.com/ap/en/software/printer-software/cloud-connect.html).

WebSocket katmanı **RFC 6455** ile uyumludur, ancak önemli kısıtlar vardır (kaynak: https://techdocs.zebra.com/link-os/2-13/webservices/content/Weblink%20WebSocket%20Endpoint%20Configuration.pdf):

- Yazıcı **yalnızca Binary frame** kabul eder. Sunucu **text frame** gönderirse yazıcı bağlantıyı **close code `1003`** ile sonlandırır.
- WebSocket upgrade yanıtında HTTP başlığı `Content-Length: 0` olmalıdır.
- Yazıcı yaklaşık her **60 saniyede bir PING** gönderir; sunucu **PONG** ile cevap vermezse, **3 başarısız PING** sonrası yazıcı bağlantıyı kapatıp yeniden bağlanmayı dener.
- Normal kapanış için standart close code `1000` kullanılır.

Bağlantı kurulunca yazıcı sunucuya bir **Zebra Discovery Packet** (JSON içinde base64: `{"discovery_b64":"..."}`) göndererek konfigürasyon, OS sürümü ve durum bilgisini bildirir (kaynak: aynı PDF).

#### Weblink Kanalları (Channels)

Ana bağlantı (Main channel) üzerinden ek kanallar açılır. Bu kanallar, klasik TCP portlarının Weblink karşılığıdır (kaynak: https://techdocs.zebra.com/link-os/2-13/webservices/content/Weblink%20WebSocket%20Endpoint%20Configuration.pdf):

| Kanal | WebSocket subprotocol / açma komutu | İşlev | Klasik TCP karşılığı |
|---|---|---|---|
| Main (Weblink) | `Sec-WebSocket-Protocol: v1.weblink.zebra.com` | Discovery packet, unsolicited alert'ler, diğer kanalları açma | — |
| Raw | `{ "open" : "v1.raw.zebra.com" }` | ZPL, CPCL, SGD komutları (baskı) | TCP **9100** (Raw), USB/Serial/BT |
| Configuration | `{ "open" : "v1.config.zebra.com" }` | Yalnızca JSON formatlı SGD-benzeri ayar okuma/yazma | TCP **9200** (Config) |

Her yeni kanal isteği, yazıcının **tamamen yeni bir bağlantı** açmasına yol açar; Raw ve Config kanalları birleştirilemez, ayrı ayrı istenmelidir. Alert kaydı `configure_alert` JSON mesajı ile yapılır; bu payload, ZPL `^SX` komutu ve `alerts.add` SGD ile aynıdır (kaynak: aynı PDF).

---

### 2. `weblink.*` SGD Değişkenleri

Weblink yapılandırması Set-Get-Do (SGD) değişkenleri ile yapılır. Her Link-OS yazıcı **iki ayrı Weblink bağlantısını** (`conn1` ve `conn2`) aynı anda destekler; bu sayede yazıcı iki farklı web sunucusuna (örneğin biri PPME, diğeri özel bir uygulama) eşzamanlı bağlanabilir (kaynak: https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/weblink-ip-conn-1-2-location.html).

| SGD değişkeni | İşlev |
|---|---|
| `weblink.enable` | Weblink özelliğini genel olarak etkinleştirir (kaynak: https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-weblink-enable.html) |
| `weblink.ip.conn[1\|2].location` | Bağlantının hedef sunucu **URL**'sini atar. Değer: **HTTPS** URL, en fazla **2048 karakter**, `RFC2396` HTTP[S] URL kurallarına uymalı. **Değişiklik yalnızca yazıcı reset edildikten sonra** etkinleşir |
| `weblink.ip.conn[1\|2].proxy` | Ağda proxy varsa proxy URL'si; `RFC3986` kurallarına uyar (bkz. Bölüm 3) |
| `weblink.ip.conn[1\|2].authentication.add` | Bağlantı için kimlik doğrulama girdisi ekler (kaynak: https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/weblink-ip-conn-1-2-authentication-add.html) |
| `weblink.ip.conn[1\|2].authentication.entries` | Tanımlı kimlik doğrulama girdilerini listeler (kaynak: https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/weblink-ip-conn-1-2-authentication-entries.html) |
| `weblink.ip.conn[1\|2].maximum_simultaneous_connections` | Bu bağlantı üzerinden açılabilecek maksimum eşzamanlı kanal sayısı; sunucu daha fazla isterse yazıcı bu sınırı uygular (kaynak: https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/weblink-ip-conn-1-2-maximum_simultaneous_connections.html) |
| `weblink.ip.conn[1\|2].num_connections` | O an kurulu bağlantı sayısını izler (bağlantı kurulunca artar, kapanınca/timeout olunca azalır) (kaynak: https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-weblink-ip-conn-12-num-connections.html) |
| `weblink.ip.conn[1\|2].retry_interval` | Bağlantı koptuğunda yeniden deneme aralığı |
| `weblink.ip.conn1.test.test_on` | Bağlantı test/tanılama ayarı (kaynak: https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/weblink-ip-conn1-test-test_on.html) |
| `weblink.zebra_connector.enable` | Zebra Connector işlevini etkinleştirir (kaynak: https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-weblink-zebra-connector-enable.html) |
| `weblink.logging.max_entries` | Weblink log tampon boyutu (tanılama için) |

#### Örnek: Temel Weblink Yapılandırması

```
! U1 setvar "weblink.ip.conn1.location" "https://www.examplecorpinc.com/zebra/weblink/"
```

Yukarıdaki örnekte uzak servlet'in tam URL'si `https://www.examplecorpinc.com/zebra/weblink/` ise `location` bu şekilde ayarlanır; ayar reset sonrası devreye girer (kaynak: https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/weblink-ip-conn-1-2-location.html).

```
! U1 getvar "weblink.ip.conn1.location"
! U1 getvar "weblink.ip.conn1.num_connections"
```

---

### 3. Proxy Yapılandırması

Ağda bir proxy sunucusu varsa, giden Weblink bağlantısı proxy üzerinden yönlendirilir. Proxy URL'si `RFC3986` kurallarına uyar (kaynak: https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-weblink-using-weblink/c-zpl-weblink-when-proxy-server-part-network-configuration.html).

| Senaryo | `weblink.ip.conn1.proxy` değeri |
|---|---|
| Kimlik doğrulamasız temel proxy | `"https://my.internal.proxy/"` |
| Alternatif port ile | `"https://my.internal.proxy:3128/"` |
| Kullanıcı adı/parola ile | `"https://user:pass@my.internal.proxy/"` |

Örnek komut:

```
! U1 setvar "weblink.ip.conn1.proxy" "https://user:pass@my.internal.proxy:3128/"
```

Not: Port belirtilmezse varsayılan proxy portu kullanılır ve kimlik bilgisi verilmezse proxy'ye kimlik doğrulaması yapılmaz (kaynak: https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-weblink-using-weblink/c-zpl-weblink-when-proxy-server-part-network-configuration.html). (Varsayılan port değerinin doğrulaması için `gaps` bölümüne bakınız.)

---

### 4. Endpoint ve Sertifika Yapılandırması (Kendi Sunucunuz)

Kendi Weblink/WebSocket endpoint'inizi kurmak için sunucunun aşağıdaki SSL gereksinimlerini karşılaması gerekir (kaynak: https://techdocs.zebra.com/link-os/2-13/webservices/content/Weblink%20WebSocket%20Endpoint%20Configuration.pdf):

- Yazıcı **yalnızca HTTPS** ile iletişim kurar.
- Sunucu **TLS v1.x** desteklemelidir.
- Sunucu aşağıdaki cipher'lardan **en az birini** desteklemelidir:
  - `TLS_RSA_WITH_AES_128_CBC_SHA`
  - `TLS_RSA_WITH_AES_256_CBC_SHA`
- Sertifika **Zebra Certificate Authority** tarafından imzalanmış olmalıdır. CSR dosyası imzalatılmak üzere `softpm@zebra.com` adresine gönderilir; imzalı `ZebraCAChain.cer` geri döner ve Java keystore'a (`cacerts`, varsayılan parola `changeit`) import edilir.
- Sunucu DNS adı, sertifikanın **Common Name (CN)** alanı ile **birebir eşleşmelidir**; aksi halde yazıcının hostname doğrulaması başarısız olur.

Örnek WebSocket handshake (yazıcıdan sunucuya ilk istek; `Host` başlığında **8443** portu görülür) (kaynak: aynı PDF):

```
GET /yourendpoint HTTP/1.1
Host: your-host:8443
Accept: */*
Cookie: ZEBRA_ID=out-of-ink
Sec-WebSocket-Key: 14Wn1K96GOztjwj5Vj/k1w==
Sec-WebSocket-Protocol: v1.weblink.zebra.com
Sec-WebSocket-Version: 13
Upgrade: websocket
Connection: Upgrade
```

Sunucunun 101 yanıtında `Content-Length: 0` ve `Sec-WebSocket-Protocol: v1.weblink.zebra.com` bulunmalıdır.

Not: Yukarıdaki cipher/TLS listesi Link-OS 2.13 dönemi "webservices" uygulama notundan alınmıştır; daha yeni firmware'lerde SHA-2 tabanlı sertifikalar önerilir (PPME kısmına bakınız). Sürüm bağımlı ayrıntılar için `gaps` bölümüne bakınız.

---

### 5. Printer Profile Manager Enterprise (PPME) Mimarisi

PPME, yazıcı filosunu merkezi olarak yöneten (profil dağıtımı, sertifika yönetimi, tag/gruplama, izleme) bir sunucu uygulamasıdır. Yazıcılar PPME'ye **Weblink üzerinden HTTPS ile GİDEN bağlantı** açarak bağlanır ve merkezi olarak yönetilir. Referans: **PPME v4.3 User Guide, P1139840-02EN Rev A, 2025/10/29** (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/ppme-ug-en.pdf) ve ürün sayfası (kaynak: https://www.zebra.com/gb/en/software/printer-software/profile-manager-enterprise.html).

#### Bağlantı ve Portlar

| Port / Protokol | Kullanım |
|---|---|
| **8443** (HTTPS, örnek/varsayılan) | Yazıcıların PPME'ye bağlandığı port; yazıcının subnet'inden erişilebilir olmalı |
| **443** (HTTPS) | Web istemci (yönetici tarayıcı) arayüzü; ayrıca lisans aktivasyonu için giden bağlantı |
| **UDP 4201** | Yazıcı keşfi (discovery); yalnızca IPv4 subnet'ler desteklenir |
| **443 → `zebratechnologies.prod.sentinelcloud.com`** | Lisans etkinleştirme/güncelleme (Sentinel bulut) |

Bağlantı davranışı (kaynak: PPME v4.3 User Guide PDF):

- Yazıcı PPME'ye **HTTPS** ile bağlanır ve **hostname verification** yapar: sunucunun sunduğu sertifikanın CN/DNS adı, yazıcının bağlanmaya çalıştığı hostname/DNS ile eşleşmelidir.
- Başarılı bağlantı için: PPME sunucusu yazıcı subnet'inden erişilebilir olmalı; yazıcının bağlandığı port (örn. 8443) firewall'da açık olmalı; sunucunun FQDN'i (örn. `acme.internal.lan`) yazıcının kullandığı DNS'te çözümlenebilmeli; statik IP kullanan yazıcılarda DNS sunucusu yazıcı ayarlarında tanımlı olmalı.
- Her yazıcı iki Weblink bağlantısı (`conn1`/`conn2`) tuttuğundan, "Failed" durumu her iki bağlantının da zaten yapılandırılmış olduğunu gösterebilir.

#### Basic vs. Advanced Printer Connection ve Sertifikalar

- PPME kurulum sırasında **SHA-2 self-signed sertifika** oluşturur ve bunu sunucu-yazıcı iletişimini güvene almak için kullanır (**Advanced Printer Connection**). Kendi sertifikalarınızla değiştirebilirsiniz.
- **Basic Printer Connection**, SHA-1 tabanlıdır ve **kullanımdan kaldırılmaktadır (SHA-1 Certificate Deprecation)**.
- Sunucu SSL sertifikası **SHA-256** tabanlı bir sertifikaya yükseltilirse, yazıcı firmware'i **Link-OS 5.0 veya üzeri** olmalıdır (kaynak: PPME v4.3 User Guide PDF).

#### Yönetim İşlevleri

- **Weblink for Printer Connections** ayar sayfası: Hostname, Port, Weblink URL, sertifika yedekleme/geri yükleme, DNS Server List (kaynak: PPME v4.3 User Guide PDF).
- **Weblink Info / Download Weblink Info**: belirli bir yazıcı ile PPME arasındaki bağlantı sorunlarını ayıklamak için Weblink log'u; bağlantı hataları kırmızı vurgulanır. Location URL ve Proxy URL burada görüntülenir.
- **Force Reconnect**: PPME ile yazıcı arasındaki Weblink bağlantısını sıfırlar.
- **Profiles, Tags/Auto-Tags**: profil oluşturma/dağıtma; yazıcılar bağlandığında/yeniden bağlandığında SGD değerine göre otomatik etiketleme.
- **Lisanslama**: lisansa bağlı yazıcı adedi, aynı anda yönetilebilen (concurrent) yazıcı bağlantı sayısını sınırlar; sınıra ulaşınca yeni bağlantılar reddedilir.
- Bu kılavuz **PPME On-Premise v4.3.x** sürümüne aittir; Zebra ayrıca barındırılan (hosted) varyantlar sunar (bkz. `gaps`).

---

### 6. Cloud Connect'i Kullanan Zebra Çözümleri, Savanna / Data Services ve DNA

**Cloud Connect (Weblink) tabanlı çözümler** (kaynak: https://www.zebra.com/ap/en/software/printer-software/cloud-connect.html):

- **Printer Profile Manager Enterprise (PPME)** — merkezi yazıcı yönetimi (Bölüm 5).
- **SendFileToPrinter API** — Zebra Data Services'in parçası, buluttan yazıcıya dosya/baskı gönderimi.
- **Airwatch Connector** — VMware Workspace ONE UEM (eski AirWatch) entegrasyonu.
- **VisibilityIQ** — filo görünürlüğü/analitiği.
- Geliştiriciler WebSocket destekleyen herhangi bir ortamı veya Zebra'nın **Java için webservices SDK**'sını (örnek uygulama ve kaynak kod ile) kullanabilir.

**Zebra Savanna / Zebra Data Services**: Savanna, Zebra'nın veri zekası platformudur; **Zebra Data Services**, Savanna'nın zenginleştirilmiş **API katmanıdır** ve bulut tabanlı, birleşik API'ler ile geliştiricilerin uç cihaz verilerinden uygulama geliştirmesini sağlar (kaynak: https://www.zebra.com/ap/en/solutions/intelligent-edge-solutions/savanna/data-services.html, https://developer.zebra.com/content/data-services). SendFileToPrinter gibi bulut baskı API'leri bu portföyün parçasıdır.

**Zebra DNA / Print DNA ve VisibilityIQ Foresight**: Zebra DNA, cihaz yaşam döngüsü boyunca kurulum, güvenlik ve optimizasyon sunan yazılım paketidir (kaynak: https://www.zebra.com/us/en/software/zebra-dna.html). **VisibilityIQ Foresight**, Print DNA yazıcıları için bulut tabanlı izleme sağlar: yazıcı durumu/sağlığı, ayarlar, etiket tüketimi, batarya durumu ve filo performansı; **MDM/EMM'den bağımsız** çalışır (kaynak: https://www.zebra.com/us/en/services/visibility-services/visibilityiq-foresight.html).

---

### 7. MDM/EMM Entegrasyonu (Mobil Yazıcılar ve Cihazlar)

Mevcut kurumsal mobilite yönetimi çözümlerine sahip kurumlar, Link-OS yazıcılarını bu platformlar üzerinden yönetebilir (kaynak: https://www.zebra.com/us/en/software/printer-software/mdm-emm-connectors.html).

| Platform | Zebra entegrasyonu | Kapsam |
|---|---|---|
| **SOTI Connect** | Link-OS yazıcılar için **doğrudan link** (ek connector gerektirmez) | Endüstriyel, masaüstü ve mobil yazıcılar için tam yaşam döngüsü yönetimi; gerçek zamanlı yazıcı sağlık/durum izleme; uzaktan konfigürasyon (kaynak: https://www.zebra.com/us/en/software/printer-software/soti-connect.html) |
| **VMware Workspace ONE UEM** (eski AirWatch) | **AirWatch Connector** | SaaS ve on-prem ortamlar; yönetim Workspace ONE UEM konsolundan (kaynak: https://www.zebra.com/us/en/software/printer-software/mdm-emm-connectors.html) |
| **SOTI MobiControl** | Zebra mobil bilgisayarlar; Android Enterprise geçişi, Zebra secure remote control API'leri, Zebra LifeGuard OTA | Mobil cihaz yönetimi (kaynak: https://docs.zebra.com/us/en/solutions/wcc/mdm-deployment-guide/c-zebra-mdm-dg-soti-mobicontrol.html) |
| **Ivanti** (Avalanche/Velocity) | Zebra Cloud OTA ile OTA firmware, StageNow entegrasyonu, OEMConfig uyumluluğu | Cihaz konfigürasyonu ve provizyon (kaynak: https://www.zebra.com/us/en/software/printer-software/mdm-emm-connectors.html) |

Not: Mobil bilgisayarlarda konfigürasyon/güncelleme için **Zebra Cloud OTA**, **StageNow**, **OEMConfig** ve **LifeGuard OTA** mekanizmaları MDM/EMM ile birlikte kullanılır. Yazıcı tarafında SOTI Connect ve Workspace ONE (AirWatch Connector) birincil desteklenen yollardır.

---

### 8. Bulut vs. On-Premise: Artı/Eksi Karşılaştırması

Aşağıdaki karşılaştırma, Zebra'nın belgelenmiş mimari özelliklerinden çıkarılan pratik değerlendirmedir; sunucu barındırma yeri fark etmeksizin bağlantı modeli her zaman "yazıcıdan giden Weblink" olduğu için ağ modeli benzerdir.

| Konu | Bulut (hosted / Cloud Connect) | On-Premise (örn. PPME On-Premise) |
|---|---|---|
| Bağlantı yönü | Yazıcıdan giden HTTPS/WebSocket; inbound port açmaya gerek yok | Aynı outbound model; yazıcı yerel PPME sunucusuna bağlanır |
| Firewall/NAT | En kolay: yalnızca giden 443/HTTPS yeterli | Yazıcı subnet'inden PPME portuna (örn. 8443) erişim ve DNS çözümü gerekir |
| Bakım/altyapı | Zebra/sağlayıcı yönetir; sunucu kurulumu yok | Kurum kendi sunucusunu, sertifikalarını, yedeklerini yönetir |
| Veri konumu/uyumluluk | Veri buluta çıkar; regülasyon kısıtları olabilir | Veri kurum içinde kalır; hava-boşluklu/izole ağlara uygun |
| Sertifika yönetimi | Sağlayıcı tarafında | PPME SHA-2 self-signed üretir; kurum kendi sertifikasını koyabilir (SHA-256 için Link-OS 5.0+) |
| Ölçek/lisans | Abonelik; ölçeklenmesi kolay | Lisanstaki yazıcı adedi eşzamanlı bağlantıyı sınırlar |
| İnternet bağımlılığı | İnternet kesilirse yönetim kesilir | Yerel ağ yeterli; internet kesintisinden etkilenmez |

---

**Özet:** Zebra bulut/uzak yönetiminin temeli, yazıcının bir sunucuya **giden HTTPS + WebSocket (RFC 6455, yalnızca binary frame)** bağlantısı açtığı **Weblink (Cloud Connect)** teknolojisidir. Yapılandırma `weblink.ip.conn[1|2].location` başta olmak üzere `weblink.*` SGD değişkenleri ile yapılır; her yazıcı iki bağımsız bağlantı (`conn1`/`conn2`) tutabilir. **PPME**, bu modeli merkezi filo yönetimi için kullanır (yazıcı→8443, istemci→443, keşif→UDP 4201, hostname doğrulaması, SHA-2 sertifika). Aynı outbound model, MDM/EMM (SOTI, Workspace ONE), Savanna/Data Services API'leri ve VisibilityIQ izlemesi için de altyapı sağlar.

---

## Kaynaklar

- [Cloud Connect (Weblink) | Zebra](https://www.zebra.com/ap/en/software/printer-software/cloud-connect.html)
- [Weblink / WebSocket Endpoint Configuration (Link-OS 2.13 webservices Application Note, PDF)](https://techdocs.zebra.com/link-os/2-13/webservices/content/Weblink%20WebSocket%20Endpoint%20Configuration.pdf)
- [weblink.ip.conn[1|2].location - docs.zebra.com (ZPL Programming Guide, SGD Wireless Commands)](https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/weblink-ip-conn-1-2-location.html)
- [weblink.enable - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-weblink-enable.html)
- [weblink.zebra_connector.enable - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-weblink-zebra-connector-enable.html)
- [weblink.ip.conn[1|2].maximum_simultaneous_connections - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/weblink-ip-conn-1-2-maximum_simultaneous_connections.html)
- [weblink.ip.conn[1|2].num_connections - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-weblink-ip-conn-12-num-connections.html)
- [weblink.ip.conn[1|2].authentication.entries - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/weblink-ip-conn-1-2-authentication-entries.html)
- [When a Proxy Server is Part of the Network Configuration - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-weblink-using-weblink/c-zpl-weblink-when-proxy-server-part-network-configuration.html)
- [Using Weblink - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-weblink-using-weblink.html)
- [Printer Profile Manager Enterprise Version 4.3 User Guide P1139840-02EN Rev A (PDF)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/ppme-ug-en.pdf)
- [Printer Profile Manager Enterprise | Zebra](https://www.zebra.com/gb/en/software/printer-software/profile-manager-enterprise.html)
- [MDM/EMM Support | Printer Software | Zebra](https://www.zebra.com/us/en/software/printer-software/mdm-emm-connectors.html)
- [SOTI Connect | Printer Management | Zebra](https://www.zebra.com/us/en/software/printer-software/soti-connect.html)
- [SOTI MobiControl - Zebra MDM Deployment Guide (docs.zebra.com)](https://docs.zebra.com/us/en/solutions/wcc/mdm-deployment-guide/c-zebra-mdm-dg-soti-mobicontrol.html)
- [Zebra Data Services | Zebra (Savanna)](https://www.zebra.com/ap/en/solutions/intelligent-edge-solutions/savanna/data-services.html)
- [Data Services | Zebra Developer Portal](https://developer.zebra.com/content/data-services)
- [Zebra DNA Software for Mobile Computers, Scanners, and Printers | Zebra](https://www.zebra.com/us/en/software/zebra-dna.html)
- [VisibilityIQ Foresight | Zebra](https://www.zebra.com/us/en/services/visibility-services/visibilityiq-foresight.html)


> **Güven düzeyi:** Orta · **Kaynak sayısı:** 19
>
> **Doğrulanamayan / eksik noktalar:**
>  - docs.zebra.com komut detay sayfaları (ör. weblink.enable, weblink.ip.conn1.location, proxy) WebFetch ile yalnızca navigasyon iskeleti döndürdü; bu sayfalardaki tam getvar/setvar/do desteği, varsayılan değerler ve tam açıklama metinleri doğrudan sayfadan birebir teyit edilemedi, arama snippet'lerine (yine docs.zebra.com kaynaklı) dayanıldı.
>  - Proxy varsayılan portu için snippet '1080 (SOCKS)' değerini verdi; bu HTTPS proxy bağlamında olağandışı olduğundan resmi proxy sayfasından birebir doğrulanmalı.
>  - Endpoint SSL cipher/TLS listesi (TLS v1.x, TLS_RSA_WITH_AES_128/256_CBC_SHA) Link-OS 2.13 dönemi webservices uygulama notundan alındı; güncel firmware'lerde desteklenen TLS sürümü ve cipher listesinin değişmiş olması olasıdır (teyit edilemedi).
>  - PPME'nin bulut/barındırılan (hosted/SaaS) varyantının mimarisi, port ve endpoint ayrıntıları teyit edilemedi; incelenen kılavuz açıkça 'PPME On-Premise v4.3.x' içindir.
>  - PPME yazıcı bağlantı portu belgede 'örneğin 8443' (e.g., 8443) olarak geçiyor; bunun her kurulumda sabit varsayılan mı yoksa kurulumda değiştirilebilir bir örnek mi olduğu tam netleştirilemedi (kılavuz onu yapılandırılabilir 'Port' alanı olarak tanımlıyor).
>  - SendFileToPrinter, Airwatch Connector ve VisibilityIQ'nun Weblink conn1/conn2 kanallarını tam olarak nasıl paylaştığı/kullandığına dair düşük seviyeli protokol ayrıntıları bu bölümde kaynaklardan tam çıkarılamadı.
>  - Görev kapsamında anılan EU RED / Protected Mode (zpc.zebra.com, asr.zpc.zebra.com) bu bulut yönetimi konusuyla doğrudan ilişkili bulunmadığından incelenmedi.
