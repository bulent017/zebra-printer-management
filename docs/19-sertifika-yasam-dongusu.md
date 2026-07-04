[← Dökümantasyon indeksi](index.md)

## Zebra Filo İçin Sertifika Yaşam Döngüsü Yönetimi

Bu bölüm, bir Zebra Link-OS yazıcı filosunda TLS/HTTPS, 802.1X (EAP-TLS), Weblink, IPPS ve MQTT servisleri için sertifikaların **yüklenmesi, üretilmesi, doğrulanması, sorgulanması, otomatik yenilenmesi ve silinmesi** süreçlerini resmi Zebra kaynaklarından (PrintSecure Administration Guide P1099957-12EN, ZPL Programming Guide `~DY`, PPME WLAN Certificate Management P1124537-01EN, PPME Best Practices) birebir doğrulanmış komut ve değerlerle ele alır.

---

### 1. Temel Mimari: `.NRD` dosyaları ve depolama

Zebra yazıcıları ağ kimlik bilgilerini (sertifika, private key, CA chain) **`.NRD` (Non-Readable File)** uzantısıyla, **kullanıcıya açık `E:` sürücüsünde** (non-volatile user memory / user-accessible flash file system) saklar. **Düzeltme:** Buradaki güvenlik özelliği sürücünün erişilemez olması değildir; `E:` kullanıcıya açık bir dosya sistemidir. Güvenlik, `.NRD` ve anahtar dosyalarının **içeriğinin geri okunamaması / retrieve edilememesidir** (özellikle Protected Mode etkinken) — bu yüzden isimlendirmede "Non-Readable File" ifadesi kullanılır. PrintSecure guide (s.72-73, 81-82), sertifika ve private key'in tek dosya veya ayrı dosyalar hâlinde konabileceğini belirtir:

- Tek dosya: `XXXX_CERT.NRD`
- Ayrı dosyalar: `XXXX_CERT.NRD` (sertifika) + `XXXX_KEY.NRD` (private key)
- Chain of trust her zaman: `XXXX_CA.NRD` (PEM formatında birden fazla sertifika ardışık olarak birleştirilir)

Burada `XXXX`, sertifikanın kullanılacağı ağ servisinin adıdır. **Desteklenen servis adları:** `WIRED`, `TLSRAW`, `HTTPS`, `IPP`, `MQTT1`, `MQTT2`, `WEBLINK1`, `WEBLINK2`.

