[← Dökümantasyon indeksi](index.md)

## MQTT ve Push Tabanlı Gerçek-Zamanlı Yönetim (Link-OS)

Bu bölüm, Zebra Link-OS yazıcılarında SNMP polling'e alternatif olan **push tabanlı** iki mekanizmayı derinlemesine ele alır: (1) native **MQTT** istemcisi ve (2) **Weblink / Cloud Connect** (WebSocket). Ana kaynak, Zebra'nın resmi **MQTT API Guide (P1129119-01EN, yayın tarihi 23 December 2024)** kılavuzudur ve tam metni okunmuştur.

---

### 1. Link-OS MQTT'yi Native Destekliyor mu?

**Evet.** MQTT, **Link-OS v6.7** ile başlayarak firmware'e gömülü bir istemci olarak desteklenir. Weblink veya harici bir ajan gerektirmez; yazıcı doğrudan bir MQTT broker'ına **outbound (giden)** bağlantı açar. Kaynak: [MQTT API Guide, s.9](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/mqtt-api-guide-en.pdf).

**Kritik kısıtlama:** MQTT yalnızca **yazıcı yönetimi ve konfigürasyonu** içindir; **etiket/print job göndermek için kullanılamaz**. Yazdırma için TCP (9100), WebSocket (Weblink raw channel), Bluetooth, USB vb. kullanılır. Bu, Zebra'nın resmi destek makalesinde birebir şöyle geçer: *"MQTT ... is currently designed and implemented for printer management and configuration. It cannot be used for printing."* Kaynak: [Zebra Support — "Does our Zebra Printers support MQTT Protocol"](https://support-new.zebra.com/article/Does-our-Zebra-Printers-support-MQTT-Protocol) ve [Developer Portal forumu](https://developer.zebra.com/content/any-documentation-mqtt-printers).

**Desteklenen modeller (MQTT API Guide, s.9):**

| Industrial | Desktop | Mobile |
|---|---|---|
| V92 `ZT4x1` | V83 `ZD510` | V91 `ZQ5x1` |
| V94 `ZE5x1` | V93 `ZD4x1/ZD6x1` | V100 `ZQ6x0 Plus` |
| V96 `ZT510/ZT6x0` | | V101 `ZQ3x0 Plus/ZR300 Plus` |
| V97 `ZT231` | | |

Model adlarına işleve göre `C, D, R, T, HC, RH, LH` gibi harfler eklenebilir.

