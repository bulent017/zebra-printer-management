[← Dökümantasyon indeksi](index.md)

## ZPL Yonetim ve Kontrol Komutlari

Bu bolum, Zebra yazicilarinda baski formatindan cok **yapilandirma, kontrol ve durum sorgulama** amaciyla kullanilan ZPL komutlarini belgeler. Tum sozdizimi, deger araliklari ve donus alanlari, resmi *ZPL II, ZBI 2, Set-Get-Do, Mirror, WML Programming Guide* (belge no **P1134473-10EN Rev A**) kilavuzundan birebir alinmistir (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf). Komut adlari, port/kod degerleri ve degisken adlari orijinal/Ingilizce birakilmis, aciklamalar Turkce verilmistir.

---

### 1. Komut turleri: ZPL format (`^`) vs ZPL kontrol (`~`) vs SGD

Zebra yazicilari uc farkli komut ailesini ayni yaziciya (genellikle) ayri dosyalar halinde gonderilerek kabul eder:

| Tur | On ek | Ne zaman islenir | Amac | On ek degistirme |
|---|---|---|---|---|
| **Format komutu** | `^` (caret, varsayilan) | Alindigi **sirayla** islenir; `^XA`...`^XZ` format bloguna aittir | Etiket formati + kalici yapilandirma (`^MM`, `^MN`, `^PW`, `^KN`, `^JU` vb.) | `^CC` / `~CC` (Change Caret) |
| **Kontrol komutu** | `~` (tilde, varsayilan) | Alinir alinmaz **hemen** islenir; format blogu gerektirmez | Aninda eylem/durum (`~HS`, `~HQ`, `~JC`, `~SD`, `~WC` vb.) | `^CT` / `~CT` (Change Tilde) |
| **SGD (Set-Get-Do)** | `! U1 setvar/getvar/do` | Alinir alinmaz hemen islenir | Yapilandirma degerlerini oku/yaz | — |

- `^CC`/`~CC`: format komut on ekini degistirir (varsayilan `^`). Sozdizimi: `^CCx` veya `~CCx` (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf).
- `^CT`/`~CT`: kontrol komut on ekini degistirir (varsayilan `~`). Sozdizimi: `^CTa` veya `~CTa`.
- `^CD`/`~CD`: parametre ayirici (delimiter) karakterini degistirir (varsayilan virgul `,`).

**SGD komut yapisi** (case-sensitive, tumu kucuk harf, bosluk veya CR/LF `0x0D,0x0A` ile sonlandirilir):

```
! U1 setvar "ip.addr" "value"
! U1 getvar "device.host_status"
```

Resmi uyarilar: SGD komutlari **buyuk/kucuk harfe duyarlidir**; ZPL ve SGD komutlari yaziciya **ayri dosyalar** olarak gonderilmelidir; ayni ayar hem ZPL hem SGD ile degistirilebilir ve **en son gonderilen komut turu gecerli degeri belirler** (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf).

---

### 2. Format cercevesi: `^XA` / `^XZ`

Her gecerli ZPL formati `^XA` ile baslar, `^XZ` ile biter.

| Komut | Ad | Sozdizimi | Aciklama |
|---|---|---|---|
| `^XA` | Start Format | `^XA` | Yeni etiket formatinin baslangici (acilis parantezi). Tek ASCII kontrol karakteri **STX (Control-B, hex `02`)** ile de gonderilebilir. |
| `^XZ` | End Format | `^XZ` | Etiket formatinin sonu (kapanis parantezi); alindiginda etiket yazdirilir. Tek ASCII karakteri **ETX (Control-C, hex `03`)** ile de gonderilebilir. |

Yapilandirma amacli komutlar bir `^XA ... ^XZ` blogu icine sarilabilir, ornegin:

```
^XA
^MMT
^PW609
^JUS
^XZ
```

---

### 3. Kalici kaydetme: `^JU` (Configuration Update)

`^JU` komutu yazicinin aktif yapilandirmasini yonetir. **Ayarlar tek basina kalici degildir; kalici hale getirmek icin `^JUS` gonderilmelidir.**