**Desteklenen formatlar (PrintSecure s.73):** Yazıcı **PEM ve P12 (PKCS#12/PFX)** formatlarını destekler; ayrıca **DER** formatını yalnızca **WLAN ve WIRED** dosyaları için destekler. `~DY` komutunun kendi notu (ZPL Guide) ayrıca **PEM** ve EAP-FAST için **exportable PAC dosyalarını** destekler.

---

### 2. Servis Bazlı Sertifika Dosya İsimleri (tam liste)

| Servis | Sertifika | Private Key | CA / Chain | Ek | Not |
|---|---|---|---|---|---|
| HTTPS | `HTTPS_CERT.NRD` | `HTTPS_KEY.NRD` (şifrelenemez) | `HTTPS_CA.NRD` | — | Link-OS 5+ |
| TLS raw | `TLSRAW_CERT.NRD` | `TLSRAW_KEY.NRD` (şifrelenemez) | `TLSRAW_CA.NRD` | — | Link-OS 5+ |
| IPPS | `IPP_CERT.NRD` | `IPP_KEY.NRD` (şifrelenemez) | — | — | Link-OS 7.4+ |
| Weblink | `WEBLINKX_CERT.NRD` | `WEBLINKX_KEY.NRD` (şifrelenemez) | `WEBLINKX_CA.NRD` | `WEBLINKX_CRL.NRD` (CRL) | `X` = `1` veya `2` |
| MQTT | `MQTTX_CERT.NRD` | `MQTTX_KEY.NRD` (şifrelenemez) | `MQTTX_CA.NRD` (broker CA) | — | `X` = `1` veya `2` |
| Wired 802.1X | `WIRED_CERT.NRD` | `WIRED_KEY.NRD` (opsiyonel şifreli) | `WIRED_CA.NRD` (RADIUS server CA) | — | PEM/DER/P12 |
| **WLAN (istisna)** | `CERTCLN.NRD` | `PRIVKEY.NRD` (opsiyonel şifreli) | `CACERTSV.NRD` | — | Farklı isim şeması |

> **Kritik istisna:** WLAN (Wi-Fi) sertifikaları `XXXX_` şemasını **kullanmaz**; sabit isimler `CERTCLN.NRD` / `PRIVKEY.NRD` / `CACERTSV.NRD`'dir (PrintSecure s.73 ve s.85).

---

### 3. Sertifika Yükleme Yöntemleri (güvenlik öncelik sırasına göre)

PrintSecure guide (s.81) yükleme için 4 yöntem sıralar. Protected Mode açıkken 1. seçenek dışındakiler "protected file yazma" izni gerektirir.

**1) Multipart Form (MPF) Store** — önerilen, şifreli kanal üzerinden:
```
{}--<boundary characters><CR><LF>
Content-Disposition: form-data; name="files"; filename="<drive letter>:<file name>"; action="store"<CR><LF>
Content-Type: application/octet-stream<CR><LF>
Content-Transfer-Encoding: binary<CR><LF>
Authentication: Basic <authentication data><CR><LF>
<CR><LF>
<file contents><CR><LF>
<CR><LF>--<boundary characters>--
```
`<authentication data>` = base64(`<username>:<password>`). Protected Mode'da `store`, `generate_csr`, `place_cert` komutları Authentication header'sız **401** ile reddedilir.

**2) SDK:** Zebra Multiplatform (Link-OS) SDK'nın `STORE` komut satırı fonksiyonu (`www.zebra.com/sdk`).

**3) ZPL:** `! CISDSFCRC16` komutu veya **`~DY` komutu** ile dosyaları `E:` sürücüsüne yazma.

**4) FTP:** Önce çalıştırmayı kapat, dosyayı yükle, sonra tekrar aç:
```
! U1 setvar "ip.ftp.execute_file" "off"
```

#### `~DY – Download Objects` komut sözdizimi (ZPL Programming Guide, `~DY`)

`~DY` sertifika/PAC dosyalarını indirmeyi resmen destekler. Sözdizimi:
```
~DYd:f,b,x,t,w,data
```
| Parametre | Anlamı | Sertifika için değer |
|---|---|---|
| `d` | file location | `E:` (`.NRD` ve `.PAC` dosyaları V60.15.x / V50.15.x ve üzeri firmware'de `E:`'de bulunur) |
| `f` | file name | 1–8 alfanümerik karakter (örn. `CERTCLN`, `PRIVKEY`, `CACERTSV`) |
| `b` | format downloaded in data field | `A` = uncompressed (ZB64/ASCII hex), `B` = uncompressed binary |
| `x` | extension of stored file | **`NRD` = Non Readable File (.NRD)**, `PAC` = Protected Access Credential (.PAC) |
| `t` | total number of bytes in file | dosya boyutu (`.NRD` görüntüde yok sayılan alan `w`) |
| `w` | bytes per row | `.NRD` ve `.PAC` için **yok sayılır** |
| `data` | veri | `A`,`P` → ASCII hex/ZB64; `B`,`C` → binary |

`data` alanı binary gönderildiğinde, gerekli bayt sayısı alınana kadar tüm control prefix ve flow-control karakterleri yok sayılır. Not: `~DY` ile `.NRD`/`.PAC` desteği yalnızca **V60.15.x, V50.15.x veya sonrası** firmware'de mevcuttur. (Pratikte bu komut çoğunlukla ZebraNet Bridge / Zebra Setup Utilities tarafından otomatik üretilir.)

