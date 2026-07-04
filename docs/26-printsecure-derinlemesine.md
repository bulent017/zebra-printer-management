[← Dökümantasyon indeksi](index.md)

## PrintSecure: Sıkılaştırma ve Güvenlik Denetimi (Derin Araştırma)

Bu bölüm, resmi **Zebra Link-OS PrintSecure Printer Administration Guide, `P1099957-12EN`** (yayın tarihi: **December 1, 2025**, 109 sayfa) belgesinin tam metni okunarak hazırlanmıştır. Tüm SGD komutları, JSON `protect` blokları, portlar ve varsayılan değerler kılavuzdan **birebir** alınmıştır. Telnet ve birkaç ek nokta, `docs.zebra.com` SGD referansı ve Zebra destek makaleleriyle çapraz doğrulanmıştır.

> Kılavuzun yapılandırma modeli 4 adımdır: **Census** (envanter) → **Consider** (cihaz yetenekleri) → **Configure** (komut gönder) → **Confirm** (doğrula). Sıkılaştırmanın çekirdek prensibi: *"Turn off unused services to reduce a device's attack surface"* ve *"Use encrypted and authenticated connections."*

---

### 1) Servis / Protokol Kilitleme — SGD ile kapatma

Her servis bir `.enable` SGD değişkeniyle kontrol edilir. Genel sözdizimi (kılavuzdaki birebir örnekler):

```
! U1 setvar "<sgd>" "off"      # kapat
! U1 setvar "<sgd>" "on"       # aç
! U1 getvar "<sgd>"            # mevcut değeri sorgula
```
Getvar yanıtı: mevcut değer (`on`/`off`) veya desteklenmiyorsa `"?"`.

| Servis | SGD değişkeni | Port (kılavuzdan) | Kapatma komutu |
|---|---|---|---|
| HTTP (web sayfaları) | `ip.http.enable` | TCP **80** | `! U1 setvar "ip.http.enable" "off"` |
| HTTPS (şifreli web) | `ip.https.enable` | TCP **443** | `! U1 setvar "ip.https.enable" "off"` |
| FTP | `ip.ftp.enable` | TCP **21** | `! U1 setvar "ip.ftp.enable" "off"` |
| LPD (Unix/Linux baskı) | `ip.lpd.enable` | TCP **515** | `! U1 setvar "ip.lpd.enable" "off"` |
| SMTP (e-posta ile baskı) | `ip.smtp.enable` | TCP **25** | `! U1 setvar "ip.smtp.enable" "off"` |
| SNMP | `ip.snmp.enable` | UDP **161** | `! U1 setvar "ip.snmp.enable" "off"` |
| POP3 (posta kutusu polling) | `ip.pop3.enable` | — | `! U1 setvar "ip.pop3.enable" "off"` |
| UDP (komut parser) | `ip.udp.enable` | `ip.port` ile aynı | `! U1 setvar "ip.udp.enable" "off"` |
| TCP (komut parser) | `ip.tcp.enable` | 9100/6101/9200/9300 | `! U1 setvar "ip.tcp.enable" "off"` |
| NTP | `ip.ntp.enable` | — | `! U1 setvar "ip.ntp.enable" "off"` |
| IPP sunucusu | `ip.ipp.enable` | — | `! U1 setvar "ip.ipp.enable" "off"` |
| Network Discovery | `ip.discovery.enable` | — | `! U1 setvar "ip.discovery.enable" "off"` |
| Bluetooth | `bluetooth.enable` | — | `! U1 setvar "bluetooth.enable" "off"` |
| Kablolu Ethernet | `internal_wired.enable` | — | `! U1 setvar "internal_wired.enable" "off"` |
| WLAN (Wi-Fi) | `wlan.enable` | — | `! U1 setvar "wlan.enable" "off"` |