Sozdizimi: `^JUa`

| Parametre `a` | Anlami |
|---|---|
| `S` | **Save** — mevcut ayarlari kaydet (guc acilisinda bu degerler kullanilir) |
| `R` | **Recall** — en son kaydedilen ayarlari geri cagir |
| `F` | Fabrika ayarlarini yeniden yukle |
| `N` | Fabrika ag (network) ayarlarini yeniden yukle |
| `A` | Fabrika ayarlarini **ve** fabrika ag ayarlarini yeniden yukle |

Not: `F`, `N`, `A` ile yuklenen degerler `^JUS` ile kaydedilmezse guc kapaninca kaybolur (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf). Ornegin `^KN` (yazici adi), `^LL` (etiket uzunlugu) gibi komutlarin kalici olmasi icin ardindan `^JUS` gonderilmelidir.

**Yaygin kullanim:**

```
^XA
^JUS
^XZ
```

---

### 4. Kalibrasyon: `~JC`, `~JG` (ve `^JC` notu)

| Komut | Ad | Sozdizimi | Aciklama |
|---|---|---|---|
| `~JC` | Set Media Sensor Calibration | `~JC` | Etiket uzunlugu olcumunu zorlar ve medya + ribbon sensor degerlerini ayarlar. Continuous Mode'da yalnizca media ve ribbon sensorleri kalibre edilir. HC100 yazicida yok sayilir. |
| `~JG` | Graphing Sensor Calibration | `~JG` | Sensor degerlerinin grafigini (media sensor profile) yazdirir. Termal transfer yazicida bir dizi profil etiketi uretir. |

> **Onemli — `^JC` hakkinda:** Bu resmi kilavuzda (P1134473-10EN) bagimsiz bir `^JC` komutu **yoktur**. Kalibrasyon komutu tilde on ekli `~JC`'dir; `^MF` parametre aciklamasinda da `C = (see ~JC definition)` seklinde `~JC`'ye atif yapilir. `^JC` ifadesi buyuk olasilikla `~JC` ile karistirilmistir (bkz. gaps).

---

### 5. Medya, mod ve baski kontrol komutlari

| Komut | Ad | Sozdizimi | Degerler / Anlam |
|---|---|---|---|
| `^MF` | Media Feed | `^MFp,h` | Guc acilisinda (`p`) ve kafa kapanisinda hata temizlendikten sonra (`h`) medya davranisi. Degerler: `F`=feed to first web after sensor, `C`=see `~JC` (kalibrasyon), `L`=see `~JL`, `N`=no media feed, `S`=short calibration. **Varsayilan: `C`**. |
| `^MM` | Print Mode | `^MMa,b` | `a`: `T`=Tear-off, `P`=Peel-off, `R`=Rewind, `A`=Applicator, `C`=Cutter, `D`=Delayed cutter, `F`=RFID, `K`=Kiosk. `b`=prepeel select `Y`/`N` (varsayilan `N`). |
| `^MN` | Media Tracking | `^MNa,b` | `a`: `N`=continuous, `Y`/`W`=non-continuous web sensing, `M`=non-continuous mark sensing, `A`=auto-detect (KR403), `V`=continuous variable length. `b`=black mark offset (dots), yalniz `a=M` iken gecerli; varsayilan `0`. |
| `^MT` | Media Type | `^MTa` | `T`=thermal transfer media (ribbon), `D`=direct thermal media (ribbonsuz). Deger girilmezse komut yok sayilir. |
| `^PR` | Print Rate | `^PRp,s,b` | `p`=print speed, `s`=slew speed, `b`=backfeed speed. Bkz. asagidaki hiz tablosu. |
| `~SD` | Set Darkness | `~SD##` | Koyulugu **mutlak** olarak ayarlar; `##` = `00`–`30`. Varsayilan: son kalici kaydedilen deger. XiIIIPlus/Xi4/RXi4'te 0–30, 0.1 adimli ( or. `~SD8.3`). |
| `^MD` | Media Darkness | `^MDa` | Koyulugu mevcut degere **gore (relatif)** ayarlar; `a` = `-30`–`30`. Guc acilisi degeri `0`. `~SD` degeri, varsa `^MD` degerine eklenir (ikisi toplanir). G-Series'te `^MD` guc dongusunde kalicidir. |
| `^LL` | Label Length | `^LLy,x` | Continuous medyada etiket uzunlugu. `y`=1–32000 dots. `x`: `N`=yalniz continuous medya, `Y`=Gap/Mark dahil tum medya. `^JUS` alinmadikca guc dongusunde **kalici degildir**. |
| `^LH` | Label Home | `^LHx,y` | Etiket sifir noktasini (0,0 sol-ust) tasir. `x`,`y`=0–32000 dots. Ilk `^FS`'ten once gelmelidir. |
| `^PW` | Print Width | `^PWa` | Baski genisligi (dots), `a`=2..etiket genisligi. Varsayilan: son kalici kaydedilen deger. |
| `^KN` | Define Printer Name | `^KNa,b` | `a`=yazici adi (16 karaktere kadar), `b`=aciklama (35 karaktere kadar). **Kalici olmasi icin `^JUS` gerekir.** Parametresiz `^KN` adi/aciklamayi bosaltir. |

