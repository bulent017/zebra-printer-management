[← Dökümantasyon indeksi](index.md)

## SDK'lar ve Programatik Yonetim

Zebra yazicilari; masaustu uygulamalardan, mobil uygulamalardan, web tarayicilarindan ve backend servislerinden programatik olarak surulebilir. Zebra bunun icin bir dizi resmi bilesen sunar: dogrudan kod yazan gelistiriciler icin **Link-OS Multiplatform SDK** ve **Browser Print**, Android tarafinda hazir surucu/uygulamalar (**PrintConnect**, **Print Station**), kurulum icin **Printer Setup Utility / Nucleus Connector**; resmi bir SDK'nin bulunmadigi ortamlar (ornek: Node.js) icinse yazicinin acik TCP portlari, SNMP ve FTP arayuzleri kullanilir. Asagida her yol resmi kaynaklara dayali olarak ele alinmaktadir.

---

### 1. Link-OS Multiplatform SDK

Link-OS Multiplatform SDK, PC / akilli telefon / tablet uzerinde etiket ve makbuz baski uygulamalari gelistirmek icin ortak bir API sunar (kaynak: https://www.zebra.com/us/en/software/printer-software/multiplatform-sdk.html). SDK, her platform icin **ayri paketler** halinde dagitilir ve paketler farkli surum numaralari tasir.

#### Desteklenen platformlar ve paket surumleri

Asagidaki liste TechDocs Link-OS 2-13 indirme sayfasindan birebir alinmistir (kaynak: https://techdocs.zebra.com/link-os/2-13/):

| Platform / paket | Dil | Surum (2-13 dagitiminda) |
|---|---|---|
| Android | Java | 2.12.3968 |
| Android BTLE | Java | 2.12.3968 |
| iOS | Objective-C | 1.5.1049 |
| PC-Java | Java | 2.12.3968 |
| PC-.NET | C# ve VB.NET | 2.13.898 |
| PC-Card-Java (kart yazicilari) | Java | 2.12.3968 |
| Web Services | Java | 2.12.3968 |
| Xamarin (cross-platform) | C# | 1.1.75 |

Zebra ayrica iOS ve Android icin cross-platform gelistirmeyi kapsayan bir **.NET MAUI** araci da sunar (kaynak: https://www.zebra.com/us/en/software/printer-software/multiplatform-sdk.html). Not: SDK'da ayri C (Objective-C haricinde saf C) paketi bulunmaz; native diller Java (Android), Objective-C (iOS) ve C#/.NET'tir.

#### Temel yetenekler ve API akisi

SDK'nin cekirdek soyutlamasi `Connection` arayuzudur; tum kanal turleri (TCP, Bluetooth, USB) bu arayuzu uygular (kaynak: http://link-os.github.io/android/v2.9.2275/documentation/index-all.html).

| Islev | Sinif / metot (Android/Java API) |
|---|---|
| Baglanti acma/kapama | `Connection.open()`, `Connection.close()`, `Connection.isConnected()` |
| Ham veri gonderme/okuma | `Connection.write(byte[])`, `Connection.read()`, `Connection.sendAndWaitForResponse(byte[])`, `Connection.bytesAvailable()` |
| TCP baglanti | `TcpConnection(String address, int port)`; sabitler `TcpConnection.DEFAULT_ZPL_TCP_PORT` = **9100**, `TcpConnection.DEFAULT_CPCL_TCP_PORT` = **6101** |
| Bluetooth baglanti | `BluetoothConnection(String macAddress)`, ayrica `BluetoothConnectionInsecure` |
| Yazici nesnesi olusturma | `ZebraPrinterFactory.getInstance(Connection)`, `ZebraPrinterFactory.getLinkOsPrinter(Connection)` |
| Dosya/komut gonderme (doPrint karsiligi) | `ZebraPrinter.sendFileContents(String filePath)` (ZPL/CPCL/SGD dosyasini yaziciya gonderir) |
| SGD ayar okuma/yazma | `ZebraPrinterLinkOs.getSettingValue(String settingId)`, `ZebraPrinterLinkOs.setSetting(String settingId, String value)` (getter `getSettingValue`, setter `setSetting`'dir; `setSettingValue` adinda bir metot yoktur — kaynak: SettingsProvider arayuzu, https://techdocs.zebra.com/link-os/2-13/android/content/com/zebra/sdk/settings/settingsprovider) |
| SGD statik yardimcilari | `SGD.SET(String setting, String value, Connection)`, `SGD.GET(String setting, Connection)`, `SGD.DO(String action, String value, Connection)` |
| Durum sorgulama | `ZebraPrinter.getCurrentStatus()` -> `PrinterStatus` (`isReadyToPrint`, `isHeadOpen`, `isPaperOut`, `isRibbonOut`, `isPaused` ...) |
| Kesif (discovery) | `NetworkDiscoverer.findPrinters(DiscoveryHandler)`, `NetworkDiscoverer.directedBroadcast(...)`, `BluetoothDiscoverer.findPrinters(Context, DiscoveryHandler)`, `UsbDiscoverer.findPrinters(Context, DiscoveryHandler)`; geri cagri `DiscoveryHandler.foundPrinter(DiscoveredPrinter)` / `discoveryFinished()` / `discoveryError(String)` |
| SNMP ile yonetim | `SnmpPrinter(String address)` / `SnmpPrinter(String address, String getCommunityName, String setCommunityName)`; `getOidValue(String oid)`, `setOidValue(String oid, String value)` (kaynak: https://techdocs.zebra.com/link-os/2-13/pc/content/com/zebra/sdk/printer/snmpprinter) |

Tipik akis: bir `Connection` acilir -> `ZebraPrinterFactory.getInstance(connection)` ile `ZebraPrinter` alinir -> `getCurrentStatus()` ile durum kontrol edilir -> gerekli SGD ayarlari yapilir -> `sendFileContents(...)` ile is gonderilir -> `close()` (kaynak: https://techdocs.zebra.com/link-os/2-12/bestpractices/).

SGD komutlari yaziciya ham metin olarak da gonderilebilir; ornekler:

```text
! U1 setvar "device.languages" "zpl"
! U1 getvar "device.languages"
! U1 setvar "media.darkness" "20"
```

Ayni komutlar SDK icinden `SGD.SET("device.languages","zpl",connection)` ve `SGD.GET("device.languages", connection)` seklinde cagrilir (kaynak: https://developer.zebra.com/docs/printer-setup-sendfiletoprinter).

**Cok kanalli baglanti (ayni anda baski + durum):** SDK'nin `ConnectionBuilder` / Multichannel baglantisi, baski kanali (9100) ve durum kanali (9200) icin iki ayri soket acar. `"TCP_MULTI:192.168.1.4"` varsayilan portlari kullanir; `"TCP_MULTI:192.168.1.4:1234:5678"` baski icin 1234, durum icin 5678 portunu kullanir (kaynak: https://techdocs.zebra.com/link-os/2-15/pc_net/content/html/ba1a1ca6-598d-aaed-da69-e709a68b7eac).

---

### 2. Zebra Browser Print (tarayici / JavaScript)

Zebra Browser Print, "web sayfalarinin Zebra yazicilariyla haberlesmesini saglayan bir betik ve son-kullanici uygulamasi" olarak tanimlanir (kaynak: https://www.zebra.com/content/dam/zebra_new_ia/en-us/solutions-verticals/product/Software/Printer%20Software/Link-OS/browser-print/zebra-browser-print-user-guide-v1-3-en-us.pdf). Istemci makinede arka planda calisan yerel bir uygulama kurulur; sayfaya eklenen **BrowserPrint.js** kutuphanesi bu yerel servisle konusarak istemciye bagli yazicilara erisir.

- **Desteklenen OS (v1.3 kullanim kilavuzu):** Windows 7, Windows 10 ve macOS X 10.10 (Yosemite) ve uzeri. Tarayicilar: Chrome 75+, Firefox 70+, Internet Explorer 11+, Edge 44+, Opera 65+, Safari 13+ (kaynak: ayni PDF, "Supported Features" tablosu).
- **Baglanti tipleri:** v1.3 kilavuzunda **USB ve Network**. Guncel urun sayfasina gore Android surumunde **Network ve Bluetooth**, Windows/macOS'ta **Network ve USB** desteklenir (kaynak: https://www.zebra.com/us/en/support-downloads/software/printer-software/browser-print.html).
- **Baski dili / goruntu:** ZPL II; JPG, PNG veya Bitmap goruntu basimi (URL ile).
- **Port kullanimi / uyumsuzluk:** Browser Print, istemci bilgisayarinin **9100 veya 9101** portlarini RAW baski icin kullanir; bu portlari kullanan baska bir yazilim varsa (ornek: CardStudio) Browser Print calismaz (kaynak: ayni PDF, "Incompatibilities").
- **Kisitlar:** Firmware ve fontlar bu programla yuklenemez; yaziciya indirme icin **2 MB** ust siniri vardir; iki yonlu haberlesme yalnizca belirli `^H` / `~H` ZPL komutlarini (`^HZA` haric) ve sinirli bir SGD kumesini destekler (`device.languages`, `device.friendly_name`, `media.speed`, `print.tone`, `file.dir`, `interface.network.active.ip_addr` vb.) (kaynak: ayni PDF, "Limitations" ve "Supported Features").

**Sayfaya dahil etme ve API:** Kutuphane bir `<script>` etiketiyle eklenir:

```html
<script type="text/javascript" src="js/BrowserPrint-[version].min.js"></script>
```

Baslica JavaScript API metotlari:

```javascript
// Varsayilan cihazi al
BrowserPrint.getDefaultDevice("printer", function(device){ /* ... */ }, function(error){ /* ... */ });

// Yerel cihazlari listele (kesif)
BrowserPrint.getLocalDevices(function(deviceList){ /* ... */ }, function(error){ /* ... */ }, "printer");

// Yaziciya ZPL/SGD gonder
selected_printer.send("^XA^FO50,50^A0N,50,50^FDHello^FS^XZ", success, error);

// Yaziciyi sorgula (gonder + oku)
selected_printer.sendThenRead("~HQES", function(text){ /* durum yaniti */ }, error);
```

(kaynaklar: yukaridaki v1.3 PDF; https://www.zebra.com/us/en/support-downloads/software/printer-software/browser-print.html). Browser Print ("Android/Windows/macOS uygulamasi + JavaScript Library") istek bazinda indirme formlariyla dagitilir.

---

### 3. Android tarafi: PrintConnect, Print Station ve Intent'ler

#### 3.1 PrintConnect (Android surucu, Intent tabanli)

PrintConnect, uygulamanizdaki degisken veriyi bir **ZPL sablonu** ile birlestirip yaziciya basan bir Android surucu uygulamasidir; kablolu/kablosuz/Bluetooth uzerinden iMZ, QLn, ZQ, ZD, ZT gibi Zebra DNA modellerini destekler ve Android 8.x-13.x uzerinde calisir (kaynak: https://www.zebra.com/us/en/software/printer-software/print-connect.html). Uygulama, PrintConnect ile **Android Intent** mesajlasmasi uzerinden haberlesir.

PrintConnect User Guide (P1082444-001) uygulamanin sundugu servisleri ve `Intent` extra anahtarlarini birebir listeler (kaynak: https://www.zebra.com/content/dam/zebra_new_ia/en-us/solutions-verticals/product/Software/Printer%20Software/Link-OS/print-connect/PC-UserGuide-P1082444-001.pdf):

| Islem | Intent servis adi (fully-qualified) | Onemli extra anahtarlari |
|---|---|---|
| Sablonla baski | `com.zebra.printconnect.print.TemplatePrintService` | `...PrintService.TEMPLATE_FILE_NAME` (String), `...VARIABLE_DATA` (HashMap<String,String>), `...RESULT_RECEIVER` (ResultReceiver) |
| Icerikle sablon baski | `com.zebra.printconnect.print.TemplatePrintWithContentService` | `...TEMPLATE_DATA` (byte[]), `...VARIABLE_DATA` (HashMap), `...RESULT_RECEIVER` |
| Satir baski passthrough | `com.zebra.printconnect.print.LinePrintPassthroughService` | `...LINE_PRINT_DATA` (byte[]), `...RESULT_RECEIVER` |
| Ham passthrough (ZPL/SGD) | `com.zebra.printconnect.print.PassthroughService` | `...PASSTHROUGH_DATA` (byte[]), `...RESULT_RECEIVER` |
| Goruntu baski | `com.zebra.printconnect.print.GraphicPrintService` | `...GRAPHIC_FILE_NAME` (String), rotation/margin/scale extralari, `...RESULT_RECEIVER` |
| Yazici durumu | `com.zebra.printconnect.print.GetPrinterStatusService` | `...RESULT_RECEIVER` |
| Secili yaziciyi birak | `com.zebra.printconnect.print.UnselectPrinterService` | `...RESULT_RECEIVER` |

Sonuc/hata, `com.zebra.printconnect.PrintService.RESULT_RECEIVER` extra'si (bir `ResultReceiver`) ile geri doner; hata metni `com.zebra.printconnect.PrintService.ERROR_MESSAGE` anahtarindan okunur (kaynak: ayni PDF). Ornek (Template Print):

```java
Intent intent = new Intent();
intent.setComponent(new ComponentName(
    "com.zebra.printconnect",
    "com.zebra.printconnect.print.TemplatePrintService"));
intent.putExtra("com.zebra.printconnect.PrintService.TEMPLATE_FILE_NAME", "PriceTagTemplate.zpl");
intent.putExtra("com.zebra.printconnect.PrintService.VARIABLE_DATA", variableData);
intent.putExtra("com.zebra.printconnect.PrintService.RESULT_RECEIVER", buildIPCSafeReceiver(...));
```

Platform notlari:
- **Android 8 (Oreo) ve uzeri:** baska bir uygulamaya intent gonderirken `startForegroundService()` kullanilmalidir; PrintConnect v1.2.95'ten itibaren tum `startService()` cagrilari foreground service cagrisiyla degistirilmelidir (kaynak: https://developer.zebra.com/blog/using-printconnect-apps-built-android-11-or-higher).
- **Android 11 (API 30) ve uzeri:** paket gorunurlugu kisitlamasi nedeniyle cagiran uygulamanin `AndroidManifest.xml` icinde PrintConnect paketini bildirmesi gerekir:

```xml
<queries>
    <package android:name="com.zebra.printconnect" />
</queries>
```
(kaynak: ayni blog yazisi).

#### 3.2 Print Station

Print Station, LCD'siz masaustu yazicilarla dahi PC'siz calisabilen bir Android uygulamasidir; cihazda/yazicida depolanan ZPL sablonlarini listeler, baski aninda veri girisi icin ekran istemleri uretir ve kamerayla barkod okutup veri girisine izin verir; USB, Bluetooth veya WLAN uzerinden ZPL yazicilara basar (kaynak: https://www.zebra.com/us/en/products/software/barcode-printers/link-os/print-station.html). Sablonlar ZebraDesigner ile tasarlanip yaziciya/cihaza yuklenir.

---

### 4. Zebra Printer Setup Utility / Nucleus Connector

Zebra Printer Setup Utility (Android'de artik **Zebra Nucleus Connector** adiyla), Zebra termal yazicilarini kurmak ve yapilandirmak icin ucretsiz mobil uygulamadir; yaziciya Bluetooth, Bluetooth LE, Wi-Fi, kablolu veya NFC ile baglanip baglanti, medya, baski kalitesi, kalibrasyon ve yazici dili gibi parametreleri sihirbazlarla ayarlar (kaynak: https://www.zebra.com/us/en/software/printer-software/zebra-setup-utility.html). Resmi Android kullanim kilavuzu: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/psu-android-ug-en.pdf. Masaustu tarafinda **Zebra Setup Utilities (ZSU)** ayrica "Send File" ile yaziciya ham dosya/firmware gonderme imkani verir.

---

### 5. Resmi SDK olmayan ortamlar icin pratik yol (ornek: Node.js)

Node.js gibi resmi Zebra SDK'si bulunmayan ortamlarda, yazicinin acik ag arayuzleri dogrudan kullanilir. Zebra Link-OS yazicilarinin varsayilan portlari (kaynak: https://supportcommunity.zebra.com/s/article/000031643 ; https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf):

| Port | Protokol | SGD / servis | Amac |
|---|---|---|---|
| **9100** | TCP | `ip.port` | Ham (RAW) ZPL/CPCL baski kanali; SDK sabiti `DEFAULT_ZPL_TCP_PORT` |
| **6101** | TCP | - | Zebra mobil yazicilar icin varsayilan ham port (`DEFAULT_CPCL_TCP_PORT`) (kaynak: https://supportcommunity.zebra.com/s/article/Default-Port-Number-for-Zebra-Mobile-Printers-is-6101) |
| **9200** | TCP | `ip.port_json_config` | JSON bicimli SGD ile durum/yapilandirma kanali (TCP_MULTI'de status channel) |
| (yapilandirilabilir) | TCP | `ip.port_alternate` | Alternatif ham port |
| (yapilandirilabilir) | TCP | `ip.port_single_conn` | Tek baglantili port |
| **80** | TCP | HTTP servisi | Yazicinin dahili web sayfalari |
| **443** | TCP | HTTPS servisi | Yazicinin guvenli web sayfalari |
| **21** | TCP | `ip.ftp.enable` | FTP; dosya yukleme ve firmware gonderme |
| **515** | TCP | `ip.lpd.enable` | LPD baski protokolu (Unix/Linux/macOS) |
| **161** | UDP | SNMP servisi | SNMP ile okuma/yazma (standart SNMP portu) |
| Telnet/WSS | TCP | Raw Telnet / Weblink | Raw Telnet ve buluta giden Weblink (WebSocket) baglantisi |

Pratik desenler:

1. **9100'e ham soket (ZPL/SGD):** TCP 9100'e baglanip ZPL is'i veya `! U1 setvar/getvar` SGD komutlarini gondermek yeterlidir. Ornek durum sorgusu ZPL: `~HS` (host status), `~HQES` (hata/uyari durumu). Node.js'te bu, standart `net.Socket` ile yapilir.
2. **9200 JSON durum/yapilandirma:** Durum ve config sorgulari icin JSON bicimli SGD kabul eden `ip.port_json_config` (9200) portu kullanilir; boylece 9100 baski yaparken durum es zamanli okunabilir.
3. **SNMP (net-snmp benzeri kutuphaneler):** SNMP UDP 161 uzerinden standart Printer MIB / Host Resources MIB ve Zebra'nin kurumsal (private enterprise) OID kokunden okuma/yazma yapilir. Zebra kurumsal OID koku **1.3.6.1.4.1.10642**'dir (kaynak: https://oid-base.com/get/1.3.6.1.4.1.10642). SDK karsiligi `SnmpPrinter.getOidValue/setOidValue` olup varsayilan community adi "public"tir (kaynak: https://techdocs.zebra.com/link-os/2-13/pc/content/com/zebra/sdk/printer/snmpprinter). Node.js'te `net-snmp` gibi bir kutuphane bu OID'lere karsi kullanilabilir.
4. **FTP ile firmware:** Firmware, Zebra destek sayfasindan `.zip` olarak indirilip icinden `.zpl` firmware dosyasi cikarilir ve **standart FTP (port 21)** ile yaziciya `put` edilir; alternatifler ZDownloader ve Zebra Setup Utilities "Send File"dir (kaynaklar: https://support.zebra.com/article/Zebra-Printer-Firmware-Upgrade-Information ; https://supportcommunity.zebra.com/s/article/000031643). FTP ayni sekilde yazicinin dosya sistemine sablon/font/grafik yuklemek icin de kullanilir.

> Guvenlik notu: Bu portlarin cogu PrintSecure ile SGD uzerinden kapatilabilir/kilitlenebilir (ornek: `! U1 setvar "ip.ftp.enable" "off"`, `! U1 setvar "ip.lpd.enable" "off"`). Uretim ortaminda kullanilmayan servisleri kapatmak onerilir (kaynak: PrintSecure Administration Guide).

---

### 6. Bir MDM/backend'in hangi bileseni secmesi gerektigi (pratik not)

| Senaryo | Onerilen bilesen |
|---|---|
| Masaustu/servis (Java, C#/.NET) uygulamasindan tam kontrol (baski, SGD, kesif, durum) | Link-OS Multiplatform SDK (PC-Java / PC-.NET) |
| iOS / Android native mobil uygulama | Link-OS SDK (Objective-C / Java), veya kod yazmadan sablon baski icin Android'de PrintConnect |
| Web tabanli (JavaScript) POS/etiket uygulamasi, istemciye bagli yaziciya baski | Browser Print + BrowserPrint.js |
| Android'de sablon-tabanli, dusuk kodlu baski | PrintConnect (Intent) veya Print Station |
| Toplu yazici kesfi, envanter, durum izleme ve firmware dagitimi (fleet/MDM backend) | SNMP (UDP 161, OID koku 1.3.6.1.4.1.10642) ile izleme; firmware/dosya icin FTP (21); baski/durum icin ham TCP 9100 / JSON 9200; ayrica Zebra Printer Profile Manager Enterprise (PPME) tercih edilebilir |
| Yazici on-kurulum ve saha yapilandirmasi (kod gerektirmeyen) | Zebra Printer Setup Utility / Nucleus Connector (mobil), Zebra Setup Utilities (masaustu) |

Bir MDM backend'i icin tipik bilesim: **envanter/durum icin SNMP**, **firmware ve profil/sablon dagitimi icin FTP**, **anlik baski/durum icin ham TCP 9100 (+ JSON 9200)**; kod-tabanli entegrasyon gerekiyorsa sunucu tarafinda **Link-OS PC-Java/.NET SDK** en genis yetenek setini sunar.

---

## Kaynaklar

- [Zebra Link-OS SDK — SettingsProvider arayuzu (getSettingValue / setSetting metotlari)](https://techdocs.zebra.com/link-os/2-13/android/content/com/zebra/sdk/settings/settingsprovider)
- [Zebra Multiplatform SDK (urun/ozet sayfasi)](https://www.zebra.com/us/en/software/printer-software/multiplatform-sdk.html)
- [TechDocs Link-OS 2-13 indirme sayfasi (platform/paket surumleri)](https://techdocs.zebra.com/link-os/2-13/)
- [Zebra Link-OS SnmpPrinter sinifi (getOidValue/setOidValue, community adi)](https://techdocs.zebra.com/link-os/2-13/pc/content/com/zebra/sdk/printer/snmpprinter)
- [Zebra Browser Print User Guide v1.3 (PDF)](https://www.zebra.com/content/dam/zebra_new_ia/en-us/solutions-verticals/product/Software/Printer%20Software/Link-OS/browser-print/zebra-browser-print-user-guide-v1-3-en-us.pdf)
- [Zebra PrintConnect (urun sayfasi)](https://www.zebra.com/us/en/software/printer-software/print-connect.html)
- [Zebra kurumsal (enterprise) OID koku 1.3.6.1.4.1.10642](https://oid-base.com/get/1.3.6.1.4.1.10642)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 7
