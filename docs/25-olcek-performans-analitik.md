[← Dökümantasyon indeksi](index.md)

## Ölçek/Performans Mimarisi ve Analitik (2. Tur Derin Araştırma)

Bu bölüm; büyük filolarda (432+ ve binlerce cihaz) **SNMP polling vs Weblink push** yük modelini, **PPME** sunucu kapasite ve bağlantı limitlerini, **kademeli (canary) firmware rollout** stratejisini, ve **odometer.\* / power.\* / head.\*** tabanlı analitik + **VisibilityIQ Foresight** metriklerini resmi Zebra kaynaklarından birebir alıntılarla ele alır.

---

### 1. Ölçek: SNMP Polling Yükü vs Weblink Push

#### 1.1 Weblink push mimarisi (olay-güdümlü, çıkış-yönlü)
Link-OS yazıcı, sunucuya **kendisi bağlanır** (outbound). Bağlantı `RFC 6455` uyumlu bir **WebSocket** olup **yalnızca Binary frame** destekler; text frame gelirse bağlantı `1003` koduyla kapatılır. Yalnızca **HTTPS/TLS** (`TLS v1.x`) üzerinden çalışır ve `Host: your-host:8443`, `Sec-WebSocket-Protocol: v1.weblink.zebra.com`, `Sec-WebSocket-Version: 13` ile el sıkışır (kaynak: Weblink/WebSocket Endpoint Configuration App Note).

Kanal modeli:
- **Main channel**: bağlanınca yazıcı **Zebra Discovery Packet**'i JSON olarak gönderir (`{"discovery_b64":"..."}` — config, OS sürümü, durum). **Unsolicited alerts (push uyarılar) Main channel üzerinden** gelir.
- Main channel ile iki alt kanal açılır: **Raw channel** (`{"open":"v1.raw.zebra.com"}`, TCP `9100`'e benzer; ZPL/CPCL/SGD kabul eder) ve **Configuration channel** (`{"open":"v1.config.zebra.com"}`, TCP `9200`'e benzer; **yalnızca JSON-format SGD**).
- Her kanal açma isteği **yeni bir bağlantı** açar; her kanalın bir `channel_id`'si vardır.

İki ayrı sunucuya paralel bağlantı için iki Weblink vardır: `weblink.ip.conn1` ve `weblink.ip.conn2` (`weblink.ip.conn[1|2].location`).

**Ölçek açısından önemi:** Push modelinde sunucu her cihazı tek tek yoklamaz; yazıcı olay çıktıkça (alert/durum) veri iter ve yalnızca **outbound 8443** açık olması yeter (NAT/firewall arkasındaki binlerce yazıcı için kritik avantaj). Yük, yoklama sayısıyla değil **olay frekansıyla** ölçeklenir.

#### 1.2 SNMP polling yükü (yoklama-güdümlü, giriş-yönlü)
SNMP'de yönetim sunucusu **her yazıcıyı ayrı ayrı** yoklar: sorgular **UDP 161**, trap'ler **UDP 162** üzerinden. Link-OS/Print DNA yazıcılar enterprise OID kökü **`1.3.6.1.4.1.10642`**, eski ZebraNet Print Server ise **`1.3.6.1.4.1.683`** kullanır (kaynak: Zebra Support Community / ServiceNow/Lansweeper toplulukları). Yazıcının kendi alert altyapısında varsayılan SNMP hedefi trap portu 162'dir; `alerts.configured` default değeri birebir:

```
"COLD START,SNMP,Y,N,255.255.255.255,162,N"
```

**Ölçek açısından önemi:** N yazıcı için sunucu tarafı yoklama trafiği ve zamanlaması ~doğrusal büyür (N ayrı UDP round-trip), her cihaz alt-ağdan **erişilebilir** olmalı, ve poll aralığı ile tazelik/yük dengesi elle ayarlanır. 432+ / binlerce cihazda push (Weblink) modeli, poll modeline göre hem sunucu yükü hem firewall/erişim topolojisi açısından belirgin şekilde daha iyi ölçeklenir.

> **Önemli kısıt:** Yazıcıda **tek bir print engine** vardır ve TCP, Weblink, USB, Bluetooth bağlantıları bunu **first-come-first-served** paylaşır (kaynak: Developer Portal — Concurrent TCP and Weblink connections).

