[← Dökümantasyon indeksi](index.md)

# Zebra ZQ630 Plus Filo Yönetimi — Mimari Değerlendirme ve Öneri (2. Tur)

> **Bu belge bir mimari *değerlendirmedir*, kesin/tek bir dayatma değildir.** Aşağıdaki seçenekler (doğrudan / bulut / hibrit) artı-eksileriyle karşılaştırılır ve tanımlı senaryo için *gerekçeli bir öneri* verilir. Farklı koşullarda başka bir seçenek daha uygun olabilir; nihai karar proje ekibinindir. Karşılaştırma matrisi §1.5'tedir.
>
> Kapsam: ~432 adet Zebra ZQ630 Plus (mobil, WiFi, batarya) yazıcı; mağaza LAN'larına dağıtık; MDM firması kendi yönetim backend'ini kuruyor. Ufukta EU RED / Advanced Security Mode (Türkiye kapsam içinde). Bu belge 2. tur doğrulanmış bulgulara dayanır.

---

## 1. KİLİT MİMARİ KARAR: Doğrudan mı, Zebra-Bulut mu, Hibrit mi?

### 1.1 Kısa Cevap (bu senaryo için öneri)

> Not: Aşağıdaki "önerilir" ifadeleri, tanımlı senaryo (mobil + WiFi + NAT-arkası + EU RED ufku) içindir; genel bir kural değildir.

**HİBRİT — ama "push-merkezli hibrit".** Sürekli yönetim/izleme için birincil kanal, yazıcının **dışa-doğru (outbound) başlattığı MQTTS (8883)** olmalı; ikincil olarak firmware/profil/sertifika için **Weblink (outbound 443/8443, MDM'in kendi on-prem PPME'si veya kendi Weblink sunucusu)** kullanılmalı. **Doğrudan cihaz erişimi (SNMP 161 / 6101 / 9100 / 9200)** yalnızca kontrollü bir **staging/onboarding ağında** kullanılmalı, mağaza sahasında sürekli yönetim omurgası olmamalı. **Saf Zebra-bulut (ZDS/VisibilityIQ)** tek başına yeterli değildir; yalnızca opsiyonel push/okuma yedeği olarak konumlandırılmalı.

### 1.2 Neden bu fleet için push-merkezli?

Bu karar, fleet'in üç somut özelliğinden doğrudan çıkar:

1. **Mobil + WiFi + batarya**: Cihazlar roaming yapar, uyur, IP'leri dinamik/değişken olur, gün içinde saatlerce erişilemez olabilir. SNMP polling (MDM → cihaz) bu topolojide **inbound erişilebilirlik** varsayar; mağaza LAN'ında NAT/firewall arkasındaki 432 gezici cihaza dışarıdan ulaşmak kırılgandır. MQTT/Weblink ise **cihaz → sunucu** yönünde outbound bağlanır, NAT/firewall'u doğal olarak aşar, dinamik IP sorununu ortadan kaldırır.
2. **Presence tespiti pollingsiz**: MQTT `connected` topic'i `retain=true` + LWT ile çalışır; cihaz koparsa broker `connected:false` yayınlar. 432 cihazın canlılığını SNMP taraması olmadan gerçek-zamanlı öğrenmek, ölçekte tek doğru desen.
3. **EU RED / güvenlik trendi**: 1 Ağustos 2025 sonrası AB yazıcılarında Advanced Security Mode fabrika varsayılanıdır ve `ftp/http/tcp/udp/snmp` gibi servisleri **kapatır**; sadece `bluetooth/internal_wired/ip.discovery/ip.ipp/ip.tls` açık kalır. Yani **doğrudan SNMP/9100 omurgası, gelecekteki cihazlarda varsayılan olarak kapalı gelecek**. Push kanalları (MQTTS/Weblink over TLS) bu trendle uyumludur; SNMP omurgası ters yöndedir.

### 1.3 Neden saf bulut değil?

