[← Dökümantasyon indeksi](index.md)

## Config Profil, Drift Tespiti ve Uyumluluk Denetimi (Zebra Link-OS)

Bu bölüm, bir Zebra yazıcı filosunda yapılandırmayı **golden baseline** olarak tanımlamak, cihazlardaki **config drift**'i tespit etmek, **uyumluluk** raporlamak ve config'i **ölçekte zorlamak** için uçtan uca bir yaklaşım sunar. Tüm teknik ifadeler (komut, SGD adı, OID/port, JSON alanı) orijinal biçimde ve resmi Zebra kaynaklarından teyitli verilmiştir.

---

### 1. "Printer Profile" kavramı (PPME)

Zebra'da filo düzeyinde profil, **Printer Profile Manager Enterprise (PPME)** ürününün merkezi nesnesidir. Bir **profile** şu bileşenleri paketler ve bir yazıcıya uygulandığında hepsi birlikte gönderilir:

| Bileşen | İçerik |
|---|---|
| **Firmware** | `<firmware version>.zpl` biçiminde firmware dosyası (opsiyonel) |
| **Settings** | JSON biçiminde SGD ayarları (aşağıdaki format) |
| **Network Configuration** | Wired/wireless/both ağ ayarı |
| **Virtual Device** | Link-OS Virtual Device (Apps) dosyası |
| **Files to Store** | Yazıcı belleğine **kalıcı** yazılan dosyalar (grafik, font, format) |
| **Files to Process** | Yazıcıya gönderilip **çalıştırılan**, ama saklanmayan dosyalar (format/ayar scriptleri) |

Profil oluşturmanın iki yolu vardır (PPME User Guide v4.3):

- **+Create Profile (from a Printer)** — "a profile is automatically created using the files stored on the printer" ve "reflecting that printer's settings and files to store". Bu, **golden printer**'dan baseline üretmenin doğrudan yoludur. Lisans/güvenlik nedeniyle şu tipler yazıcıdan çekilmez ve elle eklenmelidir: `.PAC .NRD .BAZ .BAE .TTF .TTE .TXT .CSV .FNT .CER .KEY .PRF .CPF .CSF .WKF .BAR`.
- **Create Profile from Files** — kendi dosyalarınızla profil kurarsınız; `Package Identifier`, `Base Printer Model` (veya `Not Platform Dependent`), `Firmware`, `Virtual Device`, `Settings`, `Files to Store`, `Files to Process` alanları doldurulur.

**Settings dosyası formatı (dosya "config demeti")** — PPME'nin kabul ettiği ayar dosyası, allconfig raporuyla aynı şemadaki JSON'dur. Guide'daki birebir örnek:

```json
{
  "print.tone": {
    "value": "13",
    "type": "double",
    "range": "-100.0-200.0",
    "clone": true,
    "archive": true,
    "access": "RW",
    "default": "0"
  },
  "device.languages": {
    "value": "hybrid_xml_zpl",
    "type": "enum",
    "range": "zpl,line_print,hybrid_xml_zpl",
    "clone": true,
    "archive": true,
    "access": "RW",
    "default": "hybrid_xml_zpl"
  }
}
```

Guide notu: "the content for each setting must include all of the parameters (value, type, range, and so forth)".

**"Send to Printers" / profil uygulandığında ne olur** (sıralı 9 adım, verbatim):
1. Files are deleted (Slider Switch etkinse). Silinmeyen uzantılar: `.NRD .PAC .PRF .WKF .STO .WML`.
2. Firmware profildeyse ve yazıcıdakinden farklıysa güncellenir, ardından **printer is reset**.
3. All settings in the profile will be applied to the printer.
4. The network configuration will be applied.
5. Files to store saved to the printer.
6. Files to process saved to the server.
7. All commands in the profile sent to the printer.
8. Virtual device applied.
9. **The printer will be reset to ensure that the settings will take effect.**

