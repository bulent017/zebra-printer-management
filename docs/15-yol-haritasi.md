[← Dökümantasyon indeksi](index.md)

# Önerilen Uygulama Yol Haritası (Seçeneklerle)

> **Bu belge bir dayatma değil, bir öneridir.** Aşağıdaki plan, tanımlı bir senaryo (bkz. Kapsam) için *önerilen* bir yaklaşımdır; tek geçerli yol değildir. Kanal seçimleri ve fazlar, kendi koşullarınıza (cihaz modeli, ağ topolojisi, güvenlik gereksinimi, bütçe) göre değiştirilebilir. Yönetimde *neyin mümkün olduğu* için bilgi/referans bölümlerine (docs 01–13, 17–26), farklı mimari seçeneklerinin karşılaştırması için [27. bölüme](27-mimari-kararlar-ve-yol-haritasi-guncelleme.md) bakınız.
>
> **Kapsam:** ~432 adet Zebra **ZQ630 Plus** (mobil, WiFi bağlı, Link-OS) yazıcının mağaza ağlarında merkezi yönetimi.
> **Hedef:** Rakip "Spooler" ürününün işlevlerini karşılayıp güvenlik açıklarını kapatan, EU RED / Protected Mode geleceğine bugünden uyumlu, sıfırdan kurulacak bir platform.
> **Kritik başlangıç notu:** ZQ630 Plus **mobil** bir yazıcıdır. Bu iki tasarım kararını zorunlu kılar: (1) birincil ham baskı portu **6101**'dir (`ip.port_alternate`), 9100 değil — yönetim komutları için 9100 de açıktır ama baskı yolunu 6101 üzerinden kurgulayın; (2) **pil telemetrisi** (`power.*`) birinci sınıf bir izleme ekseni olmalıdır, masaüstü/endüstriyel yazıcılarda olmayan bir gereksinimdir.

---

## 1. Mimari Genel Bakış

Yazıcıya erişimin **tek bir kanal** üzerinden değil, işleve göre ayrılmış çok kanallı bir modelle yapılması esastır. Her kanalın güçlü/zayıf yönü farklıdır; güvenli tasarım "kullanılmayanı kapat, kalanı şifrele" ilkesine dayanır.

### Kanallar ve Rolleri

| Kanal | Port/Protokol | Rolü | Güvenli varyant |
|---|---|---|---|
| **SNMP** | UDP 161 (sorgu), UDP 162 (trap) | Envanter, keşif doğrulama, durum/hata izleme, alarm alma | **SNMPv3** (auth SHA + priv AES) |
| **Keşif (Discovery)** | UDP 4201 | Ağda Zebra cihazlarını bulma (unicast/broadcast/multicast) | Perimeter'da sınırlı; SNMP ile doğrula |
| **Ham TCP (raw)** | TCP **6101** (mobil birincil), 9100 (yönetim) | ZPL/CPCL/SGD komut gönderimi, durum sorgu (~HS/~HQES) | **TLS 9143** (`ip.tls.port`) |
| **JSON Config** | TCP 9200 | Yalnızca JSON-SGD; getvar/setvar/do, yapılandırma okuma/yazma | **TLS 9243** (`ip.tls.port_json_config`) |
| **FTP / Mirror** | TCP 21 | Firmware ve dosya dağıtımı (Mirror `/appl` mekanizması) | **Kapatılacak** — yerine 9100/TLS veya Weblink |
| **Weblink / Cloud Connect** | Outbound HTTPS + WebSocket (443 / PPME 8443) | NAT/firewall arkası cihazlar için buluttan yönetim; inbound port gerektirmez | Doğası gereği TLS; RFC 6455, yalnız Binary frame |
| **HTTP/HTTPS Web Admin** | 80 / 443 | Cihaz üstü web yönetim arayüzü | HTTP kapat, yalnız **HTTPS 443** |
| **Android / Bluetooth** | SPP (Classic) + BLE (GATT) | Saha ilk-kurulum, WiFi provizyon, çevrimdışı/yerel müdahale | SSP zorunlu; BLE min_security; EU RED ilk kurulum USB |
| **IPP/IPPS** | 631 | Standart baskı (Link-OS 7.4+); ASM'de açık kalan tek baskı kanalı | **IPPS** (TLS) tercih |

