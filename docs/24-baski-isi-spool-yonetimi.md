[← Dökümantasyon indeksi](index.md)

## Baskı İşi / Spool Yönetimi ve Driverless Baskı (Link-OS)

Bu bölüm, cihaz yönetimini (device management) tamamlayan **baskı tarafını** (print path) ele alır: ham/raw baskı portları, driverless (IPP Everywhere/CUPS) baskı, Windows sürücüleri, iş/kuyruk durumu izleme ve üretim entegrasyonu için Browser Print / PrintConnect / PDF Direct / Zebra Print. Tüm teknik ifadeler (port, SGD komutu, API yolu, intent adı) resmi Zebra kaynaklarından birebir alınmıştır.

---

### 1. Baskı İşi Gönderme: Ham TCP, LPR/LPD, IPP/IPPS

Zebra Link-OS yazıcıları baskı verisini (ZPL, CPCL/EPL, emülasyonlar) birden çok kanaldan kabul eder. Doğrulanan port ve SGD değerleri:

| Protokol / Servis | Port | SGD (kontrol) | Default | Notlar |
|---|---|---|---|---|
| Raw TCP (base) | **9100** | `ip.port` | `"9100"` | Masaüstü/endüstriyel yazıcılar. `ip.tcp.enable` ile açılır |
| Raw TCP (alternate) | **6101** | `ip.port_alternate` | `"6101"` | **Mobil yazıcıların (mobile printers) varsayılan portu** |
| JSON config raw | **9200** | `ip.port_json_config` | 9200 | Sadece config; label formatlama yok |
| TLS raw (encrypted) | **9143** | `ip.tls.port` | 9143 | `ip.tls.enable` gerekir |
| TLS JSON raw | **9243** | `ip.tls.port_json_config` | 9243 | Şifreli JSON kanalı |
| LPD (LPR/LPD) | **515** | `ip.lpd.enable` | `"on"` * | "LPD communications from the host should be directed to port 515" |
| IPP / IPPS | **631** | `ip.ipp.enable` / `ip.ipp.mode` | IPP layer over HTTP:631 | IPPS = IPP over HTTPS |
| HTTP | 80 | — | — | Web arayüzü |
| HTTPS | 443 | — | — | Güvenli web arayüzü |
| FTP | 21 | `ip.ftp.enable` | — | Dosya yükleme |
| SNMP | **UDP 161** | — | — | Konfigürasyon/keşif |

\* **Güvenlik/EU RED etkisi:** EMEA bölgesinde **1 Ağustos 2025'ten sonra** satın alınan yazıcılarda `ip.lpd.enable` varsayılanı `"off"`, diğer tüm yazıcılarda `"on"`.

**Önemli davranış (PrintSecure):** "TCP Raw is disabled by default in Link-OS 7.4.2." — yani yeni firmware'de raw 9100/6101 kanalı önceden açık gelmeyebilir; `ip.tcp.enable` ile etkinleştirilmelidir.

`ip.port` (raw) SGD sözdizimi — birebir:
```
! U1 setvar "ip.port" "value"      ; Values: "1"–"65535" (21, 23, 80, 515 hariç), Default "9100"
! U1 getvar "ip.port"
```

`ip.lpd.enable` (LPD) SGD — birebir:
```
! U1 setvar "ip.lpd.enable" "on"   ; "on" enables / "off" disables LPD
! U1 getvar "ip.lpd.enable"
```