**Native MQTT vs Weblink vs "Cloud Connect MQTT connector" ayrımı:**
- **Native MQTT** = firmware içi MQTT v3.1.1 istemcisi (bu bölümün ana konusu).
- **Weblink / Cloud Connect** = WebSocket tabanlı ayrı bir mekanizma (aşağıda bkz. Bölüm 5). "Cloud Connect", Weblink'in ticari adıdır ve yazıcıyı Zebra Savanna'ya (`https://savanna-device.zpc.zebra.com/weblink/connect`) veya üçüncü taraf bulutlara bağlar. Kaynak: [Cloud Connect (Weblink) | Zebra](https://www.zebra.com/ap/en/software/printer-software/cloud-connect.html).
- **Yazıcılar için ayrı bir "Cloud Connect MQTT connector" ürünü yoktur.** MQTT connector adı Zebra'nın **RFID okuyucuları** için olan **IoT Connector**'a aittir (FX9600/FX7500/ATR7000), yazıcılara değil. Kaynak: [Zebra IoT Connector docs](https://zebradevs.github.io/rfid-ziotc-docs/other_cloud_support/MQTT/index.html). Yazıcılarda MQTT, doğrudan native istemci + herhangi bir broker (ör. SOTI Connect, HiveMQ, Mosquitto) ile çalışır.

---

### 2. Topic Şeması ve Mesaj Formatları

Topic'in en üst seviyesi `mqtt-connX-tenant_id` (varsayılan `zebra`), ikinci seviyesi ise yazıcıya özgü **`device-zuid`** değeridir (aynı zamanda MQTT **client ID**'sidir). Kaynak: MQTT API Guide, s.14, 19-23.

| Yön | Topic | QoS | Retain | Açıklama |
|---|---|---|---|---|
| Subscribe | `<tenant_id>/<device-zuid>/command` | `<mqtt-connX-qos>` | – | Yazıcı **komutları buradan alır** |
| Publish | `<tenant_id>/<device-zuid>/connected` | `<qos>` | **true** | Bağlantı durumu; LWT ile `false`'a çekilir |
| Publish | `<tenant_id>/<device-zuid>/response` | `<qos>` | false | Komut yanıtları (`id` eşleşir) |
| Publish | `<tenant_id>/<device-zuid>/notification` | `<qos>` | false | Asenkron alert'ler (`id` yok) |

İstemci uygulaması genelde wildcard ile subscribe olur: `zebra/<device.zuid>/+` (QoS 2). **Not:** topic'te baştaki/sondaki `/` karakteri olmamalıdır (MQTT API Guide, s.49).

**Mesaj formatı: JSON, JSON-RPC benzeri** (jsonrpc.org). Command payload:

```json
{"method":"settings","id":55,"params":{ "appl-name":null }}
```

Başarılı yanıt: `{"id":55,"result":null}` — Hatalı yanıt: `{"id":55,"error":{"code":10,"message":"generate_csr error"}}`. Standart JSON-RPC hata kodları kullanılır: `-32700 Parse error`, `-32600 Invalid Request`, `-32601 Method not found`, `-32602 Invalid params`, `-32603 Internal error`, `-32001 Method not supported`.

**`connected` topic payload (retain=true):**
```json
{"method":"connected","params":{
 "connected":true,"mqtt_api_version":1,"appl-name":"V92.20.1Z",
 "appl-link_os_version":"6.4","device-product_name":"ZT411",
 "mqtt-conn1-tenant_id":"zebra"}}
```

**Boyut limitleri (kritik):** tek bir command isteği **< 32k bytes** olmalı; tek bir publish yanıtı **≤ 500,000 bytes** olmalı. Aşılırsa `-32000 "Invalid Request: exceeded max length"`.

**Ad kuralı:** Ayarlar hem `.` (nokta, ör. `mqtt.enable`) hem `-` (tire, ör. `mqtt-enable`) ile yazılabilir; yazıcı ikisini de aynı işler, ama **döndürürken daima `-` kullanır**.

---

### 3. Subscribe/Publish Davranışı, Broker Gereksinimleri, SGD Ayarları

**Broker gereksinimleri:**
- **Sadece MQTTS (TLS):** Non-TLS broker desteklenmez. `server_address` mutlaka `mqtts://` olmalı. Kaynak: MQTT API Guide, s.8, 10.
- **MQTT sürümü: yalnızca 3.1.1** (`mqtt-connX-mqtt_version`, get-only).
- **Varsayılan port 8883** (mqtts şeması). URL'de port verilebilir: `mqtts://broker.zebra.com:65412`.
- **QoS 1 veya 2** (varsayılan **2**). **QoS 0 desteklenmez** — bu ölçekleme için önemlidir (aşağıda).
- **En fazla 2 eşzamanlı bağlantı** (`conn1`, `conn2`). İki farklı broker'a aynı anda bağlanılabilir; aynı `server_address`'e iki bağlantı açılmaz.

**Kimlik doğrulama iki yöntemle:**
1. **Username/Password:** `mqtt-connX-username`, `mqtt-connX-password` (password get ile dönmez; her ikisi max 64 karakter).
2. **Mutual TLS (client sertifikası):** aşağıdaki güvenlik dosyaları.

**Güvenlik dosyaları (E: FLASH sürücüsü, PEM formatı; `x` = bağlantı no 1/2):**
| Dosya | Zorunlu? | İçerik |
|---|---|---|
| `E:MQTTx_CA.NRD` | Evet | Broker'a güven için Root CA (+ ara CA'lar) |
| `E:MQTTx_CERT.NRD` | Opsiyonel | Mutual auth için client device sertifikası |
| `E:MQTTx_KEY.NRD` | Opsiyonel | Client sertifikasının private key'i |

Sertifika gereksinimleri: imza digest **SHA-256 veya üzeri**; **RSA min 2048-bit** veya **ECDSA P-256 (prime256v1), min 224-bit**. CERT/KEY verilmezse yazıcı generic bir default client sertifikası kullanır. Yazıcı kendi CSR'ını üretebilir (private key hiç yazıcıdan çıkmaz) — `provisioning-generate_csr` / `provisioning-place_cert` metotları ile.

**Önemli MQTT SGD ayarları (varsayılan/aralık):**