#### 1.3 Bağlantı limitleri (birebir değerler)

| Ayar / Limit | Değer | Kaynak |
|---|---|---|
| `weblink.ip.conn[1|2].maximum_simultaneous_connections` | Aralık **`1-100`**, default **`"10"`** | ZPL/SGD PG |
| `weblink.ip.conn[1|2].num_connections` | Kurulu (established) bağlantı sayısını raporlar (getvar) | ZPL/SGD PG |
| JSON config eşzamanlı bağlantı | **"Up to eight connections are allowed"** (TCP `9200`); JSON komutları yazıcı **basarken de** çalışır | ZPL/SGD PG (JSON bölümü) |
| Weblink kanal sayısı | 2 sunucu (`conn1`,`conn2`); her biri Main + Raw + Config kanalları açabilir | Weblink App Note |

`maximum_simultaneous_connections` set örneği (birebir):
```
! U1 setvar "weblink.ip.conn1.maximum_simultaneous_connections" "3"
```
Not: `^JUF, ^JUS, ^JUN, ^JUA, and device.restore_defaults` bu ayarı **etkilemez**.

JSON portu davranışı (birebir): *"If you connect to port 9200, the printer ONLY accepts JSON commands. CPCL, SGD, ZPL, and other command languages are not supported."* Port `ip.port_json_config` ile değiştirilebilir/kapatılabilir.

#### 1.4 PPME sunucu kapasitesi ve limitleri
PPME, yazıcı↔sunucu bağlantısında **Weblink push** kullanır: yazıcılar **incoming port 8443**'e bağlanır (client/tarayıcı ise **443**). İlk kurulum/yönlendirme için yazıcı **TCP 9200** üzerinden PPME'ye bağlanacak şekilde ayarlanır; keşif **UDP 4201**; ilk config TCP `9100/9200/6101`; lisans için `zebratechnologies.prod.sentinelcloud.com:443`.

**Kapasite modeli:** PPME'de dökümante edilmiş sabit bir "sunucu başına maksimum yazıcı" donanım tavanı yoktur; kapasite **lisans adedine** bağlıdır. Birebir: *"The printer quantity associated with the license controls the maximum number of concurrent printer connections (manageable printers). When the maximum connection count is reached, further connection attempts from printers will be denied. All PPME admins will receive an e-mail notification."* Trial/Demo **up to 7K printers** destekler; "Configure Settings from CSV" işlemi **up to 7000 printers (rows)** ve **maximum of 30 SGD values per printer (columns)** ile sınırlıdır.

**Sunucu gereksinimleri (Installation Guide, en güncel):**

| | Minimum | Recommended |
|---|---|---|
| CPU cores | **8** | **8** |
| RAM | **16 GB** | **32 GB** |
| Disk | 50 GB | 100 GB |
| Analytics / Battery Management etkinse | — | **up to 1TB disk** |

> Not: Best Practices PDF'i CPU'yu "4 (minimum) / 8 (recommended), 16GB RAM" olarak, Fact Sheet ise "8 core 64-bit" olarak verir — bunlar farklı doküman/sürüm revizyonlarıdır; Installation Guide değerleri en güncelidir. Yazıcı tarafı: bağlanmak için **Link-OS 5.0+**, sertifika yönetimi **6.0+**, SGD escape **6.6+**, IPv6 **7.0+**.

---

### 2. Kademeli / Canary Firmware Rollout Stratejisi

Zebra dokümanlarında "canary" terimi geçmez; ancak PPME'nin sağladığı primitiflerle kademeli rollout kurulur:

1. **Önce sunucuya yükle:** *"It is recommended that you first upload the firmware to the server before sending it to your printers."* (ağ trafiğini ve indirme çakışmalarını azaltır).
2. **Küçük pilot (canary) grupta test et:** Best Practice olarak Zebra, yeni özellik/akışların *"a small number of printers in a test environment before moving the solution into a production environment"* ile denenmesini önerir.
3. **Tag/Group ile dalga (wave) segmentasyonu:** Printer listesi Tags, Model, Link-OS version, Printhead Width, DPI, Media type gibi filtrelerle bölünür; Scheduled Discovery + auto-tag ile gruplar önceden hazırlanır. Böylece "canary → %10 → %50 → tümü" dalgaları tag bazlı hedeflenir.
4. **Zamanlama (scheduling):** *"Schedule printers to update when the printer is powered up and visible on the network, or pick a time and date"* ve Best Practice *"Schedule OS updates when they are not disruptive to production activities."*
5. **Rollout maliyeti/etkisi:** OS imajı **20 MB–52 MB**; güncelleme sırasında yazıcı **baskı yapamaz** ve son adımda **reset** olur; **ağ trafiği artar**. Bu nedenle dalgalar vardiya dışına planlanır. Offline yazıcılarda işlemler **queue**'ya alınır (onay bildirimi verilmez).
6. **Doğrulama:** Her dalga sonrası Operation Log ve `appl.name`/firmware sürüm filtresi ile başarı doğrulanır; sorun çıkarsa sonraki dalga durdurulur (canary gate).

