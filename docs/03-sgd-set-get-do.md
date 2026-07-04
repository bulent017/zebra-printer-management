[← Dökümantasyon indeksi](index.md)

## SGD (Set-Get-Do) Komut Referansi

Zebra SGD (Set-Get-Do) komutlari, yazicinin ayarlarini programatik olarak okumak (getvar), yazmak (setvar) ve calistirmak (do) icin kullanilan, buyuk/kucuk harfe duyarli bir komut dilidir. ZPL formatlarindan farkli olarak SGD komutlari yaziciya *ayri dosyalar* halinde gonderilmeli ve etiket basmak yerine yalnizca cihaz yapilandirmasini yonetmek icin kullanilir. Bu bolumdeki tum sozdizimi, degisken adlari, degerler ve varsayilanlar Zebra'nin guncel resmi kilavuzu **ZPL II, ZBI 2, Set-Get-Do, Mirror, WML Programming Guide, P1134473-10EN Rev A** kaynagindan birebir dogrulanmistir (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf).

### 1. Sozdizimi (Command Structure)

SGD komutlari uc temel eylemden olusur: `setvar`, `getvar` ve `do`. Kilavuzdaki resmi komut yapisi ornegi (kaynak: PDF s.607):

```
! U1 setvar          "ip.addr"          "value"
        1                 2                 3
```

1. **Command** — Her zaman bir unlem isareti (`!`) ile baslar ve kucuk harfle yazilir. `!` ile `U1` arasinda ve `U1` ile komut (`setvar`/`getvar`/`do`) arasinda birer **bosluk (space)** bulunur.
2. **Attribute** — Degisken adi her zaman **cift tirnak** icinde ve **kucuk harfle** yazilir.
3. **Chosen value** — Deger her zaman **cift tirnak** icinde yazilir. Yalnizca `setvar` ve `do` icin gecerlidir.

**Satir sonu / CR kurallari:** Her komut bir **bosluk karakteri (space)** veya bir **CR/LF (0x0D, 0x0A)** ile sonlandirilmalidir (kaynak: PDF s.607). Genel overview notu: "SGD commands must be terminated by a carriage return or a space and line feed, and the command, attributes, and values must be specified in lower case." (kaynak: PDF s.606).

Uc temel komutun kilavuzdaki birebir tanimi (kaynak: PDF s.606):

| Komut | Amaci | Sonlandirma | Deger gerekli mi |
|-------|-------|-------------|------------------|
| `setvar` | Yazici ayarini belirli bir degere yapilandirir | space veya CR/LF (0x0D, 0x0A) | Evet (cift tirnak icinde) |
| `getvar` | Ayarin gecerli degerini dondurur | space veya CR/LF (0x0D, 0x0A) | Hayir |
| `do` | Yazicida onceden tanimli bir eylemi calistirir (or. power.shutdown) | space veya CR/LF (0x0D, 0x0A) | Bazi komutlar gerektirir |

**Onemli notlar** (kaynak: PDF s.606):
- SGD komutlari buyuk/kucuk harfe duyarlidir ("SGD commands are case-sensitive").
- ZPL ve SGD komutlari yaziciya ayri dosyalar olarak gonderilmelidir.
- Hem ZPL hem SGD tarafindan kontrol edilebilen ayarlar vardir; en son gonderilen komut turu (ZPL veya SGD) gecerli ayari belirler.
- `getvar` mevcut olmayan (genelde yanlis yazilmis) veya henuz yapilandirilmamis bir ayar icin `"?"` dondurur.

#### allcv — Tum yapilandirma degiskenlerini listeleme

Yazicinin destekledigi tum SGD degiskenlerinin tam listesini almak icin:

```
! U1 getvar "allcv"
```

Bu komut, cihazda erisilebilen tum Set/Get/Do parametrelerinin tam dokumunu dondurur (kaynak: PDF s.586). Bazi komutlar ALLCV ciktisinda gizlidir (or. ribbon cartridge durumu, host logs).

#### Birden fazla SGD komutunu tek seferde gonderme

`"1"` olmadan `! U` on eki ve sonda `END` (ardindan bir bosluk) kullanilirsa birden cok komut ayni anda gonderilir (kaynak: PDF s.608):

```
! U getvar "ip.telnet.enable"
getvar "ip.dhcp.enable" getvar "ip.dhcp.cid_prefix"
END
```