### Yetenek → Kanal Karar Matrisi

| Yetenek | Birincil kanal | Yedek/alternatif | Neden |
|---|---|---|---|
| Cihaz keşfi | UDP 4201 + SNMP 161 | Weblink ters keşif (bulut) | Ping tek başına yetersiz; sysObjectID `...10642.*` ile doğrula |
| Envanter (seri, model, FW) | SNMP GET (OID `10642.*`) | SGD getvar (`appl.name`, `device.friendly_name`) 9200 | SNMP toplu/hafif; SGD detaylı |
| Durum/hata izleme | SNMP `hrPrinterDetectedErrorState` polling + trap | `~HQES` / `zpl.system_status` 6101 | Bit maskesi ile media/head/cutter durumları |
| **Pil izleme (mobil)** | SGD `power.*` (9200/9200-TLS) | `~HB` (head/battery voltage) | Sadece mobilde var; SNMP'de standart karşılığı yok |
| Alarm/olay (push) | SNMP trap (162) `alerts.add` | Weblink/MQTT `alerts.destinations` | Cihaz kendi olayını gönderir; polling'i azaltır |
| Konfig okuma/yazma | JSON-SGD 9200 (TLS 9243) | ZPL 6101/9100 (`^JUS` kalıcı) | JSON yapısal ve script'lenebilir |
| Baskı/format testi | Raw 6101 (ZPL) | IPPS 631 | Mobilde birincil baskı portu 6101 |
| Firmware güncelleme | Raw 9100/TLS 9143 doğrudan `.zpl` | FTP Mirror (`/appl`) veya Weblink | FTP'yi emekliye ayır |
| Uzaktan bulut yönetimi | Weblink → PPME | VisibilityIQ / SOTI Connect | Inbound port yok, NAT dostu |
| İlk kurulum / provizyon | Bluetooth (Nucleus Connector) | USB (EU RED zorunlu) | Sahada WiFi PSK'yı BLE/USB ile güvenli aktar |

---

## 2. Aşamalı Uygulama Planı

Her faz **çalışan bir dilim** üretir (yatay değil dikey kesit). Faz 0-2 rakip Spooler'ın çekirdeğini güvenli biçimde karşılar; Faz 5-6 rakibin yapamadığını yapar.

### Faz 0 — Keşif ve Ortam Hazırlığı
- **Amaç:** Sahadaki 432 cihazın gerçek envanterini, firmware branch'lerini ve ağ topolojisini çıkarmak; hangi cihazların EU RED / ASM kapsamında geleceğini tespit etmek.
- **Yapılacaklar:**
  - Her mağaza subnet'inde UDP 4201 keşif + SNMP walk (`snmpwalk 1.3.6.1.4.1.10642`).
  - `sysObjectID` (`1.3.6.1.2.1.1.2.0`) ile Zebra doğrulama; `...10642.*` = kesin Zebra, `...683.*` = legacy ZebraNet.
  - Perimeter/firewall'da UDP 4201 ve UDP 161'in **çift yönlü** açık olduğunu doğrula (kritik; ping yetmez).
  - Firmware sürümlerini topla (`appl.name`, format `V##.##.#Z`); ZQ630 Plus branch'ini kayıt altına al.
- **Komut/protokol:** UDP 4201, SNMP GET/WALK (v1/v2c geçici), `getvar "appl.name"`.
- **Çıktı/başarı ölçütü:** 432 cihazın ≥%98'i keşfedilmiş, seri/model/FW/IP/MAC/mağaza eşlemesi tablolanmış bir baz-envanter CSV/DB kaydı.

