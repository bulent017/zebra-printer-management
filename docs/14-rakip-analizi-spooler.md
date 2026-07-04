[← Dökümantasyon indeksi](index.md)

# Rakip / Referans Ürün Analizi: "Spooler – Device Operations"

Bu bölüm, bir demo videosundan alınan ekran görüntülerinin analizidir. Söz konusu ürün ("Spooler"), sahada çalışan bir Zebra yazıcı yönetim sistemidir ve bizim kuracağımız çözüm için birebir **referans/rakip** niteliğindedir. Buradaki bilgiler resmi Zebra kaynaklarından değil, gözlemden gelmektedir; teknik doğrular için ilgili resmi dökümantasyon bölümlerine bakınız.

> **Not:** Bu ürün, incelendiği kadarıyla **Aydınlı Group** ortamında kuruludur (`.env` içinde `DB_HOST=AYDMDM.aydinligroup.com`). Mağaza grupları (USPA, CACHAREL, PRCN, AYDINLI) bu holdingin markalarıyla uyumludur.

---

## 1. Ölçek ve Kapsam

- **~432 kayıtlı yazıcı**, mağaza gruplarına ayrılmış (USPA, CACHAREL, PRCN, AYDINLI, III, 445, firmware).
- Cihazların neredeyse tamamı **ZTC ZQ630 Plus (203 dpi, ZPL)** — bir **mobil/taşınabilir** Zebra yazıcı, ancak burada **WiFi ile ağa bağlı** kullanılıyor (bu yüzden hem IP hem pil durumu izleniyor).
- Yazıcılar mağaza subnet'lerinde: `10.100.x.x`, `10.101.x.x`, `10.102.x.x` (VPN/MPLS üzerinden); yönetim sunucusu `10.16.3.12/mainpage`.

## 2. Mimari — Hibrit Çok Kanallı

Ürün "SNMP projesi" olarak tanıtılsa da gerçekte **hibrit** çalışır. `services.html` sayfasında üç ayrı periyodik servis var:

| Servis | Aralık | Görev | Kanal |
|---|---|---|---|
| **Ping Servisi** | 5 dk | Erişilebilirlik → `durum` (online/offline) | ICMP ping |
| **SNMP Servisi** | 30–60 dk | Yazıcı bilgilerini tarar, tabloyu güncel tutar (envanter/telemetri) | SNMP (UDP 161), `public` community |
| **CSV İşlemleri** | manuel | Toplu yazıcı içe/dışa aktarma | Şablon indir / CSV yükle |

**Komut gönderme** ise SNMP ile değil, **ham TCP 9100 / 6101 üzerinden SGD + ZPL** ile yapılır. Yazıcının kendi web sayfası bunu doğruluyor: `TCP Port 6101, Alternate TCP Port 9100`. Firmware ayrıca **FTP** ile de gidebiliyor.

**Özet kanal haritası:**
- **Ping** → durum (online/offline/bilinmiyor)
- **SNMP (UDP 161)** → envanter + telemetri (model, seri, firmware, etiket sayacı, pil)
- **TCP 9100 / 6101 + FTP** → komut/konfig/firmware (SGD `! U1 setvar`, ZPL, reset, kalibrasyon)
- **Android ajanı (Bluetooth)** → mobil kanal (bkz. veri modelindeki `agent_ip`, `android_id`)

## 3. Backend / Kod Tabanı (VS Code görüntülerinden)

`spoolerv3` adlı **Node.js monorepo**:

```
spoolerv3/
  apps/
    backend/
    zebra-agent/        # Zebra kanalı
    sewoo-agent/        # Sewoo (başka marka) kanalı → ÇOK MARKALI
  vendor/sewoo-android-m…/   # "Android MDM Program.pdf" → Bluetooth/mobil taraf
  infrastructure/  docs/  artifacts/
```

