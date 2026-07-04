[← Dökümantasyon indeksi](index.md)

## Mobil Yazicilar ve Bluetooth Kanali

Zebra mobil yazicilarinda Bluetooth, kablosuz altyapiya (access point) ihtiyac duymadan el terminali ile yazici arasinda dogrudan (point-to-point) baglanti kurmak icin kullanilan birincil kanaldir. Bu bolum; ZQ/QLn mobil aileyi, `power.*` pil yonetimi SGD komutlarini, Bluetooth Classic (SPP) ile Bluetooth Low Energy (BLE) arasindaki farki, eslestirme ve guvenlik degiskenlerini, Bluetooth uzerinden ZPL/SGD gonderimini, Android + Link-OS SDK senaryosunu ve EU RED / Protected Mode'un kuruluma etkisini resmi Zebra kaynaklarina dayanarak belgelemektedir.

---

### 1. Zebra Mobil Yazici Ailesi ve Bluetooth Radyo Ozellikleri

Zebra mobil (portable) yazici ailesi baslica QLn ve ZQ serilerinden olusur; her modelin destekledigi Bluetooth surumu ve radyo secenegi farklidir. Ilk BLE destekleyen Zebra yazicisi ZQ500 serisidir (kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/application-notes/AppNote-BlueToothLE-v4.pdf).

| Model | Bluetooth / Kablosuz Secenekleri | Not |
|---|---|---|
| P4T | BT 2.0 (standard), 802.11b/g (optional) | Eski nesil |
| QLn420 | BT 2.1 (optional), Dual Radio (BT 3.0 + 802.11 a/b/g/n) | QLn ailesi |
| ZQ110 | BT 3.0 (standard), 802.11b/g (optional) | |
| ZQ320 | BT (Classic, LE 4.0); Dual Radio (BT Classic, LE 4.0 + 802.11ac) | |
| ZQ510 / ZQ520 | BT 4.0/LE + BT 3.0; Dual Radio (BT 3.0 + 802.11 a/b/g/n) | ZQ500 serisi |
| ZQ610 / ZQ620 / ZQ630 | BT 4.2 (Classic and BLE); Dual Radio (BT 4.2 + 802.11AC) | ZQ600 serisi |
| ZQ511 / ZQ521 | BT 4.1 (Classic and BLE); Dual Radio (BT 4.1 + 802.11AC) | |
| ZQ610 Plus / ZQ620 Plus / ZQ630 Plus | BT 4.2 (Classic and BLE); Dual Radio (BT 4.2 + 802.11AC) veya (BT 5.3 + 802.11AX) | ZQ600 Plus serisi |
| ZQ220 Plus | BT 5.0 Low Energy Dual Mode | Secili bolgeler |

Kaynak (tam tablo): Zebra Bluetooth User Guide, P1068791-06EN, yayin tarihi 15 April 2025 (https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/bluetooth-ug-en.pdf).

Onemli notlar:
- Apple iOS destegi yalnizca **BT Classic** secenegi ile saglanir; **Bluetooth LE-only** yazicilar yalnizca BLE destekleyen el cihazlariyla haberlesebilir (kaynak: ayni PDF).
- Zebra mobil yazicilar cogunlukla `Class 2` radyodur (~10 m / 32 ft menzil). ZQ630 Plus'ta menzil `bluetooth.power_class` SGD ile `Class 1`'e cikarilarak artirilabilir (kaynak: ZQ610/ZQ620/ZQ630 Plus User Guide, P1134139-02EN).
- Her yazici benzersiz bir **BDADDR** (Bluetooth Device Address) ile tanimlanir; ilk 3 byte satici, son 3 byte cihaz kodudur (ornek: `00:22:58:3C:B8:CB`) ve yazicinin arkasinda barkod olarak basilidir (kaynak: ZQ600 Plus UG).

---

### 2. Pil Yonetimi (power.* SGD)

