[← Dökümantasyon indeksi](index.md)

## Firmware (Aygıt Yazılımı) Yönetimi

Bu bölüm, Zebra Link-OS yazıcılarında firmware (Printer OS) dosyasının biçimini, dağıtım/yükleme yollarını, sürümleme mantığını, güncelleme adımlarını, downgrade sınırlarını, ilgili SGD komutlarını ve EU RED / Protected Mode kapsamında firmware indirmenin varsayılan olarak nasıl kısıtlandığını kapsar. Tüm komut sözdizimi, port numaraları ve değişken adları resmi Zebra kaynaklarından birebir alınmıştır.

---

### 1. Firmware biçimi ve dağıtım yolları

**Biçim.** Link-OS yazıcı işletim sistemi (Printer OS) firmware'i tek bir **`.zpl`** dosyası olarak dağıtılır. zebra.com destek sayfasından indirilen paket, çalıştırıldığında `.zpl` firmware dosyasını üreten kendinden ayıklamalı (self-extracting) bir çalıştırılabilir dosyadır (adlandırma tipik olarak `Vxx_xx_x.exe`) (kaynak: https://www.zebra.com/us/en/support-downloads/guided-help/firmware-upgrade-instructions.html ; https://support.zebra.com/article/Zebra-Printer-Firmware-Upgrade-Information). Link-OS etiket yazıcılarında Printer OS için standart biçim `.zpl`'dir; `.bin` uzantısı Link-OS Printer OS'unun standart dağıtım biçimi değildir (kart yazıcıları/farklı ürün hatları ayrı biçimler kullanabilir — bkz. gaps).

**Dağıtım / yükleme yolları.**

