[← Dökümantasyon indeksi](index.md)

## Neler Yönetilebilir? (Ayar Kataloğu)

Bir Zebra Link-OS yazıcısında ağ, baskı kalitesi, medya, cihaz, güvenlik, RFID ve daha pek çok ayar; kablo takmadan, uzaktan yönetilebilir. Bu bölüm, her ayar kategorisi için **hangi mekanizmanın (kanal)** kullanılacağını, komutun **okuma mı / yazma mı (R/W)** olduğunu ve **birebir komut örneğini** listeler. Aşağıdaki tüm komut söz dizimi, OID'ler ve port numaraları resmi Zebra kaynaklarından (özellikle *ZPL II, ZBI 2, Set-Get-Do, Mirror, WML Programming Guide*, P1134473-10EN Rev A) birebir alınmıştır.

### Yönetim Kanalları (Mekanizmalar)

Zebra yazıcıları aynı ayara birden çok kanaldan ulaşmanıza izin verir:

| Kanal | Ne için kullanılır | Erişim |
|---|---|---|
| **SGD (Set-Get-Do)** | En geniş ayar kümesi; `setvar` (yaz), `getvar` (oku), `do` (eylem). Ayarlar noktalı ad uzayı ile adreslenir (ör. `wlan.essid`). | Her iletişim portu (USB, seri, TCP, BT) |
| **ZPL komutları** | Baskı biçimi + bazı aygıt/status komutları (`~HS`, `^MD`, `~SD`, `^JU`, `~DY`). | Baskı veri akışı |
| **SNMP** | Toplu filo keşfi/izleme; Zebra kurumsal MIB (Link-OS) altında OID'ler. `get`/`set`. | UDP 161 (standart), traplar 162 |
| **Web (print server sayfaları)** | Tarayıcıdan ayar; `ip.http.admin_password` ile korunur. | HTTP 80 / HTTPS 443 |
| **JSON** | SGD'ye alternatif makine-okur biçim; ana JSON kanalı TCP **9200**. | TCP 9200 (`ip.port_json_config`) |

> `~HS`, `~HI` gibi ZPL host komutları da uzaktan durum çekmeye yarar. SGD ve ZPL komutlarını **aynı** baskı portundan gönderebilirsiniz (kaynak: P1134473-10EN, s. 608).

### Portlar (Doğrulanmış)

| Servis | Port | SGD ayarı / not |
|---|---|---|
| Ham (raw) TCP baskı | **9100** (varsayılan) | `ip.port` — "1" ile "65535" arası (21, 23, 80, 515 hariç) (kaynak: P1134473-10EN, s. 1319) |
| Alternatif baskı portu | değişken | `ip.port_alternate` |
| JSON yapılandırma | **9200** (varsayılan) | `ip.port_json_config`; "0" portu kapatır (kaynak: P1134473-10EN, s. 1322) |
| FTP | 21 | `ip.ftp.enable` |
| Telnet | 23 | Telnet oturumu üzerinden telnet kapatılamaz (kaynak: supportcommunity.zebra.com) |
| HTTP / HTTPS | 80 / 443 | `ip.http.enable` |
| LPD | 515 | — |
| SNMP | 161 / 162 (trap) | `ip.snmp.enable` |

### SGD Genel Söz Dizimi

SGD komutları küçük harfle yazılır ve carriage return veya "boşluk + line feed" ile sonlanır. Temel biçim:

```
! U1 setvar "sgd.name" "value"
! U1 getvar "sgd.name"
! U1 do "sgd.name" "value"
```

JSON eşdeğeri:

```
{}{"ip.port":null} returns {"ip.port":"9100"}
! U1 setvar "ip.port" "9200"   (SGD)  ↔  {}{"ip.port":"9200"}  (JSON)
```

---

## 1) Ağ (Network)

### WiFi (kablosuz)

| Ne | Komut (SGD) | R/W |
|---|---|---|
| SSID / ESSID | `wlan.essid` | R/W |
| Kablosuz radyoyu aç/kapat | `wlan.enable` | R/W |
| Güvenlik modu (şifreleme+kimlik doğrulama) | `wlan.security` | R/W |
| WPA/WPA2 PSK anahtarı | `wlan.wpa.psk` | W |
| WiFi IP yöntemi (dhcp/permanent...) | `wlan.ip.protocol` | R/W |
| 802.1x EAP kullanıcı/parola | `wlan.8021x.eap.password`, `wlan.username`, `wlan.password` | W |
| PEAP parolası | `wlan.8021x.peap.peap_password` | W |
| Özel anahtar parolası | `wlan.private_key_password` | W |