> Not: PPME'de "downgrade" önerilmez (*"Downgrading to an earlier version of PPME is not recommended"*), dolayısıyla firmware geri-alma stratejisi önceki imajı yeniden dağıtmak üzerine kurulmalıdır.

---

### 3. Analitik: Sarf, Printhead ve Pil (Öngörücü Bakım)

#### 3.1 Sarf takibi — `odometer.*` SGD komutları (birebir)

| SGD | Ne ölçer | Reset? | Örnek çıktı |
|---|---|---|---|
| `odometer.total_label_count` | Yazıcı ömrü boyunca basılan toplam etiket (form feed / calibration hariç) | Hayır | `"31084"` |
| `odometer.total_print_length` | Ömür boyu tüm media hareketi (backfeed dahil) | Hayır | `"8560 INCHES, 21744 CENTIMETERS"` |
| `odometer.net_media_length` | Kullanılan net media (yalnız cartridge/continuous) | — | `"9492 INCHES, 24111 CENTIMETERS"` |
| `odometer.net_ribbon_length` | Kullanılan net ribbon (ileri-geri hareket dahil) | — | `"244 INCHES, 621 CENTIMETERS"` |
| `odometer.user_label_count` | Son set'ten beri etiket | Evet (`0`–`65000`, `~RO`) | `"7544"` |
| `odometer.user_label_count[1|2]` | İki bağımsız resetlenebilir sayaç | Evet (`0`–`4294967295`, `~RO`) | — |
| `odometer.media_marker_count` | Gap/black-mark sayımı (basılsın basılmasın) — **non-resettable** | Hayır | — |
| `odometer.media_marker_count1` / `count2` | Resetlenebilir marker sayaçları | Evet | — |
| `odometer.headclean` | Son temizlikten beri geçen media (inch+cm) | Evet (`"0"`) | `"1489 INCHES, 3784 CENTIMETERS"` |
| `odometer.headnew` | Son printhead değişiminden beri geçen media | Evet (`"0"`) | `"1489 INCHES, 3784 CENTIMETERS"` |
| `odometer.latch_open_count` | Printhead latch açılma sayısı | `0`–`4294967295` | — |
| `odometer.retracts_count` | Etiket geri-çekme sayısı | Evet (`"0"`) | — |
| `odometer.total_cuts` / `user_total_cuts` | Kesici (cutter) kesim sayısı | — | integer |
| `odometer.rfid.valid_resettable` / `void_resettable` | RFID valid/void etiket sayacı | Evet (`"0"`) | — |
| `odometer.label_dot_length` | Son etiketin dot cinsinden uzunluğu | — | `"500"` |

**Label/ribbon tüketimi analitiği:** Filo genelinde `odometer.total_label_count` (etiket adedi) ve `odometer.net_ribbon_length` / `odometer.net_media_length` (sarf uzunluğu) periyodik toplanarak **media/ribbon replenishment** ve **cost-per-label** hesapları türetilir. PPME bu değerleri "Odometer" sekmesinde gösterir (label printers: User Label Count, User Label Count 1/2, **Total Label Count — cannot be reset by the user**) ve `allconfig` ile 6 saatte bir DB'ye yazar (bkz. §5).

#### 3.2 Printhead ömrü / element-out tespiti
`head.element_test` — tüm printhead elementlerinde test çalıştırır (birebir):
```
! U1 do  "head.element_test" ""      ; testi çalıştır
! U1 getvar "head.element_test"      ; son sonucu oku
```
Olası getvar yanıtları (birebir):
- `"Head Elements OK"` — tüm elementler geçti
- `"n, n..."` — testi geçemeyen elementlerin virgülle ayrılmış listesi (örn. `"75,309,456,778,779"`)
- `"Initialization Failed"` / `"Failed to Attach"` — test başlayamadı
- `"Please Run Test"` (default) / `"In Progress"`