- **Veritabanı:** Microsoft SQL Server (`DB_PORT=1433`, `DB_ENCRYPT=true`, `DB_NAME=SPOOLER`), connection pool (`DB_POOL_MAX=50`).
- **Komut kuyruğu deseni:** `COMMAND_QUEUE_CHECK_INTERVAL=30000` — komutlar async kuyruğa atılıp yazıcıya iletiliyor.
- **Çok markalılık doğrulandı:** `zebra-agent` + `sewoo-agent`; ayrıca audit log'da `"marka":"BIXOLON"` kaydı da var. Yani **Zebra + Sewoo + BIXOLON**.
- Commit sahibi "Abdullah Zübeyir Ceylan" — kullanıcı listesindeki `#3 abdulah.ceylan` ile aynı (geliştirici ekip).

### İlgili `.env` yapılandırması (gözlemlenen)

```
SESSION_SECRET=gizli_anahtar
SSL_CERT_PATH=ssl/cert.pem
SSL_KEY_PATH=ssl/key.pem
SSL_COMMON_NAME=10.16.4.13
HTTPS_PORT=443
HTTP_PORT=80
DB_USER=yazicidb2
DB_PASSWORD=4433774Azc
DB_HOST=AYDMDM.aydinligroup.com
DB_PORT=1433
DB_NAME=SPOOLER
DB_ENCRYPT=true
DB_TRUST_SERVER_CERTIFICATE=true
PING_MAX_PARALLEL_CHECKS=20
PING_TIMEOUT_SECONDS=3
SNMP_MAX_PARALLEL_CHECKS=5
SNMP_COMMUNITY=public
SNMP_REQUEST_TIMEOUT=8000
SNMP_GLOBAL_TIMEOUT=15000
COMMAND_QUEUE_CHECK_INTERVAL=30000
ZEBRA_FTP_USER=admin
ZEBRA_FTP_PASSWORD=1234
ZEBRA_FTP_SECURE=false
ZEBRA_FIRMWARE_TCP_PORT=9100
ZEBRA_FIRMWARE_TCP_TIMEOUT=30000
```

## 4. Veri Modeli (audit log JSON'ından)

Sistem logları eski/yeni değeri **JSON diff** olarak tutuyor; bu, ürünün DB şemasını birebir veriyor:

```json
{
  "no": 4501,
  "yazici": "PRN*M0113",
  "ip": "10.30.10.60",
  "magaza": "AYDN-IST HADIMKOY(3517)",
  "durum": "online",
  "simdi": null,
  "macadres": "90:75:de:08:22:ec",
  "model": "ZTC ZQ630 Plus-203dpi ZPL",
  "serino": "XXZVN250200695",
  "notlar": null,
  "firmwaren": "V100.21.34Z",
  "grup_id": 5,
  "medya_tipi": "gap-notch",
  "etiket_sayaci": "70716",
  "pil_durumu": "44",
  "marka": "ZEBRA",
  "agent_ip": null,
  "android_id": null,
  "firmware": null,
  "connection_type": "Network",
  "emulasyon": null
}
```

Kritik alanlar:
- `agent_ip` + `android_id` + `connection_type` → **Android/Bluetooth ajanı** için alanlar. `connection_type` "Network" dışında Bluetooth/Agent olabiliyor. İki kanal (SNMP + Bluetooth) tek tabloda birleşiyor.
- `etiket_sayaci`, `pil_durumu` → SNMP telemetrisi.
- `durum` → ping sonucuna göre; değerler: `online`, `offline (tarih/saat)`, `Bilinmiyor` (henüz kontrol edilmemiş).

## 5. Özellik Seti (cihaz sağ-tık menüsü)

Bunların çoğu **SGD/ZPL over 9100** ile yapılır:

- ZPL Kodu Gönder · ZPL Dosyası Gönder · Firmware Güncelle
- Test Sayfası Yazdır · Medya Sensör Kalibrasyonu · Grafik Sensör Kalibrasyonu
- Yeniden Başlat · Ping Gönder · Yazıcı Ayarlarını Göster · Yazıcı Bilgisi Getir
- Yazıcı Dilini Değiştir · Medya Tipini Değiştir · IP Adresini Değiştir
- Bilgilerini Güncelle · Sil · Gruba Taşı