- Ilk komut `"1"` icermez (`! U getvar ...`).
- Sonraki komutlar `! U` gerektirmez.
- Dizi, ardinda bir bosluk ve CR/LF olan `END` kelimesiyle sonlandirilir.

#### JSON alternatifi (getvar/setvar)

JSON, ozellikle QLn ve iMZ mobil yazicilarda SGD'ye alternatif olarak kullanilabilir. Ana JSON ayar kanali **TCP port 9200**'dur; en fazla sekiz baglantiya izin verilir ve yazici baski yaparken bile calisir (kaynak: PDF s.608). Tum JSON komutlari `{}` ile on eklenir:

```
! U1 getvar "ip.port"                 (SGD)
{}{"ip.port":null} returns {"ip.port":"9100"}   (JSON)
```

> Not: Port 9200'e (JSON portu) baglaninca yazici YALNIZCA JSON komutlarini kabul eder; CPCL, SGD, ZPL desteklenmez (kaynak: PDF s.608). JSON portu `ip.port_json_config` ile degistirilebilir/devre disi birakilabilir.

**Uyumlu firmware surumleri** (kaynak: PDF s.605): V66.17.4Z, V61.15.xZ, V60.16.2Z, V60.15.xZ, V50.15.xZ, V56.15.xZ, V53.16.x, V53.15.2Z, R53.16.3Z, R60.15.8Z, R62.15.8Z, R63.15.8Z, R65.15.8Z veya sonrasi.

---

### 2. Baslica Degisken Ad-uzaylari (Namespaces)

Asagidaki tablolar her ad-uzayi (namespace) icin ornek degiskenleri, birebir sozdizimini, gecerli degerleri, varsayilanlari ve okunur/yazilir (R/W) durumunu icerir. "R" = getvar ile okunur, "W" = setvar ile yazilir, "D" = do ile calistirilir.

#### media.* ve print.* — Ortam ve baski (darkness, speed, type)

> **Onemli terminoloji notu:** Guncel firmware'de baski koyulugu (darkness) icin SGD degiskeni `print.tone`'dur; `media.darkness_mode` yalnizca koyuluk *modunu* belirler. Ortam turu (media type) icin SGD degiskeni `ezpl.media_type`'tir (ZPL `^MN` komutuna karsilik gelir). Kilavuzda literal bir `media.darkness` veya `media.tracking` degiskeni bulunmamaktadir; bunlar ZPL kavramlaridir ve SGD karsiliklari asagidaki tablodadir.

