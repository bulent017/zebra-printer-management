# Zebra Yazıcı Yönetimi — Araştırma Dökümantasyonu

Bu depo, **Zebra yazıcılarının merkezi/uzaktan yönetimi** üzerine, ağırlıklı olarak **Zebra'nın resmi kaynaklarından** (techdocs.zebra.com, zebra.com, zpc.zebra.com, resmi ZPL/SGD/PrintSecure kılavuzları) derlenmiş, **doğrulanmış** bir teknik araştırma bütünüdür.

> **Bağlam:** Bir MDM firması olarak, ağa bağlı (WiFi) Zebra yazıcı filosunu (~432 adet ZQ630 Plus) merkezî olarak yönetecek güvenli ve ölçeklenebilir bir platform tasarlamak. Araştırma önce **SNMP** ekseninde başlamış, ardından tüm yönetim kanallarını (SGD/ZPL over TCP, FTP/Mirror, Weblink/bulut, Android/Bluetooth) kapsayacak şekilde genişletilmiştir.

Sonraki iş: Bu bilgileri **GitHub Pages'te yayınlanabilir bir front-end** ile dökümantasyon sitesine dönüştürmek.

---

## 📚 İçindekiler

### 1. Tur — Temel Araştırma

| # | Belge | İçerik |
|---|---|---|
| 01 | [Genel Bakış & Ekosistem](docs/01-genel-bakis-ekosistem.md) | Link-OS, Print DNA, ZSU, PPME, Nucleus, Savanna — resmi yönetim araçları |
| 02 | [İletişim Kanalları & Portlar](docs/02-iletisim-kanallari-portlar.md) | 9100/6101/9200, FTP, IPP, HTTP/S, SNMP, Weblink; hangileri varsayılan açık |
| 03 | [SGD (Set-Get-Do) Referansı](docs/03-sgd-set-get-do.md) | `! U1 setvar/getvar/do` sözdizimi, tüm namespace'ler, örnekler |
| 04 | [ZPL Yönetim & Kontrol Komutları](docs/04-zpl-komutlari.md) | `^JUS`, `~JC`, `~HS`, `~HQ`, `^HH` vb. — config/kontrol/durum |
| 05 | [SNMP ile Yönetim](docs/05-snmp-yonetimi.md) | Zebra MIB (`1.3.6.1.4.1.10642`), standart MIB'ler, v3, trap |
| 06 | [Neler Yönetilebilir? (Katalog)](docs/06-neler-yonetilebilir.md) | Ağ, baskı kalitesi, medya, cihaz, firmware, güvenlik → komut & kanal |
| 07 | [Durum Sorgulama & İzleme](docs/07-durum-izleme.md) | `~HS`/`~HQ`, `power.*` pil, `odometer.*`, alarmlar (poll vs push) |
| 08 | [Firmware Yönetimi](docs/08-firmware-yonetimi.md) | Dağıtım yolları (9100/FTP/Mirror/PPME), sürümleme, EU RED etkisi |
| 09 | [Yazıcı Keşfi (Discovery)](docs/09-kesif.md) | SNMP + `sysObjectID`, UDP multicast, mDNS, Weblink ters keşif |
| 10 | [Güvenlik: EU RED, Protected Mode, PrintSecure](docs/10-guvenlik-eu-red-protected-mode.md) | **Kritik.** EU RED 2022/30, EN 18031, admin şifre zorunluluğu |
| 11 | [Bulut Yönetimi](docs/11-bulut-yonetimi.md) | Weblink, Cloud Connect, PPME, Savanna/DNA, MDM entegrasyonu |
| 12 | [SDK'lar & Programatik Yönetim](docs/12-sdk-programatik.md) | Link-OS SDK, Browser Print, PrintConnect, Node.js pratik yolu |
| 13 | [Mobil Yazıcılar & Bluetooth](docs/13-mobil-bluetooth.md) | ZQ/QLn, BT Classic vs BLE, el terminali → BT → yazıcı senaryosu |
| 14 | [Rakip Analizi: "Spooler"](docs/14-rakip-analizi-spooler.md) | Demo ürünün mimari/veri modeli/güvenlik analizi |
| 15 | [🎯 Yol Haritası (Roadmap)](docs/15-yol-haritasi.md) | Faz faz uygulama planı + yetenek→kanal karar matrisi |
| 16 | [Araştırma Notları: Eksikler](docs/16-arastirma-notlari-eksikler.md) | 1. tur eksik-tespiti (2. tur bunları kapattı) |

### 2. Tur — Derin / Mimari Odaklı

| # | Belge | İçerik |
|---|---|---|
| 17 | [PPME / Nucleus / ZDS API'leri + Mimari](docs/17-ppme-nucleus-api-mimari.md) | Zebra'nın resmi entegrasyon yüzeyleri; PPME'de northbound API **yok** bulgusu |
| 18 | [MQTT & Push Mimarisi](docs/18-mqtt-push-mimarisi.md) | Link-OS MQTT/Weblink push, topic şeması, broker; polling'e alternatif |
| 19 | [Sertifika Yaşam Döngüsü](docs/19-sertifika-yasam-dongusu.md) | `~DY`, formatlar, SCEP/EST/PKI, rotasyon & expiry izleme |
| 20 | [Cihaz Tanımlama: Model→OID](docs/20-cihaz-tanimlama-oid-haritasi.md) | sysObjectID, seri/model/FW OID'leri, media.speed, ASM (kısmi harita) |
| 21 | [Legacy & Çok-Vendor](docs/21-legacy-ve-cok-vendor.md) | Non-Link-OS/ZebraNet, EPL/CPCL; IPP Everywhere + Printer MIB omurgası |
| 22 | [Config Profil / Drift / Audit](docs/22-config-profil-drift-audit.md) | Golden config, drift tespiti (allcv/^HH diff), uyumluluk denetimi |
| 23 | [Enrollment / Onboarding](docs/23-enrollment-onboarding.md) | Zero-touch, staging, Nucleus enrollment, EU RED ilk-kurulum darboğazı |
| 24 | [Baskı İşi / Spool & Driverless](docs/24-baski-isi-spool-yonetimi.md) | 9100/LPR/IPP, IPP Everywhere, ZDesigner, Browser Print, PrintConnect |
| 25 | [Ölçek/Performans & Analitik](docs/25-olcek-performans-analitik.md) | Push vs poll yük, kapasite limitleri, predictive maintenance, VisibilityIQ |
| 26 | [PrintSecure Derinlemesine](docs/26-printsecure-derinlemesine.md) | Port/protokol kilitleme SGD'leri, config koruma, sıkılaştırma baseline |
| 27 | [🎯 Mimari Kararlar & Yol Haritası Güncelleme](docs/27-mimari-kararlar-ve-yol-haritasi-guncelleme.md) | **Kilit karar:** hibrit push-merkezli mimari + faz güncellemesi |
| — | [Kaynakça](docs/kaynaklar.md) | Tüm resmi Zebra kaynakları (1. + 2. tur), konuya göre gruplu |

---

## 🔑 Öne Çıkan Bulgular (özet)

**1. Yönetim tek protokol değil, çok kanallıdır.** Doğru mimari işleve göre kanal ayırır:

| İşlev | Kanal | Güvenli varyant |
|---|---|---|
| Envanter / durum / alarm | **SNMP** (UDP 161/162) | SNMPv3 (auth+priv) |
| Keşif | UDP 4201 + SNMP `sysObjectID` | — |
| Komut / konfig (ZPL, SGD) | **Ham TCP 6101** (mobilde birincil) / 9100 | TLS 9143 / JSON-SGD 9200→9243 |
| Firmware | 9100 / FTP-Mirror | 9100-TLS veya Weblink (FTP'yi emekliye ayır) |
| Buluttan yönetim (NAT arkası) | **Weblink** (outbound HTTPS) → PPME | doğası gereği TLS |
| İlk kurulum / mobil | Android + Bluetooth (SPP/BLE) | EU RED sonrası USB zorunlu |

**2. "SNMP projesi" aslında hibrittir.** SNMP izleme/envanter içindir; **komut gönderme SGD + ZPL ile TCP 6101/9100 üzerinden** yapılır. SNMP baskı işi/firmware akıtamaz.

**3. Zebra'yı SNMP ile tanımlama:** `sysObjectID = 1.3.6.1.4.1.10642.1.1`, envanter `10642.1.x` altında. Kurumsal numara **10642**.

**4. Mobil (ZQ630 Plus) özel gereksinimleri:** birincil ham baskı portu **6101**'dir (9100 değil); **pil telemetrisi** (`power.*`) birinci sınıf izleme ekseni olmalıdır.

**5. ⚠️ En kritik gelecek faktörü — EU RED / Protected Mode:** EU RED Delegated Regulation (EU) 2022/30 gereği yeni Zebra'lar **kutudan çıkışta admin şifresi zorunlu**, **firmware indirme/dosya yerleştirme varsayılan kapalı** gelir. Bu, klasik "auth'suz 9100 + public SNMP + FTP admin/1234" mimarisini kırar. Bkz. [10. bölüm](docs/10-guvenlik-eu-red-protected-mode.md).

**6. Farklılaşma fırsatı:** Rakip "Spooler" güvenlik açısından zayıf (public SNMP, admin/1234 FTP, düz metin PSK, HTTP). Güvenliği ve EU RED uyumunu ilk günden mimariye koymak doğrudan rekabet avantajıdır.

**7. 🏛️ Kilit mimari karar (2. tur sonucu):** Bu filo için önerilen mimari **hibrit, push-merkezlidir** — sürekli yönetim/izleme yazıcının **dışa-doğru başlattığı MQTTS (8883)** ile; firmware/profil/sertifika **Weblink (outbound, kendi PPME/sunucu)** ile. Doğrudan cihaz erişimi (SNMP/6101/9100/9200) yalnızca **staging/onboarding** ağında. Gerekçe: mobil/dinamik-IP/NAT-arkası cihazlarda polling kırılgandır; ayrıca EU RED / Advanced Security Mode ileride SNMP/9100'ü **varsayılan kapatacak**, push kanalları ise TLS ile açık kalacak. Tam karar matrisi: [27. bölüm](docs/27-mimari-kararlar-ve-yol-haritasi-guncelleme.md). Önemli kısıt: PPME'de **programatik northbound API yok**, ZDS SendFileToPrinter **tek yönlü** — tam iki-yönlü yönetim kendi broker/PPME'nizi gerektirir.

---

## 🧭 Bundan Sonra

- ✅ **1. tur** (temel araştırma, `docs/01–16`) ve ✅ **2. tur** (derin/mimari, `docs/17–27`) tamamlandı.
- Kalan açık sorular **fiziksel cihaz/emülatör** gerektiriyor (model→OID doğrulaması, media.speed matrisi, ASM per-model davranışı) — bkz. [27. bölüm](docs/27-mimari-kararlar-ve-yol-haritasi-guncelleme.md) "Açık Sorular".
- 🔜 **Front-end projesi:** Bu `docs/` içeriğini **GitHub Pages'te yayınlanabilir** bir statik dökümantasyon sitesine dönüştürmek (bir sonraki iş).

---

## ℹ️ Yöntem & Güven Notu

- Araştırma, çok-ajanlı bir workflow ile yürütüldü: **13 konu paralel araştırıldı → her konunun kritik gerçekleri (OID'ler, portlar, komut sözdizimi, tarihler) bağımsız ajanlarca kaynaklara karşı doğrulandı → düzeltmeler uygulandı → yol haritası + eksiklik eleştirisi üretildi.**
- Her belgenin sonunda **güven düzeyi** ve **doğrulanamayan noktalar** belirtilmiştir.
- Sürüme/modele bağlı değerler (OID'ler, hız aralıkları, ASM davranışı) fiziksel cihaz veya emülatörle teyit edilmelidir — bkz. [16. bölüm](docs/16-arastirma-notlari-eksikler.md).
- Teknik ifadeler (komutlar, OID'ler, portlar) İngilizce/orijinal ve birebir bırakılmıştır; açıklamalar Türkçedir.
- **Belgelerin niteliği:** Bölümlerin çoğu (01–13, 17–26) *nötr bilgi/referans*tır — yönetimde *neyin mümkün olduğunu* anlatır, tek bir yolu dayatmaz. Yalnızca [15](docs/15-yol-haritasi.md) (yol haritası) ve [27](docs/27-mimari-kararlar-ve-yol-haritasi-guncelleme.md) (mimari) *öneri* niteliğindedir; bunlar da seçenekleri karşılaştırıp gerekçeli bir tercih sunar, kesin dayatma değildir.