| Yöntem | Nasıl çalışır | Not / kaynak |
|---|---|---|
| Ham TCP (raw) port **9100** | `.zpl` firmware dosyası doğrudan yazıcının komut yorumlayıcısına (ip.port) gönderilir. Bu port CPCL/EPL/ZPL/SGD komutlarını da işler. | Varsayılan raw port `9100` (`ip.port`) (kaynak: PrintSecure Admin Guide, TCP RAW PORT) |
| **FTP** (port **21**) | Firmware dosyası FTP ile yazıcı dosya sistemine gönderilir/çalıştırılır. | `ip.ftp.enable` ile kontrol edilir; FTP servisi port 21'de çalışır (kaynak: PrintSecure Admin Guide, FTP SERVICE) |
| **Mirror** (FTP/**SFTP** sunucudan) | Yazıcı, merkezi bir sunucudaki `/appl` dizinini kontrol eder; firmware farklıysa indirir. SFTP yalnızca Link-OS yazıcılarda desteklenir. | Bkz. bölüm 3 – Mirror (kaynak: ZPL/Mirror Programming Guide) |
| **Printer Profile Manager Enterprise (PPME)** | Web tabanlı; firmware önce sunucuya yüklenir, ardından filoya profil/zamanlama ile dağıtılır. | Link-OS v5.0 ve üzeri gerektirir (kaynak: PPME User Guide P1139840) |
| **Zebra Setup Utilities (ZSU)** | Tek yazıcıya "Send file / Download Firmware" ile `.zpl` gönderir. | Bkz. bölüm 3 – ZSU (kaynak: ZSU destek makalesi) |
| Diğer araçlar | **ZDownloader** ve **ZebraNet Bridge** "Copy/Paste File" ile de `.zpl` gönderilebilir. | (kaynak: Zebra Printer Firmware Upgrade Information) |

**İlgili varsayılan portlar (Link-OS):**

| Servis | Port | SGD kontrolü |
|---|---|---|
| Raw TCP baskı / firmware | **9100** | `ip.port` |
| FTP | **21** | `ip.ftp.enable` |
| HTTP (web sayfaları) | **80** | `ip.http.enable` |
| HTTPS | **443** | `ip.https.enable` |

(kaynak: PrintSecure Printer Administration Guide P1099957-12EN). Not: SFTP standart olarak TCP 22, SNMP standart olarak UDP 161, bazı mobil yazıcılar raw baskı için 6101 kullanır; bu üç değer çekilen resmi metinde birebir doğrulanamadı (bkz. gaps).

---

### 2. Link-OS firmware sürümleme (V##.##.#Z)

Link-OS firmware sürümü **`V##.##.#Z`** biçimindedir; baştaki büyük sayı **OS branch** (dal) değeridir ve yazıcı modeline bağlıdır. Örnek gerçek sürümler: `V53.17.5Z`, `V68.18.7Z`, `V92.21.17Z` (kaynak: ZPL/Mirror Programming Guide, Mirror örneği; Link-OS Release Notes P1105470-18EN).

Model ↔ OS branch eşlemesi (Link-OS v7.0 Release Notes, Table 1 – Printer Firmware Versions):

| Model(ler) | OS Branch |
|---|---|
| QLn220 / QLn320 / QLn420 | V68 |
| ZT210 / ZT220 / ZT230 | V72 |
| ZQ510 / ZQ520 | V76 |
| ZD510 | V83 |
| ZD410D / ZD420 / ZD620 | V84 |
| ZQ610 / ZQ620 / ZQ630 | V85 |
| ZD220 / ZD230 / ZD888 | V89 |
| ZT411 / ZT421 | V92 |
| ZD421 / ZD621 | V93 |
| ZE511 / ZE521 | V94 |
| ZT510 / ZT610 / ZT620 (Link-OS 6.8 r2 ve sonrası) | V96 |
| ZT111 / ZT211 | V97 |

Yazıcının mevcut firmware sürümü SGD ile okunur:

```
! U1 getvar "appl.name"
```

`appl.name` "yazıcının firmware sürümünü" döndürür (örn. `V53.17.2Z`) (kaynak: SGD Command Reference, appl.name). Sürüm ayrıca yazıcı yapılandırma etiketinde ("Configuration Label") ve ~HS host status yanıtında yer alır.

---

### 3. Adım adım güncelleme akışı

#### 3.1 zebra.com'dan model bazında firmware indirme
1. **zebra.com/support** adresine gidin ve arama kutusuna yazıcı modelini girin.
2. Modelin destek sayfasında **Downloads** (İndirmeler) sekmesini açın.
3. **Firmware** kategorisini seçin; sağdaki oka tıklayınca **Download** düğmesi görünür ve en güncel paketi indirin.
4. İndirilen kendinden ayıklamalı dosyayı (`Vxx_xx_x.exe`) çalıştırın; bu, gönderilecek olan `.zpl` firmware dosyasını üretir.
(kaynak: https://www.zebra.com/us/en/support-downloads/drivers-operating-systems-firmware.html ; Firmware Upgrade Instructions)

#### 3.2 Zebra Setup Utilities (ZSU) ile yükleme
1. ZSU'yu açın ve yazıcıyı seçin → **Open Printer Tools**.
2. **Action** sekmesinde medyayı yükleyin → **Send file** (Dosya gönder).
3. **Browse (…)** ile Zebra'dan indirdiğiniz `.zpl` firmware dosyasını seçip gönderin.
4. Firmware sürümü yazıcıdakinden farklıysa indirme başlar (kaynak: ZD421/ZD621 User Guide – Updating Printer Firmware; ZSU destek makalesi).

**Güncelleme sırasında göstergeler ve dikkat edilecekler:**
- İndirme sırasında **data göstergesi yeşil yanıp söner**; ardından yazıcı yeniden başlar ve **tüm göstergeler yanıp söner**; doğrulama/kurulum sırasında **STATUS göstergesi sabit yeşil** olur; işlem sonunda yazıcı bir **configuration report** basar (kaynak: ZD421/ZD621 User Guide).
- Güncelleme sırasında **baskı işi göndermeyin**, **portu ayırmayın** ve **gücü kapatmayın**; işlem bitince yazıcı otomatik yeniden başlar (kaynak: Zebra Printer Firmware Upgrade Information).
- İletişim kesilirse yazıcının indirme durumunda kilitlenmesini önlemek için `device.download_connection_timeout` kullanılabilir (aşağıda).

#### 3.3 Mirror ile (FTP/SFTP sunucudan) firmware güncelleme
Mirror, yazıcının açılışta ve/veya düzenli aralıklarla merkezi bir FTP/SFTP sunucusuna bağlanıp güncelleme kontrol etmesini sağlar. Sunucudaki kök (root) dizin şu alt dizinleri içerir (kaynak: ZPL/Mirror Programming Guide – How Mirror Works):

| Dizin | Amaç | İzin |
|---|---|---|
| `<update-root>/appl` | **Firmware** güncellemeleri | read-only |
| `<update-root>/files` | Yazıcıda saklanacak dosyalar (font, grafik, şablon) | read-only |
| `<update-root>/commands` | Yazıcıya çalıştırılmak üzere gönderilen komutlar | read-only |
| `<feedback-root>` | Yazıcıdan geri bildirim (opsiyonel) | read/write |

Firmware güncelleme kuralları (kaynak: Mirror Process Details):
- Firmware dosyası **`<firmware version>.zpl`** biçiminde adlandırılmalıdır. Örn. `V53.17.5Z` için dosya adı **`V53.17.5Z.ZPL`** olmalıdır. Ad ile sürüm eşleşmezse güncelleme başarısız olur. Dosya adı **büyük/küçük harfe duyarlı değildir**.
- `/appl` dizininde **aynı anda yalnızca 1 dosya** bulunabilir; birden fazla dosya varsa firmware güncellemesi atlanır.
- Yazıcı, `/appl` içindeki dosya adının `<firmware version>` kısmını **kendi mevcut sürümüyle karşılaştırır**; birebir eşleşmezse dosyayı indirir, günceller ve **reset atarak** yeni firmware ile başlar. Önce firmware güncellenir (çünkü `/files` ve `/commands` içeriği yeni firmware'e bağımlı olabilir).

Örnek Mirror yapılandırması (kaynak: How to Set Up and Use Mirror):

```
! U1 SETVAR "ip.mirror.auto" "on"
! U1 SETVAR "ip.mirror.username" "printer"
! U1 SETVAR "ip.mirror.password" "printer"
! U1 SETVAR "ip.mirror.server" "10.14.5.133"
! U1 SETVAR "ip.mirror.path" "/all_printers/s4m/role1"
! U1 SETVAR "ip.mirror.feedback.auto" "on"
```

İlgili Mirror SGD'leri: `ip.mirror.auto`, `ip.mirror.server`, `ip.mirror.path`, `ip.mirror.username`, `ip.mirror.password`, `ip.mirror.freq` / `ip.mirror.freq_hours`, `ip.mirror.fetch`, `ip.mirror.error_retry`, `ip.mirror.feedback.path`, `ip.mirror.last_error`, `ip.mirror.success`, `ip.mirror.version` (kaynak: Mirror Printer Configuration). USB tabanlı ayna için `usb.mirror.*` (örn. `usb.mirror.enable`, `usb.mirror.path`, `usb.mirror.appl_path`).

> Not: FTP/SFTP ve USB mirror üzerinden çalıştırılan komut script'lerinde SGD değiştiren işlemler Protected Mode altında özel destek gerektirir; Zebra bu script'lere Protected Mode komutları eklemeyi önerir (kaynak: PrintSecure – Using provisioning services).

#### 3.4 PPME ile filo güncellemesi
PPME'de firmware **önce sunucuya yüklenir**, ardından tarayıcı üzerinden oluşturulan profiller/etiketleme ve zamanlama ile hedef yazıcılara dağıtılır. Link-OS v5.0 ve sonrası desteklenir (kaynak: PPME User Guide P1139840).

---

### 4. Downgrade / rollback mümkün mü?

- Genel kural: Uygun/uyumlu bir eski `.zpl` firmware dosyası yazıcıya gönderilerek downgrade yapılabilir (ZSU → Open Printer Tools → Action → Send file).
- **Kritik sınır:** v5.1 veya sonrasını çalıştıran **Industrial ve Desktop** yazıcılar, **Link-OS v5.1 öncesi** bir sürüme downgrade edilemez. v5.1 altına inme denenirse eski build **yüklenmez** ve yazıcı mevcut v5.1+ sürümünü kullanmaya devam eder. Neden: üretim sürekliliği ve flash bellek bileşenlerindeki değişiklik (yeni bileşenler v5.1 öncesiyle geriye dönük uyumlu değildir) (kaynak: https://support.zebra.com/article/Firmware-Downgraded-to-Versions-Earlier-Than-Link-OS-v-5-1).
- **Kurtarma / Forced Download Mode:** Bozuk veya çalışmayan bir Printer OS'u USB erişimiyle kurtarmak için Forced Download Mode vardır. Protected Mode etkin ve `device.allow_firmware_downloads` = `no` olsa bile bu mod yeni Printer OS yüklemeye izin verir; ancak bu senaryoda bir **decommission** yapılır: tüm kullanıcı verisi, ağ kimlik bilgileri ve **Protected Mode parolası/yapılandırması dahil silinir** ve yazıcının yeniden güvenli şekilde provizyonlanması gerekir (kaynak: PrintSecure – Printer OS Forced Download Mode).

---

### 5. İlgili SGD / komutlar

| Komut | İşlev | Örnek sözdizimi (birebir) |
|---|---|---|
| `appl.name` | Firmware sürümünü döndürür | `! U1 getvar "appl.name"` |
| `appl.option_board_version` | Kablosuz opsiyon kartı firmware sürümü | `! U1 getvar "appl.option_board_version"` |
| `device.allow_firmware_downloads` | Firmware indirmeye izin ver/verme | `! U1 setvar "device.allow_firmware_downloads" "no"` |
| `device.download_connection_timeout` | Veri gelmezse indirmeyi iptal etme süresi (sn). Değer: `"0"`–`"65535"`, varsayılan `"0"` (kapalı) | `! U1 setvar "device.download_connection_timeout" "0"` |
| `device.download_interactive_mode` | İndirme sırasında host'a JSON durum mesajları. `"on"`/`"off"`, varsayılan `"off"` | `! U1 setvar "device.download_interactive_mode" "on"` |
| `file.dir` | Dizin listesini gösterir (bellek konumu belirtin) | `! U1 do "file.dir" "R:"` |
| `file.dir_format` | `file.dir` çıktı biçimi: `"cpcl"` / `"zpl"` | `! U1 setvar "file.dir_format" "zpl"` |
| `ip.port` | Raw TCP baskı/firmware portu | `! U1 setvar "ip.port" "9100"` |
| `ip.ftp.enable` | FTP servisi (port 21) | `! U1 setvar "ip.ftp.enable" "off"` |
| `ip.mirror.*` | Mirror yapılandırması | `! U1 setvar "ip.mirror.auto" "on"` |

(kaynaklar: SGD Command Reference – appl.name, device.download_connection_timeout, device.download_interactive_mode, file.dir; PrintSecure Admin Guide – ip.port, ip.ftp.enable, device.allow_firmware_downloads).

`device.download_connection_timeout`: "Yazıcıya, belirtilen saniye içinde hiç indirme verisi alınmazsa firmware indirmesini iptal etmesini söyler. Süre aşılırsa indirme iptal edilir ve yazıcı otomatik yeniden başlar. Host iletişimi kesilirse yazıcının indirme durumunda kilitlenmesini önler." (kaynak: SGD Command Reference).

---

### 6. EU RED / Protected Mode etkisi (yeni cihazlarda firmware indirme varsayılan KAPALI)

- `device.allow_firmware_downloads` varsayılan değeri **konuma bağlıdır**:
  - **EMEA bölgesinde 1 Ağustos 2025'ten sonra satın alınan** yazıcılarda: **`"no"`** (firmware indirme varsayılan olarak KAPALI).
  - Diğer tüm yazıcılarda: **`"yes"`**.
  (kaynak: SGD Command Reference – device.allow_firmware_downloads.)
- **Advanced Security Mode (ASM)** Link-OS **7.4.2** ile geldi ve yazıcıyı "secure by default" duruma alıp **Protected Mode**'u etkinleştirir. **AB'de satılan yazıcılar bu modda kutudan çıkar** (`device.advanced_security_mode` = `advanced`); ilk açılışta parola belirlenmesi zorunludur. Bu modda `device.allow_firmware_downloads` dahil birçok servis varsayılan olarak **kapalı** gelir (kaynak: PrintSecure – Best Practices – Secure by Default).
- Firmware indirmeyi kalıcı kapatma:
```
! U1 setvar "device.allow_firmware_downloads" "no"
```
- **Kapalıyken tek seferlik firmware güncellemesine izin verme (önerilen yöntem):** Protected Mode `allow-next-firmware-download` operasyonu. Yönetici kimlik doğrulaması gerektirir; yazıcı bir sonraki Printer OS indirmesini kabul eder, güncelleme işlendikten sonra tekrar indirmeye kapanır (güç kesilir/reset olursa da iptal olur):
```
{}{
  "protect":{
    "authentication":{
      "username":"admin",
      "password":"< password >",
      "type":"basic"
    },
    "operation":"allow-next-firmware-download"
  }
}
```
Başarılı yanıt:
```
{} {"protect":{"status":0,"operation":"allow-next-firmware-download"}}
```
(kaynak: PrintSecure – Best Practices – Printer OS Download Protection.)
- Bu ayarların değiştirilmesini kilitlemek için Protected Mode'un etkin olması önerilir; ASM güvenlik ayarları factory reset sonrası da korunur. Filo genelinde güvenli kurulum için Zebra **Security Control Wizard** kullanılabilir (https://asr.zpc.zebra.com/index.html) (kaynak: PrintSecure; ZPC Security Control Wizard).

---

### Adım adım özet akış (önerilen)

1. **Mevcut sürümü öğren:** `! U1 getvar "appl.name"` ve model → OS branch uyumunu doğrula (bölüm 2).
2. **Doğru firmware'i indir:** zebra.com/support → model → Downloads → Firmware → `Vxx_xx_x.exe` → çalıştır → `.zpl` üret (bölüm 3.1).
3. **(EU RED / Protected Mode ise) indirmeyi geçici aç:** `allow-next-firmware-download` protect komutunu gönder (bölüm 6).
4. **Firmware'i gönder:** Tek yazıcı için ZSU "Send file"; filo için Mirror `/appl` veya PPME; ham gönderim için TCP 9100 / FTP 21 (bölüm 1, 3).
5. **Kesintiye izin verme:** Baskı işi gönderme, portu ayırma, gücü kesme; isteğe bağlı `device.download_connection_timeout` ile takılmaya karşı koru.
6. **Doğrula:** Yazıcı otomatik restart edip configuration report bastıktan sonra tekrar `! U1 getvar "appl.name"` ile yeni sürümü teyit et.
7. **Güvenliği geri kur:** Gerekirse `device.allow_firmware_downloads` = `no` bırak; Protected Mode etkin kalsın.

---

## Kaynaklar

- [Link-OS PrintSecure Printer Administration Guide (P1099957-12EN)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf)
- [Link-OS Release Notes v7.0 (P1105470-18EN) – Printer Firmware Versions / OS Branch](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/release-notes/Link-OS-v7.0-ReleaseNotes.pdf)
- [ZPL/SGD/Mirror Programming Guide – How Mirror Works](https://docs.zebra.com/us/en/printers/software/zpl-pg/mirror/mirror-overview/requirements/how-mirror-works.html)
- [ZPL/Mirror Programming Guide – Mirror FTP Server Configuration](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-mirror-mirror/c-zpl-mirror-configuration/c-zpl-mirror-mirror-ftp-server-configuration.html)
- [SGD Command Reference – device.download_connection_timeout](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-sgd-printer-commands/r-sgd-device-download-connection-timeout.html)
- [SGD Command Reference – file.dir](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-sgd-printer-commands/r-sgd-file-dir.html)
- [ZD421/ZD621 Desktop Printers User Guide – Updating Printer Firmware](https://docs.zebra.com/us/en/printers/desktop/zd421-and-zd621-desktop-printers-user-guide/c-zd421-zd621-ug-maintenance/t-zd620-zd420-ug-updating-printer-firmware.html)
- [Zebra Setup Utilities – Downloading ZSU / Configuring Printer Settings](https://supportcommunity.zebra.com/s/article/Zebra-Setup-Utilities-Downloading-ZSU-Configuring-Printer-Settings?language=en_US)
- [Upgrading Zebra Printer Firmware (Firmware Upgrade Information)](https://support.zebra.com/article/Zebra-Printer-Firmware-Upgrade-Information)
- [Zebra Firmware Upgrade Instructions (Guided Help)](https://www.zebra.com/us/en/support-downloads/guided-help/firmware-upgrade-instructions.html)
- [Drivers, Operating Systems, Firmware (download-by-model)](https://www.zebra.com/us/en/support-downloads/drivers-operating-systems-firmware.html)
- [Firmware Downgraded to Versions Earlier Than Link-OS v.5.1](https://support.zebra.com/article/Firmware-Downgraded-to-Versions-Earlier-Than-Link-OS-v-5-1)
- [Printer Profile Manager Enterprise (PPME) User Guide P1139840](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/ppme-ug-en.pdf)
- [Zebra Security Control Wizard (ZPC / EU RED)](https://asr.zpc.zebra.com/index.html)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 14
>
> **Doğrulanamayan / eksik noktalar:**
>  - SFTP (TCP 22) ve SNMP (UDP 161) port numaraları ile bazı mobil yazıcıların raw baskı için kullandığı 6101 portu, çekilebilen resmi Zebra metninde birebir doğrulanamadı; sadece 9100/21/80/443 PrintSecure'dan birebir teyitli.
>  - docs.zebra.com sayfaları JavaScript ile render edildiğinden bazı SGD/Mirror sayfalarının içeriği doğrudan HTML olarak çekilemedi; içerik resmi ZPL/SGD/Mirror Programming Guide PDF'inden ve PrintSecure PDF'inden doğrulandı.
>  - '.bin' biçiminin Link-OS Printer OS firmware'i için geçerli olmadığı değerlendirildi; ancak kart yazıcıları (ZXP), print server veya diğer ürün hatlarında .bin kullanımı ayrıca doğrulanmalı.
>  - PPME içinde firmware yükleme ekran-adım (tık yolu) detayı PPME User Guide PDF'inden birebir çekilmedi; yalnızca 'önce sunucuya yükle, sonra dağıt' ve Link-OS v5.0+ gereksinimi teyit edildi.
>  - EU RED siber güvenlik yükümlülüğünün yürürlük tarihi olarak resmi Zebra SGD dokümanı 'EMEA'da 1 Ağustos 2025 sonrası' ifadesini kullanıyor; bazı üçüncü taraf kaynaklardaki '1 Ekim 2025' tarihi resmi Zebra kaynağıyla doğrulanamadı.
>  - ZDownloader aracının güncel adı/durumu (Zebra Downloader olarak yeniden adlandırma) resmi indirme sayfasından birebir teyit edilmedi.