**`^PR` hiz degerleri (print/slew/backfeed icin ortak; kaynak: guide s.326):**

| Kod | Hiz | Kod | Hiz |
|---|---|---|---|
| `1` | 25.4 mm/s (1 ips) | `7` | 177.8 mm/s (7 ips) |
| `A` veya `2` | 50.8 mm/s (2 ips) | `E` veya `8` | 203.2 mm/s (8 ips) |
| `B` veya `3` | 76.2 mm/s (3 ips) | `9` | 220.5 mm/s (9 ips) |
| `C` veya `4` | 101.6 mm/s (4 ips) | `10` | 245 mm/s (10 ips) |
| `5` | 127 mm/s (5 ips) | `11` | 269.5 mm/s (11 ips) |
| `D` veya `6` | 152.4 mm/s (6 ips) | `12` | 304.8 mm/s (12 ips) |

Varsayilanlar: `p` icin `A`, `s` icin `D`, `b` icin `A`. `13`/`14` (13/14 ips) yalniz Xi4/RXi4'te. Yazici fiziksel limitin ustunde bir deger kabul etse de yalniz destekledigi hizda calisir (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf).

**Ornek yapilandirma:**

```
^XA
^MTT
^MNY
^PR4,6,2
~SD20
^PW812
^JUS
^XZ
```

---

### 6. Durum ve sorgu komutlari

#### 6.1 `~HS` — Host Status (uc satirli durum)

Host `~HS` gonderdiginde yazici **uc veri stringi** dondurur. Her string bir `<STX>` ile baslar ve `<ETX><CR><LF>` ile biter; host her stringi ayri satira yazdirir (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf).

> **Not:** Yazici su durumlardaysa `~HS`'e yanit **vermez**: MEDIA OUT, RIBBON OUT, HEAD OPEN, REWINDER FULL, HEAD OVER-TEMPERATURE.

**String 1** — `<STX>aaa,b,c,dddd,eee,f,g,h,iii,j,k,l<ETX><CR><LF>`

| Alan | Anlam |
|---|---|
| `aaa` | communication (interface) settings — baud rate, data bits, stop bits, parity, handshake; 8-bitlik ikili sayinin 3 haneli ondalik gosterimi |
| `b` | paper out flag (1 = paper out) |
| `c` | pause flag (1 = pause active) |
| `dddd` | label length (dot cinsinden deger) |
| `eee` | number of formats in receive buffer |
| `f` | buffer full flag (1 = receive buffer full) |
| `g` | communications diagnostic mode flag (1 = diagnostic mode active) |
| `h` | partial format flag (1 = partial format in progress) |
| `iii` | unused (always 000) |
| `j` | corrupt RAM flag (1 = configuration data lost) |
| `k` | temperature range (1 = under temperature) |
| `l` | temperature range (1 = over temperature) |