**Önemli notlar (kılavuz):**
- HTTP kapalıyken *"any POST to URL"* özelliği ve bu hedefe giden Alert'ler çalışmaz; ancak yazıcı PPME veya doğrudan komutlarla yönetilmeye devam eder.
- SNMP servisi kapalıyken bu hedefe giden Alert'ler çalışmaz; SNMP kullanılacaksa varsayılan `public` community adı **mutlaka** değiştirilmelidir.
- IPP değişikliği *"does not take effect until a network or printer reset occurs."*
- `card.enable` SGD'sini **kapatmayın** — bu kablosuz kartı devre dışı bırakır (kablosuz üzerinden yönetiyorsanız erişimi kaybedersiniz).

**Telnet (port 23):** PrintSecure kılavuzu yetenek listesinde *"Raw Telnet"* olarak geçer ancak ayrı bir bölüm vermez. Telnet, **ZPL/SGD Programming Guide**'da belgelenen `ip.telnet.enable` (varsayılan `on`, değerler `on`/`off`, **TCP port 23**) SGD'si ile kontrol edilir:
```
! U1 setvar "ip.telnet.enable" "off"
```
> **UYARI:** Telnet oturumu **üzerinden** telnet kapatılamaz — komutu başka bir kanaldan (USB/HTTPS/raw port) gönderin.

---

### 2) Raw / TCP / TLS Port Kilitleme

TCP komut-parser ve JSON portları `ip.port*` SGD'leriyle yönetilir. **`"0"` değeri portu devre dışı bırakır** (ve mevcut değeri temizler). Port numarası grup içinde başka bir portla çakışırsa komut **yok sayılır**.

| Port işlevi | SGD | Varsayılan | Kapatma |
|---|---|---|---|
| TCP RAW Port | `ip.port` | **9100** | `! U1 setvar "ip.port" "0"` |
| Alternate TCP RAW | `ip.port_alternate` | **6101** | `! U1 setvar "ip.port_alternate" "0"` |
| JSON RAW Port | `ip.port_json_config` | **9200** | `! U1 setvar "ip.port_json_config" "0"` |
| TCP RAW (single conn) | `ip.port_single_conn` | **9300** | `! U1 setvar "ip.port_single_conn" "0"` |
| TLS RAW Port | `ip.tls.port` | **9143** | `! U1 setvar "ip.tls.port" "0"` |
| TLS JSON Port | `ip.tls.port_json_config` | **9243** | `! U1 setvar "ip.tls.port_json_config" "0"` |

> Not: `ip.port`'u kapatmak baskıyı durdurabilir. Port numarasını değiştirmek "gizleme" sağlar ancak *"most port scanning tools can easily discover which ports are open"* — bu tek başına güvenlik değildir.

**IP Allow-list (firewall):** Yalnızca yetkili IP'lerin bağlanmasına izin verir. Maksimum string uzunluğu **256 byte**. Tek IP, virgülle liste veya tire ile aralık kabul eder:
```
! U1 setvar "ip.firewall.whitelist_in" "192.168.1.20"
! U1 setvar "ip.firewall.whitelist_in" "192.168.1.20,192.168.1.21"
! U1 setvar "ip.firewall.whitelist_in" "192.168.1.20-192.168.1.40,192.168.1.50,192.168.1.75"
```
> Listedeki olmayan IP reddedilir. Kendinizi kilitlerseniz, listeyi sıfırlamak için yerel bir porttan (ör. USB) komut göndermeniz gerekir.

---

### 3) Ayar Kilitleme — Protected Mode (config koruma)

Protected Mode, güvenliği etkileyen ayarların yetkisiz değiştirilmesini engeller ve mevcut yapılandırmayı kilitler. **JSON `protect` komutlarıyla** yönetilir. Genel biçim:
```
{}{
  "protect":{
    "authentication":{ "username":"admin", "password":"<password>", "type":"basic" },
    "operation":"<operation type>"[, <operation data>]
  }
}
```
Başarı yanıtı `status:0`, hata durumunda sıfır olmayan kod döner.

**Protected Mode'u kurma (ilk parola atama):** İlk kurulumda mevcut parola boş string'tir. Yeni parola **14–128 byte**, yalnızca yazdırılabilir ASCII (`0x20–0x7E`) olmalıdır. Yalnızca tek kullanıcı desteklenir: `admin`.
```
{}{"protect":{
  "authentication":{"username":"admin","password":"","type":"basic"},
  "operation":"setup","setup":{"username":"admin","password":"<new password>"}
}}
```
**Parola değiştirme:** aynı `setup` operasyonu, `authentication` içinde mevcut parola ile.