| Setting | Değerler | Varsayılan | Not |
|---|---|---|---|
| `mqtt-enable` | on, off | off | Protected |
| `mqtt-connX-server_address` | `mqtts://...` (max 2048) | boş | Protected; TLS zorunlu |
| `mqtt-connX-mqtt_version` | 3.1.1 | 3.1.1 | get-only |
| `mqtt-connX-tenant_id` | max 64 char, `+ # / $` yasak | zebra | Boş olamaz |
| `mqtt-connX-username` / `-password` | max 64 | boş | password set-only |
| `mqtt-connX-qos` | 1, 2 | 2 | QoS 0 yok |
| `mqtt-connX-clean_session_flag` | on, off | off | |
| `mqtt-connX-retry_interval_random_max` | 1-600 (saniye) | 120 | **Fleet DOS önleme** |
| `mqtt-connX-ping_interval` | 1-300 (saniye) | 30 | Keepalive |
| `mqtt-connX-reset_now` | (set) | – | Ayarları uygular |
| `mqtt-connX-reset_required` | yes, no | no | get-only |
| `mqtt-restore_defaults` | (set) | – | Sadece MQTT ayarlarını sıfırlar |
| `mqtt-logging-max_entries` | 0-10000 | 500 | 0 = log yok |
| `device-zuid` | – | – | Benzersiz ID = client ID |

Herhangi bir MQTT ayarı değişince **reset gerekir**: `{}{"mqtt-conn1-reset_now":"yes"}`. Proxy arkasında ise `ip-firewall-proxy` ve `ip-firewall-authentication-add/remove/entries` kullanılır.

**Uyku davranışı:** Bazı mobil yazıcılar uykuda broker'dan kopar ve uyanınca yeniden bağlanır; **MQTT üzerinden uykudan uyandırma yoktur** (batarya tasarrufu). `power.wake.radio`, `power.sleep.enable`, `power.sleep.timeout` ile yönetilir.

---

### 4. MQTT Üzerinden SGD Gönderme ve Durum/Alarm Alma