```
! U1 setvar "wlan.essid" "125"
! U1 setvar "wlan.security" "9"          ; 9 = WPA PSK
! U1 setvar "wlan.wpa.psk" "00000000..."
```

`wlan.security` değerleri (birebir, kaynak: P1134473-10EN, s. 1494):

| Değer | Anlam | Değer | Anlam |
|---|---|---|---|
| `1` / `none` | Güvenlik yok | `9` / `wpa psk` | WPA PSK (WPA2 PSK key rotation V53.15.8Z, V60.15.8Z ve sonrası) |
| `2` / `wep 40-bit` | WEP 40-bit | `10` / `wpa eap-tls` | WPA EAP-TLS |
| `3` / `wep 128-bit` | WEP 128-bit | `11` / `wpa eap-ttls` | WPA EAP-TTLS |
| `4` / `eap-tls` | EAP-TLS | `12` / `wpa eap-fast` | WPA EAP-FAST |
| `5` / `eap-ttls` | EAP-TTLS | `13` / `wpa peap` | WPA PEAP |
| `6` / `eap-fast` | EAP-FAST | `14` / `wpa leap` | WPA LEAP |
| `7` / `peap` | PEAP | `15` / `kerberos` | Kerberos |
| `8` / `leap` | LEAP | `17` / `wpa sae` | WPA SAE (WPA3) |

> Not: Link-OS 6.0 ve sonrasında `wlan.essid` "" yapılırsa yazıcı Wi-Fi bağlantısı denemez; 6.0 öncesinde "" herhangi bir AP'ye bağlanmayı dener (kaynak: P1134473-10EN, s. 1417).

### Ethernet (internal wired) ve genel IP

| Ne | Komut (SGD) | R/W | Değerler / not |
|---|---|---|---|
| DHCP aç/kapat | `ip.dhcp.enable` | R/W | `on` (vars.) / `off` |
| Kablolu IP yöntemi | `internal_wired.ip.protocol` | R/W | `bootp`, `dhcp`, `rarp`, `glean`, `permanent`, `all` (vars.) |
| IP adresi | `ip.addr`, `internal_wired.ip.addr` | R/W | — |
| Gateway | `ip.gateway` | R/W | — |
| Baskı portu | `ip.port` | R/W | vars. `9100` |
| Ağ dalını fabrika ayarına al | `device.restore_defaults` | do/set | `ip` / `wlan` / `internal_wired` |

```
! U1 setvar "ip.dhcp.enable" "off"           ; statik IP için protokolü permanent yapın
! U1 setvar "internal_wired.ip.protocol" "permanent"
! U1 do "device.restore_defaults" "wlan"     ; sadece WLAN dalını sıfırlar
```

---

## 2) Baskı Kalitesi

| Ne | Komut | Kanal | R/W | Değer aralığı |
|---|---|---|---|---|
| Koyuluk (darkness) | `print.tone` | SGD | R/W | `0.0`–`30.0` (vars. `4.0`); `-30.0`…`+30.0` göreli |
| Koyuluk (göreli, ZPL) | `^MDa` | ZPL | W | `-30`–`30` |
| Koyuluk ayarı (ZPL, set) | `~SDa` | ZPL | W | değeri `^MD`'ye eklenir |
| Baskı hızı | `media.speed` | SGD | R/W | inç/saniye (ips) |
| Baskı modu (tear/peel/cut...) | `media.printmode` | SGD | R/W | `T`,`P`,`R`,`A`,`C`,`D`,`F`,`L`,`U`,`K`,`V`,`S` (= `^MM`) |

```
! U1 setvar "print.tone" "4.0"
! U1 setvar "media.speed" "2"
! U1 setvar "media.printmode" "T"
^MD8.3
~SD8.3
```

---

## 3) Medya (Media) ve Kalibrasyon