Ham TCP tek yönlü bir soket olduğundan (fire-and-forget), sunucu tarafı örnek: mobil için `Socket("<ip>", 6101)`, masaüstü için `9100` (Zebra Web Printing Solutions app note'undaki Java/C# örnekleri).

---

### 2. IPP Everywhere / Driverless Baskı ve CUPS (Link-OS 7.4)

Kaynak: **IPP/IPPS Configuration Guide for Zebra Link-OS Printers, P1140936-01EN Rev A (2025/07/07)**.

- IPP, HTTP üzerinde bir katmandır ve **port 631** kullanır; şifreli bağlantı için HTTPS ile **IPPS (IPP over HTTPS)**.
- **Link-OS 7.4 ile:** IPP/IPPS yazıcı kurulumu **Windows 10/11 ve Linux (CUPS)** için mevcuttur.
- **Desteklenen IPP operasyonları:** `Print-Job` ve `Create-Job`/`Send-Document`. **Multiple-document handling desteklenmez.** İşler IPP üzerinden **cancel / hold / release** edilebilir.
- **document-format:** veri `application/vnd.zebra` ile gönderilmeli. `application/octet-stream` de aynı şekilde Zebra parser'larına iletilir. **`image/urf` ve `image/pwg-raster` DESTEKLENMEZ** (yani gerçek IPP Everywhere raster akışı desteklenmiyor).
- **İş durumu uyarısı (kritik):** "The IPP reported job status is a report of taking the data and sending it to the parsers, **not the status of any print action**." Ayrıca IPP attribute'ları işi değiştirmez — kopya sayısı için IPP `copies` yerine ZPL `^PQ<number of copies>` kullanılır.

**IPP endpoint (Windows manuel ekleme):**
```
http://printerIPaddress:631/ipp/print        (IPP)
https://printerIPaddress:631/ipp/print        (IPPS)
```
Windows'ta "Select a shared printer by name" seçilir. **"Add a printer using an IP address or hostname" seçeneği kullanılMAmalıdır** — bu yol IPP Everywhere driverless desteği varsayar, "which is not currently supported."

**IPP Everywhere durumu (birebir):** "The use of an IPP driver, IPP Everywhere, for printer diagnostics is **not fully supported** by Zebra printers until other features, including **multicast DNS, automatic IP assignment**, and so on, are implemented in a later phase." → Yani bugün Zebra, tam otomatik driverless (mDNS keşifli) IPP Everywhere sunmuyor; manuel URL ile IPP/IPPS çalışır.

**SGD kontrolleri:**
| SGD | Açıklama | Değerler | Default |
|---|---|---|---|
| `ip.ipp.enable` | IPP'yi aç/kapat | `on`, `off` | `on` |
| `ip.ipp.mode` | TLS zorunluluğu | `ipp/ipps`, `ipps` | `ipp/ipps` (EMEA'da **1 Ağustos 2025 sonrası** satın alınanlarda **`ipps`**) |

```
! U1 setvar "ip.ipp.mode" "ipps"        ; sadece IPPS (güvenli) zorunlu kılar
! U1 setvar "ip.ipp.mode" "ipp/ipps"    ; hem IPP hem IPPS
! U1 getvar "ip.ipp.mode"
```

**IPPS sertifikası:** dahili sertifika varsayılan sunucu sertifikasıdır; kullanıcı sertifikası/anahtarı **E: sürücüsüne** `IPP_CERT.NRD` ve `IPP_KEY.NRD` adlarıyla konularak override edilir. Windows'un IPPS'e bağlanabilmesi için sertifikaya güvenmesi şart (aksi halde Windows sessizce TLS kurup bağlantıyı keser).

**Linux (CUPS) kuyruk oluşturma — birebir:**
```
sudo lpadmin -p <queue name> -E -v ipp<optional s>://<dns name/ip address>/ipp/print -m raw
lp -d <queue name> <test label filename>
```
`-m raw` ile CUPS içeriği yorumlamaz; veri yazıcıya **doğru formatlı ZPL/EPL/CPCL** olarak gitmelidir.

**CUPS 3.0 uyarısı (kritik strateji notu):** CUPS 2.4+ raw kuyruklar için "Raw queues are deprecated" uyarısı verir; planlanan **CUPS 3.0 raw baskıyı kaldıracak ve tüm yazıcılardan IPP Everywhere (bitmap) desteği isteyecektir.** Zebra, kurumsal etiket baskısı için PWG'nin önerdiği **`lprint`** uygulamasına işaret ediyor ancak "may be too early to recommend lprint" diyor. → MDM tarafında Linux baskısı için orta vadeli risk.

Media reporting: standart boy eşleşmezse yazıcı `custom_<width>x<length>in-<width>x<length>in` formatında isim üretir.

---

### 3. Windows Sürücüleri: ZDesigner (sertifikalı)

- **ZDesigner Windows Printer Driver v10**: Link-OS ve ZPL yazıcıları sürer, 20+ dilde yeni arayüz.
- **Sertifikasyon (birebir):** Windows 10 desktop, Windows 11 desktop, Windows Server 2019, Server 2022, Server 2025; **x86 / x64 ve Arm** işlemciler; 32-bit + 64-bit paket birlikte gelir.
- İndirme: `Printer Drivers | Zebra` → model → Downloads > Driver. Kurulum `.exe` ile; USB'de kablo tak-çıkar ile model otomatik algılanır.
- **Mobil yazıcı tuzağı:** ZDesigner/Windows sürücüsü varsayılan olarak **port 9100** kullanabilir; oysa **mobil yazıcılar 6101** bekler. Mobil için sürücünün "Base Raw Port"u 6101'e ayarlanmalı veya yazıcının `ip.port`'u değiştirilmelidir.

---

### 4. İş Durumu / Kuyruk İzleme — Durum geri alınabilir mi?

Baskı-yolu kanalına göre değişir:

| Kanal | İş/durum geri bildirimi | Yöntem |
|---|---|---|
| Raw TCP 9100/6101 | Yok (tek yönlü). Yazıcı **durumu** ayrı sorgulanır | `~HQES` (Error/Warning flags), `~HS` (3 satır PRINTER STATUS), `~HI`; SGD `device.host_status`, `device.super_host_status` |
| IPP/IPPS 631 | **Kısıtlı iş durumu** — sadece "veri parser'a iletildi" bilgisi; gerçek baskı sonucu değil. cancel/hold/release var | IPP job attributes; sorun giderme: `ipptool` |
| Browser Print (JS) | Print-time durum kontrolü | `Zebra.Printer.getStatus(successCallback, failureCallback)` |
| PrintConnect (Android) | Yazıcı durumu HashMap olarak döner | `GetPrinterStatusService` intent → `PrinterStatusMap` |

**`~HQES` örnek yanıtı (birebir):**
```
PRINTER STATUS
ERRORS:   1 00000000 0000000B      ; 8=cutter fault, 2=ribbon out, 1=media out (B = 8+2+1 hex)
WARNINGS: 0 00000000 00000000
```
`~HS` benzer şekilde üç satırlık durum bloğu döndürür (cover/printhead open, media out, clean head vb.). **Sonuç:** Gerçek anlamda "job completed on paper" onayı hiçbir kanaldan garanti değildir; en yakını IPP'nin sınırlı job-state'i ve raw kanalda `~HQES` polling ile hata/uyarı bayraklarıdır.

---

### 5. Üretim Entegrasyonu: Browser Print (JS) ve PrintConnect (Android)

#### 5a. Browser Print (web uygulamaları)
Kaynak: **Zebra Browser Print User Guide v1.3** + developer.zebra.com.

- Mimari: PC'de arka planda çalışan istemci uygulaması **mini web-server** gibi davranır; web sayfası, cihaza **`BrowserPrint-[version].min.js`** JS kütüphanesi üzerinden konuşur.
- **Portlar:** Browser Print, RAW baskı için bilgisayarın **9100 veya 9101** portlarını kullanır; bu portları başka bir program tutuyorsa Browser Print çalışmaz (örn. Zebra CardStudio ile çakışır).
- Desteklenen özellikler tablosu (birebir):
  - OS: Windows 7, Windows 10, mac OS X 10.10+
  - Browsers: Chrome 75+, Firefox 70+, IE 11+, Edge 44+, Opera 65+, Safari 13+
  - Print Language: **ZPL II**; Connection Types: **USB and Network**; File Size Limit: **2 MB** download
  - Bi-directional: `^H`/`~H` komutları (`^HZA` hariç) + SGD'ler (`device.languages`, `appl.name`, `device.friendly_name`, `device.reset`, `file.dir`, `media.speed`, `interface.network.active.ip_addr` …)
- API akışı (doğrulanan):
```js
BrowserPrint.getDefaultDevice("printer", function(device){ ... });  // asenkron
selected_device.send(zpl, success, error);   // writeToSelectedPrinter() bunu çağırır
// durum:
var p = new Zebra.Printer(selected_device);
p.getStatus(successCallback, failureCallback);
```
- Sınırlar: firmware/font yüklenemez; 2MB upload limiti; Safari'de self-signed sertifika kabulü gerekir; örnek uygulama Apache/Nginx/IIS'ten sunulmalı (dosya:// çalışmaz).

#### 5b. PrintConnect (Android)
Kaynak: **PrintConnect User Guide, P1082444-001**.

- Android uygulaması, **PrintConnect'e Android Intent** göndererek yazdırır. Package name: **`com.zebra.printconnect`**. Her intent bir `ResultReceiver` (`buildIPCSafeReceiver()` ile), `ComponentName` ve extra'lar taşır. Template/variable data **UTF-8** olmalıdır.

**Intent servis adları (Table 1, birebir):**
| Intent | Fully-Qualified Name |
|---|---|
| Template Print | `com.zebra.printconnect.print.TemplatePrintService` |
| Template Print with Content | `com.zebra.printconnect.print.TemplatePrintWithContentService` |
| Line Print Passthrough | `com.zebra.printconnect.print.LinePrintPassthroughService` |
| Passthrough | `com.zebra.printconnect.print.PassthroughService` |
| Graphic Print | `com.zebra.printconnect.print.GraphicPrintService` |
| Get Printer Status | `com.zebra.printconnect.print.GetPrinterStatusService` |
| Unselect Printer | `com.zebra.printconnect.print.UnselectPrinterService` |

**Extra key örnekleri (Table 2, birebir):**
- `com.zebra.printconnect.PrintService.TEMPLATE_FILE_NAME` (String)
- `com.zebra.printconnect.PrintService.VARIABLE_DATA` (HashMap<String,String>)
- `com.zebra.printconnect.PrintService.TEMPLATE_DATA` (byte[])
- `com.zebra.printconnect.PrintService.PASSTHROUGH_DATA` (byte[])
- `com.zebra.printconnect.PrintService.LINE_PRINT_DATA` (byte[])
- `com.zebra.printconnect.PrintService.GRAPHIC_FILE_NAME` (String) + `..._ROTATION/_MARGIN_TOP/_LEFT/_BOTTOM/_SCALE_X/_SCALE_Y` (int), `..._CENTER` (Boolean)
- `com.zebra.printconnect.PrintService.RESULT_RECEIVER` (ResultReceiver)

**Durum/sonuç dönüşü (birebir):**
```java
protected void onReceiveResult(int resultCode, Bundle resultData) {
  // başarı: yazıcı durum haritası
  HashMap<String,String> printerStatusMap =
      (HashMap<String,String>) resultData.getSerializable("PrinterStatusMap");
  // hata:
  String errorMessage =
      resultData.getString("com.zebra.printconnect.PrintService.ERROR_MESSAGE");
}
```
`TemplatePrintService` "sets the printer to ZPL mode before sending the template."

**Android 11+ (targetSdkVersion 30) zorunluluğu (birebir):** AndroidManifest.xml'e package visibility eklenmezse intent'ler çalışmaz:
```xml
<queries>
  <package android:name="com.zebra.printconnect" />
</queries>
```

---

### 6. PDF Direct ve Zebra Print (Android)

**PDF Direct (Virtual Device / emulation):**
- **Link-OS 6.3** ile birlikte **ücretsiz** ve etkin (eskiden ücretli opsiyon); **31 Ağustos 2020** itibarıyla firmware güncellemesiyle geliyor.
- PDF belgelerini **ERP sistemlerinden (Oracle, SAP)** **middleware olmadan** doğrudan Link-OS yazıcılara bastırır (yazıcı içinde PDF'i işler). Firmware sonrası PDF Direct emülasyon uygulaması `ZDownloader` ile yüklenir.

**Zebra Print (Android uygulaması) — P1135994-03EN Rev A (2025/01/20):**
- **Android print service framework** ile entegre; PDF, görüntü ve diğer belgeleri uygulamalardan doğrudan bastırır.
- **Min Link-OS 5.2, Min Android 10.**
- İletişim: **Network discovery UDP port 4201**, **Network printing port 9100**, USB, **Bluetooth Classic** (Bluetooth LE **desteklenmez**). Yazıcı USB/network/Bluetooth/NFC ile eklenir.

---

### 7. Bir MDM için Baskı-Yolu Entegrasyon Önerisi

Zebra Web Printing Solutions app note beş model tanımlar: **TCP/IP Back-End, Cloud Connect (Weblink), Browser Print, Enterprise Browser, URL Schema.** MDM bağlamında (cihaz filosu + merkezi yönetim) önerilen eşleme:

| Senaryo | Önerilen yol | Gerekçe |
|---|---|---|
| Ağdaki sabit/endüstriyel yazıcılar, sunucu tarafı iş üretimi | **Raw TCP 9100 (mobilde 6101)** veya **IPP/IPPS 631**; Link-OS Multiplatform SDK | Merkezi kontrol; IPP standart cancel/hold/release + kısıtlı job-state sağlar |
| Linux sunucudan standart kuyruk | **CUPS `lpadmin … -m raw`** | Ama **CUPS 3.0 raw kaldırma riski** — orta vadeli plan yapın (lprint izleyin) |
| Windows iş istasyonları | **ZDesigner v10 (sertifikalı)** veya IPP `http://ip:631/ipp/print` | Sertifikalı, Server 2019–2025 + Arm desteği |
| Web tabanlı uygulamalar, lokal USB yazıcı | **Browser Print** | Client APK gerekmez; USB/Network; ZPL II |
| Android rugged cihaz filosu (EMM ile yönetilen) | **PrintConnect** (intent API) | APK EMM ile push edilir; intent'lerle sürülür; `GetPrinterStatusService` ile durum |
| Kullanıcı belgesi (PDF/görüntü) Android'de | **Zebra Print** (print framework) | Min Link-OS 5.2 / Android 10 |
| ERP'den doğrudan PDF | **PDF Direct** | Middleware yok (Oracle/SAP) |
| Bulut / firewall arkası çift-yönlü | **Cloud Connect / Weblink (WebSockets)** | Yazıcı dışa bağlanır; IoT/tam iş yönetimi senaryosu |

**Güvenlik / EU RED uyumu:** MDM politikası olarak **`ip.ipp.mode "ipps"`** (IPPS-only) zorlayın, kullanılmayan **raw TCP (`ip.tcp.enable off`)** ve **LPD (`ip.lpd.enable off`)** kanallarını kapatın, TLS raw (9143) tercih edin. EMEA'da **1 Ağustos 2025 sonrası** satın alınan yazıcılar zaten güvenli varsayılanlarla gelir (IPPS-only, LPD off) — filoyu bu temele hizalayın. Durum izleme için raw kanalda `~HQES` polling veya SNMP (UDP 161) / IPP job attribute'ları kullanın; ancak "kağıda basıldı" kesin onayının hiçbir kanalda garanti olmadığını tasarımda varsayın.


---

## Kaynaklar

- [IPP/IPPS Configuration Guide for Zebra Link-OS Printers (P1140936-01EN Rev A)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/ipp-ipps-link-os-cg-en.pdf)
- [SGD ip.ipp.mode - Zebra TechDocs (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-ip-ipp-mode.html)
- [SGD ip.lpd.enable - Zebra TechDocs](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-ip-lpd-enable.html)
- [Default IP Ports Used by Zebra Link-OS Printers (article 000031643)](https://support.zebra.com/article/000031643)
- [IPP Support on Link-OS Printers (article 000022046)](https://support.zebra.com/article/000022046)
- [Link-OS PrintSecure Printer Administration Guide (P1099957-12EN)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf)
- [Install Zebra Printers Using ZDesigner Windows Driver v10 (article 000027281)](https://support.zebra.com/article/000027281)
- [Zebra Printer Drivers (Windows) download page](https://www.zebra.com/us/en/support-downloads/printers/printer-drivers.html)
- [Zebra Browser Print User Guide v1.3](https://www.zebra.com/content/dam/zebra_new_ia/en-us/solutions-verticals/product/Software/Printer%20Software/Link-OS/browser-print/zebra-browser-print-user-guide-v1-3-en-us.pdf)
- [Browser Print - Zebra Developer Portal](https://developer.zebra.com/products/printers/browser-print)
- [Zebra Web Printing Solutions (Application Note)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/application-notes/zebra-web-printing-solutions-app-notes.pdf)
- [Zebra PrintConnect User Guide (P1082444-001)](https://www.zebra.com/content/dam/zebra_new_ia/en-us/solutions-verticals/product/Software/Printer%20Software/Link-OS/print-connect/PC-UserGuide-P1082444-001.pdf)
- [Using PrintConnect with Apps Built with Android 11 or Higher - Developer Portal](https://developer.zebra.com/blog/using-printconnect-apps-built-android-11-or-higher)
- [Announcement | Printers Include Free PDF Direct with Link-OS 6.3 - Developer Portal](https://developer.zebra.com/blog/announcement-printers-include-free-pdf-direct-link-os-63)
- [PDF Direct - Virtual Device Support | Zebra](https://www.zebra.com/us/en/support-downloads/software/printer-software/pdf-virtual-device.html)
- [Zebra Print User Guide (P1135994-03EN Rev A)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zebra-print-ug-en.pdf)
- [Zebra ZPL Programming Guide (SGD ip.port, ~HS/~HQES host status)](https://docs.zebra.com/us/en/printers/software/zpl-pg.html)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 17
>
> **Doğrulanamayan / eksik noktalar:**
>  - Browser Print JS API'sinin tam metod imzaları (writeToSelectedPrinter, readFromSelectedPrinter, getLocalDevices, sendThenRead) tek bir resmi API referans sayfasından doğrulanamadı; developer.zebra.com sayfaları WebFetch'e 403 döndü. Doğrulananlar: getDefaultDevice (asenkron), device.send(), Zebra.Printer.getStatus(). Kesin imzalar için BrowserPrint.js paketiyle birlikte gelen API docs veya cihaz üzerinde test gerekir.
>  - IPP job-status'un gerçek semantiği (hangi IPP job attribute'larının - job-state, job-state-reasons - dolduğu) cihaz üzerinde ipptool ile doğrulanmalı; kılavuz durumun sadece 'parser'a iletildi' seviyesinde olduğunu belirtiyor.
>  - ZDesigner v10 sürücüsünün en güncel tam sürüm numarası (release notes'ta v10.6.26.28275 görüldü) ve bi-directional job status'u Windows spooler'a ne ölçüde geri verdiği cihaz/ortam testiyle netleşir.
>  - Default IP Ports makalesinin (000031643) tam port tablosu JS-render'lı sayfa nedeniyle doğrudan çekilemedi; port değerleri PrintSecure, ZPL Programming Guide ve IPP/IPPS Configuration Guide'dan çapraz doğrulandı.
>  - Weblink/Cloud Connect için sabit bir dinleme portu yoktur (yazıcı dışa doğru WebSocket/TLS ile bir Weblink sunucusuna bağlanır); tam yapılandırma (weblink.ip.connX.*) ayrı bir derinlemesine inceleme gerektirir.
>  - 'Kağıda basıldı' kesin teyidi (true print-completion) hiçbir kanalda garanti değildir; bu, tasarım varsayımı olarak alınmalı, canlı ortamda doğrulanmalıdır.