**SGD gönderme — `settings` metodu** (`command` topic'e publish):
```json
{"method":"settings","id":85,"params":{
 "mqtt-conn2-server_address":"mqtts://zebra.com/mqtt",
 "appl-name":null, "rtc":null}}
```
`null` = get, string değer = set. Bir grup istenirse (ör. `rtc`) alt değerler nesne olarak döner. Tüm set değerleri **string** olmalıdır.

**Command metotları (yönetim fonksiyonları — ZPL yazdırma YOK):**

| İşlev | Method | SGD |
|---|---|---|
| Sertifika güncelleme | `provisioning-generate_csr`, `provisioning-place_cert`, `file-download` | – |
| Firmware güncelleme | `file-download` (type 1) + `file-apply_firmware` | – |
| Ayar oku/yaz | `settings` | (ZPL Programming Guide) |
| Test sayfası bas | `settings` | `device-print_2key` |
| Log erişimi | `settings` | `device-syslog-entries` |
| Yazıcıyı resetle | `settings` | `device-reset` |
| Fabrika ayarı | `settings` | `device-restore_defaults`=`"all"` |
| Dosya sil | `settings` | `file-delete` |
| Alert yapılandırma | `settings` | `alerts-add` / `alerts-configured` |

**Firmware güncelleme akışı:** `file-download` (type=1, HTTPS URL, SHA-256 `digest`, `size`, opsiyonel `ca_file`) → tamamlanınca `file-download_complete` notification → `file-apply_firmware` (aynı `digest`). Download timeout tipik **2 dakika**, aynı anda tek dosya indirilir.

**Alarm/durum alma — iki yol:**

1. **`notification` topic (asenkron alert push):** Yazıcı `alerts-add` ile MQTT hedefine yönlendirilir:
   ```
   {}{"alerts.add":"HEAD OPEN,MQTT,Y,Y,1,,N,"}
   ```
   Format: `condition,destination,set,clear,destination_address,port,quelling,SGD_name`. **MQTT için `destination_address` = bağlantı numarasıdır (1 veya 2)**, IP değil. Gelen bildirim:
   ```json
   {"method":"alert","params":{
    "condition_id":"HEAD OPEN","condition_state":"SET",
    "type_id":"ERROR","time_stamp":"2021-01-03 19:27:56"}}
   ```
   `condition_state` = `SET`/`CLEAR`; `type_id` = `ERROR`/`ALERT`/`WARNING`; `time_stamp` formatı `YYYY-MM-DD HH:MM:SS`. **Önemli:** alert'ler **çevrimdışıyken kuyruğa alınmaz** (yalnızca bağlantı aktifken oluşan state değişimleri) ve **hiçbir dile çevrilmez** (daima İngilizce). Desteklenen ~50 condition arasında `PAPER OUT`, `RIBBON OUT`, `HEAD TOO HOT`, `HEAD OPEN`, `CUTTER JAMMED`, `MEDIA LOW`, `RIBBON LOW`, `BATTERY LOW`, `PQ JOB COMPLETED`, `CLEAN PRINTHEAD` vb. bulunur. `POWER ON`, `COLD START`, `SHUTTING DOWN`, `RESTARTING` alert'leri gönderilmez (işlevleri `connected` topic tarafından karşılanır).

2. **`connected` topic + LWT (presence):** retain=true olduğundan yeni subscribe olan istemci anında son durumu görür; yazıcı beklenmedik şekilde koparsa broker LWT ile `connected:false` yayınlar. Bu, **polling olmadan** açık/kapalı/online-offline tespiti sağlar.

3. **`alerts.send_current_status_alerts`** ile anlık tüm mevcut durum alert'leri talep edilebilir: `"MQTT,1"`.

**Diğer notification metotları:** `file-download_complete`, `file-apply_firmware_failure`, `csr_ready`, `error`.

---

### 5. Weblink (WebSocket) vs MQTT Karşılaştırması

Weblink de push tabanlıdır ama teknik olarak MQTT'den tamamen farklıdır. Kaynak: [Weblink/WebSocket Endpoint Configuration Application Note (Rev 1.0, 6/29/2015)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/application-notes/appnotes-creating-weblink-endpoint-rev1-english.pdf).

Weblink akışı: yazıcı **outbound HTTPS WebSocket** (RFC 6455, **sadece binary frame**; `Sec-WebSocket-Protocol: v1.weblink.zebra.com`) açar → **Main channel**'dan JSON "Zebra Discovery Packet" (`discovery_b64`) gönderir → Main channel üzerinden alt kanal açılır:
- `{"open":"v1.raw.zebra.com"}` → **Raw channel** ≈ TCP 9100: **ZPL/CPCL/SGD kabul eder → YAZDIRMA yapılır.**
- `{"open":"v1.config.zebra.com"}` → **Config channel** ≈ TCP 9200: yalnızca JSON SGD (`{}{"device.friendly_name":null}`).
- Alert'ler: `{"configure_alert":"HEAD OPEN,SDK,Y,Y,,,N"}`, Main channel üzerinden gelir (`^SX`/`alerts.add` formatı).
- **PING/PONG:** yazıcı ~**60 saniyede bir PING** yollar; 3 başarısız PONG → kopar ve yeniden bağlanır.
- Kendi sunucunuzu kurarken sunucu sertifikasının **Zebra Certificate Authority tarafından imzalanması** gerekir (softpm@zebra.com); TLS v1.x, cipher `TLS_RSA_WITH_AES_128_CBC_SHA` / `TLS_RSA_WITH_AES_256_CBC_SHA`. Upgrade yanıtında `Content-Length: 0` şart.
- Ayarlar: `weblink.enable`, `weblink.ip.conn1.location` / `conn2.location`, `weblink.ip.conn[1|2].num_connections`, `weblink.ip.conn[1|2].authentication.entries`. Cloud Connect için location = `https://savanna-device.zpc.zebra.com/weblink/connect`.

| Kriter | Weblink / Cloud Connect | Native MQTT |
|---|---|---|
| Taşıma | WebSocket over HTTPS (RFC 6455, binary) | MQTT v3.1.1 over TLS (MQTTS) |
| Port | 443 / 8443 (HTTPS) | 8883 (varsayılan) |
| Model | Point-to-point (yazıcı → WebSocket sunucusu) | Pub/Sub (yazıcı → broker) |
| **Yazdırma** | **Evet** (raw channel, ZPL/CPCL) | **Hayır** (yalnızca yönetim) |
| Konfigürasyon | Evet (config channel, JSON SGD) | Evet (`settings` metodu) |
| Alert push | Evet (Main channel) | Evet (`notification` topic) |
| Sertifika modeli | Self-host'ta sunucu cert'i **Zebra CA imzalı** olmalı | Standart TLS; opsiyonel mutual-TLS client cert |
| Keepalive | PING ~60 sn (3 fail → kopar) | `ping_interval` varsayılan 30 sn |
| Bağlantı sayısı | 2 (`conn1`/`conn2`) | 2 (`conn1`/`conn2`) |
| Fan-in kolaylığı | Sunucu her yazıcı bağlantısını ayrı yönetir | Broker doğal fan-in; wildcard subscribe |

**Özet seçim:** Hem **yazdırma hem yönetim** tek kanaldan gerekiyorsa Weblink/Cloud Connect. Yalnızca **fleet yönetimi/telemetri** ve standart broker ekosistemi (SOTI Connect, HiveMQ, EMQX, AWS IoT Core, Azure IoT Hub) isteniyorsa MQTT daha uygundur.

---

### 6. 432+ Cihaz İçin Ölçeklenebilir Push Mimarisi (Tasarım Çıkarımları)

Aşağıdaki mimari, resmi ayarların ölçekleme sonuçlarına dayanır; broker boyutlandırma için kesin Zebra sayısı yayınlanmamıştır (bkz. gaps).

**Fan-in modeli:** 432 yazıcının hepsi **outbound MQTTS/8883** ile tek (veya HA cluster) broker'a bağlanır → yazıcı tarafında **inbound firewall kuralı/NAT gerekmez** (SNMP polling'in aksine). Yönetim uygulaması broker'da wildcard ile subscribe olur:
- `zebra/+/connected` → tüm filonun online/offline presence'ı (retain + LWT sayesinde anlık)
- `zebra/+/notification` → tüm alert'ler
- `zebra/+/response` → komut yanıtları