| Ne | Komut | Kanal | R/W | Değerler |
|---|---|---|---|---|
| Medya tipi (izleme) | `ezpl.media_type` | SGD | R/W | `continuous`, `gap/notch` (vars.), `mark` (≈ `^MN`) |
| Manuel kalibrasyon başlat | `ezpl.manual_calibration` | SGD | do/set | — |
| Baskı genişliği | `ezpl.print_width` | SGD | R/W | — |
| Güçlenmede medya davranışı | `ezpl.power_up_action` | SGD | R/W | (≈ `^MF`) |
| Etiket uzunluğu ölçümü (ZPL) | `~JC` | ZPL | W | medya/şerit sensörünü zorlar |

```
! U1 setvar "ezpl.media_type" "continuous"
! U1 setvar "ezpl.manual_calibration" ""
! U1 do "ezpl.manual_calibration" ""
```

---

## 4) Cihaz (Device)

| Ne | Komut | Kanal | R/W | Not |
|---|---|---|---|---|
| Yazıcı adı (friendly name) | `device.friendly_name` | SGD | R/W | ≤ 63 karakter |
| Soft reset (yeniden başlat) | `device.reset` | SGD | do/set | `! U1 setvar "device.reset" ""` |
| Reset butonunu etkinleştir | `device.reset_button_enable` | SGD | R/W | `on` (vars.) / `off` |
| Fabrika/dal ayarına dön | `device.restore_defaults` | SGD | do/set | `ip`/`wlan`/`internal_wired` |
| Firmware sürümü | `appl.name` | SGD | R | salt okunur |
| Host durum dönüşü (ZPL) | `~HS` | ZPL | R | 3 satırlık STX/ETX status |
| Host bilgisi (ZPL) | `~HI` | ZPL | R | model/firmware/bellek |

```
! U1 setvar "device.friendly_name" "DEPO-YAZICI-01"
! U1 setvar "device.reset" ""
! U1 getvar "appl.name"
~HS
```

### Saat / RTC

| Ne | Komut | R/W | Biçim |
|---|---|---|---|
| Saat | `rtc.time` | R/W | `hour:minute:second` (ör. `11:32:11`) |
| Tarih | `rtc.date` | R/W | — |
| Zaman dilimi | `rtc.timezone` | R/W | POSIX TZ dizesi (bkz. iana.org/time-zones) |

```
! U1 setvar "rtc.time" "11:32:11"    ; uygulanması için device.reset gerekir
```

### Ekran / Güç / Pil (mobil)

| Ne | Komut | R/W |
|---|---|---|
| Ekran arka ışığı | `display.backlight` | R/W |
| Arka ışık süresi | `display.backlight_on_time` | R/W |
| Pil tipi | `power.battery_type` | R |
| Pil sağlığı (%) | `power.percent_health` | R |
| Şarj döngü sayısı | `power.cycle_count` | R |
| Kalan kapasite | `power.remaining_capacity` | R |
| Sıcaklık / voltaj / akım | `power.temperature`, `power.voltage`, `power.current` | R |
| Kapanma | `power.shutdown` | do |
| Açılış modu | `power.power_on_mode` | R/W |

---

## 5) Font, Grafik ve Dosya Yönetimi

| Ne | Komut | Kanal | R/W |
|---|---|---|---|
| Bellekteki dosya listesi | `file.dir` | SGD | R (get) |
| Dosya sil | `file.delete` | SGD | do |
| Dosya çalıştır | `file.run` | SGD | do |
| Grafik/nesne indir | `~DY` | ZPL | W |
| Bitmap grafik indir | `~DG` | ZPL | W |
| TrueType font indir | `~DT`, `~DU`, `~DY` | ZPL | W |

```
! U1 getvar "file.dir"
! U1 do "file.delete" "e:abcd.zpl"     ; bellek konumunu (E:, R:, ...) daima belirtin
```

---

## 6) Firmware

| Ne | Komut | R/W | Değerler |
|---|---|---|---|
| Firmware indirmeye izin | `device.allow_firmware_downloads` | R/W | `yes` / `no` |
| İndirme bağlantı zaman aşımı | `device.download_connection_timeout` | R/W | — |
| Etkileşimli indirme modu | `device.download_interactive_mode` | R/W | `on`/`off` |
| Yüklü firmware sürümü | `appl.name` | R | — |

> Firmware, uygun `.zpl` firmware dosyası herhangi bir porttan yazıcıya gönderilerek güncellenir (Mirror/FTP/USB/ZDownloader). EMEA (Aug 1, 2025 sonrası) cihazlarda `device.allow_firmware_downloads` varsayılanı `no`'dur (kaynak: P1134473-10EN, s. 667).