ZQ600 (Plus) serisi, `Power Precision+ (PP+)` islevine sahip akilli (intelligent) Li-Ion pil kullanir. ZQ610/ZQ620 Plus 2 hucreli, ZQ630 Plus 4 hucreli pil paketi kullanir. Pil; toplam cycle sayisi, saglik durumu ve tam sarj suresi gibi metrikleri gercek zamanli tutar (kaynak: ZQ610/ZQ620/ZQ630 Plus User Guide, P1134139-02EN).

Yazicinin `Battery` menusunde aciga cikan `power.*` SGD komutlari (birebir isimler ve islevleri):

| SGD Degiskeni | Islev |
|---|---|
| `power.health` | Pilin genel saglik durumu (orn. `Good`, `Past Useful Life`) |
| `power.percent_health` | Pil sagligi yuzdesi |
| `power.cycle_count` | Pilin mevcut sarj cycle sayisi |
| `power.serial_number_string` | Pil paketinin seri numarasi |
| `power.voltage` | Pil paketinin anlik voltaji |
| `power.remaining_capacity` | Kalan pil kapasitesi (mAH) |
| `power.relative_state_of_charge` | Tahmini (predicted) kapasite |
| `power.low_battery_warning` | Dusuk pil uyari esigi |
| `power.chrgr_status` | Sarj cihazi (charger) mevcudiyeti |
| `power.dtr_power_off` | DTR kontrolu (DTR ile guc kapatma) |
| `power.inactivity_timeout_alt` | Pil (inaktivite) zaman asimi (saniye) |

Uyku (Sleep) ve enerji tasarrufu komutlari:

| SGD Degiskeni | Deger / Varsayilan | Islev |
|---|---|---|
| `power.sleep.enable` | `On` (default) / `Off` | Sleep mode acma/kapama |
| `power.sleep.timeout` | saniye | Sleep'e girme suresi |

ZQ600 Plus serisi varsayilan olarak 20 dakika inaktivite sonrasi Sleep mode'a girer; `Wake on Bluetooth` ve `Wake on WiFi` ozellikleri sayesinde Bluetooth veri alisverisi veya WiFi uzerinden gelen mesajla uyanir. Ethernet cradle'a takiliyken Sleep'e girmez (kaynak: ZQ600 Plus UG). Zebra dokumantasyonu, tum `power.*` komutlarinin ZPL kilavuzunda olmayabilecegini, gelistiricinin `allcv` raporu ile bunlara erisebilecegini belirtir (kaynak: https://developer.zebra.com/community/home/blog/2018/02/21/smart-battery-management-of-your-link-os-printers).

Pil saglik esikleri (ZQ600 Plus, charge cycle bazli):

| Charge Cycle Sayisi | Health | Ac-Kapa Mesaji |
|---|---|---|
| < 300 | Good | Yok |
| 300–599 | Replace | `Battery Diminished, Consider Replacing` |
| 550–599 | Replace | `Warning-Battery Is Past Useful Life` |
| >= 600 | Poor | `Replace Battery, Shutting Down` (30 sn sonra kapanir) |

---

### 3. Bluetooth Classic (SPP) vs Bluetooth Low Energy (BLE)

Zebra yazicilarinda **Bluetooth Classic**, veri aktarimi icin **SPP (Serial Port Profile)** kullanir; tum baski islerine yazicinin **ZPS (Zebra Parser Service)** uzerinden hizmet verilir; bu, temelde RS-232 seri iletisimin Bluetooth uzerinden emulasyonudur. **BLE** ise "Profiles" yerine "Services" kavramini kullanir; SPP karsiligi olmadigindan Zebra ozel bir servis (`Zebra Bluetooth LE Parser Service`) gelistirmistir (kaynaklar: Bluetooth User Guide P1068791-06EN; BLE AppNote 2456934.977326).