### Faz 1 — Envanter Veritabanı
- **Amaç:** Keşfi kalıcı, sorgulanabilir bir envantere dönüştürmek; değişiklik takibi (drift) altyapısını kurmak.
- **Yapılacaklar:**
  - MSSQL şeması: `Printer` (serial, model, fw_branch, fw_version, mac, ip, store_id, last_seen), `PrinterAttribute` (SGD adı/değer geçmişi), `FirmwareCatalog`.
  - Seri numarasını SNMP OID ile al — **model bağımlı**: yeni Link-OS `10642.1.9.0`, eski model `10642.200.19.28.0`; bilinmeyende önce `snmpwalk 10642`.
  - Nightly reconcile job: SNMP + `getvar` ile alanları tazele, drift'i işaretle.
- **Komut/protokol:** SNMP GET (`10642.1.4.0`/`10642.1.9.0` seri), JSON-SGD `getSettingsValues`.
- **Çıktı/başarı ölçütü:** Tüm cihazlar DB'de; `last_seen` < 24 saat olan cihaz oranı ölçülüyor; firmware dağılımı raporlanabiliyor.

### Faz 2 — İzleme ve Alarm
- **Amaç:** Rakibin "SNMP + Ping durum" işlevini güvenli ve zengin biçimde karşılamak; mobil-özel pil izlemeyi eklemek.
- **Yapılacaklar:**
  - **Poll:** `hrPrinterDetectedErrorState` (`1.3.6.1.2.1.25.3.5.1.2`, bit maskesi: 0=lowPaper,1=noPaper,4=doorOpen,5=jammed,6=offline), `hrPrinterStatus`, `hrDeviceStatus`.
  - **Push:** cihaz üstünde `alerts.add` ile SNMP trap hedefi tanımla (port 162); ör. media out / head open / battery low olaylarını platforma yollat. `^SX` destination `F=SNMP trap`.
  - **Pil (mobil kritik):** `power.percent_health`, `power.cycle_count`, `power.remaining_capacity`, `power.temperature`. ZQ600 Plus eşiği: <300 çevrim **Good**, 300–599 **Replace**, ≥600 **Poor** → proaktif pil değişim uyarısı.
  - **Derin durum:** ihtiyaçta `~HQES` / `zpl.system_status` (nibble bitleri: 1=media out, 2=ribbon out, 4=head open, 8=cutter fault).
  - Sağlıklı polling: 432 cihaz için jitter'lı zamanlama, SNMP bulk, backoff.
- **Komut/protokol:** SNMP polling 161 + trap 162, SGD `power.*` / `~HQES` 6101.
- **Çıktı/başarı ölçütü:** Ortalama olay tespit gecikmesi < 60 sn; kâğıt-bitti/kafa-açık/offline/pil-bozuk için otomatik alarm; false-positive oranı ölçülüyor. Rakibin "ping = online" yaklaşımından daha isabetli online tespiti.