**Korumalı bir ayarı değiştirme (tek/çoklu):**
```
{}{"protect":{
  "authentication":{"username":"admin","password":"<password>","type":"basic"},
  "operation":"set","set":{"wlan.essid":"125","usb.host.lock_out":"true"}
}}
```
> Protected Mode açıkken korumalı ayarlar **yalnızca** bir `protect` `set` komutu içinde değiştirilebilir. Ağ/güvenlik ayarları korumalıdır; baskı ayarları (ör. darkness) genelde değildir.

**Protected Mode'u kapatma / yeniden açma** (`protected-mode-allowed`): Zorunlu değilse kapatmayın; kapatsanız bile admin parolasını **bırakın** ki saldırgan bilinmeyen parolayla kilitleyemesin.
```
{}{"protect":{
  "authentication":{"username":"admin","password":"<password>","type":"basic"},
  "operation":"configure-one","configure-one":{"protected-mode-allowed":"no"}
}}
```
(Tekrar açmak için `"yes"`.)

**Durum sorgulama (SGD, salt okunur):**
```
! U1 getvar "device.protected_mode"          # "on" / "off"
! U1 getvar "device.protected_mode_allowed"  # "yes" / "no"
```

**Korumalı ayarların tam listesini alma:**
```
{}{"allconfig":null}
```
Dönen çıktıda her ayarın `groups` değeri **`"0"` ise korumasız**, aksi halde korumalı ayardır.

---

### 4) Config Koruma — Admin parolası, kullanıcı adı, ön panel PIN

| İşlev | SGD / komut | Kural |
|---|---|---|
| Web sayfası parolası | `ip.http.admin_password` | min uzunluk **0**, maks **25** karakter |
| Web sayfası kullanıcı adı | `ip.http.admin_name` | varsayılan `admin`, tek kullanıcı; min 0 / maks 25 |
| Ön panel parolası/PIN | `display.password.current` + `^KP` | Link-OS 7.4.2: başlangıçta tanımsız, kullanmadan önce set edilmeli |

Link-OS 7.4.2'de web/ön panel parolaları **başlangıçta tanımsız**dır ve Protected Mode açıkken `^KP` yok sayılır — parola **protected yöntemle** set edilmelidir:
```
{}{"protect":{
  "authentication":{"username":"admin","password":"<password>","type":"basic"},
  "operation":"set","set":{"ip.http.admin_password":"A%29921Hgg"}
}}
```
Ön panel PIN'i için aynı blokta `"display.password.current":"1251"` (dört haneli). Parolayı varsayılana döndürmek için değeri `""` yapın.

> **Brute-force koruması (yeni, Link-OS 7.4.2):** Web sayfalarında **3 başarısız denemeden sonra her sonraki giriş denemesine 5 saniye gecikme** eklenir.

---

### 5) Dosya Değiştirme Koruması ve Mirror kimlik doğrulama

