[← Dökümantasyon indeksi](index.md)

## Iletisim Kanallari ve Portlar

Zebra Link-OS yazicilari, ag uzerinden birden fazla es zamanli kanal uzerinden yonetilir ve baski alir: ham (raw) TCP baski, JSON tabanli konfigurasyon/durum kanali, standart yazdirma protokolleri (LPD, IPP), web yonetimi (HTTP/HTTPS), SNMP ve yazicidan disari (outbound) baglanan Weblink/Web Sockets kanali. Bu bolum, her kanalin port numarasini, protokolunu, islevini, kontrol eden SGD komutunu ve varsayilan acik/kapali durumunu resmi Zebra kaynaklarina dayanarak belgeler. Onemli bir ayrim: klasik (legacy) varsayilan durum ile Link-OS 7.4.2 ile gelen ve AB'de satilan yazicilarda fabrika cikisi etkin olan **Advanced Security Mode (ASM) / EU RED** varsayilanlari birbirinden farklidir (kaynak: PrintSecure Printer Administration Guide P1099957-12EN, https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf).

### Genel iletisim modeli

- **Ham TCP baski (print channel):** `ip.port` ile tanimlanan port (varsayilan **9100**) dogrudan yazicinin dahili komut dili ayristiricisina (printer command language parser / ZPL print engine) baglanir. Bu porta gonderilen her sey (ZPL, EPL, CPCL ve `! U1 ...` bicimindeki Set-Get-Do / SGD komutlari) yazici tarafindan islenir (kaynak: PrintSecure P1099957-12EN, "TCP RAW PORT").
- **Durum/konfigurasyon kanali (status channel):** `ip.port_json_config` ile tanimlanan port (varsayilan **9200**) yalnizca JSON bicimindeki SGD komutlarini kabul eder; etiket bicimlendirme desteklemez, sadece konfigurasyon okuma/yazma ve durum sorgusu icindir. Baski (9100) ile durum sorgusunu (9200) ayri portlara ayirmak, iki kanalin birbirini kilitlemesini (inter-locking) onler ve es zamanli calismasini saglar; Zebra buna Multichannel TCP connection der (kaynak: Zebra Developer Portal, "Concurrent TCP and Weblink connections to printer", https://developer.zebra.com/content/concurrent-tcp-and-weblink-connections-printer).
- **Weblink / Web Sockets (outbound):** Yazicidan sunucuya dogru **giden (outbound)** bir baglantidir; yazicida dinleyen bir port acmaz. Bu ozellik guvenlik duvari/NAT arkasindaki yazicilarin, inbound port yonlendirmesi olmadan yonetim sunucusuna ulasabilmesini saglar.

### Port tablosu

| Port | Protokol | Servis / Islev | Kontrol SGD komutu | Varsayilan durum |
|------|----------|----------------|--------------------|------------------|
| **9100** | TCP | Ham (raw) baski / JetDirect. ZPL, EPL, CPCL ve SGD komutlarini dogrudan komut ayristiricisina iletir. Birincil ag baski portu. | `ip.port` (ana anahtar: `ip.tcp.enable`) | Acik (klasik varsayilan). Not: PrintSecure'a gore Link-OS 7.4.2'de `ip.tcp.enable` varsayilan **off** |
| **6101** | TCP | Alternatif ham baski portu (`ip.port_alternate`). Mobil yazicilarda birincil baski portu; masaustu/tabanli modellerde CPCL/legacy uygulamalar icin ikincil raw port, birden fazla baglantiya izin verir. | `ip.port_alternate` | Acik (legacy/CPCL); `0` yazilirsa kapanir |
| **9200** | TCP | JSON raw / durum-konfigurasyon kanali. Sadece JSON bicimli SGD ile konfigurasyon ve durum; PPME ve SDK'lar kullanir. | `ip.port_json_config` | Acik (klasik varsayilan) |
| **9300** | TCP | Tek baglantili (single connection) ham port; ip.port ile ayni islev ama ayni anda yalnizca tek TCP baglantiya izin verir (PrintSecure'daki ornek deger 9300). | `ip.port_single_conn` | Kapali/ tanimsiz (kullanilacaksa deger atanir; `0` = kapali) |
| **9143** | TCP | TLS ile sifreli ham baski portu (encrypted print channel). ip.port'un TLS karsiligi. | `ip.tls.port` (ana anahtar: `ip.tls.enable`) | `ip.tls.enable` etkinse acik. ASM'de `ip.tls.enable` = on |
| **9243** | TCP | TLS ile sifreli JSON konfigurasyon portu (ip.port_json_config'in TLS karsiligi). | `ip.tls.port_json_config` | `ip.tls.enable` etkinse acik |
| **515** | TCP | LPR/LPD baski (Unix/Linux/macOS ortamlari). | `ip.lpd.enable` | Acik (klasik); ASM'de **off** |
| **21** | TCP | FTP: dosya sistemine dosya birakma veya FTP ile baski. FTP Mirror bu servisi kullanir. | `ip.ftp.enable` | Acik (klasik); ASM'de **off** |
| **631** | TCP | IPP / IPPS (Internet Printing Protocol). Mod `ipp`, `ipps` veya `ipp/ipps` olabilir. (Link-OS 7.4 ile eklendi.) | `ip.ipp.enable`, `ip.ipp.mode` | Acik; ASM'de servis **on** ama mod `ipps` (sadece sifreli) |
| **80** | TCP | HTTP: yazicinin dahili web sayfalari (yonetim UI). ASM'de "POST to URL" yetenegi devre disi. | `ip.http.enable` | Acik (klasik); ASM'de **off** |
| **443** | TCP | HTTPS: dahili web sayfalarina sifreli erisim. Ayrica Weblink/Web Sockets outbound baglantilarinin ve PPME sertifika/lisans trafiginin kullandigi standart TLS portu. | `ip.https.enable` | Web admin: acik (klasik), ASM'de **off**. Outbound Weblink 443/8443 uzerinden calisir |
| **161** | UDP | SNMP: yazici konfigurasyonu, temel printer MIB ve Zebra ozel (private) MIB. | `ip.snmp.enable` | Acik (klasik); ASM'de **off** |
| **162** | UDP | SNMP trap mesajlari (yazicidan yonetim istasyonuna, outbound). SNMP servisi trap gonderimini destekler. | `ip.snmp.enable` (trap gonderimi SNMP ayarlarina bagli) | Trap hedefi yapilandirilinca aktif; standart IANA trap portu |
| **25** | TCP | SMTP: e-posta govdesinde gelen baski islerini alma (ZPL/EPL/CPCL). | `ip.smtp.enable` | Kapali/yapilandirmaya bagli; ASM'de **off** |
| **110** | TCP | POP3 posta servisi (baski islerini posta kutusundan cekme). | `ip.pop3.enable` | Kapali; ASM'de **off** (port 110 standart POP3, Zebra dokumaninda numara birebir teyit edilemedi) |
| **4201** | UDP | Zebra kesif (discovery) protokolu. Yardimci programlar/SDK yazicilari bulmak icin unicast, broadcast veya multicast UDP kesif paketi gonderir. | `ip.discovery.enable` | Acik (ASM'de dahi **on** — kurulum icin gerekli) |
| **8443** | TCP | Weblink/Web Sockets ile PPME (Printer Profile Manager Enterprise) sunucusuna **giden (outbound)** yonetim baglantisi. Yazici bu porta HTTPS ile disariya baglanir. | Weblink konfig: `weblink.ip.conn1.location` vb. | Weblink yapilandirilinca aktif (outbound) |
| **23** | TCP | Telnet. Guncel Link-OS yazicilarinda ayri bir Telnet servisi olarak dogrulanamadi (bkz. gaps). "Raw telnet" ifadesi, bir telnet istemcisiyle raw porta (9100/6101) baglanmayi kasteder. Eski harici ZebraNet print server'larda konfigurasyon icin Telnet:23 bulunurdu. | (Link-OS'ta ayri SGD teyit edilemedi) | Belirsiz / modele bagli |

### Ham TCP baski (9100) nasil calisir

Yazici, `ip.port` (varsayilan **9100**) uzerinde bir TCP soketi dinler. Istemci bu porta bir TCP baglantisi acar ve ham veri akisi gonderir; yazici gonderdiginiz baytlari dogrudan komut dili ayristiricisina (ZPL/EPL/CPCL) verir. Ornegin `~HI` veya `~HS` gibi ZPL komutlari veya `! U1 getvar "..."` bicimindeki SGD komutlari ayni 9100 porttan gonderilebilir; SGD komutlari ayni baski akisi icinde islenir. Hosting/durum sorgulari icin ayrilmis JSON kanali ise 9200'dur (kaynak: PrintSecure P1099957-12EN; Developer Portal "Concurrent TCP and Weblink connections").

- **6101 vs 9100:** `ip.port_alternate` (varsayilan **6101**) ikinci bir raw porttur ve birden fazla es zamanli baglantiya "ilk gelen-ilk hizmet" mantigiyla izin verir; ozellikle CPCL tabanli ve mobil yazicilarda kullanilir. Yalnizca ZPL kullaniliyorsa bu port `0` yazilarak kapatilabilir.
- **Portu kapatma:** Herhangi bir raw port SGD'sine `0` degeri atamak o portu kapatir (or. `! U1 setvar "ip.port" "0"`). Ayni port numarasi bu gruptaki baska bir SGD ile ayni olamaz (`ip.port`, `ip.port_alternate`, `ip.port_json_config`, `ip.port_single_conn`).

### SGD / ZPL / JSON hangi porttan gider

| Icerik turu | Ornek | Gonderilecek port |
|-------------|-------|-------------------|
| ZPL / EPL / CPCL etiket verisi | `^XA...^XZ`, `~HS` | 9100 (veya 6101), TLS icin 9143 |
| Baski akisi icinde SGD | `! U1 setvar "media.darkness" "20"` | 9100 (veya 6101) |
| JSON bicimli konfigurasyon/durum | `{}` sarmalli SGD sorgulari | 9200, TLS icin 9243 |
| LPR/LPD is akisi | LPD protokolu | 515 |
| IPP is akisi | IPP/IPPS | 631 |

### Weblink / giden (outbound) HTTPS mantigi

Weblink (Web Sockets), yazicinin **disari dogru** kurdugu, TLS ile sifreli, kalici bir baglantidir. Yazici acildiktan ve IP aldiktan sonra, yuklu sertifikalarla yapilandirilan sunucu adresine (`weblink.ip.conn1.location` / `conn2`) baglanmaya calisir. Bu model onemlidir cunku:

- Yazici istemci gibi davranir ve **HTTPS (443)** uzerinden yonetim sunucusuna baglanir; boylece guvenlik duvari/NAT arkasindaki yazicilar inbound port acmadan yonetilebilir. PPME icin yazici sunucuya varsayilan **8443** portundan baglanir (kaynak: Printer Profile Manager Enterprise Installation Guide, https://efficientbi.com/wp-content/uploads/Zebra-ZE500-printer-profile-manager-enterprise-inst-guide-en.pdf).
- Yazici hostname dogrulamasi (hostname verification) yapar ve sunucu sertifikasinin guvenilen CA (varsayilan sertifikalarda Zebra) tarafindan imzalanmis olmasi gerekir.
- Yeniden baglanma firtinasini onlemek icin rastgele deneme araligi ayarlanabilir: `weblink.ip.connX.retry_interval_random_max`, `weblink.ip.connX.retry_interval`.
- Benzer outbound modeller: **Asset Visibility Agent** (`weblink.zebra_connector.enable`) Zebra Asset Visibility Service'e; **MQTT** (`mqtt.enable`) bir MQTT broker'ina TLS uzerinden baglanir (port her baglantinin konfigurasyonunda belirtilir).

### Kesif (Network Discovery)

Kesif servisi (`ip.discovery.enable`), yardimci programlarin ve SDK'nin agdaki yazicilari bulmasini saglar. Zebra Link-OS yazicilari kesif icin **UDP 4201** kullanir; istemci unicast, directed broadcast, local broadcast veya multicast olarak bir kesif paketi gonderir (kaynak: PPME Installation Guide; Zebra Developer Portal / techdocs NetworkDiscoverer). Kesifi kapatmak kurulum/konfigurasyonu zorlastirir ama mevcut baglantilari etkilemez. Multicast kesif icin (ozellikle iOS 14.5+ istemcilerde) yerel agda multicast izinleri gereklidir.

### SNMP notu (OID)

SNMP servisi **UDP 161** uzerinde calisir; temel standart printer MIB'in yaninda Zebra'ya ozgu ayarlari iceren bir **private MIB** de desteklenir. Zebra'nin private enterprise OID koku genellikle `1.3.6.1.4.1.10642` (Zebra Technologies IANA PEN) olarak belgelenir. SNMP ile yapilan ayar degisiklikleri, dahili olarak ayni SGD degiskenlerine karsilik gelir (or. `ip.snmp.enable`).

### EU RED / Advanced Security Mode (Protected Mode) varsayilanlari

Link-OS 7.4.2 ile gelen **Advanced Security Mode (ASM)**, yaziciyi "secure by default" durumuna getirir ve Protected Mode'u etkinlestirir. **Avrupa Birligi'nde satilan yazicilar bu modda fabrika cikisi gelir** (EU RED gerekliligi); `device.advanced_security_mode` degeri `advanced` doner. Bu modda asagidaki servisler/portlar **varsayilan olarak kapatilir** (kaynak: PrintSecure P1099957-12EN, "Best Practices – Secure by Default"):

| SGD | ASM'deki yeni varsayilan | Etkilenen port/servis |
|-----|--------------------------|-----------------------|
| `device.allow_firmware_downloads` | `no` | Firmware indirme kapali |
| `ip.dhcp.auto_provision` | `off` | DHCP oto-provizyon |
| `ip.ftp.enable` | `off` | FTP (21) |
| `ip.http.enable` | `off` | HTTP (80) |
| `ip.https.enable` | `off` | HTTPS web admin (443) |
| `ip.ipp.mode` | `ipps` | Sadece IPPS (631) |
| `ip.lpd.enable` | `off` | LPD (515) |
| `ip.pop3.enable` | `off` | POP3 (110) |
| `ip.smtp.enable` | `off` | SMTP (25) |
| `ip.snmp.enable` | `off` | SNMP (161) |
| `ip.tcp.enable` | `off` | Ham TCP (9100/6101) |
| `ip.udp.enable` | `off` | UDP soketi (ip.port) |
| `usb.mirror.enable` | `off` | USB mirror ile konfig |
| `wlan.enable` | `off` | WLAN |
| `zbi.enable` | `off` | ZBI |
| `ip.http.admin_password` | `""` | Admin sifresi tanimlanmali |

ASM'de **yalnizca sunlar acik** kalir (kurulum/kullanim icin): `bluetooth.enable` (on), `internal_wired.enable` (on, Ethernet), `ip.discovery.enable` (on, kesif — UDP 4201), `ip.ipp.enable` (on, sifreli kanal), `ip.tls.enable` (on, sifreli kanal). Yani ASM'de baski ve yonetim icin varsayilan olarak yalnizca **sifreli kanallar** (IPPS ve TLS raw 9143 / TLS JSON 9243) ve kesif acik birakilir; sifresiz raw (9100), HTTP/HTTPS web admin, SNMP, FTP, LPD, SMTP kapatilir.

### Servisleri kapatma (hardening) komutlari

Her servis ilgili `enable` SGD'si ile acilip kapatilir. Ornek komutlar (kaynak: PrintSecure P1099957-12EN):

```
! U1 setvar "ip.snmp.enable" "off"
! U1 setvar "ip.ftp.enable" "off"
! U1 setvar "ip.http.enable" "off"
! U1 setvar "ip.lpd.enable" "off"
! U1 setvar "ip.tcp.enable" "off"
! U1 setvar "ip.udp.enable" "off"
! U1 setvar "ip.smtp.enable" "off"
! U1 setvar "ip.discovery.enable" "off"
! U1 setvar "ip.ipp.enable" "off"
! U1 setvar "ip.ipp.mode" "ipps"
! U1 setvar "ip.port" "0"
! U1 setvar "ip.port_alternate" "0"
! U1 setvar "ip.port_json_config" "0"
! U1 setvar "ip.tls.enable" "on"
```

Bir ayarin mevcut degerini teyit etmek icin `getvar` kullanilir; yazici gecerli degeri ya da desteklenmiyorsa `"?"` doner:

```
! U1 getvar "ip.snmp.enable"
```

> Not: Sifresiz kanallari kapatmadan once TLS/IPPS kanallarinin calistigi dogrulanmalidir. Protected Mode etkinken korumali (protected) ayarlar yalnizca JSON tabanli protect komutlari icinde degistirilebilir.


---

## Kaynaklar

- [Link-OS PrintSecure Printer Administration Guide P1099957-12EN (PDF)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf)
- [Default IP Ports Used by Zebra Link-OS Printers (Article 000031643)](https://supportcommunity.zebra.com/s/article/000031643?language=en_US)
- [Concurrent TCP and Weblink connections to printer - Zebra Developer Portal](https://developer.zebra.com/content/concurrent-tcp-and-weblink-connections-printer)
- [Zebra Printer Profile Manager Enterprise Installation Guide (network ports / discovery - Zebra dokumani mirror)](https://efficientbi.com/wp-content/uploads/Zebra-ZE500-printer-profile-manager-enterprise-inst-guide-en.pdf)
- [Disabling SNMP, Telnet, and FTP with commands - Zebra Support Community](https://supportcommunity.zebra.com/s/article/Disabling-SNMP-Telnet-and-FTP-with-commands?language=en_US)
- [Default Port Number for Zebra Mobile Printers is 6101 - Zebra Support Community](https://supportcommunity.zebra.com/s/article/Default-Port-Number-for-Zebra-Mobile-Printers-is-6101?language=en_US)
- [ip.port SGD command - Zebra ZPL Programming Guide](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-ip-port.html)
- [NetworkDiscoverer Class - Zebra Link-OS SDK techdocs](https://techdocs.zebra.com/link-os/2-14/pc_net/content/html/f0bd72a6-c982-2f1f-f4d3-d54caefae70c.htm)


> **Güven düzeyi:** Orta · **Kaynak sayısı:** 8
>
> **Doğrulanamayan / eksik noktalar:**
>  - Kanonik 'Default IP Ports Used by Zebra Link-OS Printers' (000031643) makalesi ham HTML olarak cekilemedi (supportcommunity.zebra.com ve support.zebra.com adresleri jenerik portal SPA'ya 301 yonlendirdi). IPP=631, SNMP trap=162 ve Telnet=23 icin bu makaledeki birebir tablo dogrulanamadi; 631/162/110 numaralari IANA standartlarina ve Zebra servis dokumantasyonuna dayanmaktadir.
>  - Telnet (TCP 23): Guncel Link-OS yazicilarinda ayri bir Telnet sunucusu servisi resmi bir Zebra sayfasindan teyit edilemedi. PrintSecure yalnizca 'telnet istemcisi ile raw porta (9100/6101) baglanma' baglaminda telnet'ten bahsediyor. Telnet:23'un aktif oldugu esas olarak eski harici ZebraNet print server'lar icin gecerlidir.
>  - 'ip.tcp.enable Link-OS 7.4.2'de varsayilan off' ifadesi PrintSecure'da duz olarak gecmekte; ancak bunun tum bolgelerde mi yoksa yalnizca Advanced Security Mode (EU) yazicilarinda mi gecerli oldugu belge metninde net degil. Klasik (non-EU) yazicilarda 9100 raw baski geleneksel olarak aciktir.
>  - POP3 port 110 ve NTP port 123 birebir bir Zebra port tablosundan teyit edilmedi; standart IANA degerleri kullanildi.
>  - Zebra private MIB kok OID'i (1.3.6.1.4.1.10642) yaygin dokumantasyona/IANA PEN'e dayanmaktadir; resmi Zebra MIB dosyasindan bu oturumda birebir dogrulanamadi.
>  - Kesif icin kullanilan multicast grup adresi (ornegin bir 224.x.x.x adresi) resmi Zebra dokumaninda bulunamadi; yalnizca UDP 4201 portu ve multicast/broadcast yontemleri resmi olarak teyit edildi.
>  - TLS raw (9143) ve TLS JSON (9243) degerleri PrintSecure'daki ornek/varsayilan degerlerdir; ip.tls.enable durumuna gore aktiflesir.