`aaa` cozumleme tablosu (ondalik -> ikili): `a7`=Handshake (0=Xon/Xoff, 1=DTR), `a6`=Parity (0=Odd, 1=Even), `a5`=Disable/Enable (0/1), `a4`=Stop Bits (0=2 Bits, 1=1 Bit), `a3`=Data Bits (0=7 Bits, 1=8 Bits); `a2a1a0`=Baud (000=110, 001=300, 010=600, 011=1200, 100=2400, 101=4800, 110=9600, 111=19200; 1000=28800, 1001=38400, 1010=57600, 1011=14400).

**String 2** — `<STX>mmm,n,o,p,q,r,s,t,uuuuuuuu,v,www<ETX><CR><LF>`

| Alan | Anlam |
|---|---|
| `mmm` | function settings — media type, sensor profile status, communication diagnostics; 8-bitlik ikili sayinin 3 haneli ondalik gosterimi (yalniz ZE500, Xi4, RXi4, ZM400/ZM600, RZ400/RZ600 destekler) |
| `n` | unused |
| `o` | head up flag (1 = head in up position) |
| `p` | ribbon out flag (1 = ribbon out) |
| `q` | thermal transfer mode flag (1 = Thermal Transfer Mode selected) |
| `r` | Print Mode: 0=Rewind, 1=Peel-Off, 2=Tear-Off, 3=Cutter, 4=Applicator, 5=Delayed cut, 6=Linerless Peel, 7=Linerless Rewind, 8=Partial Cutter, 9=RFID, K=Kiosk, S/A=Kiosk CutStream |
| `s` | print width mode |
| `t` | label waiting flag (1 = label waiting in Peel-off Mode) |
| `uuuuuuuu` | labels remaining in batch |
| `v` | format while printing flag (always 1) |
| `www` | number of graphic images stored in memory |

`mmm` cozumlemesi: `m7`=Media Type (0=Die-Cut, 1=Continuous), `m6`=Sensor Profile (0=Off, 1=On), `m5`=Communications Diagnostics (0=Off, 1=On), `m0`=Print Mode (0=Direct Thermal, 1=Thermal Transfer).

**String 3** — `<STX>xxxx,y<ETX><CR><LF>` — `y`: `0` = static RAM not installed, `1` = static RAM installed.

#### 6.2 `~HI` — Host Identification

Sozdizimi: `~HI`. Yazici sunu dondurur:

```
XXXXXX,V1.0.0,dpm,000KB,X
```

| Alan | Anlam |
|---|---|
| `XXXXXX` | model of Zebra printer |
| `V1.0.0` | version of software (firmware) |
| `dpm` | dots/mm (6, 8, 12 veya 24 dots/mm printheads) |
| `000KB` | memory (512KB=1/2 MB, 1024KB=1 MB, 2048KB=2 MB, 4096KB=4 MB, 8192KB=8 MB) |
| `X` | recognizable options (or. cutter) |

#### 6.3 `~HQ` — Host Query

`~HQ` komut grubu, yazicidan host'a bilgi gonderir. Sozdizimi: `~HQquery-type`. Yanit **`STX` ile baslar, satirlar arasina `CR LF` eklenir, `ETX` ile biter**. Deger gecerli degilse komut yok sayilir (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf).