Protected Mode açıkken, aşağıdaki uzantılı kullanıcı dosyaları (E: ve R: bellek) kimlik doğrulama olmadan **oluşturulamaz/silinemez/eklenemez/kopyalanamaz**:
- **NRD** — network credentials (sertifikalar, private key'ler)
- **PAC** — EAP-FAST kimlik bilgileri
- **NRE** — kullanıcı tarafından şifrelenmiş komut dosyaları

Bunu bypass eden komutlar (ZPL `^DF/~DG/^ID/^TO`, CPCL `DEFINE-FORMAT/FILE RENAME/DEL`, SGD `file.delete/file.rename/file.append`, USB mirror, web sayfaları) korumalı dosyalara dokunamaz. Önerilen mekanizma **Multi-Part Form (MPF)** ile kimlik doğrulamalı yüklemedir; `Authentication:` başlığına `Basic <base64("{username}:{password}")>` eklenir:
```
Content-Disposition: form-data; name="files"; filename="E:PRIVKEY.NRD"; action="store"
Authentication: Basic YWRtaW46WmVicmFUZWNobm9sb2dpZXMxMjMh
```
Hata kodları: `401` (geçersiz kimlik), `404` (dosya yok), `429` (çok fazla başarısız istek → kilitlenme; 5 sn sonra tekrar denenebilir). İzin gerektiren action'lar: `store`, `delete`, `place_cert`.

**Eski dosya komutlarını kullanmak için** korumayı geçici (non-volatile, reboot'ta sıfırlanır) kaldırma:
```
{}{"protect":{
  "authentication":{"username":"admin","password":"<password>","type":"basic"},
  "operation":"configure-one","configure-one":{"allow-protected-file-modification":true}
}}
```

**Mirror kimlik doğrulama:** `ip.mirror.*` komutları (`ip.mirror.username`, `ip.mirror.password`, `ip.mirror.server`, `ip.mirror.path`, `ip.mirror.mode` vb.) Protected Mode'da **korumalı** ayarlardır. FTP/SFTP mirror ve MQTT/SOTI Connector yalnızca kimliği doğrulanmış kullanıcı tarafından yapılandırılabildiği için "güvenli" sayılır ve bu yollarla sağlanan dosyalar özel destek gerektirmez. **CAVEAT:** mirror ile çalıştırılan, SGD değiştiren komut script'leri desteklenmez; script'lere Protected Mode komutları gömülmelidir.

---

### 6) Firmware (Printer OS) İndirme Koruması

```
! U1 setvar "device.allow_firmware_downloads" "no"   # varsayılan "yes"
! U1 getvar "device.allow_firmware_downloads"
```
`"no"` iken firmware indirilemez. Planlı bir güncelleme için tek seferlik izin (bir dosya işlenene / reset / power-off olana kadar):
```
{}{"protect":{
  "authentication":{"username":"admin","password":"<password>","type":"basic"},
  "operation":"allow-next-firmware-download"
}}
```
Öneri: `device.allow_firmware_downloads="no"` + Protected Mode açık → ayar da kilitlenir.

---

### 7) TLS / HTTPS / IPPS Zorlama ve Güvensiz Kanalları Kapatma

**Prensip (kılavuz):** Şifreli iletişim doğrulanıp çalışır hale geldikten sonra tüm şifresiz ağ kanallarını kapatın.

**TLS Enable / raw:**
```
! U1 setvar "ip.tls.enable" "on"
! U1 setvar "ip.tls.port" "9143"
```
TLS doğrulama (OpenSSL, kılavuzdaki birebir örnek):
```
echo "~WC" | openssl s_client -connect 10.80.124.159:9143 -quiet
```

**"Disable Unsecure Network Access" — TLS best practice** kapsamında kapatılacaklar (birebir liste):
```
ip.tcp.enable
ip.udp.enable
ip.ftp.enable
ip.lpd.enable
ip.http.enable
ip.snmp.enable
```

**HTTPS:** Port varsayılan **443** (`ip.https.port` ile değiştirilir), `ip.https.enable "on"`. HTTPS çalışınca `ip.http.enable "off"` ile HTTP kapatın.

**IPPS:** `ip.ipp.enable "on"` + **yalnızca IPPS'e zorlama:**
```
! U1 setvar "ip.ipp.mode" "ipps"        # "ipp/ipps" hem güvenli hem güvensize izin verir
```

**Sertifika dosya adları:**
| Kanal | Cert | Key | CA chain |
|---|---|---|---|
| HTTPS | `HTTPS_CERT.NRD` | `HTTPS_KEY.NRD` | `HTTPS_CA.NRD` |
| TLS RAW | `TLSRAW_CERT.NRD` | `TLSRAW_KEY.NRD` | `TLSRAW_CA.NRD` |
| IPPS | `IPP_CERT.NRD` | `IPP_KEY.NRD` | — |
| Weblink | `WEBLINKX_CERT.NRD` | `WEBLINKX_KEY.NRD` | `WEBLINKX_CA.NRD` (+ `_CRL.NRD`) |
| MQTT | `MQTTX_CERT.NRD` | `MQTTX_KEY.NRD` | `MQTTX_CA.NRD` |

Tek dosya kullanılıyorsa `HTTPS_CERT.NRD` / `TLSRAW_CERT.NRD` cert+key'i birlikte taşır. Private key **şifrelenemez**. Link-OS 7.4.2'de sertifika yoksa **self-signed** üretilir; eski sürümler geçerli sertifika ister. HTTPS/TLS/IPPS'in hiçbiri istemci **kimlik doğrulaması yapmaz** — MITM'e karşı **public key pinning** ve `ip.firewall.whitelist_in` önerilir.

**Desteklenen cipher'lar (Link-OS 7.4.2 — Weblink/HTTPS/TLS):**
```
ECDHE-ECDSA-AES256-GCM-SHA384
ECDHE-ECDSA-AES128-GCM-SHA256
ECDHE-ECDSA-AES256-SHA384
ECDHE-ECDSA-AES128-SHA256
ECDHE-RSA-AES256-GCM-SHA384
ECDHE-RSA-AES128-GCM-SHA256
```

---

### 8) Yalnızca SNMPv3

SNMPv3 için önce **Protected Mode açık** olmalıdır. `setup-snmpv3-user` operasyonu ile kullanıcı oluşturulunca SNMPv3 **otomatik etkinleşir**; kullanıcı yoksa **otomatik devre dışı** kalır. **2 kullanıcı**: bir `admin` (read-write) ve bir `monitor` (read-only). Değişiklikler için **network/device reset** gerekir.

Parametreler: `action` (`create`/`update`/`delete`), `access` (`read-write`/`read-only`, varsayılan `read-write`), `username`, `auth-passphrase`, `auth-protocol` (**`SHA`** / `MD5`), `priv-passphrase`, `priv-protocol` (**`AES`** / `DES`). Öneri: `SHA` + `AES`.

Admin kullanıcı oluşturma (birebir yapı):
```
{}{"protect":{
  "authentication":{"username":"admin","password":"<your-strong-password-here>","type":"basic"},
  "operation":"setup-snmpv3-user",
  "setup-snmpv3-user":{
    "action":"create","access":"read-write","username":"<YourSNMPv3AdminName>",
    "auth-passphrase":"<...>","auth-protocol":"SHA",
    "priv-passphrase":"<...>","priv-protocol":"AES"
  }
}}
```
SNMPv3'ü kimlik bilgilerini koruyarak kapatma/açma: `configure-one` → `"snmpv3-enable":"off"` / `"on"`.

**SNMPv1/2c etkileşimi:** SNMPv3 etkinken v1/2c yalnızca **get community read-only** erişimi alır; set community devre dışıdır; v3 MIB'lere v1/2c erişemez. **Protected Mode açıkken protokol sürümünden bağımsız olarak korumalı ayarlara yazma engellenir.** Yanıt kodlarından bazıları: `107` (Protected Mode parolası set edilmeli), `307/308` (auth passphrase kısa/uzun), `319` (User already exists), `321` (User table full), `506` (No SNMPv3 user configured).

---

### 9) Güvenlik Denetimi — Mevcut durumu okuma (getvar)

Bir cihazın güvenlik durumunu okumak için salt-okunur getvar'lar ve `allconfig`:
```
! U1 getvar "device.protected_mode"            # on/off
! U1 getvar "device.protected_mode_allowed"    # yes/no
! U1 getvar "device.advanced_security_mode"    # "advanced" ise ASM açık
! U1 getvar "device.allow_firmware_downloads"  # yes/no
! U1 getvar "ip.ftp.enable"
! U1 getvar "ip.telnet.enable"
! U1 getvar "ip.http.enable"
! U1 getvar "ip.https.enable"
! U1 getvar "ip.lpd.enable"
! U1 getvar "ip.snmp.enable"
! U1 getvar "ip.tcp.enable"
! U1 getvar "ip.udp.enable"
! U1 getvar "ip.port"
! U1 getvar "ip.port_json_config"
! U1 getvar "ip.tls.enable"
! U1 getvar "ip.ipp.mode"
! U1 getvar "ip.firewall.whitelist_in"
! U1 getvar "ip.http.admin_name"
{}{"allconfig":null}                           # tüm korumalı/korumasız ayar listesi
```
Kılavuzun "Confirm" adımı ve **premade "check" admin dosyaları** (Services / Communications / Applications gruplarının "check" varyantları) bu denetimi standartlaştırmak içindir.

---

### 10) Advanced Security Mode (ASM) — "Secure by Default" temeli ve EU RED bağlantısı

Link-OS 7.4.2 ile **Advanced Security Mode (ASM)** eklendi: yazıcıyı hızla "secure by default" duruma sokar ve Protected Mode'u açar. **AB'de satılan yazıcılar bu modda fabrikadan gelir** (EU RED uyumu). SGD `device.advanced_security_mode` bu modda **`"advanced"`** döner. ASM'de Protected Mode açıktır ama güvenlik ayarlarını değiştirmek için parola set edilmelidir.

**ASM'de varsayılan olarak KAPATILAN ayarlar (birebir tablo):**

| SGD | Yeni varsayılan |
|---|---|
| `device.allow_firmware_downloads` | `no` |
| `ip.dhcp.auto_provision` | `off` |
| `ip.ftp.enable` | `off` |
| `ip.http.enable` | `off` |
| `ip.https.enable` | `off` |
| `ip.ipp.mode` | `ipps` (yalnızca IPPS) |
| `ip.lpd.enable` | `off` |
| `ip.pop3.enable` | `off` |
| `ip.smtp.enable` | `off` |
| `ip.snmp.enable` | `off` |
| `ip.tcp.enable` | `off` |
| `ip.udp.enable` | `off` |
| `usb.mirror.enable` | `off` |
| `wlan.enable` | `off` |
| `zbi.enable` | `off` |
| `bluetooth.minimum_security_mode` | `2` (ekransız modeller; ekranlılarda `3`) |
| `ip.http.admin_password` | `""` |
| `display.password.current` | `""` (kullanıcı tanımlamalı) |

**ASM'de açık kalan tek servisler** (kurulum için): `bluetooth.enable`, `internal_wired.enable`, `ip.discovery.enable`, `ip.ipp.enable`, `ip.tls.enable`.

> EU RED (Directive 2014/53/EU, delegated act **EN 18031**) siber güvenlik gereklilikleri **1 Ağustos 2025**'te yürürlüğe girdi. EMEA bölgesine bu tarihten sonra giren Zebra yazıcıları ASM firmware ile gelir. Kurulum sihirbazı: **`zebra.com/asr`** ve **`asr.zpc.zebra.com`** (Zebra Security Control Wizard). *(Bu tarih ve sihirbaz bilgisi ikincil Zebra kaynaklarından; kılavuzun kendisi sadece "AB'de bu modda gelir" der.)*

---

### 11) Weblink, MQTT, Zaman ve Decommissioning

- **Weblink retry:** `weblink.ip.connX.retry_interval_random_max` (X = 1/2) ile rastgele yeniden bağlanma; 0 ise `weblink.ip.connX.retry_interval` kullanılır. `weblink.zebra_connector.enable "on"/"off"`.
- **MQTT retry:** `mqtt.connX.retry_interval_random_max`. Broker CA sağlanmalı (Zebra varsayılan broker CA içermez).
- **Zaman (sertifika geçerliliği için kritik):** `ip.ntp.enable` + `ip.ntp.servers`; NTP yoksa `rtc.time`/`rtc.date` veya `rtc.unix_timestamp` (Unix epoch).
- **Decommissioning (Link-OS 6+):** Tüm kullanıcı verisini/ayarı siler, isteğe bağlı **maksimum 3 pass flash wipe**. **Yalnızca USB (client) portundan** çalışır (Bluetooth/Ethernet'te yok sayılır):
```
~PM<printer serial number>,<number of flash wipe passes (default of 0)>
# örnek:
~PM456c766973
```
Seri numarası eşleşmezse komut yok sayılır. Decommission, yazıcıyı Protected Mode'dan çıkarır (yeniden alınmalı). Unutulan admin parolasını kurtarmanın yoludur.

---

### 12) Filo için Baseline Sıkılaştırma Kontrol Listesi + SGD Script'i

**Kontrol listesi (özet):**
1. Envanter çıkar; her modelin admin yeteneklerini belirle (`Consider`).
2. Güvenli provisioning ağında (segregated) sertifika/parolaları TLS veya USB üzerinden yükle.
3. Gerekmeyen tüm servisleri ve raw portları kapat.
4. TLS/HTTPS/IPPS'i etkinleştir ve doğrula (`openssl s_client ... :9143`), sonra şifresiz kanalları kapat.
5. `ip.firewall.whitelist_in` ile IP allow-list uygula.
6. Admin/web/ön panel parolalarını ata; SNMP kullanılıyorsa **yalnızca SNMPv3 (SHA/AES)**.
7. `device.allow_firmware_downloads="no"` yap.
8. **Protected Mode'u en son** aç (14–128 karakter parola).
9. `getvar` + `{}{"allconfig":null}` ile doğrula (`Confirm`).
10. Emekliye ayırırken `~PM` ile decommission.

**Örnek baseline SGD script (TLS-only, yalnızca kablolu senaryo — ortama göre uyarlayın):**
```
; --- Gereksiz servisleri kapat ---
! U1 setvar "ip.ftp.enable" "off"
! U1 setvar "ip.telnet.enable" "off"      ; telnet oturumu uzerinden GONDERMEYIN
! U1 setvar "ip.http.enable" "off"
! U1 setvar "ip.lpd.enable" "off"
! U1 setvar "ip.smtp.enable" "off"
! U1 setvar "ip.pop3.enable" "off"
! U1 setvar "ip.snmp.enable" "off"        ; SNMP gerekirse SNMPv3 kur, sonra ac
! U1 setvar "ip.udp.enable" "off"
! U1 setvar "ip.tcp.enable" "off"         ; TLS raw kullaniliyorsa
; --- Raw / JSON portlari kapat ---
! U1 setvar "ip.port" "0"
! U1 setvar "ip.port_alternate" "0"
! U1 setvar "ip.port_json_config" "0"
! U1 setvar "ip.port_single_conn" "0"
; --- Guvenli kanallari birak ---
! U1 setvar "ip.https.enable" "on"
! U1 setvar "ip.tls.enable" "on"
! U1 setvar "ip.ipp.enable" "on"
! U1 setvar "ip.ipp.mode" "ipps"
; --- IP allow-list ---
! U1 setvar "ip.firewall.whitelist_in" "10.0.0.10-10.0.0.50"
; --- Radyo / USB / ZBI ---
! U1 setvar "bluetooth.enable" "off"
! U1 setvar "wlan.enable" "off"           ; kablosuz kullanmiyorsan
! U1 setvar "usb.host.lock_out" "on"
! U1 setvar "usb.mirror.enable" "off"
! U1 setvar "zbi.enable" "off"
; --- Firmware kilidi ---
! U1 setvar "device.allow_firmware_downloads" "no"
; --- NTP (sertifika gecerliligi icin) ---
! U1 setvar "ip.ntp.enable" "on"
! U1 setvar "ip.ntp.servers" "10.0.0.1"
```
Ardından JSON ile admin parolası + Protected Mode:
```
{}{"protect":{
  "authentication":{"username":"admin","password":"","type":"basic"},
  "operation":"setup","setup":{"username":"admin","password":"<14-128 char printable ASCII>"}
}}
```
Doğrulama:
```
! U1 getvar "device.protected_mode"
! U1 getvar "device.advanced_security_mode"
{}{"allconfig":null}
```

> **Sıralama uyarısı:** Şifresiz kanalları kapatmadan **önce** TLS/HTTPS'i doğrulayın; Protected Mode'u en son açın. Aksi halde kendinizi cihazdan kilitleyebilirsiniz — kurtarma yalnızca yerel USB portundan mümkündür.

Hazır dosyalar: **`zebra.com/printsecure`** (Services/Communications/Applications/User interface grupları — her biri set/check/default varyantlı). Gönderim: **Printer Setup Utility** (`zebra.com/setup`) veya legacy **Z-Downloader**.


---

## Kaynaklar

- [Link-OS PrintSecure Printer Administration Guide P1099957-12EN (resmi PDF, 1 Aralik 2025)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/printsecure-administration-guide-en.pdf)
- [PrintSecure Administration Files ve premade dosyalar (zebra.com)](https://www.zebra.com/us/en/support-downloads/software/printer-software/printer-administration.html)
- [Best practices for securing enterprise thermal printers (PrintSecure white paper, zebra.com)](https://www.zebra.com/content/dam/zebra_dam/en/white-paper/printsecure-white-paper-en-us.pdf)
- [SGD Network (Wireless) Commands — ip.port, portlar (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands.html)
- [ip.ftp.enable — SGD referansi (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-wireless-ip-ftp-enable.html)
- [ip.https.enable — SGD referansi (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/zpl-pg/r-sgd-wireless-sgd-wireless-commands/r-sgd-ip-https-enable.html)
- [Disabling SNMP, Telnet, and FTP with Commands (Zebra Support Community)](https://supportcommunity.zebra.com/s/article/Disabling-SNMP-Telnet-and-FTP-with-commands?language=en_US)
- [Default IP Ports Used by Zebra Link-OS Printers (Zebra Support 000031643)](https://supportcommunity.zebra.com/s/article/000031643?language=en_US)
- [Set up EU RED Compliant Zebra Printers in the EMEA Region (Zebra Support 000033879)](https://support.zebra.com/article/000033879)
- [Zebra Security Control Wizard (asr.zpc.zebra.com)](https://asr.zpc.zebra.com/index.html)
- [What is EU RED? (zebra.com FAQ)](https://www.zebra.com/us/en/resource-library/faq/what-is-eu-red.html)
- [Security Settings Wizard with EU RED Security Enhancements (docs.zebra.com)](https://docs.zebra.com/us/en/printers/software/znc-android/t-znc-security-settings-wizard-with-eu-red-security-enhancements.html)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 12
>
> **Doğrulanamayan / eksik noktalar:**
>  - ip.telnet.enable icin resmi docs.zebra.com SGD sayfasi WebFetch ile 404 dondu (JS-render sorunu); TCP port 23, varsayilan 'on' ve 'telnet oturumu uzerinden kapatilamaz' bilgisi arama snippet'i + destek makalesiyle dogrulandi, ancak SGD sayfasi metni birebir teyit edilemedi.
>  - EU RED yururluk tarihi (1 Agustos 2025), zebra.com/asr ve asr.zpc.zebra.com sihirbazi ikincil/haber kaynaklarindan; PrintSecure kilavugu yalnizca 'AB yazicilari bu modda gelir' der. EN 18031 delegated act detaylari ayrica dogrulanmali.
>  - Servislerin fabrika varsayilanlari (ASM disi klasik modda ip.ftp.enable/ip.snmp.enable vb. varsayilani) her model/firmware icin degisebilir; kilavuz cogu servis icin acik/kapali varsayilanini net vermez (ip.ipp.mode 'The default value depends on Advanced Security Mode and/or firmware version' der).
>  - Model bazli destek matrisi (Link-OS vs ZebraLink; hangi SGD hangi modelde/firmware'de destekli) yalnizca gercek cihazda 'getvar' ile dogrulanabilir; getvar '?' donerse ozellik desteklenmiyor demektir.
>  - Baseline SGD script'i ornek amaclidir ve gercek bir yazicida calistirilarak (verify) dogrulanmamistir; ortama gore (kablosuz/CPCL/legacy uygulama) uyarlanmali. ip.mirror.* icin ayrintili ozel bir 'auth' SGD yerine kilavuz, mirror config'in Protected Mode'da korumali oldugunu ve kimligi dogrulanmis kullanici gerektirdigini belirtir.
>  - SNMP 'public' community adini degistiren tam SGD adi bu kilavukta verilmemistir (Programming Guide'a yonlendirir); SNMPv1/2c community degisikligi ayrica arastirilmali.