**Thundering-herd / DOS koruması:** `mqtt-connX-retry_interval_random_max` (1-600 sn, varsayılan **120**) tam olarak *"bir filonun ağ kesintisi sonrası hepsinin aynı anda tek broker'a bağlanıp DOS oluşturmasını önlemek"* için tasarlanmıştır. SOTI Connect enrollment örneğinde bu değer **10** olarak ayarlanır. Kaynak: [SOTI Connect — Enrolling Zebra MQTT Printers](https://soti.net/soticonnect/v2025.0/en/console/devices/enroll_zebra_mqtt_printer.html).

**QoS trade-off:** Varsayılan **QoS 2** (exactly-once) 4-way handshake ile en pahalı seviyedir; 432 cihaz × yoğun alert'te broker yükünü artırır. QoS 0 desteklenmediğinden, ölçekte **QoS 1** (at-least-once) makul bir denge olabilir (idempotent tüketici gerekir).

**Keepalive yükü:** `ping_interval` varsayılan **30 sn** → 432 kalıcı TLS oturumu × sık PINGREQ. Kritik olmayan senaryolarda artırılarak broker CPU/soket yükü azaltılabilir (max 300 sn).

**Oturum durumu:** `clean_session_flag` varsayılan **off** → broker her yazıcı için oturum/subscription'ları saklar; büyük filoda broker'ın persistent-session depolamasını boyutlandırın.

**SOTI Connect referans mimarisi:** Yazıcılar SOTI'nin MQTT broker'ına (`mqtts://MQTTSERVER:8883`) bağlanır; enrollment tipik komut dizisi:
```
{"mqtt.conn1.qos":"2","mqtt.conn1.retry_interval_random_max":"10","mqtt.enable":"on"}
{"mqtt.conn1.tenant_id":"zebra","mqtt.conn1.server_address":"mqtts://MQTTSERVER:8883"}
{"mqtt.conn1.reset_now":"on"}
```
Ayrıca **NTP zorunludur** (`ip.ntp.enable=on`, `ip.ntp.servers=...`) çünkü TLS sertifika doğrulaması yazıcıdaki saatin doğru olmasını gerektirir (aksi halde CSR/cert hatası kodu 153: "not valid for time on printer").

**Kaba broker boyutlandırma (çıkarım):** 432 kalıcı TLS bağlantısı, her biri 1 subscribe + 3 publish topic. Bu yük, HiveMQ/EMQX/Mosquitto/AWS IoT Core/Azure IoT Hub gibi standart broker'lar için düşük-orta seviyededir; tek broker instance yeterli olur, üretimde HA için cluster önerilir. `device-zuid` = MQTT client ID benzersizliğini garanti eder (çakışma yok).

**Sınırlama:** Alert'ler çevrimdışıyken kuyruğa alınmadığından, kesinti anındaki olaylar kaybolur; kalıcı denetim için düzenli `alerts.send_current_status_alerts` ile durum senkronizasyonu veya `connected`/LWT ile presence takibi tasarıma eklenmelidir.


---

## Kaynaklar

- [Zebra MQTT API Guide P1129119-01EN (23 Dec 2024, tam metin okundu)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/mqtt-api-guide-en.pdf)
- [Weblink / WebSocket Endpoint Configuration Application Note (Rev 1.0)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/application-notes/appnotes-creating-weblink-endpoint-rev1-english.pdf)
- [Weblink / WebSocket Endpoint Configuration (techdocs Link-OS 2-13)](https://techdocs.zebra.com/link-os/2-13/webservices/content/Weblink%20WebSocket%20Endpoint%20Configuration.pdf)
- [Cloud Connect (Weblink) | Zebra](https://www.zebra.com/ap/en/software/printer-software/cloud-connect.html)
- [Does our Zebra Printers support MQTT Protocol (Zebra Support)](https://support-new.zebra.com/article/Does-our-Zebra-Printers-support-MQTT-Protocol)
- [Any documentation on mqtt for printers? (Zebra Developer Portal forum)](https://developer.zebra.com/content/any-documentation-mqtt-printers)
- [mqtt.conn[1|2].retry_interval_random_max (SGD reference)](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-sgd-commands-from-a-to-d/r-sgd-mqtt-conn1-retry_interval_random_max.html)
- [Configure the MQTT Server Settings (Zebra Printer Setup Utility)](https://docs.zebra.com/us/en/printers/software/mpsu-android/c-xpsu-remote-server-settings/t-xpsu-configuring-the-mqtt-connections.html)
- [SOTI Connect v2025.0 — Enrolling Zebra MQTT Printers](https://soti.net/soticonnect/v2025.0/en/console/devices/enroll_zebra_mqtt_printer.html)
- [Zebra IoT Connector — Connect Fixed Readers to MQTT Broker (RFID, karşılaştırma için)](https://zebradevs.github.io/rfid-ziotc-docs/other_cloud_support/MQTT/index.html)
- [weblink.ip.conn[1|2].location (SGD reference)](https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/weblink-ip-conn-1-2-location.html)
- [Enabling or Disabling MQTT (Zebra Support 000031142)](https://support.zebra.com/article/000031142)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 12
>
> **Doğrulanamayan / eksik noktalar:**
>  - Zebra, 432+ cihaz için resmi bir MQTT broker boyutlandırma/eşzamanlı bağlantı limiti sayısı yayınlamıyor; bu bölümdeki broker sizing ve QoS 1'e düşürme önerileri resmi ölçüm değil tasarım çıkarımıdır.
>  - SOTI Connect'in kendi gömülü bir MQTT broker'ı mı sağladığı yoksa harici broker mı gerektirdiği, okunabilir resmi bir sayfadan birebir doğrulanamadı (SOTI brochure PDF görüntü tabanlıydı; enrollment sayfası harici 'MQTTSERVER' FQDN'ine işaret ediyor).
>  - Zebra'nın 'Does our Zebra Printers support MQTT Protocol' ve MQTT log destek makaleleri canlı olarak yüklenemedi (supportcommunity.zebra.com -> support.zebra.com'a 301 yönlendiriyor); 'yazdırma için kullanılamaz' ifadesi arama snippet'inden iki kez birebir doğrulandı ama makale sayfası doğrudan okunamadı.
>  - MQTT model listesi Aralık 2024 kılavuzuna (v6.7 dönemi) dayanır; Link-OS v7.0 sonrası eklenen olası yeni modeller v7.0 release notes'tan tam doğrulanmadı.
>  - docs.zebra.com'daki alerts.add ve weblink.ip.conn location gibi bazı SGD referans sayfaları JavaScript ile render edilen SPA olduğundan doğrudan okunamadı; alerts.add sözdizimi ve Weblink ayarları MQTT API Guide ve Weblink application note'tan doğrulandı.
>  - mqtt_api_version şu an 1; ileride firmware ile değişebilir (kılavuz belirtiyor) — güncel en yüksek sürüm cihaz üzerinde teyit gerektirir.