| `query-type` | Anlami | Ornek yanit |
|---|---|---|
| `ES` | requests the printer's status (error + warning flags) | `PRINTER STATUS` / `ERRORS: 1 00000000 0000000B` / `WARNINGS: 0 00000000 00000000` |
| `HA` | hardware address of the internal wired print server | `MAC ADDRESS` / `00:07:4d:2c:e0:7a` |
| `JT` | printhead test results ozeti (bkz. `^JT`) | `PRINT HEAD TEST RESULTS` / `0,A,0015,0367,0000` |
| `MA` | maintenance alert settings | `MAINTENANCE ALERT SETTINGS` / `HEAD REPLACEMENT INTERVAL: 1 km` ... |
| `MI` | maintenance information (mesajlar; `^MI` ile denetlenir) | `MAINTENANCE ALERT MESSAGES` / `CLEAN: ...` / `REPLACE: ...` |
| `OD` | odometer (birim `^MA` ile denetlenir) | `PRINT METERS` / `TOTAL NONRESETTABLE: 8560 "` / `USER RESETTABLE CNTR1: 9 "` / `CNTR2: 8560 "` |
| `PH` | printhead life history | `LAST CLEANED: 257 "` / `HEAD LIFE HISTORY` / `1: 257 "` ... |
| `PP` | printer's Plug and Play string | `PLUG AND PLAY MESSAGES` / `MFG: Zebra Technologies` / `CMD: ZPL` / `MDL: GX420t` |
| `SN` | printer's serial number | `SERIAL NUMBER` / `41A06440023` |
| `UI` | USB product ID and BCD release version | `USB INFORMATION` / `PID: 0085` / `RELEASE VERSION: 15.01` |

**`~HQES` hata cozumleme ornegi:** `ERRORS: 1 00000000 0000000B` -> nibble 1 = `B` = `8+2+1`: cutter fault (8) + ribbon out (2) + media out (1). Hata bayraklarindan bazilari: Head Open = nibble 1 degeri `4`, Media Out = `1`, Ribbon Out = `2`, Cutter Fault = `8`, Paused = nibble 5 degeri `1`, Printhead Detection Error = nibble 2 degeri `8` (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf).

**Uyari (warning) bayrak ornegi:** `WARNINGS: 1 00000000 00000002` -> Clean Printhead (nibble 1 = `2`); Replace Printhead = `4`; Need to Calibrate Media = `1`.

> **Pil/battery sorgusu notu:** Bu kilavuzda `~HQ` alt komutlari arasinda dogrudan bir "battery/pil" query'si listelenmez; sayac/odometre icin `OD`, kafa omru icin `PH` kullanilir. Pille ilgili durum icin SGD (`power.*`) veya `~JF`/`~KB` gibi ayri komutlar soz konusudur (bkz. gaps).

#### 6.4 Diger durum/bellek/config komutlari

| Komut | Ad | Sozdizimi | Aciklama |
|---|---|---|---|
| `^HH` | Configuration Label Return | `^HH` | Yazici yapilandirmasini bir terminal emulatoru uzerinden host'a **geri yansitir** (or. `^XA^HH^XZ`). |
| `~HM` | Host RAM Status | `~HM` | RAM durumunu dondurur: `1024,0780,0780` = kurulu toplam RAM (KB), kullaniciya acik maksimum RAM (KB), su an kullaniciya acik RAM (KB). |
| `~HI` | Host Identification | `~HI` | (bkz. 6.2) |
| `~HS` | Host Status | `~HS` | (bkz. 6.1) — uc satirli anlik durum. |
| `~WC` | Print Configuration Label | `~WC` | Yazici yapilandirma etiketini **yazdirir** (sensor tipi, network ID, ZPL mode, firmware version vb.). Yalniz yazici bostayken calisir. |

> `^HH` yapilandirmayi **host'a geri gonderir** (baskı yapmaz); `~WC` yapilandirma etiketini **kagida yazdirir**. Bu ikisi karistirilmamalidir.

---

### 7. Ozet komut tablosu