Bakım eşikleri — `^MA` (Set Maintenance Alerts): format `^MAtype,print,printlabel_threshold,frequency,units`
- `R` = head replacement: birim **km**, aralık **0–150 km**, **default 50 km (1,968,500 inches)**
- `C` = head cleaning: birim **meters**, aralık **100–2000 m**, default `0` (off)
- Sorgu: `~HQMA` → `HEAD REPLACEMENT INTERVAL`, `HEAD CLEANING INTERVAL` vb.
- `head.latch` → `"ok"` (kapalı) / `"open"` (açık)

**Printhead rated life:** Zebra Printhead Maintenance Guide'a göre thermal printhead **~1 million inches** (düzgün bakımla) dayanır; temizlik aralığı **~1 million inches / 2 rolls of media & ribbon**. Öngörücü bakım kurgusu: `odometer.headnew` (element ömrü ilerleyişi) + `head.element_test` (element-out erken tespiti) + `odometer.headclean` (temizlik SLA'i) birleşimi.

**Alert koşulları (birebir, `alerts.conditions`):** `... HEAD ELEMENT BAD, ... CLEAN PRINTHEAD, MEDIA LOW, RIBBON LOW, REPLACE HEAD, BATTERY LOW, RFID ERROR ...` — bu koşullar Weblink Main channel üzerinden push edilebilir.

#### 3.3 Pil sağlığı / döngü — `power.*` SGD (birebir)

| SGD | Anlam | Değer aralığı |
|---|---|---|
| `power.cycle_count` | Şarj döngüsü sayısı (1 cycle = pack kapasitesinin **%80'i** deşarj + kısmi şarjların toplamı) | örn. `"77"` |
| `power.percent_health` | PP+ pil sağlığı = design capacity'nin yüzdesi | `"0"`–`"100"` (örn. `"90"`) |
| `power.remaining_capacity` | Kalan kapasite | `"0 mAh"`–`"65535 mAh"` |
| `power.current` | Anlık akım (+ şarj, − deşarj) | `-32768`–`32767 mA` |
| `power.voltage` | Anlık pil voltajı | integer |
| `power.temperature` | Pil sıcaklığı | — |
| `power.part_number` | Pil parça no (PP+) | `<=10` haneli string |
| `power.battery_replacement_cyclecount_threshold` | Değişim için cycle-count eşiği (SGD listelenmiş) | *(bu PG sürümünde aralık/default doğrulanamadı — gaps)* |

**Öngörücü bakım:** `power.cycle_count` + `power.percent_health` (`present_capacity / design_capacity`) eşik-tabanlı decommission kararını besler; PP+ (PowerPrecision+) pilleri "gas gauging" ile hassas sağlık verisi sağlar. PPME "Batteries" sekmesi: **Current Charge, Health (Good/Fair/Poor), Serial Number, Battery Name, Cycle Count (number of times charged), Manufacture Date, Charge History** (grafik). Batteries sekmesi için **Battery Monitoring + Printer Analytics ikisi birlikte** açık olmalı ve **~1TB storage** önerilir.

---

### 4. VisibilityIQ Foresight Metrikleri

Bulut tabanlı, **Powered by Zebra Savanna**; EMM/MDM + cihaz verisini birleştirir. Foresight, OneCare üzerine eklenir (Features Matrix'te Foresight'a özel printer raporları listelidir).

**Printer raporları:**
- **Printer Utilization** — *length printed* ve *labels printed*. Tanım (birebir): *"A utilized printer is one that prints at least 20 cm (8 in.) in length during any hour of the day. Otherwise, it is considered unutilized."* Grid kolonları: `Device SR No, Model, OS, Length Printed, Daily Average Length Printed, Labels Printed, Daily Average Labels Printed, Date/Time, Site Name, Hierarchy`. Kadans: **Length Printed hourly**, **Labels Printed once daily**. Kullanım: media replenishment planlama.
- **Printer Alerts** — 9 alert tipi (`Cutter Jammed, Head Cold, Head Element Bad, Head Open, Head Too Hot, Paper Out, Ribbon Out, Supply Too Hot, Cold start`); **Response Rate** (eşik içinde temizlenen % ) ve **Threshold Exceptions**.
- **Printer Setting Changes** ve **Printer Insights** (inventory + utilization + alerts + setting changes + battery tek sayfa).

**Utilization / TCO ilişkili metrikler:**
- **Device Utilization Score** (cihaz sayısı/tipi/kullanımı; "previous full day"), **Industry Rank**, **Devices in Use** (Max Usage vs Concurrent usage), **Minimum No. of Devices Required** (son 30 gün), **Under Utilized Devices**, **Utilization Right-Sizing** (sitelerarası yeniden dağıtım) — filo optimizasyonu ve TCO düşürme temelini kurar.
- **Support & Maintenance (TCO çekirdeği):** Contract Status, Case Lifecycle, Repair Lifecycle, **Repair Return Rate** (NTF/Damage, 12-month), Repair Repeat Rate (30 gün), Top Repair Metrics, On Time Delivery, LifeGuard Analytics.

**Pil / öngörücü:**
- **Battery Health Score** — faktörler: *battery discharge rate, charging cycles, battery age, temperature* ("previous full day").
- **Smart Battery Health** — inventory + health + **predicted remaining useful life** + replenishment raporu; güncel UG'ye göre **Zebra Link-OS yazıcılarını da** destekler (2021 Feature Matrix'te "Android only" görünür — sürümle genişlemiş). Tile eşikleri: Red **>10%** "Replace Now", Amber **5–10%**, Green **<5%**.
- **Critical Battery Events** — **≤30% charge** ile çalışan piller.
- **Proactive Battery Replacement (PBR)** — ek servis; eşik/aylık e-posta rapor otomasyonu.

