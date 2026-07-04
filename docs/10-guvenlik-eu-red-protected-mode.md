[← Dökümantasyon indeksi](index.md)

## Güvenlik: EU RED, Protected Mode ve PrintSecure

Bu bölüm, Zebra Link-OS yazıcılarının Avrupa Radio Equipment Directive (RED) siber güvenlik zorunluluğu kapsamında nasıl güvenli hale getirildiğini; kutudan çıkışta zorunlu hale gelen **Protected Mode** ve **Advanced Security Mode (ASM)** davranışını; kimlik doğrulama için kullanılan JSON `protect` komutlarını; ve **PrintSecure Printer Administration Guide** (P1099957-12EN, yayın tarihi 1 December 2025) temelinde servis/protokol sıkılaştırma, SNMPv3, HTTPS/TLS ve 802.1X yapılandırmasını kapsar. Tüm komut, port ve OID değerleri resmi Zebra kaynaklarından birebir alınmıştır.

---

### 1. Yasal çerçeve: EU RED siber güvenlik zorunluluğu

Temel direktif **Radio Equipment Directive 2014/53/EU (RED)**'tir. Siber güvenlik gereksinimleri **Commission Delegated Regulation (EU) 2022/30** ile devreye alınır; bu düzenleme RED **Article 3.3'ün (d), (e) ve (f)** temel gereksinimlerini radyo ekipmanı için zorunlu kılar (kaynak: https://eur-lex.europa.eu/eli/reg_del/2022/30/oj/eng).

| Madde | Koruma hedefi | Harmonize standart |
|-------|---------------|--------------------|
| **Article 3.3 (d)** | Ağ koruması (network protection) — internete bağlanabilen radyo ekipmanı | **EN 18031-1** |
| **Article 3.3 (e)** | Kişisel veri ve gizlilik koruması (personal data & privacy) | **EN 18031-2** |
| **Article 3.3 (f)** | Dolandırıcılığa karşı koruma (protection from fraud) — para/kripto transferi yapabilen ekipman | **EN 18031-3** |

**Tarihler (birebir doğrulanmıştır):**

- Delegated Regulation (EU) 2022/30 yürürlüğe giriş: **1 February 2022** (Resmi Gazete'de **12 January 2022** tarihinde yayımını (**OJ L 7/6**) izleyen 20. gün — Article 3 uyarınca) (kaynak: https://eur-lex.europa.eu/eli/reg_del/2022/30/oj/eng, Article 3).
- Orijinal uygulama tarihi **1 August 2024** idi; **Delegated Regulation (EU) 2023/2444** ile 12 ay ertelenerek uygulama tarihi **1 August 2025** olmuştur (kaynak: https://www.schutzwerk.com/en/compliance/red/).
- Harmonize standartlar **EN 18031-1:2024 / -2:2024 / -3:2024**, EU Resmi Gazetesi'nde **28 January 2025** tarihinde **Commission Implementing Decision (EU) 2025/138** ile harmonize standart olarak listelenmiş / bunlara atıfta bulunulmuştur (kaynak: EUR-Lex OJ L, 2025/138, https://eur-lex.europa.eu/eli/dec_impl/2025/138/oj; https://www.schutzwerk.com/en/compliance/red/).

**Zebra'nın konumu:** Zebra'ya göre "All Zebra products within the scope, placed on the market on or after 1st August 2025, will be compliant with the EU RED Cybersecurity requirements" (kaynak: https://www.zebra.com/ap/en/cpn/eu-red-cybersecurity.html). Piyasaya **1 August 2025 tarihinde veya sonrasında** sürülen yazıcılar Article 3.3 (d), (e) ve (f) ile uyumlu firmware ile gelir; bu tarihten **önce** piyasaya sürülen yazıcılar bu ek gereksinimden etkilenmez ve önceki EU regülasyonlarına uygundur (kaynak: EU RED FAQ, https://www.zebra.com/content/dam/zebra_dam/en_gb/faq/red-cert-printers-faq-end-user-en-gb.pdf).

**Kapsam (Zebra EU RED FAQ):**
- **Kapsamda:** WiFi; RFID w/Ethernet; BT w/Ethernet; BT w/Ethernet Option Cards; BT w/Ethernet Cradles; Smartcard w/Ethernet.
- **Kapsam dışı:** Yalnızca BT ve/veya RFID (WiFi/Ethernet yok); yalnızca USB; yalnızca Ethernet; yalnızca USB/Ethernet cihazlar.
- **Etkilenen aileler:** ZQ300/ZQ500/ZQ600 (mobil); ZD200/ZD400/ZD500/ZD600 (masaüstü); ZT200/ZT400/ZT500/ZT600/ZE500 (endüstriyel); ZC300/ZC350 (kart).
- Standart ZC100/300 kart yazıcıları (yalnızca USB/Ethernet) kapsam dışıdır ve **V201.01.19** firmware ile sevk edilmeye devam eder; Smartcard opsiyonlu modeller yeni firmware gerektirir.
- EU RED, EU dışında da uygulanır: liste **Turkey**, **Switzerland**, **Norway**, **Northern Ireland (UK)**, Montenegro, Albania vb. ülkeleri içerir.

---

### 2. Protected Mode ve Advanced Security Mode (ASM)

**Advanced Security Mode (ASM)** Link-OS **7.4.2** ile tanıtılmıştır ve yazıcıyı hızlıca "secure by default" durumuna alıp Protected Mode'u etkinleştirir. Avrupa Birliği'nde satılan yazıcılar **kutudan çıkışta bu modda** yapılandırılır. Bu modda SGD şu değeri döndürür (kaynak: PrintSecure Guide P1099957-12EN, s.57):

```
! U1 getvar "device.advanced_security_mode"    -> "advanced"
```

ASM'de Protected Mode etkindir, ancak güvenlik ayarlarını değiştirebilmek için önce bir **admin şifresi ayarlanmalıdır**. Protected Mode durumu şu SGD ile sorgulanır:

```
! U1 getvar "device.protected_mode"            -> "on" | "off"
! U1 getvar "device.protected_mode_allowed"    -> "yes" | "no"
```

Varsayılan olarak (ASM dışı) Protected Mode kapalıdır ("By default, Protected Mode is off"); Zebra, yetkisiz/istem dışı ayar değişikliklerini önlemek için etkinleştirilmesini önerir.

**ASM'de varsayılan olarak KAPALI hale getirilen servisler** (kaynak: PrintSecure Guide, s.57):

| SGD | Yeni varsayılan | Not |
|-----|-----------------|-----|
| `device.allow_firmware_downloads` | `no` | Firmware indirme varsayılan kapalı |
| `ip.dhcp.auto_provision` | `off` | |
| `ip.ftp.enable` | `off` | |
| `ip.http.enable` | `off` | |
| `ip.https.enable` | `off` | |
| `ip.ipp.mode` | `ipps` | Yalnızca IPPS'e izin |
| `ip.lpd.enable` | `off` | |
| `ip.pop3.enable` | `off` | |
| `ip.smtp.enable` | `off` | |
| `ip.snmp.enable` | `off` | |
| `ip.tcp.enable` | `off` | Raw TCP varsayılan kapalı |
| `ip.udp.enable` | `off` | |
| `usb.mirror.enable` | `off` | Mass storage ile yapılandırmayı engeller |
| `wlan.enable` | `off` | |
| `zbi.enable` | `off` | |
| `bluetooth.minimum_security_mode` | `2` | Ekransız modeller; ekranlılar için varsayılan `3` |
| `ip.http.admin_password` | `""` | |
| `display.password.current` | `""` | Ön panel PIN'i kullanıcı tarafından tanımlanmalı |

**ASM'de varsayılan olarak AÇIK kalan (kurulum için gerekli) servisler:**

| SGD | Varsayılan | Not |
|-----|------------|-----|
| `bluetooth.enable` | `on` | Bluetooth arayüzü |
| `internal_wired.enable` | `on` | Ethernet arayüzü |
| `ip.discovery.enable` | `on` | Ağda keşif |
| `ip.ipp.enable` | `on` | Şifreli kanal (IPPS) |
| `ip.tls.enable` | `on` | Şifreli kanal (TLS) |

**Protected Mode ne kilitler?** Genel kural: **ağ ve güvenlik yapılandırmasıyla ilgili ayarlar korunur (protected)**, baskı ayarları (ör. darkness) korunmaz. Protected Mode açıkken korunan bir ayar yalnızca kimlik doğrulamalı bir `protect`/`set` komutu içinde değiştirilebilir; herhangi bir uygulama veya kaynaktan gönderilen yetkisiz değişiklikler **reddedilir**. Korunan ayarların tam listesi `{}{"allconfig":null}` ile alınır (kaynak: PrintSecure Guide, s.61).

---

### 3. Protected Mode ile kimlik doğrulama — JSON `protect` komutları

Protected Mode açıkken bir yönetim aracının **kimlik doğrulaması JSON-formatlı `protect` komutları** ile yapılır. Her komut bir `authentication` bloğu (yalnızca `admin` kullanıcısı ve `basic` tip desteklenir), bir `operation` tipi ve isteğe bağlı operasyon verisi içerir. Şifre hassas olduğundan bu komutların **güvenli bir kanal veya ayrı bir provisioning ağı üzerinden** gönderilmesi önerilir (kaynak: PrintSecure Guide, s.59-63).

Genel komut biçimi:

```json
{}{
  "protect":{
    "authentication":{ "username":"admin", "password":"<password>", "type":"basic" },
    "operation":"<operation type>"
  }
}
```

**Admin şifresi ayarlama (ilk kurulum — şifre henüz boş):**

```json
{}{
  "protect":{
    "authentication":{ "username":"admin", "password":"", "type":"basic" },
    "operation":"setup",
    "setup":{ "username":"admin", "password":"<new password>" }
  }
}
```

> Şifre kuralı: `<new password>` **14 ile 128 byte arası**, yalnızca **yazdırılabilir ASCII karakterler (0x20–0x7E)**. Başarılı yanıt: `{}{"protect":{"status":0,"operation":"setup"}}`. Non-zero `status` hata anlamına gelir.

**Korunan bir ayarı değiştirme (`set`):**

```json
{}{
  "protect":{
    "authentication":{ "username":"admin", "password":"<password>", "type":"basic" },
    "operation":"set",
    "set":{ "wlan.essid":"125", "usb.host.lock_out":"true" }
  }
}
```

**Protected Mode'u devre dışı bırakma / geri açma (`configure-one`):** (`no` = kapat, `yes` = aç). Şifreyi yapılandırılmış bırakmak önerilir ki bir saldırgan Protected Mode'u yeniden etkinleştiremesin.

```json
{}{
  "protect":{
    "authentication":{ "username":"admin", "password":"<password>", "type":"basic" },
    "operation":"configure-one",
    "configure-one":{ "protected-mode-allowed":"no" }
  }
}
```

Diğer operasyonlar: `setup-snmpv3-user` (bkz. Bölüm 6), `allow-next-firmware-download` (bkz. Bölüm 8).

---

### 4. Advanced Security Wizard (asr.zpc.zebra.com) ve Security Settings Wizard

Zebra, kurulumu kolaylaştırmak için iki yol sunar:

- **Web tabanlı Security Control / Advanced Security Wizard:** `zebra.com/asr` (yönlendirme: https://asr.zpc.zebra.com/index.html). Bu sihirbaz Protected Mode kurulumu boyunca yönlendirir, bir yapılandırma dosyası oluşturur ve bu dosyayı yazıcıya gönderilecek şekilde hazırlar (kaynak: https://www.zebra.com/ap/en/cpn/eu-red-cybersecurity.html). PrintSecure Administration Guide de `zebra.com/asr` üzerinde barındırılır (kaynak: EU RED FAQ, soru 12).
- **Zebra Network Connect (ZNC) — Security Settings Wizard:** USB ile bağlı mobil cihaz üzerinden çalışır (kaynak: https://docs.zebra.com/us/en/printers/software/znc-android/t-znc-security-settings-wizard-with-eu-red-security-enhancements/t-znc-security-setup-wizard.html).

Sihirbaz adımları: USB bağlantısını doğrula (Status "Ready", Connection "USB") → **Security Settings Wizard** → "Adjust Settings" → "Begin Security Settings Wizard" → **Protected Mode şifresi oluştur** → Protected Mode'u aç/kapat seç → ek güvenlik ayarlarını yapılandır → "Apply Settings".

- **Şifre kuralı:** "Passwords must be a minimum of 14 characters and may include alphanumeric or special characters."
- **Yapılandırılabilen (varsayılan kapalı) özellikler:** Front Panel PIN Code, Firmware Updates, TCP/IP Raw Ports, USB Mirror, WLAN, FTP, SNMP v1/v2, ZBI, LPD, Printer Web Pages access, Webpage passwords.
- Ayarlar isteğe bağlı olarak dosyaya kaydedilebilir ("Save settings to file"). **Zebra Setup Utilities aynı anda tek yazıcıyı** destekler; filo dağıtımı için PPME ve MDM/EMM entegrasyonları geliştirme aşamasındadır (kaynak: EU RED FAQ, soru 15). Çoğu komut modelden bağımsızdır; ön panel PIN komutları ekransız modellerde yok sayılır (soru 16).

> **Unutulan şifre:** Protected Mode admin şifresi kurtarılamaz. Yazıcı fabrika ayarına döndürülebilir / decommission edilebilir, ancak şifre yeniden ayarlanmalıdır (kaynak: EU RED FAQ, soru 13; https://docs.zebra.com/us/en/printers/software/znc-android/t-znc-security-settings-wizard-with-eu-red-security-enhancements.html).

---

### 5. PrintSecure: kullanılmayan servisleri/protokolleri kapatma (SGD + port tablosu)

PrintSecure yaklaşımı: kullanmadığınız her servisi kapatarak saldırı yüzeyini azaltın. Her servis bir SGD ile kontrol edilir; `setvar` ile açılıp kapatılır, `getvar` ile doğrulanır. Örnek: `! U1 setvar "ip.ftp.enable" "off"` (kaynak: PrintSecure Guide, s.15-25).

| Servis | Port | SGD (enable) | Notlar |
|--------|------|--------------|--------|
| HTTP | TCP **80** | `ip.http.enable` `"on"/"off"` | İç web sayfaları; kapalıyken POST-to-URL devre dışı |
| HTTPS | TCP **443** | `ip.https.enable` `"on"/"off"` | Şifreli web sayfaları |
| FTP | TCP **21** | `ip.ftp.enable` `"on"/"off"` | Dosya yerleştirme/baskı; genelde kapatılabilir |
| LPD | TCP **515** | `ip.lpd.enable` `"on"/"off"` | Unix/Linux/Mac baskı |
| SMTP | TCP **25** | `ip.smtp.enable` `"on"/"off"` | E-posta gövdesinden baskı |
| SNMP | UDP **161** | `ip.snmp.enable` `"on"/"off"` | Bkz. Bölüm 6 |
| POP3 | — | `ip.pop3.enable` `"on"/"off"` | Posta kutusundan komut çalıştırma |
| NTP | — | `ip.ntp.enable` `"on"/"off"` | Zaman senkronizasyonu (sertifika geçerliliği için önemli) |
| UDP (parser) | `ip.port` | `ip.udp.enable` `"on"/"off"` | Bağlantısız komut kanalı |
| TCP (parser) | bkz. altta | `ip.tcp.enable` `"on"/"off"` | Bağlantılı komut kanalı |
| IPP/IPPS | — | `ip.ipp.enable`; `ip.ipp.mode` `"ipps"` | ASM'de yalnızca `ipps` |
| TLS (parser) | **9143 / 9243** | `ip.tls.enable` `"on"/"off"` | Bkz. Bölüm 7 |

**TCP raw ve JSON portları** (kaynak: PrintSecure Guide, s.20 ve s.95):

| Amaç | Varsayılan port | SGD | Not |
|------|-----------------|-----|-----|
| Raw TCP (parser) | **9100** | `ip.port` | `"0"` portu devre dışı bırakır |
| Raw TCP alternatif | **6101** | `ip.port_alternate` | İkinci şifresiz raw port |
| JSON config (şifresiz) | **9200** | `ip.port_json_config` | Yalnızca yapılandırma, baskı yok |
| Tek bağlantı (single conn) | **9300** | `ip.port_single_conn` | `ip.port` gibi ama tek bağlantı |
| TLS raw (şifreli) | **9143** | `ip.tls.port` | Bkz. Bölüm 7 |
| TLS JSON (şifreli) | **9243** | `ip.tls.port_json_config` | |

> **Not:** Raw TCP, Link-OS **7.4.2**'de varsayılan olarak kapalıdır ("TCP Raw is disabled by default in Link-OS 7.4.2"). Örnek: `! U1 setvar "ip.port" "9100"` / `! U1 setvar "ip.port" "0"` (devre dışı).

---

### 6. SNMP: v1/v2c sıkılaştırma, SNMPv3 ve Zebra OID

SNMP servisi **UDP port 161** üzerinde çalışır ve varsayılan olarak **`public`** community adını kullanır; kullanılacaksa bu ad mutlaka değiştirilmelidir (kaynak: PrintSecure Guide, s.22). Zebra, temel printer MIB'ine ek olarak Zebra'ya özel ayarları içeren **private MIB (`ZEBRA-QL-MIB`)** sunar.

**Zebra SNMP kimlikleri:**

| Öğe | Değer | Not |
|-----|-------|-----|
| IANA Enterprise Number | **10642** | Zebra Technologies Corporation |
| Zebra enterprise OID | **1.3.6.1.4.1.10642** | `iso.identified-organization.dod.internet.private.enterprise.10642` |
| Link-OS yazıcı `sysObjectID.0` | **1.3.6.1.4.1.10642.1.1** | (kaynak: https://oid-base.com/get/1.3.6.1.4.1.10642) |
| Private MIB adı | `ZEBRA-QL-MIB` | (kaynak: http://www.oidview.com/mibs/10642/md-10642-1.html) |

**SNMPv3 yapılandırma (kaynak: PrintSecure Guide, s.63-64; https://support.zebra.com/article/000031511):**

- SNMPv3 kullanmadan önce **Protected Mode etkin olmalıdır**.
- `setup-snmpv3-user` operasyonu ile kullanıcı oluşturulur; **bir kullanıcı oluşturulunca SNMPv3 otomatik etkinleşir**, hiç kullanıcı yoksa otomatik devre dışı kalır.
- **2 kullanıcı** desteklenir: bir **admin** (`read-write`) ve bir **monitor** (`read-only`). Kullanıcı adını/erişim düzeyini değiştirmek için kullanıcı silinip yeniden oluşturulmalıdır.
- Değişikliklerin etkili olması için **ağ veya cihaz reset** gerekir.

Parametreler: `action` = `create|update|delete`; `access` = `read-write|read-only`; `auth-protocol` = **`SHA` | `MD5`**; `priv-protocol` = **`AES` | `DES`**; `auth-passphrase`, `priv-passphrase`.

```json
{}{
  "protect":{
    "authentication":{ "username":"admin", "password":"<password>", "type":"basic" },
    "operation":"setup-snmpv3-user",
    "setup-snmpv3-user":{
      "action":"create",
      "access":"read-write",
      "username":"<YourSNMPv3AdminName>",
      "auth-passphrase":"<strong-auth-passphrase>",
      "auth-protocol":"SHA",
      "priv-passphrase":"<strong-priv-passphrase>",
      "priv-protocol":"AES"
    }
  }
}
```

---

### 7. Şifreli iletişim: HTTPS, IPPS, TLS ve sertifikalar

- **HTTPS:** port **443**, `ip.https.enable`. TLS doğrulandıktan sonra HTTP'yi kapatın (`ip.http.enable "off"`). Sertifika dosyaları: `HTTPS_CERT.NRD` (+ ayrı anahtar için `HTTPS_KEY.NRD`).
- **TLS raw kanal:** parser için **port 9143** (`ip.tls.port`), JSON için **port 9243** (`ip.tls.port_json_config`); `ip.tls.enable "on"`. Sertifika dosyaları: `TLSRAW_CERT.NRD`, `TLSRAW_KEY.NRD` (şifrelenemez), `TLSRAW_CA.NRD`.
- **Self-signed sertifika (Link-OS 7.4.2 ile yeni):** Kullanıcı sertifikası yoksa yazıcı TLS/HTTPS/IPPS için otomatik self-signed sertifika üretir. Common Name (CN): `<printer-model>-<device.unique_id>` (ör. `ZD621-D9J201600770`), Organization: Zebra Technologies, Country: US.
- **MITM koruması:** TLS raw sunucusu istemciyi kimlik doğrulamaz; istemci **public key pinning** ile yazıcının kimliğini doğrulamalıdır. Ayrıca yalnızca belirli host IP'lerine izin vermek için `ip.firewall.whitelist_in` kullanılabilir.

TLS bağlantısını doğrulama (birebir, s.96):

```
echo "~WC" | openssl s_client - connect 10.80.124.159:9143 -quiet
```

---

### 8. 802.1X (kablolu) ve WLAN kimlik doğrulaması

Kablolu **802.1X over LAN**, `internal_wired.8021x` SGD dalı ile yapılandırılır; değişiklikler reset sonrası etkin olur. Desteklenen güvenlik: **`peap`, `eap-tls`, `eap-ttls`** (`eap-tls` istemci sertifikası gerektirir ve daha güçlü karşılıklı kimlik doğrulama sağlar) (kaynak: PrintSecure Guide, s.86; https://support.zebra.com/article/000028586).

| Ayar | SGD |
|------|-----|
| Güvenlik yöntemi | `internal_wired.8021x.security` |
| Kullanıcı adı | `internal_wired.8021x.username` |
| Özel anahtar parolası | `internal_wired.8021x.private_key_password` |
| Şifre | `internal_wired.8021x.password` |
| PEAP anon. kimlik | `internal_wired.8021x.peap.anonymous_identity` |

Kablolu sertifika dosyaları (önek `WIRED`): `WIRED_CERT.NRD` (sertifika), `WIRED_KEY.NRD` (özel anahtar, opsiyonel şifreli), `WIRED_CA.NRD` (RADIUS sunucu doğrulaması için CA). Desteklenen formatlar: **PEM, DER, P12**.

WLAN için karşılık gelen dal `wlan.8021x` (ör. `wlan.8021x.enable`, `wlan.8021x.authentication`, `wlan.8021x.eap.username`, `wlan.8021x.peap.validate_server_certificate`). WLAN'ı tamamen kapatmak: `wlan.enable "off"`.

---

### 9. Firmware indirme koruması ve Printer OS

Link-OS 6 ile gelen `device.allow_firmware_downloads` SGD'si firmware sürümünün değiştirilmesini engeller. **Öneri:** bu ayarı `"no"` yapıp Protected Mode'u etkinleştirin; böylece ayar admin izni olmadan değiştirilemez (kaynak: PrintSecure Guide, s.14, 71).

```
! U1 setvar "device.allow_firmware_downloads" "no"
! U1 getvar "device.allow_firmware_downloads"   -> "yes" | "no"
```

Yükseltme gerektiğinde en güvenli yöntem, Protected Mode operasyonu **`allow-next-firmware-download`**'dur: yalnızca bir sonraki firmware dosyasını kabul eder, işlem bittikten (veya reset/kapanma) sonra tekrar engellemeye döner.

```json
{}{
  "protect":{
    "authentication":{ "username":"admin", "password":"<password>", "type":"basic" },
    "operation":"allow-next-firmware-download"
  }
}
```

> **Forced Download Mode:** Yalnızca USB üzerinden, bozuk OS kurtarma içindir ve Protected Mode komutlarını desteklemez. Protected Mode açık ve `device.allow_firmware_downloads = "no"` iken Forced Download yine de yeni OS yüklemeye izin verir; ancak bu durumda **decommission** yapılır — tüm kullanıcı verisi, yapılandırma, ağ kimlik bilgileri ve Protected Mode şifresi silinir.

---

### 10. Bluetooth güvenliği (özet)

- `bluetooth.enable` `"on"/"off"`; `bluetooth.discoverable` **Link-OS 6'dan itibaren varsayılan `off`** (FEED tuşu 5 sn basılı tutularak keşif/eşleşme etkinleşir).
- `bluetooth.minimum_security_mode`: `1` (güvenlik yok), `2` (şifreleme), `3` (şifreleme+kimlik doğrulama, legacy pairing açık), `4` (SSP zorunlu, Numeric Comparison). Ekranlı modeller için varsayılan Link-OS 6'da **1→3**; ekransız modeller için Link-OS 7.4.2'de **1→2** değişti.
- Çift modlu yazıcılarda BTLE'yi kapatmak: `bluetooth.le.controller_mode "classic"`.

---

### 11. Decommissioning (hizmetten çıkarma)

Link-OS 6'dan itibaren tüm kullanıcı verisi ve ayarlar silinebilir, flash **en fazla 3 geçişle** üzerine yazılabilir. Unutulan Protected Mode şifresini kurtarmanın da yoludur. Komut yalnızca **USB (client)** portundan kabul edilir; başka porttan (Bluetooth/Ethernet) gelirse yok sayılır (kaynak: PrintSecure Guide, s.100):

```
~PM<printer serial number>,<number of flash wipe passes (default 0)><CR>
```

Örnek: `~PM456c766973`. Seri numarası eşleşmezse komut yok sayılır. Decommission yazıcıyı Protected Mode'dan çıkarır; sonrasında yeniden güvenli şekilde provisioning gerekir.

---

### 12. Yazıcı filosu için güvenlik en iyi uygulamaları

PrintSecure "Common Sense Best Practices" (s.7) ve "Secure by Default" bölümlerine göre bir filoda uygulanması önerilenler:

1. **Envanter (Census → Consider → Configure → Confirm):** Hangi modellere sahipsiniz, hangi admin yetenekleri var; ayarları gönderin ve doğrulayın.
2. Şifreli ve kimlik doğrulamalı bağlantılar kullanın; cihazları doğrudan İnternet'e bağlamayın, iç ağ/firewall arkasında tutun.
3. Erişim şifrelerini, anahtarları ve kimlik bilgilerini **düzenli olarak rotasyona** alın.
4. Varsayılanları değiştirin: User Interface Password ve admin kimlik doğrulamasını kullanın; **kullanılmayan tüm servisleri kapatarak** saldırı yüzeyini küçültün.
5. Filo genelinde ayar güncellemek için bir **uzaktan yönetim sistemi** (PPME / MDM / EMM) kullanın.
6. Planlı güncellemeleri yalnızca bilmesi gerekenlere bildirerek bilgi ifşasını sınırlayın.
7. Kayıp cihazları sürekli izleyin; ortamdan çıkmış olabilecek cihazın kimlik bilgilerini geri çekin.
8. Uzun servis ömrü boyunca düzenli, **bütünlüğü doğrulanmış** güncelleme alabilen cihazlar seçin.
9. Emeklilik/decommission süreci planlayın: hassas veri ve kullanıcı hesaplarını/kimlik bilgilerini silin.
10. Cihaz yaşam döngüsünün her aşamasında **Confidentiality, Integrity, Availability (CIA)** modelini gözetin.

Ek uygulama önerileri: Protected Mode'u sürekli açık tutun; `device.allow_firmware_downloads "no"`; SNMPv3'e geçin ve `public` community'yi kaldırın; HTTP/FTP/LPD/POP3/SMTP gibi kullanılmayanları kapatıp HTTPS/IPPS/TLS ile şifreli kanallara geçin; sertifikaları benzersiz cihaz sertifikaları olarak dağıtın ve public key pinning uygulayın.

---

## Kaynaklar

- [Commission Delegated Regulation (EU) 2022/30 (Article 3 — entry into force)](https://eur-lex.europa.eu/eli/reg_del/2022/30/oj/eng)
- [Commission Implementing Decision (EU) 2025/138 (EN 18031 harmonized standards, OJ 28 Jan 2025)](https://eur-lex.europa.eu/eli/dec_impl/2025/138/oj)
- [SchutzWerk — RED Cybersecurity compliance (dates, deferral to 1 Aug 2025)](https://www.schutzwerk.com/en/compliance/red/)
- [Zebra — EU RED Cybersecurity](https://www.zebra.com/ap/en/cpn/eu-red-cybersecurity.html)
- [Zebra — EU RED Certified Printers FAQ (End User, en-GB)](https://www.zebra.com/content/dam/zebra_dam/en_gb/faq/red-cert-printers-faq-end-user-en-gb.pdf)
- [Zebra Network Connect (ZNC) — Security Settings Wizard with EU RED enhancements](https://docs.zebra.com/us/en/printers/software/znc-android/t-znc-security-settings-wizard-with-eu-red-security-enhancements/t-znc-security-setup-wizard.html)
- [Zebra Advanced Security Wizard / PrintSecure host (asr.zpc.zebra.com)](https://asr.zpc.zebra.com/index.html)
- [OID-Base — Zebra enterprise OID 1.3.6.1.4.1.10642](https://oid-base.com/get/1.3.6.1.4.1.10642)
- [OIDView — ZEBRA-QL-MIB (enterprise 10642)](http://www.oidview.com/mibs/10642/md-10642-1.html)
- [Zebra Support — SNMPv3 configuration (article 000031511)](https://support.zebra.com/article/000031511)
- [Zebra Support — 802.1X configuration (article 000028586)](https://support.zebra.com/article/000028586)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 11
>
> **Doğrulanamayan / eksik noktalar:**
>  - PrintSecure Printer Administration Guide (P1099957-12EN) doğrudan çevrimiçi bir URL ile değil, yalnızca sayfa numaralarıyla atıfta bulunulmuştur (zebra.com/asr üzerinde barındırılır); belge içi teknik değerler (port/SGD/OID) doğrulayıcı tarafından itiraz edilmediği için birebir korunmuştur ancak bağımsız olarak yeniden doğrulanmamıştır.
>  - Doğrulayıcı yalnızca 1. Bölümdeki iki hukuki tarihe itiraz etti; diğer bölümlerdeki (2-12) teknik iddialar bu görevde yeniden doğrulanmadı, orijinaldeki haliyle bırakıldı.