| Ozellik | Bluetooth Classic (BT) | Bluetooth Low Energy (LE) |
|---|---|---|
| Range | 100 m (328 ft) | 25 m (82 ft) |
| Throughput | 2 Mbps | 100 kbps (benchmark izolasyon odasinda ~80 bytes/sec) |
| Kanal sayisi | 81 | 37 |
| Baglanti kurma suresi | — | ~0.01 saniye (cok hizli) |
| Profil/Servis | SPP (Serial Port Profile) -> ZPS | Zebra Bluetooth LE Parser Service (GATT) |
| Onerilen kullanim | Baski isleri, buyuk/hizli veri | Kesif ve hafif konfigurasyon; status/data icin onerilmez |

Kaynak: Bluetooth User Guide (Range/Throughput tablosu) ve BLE AppNote. Zebra, BLE'nin yavas oldugunu vurgular: `allcv` ile "personality data" cekmek 6 dakikadan fazla surebilir, bir firmware indirmesi BLE uzerinden ortama bagli olarak 72 saate kadar cikabilir; veri aktarim suresi onemliyse **Bluetooth Classic onerilir** (kaynak: BLE AppNote). Ayrica: "It is recommended that only configuration functions should be performed over a Bluetooth LE connection" (kaynak: Bluetooth User Guide).

---

### 4. Eslestirme (Pairing), Guvenlik ve bluetooth.* SGD Degiskenleri

#### Temel bluetooth.* SGD degiskenleri