> Not: `Create Profile` (printer'dan) ile üretilen profillerde "delete existing files" Slider **default Enabled**; `Create Profile from Files` ile üretilende **default Disabled**.

---

### 2. Golden config / baseline tanımı

**Golden baseline** iki katmanda tanımlanır:

1. **Uygulanabilir baseline (dağıtım nesnesi):** Referans ("golden") bir yazıcıdan `+Create Profile` ile üretilen PPME **profile**. Bu profil, filoya birebir aynı yapılandırmayı basmak için kullanılır (klonlama). Alternatif olarak ZSU/Notepad ile hazırlanan bir ZPL/SGD script'i de baseline olabilir (`! U1 setvar ...` blokları + kalıcılaştırma).

2. **Makine-okur baseline (kıyas referansı):** Golden yazıcının **allconfig JSON** anlık görüntüsü. Hangi anahtarın baseline'a dahil edileceğini iki bayrak belirler:
   - **`clone: true`** → "safe to apply to another Link-OS printer" (cihazlar arası taşınabilir; filo baseline'ına dahil edin).
   - **`archive: true`** → "safe to store and apply to the same printer later" (aynı cihazın geri yüklemesi için güvenli).
   - **`access`** → `RW` / `R` / `W`. Sadece `RW` anahtarlar zorlanabilir/kıyaslanabilir; `R` (ör. adresler, seri no) drift kıyasından hariç tutulmalıdır.

Pratik kural: **golden baseline = golden yazıcının allconfig'inden `clone:true` ve `access:"RW"` olan anahtarların alt kümesi.** IP adresi/hostname gibi cihaza özgü alanlar (clone anlamlı olsa da) baseline'dan çıkarılmalı, ağ config'i ayrı Network Configuration nesnesiyle yönetilmelidir.

---

### 3. Config drift tespiti — tam yapılandırmayı okuma ve diff

Drift tespiti = **cihazın güncel tam config'ini oku → baseline ile diff al**. Zebra'da tam config'i okumanın resmi yolları:

**(a) `! U1 getvar "allcv"` (SGD, tüm config değişkenleri, metin):**
```
! U1 getvar "allcv"
```
- "a new line must follow all the SGD commands."
- Tüm yapılandırma + seçenekler + salt-bilgi alanları + Z/E/R sürücülerindeki dosya listesi döner; hassas alanlar (PIN vb.) maskelenir.
- **Büyük veri akışı**: gönderim/okuma öncesi comm timeout en az **30 saniye**ye çıkarılmalı. Çıktı firmware sürümüne sıkı bağımlıdır (aynı firmware farklı modelleri desteklediğinden yazıcının desteklemediği alanlar da görünebilir).

**(b) `allconfig` JSON raporu (metadata'lı — diff için ideal):** JSON kanalına (varsayılan **port 9200**) gönderilen payload:
```
{}{"allconfig":null}
```
Yanıt, her ayarı `value/type/range/clone/archive/access` alanlarıyla döndürür (baştaki boş `{}` kısmi/hatalı paketlere karşı fault-tolerance içindir). `allvalues` raporu ise yalnızca güncel değerleri döndürür (metadata'sız, daha hafif). Tekil sorgu da aynı biçimdedir: `{}{"device.product_name":null, "media.darkness":null}`.

**(c) `^HH` (Configuration Label Return):**
```
^HH
```
Guide birebir: "The ^HH command echoes printer configuration back to the host, using a terminal emulator." Terminal emülatöründe insan-okur konfigürasyon dökümü verir; makine diff için allcv/allconfig tercih edilir.

**(d) `~HS` (Host Status Return):** Anlık cihaz durumu; üç string döner, her biri `<STX>...<ETX><CR><LF>` ile çerçevelenir. İçinde iletişim ayarları, paper/ribbon out, pause, print mode (0=Rewind,1=Peel-Off,2=Tear-Off,3=Cutter,4=Applicator), `corrupt RAM flag (1 = configuration data lost)` gibi durum bitleri bulunur — config bütünlüğü ("corrupt RAM") alarmı için yararlıdır.

**Diff mantığı (kendi kurmanız gereken katman):** Zebra native bir "config diff/compliance score" motoru sunmaz. Önerilen algoritma:
1. Golden `allconfig` → baseline JSON (yalnız `clone:true` & `access:"RW"`; cihaza özgü anahtarları exclude et).
2. Her cihazdan `{}{"allconfig":null}` (veya `allvalues`) çek.
3. Anahtar bazında `value` karşılaştır; `range` dışına düşenleri ve baseline'dan farklı olanları **drift bulgusu** olarak işaretle.
4. `type`'a göre normalize et (double için "13" vs "13.0", enum için tam eşleşme, bool için on/off).

**Ölçekte drift'in yerleşik tespiti — PPME Tagging (Auto-Tag) Policy:** Bir SGD ayarını izleyip değerine göre otomatik etiketleme yapar. `+Add Policy` sihirbazı:
- **Setting:** Model / Location / Firmware Version / Link-OS Version / Virtual Device / **Other Setting (SGD)** (serbest SGD adı).
- **Value** + **Match Type:** `Whole Word`, `Starts With`, `Ends With`, `Contains`, `Regex`.
- **Case Sensitivity:** Enabled/Disabled.
- **Remove Printer from Tag on Value Change:** Enabled ise, SGD değeri baseline'a uymaz hale gelince etiket **otomatik kaldırılır** — bu, "compliant" etiketinden düşme = drift sinyalidir. Guide örneği: SGD 'A' iken etiket uygulanır; sonra 'B' olursa (Enabled) etiket kaldırılır.

Örneğin `media.darkness` değeri "13" için "compliant-darkness" tag'i tanımlanır; drift'te yazıcı bu tag'den otomatik düşer ve non-compliant görünür.

---

### 4. Uyumluluk denetim raporlaması

- **PPME Tagging Policies View:** politika oluşturma tarihi, izlenen **printer setting name (SGD)**, üretilen Auto-Tag sayısı ve tag listesini gösterir. "compliant/non-compliant" durumu, Auto-Tag üyeliğiyle ifade edilir; policy tabanlı tag'ler tekrar bağlanan yazıcılarda otomatik uygulanır.
- **PPME rapor dosyaları:** işlemler sonrası `%userprofile%\Documents\PPME` ve `%ProgramData%\Zebra Technologies` altında rapor dosyaları üretilir (denetim izi/audit trail).
- **Alerts (event-driven uyumluluk sinyali) — `alerts.add`:**
  ```
  ! U1 setvar "alerts.add" "[condition],[destination],[set],[clear],[destination_address],[port],[quelling],[SGD_name]"
  ```
  Destinasyonlar: `TCP, UDP, EMAIL, SNMP, SDK, MQTT, HTTP POST`. SNMP hedefinde yazıcı, olay set/clear olduğunda yönetim istasyonuna **trap** gönderir; alert `condition_id`/`condition_state` (set/cleared) alanları dilden bağımsız daima İngilizce döner. `HEAD_TEMP`, `COLD_TEMP`, `CONFIG_CHANGE`-benzeri koşullar (firmware'e bağlı) uyumluluk/bütünlük olaylarını iletebilir.
- **SNMP tarafı:** `ip.snmp.get_community_name` / `ip.snmp.set_community_name` ile community adları yönetilir; harici NMS (ör. Zabbix) OID sorgularıyla envanter/uyumluluk raporu üretebilir.

---

### 5. Ölçekte config uygulama / zorlama (enforcement)

Üç tamamlayıcı mekanizma; filo topolojisine göre seçilir/karılır:

**(A) PPME Provisioning (merkezî, zamanlanmış):** Bir provisioning item = "a scheduled application of a profile, CMI or resource". Tetik tipleri:
- **On Power Up** (yazıcı reset/açılışta, item başına yalnızca **bir kez**),
- **On a Schedule** (tek seferlik tarih/saat/zaman dilimi),
- **On a Schedule (Repeating)** (frequency/days/months/dates + timezone).

Hedefleme tag ile yapılır: "**any** of the specified tags" = OR mantığı, "**all** of the specified tags" = AND mantığı. Provisioning sunucu saatine bağlıdır; sunucu saati/zaman dilimi doğru olmalıdır. `Suspend All`/`Resume All` ile filo genelinde durdurulup sürdürülebilir.
- **Send to Printers** (More → Send to Printers) ise seçilen yazıcılara **anında** uygular; drift bulunan cihazları hemen düzeltmek (remediation) için kullanılır.
- **Scheduled Discovery:** yeni yazıcıları PPME'ye otomatik ekleyip PPME'ye bağlanmaya yönlendirir (Daily/Weekly/Monthly).

**(B) Mirror (yazıcı-tetiklemeli, FTP tabanlı — PPME'siz veya ağır kısıtlı ağlarda):** Yazıcı, açılışta ve/veya belirli aralıklarla merkezî FTP sunucusuna bağlanıp güncelleme çeker. Sunucudaki `<update-root>` altında **sırayla işlenen** üç dizin:

| Dizin | İçerik |
|---|---|
| `appl` | Firmware; dosya adı `<firmware version>.zpl` (ör. `V53.17.5Z.ZPL`); dizinde **tek** dosya olmalı |
| `files` | Yazıcıya kalıcı yazılan objeler (format, grafik, font — E: sürücüsü) |
| `commands` | Çalıştırılacak ZPL/SGD komutları; **ayarları kalıcı kılmak için sonda bir save (`^JUS`) bulunmalı** |

`feedback` dizini (opsiyonel) yazıcının durum raporlarını yükler. Yapılandırma SGD'leri:
```
! U1 setvar "ip.mirror.auto" "on"
! U1 setvar "ip.mirror.username" "zprinter"
! U1 setvar "ip.mirror.password" "ftplogin1"
! U1 setvar "ip.mirror.server" "192.168.0.199"
! U1 setvar "ip.mirror.freq" "0"          ; dakika; "0" = yalnız power-on'da
! U1 setvar "ip.mirror.reset_delay" "10"  ; default 5 saniye
! U1 do "device.reset" ""
```
İlgili diğerleri: `ip.mirror.path` (modele özel alt klasör), `ip.mirror.freq_hours`, `ip.mirror.feedback.auto|path|freq`, `ip.mirror.success`, `ip.mirror.version`, `ip.mirror.interface`. Mirror, dosyanın sunucu timestamp'i yazıcının arşiv timestamp'iyle uyuşmuyorsa dosyayı yeniden indirir → **idempotent/deklaratif** senkron sağlar (drift olan cihaz her fetch'te baseline'a çekilir).

**(C) Weblink (giden/outbound bağlantı — NAT/güvenlik duvarı arkasındaki filolar):** Yazıcı, merkezî sunucuya **giden WebSocket** kurar (yalnız **Binary frames**; sunucu **TLS v1.x** desteklemeli). İki mantıksal kanal: **Raw channel** (TCP 9100 benzeri) ve **Configuration channel** (JSON config, 9200 benzeri). Yapılandırma:
```
! U1 setvar "weblink.enable" "on"
! U1 setvar "weblink.ip.conn1.location" "wss://your-host:443/..."
! U1 setvar "weblink.ip.conn1.num_connections" "..."
```
`weblink.ip.conn[1|2].location` değişince ayar **reset'e kadar etkin olmaz** ve `weblink.printer_reset_required` set olur — Zebra rehberi: "Point the printer's weblink location to your server and reboot the printer." DHCP ile otomatik provizyon için `ip.dhcp.auto_provision_enable` kullanılır.

**(D) Değişikliği kilitleme — `device.protected_mode`:** Baseline'ı uyguladıktan sonra yetkisiz/kazara ayar değişimini engellemek için Protected Mode açılır (default **off**):
```
! U1 getvar "device.protected_mode"          ; -> "on" | "off"
! U1 getvar "device.protected_mode_allowed"  ; -> "yes" | "no"
```
PrintSecure rehberi: "It is recommended to place the printer into Protected Mode to prevent unintentional or unauthorized setting changes." Bu, "config zorlama"yı **önleyici (preventive)** kontrol olarak tamamlar.

**JSON kanalı güvenliği:** düz JSON portu `ip.port_json_config` (default **9200**, JSON-only, en fazla 8 eşzamanlı bağlantı; PPME ve SDK'ler bunu kullanır — kapatılırsa PPME yazıcıyı yine görür ama iletişim yavaşlar). TLS'li JSON portu `ip.tls.port_json_config` (rehber örneği değer **9243**). HTTPS servisi port **443**.

---

### 6. Kalıcı kaydetme — `^JU` / `^JUS`

Uygulanan ayarların power-cycle sonrası korunması için **`^JUS` zorunludur** (yoksa değerler kapanışta kaybolur). ZPL II Programming Guide birebir:

```
^JUa
  a = active configuration:
    F = reload factory values   (bu değerler ^JUS ile kaydedilmezse power-off'ta kaybolur)
    R = recall last saved values (power-on'da kullanılır)
    S = save current settings    (power-on'da kullanılır)
```
Guide notu: "^JU sets the active configuration for the printer" ve "a value must be specified". Kalıcılaştırma çağrısı:
```
^XA^JUS^XZ
```
Örn. `^CM` (drive mapping) veya font linking değişikliklerinden sonra rehber açıkça `^JUS` önerir. **Filo pratiği:** her config profili/Mirror `commands` script'i, bir `^JUS` ile bitmelidir; PPME profil uygulamasında son adım zaten `device.reset`'tir, ama komut bloklarında save'i script'e eklemek deterministik davranış için önemlidir.

---

### 7. Önerilen config-yönetimi yaklaşımı (tasarım özeti)

1. **Baseline üret:** Golden yazıcıyı el ile yapılandır → `+Create Profile` (PPME) ile **golden profile** + golden `{}{"allconfig":null}` anlık görüntüsünü **version-controlled baseline** olarak sakla (yalnız `clone:true`, `access:"RW"`).
2. **Ölçekte zorla:**
   - Sürekli/otomatik: **Mirror** (deklaratif, idempotent) veya PPME **Scheduled Recurring Provisioning** (tag=AND/OR).
   - NAT arkası/uzak filo: **Weblink** outbound.
   - Yeni cihaz: **On Power Up** provisioning veya Scheduled Discovery.
   - Uygulama sonrası **`^JUS`** ile kalıcılaştır, **`device.protected_mode "on"`** ile kilitle.
3. **Drift ölç:** periyodik olarak her cihazdan `allconfig`/`allvalues` çek → baseline ile diff. Ayrıca kritik anahtarlar için PPME **Tagging Policy + Remove Printer from Tag on Value Change** ile canlı non-compliance sinyali; `~HS`'te `corrupt RAM flag` ile bütünlük kontrolü.
4. **Raporla:** PPME Tagging Policies + `%userprofile%\Documents\PPME` raporları; olay bazlı `alerts.add` → SNMP trap / MQTT / HTTP POST → merkezî NMS.
5. **Remediate:** drift'te ilgili tag'e **Send to Printers** ile golden profili anında yeniden uygula.


---

## Kaynaklar

- [Printer Profile Manager Enterprise | Zebra](https://www.zebra.com/us/en/software/printer-software/profile-manager-enterprise.html)
- [Printer Profile Manager Enterprise Version 4.3 User Guide (P1139840-02EN)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/ppme-ug-en.pdf)
- [^HH Configuration Label Return (ZPL Programming Guide)](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-zpl-commands/r-zpl-hh.html)
- [^JU Configuration Update (ZPL Programming Guide)](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-zpl-commands/r-zpl-ju.html)
- [ZPL II Programming Guide (45541L-004, ^HH/^JU/~HS verbatim)](https://www.servopack.de/support/zebra/ZPLII-Prog.pdf)
- [Retrieve the Entire Printer Report Using the allcv Command](https://supportcommunity.zebra.com/s/article/Using-the-SGD-Allcv-Command-U1-getvar-allcv-CR?language=en_US)
- [SGD allcv Command (thezcorner mirror)](https://www.thezcorner.com/printers/languages/set-get-do-sgd/printers-sgd-commands-allcv)
- [Get an allconfig Report (SGD JSON)](https://docs.zebra.com/content/tcm/us/en/printers/software/zpl-pg/about-sgd-printer-commands/json-(javascript-object-notation)/get-an-allconfig-report.html)
- [JSON (JavaScript Object Notation) SGD commands](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-sgd-printer-commands/c-sgd-json-javascript-object-notation-.html)
- [ip.port_json_config (default 9200)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-ip-port-json-config.html)
- [Mirror | Printer Management Software | Zebra](https://www.zebra.com/us/en/software/printer-software/mirror.html)
- [How Mirror Works (ZPL Programming Guide)](https://docs.zebra.com/us/en/printers/software/zpl-pg/mirror/mirror-overview/requirements/how-mirror-works.html)
- [The Mirror Feature (thezcorner mirror of Zebra docs)](https://www.thezcorner.com/printers/managing-multiple-printers/printers-the-mirror-feature)
- [Weblink WebSocket Endpoint Configuration (Link-OS Web Services)](https://techdocs.zebra.com/link-os/2-13/webservices/content/Weblink%20WebSocket%20Endpoint%20Configuration.pdf)
- [weblink.ip.conn[1|2].location (SGD)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-weblink-ip-conn-12-location.html)
- [Link-OS PrintSecure Printer Administration Guide (P1099957-12EN)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf)
- [alerts.add (SGD)](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-sgd-printer-commands/r-sgd-alerts-add.html)
- [Setting Up ZebraNet Printer Alerts for SNMP, Email, TCP, UDP](https://supportcommunity.zebra.com/s/article/Setting-Up-ZebraNet-Printer-Alerts-for-SNMP-Email-TCP-UDP-or-a-Serial-port?language=en_US)
- [Printing or Downloading the Configuration Settings of a Zebra ZPL Printer](https://support.zebra.com/article/Printing-or-Downloading-the-Configuration-Settings-of-a-Zebra-ZPL-Compatible-Printer)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 19
>
> **Doğrulanamayan / eksik noktalar:**
>  - Zebra native bir 'config diff / compliance score' motoru sunmaz. allconfig JSON anlık görüntülerini karşılaştıran diff mantığı (clone:true & access:RW filtresi, type-normalizasyon) müşteri tarafından geliştirilmelidir; bu yaklaşım kavramsal olarak doğrulandı ama resmi bir 'diff' aracı yoktur.
>  - `ip.tls.port_json_config` için 9243 değeri PrintSecure rehberinde örnek `setvar` değeri olarak görülür; varsayılan değerin tam olarak 9243 olduğu birebir doğrulanamadı (cihaz/firmware ile teyit gerekir).
>  - ^JU parametreleri (F/R/S) birebir klasik ZPL II Programming Guide (45541L-004, x.10-x.13 firmware) kaynağından alındı; modern Link-OS firmware'in ^JU için ek parametre kabul edip etmediği bu turda doğrulanmadı. ^JUS'un güncel ve geçerli olduğu kesindir.
>  - Mirror `commands` dizininde kalıcılaştırma için bir üçüncü-taraf kaynak `~JUS` yazarken ZPL guide `^JU`/`^JUS` gösterir; kanonik kalıcı-kayıt komutu `^JUS`'tur, ancak Mirror bağlamındaki tilde varyantı cihazla teyit edilmelidir.
>  - `alerts.add` tam parametre listesi ve destinasyon/condition enumerasyonları docs.zebra.com arama snippet'inden alındı (SPA sayfası tam okunamadı); mevcut condition ve destination değerleri firmware sürümüne bağlıdır ve cihazda `alerts.conditions`/`alerts.destinations` ile doğrulanmalıdır.
>  - ^HH / allcv / allconfig'in filo çapında canlı yakalanması her cihaza çift yönlü bir kanal (raw/JSON port veya Weblink) gerektirir; ölçekte davranış ve zamanlama gerçek yazıcılar/ağ ile test edilmelidir.
>  - docs.zebra.com sayfaları JS ile render edildiğinden bazı komut sayfaları (^HH, ^JU, allconfig, alerts.add) WebFetch ile yalnız navigasyon döndürdü; verbatim komut metinleri PDF (servopack ZPL guide, PrintSecure) ve destek makalelerinden teyit edildi.