Örnek gözlemlenen komut dosyaları (SGD + ZPL):
```
! U1 setvar "wlan.essid" "AYNETRF"
! U1 setvar "wlan.wpa.authentication" "psk"
! U1 setvar "wlan.wpa.enable" "on"
! U1 setvar "wlan.wpa.psk" "695D4EBDD64EBA5D36DA222A4F28C3FF941E5296B03B7C4CBF1CD127DAF8732C"
! U1 do "device.reset" ""

^XA ^MFh,c ^JST ^JUS ^XZ        (otomatik kalibrasyon)
```

## 6. Modüller / Bilgi Mimarisi (admin menüsü)

- Tüm Cihazlar (liste + grup filtre + arama + Excel'e aktar + kolon seçimi + sayfalama)
- Yazıcı Ekle / Grup Yönetimi
- **Kullanıcı Yönetimi** (RBAC — 3 rol: **Gözcü** / **Normal** / **Admin**)
- **Sistem Servisleri** (Ping / SNMP / CSV)
- **Komut Kuyruğu**
- **Sistem Logları** (audit — tarih, işlem türü, eski→yeni değer, açıklama, kullanıcı)
- **Lisans Yönetimi** (lisans anahtarı doğrulama, aktif/pasif, "Lisansı Temizle")
- Şifre Değiştir · Çıkış

## 7. ⚠️ Güvenlik Bulguları (bizim için fırsat)

Bu ürün güvenlik açısından zayıf tasarlanmış — demoyu yapan kişi de "aynı ağdaki herkes yönetebilir" diyerek bunu kabul ediyor:

| Bulgu | Kanıt | Risk |
|---|---|---|
| SNMP `public` community | `.env: SNMP_COMMUNITY=public` | Ağdaki herkes okur/yazar |
| FTP zayıf default kimlik | `.env: admin / 1234, FTP_SECURE=false` | Firmware/dosya ele geçirme |
| Port 9100/6101 auth yok | Ham SGD/ZPL | Ağdaki herkes reset/config edebilir |
| Düz metin WiFi PSK | Config dosyasında `wlan.wpa.psk` + açık şifre `-+123456aa` | WiFi + tüm filo hijack |
| HTTP açık | Yazıcı web + konsol "Güvenli değil" | Dinleme/MITM |
| Zayıf session secret | `SESSION_SECRET=gizli_anahtar` | Oturum güvenliği |

## 8. Geleceğe Dönük Kritik Faktör: EU RED / Protected Mode

Demoyu yapan ekip, "Zebra'da bir değişiklik olacak, projeyi ona göre güncelleyeceğiz" diyor. Bu, **EU RED / Zebra Protected Mode** (bkz. [10-guvenlik-eu-red-protected-mode.md](10-guvenlik-eu-red-protected-mode.md)). Mevcut Spooler mimarisini doğrudan kırar (auth'suz 9100, FTP admin/1234, public SNMP, 9100'den firmware → yeni cihazlarda varsayılan kapalı / şifre zorunlu).

**Bizim avantajımız:** Protected Mode'u ilk günden mimariye koyarsak (admin şifre yönetimi, cihaz başına credential vault, şifreli kanallar, SNMP v3), hem uyumlu hem güvenli oluruz — bu doğrudan rekabet avantajıdır. Detaylı plan için [15-yol-haritasi.md](15-yol-haritasi.md).

---

## Bizim İçin Çıkarımlar (özet)

1. **Kanal mimarisi doğru:** Ping (durum) + SNMP (envanter) + 9100/SGD (komut) + FTP/Mirror (firmware) + Android/BT (mobil). Biz de bunu benimseyebiliriz ama **güvenli** versiyonuyla.
2. **Veri modeli hazır referans:** Yukarıdaki JSON şeması front-end ve DB için başlangıç noktası.
3. **RBAC + audit + lisans** modülleri beklenen özellikler; bizde de olmalı.
4. **Farklılaşma = güvenlik + EU RED uyumu + bulut (Weblink) seçeneği.** Rakibin en zayıf olduğu yer burası.