> **cost-per-label / TCO uyarısı:** Resmi VIQ Foresight dokümanlarında **"cost per label"** veya **"TCO"** adıyla **isimlendirilmiş bir metrik bulunamadı**. Cost-per-label pratikte Printer Utilization (labels/length printed) × sarf birim maliyetiyle **türetilir**; TCO ise Repair Lifecycle / Return Rate / Contract Status + utilization verisinden dolaylı beslenir. Bu, gaps bölümünde işaretlenmiştir.

---

### 5. Pratik Kapasite-Planlama + Analitik Katman Tasarımı (Sentez)

- **Toplama modeli:** Push (Weblink) tercih et — sunucu polling yükü olmadan olay-güdümlü ölçeklenir; yalnızca outbound **8443** aç. SNMP'yi yalnızca push destekleyemeyen eski/3rd-party envanterde tut (UDP **161** poll, **162** trap, OID `1.3.6.1.4.1.10642`).
- **Bağlantı bütçesi:** Yazıcı başına `maximum_simultaneous_connections` default **10** (1–100); JSON config portu (9200) **8 eşzamanlı bağlantı**. Tek print engine paylaşımlı olduğundan agresif paralel kanal açmaktan kaçın.
- **PPME ölçek:** Kapasiteyi **lisans adedi** belirler; 8 core / 32 GB / analytics için **1 TB** ile boyutlandır. **7000** pratik referans noktası (trial ve CSV limiti). Binlerce cihaz için birden fazla PPME instance / lisans segmentasyonu planla; her yazıcı analytics'i `allconfig` ile toplanır ve DB'ye **online sayfa açılışında + yazıcı bağlanınca + 6 saatte bir** yazılır; VIQ tarafında skorlar **günlük (previous full day)** tazelenir, Length Printed saatlik.
- **Analitik katman:** Katman-1 gerçek-zaman durum/alert (Weblink push: HEAD ELEMENT BAD, MEDIA/RIBBON LOW, REPLACE HEAD, BATTERY LOW). Katman-2 sarf/ömür telemetrisi (`odometer.*`, `power.*`, `head.element_test`) periyodik toplanır. Katman-3 filo BI (VIQ Foresight: utilization right-sizing, battery health score, repair lifecycle → TCO). Öngörücü bakım eşikleri: printhead `^MA R` default **50 km ≈ 1.97M inch** (rated ~1M inch temizlikle), pil `power.percent_health` + `power.cycle_count`.

---

## Kaynaklar