- PPME'de **programatik northbound REST/webhook API YOK** — MDM entegrasyonu UI/LDAP düzeyinde kalır; ürünleştirilebilir değil. (Ayrıca PPME on-premise'tir, "bulut" değildir.)
- **ZDS SendFileToPrinter tek yönlüdür** ("No Get/Retrieve"), spike arrest 5 çağrı/sn (yükseltilemez), Free Plan 100 çağrı/gün. Config gönderir ama okuma/audit yapamaz.
- **VisibilityIQ/OneCare API'leri SALT-OKUNUR** telemetridir ve OneCare servis sözleşmesi + Savanna app key gerektirir.
- Sonuç: Tam iki-yönlü yönetim (oku + firmware + sertifika) **cihaz/PPME/kendi-broker** gerektirir; Zebra bulut API'leri tek başına karşılamaz.

### 1.4 Hibridin teknik dayanağı (aynı anda iki kanal mümkün)

Bir Link-OS yazıcı **2 eşzamanlı Weblink** (`weblink.ip.conn1.location` + `conn2.location`) **ve 2 eşzamanlı MQTT** (conn1/conn2) bağlantısı destekler. Bu, "MDM'in kendi MQTT broker'ı + MDM'in kendi Weblink/PPME sunucusu"nu **aynı anda** çalıştırmayı mümkün kılar — önerilen hibridin temeli budur.

Önerilen kanal ataması:
- **MQTT conn1 → MDM broker** (izleme, alert, settings, config-drift, presence, provisioning CSR/cert, file-download firmware tetikleme).
- **Weblink conn1 → MDM'in on-prem PPME'si veya kendi Weblink sunucusu** (firmware imajı, profil/golden config uygulama, WLAN sertifika rotasyonu).
- conn2'ler ileride yük devretme / ikinci bölge / Zebra-bulut yedeği için rezerv.

> Not: MQTT **yazdırma yapmaz** (yalnız yönetim/config). Baskı yolu ayrı ele alınır (bkz. §2, Print-Path).

### 1.5 Karar Matrisi

| Kriter | (a) Doğrudan Cihaz (SNMP/9200/6101/9100) | (b) Zebra-Bulut (ZDS/VIQ/PPME-UI) | (c) HİBRİT (push-merkezli) — **ÖNERİLEN** |
|---|---|---|---|
| Mobil/dinamik IP & NAT arkası erişim | ✗ Inbound erişilebilirlik gerekir; kırılgan | ✓ Outbound | ✓ Outbound (MQTTS/Weblink) |
| Gerçek-zamanlı presence | ✗ Polling gerektirir | ~ VIQ gecikmeli | ✓ LWT ile anında |
| İki-yönlü tam yönetim (oku+firmware+cert) | ✓ (erişilebilirse) | ✗ ZDS tek-yön, VIQ salt-oku | ✓ MQTT oku/config + Weblink firmware/cert |
| Config drift / audit (allconfig okuma) | ✓ 9200 (maks 8 bağlantı) | ✗ | ✓ MQTT `settings` + PPME profil karşılaştırma |
| Firmware dağıtımı | ✓ Mirror/9100 | ~ ZDS 10MB/dosya, oran limitli | ✓ Weblink/PPME + MQTT `file-apply_firmware` |
| Sertifika yaşam döngüsü | ~ manuel | ✗ (ZDS sadece push) | ✓ MQTT CSR + PPME WLAN oto-yenileme |
| Programatik/ürünleştirilebilir backend | ~ ham protokol, çok iş | ✗ PPME'de API yok | ✓ Kendi broker + Savanna OAuth (yedek) |
| Ölçek (432, batarya-uyku) | ✗ Polling maliyeti yüksek | ~ | ✓ Event-driven, düşük yük |
| EU RED / ASM uyumu (gelecek) | ✗ SNMP/9100 varsayılan kapanacak | ~ | ✓ TLS/MQTTS/IPPS açık kalır |
| Kurulum/işletme karmaşıklığı | Orta | Düşük ama yetersiz | **Yüksek** (broker+PPME+PKI işletmek gerekir) |
| İlk onboarding (EU RED ilk-parola) | USB gerekir (darboğaz) | Çözmez | USB gerekir — staging ağında ele alınır |