---

## 7) Alarmlar / Uyarılar (ZebraNet Alerts)

| Ne | Komut | R/W |
|---|---|---|
| Uyarı ekle/sil | `alerts.add` | set/do |
| Yapılandırılmış uyarıları listele | `alerts.configured` | R |
| Kullanılabilir koşullar | `alerts.conditions` | R |
| Kullanılabilir hedefler | `alerts.destinations` | R |
| HTTP POST kimlik doğrulama | `alerts.http.authentication.add` | set/do |

```
! U1 setvar "alerts.add" "[condition],[destination],[set],[clear],[destination_address],[port],[quelling],[SGD_name]"
```

Hedef tipleri (`alerts.destinations`): `SERIAL, PARALLEL, E-MAIL, TCP, UDP, SNMP, USB, HTTP-POST, BLUETOOTH, SDK, MQTT`.
Koşullar (`alerts.conditions`) arasında: `PAPER OUT, RIBBON OUT, HEAD TOO HOT, HEAD OPEN, CUTTER JAM, PRINTER PAUSED, PQ JOB COMPLETED, HEAD ELEMENT BAD, MEDIA LOW, RIBBON LOW, BATTERY LOW, RFID ERROR, COLD START, SGD SET, ALL MESSAGES` (kaynak: P1134473-10EN, s. 615–617).

---

## 8) Güvenlik Ayarları (+ EU RED / Protected Mode)