| Komut | Kategori | Amac |
|---|---|---|
| `^XA` / `^XZ` | Format cercevesi | Format baslat / bitir (STX / ETX) |
| `^JU` (`^JUS`/`^JUR`/`^JUF`/`^JUN`/`^JUA`) | Kalicilik | Ayarlari kaydet/geri cagir/fabrika |
| `~JC` | Kalibrasyon | Media/ribbon sensor kalibrasyonu + uzunluk olcumu |
| `~JG` | Kalibrasyon | Sensor profil grafigi yazdir |
| `^MF` | Medya kontrol | Guc acilisi/kafa kapanisi medya besleme |
| `^MM` | Mod | Print mode (Tear/Peel/Rewind/Cutter/...) |
| `^MN` | Medya | Media tracking (continuous/non-continuous/mark) |
| `^MT` | Medya | Thermal transfer / direct thermal |
| `^PR` | Baski | Print/slew/backfeed hizi |
| `~SD` / `^MD` | Koyuluk | Darkness (mutlak / relatif; degerler toplanir) |
| `^LL` / `^LH` / `^PW` | Etiket boyutu | Uzunluk / home / genislik |
| `^KN` | Kimlik | Yazici adi + aciklama |
| `~HS` | Durum | Uc satirli host status |
| `~HI` | Durum | Model/firmware/dpm/memory/options |
| `~HQ` | Sorgu | ES/HA/JT/MA/MI/OD/PH/PP/SN/UI |
| `^HH` | Sorgu | Yapilandirmayi host'a yansit |
| `~HM` | Bellek | RAM durumu |
| `~WC` | Cikti | Yapilandirma etiketini yazdir |
| `^CC`/`~CC`, `^CT`/`~CT`, `^CD`/`~CD` | On ek/delimiter | Caret / tilde / delimiter degistir |

---

## Kaynaklar

- [ZPL II, ZBI 2, Set-Get-Do, Mirror, WML Programming Guide (P1134473-10EN Rev A) - Resmi PDF](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf)
- [~HS (Host Status) - ZPL Programming Guide, docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-zpl-commands/r-zpl-hs.html)
- [~HQ (Host Query) - ZPL Programming Guide, docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-zpl-commands/r-zpl-hq.html)
- [ZPL Commands (komut dizini) - docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-zpl-commands.html)
- [Host Status Commands - Advanced Techniques, docs.zebra.com](https://docs.zebra.com/us/en/printers/software/zpl-pg/c-zpl-adv-techn-advanced-techniques/r-zpl-adv-techn-host-status-commands.html)
- [ZPL Command Information and Details - Zebra Support Knowledge Article](https://www.zebra.com/us/en/support-downloads/knowledge-articles/zpl-command-information-and-details.html)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 6
>
> **Doğrulanamayan / eksik noktalar:**
>  - Task '^JC' komutunu listeliyor ancak P1134473-10EN kilavuzunda bagimsiz bir ^JC komutu YOK; kalibrasyon komutu tilde on ekli ~JC'dir (^MF icinde 'C = see ~JC definition' olarak atif verilir). '^JC' ifadesi buyuk olasilikla ~JC ile karistirilmis.
>  - Task ~HQ altinda 'pil/battery' sorgusundan bahsediyor; ancak resmi kilavuzda ~HQ alt komutlari arasinda dogrudan bir battery/pil query'si listelenmiyor (mevcut olanlar: ES, HA, JT, MA, MI, OD, PH, PP, SN, UI). Pil durumu icin SGD power.* veya ~JF/~KB gibi ayri komutlar gerekebilir; bu ayrica dogrulanmali.
>  - ~HS String 2 (mmm function settings ve Print Mode degerleri 4-5) yalnizca belirli modellerde (ZE500, Xi4, RXi4, ZM400/ZM600, RZ400/RZ600) desteklenir; diger modellerde bazi alanlarin davranisi model/firmware'e bagli degisebilir.
>  - docs.zebra.com komut sayfalari JavaScript ile render edilen SPA oldugundan icerikleri WebFetch ile dogrudan cekilemedi; tum komut ayrintilari resmi PDF kilavuzdan (P1134473-10EN Rev A) birebir dogrulandi. Sayfa URL'leri gecerli ancak metin teyidi PDF uzerinden yapildi.
>  - Firmware surumune bagli davranislar (or. baud 28800/38400/57600'in yalniz belirli modellerde olmasi, ^MM K/L/U degerlerinin modele ozgulugu) kilavuzda dipnotlarla belirtilmis; belirli bir yazici modeli icin kesin destek durumu o modelin User Guide'indan teyit edilmelidir.