Tek gerçek dezavantaj (c)'nin işletme karmaşıklığıdır (broker + PKI + PPME); fakat MDM zaten bir yönetim ürünü kurduğu için bu maliyet zaten üstlenilmesi gereken bir maliyettir.

---

## 2. YOL HARİTASI GÜNCELLEMESİ (2. tur içgörülerinin faz planına işlenmesi)

Aşağıdaki maddeler mevcut faz planına (Faz 0 keşif → Faz 1 izleme → Faz 2 komut/config → Faz 3 firmware → Faz 4 güvenlik → Faz 5 ölçek/analitik) **eklenecek somut iş kalemleridir**.

### Faz 0 — Keşif / Envanter / Onboarding (güncellenmiş)

- **Keşif çift-dal SNMP walk**: Discovery aşamasında hem `1.3.6.1.4.1.10642` (Link-OS) hem `1.3.6.1.4.1.683` (eski ZebraNet print-server) dallarını walk et; model ayrımını `zbrGeneralModel` (`...10642.1.1.0`) leaf'inden yap (sysObjectID model ayırt etmez).
- **EU RED ilk-parola darboğazı (kritik yol)**: 1 Ağustos 2025 sonrası cihazlar Protected/Advanced Security Mode ile gelir; **ilk parola (14-128 byte ASCII) + 4 haneli PIN yalnızca USB üzerinden set edilebilir; toplu/OTA çözüm YOK (FAQ Q15)**. 432 cihaz için bunu bir **fiziksel staging istasyonu** iş akışına bağla (cihaz başına USB kickstart betiği). Bunu Faz 0'ın ayrı bir "Cihaz Hazırlık" alt fazı yap.
- **Zero-touch'a en yakın onboarding**: Sahada yeniden onboarding için **`weblink.ip.conn1.location`** tek SGD değeri yeterlidir (Cloud Connect için `weblink.cloud_connect.enable "on"`). Not: `.connect` / `.configuration_key` **geçerli SGD değildir**, kullanma. Toplu için PPME **Scheduled Discovery** (UDP 4201) veya **Configure Settings from CSV** (identifier + 1-30 SGD kolonu, maks 7000 satır).
- **MQTT güvenlik dosyaları önceden bas**: Staging'de E:'ye `MQTT1_CA.NRD` (zorunlu) + mutual-TLS için `MQTT1_CERT.NRD`/`MQTT1_KEY.NRD` yükle (SHA-256+, RSA≥2048 / ECDSA P-256).
- **NTP zorunlu**: TLS sertifika zaman doğrulaması yazıcı saatine bağlıdır (hata 153); `ip.ntp.enable` staging'de aç ve mağaza NTP erişimini doğrula.

### Faz 1 — İzleme (SNMP polling → push'a taşı)

- **MQTT'yi birincil izleme kanalı yap**: MDM broker'a MQTTS 8883, QoS 2 (varsayılan), MQTT v3.1.1. Topic şeması `<tenant_id>/<device-zuid>/command` (sub), `.../connected|response|notification` (pub). `device-zuid` hem topic 2. seviyesi hem client ID'dir.
- **Alert yönlendirme MQTT'ye**: `alerts.add` ile örn. `HEAD OPEN,MQTT,Y,Y,1,,N,`. **Dikkat**: MQTT için `destination_address` IP değil bağlantı numarasıdır (1/2). Uyarı: cihaz çevrimdışıyken alert'ler **kuyruğa alınmaz**.
- **Reconnect fırtınası koruması**: `retry_interval_random_max` (1-600 sn, varsayılan 120) ayarla; 432 cihazın eşzamanlı yeniden bağlanma DOS'unu önler (referans: SOTI enrollment'ta 10 kullanır — filo boyutuna göre daha yüksek tut).
- **SNMP'yi yalnız yedek/staging'e indir**: RFC 3805 Printer MIB v2 + Host Resources MIB (vendor-agnostik) yalnız staging ağı ve legacy/çok-vendor durumları için sakla.