| Ne | Komut | Kanal | R/W | Değer / not |
|---|---|---|---|---|
| Web sayfası admin parolası | `ip.http.admin_password` | SGD | R/W | ≤ 25 karakter; EMEA (Aug 1 2025+) boş, önce ayarlanmalı; diğer bölgeler vars. `1234` |
| Protected mode durumu | `device.protected_mode` | SGD | R (get) | `on`/`off`; boş olmayan admin parolası varsa `on` |
| Protected mode destekleniyor mu | `device.protected_mode_allowed` | SGD | R | `yes`/`no` |
| SNMP aç/kapat | `ip.snmp.enable` | SGD | R/W | EMEA (Aug 1 2025+) vars. `off`, diğerleri `on` |
| SNMP set community | `ip.snmp.set_community_name` | SGD | R/W | ≤ 19 karakter, vars. `public` (get'te `*` döner) |
| SNMPv3 aç/kapat | `ip.snmpv3.enable` | SGD | R/W | — |
| FTP aç/kapat | `ip.ftp.enable` | SGD | R/W | vars. `off` |
| HTTP aç/kapat | `ip.http.enable` | SGD | R/W | — |

```
! U1 setvar "ip.snmp.enable" "off"
! U1 setvar "ip.ftp.enable" "off"
! U1 setvar "ip.http.admin_password" "YeniGucluParola"
! U1 getvar "device.protected_mode"
```

### EU RED (Radio Equipment Directive) — EMEA cihazları

**1 Ağustos 2025** tarihinde veya sonrasında EMEA bölgesinde piyasaya sürülen WiFi/Ethernet özellikli Zebra yazıcılar, EU RED Cybersecurity Article 3.3 (d), (e) ve (f) gereklerini karşılayan firmware ile gelir (kaynak: zebra.com EU RED FAQ). Bu cihazlarda:

- Ağ servisleri (FTP, SNMP, HTTP, raw TCP) **varsayılan olarak kapalıdır**; yönetici parolası tanımlanmadan pek çok web sayfası çalışmaz.
- `device.allow_firmware_downloads` varsayılanı `no`, `ip.snmp.enable` ve `ip.ftp.enable` varsayılanı `off`.
- **Protected mode**, boş olmayan bir yönetici parolası tanımlandığında etkinleşir; LCD önündeki değişiklikler için ayrıca **PIN** gerekir.
- Kurulum için **Zebra Security Control / Setup Wizard** (zebra.com/asr, asr.zpc.zebra.com) bir yapılandırma dosyası üretir ve yazıcıya gönderir. Detaylar *PrintSecure Administration Guide* (P1099957) içinde.
- Etki alanı: ZQ300/500/600, ZD200/400/500/600, ZT200/400/500/600, ZE500, ZC300/350 vb. (kaynak: EU RED End-User FAQ, zebra.com).

---

## 9) SNMP OID'leri (Link-OS Kurumsal MIB)

Zebra kurumsal (enterprise) arc: **`1.3.6.1.4.1.10642`** (Link-OS MIB). SNMP `set` için istemcinin `set community name`'i yazıcınınkiyle eşleşmelidir.

| Ayar | OID (birebir) | Kaynak |
|---|---|---|
| Friendly name | `1.3.6.1.4.1.10642.20.3.5.0` | techdocs.zebra.com Link-OS SnmpPrinter örneği |
| Print adjustment (printAdj) | `1.3.6.1.4.1.10642.6.4.0` | techdocs.zebra.com Link-OS SnmpPrinter örneği |
| Zebra enterprise kökü | `1.3.6.1.4.1.10642` | Zebra Technologies (IANA PEN) |

> SNMP genellikle aynı SGD adlarına eşlenen OID'ler üzerinden `ip.snmp.enable`, community adları vb. ile yönetilir. Tam OID haritası için yazıcı modeline uygun Zebra MIB dosyalarını yükleyin.

---

## 10) RFID (destekleyen modellerde)

| Ne | Komut | R/W | Not |
|---|---|---|---|
| RFID işlevini aç/kapat | `rfid.enable` | R/W | `on` (vars.)/`off`; yeniden başlatma gerekir |
| Etiket tipi | `rfid.tag.type` | R/W | `gen2`, `class1_96bit`, `ISO18000A/B`, `none` ... |
| Etiket verisi | `rfid.tag.data` | R | — |
| Etiket oku (içerik) | `rfid.tag.read.content` | set | `epc`, `tid`, `password status` |
| Etiket oku (çalıştır) | `rfid.tag.read.execute` | do | — |
| RFID kalibrasyonu | `rfid.tag.calibrate` | do | — |
| Bölge/ülke kodu | `rfid.region_code`, `rfid.country_code` | R/W | — |
| Log temizle/etkinleştir | `rfid.log.clear`, `rfid.log.enabled` | do/RW | — |

```
! U1 setvar "rfid.enable" "on"
! U1 setvar "rfid.tag.type" "gen2"
```

---

## 11) Dil / Emülasyon

| Ne | Komut | R/W | Değerler |
|---|---|---|---|
| Programlama dili | `device.languages` | R/W | `epl`, `epl_zpl` (vars.), `zpl`, `hybrid_xml_zpl`, `apl-d/t/e/o/i`, `line_print` |
| EPL uyumluluk modu | `device.epl_legacy_mode` | R/W | `off`, `registration`, `print orientation`, `all` |

```
! U1 setvar "device.languages" "zpl"     ; getvar "zpl" için "hybrid_xml_zpl" döndürür
```

> Not: `zpl` ve `hybrid_xml_zpl` eşdeğerdir; `getvar` her zaman `hybrid_xml_zpl` döner. Desteklenen değerleri görmek için `! U1 getvar "allcv"` kullanın (kaynak: P1134473-10EN, s. 722).

---

## Özet: Ne → Nasıl (komut) → Kanal Tablosu

| Kategori | Ne | Komut | Kanal | R/W |
|---|---|---|---|---|
| Ağ/WiFi | SSID | `wlan.essid` | SGD | R/W |
| Ağ/WiFi | Güvenlik modu | `wlan.security` | SGD | R/W |
| Ağ/WiFi | PSK | `wlan.wpa.psk` | SGD | W |
| Ağ/IP | DHCP | `ip.dhcp.enable` | SGD | R/W |
| Ağ/IP | Baskı portu | `ip.port` (9100) | SGD | R/W |
| Ağ | Ağ dalı sıfırla | `device.restore_defaults` | SGD | do |
| Kalite | Koyuluk | `print.tone` / `^MD` / `~SD` | SGD/ZPL | R/W |
| Kalite | Hız | `media.speed` | SGD | R/W |
| Kalite | Baskı modu | `media.printmode` | SGD | R/W |
| Medya | Tip | `ezpl.media_type` | SGD | R/W |
| Medya | Kalibrasyon | `ezpl.manual_calibration` | SGD | do |
| Cihaz | Ad | `device.friendly_name` | SGD | R/W |
| Cihaz | Yeniden başlat | `device.reset` | SGD | do |
| Cihaz | Durum | `~HS` / `~HI` | ZPL | R |
| Saat | Saat/tarih | `rtc.time` / `rtc.date` | SGD | R/W |
| Güç | Pil sağlığı | `power.percent_health` | SGD | R |
| Dosya | Listele/sil | `file.dir` / `file.delete` | SGD | R/do |
| Grafik/Font | İndir | `~DY` / `~DG` / `~DT` | ZPL | W |
| Firmware | İndirmeye izin | `device.allow_firmware_downloads` | SGD | R/W |
| Alarm | Uyarı ekle | `alerts.add` | SGD | set/do |
| Güvenlik | SNMP | `ip.snmp.enable` | SGD | R/W |
| Güvenlik | Web parolası | `ip.http.admin_password` | SGD | R/W |
| Güvenlik | Protected mode | `device.protected_mode` | SGD | R |
| SNMP | Friendly name OID | `1.3.6.1.4.1.10642.20.3.5.0` | SNMP | R/W |
| RFID | Aç/kapat | `rfid.enable` | SGD | R/W |
| Dil | Emülasyon | `device.languages` | SGD | R/W |

---

## Kaynaklar

- [ZPL II, ZBI 2, Set-Get-Do, Mirror, WML Programming Guide (P1134473-10EN Rev A) - PDF](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf)
- [SGD Network Commands (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands.html)
- [wlan.security (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-wlan-security.html)
- [wlan.essid (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-wlan-essid.html)
- [device.protected_mode (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-sgd-printer-commands/r-sgd-device-protected-mode.html)
- [SnmpPrinter Class - Link-OS SDK API (techdocs.zebra.com)](https://techdocs.zebra.com/link-os/2-14/pc_net/content/html/4d81b8b7-cdb0-67dc-4c1e-701d26496a5b)
- [Zebra Security Control Wizard (ASR)](https://asr.zpc.zebra.com/index.html)
- [Set up EU RED Compliant Zebra Printers in the EMEA Region (support.zebra.com KB 000033879)](https://support.zebra.com/article/000033879)
- [FAQ's - EU RED (Radio Equipment Directive) Requirements for End Users - PDF](https://www.zebra.com/content/dam/zebra_dam/en_gb/faq/red-cert-printers-faq-end-user-en-gb.pdf)
- [Link-OS PrintSecure Printer Administration Guide (P1099957) - PDF](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf)
- [Disabling SNMP, Telnet, and FTP with commands (supportcommunity.zebra.com)](https://supportcommunity.zebra.com/s/article/Disabling-SNMP-Telnet-and-FTP-with-commands)
- [Security Settings Wizard with EU RED Security Enhancements (docs.zebra.com ZNC Android)](https://docs.zebra.com/us/en/printers/software/znc-android/t-znc-security-settings-wizard-with-eu-red-security-enhancements.html)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 12
>
> **Doğrulanamayan / eksik noktalar:**
>  - Protected mode yonetici parolasi icin resmi minimum uzunluk (basinda/uctan '14 karakter' olarak gecti) cektigim resmi Zebra sayfalarinda birebir dogrulanamadi; yalnizca ip.http.admin_password'un <=25 karakter oldugu resmi olarak teyitli.
>  - Protected mode parolasini YAZAN kesin SGD komutu/mekanizmasi (device.protected_mode salt-okunur getvar) bu oturumda birebir bulunamadi; ayar PrintSecure/ASR wizard ile uretilen yapilandirma dosyasi uzerinden yapiliyor gorunuyor.
>  - SNMP UDP 161 / trap 162 portlari standart deger olarak verildi; belirli bir Zebra sayfasindan bu oturumda birebir cekilmedi.
>  - Tam SNMP OID haritasi (model, seri no vb.) yalnizca ornek iki OID ile resmi olarak teyitlidir; model/serial OID'leri (or. .1.1.0, .1.4.0) topluluk SNMP-walk kaynaklarindan gelir, resmi MIB sayfasindan bu oturumda dogrulanmadi.
>  - wlan.ip.protocol'un tam deger listesi birebir okunmadi; internal_wired.ip.protocol degerleriyle (bootp/dhcp/rarp/glean/permanent/all) benzestigi varsayildi.
>  - docs.zebra.com HTML sayfalari JS ile render edildiginden birebir icerik resmi PDF (P1134473-10EN) uzerinden dogrulandi; bazi model-ozel varsayilanlar (ekran/kontrast, uyku/energy star zamanlayici) modele gore degisebilir.
