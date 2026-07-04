[← Dökümantasyon indeksi](index.md)

## Durum Sorgulama ve İzleme

Zebra yazıcılarının çalışma durumu (media out, head open, ribbon out, pause, sıcaklık, pil vb.) iki temel yaklaşımla izlenir: **poll** (host'un `~HS`/`~HQ`/`getvar` ile periyodik sorgu yapması) ve **push** (yazıcının bir olay olduğunda ZebraNet Alert ile SNMP trap, TCP, email, weblink/HTTP-POST gibi hedeflere kendiliğinden mesaj göndermesi). Bu bölümdeki tüm komut, alan, bit ve OID bilgileri Zebra'nın resmi **ZPL II, ZBI 2, Set-Get-Do, Mirror, WML Programming Guide, P1134473-10EN Rev A** kılavuzundan birebir alınmıştır (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf).

---

### 1. Poll (Yoklama) vs. Push (Alarm/Trap) Karşılaştırması

| Özellik | Poll (Yoklama) | Push (Alarm / Trap / Weblink) |
|---|---|---|
| Mekanizma | Host komut gönderir, yanıt bekler: `~HS`, `~HQES`, `! U1 getvar "..."`, veya SNMP GET | Yazıcı olay anında kendisi mesaj gönderir: `^SX` / `alerts.add` |
| Yön | Host → Printer → Host (istek/yanıt) | Printer → Hedef (tek yönlü olay bildirimi) |
| Tipik taşıma | Bidirectional bağlantı; ham TCP port `9100` (varsayılan raw print/status portu) veya SNMP GET port `161/UDP` | SNMP trap `162/UDP`, TCP, UDP, e-mail (SMTP), HTTP-POST (weblink), Bluetooth, MQTT |
| Gecikme | Yoklama aralığına bağlı (olay ile tespit arası gecikme) | Olay anında, düşük gecikme |
| Ağ yükü | Sürekli sorgu trafiği | Yalnızca olay olduğunda trafik |
| En uygun | Anlık nokta kontrolü, envanter/health toplama | Gerçek zamanlı hata bildirimi (media out, head open vb.) |

Hata durumu tespiti için pratik kural: anlık durum için `~HS` / `device.host_status` (üç satır) veya `~HQES` / `zpl.system_status` (error/warning bit alanları) kullanın; sürekli izleme gerekiyorsa `^SX`/`alerts.add` ile push alarmlar tanımlayın.

---

### 2. `~HS` Host Status — Üç Satırlık Durum Dönüşü

Host `~HS` gönderdiğinde yazıcı **üç ayrı veri dizesi (String 1, 2, 3)** döndürür. Her dize `<STX>` control kodu ile başlar ve `<ETX><CR><LF>` dizisiyle biter (kaynak: kılavuz s. 233–236).

> **Önemli:** Yazıcı şu durumlardan birindeyse `~HS`'e **yanıt vermez**: `MEDIA OUT`, `RIBBON OUT`, `HEAD OPEN`, `REWINDER FULL`, `HEAD OVER-TEMPERATURE`. (Yani "yanıt gelmemesi" başlı başına bir hata göstergesidir; bunları push alarm ile yakalamak gerekir.)

**String 1** — `<STX>aaa,b,c,dddd,eee,f,g,h,iii,j,k,l<ETX><CR><LF>`

| Alan | Anlamı |
|---|---|
| `aaa` | communication (interface) settings — baud/parity/stop/data/handshake (aşağıdaki tabloya bakınız) |
| `b` | paper out flag (`1` = paper out) |
| `c` | pause flag (`1` = pause active) |
| `dddd` | label length (dot cinsinden) |
| `eee` | number of formats in receive buffer |
| `f` | buffer full flag (`1` = receive buffer full) |
| `g` | communications diagnostic mode flag (`1` = diagnostic mode active) |
| `h` | partial format flag (`1` = partial format in progress) |
| `iii` | unused (always `000`) |
| `j` | corrupt RAM flag (`1` = configuration data lost) |
| `k` | temperature range (`1` = under temperature) |
| `l` | temperature range (`1` = over temperature) |

`aaa`, üç haneli ondalık değerin binary karşılığıdır: `aaa = a8 a7 a6 a5 a4 a3 a2 a1 a0`.

| Bit | Anlam | Değerler |
|---|---|---|
| `a8`,`a2`,`a1`,`a0` | Baud | tablo aşağıda |
| `a7` | Handshake | `0` = Xon/Xoff, `1` = DTR |
| `a6` | Parity Odd/Even | `0` = Odd, `1` = Even |
| `a5` | Parity Disable/Enable | `0` = Disable, `1` = Enable |
| `a4` | Stop Bits | `0` = 2 Bits, `1` = 1 Bit |
| `a3` | Data Bits | `0` = 7 Bits, `1` = 8 Bits |

Baud (`a8 a2 a1 a0`): `0000`=110, `0001`=300, `0010`=600, `0011`=1200, `0100`=2400, `0101`=4800, `0110`=9600, `0111`=19200, `1000`=28800, `1001`=38400, `1010`=57600, `1011`=14400.

**String 2** — `<STX>mmm,n,o,p,q,r,s,t,uuuuuuuu,v,www<ETX><CR><LF>`

| Alan | Anlamı |
|---|---|
| `mmm` | function settings (media type / sensor profile / comm diagnostics — binary; aşağıda) |
| `n` | unused |
| `o` | head up flag (`1` = head in up position) |
| `p` | ribbon out flag (`1` = ribbon out) |
| `q` | thermal transfer mode flag (`1` = Thermal Transfer Mode selected) |
| `r` | Print Mode: `0`=Rewind, `1`=Peel-Off, `2`=Tear-Off, `3`=Cutter, `4`=Applicator, `5`=Delayed cut, `6`=Linerless Peel, `7`=Linerless Rewind, `8`=Partial Cutter, `9`=RFID, `K`=Kiosk, `S/A`=Kiosk CutStream |
| `s` | print width mode |
| `t` | label waiting flag (`1` = label waiting in Peel-off Mode) |
| `uuuuuuuu` | labels remaining in batch |
| `v` | format while printing flag (always `1`) |
| `www` | number of graphic images stored in memory |

`mmm = m7 m6 m5 m4 m3 m2 m1 m0`: `m7`=Media Type (`0`=Die-Cut, `1`=Continuous); `m6`=Sensor Profile (`0`=Off, `1`=On); `m5`=Communications Diagnostics (`0`=Off, `1`=On); `m4..m1`=Unused; `m0`=Print Mode (`0`=Direct Thermal, `1`=Thermal Transfer). (Not: String 2'nin bazı alan değerleri yalnızca ZE500, Xi4, RXi4, ZM400/ZM600, RZ400/RZ600, ZT200 serilerinde desteklenir.)

**String 3** — `<STX>xxxx,y<ETX><CR><LF>` — `xxxx` = password (Link-OS v5.3 ve öncesi); `y` = `0` (static RAM not installed) / `1` (static RAM installed).

**SGD eşdeğeri:** `! U1 getvar "device.host_status"` aynı üç dizeyi döndürür; farkı, her satırın başındaki `STX` ve sonundaki `ETX`'in **bulunmamasıdır** (satırlar yalnızca `CR/LF` ile ayrılır) (kaynak: kılavuz s. 714–716).

---

### 3. `~HQ` Host Query Sorguları

Format: `~HQquery-type`. Yanıt `STX` ile başlar, satır araları `CR LF`, sonda `ETX` bulunur (kaynak: kılavuz s. 225–232).

| query-type | Döndürdüğü bilgi |
|---|---|
| `ES` | printer status — error & warning flags (aşağıdaki tablolar) |
| `HA` | hardware address of the internal wired print server (MAC) |
| `JT` | printhead test results özeti (`^JT` ile başlatılır) |
| `MA` | maintenance alert settings |
| `MI` | maintenance information (mesajlar `^MI` ile ayarlanır) |
| `OD` | odometer (print meters) |
| `PH` | printhead life history |
| `PP` | printer's Plug and Play string |
| `SN` | printer's serial number |
| `UI` | USB product ID ve BCD release version |

> Not: Bu kılavuz sürümünde (`P1134473-10EN Rev A`) `~HQ` altında **pil'e veya pause'a özel bir query-type yoktur**. Pil için ayrı `~HB` komutu ve `power.*` SGD'leri; pause durumu için `~HS` String 1 alan `c`, `device.pause`, veya `zpl.system_status` kullanılır.

#### 3.1 `~HQES` — Error Status (ERROR bit anlamları)

Yanıt formatı:

```
PRINTER STATUS
ERRORS:   1 00000000 0000000B
WARNINGS: 0 00000000 00000000
```

Yapı: `Flag  Group2(Nibbles 16-9)  Group1(Nibbles 8-1)`. **Flag** = 0 (hata yok) / 1 (en az bir hata var). Group 2 rezerve (`00000000`). Group 1, 8 hex nibble'dır; aynı nibble içindeki değerler toplanır (ör. `B` = `8+2+1` = Cutter Fault + Ribbon Out + Media Out).

Aşağıdaki tablo tüm yazıcılarda geçerli **temel ERROR bitlerini** verir (Group 1):

| Error Flag | Nibble | Hex değer |
|---|---|---|
| Media Out | Nibble 1 | `1` |
| Ribbon Out | Nibble 1 | `2` |
| Head Open | Nibble 1 | `4` |
| Cutter Fault | Nibble 1 | `8` |
| Printhead Over Temperature | Nibble 2 | `1` |
| Motor Over Temperature | Nibble 2 | `2` |
| Bad Printhead Element | Nibble 2 | `4` |
| Printhead Detection Error | Nibble 2 | `8` |
| Invalid Firmware Config. | Nibble 3 | `1` |
| Printhead Thermistor Open | Nibble 3 | `2` |

Nibble 4–6'daki bitler (Paused, Clear Paper Path Failed, Paper Feed Error, Presenter Not Running, Paper Jam during Retract, Black Mark not Found, Black Mark Calibrate Error, Retract Function timed out) **yalnızca KR403 kiosk yazıcılarında** desteklenir (kaynak: kılavuz Table 8, s. 226–227).

#### 3.2 `~HQES` — Warning Flags (WARNING bit anlamları)

`WARNINGS:` satırı da `Flag Group2 Group1` yapısındadır. Temel warning bitleri (Group 1, Nibble 1):

| Warning Flag | Nibble | Hex değer |
|---|---|---|
| Need to Calibrate Media | Nibble 1 | `1` |
| Clean Printhead | Nibble 1 | `2` |
| Replace Printhead | Nibble 1 | `4` |
| Paper-near-end Sensor (KR403) | Nibble 1 | `8` |

Nibble 2–3'teki `Sensor 1..8` uyarıları yalnızca KR403 kiosk yazıcılarında geçerlidir (kaynak: kılavuz Table 9, s. 227).

Örnek çözümleme: `ERRORS: 1 00000000 00000005` → Nibble 1 = `5` = `4+1` = **Head Open + Media Out**; `WARNINGS: 1 00000000 00000002` → **Clean Printhead** (kaynak: kılavuz s. 228).

#### 3.3 Diğer `~HQ` Örnekleri

```
~HQHA  -> MAC ADDRESS / 00:07:4d:2c:e0:7a
~HQJT  -> PRINT HEAD TEST RESULTS / 0,A,0000,0000,0000
          (element failure, M/A range, first test element, last test element, failure count)
~HQMA  -> MAINTENANCE ALERT SETTINGS (HEAD REPLACEMENT INTERVAL, HEAD CLEANING INTERVAL, UNITS ...)
~HQOD  -> PRINT METERS
          TOTAL NONRESETTABLE:   8560 "
          USER RESETTABLE CNTR1:    9 "
          USER RESETTABLE CNTR2: 8560 "
~HQPH  -> LAST CLEANED / HEAD LIFE HISTORY (line 1 = current head life; lines 2-10 = her değişim mesafesi)
~HQPP  -> PLUG AND PLAY MESSAGES (MFG / CMD / MDL)
~HQSN  -> SERIAL NUMBER
~HQUI  -> USB INFORMATION (PID / RELEASE VERSION)
```

`~HQOD` çıktısının ölçü birimi `^MA` komutu ile inç ("`"`") veya santimetre ("`cm`") olarak ayarlanır: `^XA^MA,,,,C^XZ`.

#### 3.4 SGD eşdeğeri — `zpl.system_status`

`! U1 getvar "zpl.system_status"` komutu `~HQES` ile aynı veriyi tek satırda döndürür:

```
"1,1,00000000,00000004,0,00000000,00000000"
 (flag, error flag, group2, group1, warning flag, group2, group1)
```

Bu örnekte error group1 = `00000004` → **Head Open** (kaynak: kılavuz s. 1097–1099).

---

### 4. SGD ile Anlık Durum Komutları

| SGD komutu | İşlev / Dönen değer |
|---|---|
| `! U1 getvar "device.host_status"` | `~HS` ile aynı üç dize (STX/ETX olmadan) |
| `! U1 getvar "zpl.system_status"` | `~HQES` error/warning flag alanları (tek satır) |
| `! U1 getvar "head.latch"` | `"ok"` = printhead closed, `"open"` = printhead open |
| `! U1 getvar "device.pause"` — `! U1 setvar "device.pause" ""` | pause durumu; setvar yazıcıyı Pause Mode'a alır (`~PP` eşdeğeri). `device.unpause` ile devam ettirilir |
| `! U1 getvar "media.media_low.warning"` | Supplies Warning system durumu: `"enabled"` / `"disabled"` (media-low uyarısı) |

> **`media.status` hakkında not:** İncelenen resmi kılavuzda (`P1134473-10EN Rev A`) tam olarak `media.status` adlı bir SGD **bulunamadı**. Media-out durumu pratikte şu yollarla tespit edilir: `device.host_status` String 1 alan `b` (paper out flag), `~HQES` Group 1 Nibble 1 = `1` (Media Out) veya `zpl.system_status`; media-low için `media.media_low.warning`; head-open için `head.latch`. (Bu SGD daha yeni Link-OS firmware'lerde bulunuyor olabilir; teyit edilemedi — bkz. gaps.)

---

### 5. Odometre / Sayaçlar (`odometer.*`)

Ömür boyu (non-resettable) ve kullanıcı tarafından sıfırlanabilir sayaçlar mevcuttur. Uzunluk sayaçları hem inç hem santimetre döndürür (kaynak: kılavuz s. 924–944).

| SGD komutu | Anlamı | Sıfırlanabilir mi? |
|---|---|---|
| `odometer.total_label_count` | Ömür boyu basılan etiket sayısı (form feed / kalibrasyon hariç). Örn: `"31084"` | Hayır |
| `odometer.total_print_length` | Ömür boyu toplam ortam hareketi (backfeed dahil). Örn: `"8560 INCHES, 21744 CENTIMETERS"` | Hayır |
| `odometer.media_marker_count` | Non-resettable media marker (gap/black mark) sayacı. `"0"`–`"4294967295"` | Hayır |
| `odometer.media_marker_count1` | Kullanıcı sıfırlanabilir sayaç 1. `! U1 setvar "odometer.media_marker_count1" "0"` | Evet (`"0"`) |
| `odometer.media_marker_count2` | Kullanıcı sıfırlanabilir sayaç 2 | Evet (`"0"`) |
| `odometer.net_media_length` | Kullanılan net media (ileri − geri hareket), inç ve cm | Getvar (cartridge/continuous) |
| `odometer.net_ribbon_length` | Kullanılan net ribbon uzunluğu, inç ve cm | Getvar |
| `odometer.label_dot_length` | Son basılan/beslenen etiketin dot uzunluğu | Getvar |
| `odometer.latch_open_count` | Printhead latch açılma sayısı. `"0"`–`"4294967295"` | Evet (setvar) |
| `odometer.headclean` | Son temizlemeden bu yana geçen ortam (inç/cm) | Evet (`"0"`) |
| `odometer.headnew` | Son head değişiminden bu yana geçen ortam (inç/cm) | Evet (`"0"`) |
| `odometer.total_cuts` | Cutter toplam kesim sayısı | Getvar |
| `odometer.retracts_count` | Etiket geri çekilme (retract) sayısı | Evet (`"0"`) |
| `odometer.user_label_count` | Son sıfırlamadan bu yana basılan etiket. `"0"`–`"65000"`; ilgili ZPL: `~RO1` | Evet (setvar) |
| `odometer.rfid.valid_resettable` / `odometer.rfid.void_resettable` | RFID geçerli / void etiket sayaçları | Evet (`"0"`) |

Örnek (sayaç okuma/sıfırlama):

```
! U1 getvar "odometer.media_marker_count1"   -> "8516 INCHES, 21632 CENTIMETERS"
! U1 setvar "odometer.media_marker_count1" "0"
! U1 getvar "odometer.media_marker_count1"   -> "0 INCHES, 0 CENTIMETERS"
```

---

### 6. Mobil Yazıcılarda Pil / Güç İzleme

**ZPL — `~HB` (Battery Status, yalnızca mobil yazıcılar):**

```
~HB  ->  <STX>hh.hh,bb.bb,bt<ETX><CR><LF>
```

`hh.hh` = current head voltage, `bb.bb` = current battery voltage, `bt` = battery temperature (Celsius). Daha hassas voltaj için `power.voltage` SGD önerilir (kaynak: kılavuz s. 218).

**SGD — `power.*`** (Power Precision Plus / Smart Battery destekli yazıcılar; kaynak: kılavuz s. 947–968):

| SGD komutu | Dönen değer |
|---|---|
| `power.voltage` | Anlık pil voltajı |
| `power.remaining_capacity` | Kalan kapasite (mAh). `"0 mAh"`–`"65535 mAh"`. Örn: `"1846 mAh"` |
| `power.percent_health` | Pil sağlığı (design capacity'ye göre %). `"0"`–`"100"`. Örn: `"90"` |
| `power.cycle_count` | Şarj döngü sayısı (pack'in %80 kapasitesi = 1 döngü). Örn: `"77"` |
| `power.temperature` | Pil sıcaklığı (°C). Örn: `"25.40 C"` |
| `power.current` | Anlık akım (mA); pozitif = charging, negatif = discharging |
| `power.average_current` | Ortalama akım (mA) |
| `power.battery_type` | `"sb"` (smart battery), `"ppp"` (Power Precision Plus), `"none"`, `"unmanaged"` |
| `power.part_number` | Pil parça numarası (≤10 haneli) |

---

### 7. Gerçek Zamanlı Alarmlar — ZebraNet Alert Sistemi (Push)

#### 7.1 `^SX` — Set ZebraNet Alert

Format: `^SXa,b,c,d,e,f` (V48.12.4+; kaynak: kılavuz s. 352–353).

- `a` = condition type
- `b` = destination (route)
- `c` = enable condition **set** alert (`Y`/`N`)
- `d` = enable condition **clear** alert (`Y`/`N`)
- `e` = destination setting (e-mail adresi / IP adresi / SNMP trap adresi)
- `f` = port number (TCP/UDP, `0`–`65535`)

**Condition type (`a`) değerleri:** `A`=paper out, `B`=ribbon out, `C`=printhead over-temp, `D`=printhead under-temp, `E`=head open, `F`=power supply over-temp, `G`=ribbon-in warning (Direct Thermal), `H`=rewind full, `I`=cut error, `J`=printer paused, `K`=PQ job completed, `L`=label ready, `M`=head element out, `N`=ZBI runtime error, `O`=ZBI forced error, `P`=power on, `Q`=clean printhead, `R`=media low, `S`=ribbon low, `T`=replace head, `U`=battery low, `V`=RFID error (RFID yazıcılar), `*`=all errors.

**Destination (`b`) değerleri:** `A`=serial port, `B`=parallel port (bidirectional gerektirir), `C`=e-mail address, `D`=TCP/IP, `E`=UDP/IP, `F`=SNMP trap.

Hangi olayın hangi hedefe gönderileceği örnekleri:

```
Serial:    ^SXA,A,Y,Y
Parallel:  ^SXA,B,Y,Y
E-Mail:    ^SXA,C,Y,Y,admin@company.com
TCP:       ^SXA,D,Y,Y,123.45.67.89,1234
UDP:       ^SXA,E,Y,Y,123.45.67.89,1234
SNMP Trap: ^SXA,F,Y,Y,255.255.255.255
```

SNMP trap'te `255.255.255.255` yazmak bildirimi ağdaki tüm SNMP manager'lara **broadcast** eder; tek bir manager için spesifik adres girilir (kaynak: kılavuz s. 353).

#### 7.2 `^SQ` — Halt ZebraNet Alert

Format: `^SQa,b,c` — `a` = condition type (yukarıdaki liste; ek olarak `W`=all errors [RFID], `*`=all errors [non-RFID]), `b` = destination (`*` = tüm hedefler için durdur), `c` = `Y` (halt messages) / `N` (start messages), varsayılan `Y` (kaynak: kılavuz s. 346–347). Örnek RFID hatasını durdurma/başlatma: `^SX`/`^SQ` ile condition type `V` kullanılır.

#### 7.3 SGD ile Alarm Yapılandırma — `alerts.*` (Link-OS)

`^SX` gerektirmeden, USB/serial gibi yerel portlar dahil alarm eklemeyi sağlar (kaynak: kılavuz s. 613–617):

```
! U1 setvar "alerts.add" "[condition],[destination],[set],[clear],[destination_address],[port],[quelling],[SGD_name]"
```

Örnek: `! U1 setvar "alerts.add" "PAPER OUT,SERIAL,Y,N,,0,,"`. Hem set hem clear `FALSE` yapılırsa alarm silinir.

**`alerts.conditions`** (getvar ile listelenen olaylar): `PAPER OUT, RIBBON OUT, HEAD TOO HOT, HEAD COLD, HEAD OPEN, SUPPLY TOO HOT, RIBBON IN, REWIND, CUTTER JAM, MED, PRINTER PAUSED, PQ JOB COMPLETED, LABEL READY, HEAD ELEMENT BAD, BASIC RUNTIME, BASIC FORCED, POWER ON, CLEAN PRINTHEAD, MEDIA LOW, RIBBON LOW, REPLACE HEAD, BATTERY LOW, RFID ERROR, ALL MESSAGES, COLD START, SGD SET`.

**`alerts.destinations`** (getvar ile listelenen hedefler): `SERIAL, PARALLEL, E-MAIL, TCP, UDP, SNMP, USB, HTTP-POST, BLUETOOTH, SDK, MQTT`.

`alerts.configured` varsayılanı: `"COLD START,SNMP,Y,N,255.255.255.255,162,N"` — yani SNMP trap için **varsayılan port `162`**'dir.

#### 7.4 Weblink / HTTP-POST (buluta push)

`HTTP-POST` hedefi, yazıcının bir HTTP sunucusuna (ör. bulut) POST ile alarm göndermesini sağlar; kimlik doğrulama ve loglama `alerts.http.authentication.*` ve `alerts.http.logging.*` ile yönetilir. Kalıcı giden bağlantı (Link-OS Cloud Connect) `weblink.enable`, `weblink.ip.conn[1|2].location`, `weblink.cloud_connect.enable` gibi `weblink.*` SGD'leri ile yapılandırılır (kaynak: kılavuz içindekiler, s. 1346–1369).

#### 7.5 Yapılandırılmış alarmları okuma — `~HU`

`~HU` mevcut ZebraNet Alert yapılandırmasını döndürür. Örnek satır `B,C,Y,Y,ADMIN@COMPANY.COM,0` şu anlama gelir: condition `B` (ribbon out) → destination `C` (e-mail), set=`Y`, clear=`Y`, adres, port `0`. **Hiç `^SX` alarmı tanımlı değilse yazıcı `~HU`'ya yanıt vermez** (kaynak: kılavuz s. 238). SGD eşdeğeri: `! U1 getvar "alerts.configured"` (`|` ile ayrılmış liste).

---

### 8. SNMP ile İzleme

Zebra yazıcıları SNMP üzerinden hem poll (GET, port `161/UDP`) hem push (trap, port `162/UDP`) destekler. Zebra'nın IANA enterprise (private) numarası **`1.3.6.1.4.1.10642`**'dir (kaynak: https://oid-base.com/get/1.3.6.1.4.1.10642). Spesifik durum/health OID'leri Zebra'nın MIB dosyalarından (**`ZEBRA-QL-MIB`**, kaynak: https://mibbrowser.online/mibdb_search.php?mib=ZEBRA-QL-MIB) ve standart **Printer-MIB (RFC 3805, `1.3.6.1.2.1.43`)** / Host Resources MIB'den alınmalıdır. SNMP trap hedefi ZPL tarafında `^SXa,F,Y,Y,<manager_ip>` ile tanımlanır.

---

### 9. Hata Tespiti — Özet Öneri

- **Tek seferlik anlık kontrol:** `~HS` / `device.host_status` (media/ribbon/head/pause/temp bayrakları) + `~HQES` / `zpl.system_status` (bit düzeyinde error/warning).
- **`~HS` yanıtsızlığı** başlı başına kritik hata (media/ribbon out, head open, over-temp, rewinder full) işaretidir; bu durumlar mutlaka push alarm ile de yakalanmalıdır.
- **Sürekli/gerçek zamanlı izleme:** `^SX` veya `alerts.add` ile media out, head open, ribbon out, cover/head open, battery low gibi olayları SNMP trap / TCP / e-mail / HTTP-POST (weblink) hedeflerine yönlendirin.
- **Bakım/ömür takibi:** `odometer.*` sayaçları ve `~HQPH`/`~HQMA`; mobil filoda `~HB` + `power.percent_health` / `power.cycle_count`.

---

## Kaynaklar

- [Zebra ZPL II, ZBI 2, Set-Get-Do, Mirror, WML Programming Guide (P1134473-10EN Rev A) - resmi PDF](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf)
- [~HS (Host Status) - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-zpl-commands/r-zpl-hs.html)
- [~HQ (Host Query) - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-zpl-commands/r-zpl-hq.html)
- [device.host_status (SGD) - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-sgd-printer-commands/r-sgd-device-host-status.html)
- [Host Status Commands (Advanced Techniques) - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-adv-techn-advanced-techniques/r-zpl-adv-techn-host-status-commands.html)
- [zpl.system_status (SGD) - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-command-reference/zpl-system_status.html)
- [odometer.total_label_count (SGD) - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-sgd-printer-commands/r-sgd-odometer-total-label-count.html)
- [device.pause (SGD) - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-sgd-printer-commands/r-sgd-device-pause.html)
- [Ribbon and Media usage tracking on Zebra Printers - Zebra Developer Portal](https://developer.zebra.com/content/ribbon-and-media-usage-tracking-zebra-printers)
- [OID repository 1.3.6.1.4.1.10642 (Zebra Technologies enterprise OID)](https://oid-base.com/get/1.3.6.1.4.1.10642)
- [ZEBRA-QL-MIB SNMP OID list](https://mibbrowser.online/mibdb_search.php?mib=ZEBRA-QL-MIB)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 11
>
> **Doğrulanamayan / eksik noktalar:**
>  - media.status: İncelenen resmi kılavuzda (P1134473-10EN Rev A) 'media.status' adlı bir SGD komutu bulunamadı. Media-out durumu device.host_status String 1 alan b, ~HQES Nibble1=1 veya media.media_low.warning ile izleniyor. Bu komut daha yeni Link-OS firmware'lerde mevcut olabilir; techdocs.zebra.com sayfaları JavaScript ile render edildiği için doğrudan teyit edilemedi.
>  - ~HQ altında pil'e veya pause'a özel bir query-type bu kılavuz sürümünde yok. Pil için ayrı ~HB komutu + power.* SGD; pause için ~HS field c / device.pause / zpl.system_status kullanılıyor. Firmware'e özgü ek ~HQ query-type'ları olabilir.
>  - KR403 kiosk yazıcılarına özel error/warning nibble hizalaması (Nibble 4-6 ve Sensor 1-8) PDF metin çıkarımında sütun kayması nedeniyle belirsiz; bu bitlerin kesin nibble/hex değerleri için resmi Table 8/9/25/26 görsel olarak doğrulanmalı. Genel yazıcılarda geçerli Nibble 1-3 bitleri kesin doğrulandı.
>  - Zebra SNMP alt-OID'leri (model, firmware version, friendly name vb.) resmi MIB dosyalarından (ZEBRA-QL-MIB ve Printer-MIB RFC 3805 @ 1.3.6.1.2.1.43) alınmalı; web arama snippet'inde geçen spesifik alt-OID'ler resmi Zebra kaynağından birebir teyit edilmedi.
>  - power.voltage dönüş tipinde küçük tutarsızlık: power.voltage tanımı 'integers' derken, ~HB notu daha hassas okuma için power.voltage'ın X.XX (yüzde birlik) döndürdüğünü söylüyor.
>  - Raw TCP port 9100 ve SNMP port 161/162 yaygın/standart değerlerdir; 9100 bu ZPL kılavuzunda açıkça belirtilmiyor (ağ yapılandırma kılavuzlarında yer alır), SNMP trap 162 ise alerts.configured varsayılanından teyit edildi.