| SGD Degiskeni | Range / Deger | Default | Islev |
|---|---|---|---|
| `bluetooth.enable` | `on` / `off` | `on` | Bluetooth radyoyu (hem Classic hem LE) acar/kapatir |
| `bluetooth.connected` | `no` / `yes` | (anlik durum) | Aktif Classic veya LE baglantisi var mi |
| `bluetooth.discoverable` | `on` / `off` | `off` (Link-OS v6'dan itibaren) | Yazicinin kesfedilebilir olmasi |
| `bluetooth.friendly_name` | max 17 karakter string | Yazici seri numarasi | Kesif sirasinda gorunen ad |
| `bluetooth.address` | radyonun MAC adresi (BDADDR, `:` ile) | — | Yazicinin Bluetooth adresi |
| `bluetooth.short_address` | MAC adresi (`:` olmadan) | — | BDADDR (ayrac yok) |
| `bluetooth.radio_version` | — | — | BT operasyonel spesifikasyon seviyesi |
| `bluetooth.power_class` | Class 1 / Class 2 | Class 2 (ZQ630 Plus) | Radyo guc sinifi / menzil |
| `bluetooth.bonding` | `on` / `off` | `on` | Eslestirme bilgisini cache'ler; power cycle sonrasi tekrar pairing gerekmez |
| `bluetooth.minimum_security_mode` | `1`–`4` | (asagi bkz.) | En dusuk guvenlik seviyesi |
| `bluetooth.authentication` | `setpin` vb. | — | PIN dogrulamasi; `setpin` iken PIN gerekir |
| `bluetooth.bluetooth_pin` | numerik/alfanumerik PIN | — | `bluetooth.authentication="setpin"` iken kullanilir |
| `bluetooth.non_display_numeric_comparison` | `print` / `noprint` / `off` | `print` | Ekransiz yazicilarda 6 haneli pairing kodu davranisi |
| `bluetooth.le.controller_mode` | `both` / `classic` / `le` | `both` | Etkin Bluetooth modlari |
| `bluetooth.le.minimum_security` | `none`, `unauth_key_signing`, `auth_key_signing`, `unauth_key_encrypt`, `auth_key_encrypt` | `none` | En dusuk LE guvenlik seviyesi |

Kaynaklar: BLE AppNote (enable, connected, friendly_name, address, short_address, le.controller_mode, le.minimum_security); Bluetooth User Guide (discoverable, non_display_numeric_comparison); ZQ600 Plus UG (minimum_security_mode, bonding, power_class); docs.zebra.com SGD sayfalari (https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-bluetooth-enable.html , https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/bluetooth-le-controller_mode.html , https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-bluetooth-minimum-security-mode.html).

#### Minimum Security Mode

`bluetooth.minimum_security_mode`, yazicinin baglanti kuracagi en dusuk guvenlik seviyesini belirler; controller cihaz talep ederse yazici her zaman daha yuksek bir seviyede baglanir (kaynak: ZQ600 Plus UG; Bluetooth User Guide, Table 3).

| Mode | BT 2.0 veya oncesi central | BT 2.1+ central | Bluetooth LE central |
|---|---|---|---|
| Mode 1 (default) | Unencrypted, NO PIN, MITM yok | Secure Simple Pairing (SSP) kullanilir | Encryption/MITM gerekmez |
| Mode 2 | Profile-level, PIN gerekli, MITM yok | SSP | Encryption var, MITM yok |
| Mode 3 (ekranli yazicilarda default) | Link-level, PIN gerekli, MITM gerekli | SSP | Encryption gerekli (Just Works'e izin var) |
| Mode 4 | BT 2.0 central'a baglanmaz | SSP | Encryption + MITM gerekli (Just Works YASAK) |

`bluetooth.minimum_security_mode=2` ornegi: yazici `bluetooth.authentication="setpin"` moduna gecer (baglanan cihaz yazicinin `bluetooth.bluetooth_pin` degerini saglamalidir) ve `bluetooth.encryption="on"` olur (kaynak: docs.zebra.com bluetooth_pin sayfasi ozeti).

#### Eslestirme (Pairing) yontemleri

BT 2.1 ve sonrasi cihazlarda **Secure Simple Pairing (SSP)** zorunludur; statik PIN kullanmaz ve tum verinin sifrelenmesini gerektirir. SSP iki iliskilendirme modeli sunar (kaynak: Bluetooth User Guide):
- **Numeric Comparison**: Hem central hem yazici 6 haneli sayiyi gosterir; ikisinde de onaylanir (MITM korumali).
- **Just Works**: Onay gerektirmez; **MITM korumasi saglamaz**.

BLE ucuncu bir mod ekler: **Passkey** (6 haneli sayi central cihaza elle girilir). Ekransiz yazicilar icin davranis `bluetooth.non_display_numeric_comparison` ile kontrol edilir:

| Deger | Davranis |
|---|---|
| `print` (default) | Yazici 6 haneli kodu basar (1-2 inch medya kullanir), central cihazda onaylanir |
| `noprint` | Kod basilmaz; central cihazda gorunur ve onaylanir (MITM tespiti mumkun degil) |
| `off` | Numeric Comparison devre disi; Security Mode 3 ve 4 pairing basarisiz olur; yalnizca Just Works desteklenir |

Guvenlik onerisi: discoverable mode yalnizca eslestirme sirasinda acik tutulmali, pairing sonrasi kapatilmalidir. Link-OS v6 ile **limited pairing mode** eklenmistir: `FEED` dusmesine 5 saniye basili tutmak, kesif ve eslestirmeyi 2 dakika icin acar (kaynak: Bluetooth User Guide).

---

### 5. Bluetooth Uzerinden ZPL/SGD Gonderme

**Bluetooth Classic (SPP) uzerinden:** Seri kablodan gonderilebilen tum veri Bluetooth uzerinden gonderilebilir. Baglanti bir seri port gibi acilir ve ZPL/SGD dogrudan yazilir. SGD komut sozdizimi ornekleri (birebir):

```
! U1 getvar "bluetooth.address"
! U1 setvar "bluetooth.friendly_name" "WAREHOUSE01"
! U1 setvar "media.darkness" "20"
! U1 getvar "power.health"
```

SGD dosya komutlarini Bluetooth baglantisi uzerinden gondermek icin resmi prosedur: https://support.zebra.com/article/Send-Set-Get-Do-SGD-File-Command-via-Bluetooth-Connection

**Bluetooth LE (GATT) uzerinden:** ZQ500 serisi `Peripheral` GAP rolunu destekler. Iletisim `Zebra Bluetooth LE Parser Service` uzerinden yapilir (kaynak: BLE AppNote):

| Rol | UUID | Aciklama |
|---|---|---|
| Service | `38eb4a80-c570-11e3-9507-0002a5d5c51b` | Zebra BLE Parser Service |
| Characteristic (From Printer Data) | `38eb4a81-c570-11e3-9507-0002a5d5c51b` | Yazicidan gelen veri |
| Characteristic (To Printer Data) | `38eb4a82-c570-11e3-9507-0002a5d5c51b` | Yaziciya gonderilen veri |

Standart GATT servisleri: `GAP` (UUID `0x1800`, Device Name char `0x2A00` = `device.friendly_name`), `Device Information Service (DIS)` (UUID `0x180A`; Model Name `0x2A24`, Serial Number `0x2A25`, Firmware Revision `0x2A26` vb.).

- **Yaziciya veri gonderme:** `To Printer Data` characteristic'ine ATT yazma islemleri (`Write Value Without Response`, `Write Value With Response`, `Write Value with Authentication (Signed)`, `Write Long`). Yuksek guvenilirlik icin "With Response"/"With Authentication" tercih edilir. Tek yazimda gonderilebilecek miktar = min(uzak baglantinin ATT MTU'su, 512 bytes).
- **Yazicidan veri alma:** Uzak cihaz ATT **Indication** islemini desteklemelidir. `From Printer Data` characteristic'inin **Client Characteristic Config (CCC)** degerine `GCCC_INDICATION` (16-bit, host order `0x0002`) yazilarak indication etkinlestirilir (arac icinde `0200` olarak yazilir). Varsayilan olarak, parser baglantisi LE uzerindeyse yazicidan gelen ters (reverse) veri tamponlanmaz.

Kaynak: https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/application-notes/AppNote-BlueToothLE-v4.pdf

---

### 6. Android El Terminali -> Bluetooth -> Yazici (Link-OS SDK / MDM Senaryosu)

Zebra `Link-OS Multiplatform SDK` (Android), kesif -> baglanma -> komut gonderme akisini saglayan siniflar sunar. Tipik bir MDM/el terminali uygulama akisi:

**a) Kesif (Discovery):** `BluetoothDiscoverer.findPrinters()` metodu, kesfedilebilir (discoverable) Bluetooth yazicilarini bulur; bir `DiscoveryHandler` ile sonuclar islenir. Bu metot uygulama ana thread'inden cagrilmamalidir. Android 10 ve uzerini hedefleyen uygulamalarin bu siniflari kullanabilmesi icin `ACCESS_FINE_LOCATION` izni gereklidir (kaynak: https://techdocs.zebra.com/link-os/2-12/android/content/com/zebra/sdk/printer/discovery/bluetoothdiscoverer , https://developer.zebra.com/blog/link-os-sdk-android-permissions-and-bluetooth-api).

