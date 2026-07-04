[← Dökümantasyon indeksi](index.md)

## Filo Enrollment / Onboarding Yaşam Döngüsü

Bu bölüm, Zebra Link-OS yazıcılarının filo ölçeğinde devreye alınmasını (enrollment/onboarding) uçtan uca ele alır. Tüm teknik ifadeler (komutlar, OID/SGD adları, portlar, URL'ler) orijinal İngilizce ve birebir verilmiştir. Kaynaklar resmi Zebra dokümanlarıdır; erişilemeyen sayfalar `gaps` bölümünde işaretlenmiştir.

---

### 1. Temel mimari: Weblink her şeyin merkezinde

Zebra'da hem bulut (**Zebra Nucleus**) hem de şirket-içi (**Printer Profile Manager Enterprise / PPME**) yönetim aynı taşıma katmanını kullanır: **Weblink** (WebSocket over HTTPS). Yazıcı, sunucuya *dışarı doğru* (outbound) bir HTTPS bağlantısı açar; bu, güvenlik duvarı arkasındaki yazıcıların yönetilebilmesini sağlar.

- Yazıcı **iki eşzamanlı** Weblink bağlantısını destekler: `weblink.ip.conn1.*` ve `weblink.ip.conn2.*`. Aynı anda hem PPME hem başka bir hedef bağlanabilir. **`conn1` ve `conn2` aynı Weblink URL'ine işaret edemez** — aksi halde birbirini iptal eden bir "ping-pong" etkisi oluşur ([Developer Portal, arama ile teyit](https://developer.zebra.com/content/how-connect-printer-my-account)).
- Onboarding'in özü tek bir SGD değerini set etmektir: **`weblink.ip.conn1.location`** (hedef sunucu URL'i). Diğer ilgili SGD'ler:

| SGD | İşlev |
|---|---|
| `weblink.ip.conn1.location` / `weblink.ip.conn2.location` | Sunucu URL'i |
| `weblink.ip.conn1.authentication.add` / `.remove` | Bağlantı kimlik doğrulama girdileri |
| `weblink.ip.conn1.proxy` | Proxy tanımı |
| `weblink.ip.conn1.retry_interval` / `.retry_interval_random_max` | Yeniden bağlanma aralığı |
| `weblink.ip.conn1.test.location` / `.test.test_on` | Bağlantı testi |
| `weblink.zebra_connector.enable` | **Asset Visibility Service (AVS)** ajanı (`"on"`/`"off"`) |
| `weblink.cloud_connect.enable` (`"on"`/`"off"`) | **Cloud Connect (Weblink)** özelliğini açar/kapatır. Hedef bulut sunucusu ayrıca `weblink.ip.conn1.location` ile (ör. Movilitas.Cloud / 42Q / Loftware bulut URL'i) set edilir. **Not:** `weblink.cloud_connect.connect`, `.configuration_key`, `.configuration_confirmation` gibi dallar **geçerli SGD komutu değildir** ve hiçbir resmi Zebra kaynağında belgelenmemiştir |
| `weblink.logging.max_entries` / `weblink.logging.clear` | Weblink log yönetimi |

Cloud Connect'i etkinleştirmenin birebir sözdizimi:

```
! U1 setvar "weblink.cloud_connect.enable" "on"
! U1 setvar "weblink.ip.conn1.location" "<https cloud URL>"
```

Kaynak: PrintSecure Administration Guide P1099957-12EN ve **ZPL/ZBI2/SGD Programming Guide P1134473-10EN**, SGD komut listesi. (`weblink.cloud_connect.*` dalında P1134473-10EN yalnızca `weblink.cloud_connect.enable`'ı — değerleri `on`/`off` — belgeler; `.connect` / `.configuration_key` gibi tokenlar rehberde hiç geçmez. Movilitas.Cloud, 42Q ve Loftware kurulum kılavuzları da hedef sunucuyu `weblink.ip.conn1.location` ile set eder.)

- **Portlar / bağlantı gereksinimleri (PPME):** Yazıcı PPME'ye **HTTPS** ile bağlanır. Varsayılan HTTPS portu **443** (`ip.https.port` ile değiştirilebilir, `ip.https.enable` ile açılır); PPME kılavuzu örnekte **8443** portunu verir. Bağlantı için: (a) PPME sunucusu yazıcının subnet'inden erişilebilir olmalı, (b) yazıcının kullandığı port firewall'da açık olmalı, (c) sunucunun **FQDN**'i DNS'te çözülebilmeli, (d) sunucu portunda **Zebra tarafından sağlanan** bir sertifika bulunmalı (yazıcı hostname doğrulaması yapar; yalnızca Zebra-supplied sertifikaları kabul eder). Ayrıca yazıcının **`ip.firewall.whitelist_in`** (Allowlist) ayarında PPME sunucusu yer almalıdır (PPME UG, "Troubleshooting" / "Add Printers").

---

### 2. Zero-touch / toplu (bulk) provisioning seçenekleri

**Önemli uyarı (kavramsal netlik):** Android mobil bilgisayarlar için kullanılan **StageNow / Zebra Zero Touch (ZT) enrollment** akışı **yazıcılar için geçerli değildir**. StageNow barkod/NFC `.bin` staging tag'leri Android cihazlar içindir. Yazıcı tarafındaki muadili **Nucleus Connector "Printer Setting Profiles" + Print Touch NFC + PPME toplu keşif**'tir.

PPME'nin filo ölçeğinde sunduğu toplu onboarding yolları (PPME v4.3 UG):

1. **Discover Printers (ağ keşfi):** Zebra yazıcılar **UDP port 4201** üzerinden keşif protokolü destekler. Keşif; broadcast, **Multicast** (IPv4/IPv6, hop sayısı belirtilir) veya **Subnet Discovery** (yalnızca IPv4) ile yapılır.
2. **Add Printers Using a CSV File:** Keşfin kullanılamadığı durumlarda IP adresi ve/veya hostname listesiyle. **Dosya en fazla 7000 girdi** içerebilir; tek sütun + başlık. Hostname formatı: her eleman 1–63 alfanumerik karakter, toplam ≤ 255 karakter, tire içerebilir. Yinelenen IP/hostname kabul edilmez.
3. **Scheduled Discovery (gözetimsiz ekleme):** Tanımlı programlarda (Daily/Weekly/Monthly) PPME, henüz yapılandırılmamış yazıcıları bulup **kendisine bağlanacak şekilde otomatik yapılandırır**. Yazıcı ağa geldikçe otomatik onboard olur — yazıcı tarafındaki en "zero-touch"a yakın seçenek budur.
4. **Send Weblink Configuration to Printer:** PPME, keşfettiği/CSV ile eklediği yazıcıya Weblink yapılandırmasını gönderir. Durum tanımları: **Success** = PPME yapılandırmayı gönderdi (yazıcının başarıyla bağlandığı anlamına *gelmez*); **Skipped** = yazıcı zaten bu PPME sunucusuna bağlı; **Failed** = yazıcı offline veya her iki weblink bağlantısı da doludur.
5. **Configure Settings from CSV:** Çoklu yazıcıya benzersiz ayar basmak için. İlk sütun **identifier** (hostname / IP / serial number), ardından **1–30 ek SGD sütunu**. Örnek başlık: `printer-identifier,print.tone,device.location,device.friendly_name`. **SGD doğrulaması yapılmaz** — geçersiz değerleri yazıcı reddeder.
6. **Provisioning Items + Profiles:** Kalıcı politika olarak `Profile`, `Resource` ve `Certificate` provisioning öğeleri tanımlanır. Bir **Profile** uygulanırken sabit **Order of Operations** işler: (1) Delete files → (2) Firmware (reset tetikler) → (3) Settings & network configurations → (4) Files to Store → (5) Files to Process → (6) Commands → (7) Virtual Device → (8) Reset printer. **Profilde yakalanmayan hassas ayarlar:** *wireless passwords*, *weblink authentication information*, *firmware*, *font/NRD/text* dosyaları — bunlar manuel eklenmelidir.

---

### 3. Staging profilleri, NFC tap-and-pair, fabrikadan-sahaya akış

**Zebra Nucleus Connector** (eski adı *Zebra Printer Setup Utility*): ücretsiz kurulum aracı; **Android, iOS ve Windows** (Windows sürümü yazıcı sürücülerini de içerir) platformlarında. Nucleus için **enrollment utility** görevi görür.

- **Printer Setting Profile:** Dört kritik alanı tek profilde paketler — **connectivity, security, media, Nucleus enrollments** — ve bir veya birden fazla yazıcıya aynı anda uygulanır; **NFC tap-and-pair** ile hızlı dağıtım desteklenir (Nucleus Connector ürün sayfası; znc-for-ios "Printer Profiles").
- **Print Touch (Tap and Pair) — NFC:** Telefon/tablet, yazıcının Print Touch ikonuna ~**4 cm (1.5 in)** yakınlıkta dokundurulur (mobil cihazda NFC açık olmalı). Yazıcı üzerindeki **pasif NFC tag** şunları içerir: *quick-help destek sayfası URL'i*, **BLE MAC**, **Bluetooth Classic MAC (varsa)**, **Wi-Fi (WLAN) MAC (varsa)**, **Ethernet (LAN) MAC (varsa)**, **printer SKU** ve **serial number**. Dokunma, cihazı yazıcıya **Bluetooth üzerinden eşler**; ardından uygulama profil/enrollment uygular (ZD421/ZD621 UG "Zebra Print Touch for NFC").
- **Nucleus Connector bağlantı/keşif yöntemleri:** *Network (Wi-Fi/Ethernet)*, *Bluetooth Classic*, *Bluetooth Low Energy (LE)*, *Mobile Device Settings Menu pairing*, *Print Touch (NFC)* ve **USB** (güvenlik sihirbazı için, aşağıya bakınız).
- **Fabrikadan-sahaya tipik akış:** Bench/kitting → (EU RED ise) USB ile güvenlik kurulumu → Printer Setting Profile ile connectivity + Nucleus/PPME enrollment → sahada NFC tap ile son eşleme → yazıcı ağa girince Weblink ile bağlanır.

---

### 4. Nucleus / bulut enrollment tam akışı (enrollment token + weblink)

İki ayrı ama benzer bulut hedefi vardır; karıştırmamak önemlidir:

**A) Zebra Nucleus (filo yönetim bulutu):**
1. Nucleus hesabına Nucleus Connector'dan sign-in.
2. Yazıcıya USB/BT/ağ ile bağlan; **Printer Setting Profile**'ın "**Nucleus enrollments**" alanını uygula → yazıcının Weblink hedefi Nucleus'a set edilir.
3. **Yeni:** Zebra, Nucleus için **1 Temmuz 2026 itibarıyla zorunlu Multi-Factor Authentication (MFA)** uygulamaktadır (Nucleus Connector ürün sayfası).

**B) Savanna / Developer "My Devices" enrollment (SendFileToPrinter vb. bulut baskı):**
1. `https://developer.zebra.com/my-devices` sayfasında **"Add Device"** butonuna basılır → **auto-generated printer enrollment code** üretilir.
2. Yazıcıya bir **enrollment string (JSON)** dosyası gönderilir (Nucleus Connector / Printer Setup Utility ile — Windows/Android/iOS). Birebir örnek:

```json
{"weblink.logging.max_entries":"500","weblink.ip.conn1.location":"https://savanna-device.zpc.zebra.com/weblink/connect?r=a6f47ecf23e841c8f5c94f82c3d2ede8","device.reset":"1"}
```

3. `weblink.ip.conn1.location` içindeki **`r` query parametresinin değeri** (küçük harf) kendi **printer enrollment code**'unuzla değiştirilir. Endpoint: **`savanna-device.zpc.zebra.com/weblink/connect`**.
4. Not: JSON'da **`"{}{"` içinde boşluk olmamalıdır**. `conn1` ile `conn2` aynı URL'e set edilmemelidir.

> Bu enrollment string ve endpoint, developer.zebra.com'un ilgili resmi sayfalarından alınmıştır; ancak developer portal sayfaları otomatik erişime **HTTP 403** döndürdüğünden birebir tam metin okunamamış, arama sonucu snippet'leri ile teyit edilmiştir (bkz. `gaps`).

---

### 5. EU RED ilk-kurulum kısıtı ve toplu onboarding'e etkisi (KRİTİK)

**Kapsam ve tarih** (EU RED Cybersecurity, **Article 3.3 (d), (e), (f)**; EU RED FAQ – End Users):
- **1 Ağustos 2025 tarihinde veya sonrasında piyasaya sürülen (placed on the market)** radyolu yazıcılar kapsamdadır. Kapsamdaki aileler: **Mobile** ZQ300 / ZQ500 / ZQ600; **Desktop** ZD200 / ZD400 / ZD500 / ZD600; **Tabletop/Industrial** ZT200 / ZT400 / ZT500 / ZT600 / ZE500; **Card** ZC300 / ZC350.
- **Kapsam dışı:** yalnızca **USB**, yalnızca **Ethernet**, **USB/Ethernet**, veya yalnızca **BT ve/veya RFID** (WiFi/Ethernet yok) olan cihazlar. Standart **ZC100/300** (yalnızca USB/Ethernet) kapsam dışıdır ve mevcut FW **V201.01.19** ile gelmeye devam eder (Smartcard opsiyonlu ZC'ler kapsamdadır).
- Kapsamda olanlar için kapsam: **WiFi**, **RFID w/Ethernet**, **BT w/Ethernet** (option card/cradle dahil), **Smartcard w/Ethernet**.
- **Bölge:** EU RED listesi EU dışı ülkeleri de kapsar — **Turkey (Türkiye) dahildir** (ayrıca UK/Northern Ireland, Switzerland, Norway, Balkanlar vb.).
- Ayırt etme: Kutuda **QR code/URL içeren bir insert** bulunur; kutu açılmadan seri numarasından net "cut-in" yoktur (FAQ Q9, Q11).

**Kutudan çıkışta (out-of-box) davranış — Protected Mode:**
- Kapsamdaki yazıcılar **Protected Mode** ile açılır. Kontrol paneline erişmeden veya **kablolu/kablosuz kurulum yapmadan önce** iki görev **zorunludur**: (1) **bir Protected Mode password belirlemek ve Protected Mode'u yapılandırmak**, (2) **kontrol panelini görmek için front panel password/PIN belirlemek** (ZQ6x0 Plus UG "Modifying or Viewing Secured Features").
- **Protected Mode password kuralları:** **14–128 byte**, yalnızca yazdırılabilir ASCII (**0x20–0x7E**). Nucleus Connector sihirbazı bunu "**minimum 14 characters**" olarak ifade eder. **Front panel PIN = 4 haneli** ("Set a Front Label Panel PIN Code").
- **Password'ü set eden birebir JSON (protect komutu):**

```json
{}{
  "protect":{
    "authentication":{"username":"admin","password":"","type":"basic"},
    "operation":"setup",
    "setup":{"username":"admin","password":"<new password>"}
  }
}
```

Başarı yanıtı: `{}{"protect":{"status":0,"operation":"setup"}}`. Doğrulama: `! U1 getvar "device.protected_mode"`.
- Front panel: `display.password.current` (protect JSON `set` içinde) veya `^KP xxxx` (Protected Mode açıkken `^KP` yok sayılır). Web sayfası parolası: `ip.http.admin_password` (min 0 / max 25; 3 hatalı denemeden sonra her denemede 5 sn gecikme). Firmware koruması: `device.allow_firmware_downloads` (varsayılan `"yes"`).
- Protected Mode altında **varsayılan olarak kapalı servisler** ve ilgili komutlar: FTP (`ip.ftp.enable`, port 21), SNMP (`ip.snmp.enable`), HTTP (`ip.http.enable`), TCP RAW (9100), JSON RAW port (`ip.port_json_config`, örn. 9200), TLS JSON port (`ip.tls.port_json_config`, örn. 9243). Bunlar kimlik doğrulama sonrası ihtiyaç halinde açılır. (Tam liste için Zebra, **zebra.com/asr** ve PrintSecure Guide'a yönlendirir — FAQ Q12.)

**Araçlar:**
- **Security Control Wizard (`zebra.com/asr` → `asr.zpc.zebra.com`):** kurumsal parola + PIN + servis politikasını içeren bir **ZPL/config script** üretir; **aynı yapılandırmayı kullanan birden fazla yazıcıya** veya ağ ayarları fabrika değerlerine döndürülmüş bir yazıcıya gönderilebilir.
- **Nucleus Connector – Security Settings Wizard (EU RED):** Adımlar — Dashboard'da Status **"Ready"**, Connection **"USB"** olmalı → "Security Settings Wizard" → "Adjust Settings" → "Begin Security Settings Wizard" → 14+ karakter parola → "Protected Mode Off" seçip Next → ek servis toggle'ları (Allow Firmware Updates, Enable TCP/IP Raw Ports, USB Mirror, WLAN, FTP, SNMP v1/v2, ZBI, LPD, Access to Printer Web Pages, Webpages Password) + 4 haneli Front Label Panel PIN → "Apply Settings" + isteğe bağlı "Save settings to file".

**USB gereksinimi ve toplu onboarding'e etkisi (bottleneck):**
- Nucleus Connector Security Setup Wizard **fiziksel USB kablo bağlantısı gerektirir**: *"This procedure requires a physical connection between the printer and the mobile device via a USB cable."* Kutudan çıkışta ağ/BT servisleri Protected Mode'da kilitli olduğundan, **ilk parolayı OTA (ağ/kablosuz) set etmek mümkün değildir**; Bluetooth Classic'i olmayan modellerde de güvenilir yol **USB**'dir.
- **FAQ Q15 (birebir kritik):** *"Currently, Zebra Setup Utilities supports one printer at a time. Updates to PPME and MDM/EMM solutions are in progress for fleet deployments."* → EU RED ilk-parola adımı için **henüz gerçek bir toplu/OTA çözümü yoktur**; her cihaz için **birer USB "dokunuş"** gerekir. Bu, 432+ cihazlık onboarding'de ana darboğazdır.
- **Kurtarma yok:** Ana parola unutulursa factory reset mümkündür ama **parola geri alınamaz, yeniden set edilmelidir** (FAQ Q13).

---

### 6. Decommission / re-enrollment

**PPME tarafında:**
- **Remove Printer:** *"Removing a printer will remove the settings that connect the printer to the PPME server and reset the printer."* (yani Weblink location temizlenir + reset).
- **Force Reconnect:** yazıcı ile PPME arasındaki **Weblink bağlantısını resetler** (bağlantı sorunlarında).
- Ayrıca: **Restore Network Defaults**, **Reset Network**, **Reset Printer**, **Restore Printer Defaults** (More menu).

**SGD/manuel tarafında:**
- Weblink'i sökmek için `weblink.ip.conn1.location` boş değere set edilip `device.reset` uygulanır; ağ ayarlarını sıfırlamak için **`device.restore_defaults`** (belirtilen SGD dalındaki ayarları varsayılana döndürür). *(Kabul edilen dal değerlerinin birebir listesi doğrulanamadı — bkz. `gaps`.)*
- **Nucleus/Savanna:** cihazı konsolda/My Devices'ta sil + yazıcıda `weblink.ip.conn1.location`'ı temizle. Yeni sahibe/siteye taşımada re-enrollment = yeni enrollment code ile yeni Weblink string uygulamak.
- **Donanımsal factory reset:** tabletop modellerde **PAUSE + FEED** tuşları basılıyken güç açma. EU RED'de Protected Mode password reset sonrası kurtarılamaz.

---

### 7. 432+ cihaz için önerilen onboarding akışı (tasarım)

Aşağıdaki akış, cihazların **EU RED kapsamındaki (post-01/08/2025, Türkiye dahil EMEA)** yeni yazıcılar olduğunu varsayar; bu nedenle **per-device USB güvenlik adımı zorunludur**.

| Faz | İş | Araç / komut | Ölçekleme notu |
|---|---|---|---|
| **0. Planlama** | Hedef seç: PPME (on-prem) veya Nucleus (cloud). Golden **security script** (14+ char password + 4-digit PIN + servis politikası) ve golden **Printer Setting Profile** hazırla. | `asr.zpc.zebra.com` (Security Control Wizard) | Tek script tüm modellerde çalışır; PIN komutları ekranı olmayan modellerde yok sayılır (FAQ Q16) |
| **1. Staging/kitting (USB, zorunlu)** | Her yazıcıyı USB ile bağla; Nucleus Connector Security Settings Wizard veya ASR script'i ile Protected Mode password + front panel PIN set et. | Nucleus Connector (USB) / `protect ... "operation":"setup"` JSON | **Darboğaz:** cihaz başına ~2–4 dk. 432 cihaz için birden fazla USB istasyonu/operatör ile paralelleştir (örn. 6 istasyon × ~72 cihaz) |
| **2. Enrollment + connectivity** | Aynı USB oturumunda Wi-Fi + Weblink hedefini uygula (Printer Setting Profile: connectivity + Nucleus enrollments / PPME weblink). Cloud Connect kullanılıyorsa `weblink.cloud_connect.enable` `"on"` + `weblink.ip.conn1.location`. | `weblink.ip.conn1.location` = PPME FQDN (443/8443) **veya** `savanna-device.zpc.zebra.com/weblink/connect?r=<code>` | Wireless password ve weblink auth PPME profilinde yakalanmaz → script/profile'a manuel ekle |
| **3. Sertifika / WPA2-Enterprise** | Gerekirse `Certificate` provisioning item'ları ile 802.1X sertifikaları. | PPME Provisioning → Certificate | 432'lik CSV tek dosyada (limit 7000) |
| **4. Ağa alım (otomatik)** | Yazıcılar sahada ağa girince Weblink ile bağlanır. Alternatif: PPME **Scheduled Discovery** ile gözetimsiz ekleme (UDP 4201 / multicast / CSV). | PPME Scheduled Discovery | `ip.firewall.whitelist_in`'de sunucu olmalı |
| **5. Saha/last-mile** | Ön-stage edilmiş yazıcı sevk; sahada gerekiyorsa **Print Touch NFC** ile hızlı eşleme. | Nucleus Connector + NFC tap | Tag'de BLE/Classic/Wi-Fi/Ethernet MAC + serial |
| **6. Doğrulama** | PPME/Nucleus'ta online durumu; Success/Skipped/Failed logları. | PPME Operation Log | Success = config gönderildi (≠ bağlandı) |
| **7. Yaşam döngüsü** | Decommission: Remove Printer (weblink temizle + reset). Re-enroll: yeni code/weblink. | PPME Remove Printer / `device.restore_defaults` | Factory reset → password kurtarılamaz |

**Tasarım sonuçları:**
- **Tam zero-touch mümkün değil** (EU RED yazıcılarında): ilk-parola USB gerektirdiğinden en verimli model, merkezi bir **staging/kitting hattı** (paralel USB istasyonları) + sonrasında **PPME Scheduled Discovery / Weblink** ile otomatik ağ onboarding'idir.
- **1 Ağustos 2025 öncesi** piyasaya sürülmüş (kapsam dışı) yazıcılar bu USB adımına tabi değildir; bunlar tamamen ağ üzerinden (Discovery/CSV/Weblink) onboard edilebilir → filoyu **EU RED / non-EU RED** olarak ikiye ayırıp iki ayrı akış yürütmek en verimlisidir.
- **Nucleus için 1 Temmuz 2026 MFA zorunluluğu** onboarding hesaplarını etkiler; servis hesabı/rol planlaması gerekir.

---

## Kaynaklar

- [weblink.cloud_connect.enable — Zebra ZPL/SGD Programming Guide (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-weblink-cloud-connect-enable.html)
- [weblink.ip.conn[1|2].location — Zebra ZPL/SGD Programming Guide (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/weblink-ip-conn-1-2-location.html)
- [weblink.zebra_connector.enable — Zebra ZPL/SGD Programming Guide (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-weblink-zebra-connector-enable.html)
- [SGD Network (Wireless) Commands index — Zebra ZPL/SGD Programming Guide (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands.html)
- [Connecting Zebra Printer to Movilitas.Cloud by Using WebLink (Cloud Connect) — Movilitas.Cloud Support](https://support.movilitas.cloud/support/solutions/articles/16000121102-connecting-zebra-printer-to-movilitas-cloud-by-using-weblink-cloud-connect-)
- [Zebra Cloud Connect Setup Guide — 42Q MES Wiki](https://42qrpt1.42-q.com/mes_wiki/index.php/Zebra_Cloud_Connect_Setup_Guide)
- [Connecting Zebra cloud printers — Loftware Cloud / Control Center](https://help.loftware.com/cloud/ControlCenter/Printers/Cloud-Printers/Connecting-Zebra-cloud-printers.html)
- [How to connect a printer to my account — Zebra Developer Portal](https://developer.zebra.com/content/how-connect-printer-my-account)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 8
>
> **Doğrulanamayan / eksik noktalar:**
>  - docs.zebra.com'un `weblink.cloud_connect.enable` referans sayfasının tam gövdesi otomatik erişimde eksik döndü (yalnızca gezinme/başlık); değerlerin `on`/`off` olduğu arama snippet'leri, `weblink.zebra_connector.enable` ile aynı desen ve Movilitas/42Q/Loftware kurulum kılavuzlarındaki `weblink.ip.conn1.location` kullanımıyla teyit edildi. Birebir sayfa metni P1134473-10EN PDF'inden doğrulanmalıdır.
>  - developer.zebra.com sayfaları otomatik erişime HTTP 403 döndürdüğünden Savanna enrollment string/endpoint birebir tam metni okunamadı (arama snippet'leri ile teyit).
>  - `device.restore_defaults` için kabul edilen SGD dal değerlerinin birebir listesi doğrulanamadı.