### Faz 3 — Komut ve Konfigürasyon
- **Amaç:** Güvenli, idempotent, kuyruk tabanlı uzaktan yapılandırma (rakibin komut kuyruğu eşdeğeri, TLS'li).
- **Yapılacaklar:**
  - **Komut kuyruğu:** her komut için hedef, gövde, retry, timeout, sonuç doğrulama (setvar → getvar ile teyit).
  - Sık ayarlar: koyuluk `print.tone` (`"0.0"`–`"30.0"`, vars. `"4.0"`; ZPL `~SD`/`^MD`), hız `media.speed` (**model/çözünürlük bağımlı** — düz 2–12 varsayma; `"up"`/`"down"` bir adım değiştirir), yazıcı adı `^KN`, WiFi.
  - **Kalıcılaştırma:** ZPL `^JUS` (kaydet), gerekirse `^JUR` geri al; `^JUN`/`^JUA` fabrika-ağ resetleri kontrollü.
  - JSON-SGD tercih (yapısal); `! U1 setvar "attribute" "value"` küçük harf, CR/LF ile sonlanır, ZPL'den ayrı dosya.
  - Toplu (fleet) profil uygulama: mağaza/rol bazlı ayar şablonları, drift düzeltme.
- **Komut/protokol:** JSON-SGD 9200→**TLS 9243**, ZPL raw 6101→**TLS 9143**.
- **Çıktı/başarı ölçütü:** Komut başarı/teyit oranı ≥%99; her setvar sonrası getvar ile doğrulanmış; kuyruk yeniden denemeli ve idempotent; profil sapması otomatik raporlanıyor.

### Faz 4 — Firmware Yönetimi
- **Amaç:** FTP/Mirror'a bağımlılığı kırıp güvenli, sürüm-farkındalıklı, EU RED uyumlu firmware dağıtımı.
- **Yapılacaklar:**
  - Firmware `.zpl` dosyası (kendinden ayıklamalı `.exe`'den üretilir) doğrudan **raw 9100 / TLS 9143** ile gönder; alternatif kontrollü Mirror (`<root>/appl/<version>.zpl`, dizinde tek dosya, sürüm eşleşmezse indirir + reset).
  - Sürüm karşılaştırma motoru: `appl.name` vs `FirmwareCatalog`; sadece hedef branch (ZQ630 Plus) yüklenir; downgrade kısıtlarına dikkat (v5.1 öncesine dönülemez).
  - **EU RED / ASM cihazlar:** `device.allow_firmware_downloads` varsayılan `no`. Tek seferlik güncelleme için Protected Mode **`allow-next-firmware-download`** JSON operasyonu (admin kimlik doğrulamalı); işlem/güç sonrası otomatik kapanır.
  - `device.download_connection_timeout` ayarla (bağlantı kesilirse indirmeyi iptal + reset).
  - Aşamalı dağıtım (canary → mağaza grupları); güncelleme sırasında port ayırma/güç kesme yok; STATUS sabit yeşil = tamam.
- **Komut/protokol:** Raw/TLS 9100/9143, JSON `allow-next-firmware-download`, `getvar "appl.name"`.
- **Çıktı/başarı ölçütü:** Canary %100 başarı sonrası kademeli dağıtım; başarısız cihaz otomatik rollback listesi; FTP kullanımı sıfırlanmış.

### Faz 5 — Güvenlik ve EU RED Uyumu
- **Amaç:** Rakibin tüm açıklarını kapatmak ve gelecek cihazların "secure by default" gerçeğine platformu hazır kılmak.
- **Yapılacaklar:**
  - **Protected Mode:** boş olmayan admin parolası ayarla (**EU RED'de ≥14 karakter**); `device.protected_mode` salt-okunur `on` teyit. Unutulan parola kurtarılamaz → decommission; envanterde parola kasada.
  - **SNMPv3:** önce Protected Mode; sonra JSON `setup-snmpv3-user` ile kullanıcılar (en fazla 2: admin RW, monitor RO), auth **SHA**, priv **AES**. İlk kullanıcıyla v3 otomatik etkinleşir; v1/v2c community `public`'i devre dışı bırak.
  - **TLS her yerde:** raw→9143, JSON→9243, web→yalnız HTTPS 443; HTTP 80 kapat.
  - **Kullanılmayan portları kapat** (ASM/EU RED varsayılanını taklit et): FTP 21, HTTP 80, LPD 515, POP3/SMTP, ham UDP, gereksiz raw portları `setvar "ip.port" "0"` ile kapat. Açık kalan: **IPPS, TLS, keşif 4201, Bluetooth**.
  - **WiFi:** `wlan.security` `"17"` (WPA3/SAE) hedefle; sertifikalar yalnız ZPL `~DY` ile; PSK'yı düz metin yerine kasadan provizyon.
  - **Credential Vault:** admin parolaları, SNMPv3 kimlikleri, WiFi PSK, TLS materyali merkezi kasada (aşağıda teknoloji).
- **Komut/protokol:** JSON `setup-snmpv3-user`, Protected Mode `protect` operasyonları, SGD `ip.*.enable "off"`, `ip.https.enable`, `wlan.security`.
- **Çıktı/başarı ölçütü:** Kapsamdaki cihazlarda `public` community erişilemez, FTP/HTTP kapalı, tüm yönetim trafiği TLS; Protected Mode etkin cihaz oranı raporlanıyor; sızma testinde rakibin dört açığı (public SNMP, admin/1234 FTP, düz PSK, HTTP) kapalı.

### Faz 6 — Bulut ve Ölçek
- **Amaç:** NAT/firewall arkası mağazaları inbound port açmadan yönetmek; çok-kiracılı (multi-tenant) ölçek.
- **Yapılacaklar:**
  - **Weblink/Cloud Connect:** `weblink.ip.conn1.location` ile kendi endpoint'inize outbound HTTPS+WebSocket (RFC 6455, yalnız Binary frame; text → close 1003). Reset sonrası etkin; ~60 sn PING, 3 başarısızda reconnect. İki eşzamanlı bağlantı (conn1/conn2) → biri sizin platform, biri yedek/PPME.
  - Kendi endpoint için TLS + Zebra CA imzalı sertifika (CSR softpm@zebra.com) veya PPME ile entegrasyon (SHA-2, hostname verification, port 8443).
  - Ölçek: kanal başına worker havuzu, subnet başına keşif ajanı, SNMP trap alıcısı yatay ölçekli, komut kuyruğu partition'lı.
  - Opsiyonel entegrasyon: SOTI Connect / VisibilityIQ Foresight ile birlikte çalışabilirlik.
- **Komut/protokol:** Weblink SGD, WebSocket/HTTPS 443/8443.
- **Çıktı/başarı ölçütü:** Mağaza firewall'ında inbound port açmadan komut/telemetri akışı; kiracı izolasyonu; 432 → binlerce cihaza yatay ölçek testi geçti.

---

## 3. Güvenlik-Önce Tasarım — Rakibin Açıklarını Nasıl Kapatırız

| Rakip "Spooler" açığı | Bizim çözümümüz |
|---|---|
| **Public SNMP community** | SNMPv3 (SHA+AES), community `public` devre dışı; v1/v2c yalnız keşifte geçici |
| **admin/1234 FTP** | FTP tamamen kapalı; firmware TLS 9143 / Weblink; kimlikler credential vault'ta |
| **Düz metin WiFi PSK** | PSK kasadan provizyon, WPA3/SAE (`wlan.security "17"`), sertifika `~DY` |
| **HTTP web yönetimi** | HTTP 80 kapalı, yalnız HTTPS 443; web admin parolası zorunlu |
| **Şifresiz komut/durum** | Raw→TLS 9143, JSON→TLS 9243 |
| **Kimlik yönetimi yok** | Merkezi **Credential Vault** + Protected Mode parola rotasyonu |
| **EU RED'e hazırlıksız** | ASM/Protected Mode/`allow-next-firmware-download` iş akışları baştan tasarımda |

**Protected Mode / EU RED uyum ilkeleri:** Yeni cihazlar (1 Ağustos 2025+ EMEA) kutudan `ip.snmp.enable=off`, `ip.ftp.enable=off`, `device.allow_firmware_downloads=no`, `wlan.enable=off`, ASM `advanced` gelir. Platform bunu **anormal değil normal** kabul edip: (1) ilk kurulumu USB/Bluetooth (Nucleus Connector) ile yapmalı, (2) SNMPv3'ü Protected Mode üstüne kurmalı, (3) firmware'i tek-seferlik izinle güncellemeli. Böylece rakip Spooler'ın "her şey açık" modeli kırılırken bizimki çalışmaya devam eder.

**Düzenleyici çerçeve (referans):** RED siber güvenlik = Commission Delegated Regulation (EU) 2022/30 (yürürlük 1 Şubat 2022), uygulama 1 Ağustos 2025 (2023/2444 ile ertelendi); harmonize standartlar EN 18031-1/-2/-3:2024 (OJ bildirimi 28 Ocak 2025, 2025/138). Art. 3.3(d)→EN 18031-1 ağ, (e)→-2 gizlilik, (f)→-3 dolandırıcılık.

---

## 4. Teknoloji Önerisi

- **Backend:** Node.js (mevcut monorepo ile uyum) — TypeScript, NestJS veya Fastify. Kanal başına worker servisleri (SNMP poller, trap listener, command executor, firmware distributor, weblink gateway).
- **DB:** MSSQL (mevcut) — envanter, komut kuyruğu, olay/telemetri; yüksek hacimli telemetri için zaman-serisi tablosu partition + arşiv. Kuyruk için MSSQL tabanlı outbox veya Redis/BullMQ.
- **SNMP:** `net-snmp` (Node) — v1/v2c/v3 (SHA/AES) destekli; trap receiver (UDP 162) için aynı kütüphane.
- **Soket/raw:** Node `net` (TCP 6101/9100) + `tls` (9143/9243) modülleri; SGD/ZPL gönderimi için ince bir "SGD client" katmanı (setvar→getvar teyit, CR/LF terminasyon).
- **Weblink/WebSocket:** `ws` (RFC 6455, Binary frame), TLS termination reverse proxy arkasında.
- **Keşif:** UDP 4201 için ham socket ajanı (subnet başına) + SNMP walk doğrulama.
- **Credential Vault:** HashiCorp Vault veya Azure Key Vault (MSSQL/Windows ortamıyla uyum) — parola rotasyonu, dinamik secret, audit log.
- **Android ajan (Bluetooth):** Link-OS SDK (Android) — `BluetoothConnection(mac).open()/write()/read()/close()`, `SGD.SET/GET/DO`, ayar yazma **`setSetting(id,value)`** (dikkat: `setSettingValue` diye metot **yok**), okuma `getSettingValue(id)`. Android 10+ `ACCESS_FINE_LOCATION`; `findPrinters` ana thread'de değil.
- **RBAC/lisans:** Mevcut Gözcü/Normal/Admin modelini koru; komut yetkilerini kanal+işlem düzeyinde (ör. firmware yalnız Admin) haritala.

---

## 5. Rakip Spooler'a Göre Farklılaşma

1. **Güvenlik varsayılan olarak açık, kapalı değil:** TLS, SNMPv3, Protected Mode; rakibin dört açığı yapısal olarak imkansız.
2. **EU RED / ASM geleceğine hazır:** rakip mevcut modeli kırılınca çalışamaz; bizimki `allow-next-firmware-download` ve secure-by-default iş akışlarıyla sürer.
3. **Mobil-özel zeka:** `power.*` pil sağlığı/çevrim izleme ve proaktif "pil değiştir" uyarıları (ZQ600 eşikleri) — rakipte yok. Mobil baskı yolu doğru portta (6101).
4. **Push tabanlı olay + akıllı online tespiti:** SNMP trap/Weblink ile olay-güdümlü; rakibin "ping = online" yanılgısını `~HQES`/SNMP hata bit-maskesiyle aşar.
5. **FTP-siz firmware:** güvenli, sürüm-farkındalıklı, kademeli/canary dağıtım; rakibin admin/1234 FTP'sine son.
6. **Bulut/NAT-dostu:** Weblink outbound ile mağaza firewall'ında inbound port açmadan yönetim; rakip inbound erişime bağımlı.
7. **Idempotent, teyitli komut kuyruğu:** her setvar getvar ile doğrulanır, drift otomatik düzeltilir; rakipte "gönder ve unut" yerine "gönder ve kanıtla".
8. **Credential vault + audit:** merkezi kimlik yönetimi ve parola rotasyonu; rakipte gömülü/düz metin kimlikler.

---

### Hızlı Referans — Sık Kullanılan Komutlar (ZQ630 Plus)
- Firmware sürümü: `! U1 getvar "appl.name"`
- Pil: `! U1 getvar "power.percent_health"` / `power.cycle_count` / `~HB`
- Durum: `~HQES` veya `! U1 getvar "zpl.system_status"`
- Koyuluk: `! U1 setvar "print.tone" "6.0"` (kalıcı için ZPL `^JUS`)
- Port kapatma: `! U1 setvar "ip.ftp.enable" "off"`, `! U1 setvar "ip.http.enable" "off"`
- SNMP: `! U1 setvar "ip.snmp.enable" "on"` (v3 kullanıcısı JSON `setup-snmpv3-user`)
- Trap hedefi: `alerts.add` → destination `SNMP`, port `162`
- WiFi güvenlik: `! U1 setvar "wlan.security" "17"` (WPA3/SAE)