---

### 4. Kriptografik Gereksinimler

PrintSecure (s.74, NIST 2020 referansıyla):
- **İmza (digest):** Self-signed "Root" sertifikaları hariç, **SHA-256 veya üzeri** önerilir/zorunludur.
- **RSA anahtar boyutu:** ≥ **2048 bit**.
- **ECDSA anahtar boyutu:** ≥ **256 bit**.
- Bunun altındaki imza/anahtar boyutuna sahip sertifikalar **kabul edilmez**.

**Desteklenen cipher'lar** (Weblink, HTTPS, TLS — Link-OS 7.4.2):
```
ECDHE-ECDSA-AES256-GCM-SHA384
ECDHE-ECDSA-AES128-GCM-SHA256
ECDHE-ECDSA-AES256-SHA384
ECDHE-ECDSA-AES128-SHA256
ECDHE-RSA-AES256-GCM-SHA384
ECDHE-RSA-AES128-GCM-SHA256
```

**Desteklenen ECDSA eğrileri** şu komutla sorgulanır:
```
{}{"file.cert.supported_curves":""}
```
Dönen liste `secp224k1,secp224r1,secp256k1,secp384r1,secp521r1,...,prime256v1,...,brainpoolP512t1` gibi geniş bir kümedir.

---

### 5. Hangi Özellikler Sertifika İster?

#### 5.1 TLS raw (`ip.tls.*`)
```
ip.tls.enable            (TLS'i açar; geçerli sertifika gerektirir)
ip.tls.port              (varsayılan 9143 — komut dili parser'ı)
ip.tls.port_json_config  (varsayılan 9243 — JSON config)
```
Doğrulama (OpenSSL):
```
echo "~WC" | openssl s_client -connect 10.80.124.159:9143 -quiet
```
Karşılaştırma için şifresiz portlar (**düzeltilmiş eşleme** — PrintSecure s.36-37): `ip.port` (**varsayılan 9100**, birincil TCP RAW PORT), `ip.port_alternate` (**varsayılan 6101**, ALTERNATE TCP RAW PORT — çoğunlukla eski CPCL için), `ip.port_json_config` (9200). *(Not: bu eşleme etiket/tabletop yazıcılar içindir; mobil yazıcılarda varsayılanlar terstir: `ip.port`=6101, `ip.port_alternate`=9100.)* Link-OS 7.4.2'de **TCP Raw varsayılan olarak kapalıdır**.

#### 5.2 HTTPS (`ip.https.*`)
```
ip.https.enable
ip.https.port   (varsayılan 443)
```
HTTPS doğrulandıktan sonra `ip.http.enable` kapatılmalıdır (best practice).

#### 5.3 IPPS
`ip.ipp.mode` → yalnızca `IPPS` moduna alınarak şifresiz IPP kapatılır.

