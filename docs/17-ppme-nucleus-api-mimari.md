[← Dökümantasyon indeksi](index.md)

## PPME / Nucleus / Zebra Data Services: Programatik Yönetim Yüzeyleri ve Mimari Karar

Bu bölüm, bir MDM'in Zebra yazıcılarını **"doğrudan cihaz"** mı yoksa **"Zebra-bulut aracılığı"** ile mi yöneteceği kararına temel olacak resmî entegrasyon yüzeylerini inceler. Ana bulgu net bir asimetriye işaret ediyor: Zebra'nın bulut API'leri **tek yönlü içerik gönderimi (push)** ve **salt-okunur telemetri** sağlar; **iki yönlü tam cihaz yönetimi** (ayar okuma + firmware + sertifika) ise ya on-premise PPME ya da doğrudan cihaz erişimi gerektirir.

---

### 1) Printer Profile Manager Enterprise (PPME) — On-Premise Mimarisi

Kaynak: *Printer Profile Manager Enterprise Version 4.3 User Guide, P1139840-02EN Rev A, 2025/10/29*.

**Dağıtım modeli:** PPME v4.3, açıkça **On-Premise** bir üründür ("This information in this guide relates to the PPME On-Premise version v4.3.x."). Kurulum içinde bir **database** (ayarlar JSON formatında saklanır), self-signed **SHA-2** sertifikaları ve bir web arayüzü barındıran, sunucuya kurulan bir uygulamadır. (techdocs üzerinde ayrıca bir *cloud-hosted demo edition* mevcuttur, ancak üretim ürünü on-premise'tir.)

**Bağlantı mimarisi (Weblink):** Yazıcı, PPME sunucusuna **kendisi dışarı doğru (outbound)** HTTPS/Weblink ile bağlanır; sunucu yazıcıya bağlanmaz. Kılavuzdan birebir:

> "The printer uses HTTPS in order to connect to the PPME server. Therefore, it performs hostname verification when connecting to ensure that the certificate that is presented by the server matches the hostname/DNS name..."
>
> "The port that printers use to connect to PPME (e.g., **8443**) must be reachable from the printer's subnet."

- Yazıcı → PPME: **Weblink over HTTPS, port 8443** (varsayılan/örnek; `Configuration → Weblink for Printer Connections` altında `Hostname`, `Port`, `Weblink URL` düzenlenebilir).
- Client (tarayıcı) → PPME: **port 443** (WebSearch teyidi; Chrome v50+ önerilir).
- Yalnızca **Zebra tarafından sağlanan sertifikalar** yazıcı tarafından kabul edilir. `Advanced Printer Connection` için kendi sertifikanızı yükleyebilir, `Convert to SHA-2` ile Basic bağlantıdan geçiş yapabilirsiniz.
- Gereksinim: yazıcılar **Link-OS 5.0 veya üzeri** olmalı.

**Profillerin saklanması ve dağıtımı:**
- Profiller sunucu database'inde saklanır. Bir profil `Settings`, `Network configuration`, `Files to Store`, `Files to Process`, `Commands`, `Firmware`, `Virtual Device` bileşenlerinden oluşur.
- Profilden **hariç tutulan hassas veriler**: `wireless passwords`, `weblink authentication information`, `firmware`, font/NRD/text dosyaları.
- Dağıtım **Provisioning** ile yapılır: `Printer Profile`, `Printer Resources` veya `Printer Certificates` tipinde bir provisioning item, tag'lere göre (`any`/`all` mantığı) ve zamanlamaya göre (`On Power Up`, `On a Schedule`, `On a Schedule (Repeating)`) uygulanır. Ayrıca **Scheduled Discovery** ile yazıcılar otomatik eklenip tag'lenebilir.

**Sertifika yönetimi (WLAN):** PPME 3.1+ ve **Link-OS 6.0+** gerektirir. Üç bileşen: `Certificate Authority Server`, `Certificate Management Item (CMI)`, `Provisioning Item`. Desteklenen CA'lar: **Microsoft AD CS: Enterprise CA**, **Microsoft AD CS: NDES**, **EJBCA-SCEP: EJBCA 7.1.0 Enterprise**. Rotasyon "as short as three days" olabilir.

**Kapasite / limitler (birebir):**

| Öğe | Değer | Kaynak (satır) |
|---|---|---|
| CSV ile yapılandırma | **up to 7000 printers (rows)** | UG |
| CSV başına SGD sütunu | **maximum of 30 different Set-Get-Do (SGD) values** | UG |
| Maks. yüklenebilir dosya | **50MB** | UG |
| Maks. rol sayısı | **25 roles** | UG |
| Yönetilebilir yazıcı sayısı | **License quantity = max concurrent printer connections** | UG |
| Kullanıcı adı uzunluğu | Link-OS <6.6: 32 char; ≥6.6: 64 char | UG |

**Lisanslama:** Lisans miktarı, eşzamanlı yazıcı bağlantı sayısını (yönetilebilir yazıcı) belirler; sınır aşılınca yeni bağlantılar reddedilir. Aktivasyon için sunucunun **outbound port 443** ile `zebratechnologies.prod.sentinelcloud.com` host'una erişmesi gerekir (`Customer ID` + `Product ID`).

**Kullanıcı kimlik doğrulama:** **LDAP / Active Directory** entegrasyonu (`Configure LDAP Directories`; Hostname + **Port 389** non-secure, SSL opsiyonel; `samAccountName`/`memberOf` şeması, `Default User Role`). Davetler için **SMTP** sunucusu gerekir.

**KRİTİK MİMARİ BULGU — PPME'nin programatik/entegrasyon yüzeyi:** Kılavuzun tamamında **kamuya açık bir REST API / webhook / northbound integration API** tanımlanmamıştır. `API`, `swagger`, `token`, `bearer`, `endpoint`, `oauth` aramaları yalnızca UI içi işlevlere denk gelir. Kılavuzda **iki manuel dışa aktarım (export) mekanizması** belgelenmiştir: **Export Printer Data** — tek bir yazıcının ayarlarını **JSON** formatında dışa aktarır ("settings ... in json format"); ve **Export All Printer Data** — tüm yazıcıların ayarlarını **tek bir CSV dosyası** olarak dışa aktarır (sütun başına bir SGD ayarı / "one SGD setting per column"). Ancak her ikisi de **UI üzerinden tetiklenen manuel işlemlerdir**; PPME'de bu export'ları veya diğer yönetim fonksiyonlarını dışarıdan çağırabilecek **programatik bir REST/webhook/northbound API mevcut değildir**. Yani bir MDM, PPME'yi **programatik olarak sürmek** için resmî bir API'ye sahip değildir; entegrasyon LDAP tabanlı kullanıcı sağlama ve UI üzerinden operasyonla sınırlıdır.

---

### 2) Zebra Nucleus ve Nucleus Connector

Nucleus, Zebra'nın **birleşik (unified) yönetim konsolu**dur: eskiden dört ayrı araçta yönetilen **mobile computers, scanners, printers ve RFID readers** tek bir "single pane of glass" altında toplanır (Zebra DNA yazılım ekosistemi ile entegre). 2025–2026 (ZONE 2026) döneminde öne çıkarılan bir üründür.

**Nucleus Connector — enrollment utility:**
- Yazıcılar için: **Android/iOS ücretsiz mobil uygulama** (`com.zebra.atssetuputility`). Connectivity, security, media ve **Nucleus enrollments** olmak üzere dört alanı `printer profiles` olarak kaydeder; **NFC tap-and-pair** ile hızlı dağıtım.
- Scanner host'ları için (docs.zebra.com Nucleus UG): host bilgisayara **`NucleusConnector.exe` (64-bit installer)** + bir **`.ncfg`** (Zebra Nucleus configuration file) kurulur; bu, host'u Nucleus ortamına kaydeder ("Registers the computer in the Zebra Nucleus environment"). Bağlı scanner'lar `My Scanners`/`Device Inventory`'de otomatik görünür.

**Programatik yüzey (Nucleus):** İncelenen resmî sayfalarda Nucleus için **kamuya açık bir REST API veya üçüncü-taraf MDM entegrasyon API'si belgelenmemiştir**; Nucleus, Zebra'nın kendi bulut/DNA Cloud ekosistemi üzerine kuruludur. Bu bir **gap** olarak işaretlenmiştir (aşağıya bkz.).

---

### 3) Zebra Data Services (ZDS) / Savanna — SendFileToPrinter API

Kaynak (birebir teyit): *Zebra DevCon 2023 — "Cloud Printing Made Simple: SendFileToPrinter"* sunum PDF'i + `ZebraDevs/Zebra-Printer-Samples` (Java örneği).

**Mimari:** Cloud App/Mobile App/Desktop App → **SendFileToPrinter REST API** (HTTPS, SSL/TLS) → **Zebra Data Services** → **WebSocket/Weblink** üzerinden → Link-OS Printer. **Tek yönlü (Unidirectional)**: "No Get/Retrieve from the printer." Yazıcı offline ise içerik, tekrar bağlanana kadar kuyruklanır.

**API spesifikasyonu (birebir):**

```
POST https://api.zebra.com/v2/devices/printers/send
Content-Type: multipart/form-data; boundary=<boundary>

Headers:
  apikey: <API Key>
  tenant: <Tenant ID / account number>

Request body (multipart/form-data):
  sn        = <one or more printer serial numbers>   # örn. "XXZJJ174600974"
  zpl_file  = <one file to be sent to the printer>
```

GitHub Java örneğinden birebir (HttpRequest):
```java
URI uri = URI.create("https://api.zebra.com/v2/devices/printers/send");
HttpRequest request = HttpRequest.newBuilder().uri(uri)
    .header("apikey", apikey).header("tenant", tenant)
    .header("Content-Type", "multipart/form-data; boundary=" + publisher.getBoundary()) ...
```

**Gönderilebilecek içerik:** ZPL Programming Guide'da tanımlı her şey — ZPL formats, fonts, graphics, WiFi certificates/objects ve **configuration commands** (`Set-Get-Do (SGD, no GET)` ve `JSON`). Yani SendFileToPrinter, sadece etiket basmaz; **yapılandırma push'u** da yapabilir (ama okuma/GET yapamaz).

**Limitler (birebir):**

| Limit | Değer | Kaynak |
|---|---|---|
| Maks. dosya boyutu | **Send up to 10MB content in a file** | DevCon 2023 |
| Free Plan | **100 calls per day per API key** | DevCon 2023 |
| Pay Per Call (PPC) | Prepaid, **$0.01 per call** | DevCon 2023 |
| Spike arrest (rate) | **5 calls per second**, platform seviyesinde, kullanıcı bazında yükseltilemez | Forum 26126 |
| Cihaz sayısı / tenant | "no set limit for connected printers per tenant" | Device Limits sayfası (snippet) |

**Yazıcı enrollment (birebir adımlar):**
1. `developer.zebra.com` üzerinde developer hesabı aç; **SendFileToPrinter (Free ve/veya PPC)** planını ekle (`My Account → Balance and plans`).
2. `My Account → My Apps` altında bir app oluştur → **apikey** üretilir.
3. `Data Services → SendFileToPrinter → MY DATA SERVICES → DEVICES` (direct: `https://developer.zebra.com/my-devices`) → **Add Device** → Printer → **Get Enrollment String**. Enrollment string, `weblink.ip.conn1.location` değerini içerir (URL'deki `r` parametresi ile ilişkilidir).
4. Enrollment string'i yazıcıya gönder: **Printer Setup Utility (Windows/Android/iOS)** veya **ZDesigner driver** ile.
5. Doğrulama: `! U1 getvar "weblink"` (sonuna newline) → log'da **`[conn1.nn] Successfully connected`** (veya `[conn2.nn]`) mesajı aranır. Not: bir Link-OS yazıcıda **iki Weblink** eşzamanlı olabilir (`weblink.ip.conn1.location` ve `weblink.ip.conn2.location`) — bu, aynı anda hem PPME hem ZDS bağlantısına imkân verir.
6. Card printer'larda yapılandırma dosyaları **port 9200** üzerinden gönderilir (techdocs demo notu).

Test için: **SendFileToPrinter API Portal**, **Postman** veya **cURL**.

---

### 4) VisibilityIQ / OneCare Veri API'leri

- **Amaç:** Cihaz **health, availability, utilization, support** verisi (250+ machine-level data point; battery, software, repair). **Salt-okunur analytics/telemetri** — cihaz yönetimi/push değil.
- **Ön koşul:** **Zebra OneCare Service contract** (Value-Add API'ler için) + **Zebra Savanna application key**. SKU örnekleri: `VIQ-OC-API-1R`, `VIQ-OC-API-3N`, `VIQ-OC-API-PILOT`.
- **Kapsam:** DevCon 2021 itibarıyla **30+ VisibilityIQ API**. İlgili servisler: `VisibilityIQ Application Analytics`, `VisibilityIQ LifeGuard Analytics`, `VisibilityIQ Predictive State Insights`, `Asset Ownership Service` (Zebra Data Services'e enroll edilmiş sahip olunan cihazları listeler), `Zebra Savanna Tenant Service` (Tenant ID alımı).
- **Host:** `api.zebra.com`; EU bölgesi için **`eu-api.zebra.com`** (EU RED/veri yerelleştirmesi açısından not edilmeli).
- **Kimlik doğrulama:** `apikey` header (simple key) **veya** OAuth Bearer token. Asset Ownership Service opsiyonel olarak 2-legged/3-legged OAuth bearer token ister.

---

### 5) Kimlik Doğrulama (Zebra Savanna / Data Services genel)

Kaynak: docs.zebra.com API Authentication + developer portal.

- **API Key:** Çoğu API `apikey` header'ı ile doğrulanır (App Page'deki client key).
- **OAuth Client Credentials (2-legged):** `grant_type=client_credentials`, `client_id` + `client_secret` (App Page). "should only be used from a client app's server" — MDM backend için uygun akış budur.
- **OAuth Authorization Code (3-legged):** IDP login → redirect_uri → authorization code → token API → bearer token. EMM/MDM entegrasyonu için Zebra ayrı bir *"3-legged Oauth 2 Developer Guide for EMMs"* yayınlar.
- **Token ömrü:** "All Zebra Bearer tokens last for one hour but can be refreshed using the previous token."

> Not: OAuth token/authorize endpoint'lerinin tam URL'leri developer.zebra.com üzerinde (Akamai) doğrudan okunamadı; bkz. gaps.

---

### 6) Mimari Karar: MDM → Doğrudan Yazıcı vs. MDM → Zebra Bulut → Yazıcı

**Yetenek karşılaştırması:**

| Kriter | Doğrudan cihaz (MDM/PPME on-prem, LAN) | Zebra Bulut (ZDS SendFileToPrinter) | Zebra Bulut (VisibilityIQ) |
|---|---|---|---|
| Yön | İki yönlü (get/set/do) | **Tek yönlü push** (no GET) | Salt-okunur |
| İçerik | Ayarlar, ZPL, firmware, sertifika, ayar okuma | ZPL + SGD(set/do) + JSON + fontlar/grafikler | Telemetri/analitik |
| Firmware yükleme | Evet (PPME/direct) | Dosya olarak gönderilebilir ama yönetim değil | Hayır |
| Bağlantı yönü | Yazıcı→PPME outbound 8443 (veya direct TCP) | Yazıcı→bulut outbound (Weblink/WebSocket) | Yazıcı→bulut (ZDS enrollment) |
| İnternet/NAT | LAN/VPN gerektirir | **NAT/firewall dostu, print-from-anywhere** | Bulut |
| Limitler | Lisans = eşzamanlı bağlantı; 7000 satır CSV | 5 calls/sec; free 100/gün; 10MB/dosya | OneCare kontratı gerekli |
| Programatik API | **PPME'de yok** (yalnızca manuel Export Printer Data JSON + Export All Printer Data CSV); MDM'in kendi Link-OS desteği | **Var (REST)** | Var (REST, salt-okunur) |

**Değerlendirme:**

- **Tam, iki yönlü cihaz yönetimi** (ayar okuma + firmware + sertifika rotasyonu + envanter) gerekiyorsa: bunu Zebra'nın bulut API'leri **tek başına karşılayamaz** (SendFileToPrinter tek yönlü; okuma yalnızca VisibilityIQ'da ve yalnızca OneCare ile). Bu durumda **doğrudan cihaz yönetimi** (MDM'in kendi Link-OS/Weblink desteği veya on-premise **PPME**) gereklidir. PPME derin yönetim sağlar; **manuel** olarak tek-yazıcı JSON (`Export Printer Data`) ve tüm-yazıcı CSV (`Export All Printer Data`) dışa aktarımı sunar, ancak **MDM'e programatik bir API sunmaz** — entegrasyon UI/LDAP düzeyinde kalır.

- **Yalnızca bulutan içerik/etiket/yapılandırma push'u** (VPN/inbound port açmadan, dağıtık şubeler, print-from-anywhere) gerekiyorsa: **ZDS SendFileToPrinter** ideal ve gerçekten programatiktir (basit `multipart/form-data` POST). SGD/JSON gönderme kabiliyeti sayesinde temel yapılandırma push'u da mümkündür; ancak **doğrulama/okuma yapılamaz** ve **5 calls/sec** spike arrest ile free planda **100/gün** sınırı ölçek için planlanmalıdır.

- **Filo sağlığı/telemetri** görünürlüğü isteniyorsa: **VisibilityIQ API'leri** (OneCare kontratı + Savanna app key) MDM dashboard'una beslenebilir.

**Önerilen hibrit desen:** Yazıcının **iki Weblink bağlantısı** (`conn1` + `conn2`) desteğinden yararlanılarak:
- **Kanal A (yönetim):** Doğrudan/PPME on-prem (LAN) ile derin config + firmware + sertifika (iki yönlü),
- **Kanal B (bulut push):** ZDS SendFileToPrinter ile şube/uzak lokasyonlara etiket ve JSON/SGD yapılandırma push'u,
- **Kanal C (görünürlük):** VisibilityIQ API'leri ile telemetri.

MDM tarafı, Savanna için **OAuth client_credentials (2-legged)** backend akışını kullanmalı; bulut push'ta **rate limit** ve **tek yönlülük** nedeniyle kritik/senkron doğrulama gerektiren işlemler doğrudan kanala bırakılmalıdır.

---

## Kaynaklar

- [Printer Profile Manager Enterprise Version 4.3 User Guide (P1139840-02EN Rev A, 2025/10/29) — Export Printer Data / Export All Printer Data](https://techdocs.zebra.com/ppme/4-3/)
- [Zebra DevCon 2023 — Cloud Printing Made Simple: SendFileToPrinter](https://developer.zebra.com/apis/sendfiletoprinter)
- [ZebraDevs/Zebra-Printer-Samples (SendFileToPrinter Java örneği)](https://github.com/ZebraDevs/Zebra-Printer-Samples)
- [Zebra Nucleus — Nucleus Connector User Guide (docs.zebra.com)](https://docs.zebra.com/us/en/software/knowledge-hubs/nucleus.html)
- [Zebra Developer Portal — My Devices (SendFileToPrinter enrollment)](https://developer.zebra.com/my-devices)
- [Zebra Developer Community — Forum thread 26126 (SendFileToPrinter spike arrest 5 calls/sec)](https://developer.zebra.com/thread/26126)
- [Zebra Data Services — API Authentication (apikey / OAuth 2-legged & 3-legged, token lifetime)](https://developer.zebra.com/docs/getting-started)
- [Zebra VisibilityIQ / OneCare Value-Add APIs (Savanna)](https://developer.zebra.com/apis?field_api_categories_tid=visibilityiq)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 8
>
> **Doğrulanamayan / eksik noktalar:**
>  - OAuth token/authorize endpoint'lerinin tam URL'leri developer.zebra.com üzerinde (Akamai koruması nedeniyle) doğrudan okunamadı.
>  - Nucleus için kamuya açık REST API / 3.-taraf MDM entegrasyon API'si var mı belgelenmemiştir (açık gap).
>  - Sources'taki bazı URL'ler kanonik Zebra dokümantasyon domainlerine dayanır; PPME v4.3 kılavuzunun tam kalıcı sayfa URL'si ve Forum 26126'nın güncel bağlantısı doğrulanmalıdır.