- [PPME Version 4.3 User Guide (P1139840) — PDF](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/ppme-ug-en.pdf)
- [PPME Installation Guide — PDF](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/ppme-ig-en.pdf)
- [PPME Best Practices for Installation and Setup — PDF](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/ppme-best-practices-for-installation-and-setup-en.pdf)
- [PPME Fact Sheet — PDF](https://www.zebra.com/content/dam/zebra_dam/en/fact-sheet/ppme-fact-sheet-en-us.pdf)
- [ZPL II, ZBI 2, Set-Get-Do, Mirror, WML Programming Guide (P1134473-10EN) — PDF](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf)
- [Weblink / WebSocket Endpoint Configuration Application Note — techdocs.zebra.com PDF](https://techdocs.zebra.com/link-os/2-13/webservices/content/Weblink%20WebSocket%20Endpoint%20Configuration.pdf)
- [weblink.ip.conn[1|2].maximum_simultaneous_connections — docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/weblink-ip-conn-1-2-maximum_simultaneous_connections.html)
- [Concurrent TCP and Weblink connections to printer — developer.zebra.com](https://developer.zebra.com/content/concurrent-tcp-and-weblink-connections-printer)
- [head.element_test — docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-command-reference/head-element_test.html)
- [Printhead Maintenance Guide — zebra.com PDF](https://www.zebra.com/content/dam/zebra_new_ia/en-us/knowledge-articles-community/000013861/Printhead%20Maintenance%20Guide%201130_Final.pdf)
- [VisibilityIQ Foresight and OneCare User Guide — PDF](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/product/visibility-iq-foresight-guide-user-en-us.pdf)
- [Zebra VisibilityIQ Features At-A-Glance Matrix — PDF](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/presentation/001/visibilityiq-feature-matrix.pdf)
- [VisibilityIQ Foresight Brochure — PDF](https://www.zebra.com/content/dam/zebra_new_ia/en-us/solutions-verticals/services/support-and-visibility-services/visibilityiq/brochure/visibilityiq-brochure-en-us.pdf)
- [Setting Up ZebraNet Printer Alerts for SNMP, Email, TCP, UDP or Serial — Zebra Support Community](https://supportcommunity.zebra.com/s/article/Setting-Up-ZebraNet-Printer-Alerts-for-SNMP-Email-TCP-UDP-or-a-Serial-port?language=en_US)
- [Configuring Printhead Element Out Detection — Zebra Support Community](https://supportcommunity.zebra.com/s/article/Configuring-Printhead-Element-Out-Detection?language=en_US)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 15
>
> **Doğrulanamayan / eksik noktalar:**
>  - PPME'de 'sunucu başına maksimum yazıcı' için dökümante edilmiş sabit bir donanım tavanı yok; kapasite lisans adedine bağlı. 8 core/32GB/1TB ile kaç bin yazıcının pratikte yönetilebileceğine dair Zebra'nın resmi bir benchmark/sizing tablosu bulunamadı.
>  - VisibilityIQ Foresight'ta 'cost per label' veya 'TCO' adıyla isimlendirilmiş bir metrik/rapor resmi dokümanlarda bulunamadı; bu değerler Printer Utilization + Repair/Contract verisinden türetilir. Doğrulama cihaz/tenant erişimi gerektirir.
>  - power.battery_replacement_cyclecount_threshold SGD'si komut listesinde ve support tablolarında görünüyor ancak elde edilen ZPL PG sürümünde tam tanım (değer aralığı/default) bulunamadı.
>  - Weblink push vs SNMP polling için Zebra'nın yayınladığı nicel bir ölçek/performans karşılaştırma dokümanı (örn. N cihazda CPU/ağ yükü) bulunamadı; bu bölümdeki ölçek sentezi resmi teknik gerçeklere dayalı çıkarımdır.
>  - SNMP OID kökleri (10642 / 683) ve port bilgileri kısmen Zebra Support Community/3rd-party topluluk kaynaklarından; tam ZebraNet MIB OID ağacının resmi PDF'i bu turda birebir çekilemedi (developer.zebra.com WebFetch'e 403 döndü).
>  - PPME'de resmi 'canary/staged rollout' iş akışı adıyla dökümante bir özellik yok; strateji tag/group + scheduling + 'test on small number' best-practice primitiflerinden sentezlendi. Firmware rollback için resmi bir prosedür bulunamadı.