**b) Baglanma ve komut gonderme:** `BluetoothConnection` MAC adresi ile olusturulur, acilir ve `write(byte[])` ile ZPL/SGD yazilir (kaynak: https://techdocs.zebra.com/link-os/2-14/android/content/com/zebra/sdk/comm/bluetoothconnection).

Kurucu ve metot imzalari (birebir):
```java
public BluetoothConnection(String macAddress)
public BluetoothConnection(String macAddress, int maxTimeoutForRead, int timeToWaitForMoreData)
public void open() throws ConnectionException
public void close() throws ConnectionException
public void write(byte[] data)   // ConnectionA'dan miras
public byte[] read()             // ConnectionA'dan miras
```

Resmi ornek (ZPL gonderimi):
```java
Connection thePrinterConn = new BluetoothConnection(theBtMacAddress);
Looper.prepare();
thePrinterConn.open();
String zplData = "^XA^FO20,20^A0N,25,25^FDThis is a ZPL test.^FS^XZ";
thePrinterConn.write(zplData.getBytes());
Thread.sleep(500);
thePrinterConn.close();
Looper.myLooper().quit();
```

Onemli gereksinim (resmi ifade): "In order to connect to a device with Bluetooth, the device must be discoverable, authentication must be enabled, and the authentication pin must be set (1-16 alphanumeric characters)." MAC adresi ayracli veya ayracsiz kabul edilir (orn. `00:11:BB:DD:55:FF` veya `0011BBDD55FF`). Ayni akista `write()` ile SGD (orn. `! U1 setvar ...`) de gonderilebilir; yazicidan yanit `read()` ile alinir.

MDM baglaminda: Uygulamaya Bluetooth ve konum izinleri MDM ile onceden verilebilir, hedef yazici MAC adresi merkezi olarak dagitilarak kesif adimi atlanabilir ve dogrudan `BluetoothConnection(macAddress)` ile baglanti kurulabilir.

---

### 7. Protected Mode / EU RED'in Bluetooth Kurulumuna Etkisi

**1 Agustos 2025** tarihinden itibaren EMEA (European, Middle Eastern, African) bolgesinde satilan Zebra yazicilar, EU Radio Equipment Directive (EU RED) siber guvenlik standartlarina uyacak sekilde guncellenmistir (kaynak: https://docs.zebra.com/us/en/printers/software/znc-android/t-znc-security-settings-wizard-with-eu-red-security-enhancements.html ; ZQ600 Plus UG).

Bu tarihten sonra EMEA'da alinan bir yazicida, kablolu veya kablosuz kuruluma gecmeden **once** sunlar yapilmalidir (kaynak: ZQ600 Plus UG, "Modifying or Viewing Secured Features"):
- **Protected Mode (admin) parolasi** ayarlanmali ve Protected Mode yapilandirilmali,
- Kontrol paneli parametrelerini gormek icin **front panel password/PIN** ayarlanmalidir.

Detaylar:
- Protected Mode parolasi **en az 14 karakter** olmali; alfanumerik veya ozel karakter icerebilir (kaynak: https://docs.zebra.com/us/en/printers/software/znc-android/t-znc-security-settings-wizard-with-eu-red-security-enhancements/t-znc-security-setup-wizard.html).
- Unutulan Protected Mode parolasinin kurtarma secenegi yoktur; yazicinin resmen decommission edilmesi gerekir (kaynak: ayni EU RED wizard sayfasi).
- **Protected Mode aktifken**, `bluetooth.discoverable` ve `bluetooth.minimum_security_mode` gibi ayarlar **on panelden degistirilemez** (kaynak: ZQ600 Plus UG, Bluetooth Menu notlari). iOS tarafinda Protected Mode'da ayarlar yalnizca goruntulenebilir, degistirilemez (kaynak: https://docs.zebra.com/us/en/printers/software/znc-for-ios/c-xpsu-discovery-and-connectivity/c-xpsu-protected-mode.html).
- Kurulum araci **Zebra Nucleus Connector** (eski adiyla Printer Setup Utility) olup Android, iPhone/iPad ve **Windows** surumlerinde sunulur; Windows surumu yazici surucularini da icerir (kaynak: https://www.zebra.com/us/en/support-downloads/software/printer-software/zebra-nucleus-connector.html). Ilgili guvenlik kurulumu icin Zebra `Security Control Wizard` -> https://asr.zpc.zebra.com/index.html ve zebra.com/asr yonlendirilir.

**Bluetooth Classic olmayan (BLE-only) modeller ve Windows kurulumu:** EU RED guvenlik kurulumu, ilk asamada yazici ile mobil cihaz arasinda **fiziksel USB kablo baglantisi** gerektirir; sonraki baglantilar Print Touch (onerilen) veya Bluetooth ile yapilabilir (kaynak: Security Setup Wizard sayfasi ozeti; support.zebra.com/article/000033879 ozetleri). Android/iOS Security Setup Wizard'in Bluetooth uzerinden yurutulmesi **Bluetooth Classic** modulunun varligina baglidir; yazicida Bluetooth Classic yoksa (yalnizca BLE, veya iOS ile BLE-only kombinasyonu) kurulum, **Windows** uzerinden USB baglantisi ile Nucleus Connector/Printer Setup Utility kullanilarak yapilmalidir. Yazicinin Bluetooth Classic modulu olup olmadigi, parca numarasinin desteklenen yazicilarla karsilastirilmasiyla dogrulanir. (Not: Bu maddedeki "BLE-only -> Windows" yonlendirmesinin birebir resmi metnini SPA sayfalarindan tam olarak cekemedim; gaps'e bakiniz.)

---

### 8. Ne Zaman Bluetooth, Ne Zaman WiFi?

| Kriter | Bluetooth Classic (SPP) | Bluetooth LE | WiFi (802.11) |
|---|---|---|---|
| Kullanim | Bire-bir baski isleri, orta/buyuk veri | Kesif + hafif konfigurasyon | Agdan/merkezi baski, filo yonetimi |
| Altyapi | Access point gerekmez (point-to-point / piconet) | Access point gerekmez | Access point / ag altyapisi gerekir |
| Hiz | 2 Mbps | ~100 kbps (benchmark ~80 B/s) | En yuksek; genis veri/firmware icin uygun |
| Menzil | ~100 m (Class 1) / ~10 m (Class 2) | ~25 m | AP'ler ile genis kapsama |
| Guc tuketimi | Orta | Cok dusuk | Yuksek |
| Tipik senaryo | El terminali -> tek mobil yazici | Config, esleme oncesi kesif, iOS/Android kurulum | Sabit/depo yazicilari, coklu istemci, uzaktan yonetim |

Karar rehberi (resmi ifadelere dayali):
- **Bluetooth Classic:** El terminali ile tek yaziciyi eslestirip baski gondermek icin ideal; altyapi gerekmez, throughput yuksektir.
- **Bluetooth LE:** Dusuk guc ve hizli kesif icin; ancak "yalnizca konfigurasyon fonksiyonlari BLE uzerinden yapilmali" (kaynak: Bluetooth User Guide). Firmware indirme BLE'de 72 saate kadar surebileceginden bu tur agir islerde Classic veya WiFi tercih edilir (kaynak: BLE AppNote).
- **WiFi:** Coklu istemci, ag uzerinden baski (Zebra yazicilarinda ham/raw TCP baski portu **9100**'dur) ve uzaktan filo yonetimi gerektiginde. Ethernet cradle takiliyken yazici Sleep'e girmez, bu da sabit istasyon senaryolari icin uygundur.
- **Dual Radio** modellerde (orn. ZQ600/ZQ600 Plus) 802.11ac/ax ve Bluetooth ayni anda calisabilir; kesif/esleme BT ile, yuksek hacimli veri WiFi ile yapilabilir.


---

## Kaynaklar

- [Zebra Bluetooth User Guide (P1068791-06EN, 15 April 2025)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/bluetooth-ug-en.pdf)
- [Link-OS Environment Bluetooth Low Energy AppNote (2456934.977326)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/application-notes/AppNote-BlueToothLE-v4.pdf)
- [ZQ610 Plus/ZQ620 Plus/ZQ630 Plus Mobile Printer User Guide (P1134139-02EN)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/product/zq610plus-zq620plus-zq630plus-ug-en.pdf)
- [SGD: bluetooth.enable](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-bluetooth-enable.html)
- [SGD: bluetooth.le.controller_mode](https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/bluetooth-le-controller_mode.html)
- [SGD: bluetooth.minimum_security_mode](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-bluetooth-minimum-security-mode.html)
- [SGD: bluetooth.bluetooth_pin](https://docs.zebra.com/us/en/printers/software/zpl-pg/sgd-wireless-commands/bluetooth-bluetooth_pin.html)
- [Link-OS SDK for Android - BluetoothConnection (v2.14)](https://techdocs.zebra.com/link-os/2-14/android/content/com/zebra/sdk/comm/bluetoothconnection)
- [Link-OS SDK for Android - BluetoothDiscoverer (v2.12)](https://techdocs.zebra.com/link-os/2-12/android/content/com/zebra/sdk/printer/discovery/bluetoothdiscoverer)
- [Link-OS SDK for Android - Permissions and Bluetooth API](https://developer.zebra.com/blog/link-os-sdk-android-permissions-and-bluetooth-api)
- [Security Settings Wizard with EU RED Security Enhancements](https://docs.zebra.com/us/en/printers/software/znc-android/t-znc-security-settings-wizard-with-eu-red-security-enhancements.html)
- [Security Setup Wizard (EU RED)](https://docs.zebra.com/us/en/printers/software/znc-android/t-znc-security-settings-wizard-with-eu-red-security-enhancements/t-znc-security-setup-wizard.html)
- [Protected Mode (Nucleus Connector for iOS)](https://docs.zebra.com/us/en/printers/software/znc-for-ios/c-xpsu-discovery-and-connectivity/c-xpsu-protected-mode.html)
- [Set up EU RED Compliant Zebra Printers in the EMEA Region (KB 000033879)](https://support.zebra.com/article/000033879)
- [Zebra Security Control Wizard (ASR)](https://asr.zpc.zebra.com/index.html)
- [Send Set-Get-Do (SGD) File Command via Bluetooth Connection](https://support.zebra.com/article/Send-Set-Get-Do-SGD-File-Command-via-Bluetooth-Connection)
- [Zebra Nucleus Connector - Printer Software](https://www.zebra.com/us/en/support-downloads/software/printer-software/zebra-nucleus-connector.html)
- [Smart Battery Management of Your Link-OS Printers (Developer Portal)](https://developer.zebra.com/community/home/blog/2018/02/21/smart-battery-management-of-your-link-os-printers)


> **Güven düzeyi:** Orta · **Kaynak sayısı:** 18
>
> **Doğrulanamayan / eksik noktalar:**
>  - EU RED 'Bluetooth Classic olmayan / BLE-only modeller icin kurulumun Windows uzerinden yapilmasi' notunun birebir resmi metni tam olarak dogrulanamadi: docs.zebra.com ve support.zebra.com/article/000033879 sayfalari JavaScript (SPA) ile render edildiginden WebFetch yalnizca navigasyonu/kismi metni cekebildi. USB baglantisinin ilk kurulumda gerektigi ve Nucleus Connector'un Windows surumunun bulundugu dogrulandi; ancak 'BLE yoksa -> Windows' kosulunun resmi cumlesi ekran goruntusu/PDF ile teyide muhtacdir.
>  - bluetooth.authentication SGD'sinin tam deger listesi (setpin disindaki degerler: 'off', 'external', vb.) ve varsayilani, docs.zebra.com SGD sayfasindan birebir cekilemedi (SPA). Yalnizca 'setpin' davranisi ve minimum_security_mode=2 etkisi arama ozetlerinden dogrulandi.
>  - power.* komutlarinin her birinin kesin range/deger ve varsayilanlari (orn. power.low_battery_warning esik degeri, power.dtr_power_off degerleri) ZQ600 Plus menusunde isim/islev olarak listelendi ancak tam parametre araligi ZPL Programming Guide'in ilgili sayfalarindan birebir teyide muhtacdir; Zebra bu komutlarin bir kismini ZPL kilavuzuna eklemeyip 'allcv' raporu ile eristigini belirtir.
>  - power.sleep.cradle ve power.sleep.unassociated gibi ek uyku komutlari arama sonucu ozetlerinde gecti ancak resmi bir sayfadan birebir okunamadi; metne dahil edilmedi.
>  - Raw TCP baski portu 9100 Zebra icin standart/dogru olmakla birlikte, bu oturumda 9100 degerini birebir gosteren resmi bir sayfa WebFetch ile teyit edilmedi (genel Zebra standardi olarak verildi).
>  - QLn serisinin (QLn220/QLn320/QLn420) tam BT surum matrisi Bluetooth User Guide tablosunda kismen yer aldi (QLn420 goruldu); QLn220/QLn320 satirlari bu PDF surumunde ayrica listelenmemis olabilir.