#### 5.4 802.1X — Wired (LAN)
Yazıcı `peap`, `eap-tls`, `eap-ttls` destekler. **EAP-TLS** client sertifikası gerektirir ve mutual authentication sağlar.
```
internal_wired.8021x.security             (peap | eap-tls | eap-ttls)
internal_wired.8021x.username
internal_wired.8021x.private_key_password (private key passphrase)
```
Dosyalar: `WIRED_CERT.NRD`, `WIRED_KEY.NRD`, `WIRED_CA.NRD` (RADIUS server'ın kimliğini doğrulamak için). PEM/DER/P12 desteklenir. Ayarlar **reset sonrası** etkinleşir.

#### 5.5 802.1X — WLAN (Wi-Fi EAP-TLS)
```
! U1 setvar "wlan.security" "wpa eap-tls"
! U1 setvar "wlan.security" "wpa eap-ttls"
! U1 setvar "wlan.security" "wpa eap-fast"
! U1 setvar "wlan.security" "wpa peap"
! U1 setvar "wlan.security" "wpa psk"
! U1 setvar "wlan.security" "wpa sae"
```
İlgili diğer ayarlar (username/password/privkey `wlan`, `wlan.peap`, `wlan.8021x` dallarında alias'lıdır):
```
wlan.username
wlan.password
wlan.private_key_password  (WLAN private key passphrase; alias: wlan.privkey_password)
wlan.8021x.peap.validate_server_certificate
wlan.8021x.peap.anonymous_identity
wlan.8021x.ttls_tunnel
wlan.8021x.ttls_anonymous_identity
```
WLAN sertifika dosyaları: `CERTCLN.NRD`, `PRIVKEY.NRD`, `CACERTSV.NRD`.

#### 5.6 Weblink (WebSockets) — Zebra-CA imzalı
PrintSecure (s.97): Yazıcı **varsayılan olarak generic bir weblink device certificate ve Zebra server CA** ile gelir; bu, **Zebra imzalı server sertifikasına** sahip bir weblink/websockets server'a bağlanmak için kullanılabilir. Link-OS 5+ kullanıcı sertifikaları da desteklenir. IP alındıktan sonra reset üzerine yazıcı bu sertifikalarla ilk weblink bağlantısını dener.

Dosyalar: `WEBLINK1/2_CERT.NRD`, `WEBLINK1/2_KEY.NRD`, `WEBLINK1/2_CA.NRD`, `WEBLINK1/2_CRL.NRD`. Bağlantı ve retry ayarları:
```
weblink.ip.connX.location                    (server URL — RFC2396 HTTP[S] kurallarına uymalı)
weblink.ip.connX.retry_interval
weblink.ip.connX.retry_interval_random_max   (bağlantı fırtınasını önlemek için rastgele retry)
```
Weblink Server CSR oluşturma adımları için resmi referans: `https://techdocs.zebra.com/link-os/2-14/webservices/`. Zebra, bir Zebra-imzalı sertifika talep edilebilse de **kendi self-signed veya publicly-trusted CA sertifikalarınızı kullanmanızı önerir** (Zebra trusted CA değildir).

#### 5.7 MQTT
Varsayılan generic MQTT device cert vardır ancak **Zebra broker CA yoktur** — TLS üzerinden bağlantı için broker CA sağlanmalıdır. `mqtt.connX.retry_interval_random_max` retry için kullanılır.

#### 5.8 JSON-config TLS
JSON konfigürasyon arayüzü şifreli olarak `ip.tls.port_json_config` (9243) üzerinden; şifresiz `ip.port_json_config` (9200) üzerinden erişilir.

---

### 6. Yazıcı Üzerinde CSR Üretimi (On-Printer CSR) ve `place_cert`

Link-OS 6'dan itibaren yazıcı, private key ve CSR'ı **kendi içinde** üretebilir; private key hiçbir zaman yazıcıyı terk etmez (en güvenli yaklaşım). MPF `generate_csr` komutu ile:

```
{}--<boundary characters><CR><LF>
Content-Disposition: form-data; name="files"; filename="<service name>"; action="generate_csr"<CR><LF>
Content-Type: application/octet-stream<CR><LF>
Content-Transfer-Encoding: binary<CR><LF>
<CR><LF>
{"CN":"<common name>",
  "key":{"algo":"ecdsa","size":256,"curve":"prime256v1"},
  "names":[{"C":"US","L":"Lincolnshire","O":"Zebra Technologies","OU":"AIT","ST":"Illinois",
            "challengePassword":"<challenge password>","emailAddress":"<email>","subjectAltName":"<alt name>"}],
  "message_digest":"sha256"}
<CR><LF>--<boundary characters>--
```
- `<service name>` (case-sensitive): `WLAN`, `WIRED`, `TLSRAW`, `HTTPS`, `IPP`, `MQTT1`, `MQTT2`, `WEBLINK1`, `WEBLINK2`.
- `key.algo`: `rsa` (size: **2048, 3072, 4096**) veya `ecdsa` (size: **224/secp224r1, 256/secp256r1, 384/secp384r1, 521/secp521r1**; ya da `curve` adı — `file.cert.curves` ile listelenir).
- `message_digest`: `sha256`, `sha384`, `sha512`.
- Üretilen CSR: `CSR_<SERVICE_NAME>_CERT.CSR` — korumalı `Z:` sürücüsünde; private key `E:`'de. CSR hazır olunca weblink main connection üzerinden `condition_id":"CSR AVAILABLE"` alert'i gönderilir.

İmzalı sertifika `place_cert` MPF komutuyla geri yüklenir; yazıcı public key'i mevcut private key ile eşleştirir, uyuşmazsa hata döner. Örnek MPF hata kodları: `150` (yanlış format), `151` (zayıf cipher), `152` (private key uyuşmuyor), `153` (yazıcı saatine göre geçersiz), `401` (auth eksik/yanlış), `429` (çok fazla başarısız deneme, 5 sn bekle). `generate_csr` hata kodları arasında `10` (kötü servis adı), `54` (kötü key size), `55` (kötü curve) vb. bulunur.

---

### 7. Self-Signed Sertifikalar (Link-OS 7.4.2 — Yeni)

Kullanıcı sertifikası yoksa yazıcı **TLS raw, HTTPS ve IPPS** için otomatik bir self-signed sertifika üretir:
- **CN:** `<printer-model>-<device.unique_id>` (örn. `ZD621-D9J201600770`), O: `Zebra Technologies`, C: `US`, ST: `IL`, L: `Lincolnshire`
- **Anahtar:** Elliptic curve **secp384r1**
- **Geçerlilik:** oluşturma tarihinden itibaren **5 yıl**; süresi dolunca yazıcı otomatik yeniler
- Kullanıcıya açık dosya sisteminde (`E:`/`Z:`) **saklanmaz**, yalnızca kullanıcı sertifikası yoksa kullanılır.

---

### 8. Otomatik Sertifika Yönetimi — PPME Automated Wi-Fi Certificate Management

Zebra'nın filo çapında otomatik yenileme çözümü **Printer Profile Manager Enterprise (PPME)** içindedir. Ancak resmî kapsamı **yalnızca WLAN (Wi-Fi) sertifikalarıdır**.

**Gereksinimler:**
- **PPME sürüm 3.1.x ve üzeri**; yazıcılar **Link-OS v6.0 veya üzeri** çalıştırmalı.
- CMI'de subject alternative name alanında **SGD escape syntax** kullanmak için **Link-OS 6.6+** gereklidir.

**Desteklenen CA server tipleri (SCEP tabanlı):**
- **Microsoft ADCS** (Microsoft Certification Authority 10.0)
- **Microsoft ADCS NDES 2019** (Microsoft Certification Authority 10.0)
- **EJBCA-SCEP** (EJBCA 7.1.0 Enterprise)

> Protokol olarak **SCEP** (Simple Certificate Enrollment Protocol) + Windows tarafında **NDES** (Network Device Enrollment Service) kullanılır. Örnek CA URL: `https://ndes.bccompany.com/certsrv/mscep_admin/mscep.dll`. Challenge type **Dynamic** (her istekte yeni parola) veya **Static** olabilir.

**Yapılandırma zinciri:**
1. **CA Server:** Type, CA URL, Polling Timeout (örn. 120 sn), challenge type/password, username/password, opsiyonel server certificate. Kaydederken PPME CA'ya bağlanır; bağlantı çalışmazsa kayıt yapılmaz.
2. **Certificate Management Item (CMI):** Message Digest (**SHA256/SHA384/SHA512**), Encryption Algorithm/Key Size (**RSA 2048/3072/4096**, **ECDSA 256/384/521**; ECDSA curve `secp256k1, secp384r1, secp521r1, prime256v1`), **Update Certificates (grace period)** ve subject alanları (CN, O, OU, email, City, State, Country, Alternative Name). CN için **WLAN MAC ADDRESS / IPv4 ADDRESS / FRIENDLY NAME** seçilebilir (her yazıcı benzersiz sertifika alır). **Renew window 3–365 gün** arası olabilir.
3. **Tags:** Yazıcı grupları (bir yazıcıda yalnızca bir CMI tag'i olmalı).
4. **Provisioning Item:** "Printer Certificates" + CMI + tag; zamanlama (Repeat Daily, saat/timezone). Örneğin her gün 01:00 yerel saatte kontrol.

**PPME'nin yenileme akışı** (PrintSecure s.85):
1. Sertifika expiration'ı **`file.cert.expiration`** ile poll et (sertifika ömrüne bağlı aralıkta)
2. WLAN sertifikasının yenilenip yenilenmeyeceğine karar ver
3. Gerekiyorsa yazıcıya `generate_csr` gönder
4. CSR'ı yazıcıdan al (`retrieve`)
5. CSR'ı CA ile imzala (**auto-sign** önerilir; manuel onay gecikmeye yol açar)
6. `place_cert` ile imzalı sertifikayı yazıcıya geri koy
7. Yeni sertifikanın kullanılması için yazıcıyı reset planla

> Yazıcı çevrimdışıysa ve yenileme gerektiği belirlenmişse (tarih bilgisi PPME'de cache'lenir), yazıcı bir sonraki bağlanışında sertifika hemen güncellenir. Mevcut CSR private key ele geçirilmediyse tekrar imzalanabilir.

---

### 9. Yüklü Sertifikaları Sorgulama, Doğrulama, İzleme ve Silme

#### Expiry / envanter sorgulama — `file.cert.expiration`
Tüm servisler ve varsa expiration tarihlerini (`YYYY-MM-DD HH:MM:SS`) listeler; kullanılmayan servis için `file`/`expires_on` = `null` döner. Yalnızca built-in sertifika içeren bir yazıcı örneği:
```json
{"file.cert.expiration":[
 {"service":"SHA2","file":"SHA2_DEVICE","expires_on":"2028-11-11 09:56:05"},
 {"service":"WLAN","file":null,"expires_on":null},
 {"service":"WIRED","file":null,"expires_on":null},
 {"service":"WEBLINK1","file":null,"expires_on":null},
 {"service":"WEBLINK2","file":null,"expires_on":null},
 {"service":"TLSRAW","file":null,"expires_on":null},
 {"service":"HTTPS","file":null,"expires_on":null},
 {"service":"MQTT1","file":null,"expires_on":null},
 {"service":"MQTT2","file":null,"expires_on":null},
 {"service":"IPP","file":null,"expires_on":null},
 {"service":"SELFSIGNED","file":"SELFSIGNED_CERT.NRD","expires_on":"2030-08-18 04:17:05"}]}
```
Bu, filo çapında expiry izlemenin resmî mekanizmasıdır (SGD `getvar` ile veya JSON ile çekilebilir; PPME de bunu kullanır).

#### Dosyaların yüklendiğini doğrulama
- JSON: `{}{"file.drive_listing":"E"}` — MPF ile yüklenenlerde **CRC32** de döner (yerel dosyayla eşleşme kontrolü).
- ZPL (etikete yazdırır): `^XA^WDE:*.nrd^XZ`
- ZPL (host'a geri gönderir): `^XA^HWE:*.NRD^XZ`
- Internal Web Page → Directory Listing (yalnızca görülebilir, indirilemez).

#### Silme
- MPF Delete (`action="delete"`, Protected Mode'da auth gerekir)
- JSON: `{}{"file.delete":"E:CERTNAME.NRD"}`
- ZPL: `^XA^IDE:<CERTNAME>.NRD^XZ` (tek dosya) veya `^XA^IDE:*.NRD^XZ` (tüm `.nrd` dosyaları)
- SGD: `! U1 do "file.delete" "value"`

> Protected Mode etkinken sertifika/key dosyaları değiştirilemez/silinemez/güncellenemez ve **yazıcıdan geri okunamaz** — açıkça izin verilmedikçe. (Bu, `E:` sürücüsünün kullanıcıya açık olmasından bağımsızdır: kısıtlama dosya **içeriğinin** retrieve edilmesine getirilir.)

---

### 10. En İyi Uygulamalar (özet)

- **Benzersiz cihaz sertifikaları:** Her yazıcı kendi benzersiz sertifikasını kullansın; CN yazıcıya özgü bir tanımlayıcı içersin (private key paylaşımını en aza indirir).
- **Kısa sertifika ömrü:** Cihazlar için genel öneri **1 yıl** expiration.
- **On-printer CSR tercih edin:** `generate_csr`/`place_cert` ile private key yazıcıyı terk etmez; dosya yükleme (off-printer) private key transferi riskini artırır.
- **Güvenli provisioning:** Sertifika/key yüklemeyi TLS gibi şifreli kanal ya da fiziksel USB üzerinden, üretim ağından ayrılmış provisioning ağında yapın. Private key passphrase'i (`wlan.private_key_password` / `internal_wired.8021x.private_key_password`) yalnızca yerel bağlantı üzerinden ayarlayın (passphrase yazıcıda şifresiz saklanır).
- **Şifresiz kanalları kapatın:** TLS/HTTPS/IPPS doğrulandıktan sonra `ip.tcp.enable`, `ip.udp.enable`, `ip.ftp.enable`, `ip.lpd.enable`, `ip.http.enable`, `ip.snmp.enable` kapatın; `ip.firewall.whitelist_in` ile IP allow-list uygulayın.
- **Public key pinning:** TLS/HTTPS/IPPS istemci kimliği doğrulamaz; MITM'e karşı istemci tarafında public key pinning yapın.
- **Doğru saat şart:** Sertifika geçerlilik kontrolü için yazıcı saati doğru olmalı — `ip.ntp.enable` + `ip.ntp.servers`; NTP yoksa `rtc.time` / `rtc.date`.
- **Filo otomasyonu:** WLAN sertifika yenilemesini PPME ile otomatikleştirin; CA'yı **auto-sign** yapılandırın; grace period'u cihaz açık kalma olasılığına göre seçin (örn. 30 günlük sertifikada 7 gün).

---

## Kaynaklar

- [Link-OS PrintSecure Printer Administration Guide P1099957-12EN (Zebra)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf)
- [Default IP Ports Used by Zebra Link-OS Printers (Zebra KB 000031643) — ip.port=9100 / ip.port_alternate=6101 varsayılan eşlemesi](https://support.zebra.com/article/000031643)
- [SGD ip.port referansı (Zebra docs)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-ip-port.html)
- [ZPL II, ZBI 2, Set-Get-Do, Mirror, WML Programming Guide (P1134473) — ~DY Download Objects](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/zpl-zbi2-pg-en.pdf)
- [WLAN Certificate Management in Printer Profile Manager Enterprise (P1124537-01EN)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/wlan-cert-mgmt-walk-thru-ug-en.pdf)
- [Zebra Link-OS Web Services — Weblink Server CSR oluşturma (techdocs 2-14)](https://techdocs.zebra.com/link-os/2-14/webservices/)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 6
>
> **Doğrulanamayan / eksik noktalar:**
>  - Sayfa numaraları (s.36-37, s.72-74, s.81-85, s.97) doğrulayıcı notundan ve orijinal metinden alındı; birebir PDF sayfa denetimi yapılmadı (P1099957-12EN sürümünde 1-2 sayfa kayması olabilir).
>  - Kaynak URL'leri Zebra resmi domain'lerinden (zebra.com / docs.zebra.com / techdocs.zebra.com) doğrulandı; ancak dam/support-dam PDF yolları sürüm güncellemelerinde değişebilir.