### Faz 2 — Komut / Config (config drift & audit)

- **Golden config baseline kuralı**: Baseline **yalnız `clone:true` VE `access:RW`** anahtarlardan kurulmalı. `allconfig` JSON'u (`{}{"allconfig":null}`) her ayarı value/type/range/clone/archive/access ile döndürür.
- **Drift tespiti iki yoldan**: (1) MQTT `settings` metoduyla periyodik oku + baseline'a diff; (2) PPME **Auto-Tag Policy** ("Remove Printer from Tag on Value Change" = drift sinyali).
- **Timeout ayarı**: `allcv`/`allconfig` büyük veri akışıdır; okuma timeout'unu **≥30 sn** yap. JSON port 9200 maks 8 eşzamanlı bağlantı — paralel okuma havuzunu buna göre boyutlandır.
- **Kalıcılaştırma**: config yazımlarını `^XA^JUS^XZ` ile kalıcı yap (aksi halde power-off'ta kaybolur).
- **MQTT boyut limitleri**: tek command isteği <32k byte; tek yanıt ≤500.000 byte. `allconfig` yanıtı büyükse **9200/HTTPS üzerinden çek**, MQTT'yi tetikleme/küçük ayarlar için kullan.

### Faz 3 — Firmware

- **Kanal**: Weblink/PPME profil akışı (firmware farkı varsa PPME profil uygulamasının 2. adımında güncellenir, 9. adımda reset). Alternatif: MQTT `file-download` (type1 firmware) + `file-apply_firmware`.
- **Firmware kilidi baseline**: Normalde `device.allow_firmware_downloads "no"`; kampanya sırasında tek-seferlik `allow-next-firmware-download` (JSON) ile aç.
- **Batarya farkındalığı**: Mobil/batarya cihazlarda firmware'i şarj eşiği + fırsat penceresine bağla (rollout'u batarya seviyesine göre kademelendir).

### Faz 4 — Güvenlik Sıkılaştırma (PrintSecure baseline)