| Degisken | R/W | Aciklama | Degerler / Varsayilan | Ornek |
|----------|-----|----------|-----------------------|-------|
| `print.tone` | R/W | Baski koyulugu (darkness) — kaynak: PDF s.971 | `"0.0"`–`"30.0"`; artimli icin `"-0.1"`..`"-30.0"` / `"+0.1"`..`"+30.0"`; varsayilan `"4.0"` | `! U1 setvar "print.tone" "4.0"` |
| `media.speed` | R/W | Baski hizi (ips) — kaynak: PDF s.884 | Aralik **modele/coznurluge baglidir** (or. ZD621: 203 dpi'de `"2"`–`"8"` ips, 300 dpi'de `"2"`–`"6"` ips; yalnizca bazi yuksek hizli endustriyel modeller `"12"` ips'e ulasir). `"up"` gecerli hiz **degerini** bir adim artirir (`"2"` iken `"up"` → getvar `"3"`), `"down"` bir adim azaltir (`"2"` iken `"down"` → getvar `"1"`); varsayilan `"2"` | `! U1 setvar "media.speed" "2"` |
| `media.darkness_mode` | R/W | Koyuluk modu — kaynak: PDF s.864 | `"cartridge"`, `"user"`, `"relative"`; varsayilan `"cartridge"` | `! U1 setvar "media.darkness_mode" "user"` |
| `ezpl.media_type` | R/W | Ortam turu (≈ `^MN`) — kaynak: PDF s.817 | `"continuous"`, `"gap/notch"`, `"mark"`; varsayilan `"gap/notch"` | `! U1 setvar "ezpl.media_type" "mark"` |
| `ezpl.print_method` | R/W | Baski yontemi (direct thermal / thermal transfer) | — | `! U1 getvar "ezpl.print_method"` |
| `ezpl.power_up_action` | R/W | Guc acildiginda ortam hareketi (≈ `^MF`) — kaynak: PDF s.818 | `"calibrate"`, `"feed"`, `"length"`, `"no motion"`, `"short cal"`; varsayilan `"calibrate"` | `! U1 setvar "ezpl.power_up_action" "length"` |
| `media.draft_mode` | R/W | Taslak modu — kaynak: PDF s.865 | Link-OS: `"on"`/`"off"` (vars. `"off"`); legacy: `"enabled"`/`"disabled"` | `! U1 setvar "media.draft_mode" "on"` |
| `media.serial_number` | R/W | Ortam seri numarasi — kaynak: PDF s.885 | 0–64 karakter alfanumerik | `! U1 setvar "media.serial_number" "A34567BC6789"` |

#### device.* — Cihaz yonetimi

| Degisken | R/W/D | Aciklama | Degerler / Not | Ornek |
|----------|-------|----------|----------------|-------|
| `device.reset` | W/D | Yaziciyi yeniden baslatir (soft reset) — kaynak: PDF s.755 | Deger bos string `""` | `! U1 setvar "device.reset" ""` |
| `device.restore_defaults` | W/D | Belirtilen SGD dalinin ayarlarini varsayilanlara dondurur — kaynak: PDF s.757 | `"ip"`, `"wlan"`, `"internal_wired"` | `! U1 do "device.restore_defaults" "wlan"` |
| `device.friendly_name` | R/W | Yaziciya atanan adi gosterir/ayarlar — kaynak: PDF s.706 | En fazla 63 karakter; varsayilan ana kart seri no | `! U1 setvar "device.friendly_name" "Depo-01"` |
| `device.host_status` | R | Yazici durumu (≈ ZPL `~HS`); uc satirlik string dondurur — kaynak: PDF s.714 | `aaa,b,c,dddd,...` seklinde uc string | `! U1 getvar "device.host_status"` |
| `device.unique_id` | R | Cihazin benzersiz kimligi — kaynak: PDF s.786 | — | `! U1 getvar "device.unique_id"` |
| `device.reset_button_enable` | R/W | Reset dugmesini etkinlestirir/devre disi birakir; fabrika defaultunda sifirlanmaz | `"on"`/`"off"`; varsayilan `"on"` | `! U1 setvar "device.reset_button_enable" "off"` |

#### odometer.* — Sayaclar (etiket / uzunluk)

| Degisken | R/W | Aciklama | Ornek cikti |
|----------|-----|----------|-------------|
| `odometer.total_label_count` | R | Yazicinin omru boyunca basilan toplam etiket sayisi (form feed / kalibrasyon haric) — kaynak: PDF s.941 | `! U1 getvar "odometer.total_label_count"` → `"31084"` |
| `odometer.total_print_length` | R | Omur boyunca toplam ortam hareketi uzunlugu (backfeed dahil) — kaynak: PDF s.940 | `! U1 getvar "odometer.total_print_length"` → `"925 INCHES, 2352 CENTIMETERS"` |
| `odometer.user_label_count` | R/W | Son sifirlamadan bu yana basilan etiket sayisi — kaynak: PDF s.942 | `"0"`–`"65000"` |
| `odometer.headclean` | R/W | Kafa temizleme sayaci esigi/degeri | — |

#### power.* — Mobil yazici pili (battery)

Bu degiskenler Power Precision Plus / Smart Battery destekleyen mobil yazicilarda (QLn, ZQ serisi vb.) gecerlidir.

| Degisken | R/W/D | Aciklama | Degerler / Ornek cikti |
|----------|-------|----------|------------------------|
| `power.shutdown` | D | Yaziciyi kapatir — kaynak: PDF s.961 | `! U1 do "power.shutdown" ""` |
| `power.remaining_capacity` | R | Kalan pil kapasitesi (mAh) — kaynak: PDF s.966 | `"0 mAh"`–`"65535 mAh"`; or. `"1846 mAh"` |
| `power.percent_health` | R | Pil sagligi (tasarim kapasitesinin yuzdesi) — kaynak: PDF s.963 | `"0"`–`"100"`; or. `"90"` |
| `power.temperature` | R | Pil sicakligi (Celsius) — kaynak: PDF s.962 | or. `"25.40 C"` |
| `power.voltage` | R | Gecerli pil voltaji (tam sayi) — kaynak: PDF s.967 | — |
| `power.part_number` | R | Pil parca numarasi — kaynak: PDF s.964 | ≤10 haneli string; or. `"0123456789"` |
| `power.sleep.cradle` | R/W | Yazici dockta iken uyku zaman asimi — kaynak: PDF s.965 | `"enabled"`/`"disabled"` (ZQ5 vars. `"enabled"`, ZQ3/ZQ6 vars. `"disabled"`) |
| `power.wake.radio` | R/W | Radyo (WLAN/BT) uzerinden uyandirma — kaynak: PDF s.968 | `"on"`/`"off"` (modele bagli) |

#### ip.* — TCP/IP ve baski portlari

| Degisken | R/W | Aciklama | Degerler / Varsayilan | Ornek |
|----------|-----|----------|-----------------------|-------|
| `ip.port` | R/W | TCP baski servisinin dinledigi port (ham/raw baski) — kaynak: PDF s.1320 | `"1"`–`"65535"` (21, 23, 80, 515 haric); varsayilan `"9100"` | `! U1 setvar "ip.port" "9100"` |
| `ip.port_alternate` | R/W | Alternatif baski portu — kaynak: PDF s.1321 | Herhangi gecerli TCP port; varsayilan `"9100"` | `! U1 setvar "ip.port_alternate" "6101"` |
| `ip.port_json_config` | R/W | JSON yapilandirma TCP portu — kaynak: PDF s.1322 | `"0"` devre disi, `"1"`–`"65535"`; varsayilan `"9200"` | `! U1 setvar "ip.port_json_config" "9200"` |
| `ip.addr` | R/W | Yazicinin IP adresi — kaynak: PDF s.607 | Gecerli IPv4 | `! U1 setvar "ip.addr" "10.14.4.235"` |
| `ip.dhcp.enable` | R/W | DHCP etkin/devre disi | — | `! U1 getvar "ip.dhcp.enable"` |
| `ip.telnet.enable` | R/W | Telnet servisi | — | `! U1 getvar "ip.telnet.enable"` |

#### ip.snmp.* — SNMP yapilandirmasi

> Not: SGD'de SNMP ayarlari `snmp.*` degil `ip.snmp.*` / `ip.snmpv3.*` ad-uzayindadir.

| Degisken | R/W | Aciklama | Degerler / Varsayilan | Ornek |
|----------|-----|----------|-----------------------|-------|
| `ip.snmp.enable` | R/W | SNMP servisini acar/kapatir — kaynak: PDF s.1329 | `"on"`/`"off"` | `! U1 setvar "ip.snmp.enable" "on"` |
| `ip.snmp.get_community_name` | R/W | SNMP get community adi — kaynak: PDF s.1330 | ≤19 alfanumerik; varsayilan `"public"` (getvar korumali `"*"` dondurur) | `! U1 setvar "ip.snmp.get_community_name" "public"` |
| `ip.snmp.set_community_name` | R/W | SNMP set community adi — kaynak: PDF s.1331 | ≤19 alfanumerik; varsayilan `"public"` (getvar `"*"` dondurur) | `! U1 setvar "ip.snmp.set_community_name" "public"` |
| `ip.snmp.trap_community_name` | R/W | SNMP trap community adi — kaynak: PDF s.1332 | — | `! U1 getvar "ip.snmp.trap_community_name"` |
| `ip.snmpv3.enable` | R/W | SNMPv3 etkinlestirme | — | `! U1 getvar "ip.snmpv3.enable"` |

#### wlan.* — Kablosuz LAN (WiFi)

| Degisken | R/W | Aciklama | Degerler / Varsayilan | Ornek |
|----------|-----|----------|-----------------------|-------|
| `wlan.enable` | R/W | WLAN islevini acar/kapatir — kaynak: PDF s.1412 | `"on"`/`"off"`; varsayilan: EMEA'da 1 Agustos 2025 sonrasi alinan yazicilar icin `"off"`, digerleri icin `"on"` | `! U1 setvar "wlan.enable" "on"` |
| `wlan.essid` | R/W | Kayitli ESSID — kaynak: PDF s.1416 | 32 karakter; Link-OS ≤5.3 vars. `"125"`, Link-OS ≥6 vars. `""` | `! U1 setvar "wlan.essid" "MyNetwork"` |
| `wlan.security` | R/W | Kablosuz guvenlik turu — kaynak: PDF s.1494 | Asagidaki deger tablosu; varsayilan `"1"` | `! U1 setvar "wlan.security" "9"` |
| `wlan.wpa.psk` | R/W | WPA/WPA2 on-paylasimli anahtar — kaynak: PDF s.1518 | Anahtar/parola | `! U1 setvar "wlan.wpa.psk" "..."` |

`wlan.security` degerleri (kaynak: PDF s.1494):

| Deger | Anlam | Deger | Anlam |
|-------|-------|-------|-------|
| `"1"` | none (guvenlik yok) | `"9"` | WPA PSK (`"wpa psk"`) |
| `"2"` | WEP 40-bit | `"10"` | WPA EAP-TLS |
| `"3"` | WEP 128-bit | `"11"` | WPA EAP-TTLS |
| `"4"` | EAP-TLS | `"12"` | WPA EAP-FAST |
| `"5"` | EAP-TTLS | `"13"` | WPA PEAP |
| `"6"` | EAP-FAST | `"14"` | WPA LEAP |
| `"7"` | PEAP | `"15"` | Kerberos |
| `"8"` | LEAP | `"17"` | WPA SAE (WPA3) |

> Not: Sertifika dosyalari (EAP-TLS vb.) yalnizca ZPL `~DY` komutu ile gonderilebilir, SGD ile gonderilemez (kaynak: PDF s.1493).

#### internal_wired.* — Dahili kablolu Ethernet

| Degisken | R/W | Aciklama | Degerler / Varsayilan | Ornek |
|----------|-----|----------|-----------------------|-------|
| `internal_wired.ip.addr` | R/W | Dahili kablolu yazici sunucusu IP adresi — kaynak: PDF s.1214 | Gecerli IP; varsayilan `"0.0.0.0"` | `! U1 setvar "internal_wired.ip.addr" "10.14.4.235"` |
| `internal_wired.mac_addr` | R | Dahili kablolu arayuzun MAC adresi | — | `! U1 getvar "internal_wired.mac_addr"` |

#### bluetooth.* — Bluetooth

| Degisken | R/W | Aciklama | Degerler / Varsayilan | Ornek |
|----------|-----|----------|-----------------------|-------|
| `bluetooth.enable` | R/W | Bluetooth radyosunu acar/kapatir — kaynak: PDF s.1113 | `"on"`/`"off"`; varsayilan `"on"` | `! U1 setvar "bluetooth.enable" "on"` |
| `bluetooth.address` | R | Bluetooth adresi | — | `! U1 getvar "bluetooth.address"` |
| `bluetooth.friendly_name` | R/W | Bluetooth gorunur adi | — | `! U1 setvar "bluetooth.friendly_name" "Depo-BT"` |

#### Diger ad-uzaylari (alerts, weblink, cutter, head, rfid)

| Degisken | R/W/D | Aciklama | Degerler / Ornek |
|----------|-------|----------|------------------|
| `alerts.configured` | R/W | Yapilandirilmis tum uyarilarin `\|` ile ayrilmis listesi — kaynak: PDF s.615 | Vars. `"COLD START,SNMP,Y,N,255.255.255.255,162,N"` |
| `weblink.enable` | R | Weblink baglantilarinin aktif olup olmadigini gosterir — kaynak: PDF s.1346 | `"yes"` (herhangi biri aktifse) / `"off"` |
| `cutter.clean_cutter` | R/W | Temiz kesici secenegi — kaynak: PDF s.813 | `"on"`/`"off"`; varsayilan `"on"` |
| `head.latch` | R | Yazici kafasinin acik/kapali durumu — kaynak: PDF s.839 | `"ok"` (kapali) / `"open"` (acik) |
| `head.resolution.in_dpi` | R | Kafa cozunurlugu (dpi, tam sayi) — kaynak: PDF s.840 | or. `"203"` |
| `rfid.enable` | R/W | RFID islevini etkinlestirir — kaynak: PDF s.1526 | `"on"`/`"off"` |
| `rfid.tag.data` | R | Antende bulunan RFID etiketinin verisini okur (kafa acik olsa bile) — kaynak: PDF s.1546 | or. `"0123456789ABCDEF12345678"` |
| `rfid.reader_1.antenna_port` | R/W | RFID okuyucu anten portu — kaynak: PDF s.1533 | — |

---

### 3. Pratik Ornekler

#### 3.1 WiFi Kurulumu (WPA/WPA2 PSK — Security Type 9)

Kilavuzun "Security Type 9: WPA PSK" ornegi (kaynak: PDF s.1499). WPA yapilandirmasi ayni zamanda WPA2 ortamlarinda da calisir:

```
! U1 setvar "wlan.essid" "MyNetwork"
! U1 setvar "wlan.security" "9"
! U1 setvar "wlan.wpa.psk" "00000000..."
! U1 setvar "wlan.enable" "on"
! U1 setvar "device.reset" ""
```

> Not: WPA2 PSK icin anahtar rotasyonu (key rotation) V60.15.8Z ve V53.15.8Z ve sonrasi firmware'de desteklenir (kaynak: PDF s.1494/1499). WPA3 icin `wlan.security` degerini `"17"` (WPA SAE) yapin. EMEA bolgesinde 1 Agustos 2025 sonrasi alinan yazicilarda `wlan.enable` varsayilani `"off"` oldugundan radyoyu acikca etkinlestirmeniz gerekir (EU RED ile iliskili).

#### 3.2 Koyuluk (darkness) ve hiz (speed) ayari

```
! U1 setvar "print.tone" "10.0"
! U1 setvar "media.speed" "4"
```

Okuma (getvar):

```
! U1 getvar "print.tone"        (or. cikti: "10.0")
! U1 getvar "media.speed"       (or. cikti: "4")
```

> Not: `media.speed` icin gecerli maksimum deger yazici modeline ve kafa cozunurlugune baglidir (or. ZD621 203 dpi'de en fazla `"8"`, 300 dpi'de en fazla `"6"` ips). Modelin desteklemedigi bir deger gonderirseniz yazici degeri desteklenen en yakin degere kirpabilir.

#### 3.3 Pil (battery) ve etiket sayaci okuma

```
! U1 getvar "power.remaining_capacity"    (or. "1846 mAh")
! U1 getvar "power.percent_health"        (or. "90")
! U1 getvar "power.temperature"           (or. "25.40 C")
! U1 getvar "odometer.total_label_count"  (or. "31084")
! U1 getvar "odometer.total_print_length" (or. "925 INCHES, 2352 CENTIMETERS")
```

#### 3.4 Cihaz durumu ve yeniden baslatma

```
! U1 getvar "device.host_status"     (~HS karsiligi; uc satirlik durum string'i)
! U1 getvar "head.latch"             ("ok" = kapali / "open" = acik)
! U1 do "device.restore_defaults" "wlan"
! U1 setvar "device.reset" ""
```

#### 3.5 Toplu okuma (multiple getvar)

```
! U getvar "device.friendly_name"
getvar "ip.addr" getvar "wlan.essid" getvar "odometer.total_label_count"
END
```

---

## Kaynaklar

- [Zebra ZPL II, ZBI 2, Set-Get-Do, Mirror, WML Programming Guide (P1134473-10EN Rev A)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf)
- [SGD command: media.speed (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-sgd-printer-commands/r-sgd-media-speed.html)
- [SGD command: odometer.total_print_length (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-sgd-printer-commands/r-sgd-odometer-total-print-length.html)
- [SGD command: odometer.total_label_count (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-sgd-printer-commands/r-sgd-odometer-total-label-count.html)
- [ZD621 Print > Print Quality > Print Speed (docs.zebra.com user guide)](https://docs.zebra.com/us/en/printers/desktop/zd421-and-zd621-desktop-printers-user-guide/c-zd421-zd621-ug-color-touch-display-and-controls/r-zd421-zd621-ug-print-menu/r-zd421-zd621-ug-print-print-quality-print-speed.html)
- [ZD621 Technical Specifications (8 ips maximum print speed)](https://www.zebra.com/content/dam/zebra_dam/en/tech-specs/zd621-tech-specs-en-us.pdf)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 6
>
> **Doğrulanamayan / eksik noktalar:**
>  - media.speed'in her yazici modeli/cozunurlugu icin tam min-maks aralik tablosu kaynakta modele ozgu sayfalara dagilmistir; bolumde yalnizca ZD621 ornegi verilmistir.
>  - docs.zebra.com sayfalari JavaScript ile render edildiginden dogrudan metin cekilemedi; duzeltilen degerler (925 INCHES / ZD621 2-6 ips) arama sonucu snippet'leri ve dogrulayici notlariyla teyit edildi, tam sayfa metniyle degil.