- **PrintSecure kapatma baseline'ı** (mağaza cihazı): `ip.ftp.enable`, `ip.lpd.enable`, `ip.http.enable`, `ip.snmp.enable`, `ip.telnet.enable` (TCP 23, varsayılan **on**, telnet oturumundan kapatılamaz — SGD ile kapat), `ip.smtp.enable` → **off**. Açık kalanlar: MQTTS 8883, Weblink 443/8443, IPPS.
- **Protected Mode aç**: ilk parola boş string → yeni parola 14-128 byte ASCII; `device.protected_mode "on"`. Bu, `.NRD`/anahtar dosyalarının **içeriğinin geri okunamamasını** sağlar (E: kullanıcıya açıktır, koruma dosya içeriğinin retrieve edilememesindedir).
- **IPPS zorla**: `ip.ipp.mode "ipps"` (EMEA 1 Ağustos 2025 sonrası zaten varsayılan).
- **SNMPv3 (staging'de gerekiyorsa)**: önce Protected Mode, sonra `setup-snmpv3-user` (admin RW + monitor RO), auth SHA / priv AES.
- **Brute-force**: Link-OS 7.4.2 web login'de 3 hata sonrası 5 sn gecikme mevcut; `ip.http.admin_password` set et.
- **Allow-list + pinning**: `ip.firewall.whitelist_in` (maks 256 byte) ile broker/PPME IP'lerini beyaz listele. TLS/HTTPS/IPPS istemci doğrulaması **yapmaz** → MITM'e karşı **public-key pinning** uygula.
- **Weblink whitelist notu**: PPME Weblink bağlantısı yalnız Zebra-supplied sertifikayı kabul eder ve PPME sunucusu `ip.firewall.whitelist_in`'de olmalı.
- **Decommissioning**: yalnız USB'den `~PM<serial>,<passes 0-3>`; seri eşleşmezse yok sayılır ve Protected Mode'dan çıkarır.

### Sertifika Yaşam Döngüsü (Faz 2-4'e yayılan enine kesit)

- **On-printer CSR (Link-OS 6+)**: MQTT `provisioning-generate_csr` + `provisioning-place_cert`; özel anahtar yazıcıda üretilir (E:), CSR korumalı Z:'de.
- **WLAN oto-yenileme**: PPME 3.1+ / Link-OS 6.0+, SCEP/NDES; desteklenen CA: Microsoft ADCS, ADCS NDES 2019, EJBCA-SCEP; rotasyon **3 gün kadar kısa** olabilir. **PPME oto-yenileme yalnız WLAN kapsar** — diğer servis sertifikaları (MQTT/HTTPS/TLSRAW) manuel/MPF ile.
- **WLAN dosya adları istisnası**: `CERTCLN.NRD` / `PRIVKEY.NRD` / `CACERTSV.NRD` (XXXX_ şemasını kullanmaz). DER yalnız WLAN/WIRED'de; diğerleri PEM/P12.
- **Filo çapında expiry izleme**: `file.cert.expiration` (SGD getvar/JSON); ~DY ile .NRD/.PAC yalnız V60.15.x/V50.15.x+ firmware'de — ZQ630 Plus firmware'ini doğrula (bkz. §3).

### Faz 5 — Ölçek / Analitik

- **Ölçek deseni**: SNMP polling yerine event-driven (MQTT LWT/alert + Weblink push). Weblink `maximum_simultaneous_connections` 1-100, varsayılan 10.
- **Batarya öngörücü bakım (ZQ630 Plus PP+ ise)**: `power.percent_health` (0-100, **PP+ gerekir**), `power.cycle_count`, `power.remaining_capacity` (mAh), `power.current`. VIQ Foresight Battery Health faktörleri: discharge rate, charging cycles, age, temperature.
- **Printhead/sarf analitiği**: `head.element_test "do"`, `odometer.total_label_count`, `odometer.net_media_length`, `^MA` head değişim eşiği (varsayılan 50 km). Mobil DT yazıcıda ribbon yok — media odometreye odaklan.
- **PPME kapasite planı**: Analytics 15 dk'da bir; allconfig 6 saatte bir (Printer Analytics açıksa, varsayılan kapalı). Donanım: analytics/battery için **up to 1TB disk**; öneri 8 core/32GB/100GB. Lisans = eşzamanlı bağlı yazıcı; 432 için buna göre lisansla.
- **Broker boyutlandırma**: 432 cihaz × 2 MQTT bağlantı olasılığı + reconnect random max → broker connection/backpressure planı yap.

### Print-Path (baskı MDM kapsamındaysa — MQTT basmaz)

- **Mobil için birincil**: Android host'ta **PrintConnect** (`com.zebra.printconnect`) — Android 11 / targetSdk 30+ için `AndroidManifest.xml` `<queries>` girişi zorunlu; BT Classic (BLE değil). Alternatif **Zebra Print** (Min Link-OS 5.2, Android 10; keşif UDP 4201, baskı 9100/USB/BT Classic).
- **Ağ baskısı**: IPPS (631) `application/vnd.zebra`; kopya için IPP `copies` değil **ZPL `^PQ`**. IPPS cert: `IPP_CERT.NRD`/`IPP_KEY.NRD`. Tam IPP Everywhere driverless **desteklenmiyor** — manuel URL (`https://ip:631/ipp/print`).
- **Raw port dikkati (mobil ters!)**: Mobil yazıcıda `ip.port=6101`, `ip.port_alternate=9100` (masaüstünün tersi). Raw kullanılacaksa doğru port. Link-OS 7.4.2'de TCP Raw varsayılan **kapalı**.
- **Durum sorgusu**: `~HQES` / `~HS` / `device.host_status`.

---

## 3. AÇIK SORULAR (fiziksel cihaz / emülatör gerektiren, kesinleşmemiş noktalar)

1. **ZQ630 Plus'ın gerçek Link-OS sürümü ve native MQTT desteği**: MQTT native desteği **Link-OS 6.7+** gerektirir. Cihazın fabrika firmware'i bunu karşılıyor mu? Fiziksel cihazda `appl.name` / firmware sürümünü doğrula. (Push-merkezli mimarinin ön koşulu.)
2. **`file.cert.expiration` + .NRD/.PAC ~DY desteği**: yalnız V60.15.x/V50.15.x+ firmware'de. ZQ630 Plus firmware'i bunu içeriyor mu?
3. **Batarya analitiği PP+ alanları**: `power.percent_health` "PP+" gerektirir. ZQ630 **Plus** bu getvar'ları döndürüyor mu? Cihazda `getvar "power.percent_health"` ile teyit.
4. **Mobil raw port varsayılanları**: `ip.port=6101 / ip.port_alternate=9100` eşlemesini ZQ630 Plus'ta fiilen doğrula (dokümantasyon masaüstü/mobil arasında tutarsızdı).
5. **EU RED ilk-parola akışı — ZQ630 Plus özelinde**: Cihaz gerçekten Protected/Advanced Security Mode ile mi geliyor? USB ilk-parola + 4 haneli PIN akışının 432-cihaz staging süresi/ergonomisi ölçülmeli (cihaz başına dakika → toplam iş gücü).
6. **Advanced Security Mode fabrika varsayılanı**: Türkiye'ye gelen ZQ630 Plus partisi ASM açık mı geliyor (ftp/http/snmp/tcp kapalı)? Eğer öyleyse **staging'de MQTT/Weblink dışındaki hiçbir kanal çalışmayacak** — onboarding betikleri buna göre.
7. **İki eşzamanlı Weblink + iki MQTT + batarya**: 4 kalıcı TLS bağlantısının batarya ömrü ve WiFi güç yönetimine (uyku/roaming) etkisi sahada ölçülmeli.
8. **MQTT reconnect davranışı roaming/uyku'da**: WiFi roaming ve batarya uyku sonrası LWT/reconnect gecikmesi ve `retry_interval_random_max` etkisi gerçek mağaza WiFi'sinde test edilmeli.
9. **Self-signed cert oto-üretimi (Link-OS 7.4.2)**: ZQ630 Plus TLS raw/HTTPS/IPPS için self-signed sertifikayı otomatik üretiyor mu (secp384r1, 5 yıl)? Yoksa PKI iş yükü artar.
10. **Mağaza ağ topolojisi (cihaz-dışı ama bloklayıcı)**: MDM backend mağaza LAN'larına inbound erişebiliyor mu? (Push mimarisini seçmenin gerekçesi bu; ama SNMP staging ağının olabilirliği için de netleşmeli.) Outbound 8883/443/8443'ün mağaza firewall'larında açık olduğu doğrulanmalı.
11. **PPME Weblink sertifika kısıtı**: PPME Weblink yalnız Zebra-supplied sertifika kabul ediyor — MDM kendi Weblink sunucusunu kurarsa self-host senaryosunda sunucu sertifikasının Zebra CA imzalı olması şartı ZQ630 Plus'ta test edilmeli.
12. **`allconfig` yanıt boyutu vs MQTT limiti**: ZQ630 Plus'ın gerçek `allconfig` çıktısı MQTT 500KB yanıt limitini aşıyor mu? Aşıyorsa audit okumaları 9200/HTTPS'e yönlendirilmeli — cihazda ölç.
13. **NTP erişimi**: Mağaza ağlarında NTP'ye erişim var mı? Yoksa TLS/MQTTS (hata 153) çalışmaz — alternatif zaman kaynağı planı gerekir.
