[← Dökümantasyon indeksi](index.md)

# Araştırma Notları: Eksikler ve İleri Araştırma

Bu bölüm, araştırma workflow'unun **eksiklik-tespit (completeness critic)** ajanının çıktısıdır. İleride derinleştirilmesi gereken alanları listeler.

## Eksik / Kapsanmayan Konular

- Filo olceginde enrollment/onboarding yasam dongusu: zero-touch/bulk provisioning, staging profilleri, Zebra Printer Profile kavrami ve Nucleus enrollment akisinin tamami islenmemis (arastirma sadece enrollment aracinin varligini soyluyor, sureci degil).
- Sertifika yasam dongusu yonetimi: ~DY ile cert yukleme disinda olceklenebilir uretim/dagitim/yenileme/rotasyon, expiry izleme ve SCEP/EST/kurumsal PKI entegrasyonu yok (TLS, 802.1X ve Weblink Zebra-CA sertifikalari icin kritik).
- Print job / spool yonetimi: is gonderimi, kuyruk, is durumu izleme, driver yonetimi (ZDesigner/Windows, CUPS, IPP Everywhere driverless), Browser Print ve PrintConnect'in uretim entegrasyonu tamamen eksik; tum bulgular cihaz yonetimine odakli.
- MQTT tabanli gercek zamanli yonetim: alerts.destinations listesinde MQTT geciyor ama Link-OS MQTT connector, topic semasi, komut/telemetri kanali ve broker mimarisi hic islenmemis (polling yerine push mimarisi icin gerekli).
- Fleet-wide config/profil yonetimi: golden config/baseline, config drift tespiti, uyumluluk denetimi ve template'leme yok; PPME profilleri sadece isim olarak geciyor, Mirror disinda orkestrasyon katmani ince.
- Consumables/media yonetimi: ribbon/label tuketim takibi, RFID smart media, tedarik tahmini/otomatik siparis ve printhead omur tahmini analitigi eksik (odometer sayaclarindan uretilecek katman yok).
- Non-Link-OS / legacy yazici yonetimi: eski ZebraNet, ZM400/S4M/G-serisi gibi kurulu tabanin buyuk kismi ve EPL/CPCL dilleri isslenmemis; tum bulgular Link-OS 5.0+ varsayimi uzerine kurulu.
- Cellular/WWAN baglantisi olan mobil yazicilarin yonetimi: APN, SIM, veri kullanimi ve hucresel baglanti yonetimi hic yok (mobil bolum yalnizca Bluetooth ve Wi-Fi'a odakli).
- Asset/lokasyon yonetimi: mobil yazici GPS/konum, geofencing ve envanter/asset lifecycle (satin alma-emeklilik-kayip) takibi yok.
- Raporlama/analitik/TCO katmani: utilization, cost-per-label, predictive maintenance, printhead ve pil omur tahmini gibi karar metrikleri islenmemis; VisibilityIQ yalnizca isim olarak geciyor.
- Multi-vendor yonetim stratejisi: Honeywell/SATO/TSC/Brother ile ayni panelde yonetim ve ortak payda olarak IPP/Printer MIB kullanimi yok; kapali Zebra ekosistemi varsayimi.
- MDM urununun kendi yonetim duzlemi: RBAC, multi-tenancy, audit log, degisiklik izleme ve onay akislari (yazicilar hakkinda degil ama saglam bir urun icin zorunlu) hic ele alinmamis.
- Olceklendirme/performans mimarisi: PPME basina yazici limiti, polling (SNMP) vs push (Weblink) tercihi, SNMP polling yuku ve baglanti limitleri (Weblink 2, JSON 8) kapasite planlamasina sentezlenmemis.
- Firmware rollback/downgrade ve uyumluluk matrisi: yalnizca v5.1 downgrade kisiti geciyor; model x firmware branch (V92/V93/V97) x Link-OS surumu matrisi ve guvenli geri alma stratejisi yok.
- NTP/saat/timezone/RTC yonetimi ve font/grafik/format nesnesi (~DY/~DG) dagitim-envanteri olcekte islenmemis.
- Test/emulasyon ortami: fiziksel yazici olmadan yonetim akislarini test etme (Zebra emulatoru, Labelary ZPL viewer, staging fleet, CI entegrasyonu) hic ele alinmamis.

## Zayıf / Yüzeysel İşlenmiş Noktalar

- PrintSecure baslikta var ama icerigi yok ('belge geri kalani korundu' deniyor); port lockdown, ayar kilitleme ve guvenlik denetimi gibi gercek yetenekleri islenmemis.
- mDNS/Bonjour servis tipleri metnin kendisinde 'Zebra dokumanindan teyit edilemedi (gap)' olarak isaretli; keşif icin _pdl-datastream._tcp / _ipp._tcp yayinlari dogrulanmali.
- wlan.security deger tablosu eksik ve tutarsiz: bir bolumde {1,9,17}, digerinde {1,9,13,15,17}; 2-16 araligının tamami ve WPA2/WPA3-Enterprise + EAP alt tipleri (TLS/PEAP/TTLS) net degil.
- SNMPv3 'en fazla 2 kullanici (admin/monitor)' iddiasi model/firmware'e gore degisebilir; engine ID, context, v3 inform/trap yapilandirmasi ve auth/priv secim detaylari eksik.
- sysObjectID ve seri numarasi OID'leri 'model/firmware'e gore degisir' deniyor; guvenilir cihaz tanimlama icin model->OID haritasi cikarilmamis (10642.1.9.0 vs 10642.200.19.28.0 ornekleri kismi).
- Bluetooth menzil/throughput rakamlari (Classic 100m/2Mbps, BLE 25m/~80 B/s) pazarlama/lab degerleri; gercek saha performansi, ATT MTU/DLE etkisi ve BLE firmware indirmenin 72 saate cikmasi yuzeysel.
- ASM/EU RED varsayilan kapali port listesi modele gore degisebilir; hangi modellerin ASM ile geldigi ve device.advanced_security_mode='advanced' davranisi per-model dogrulanmamis.
- media.speed araliklari model/cozunurluge bagli ve eksik; tam model->hiz (ips) matrisi yok, yalnizca ZD621 ornegi var.
- Weblink kendi endpoint'i icin belirtilen TLS gereksinimi yalnizca CBC cipher (TLS_RSA_WITH_AES_128/256_CBC_SHA) ve Zebra-CA imzasi; bu eski/zayif cipher zorunlulugu guncel firmware'de degismis olabilir, TLS 1.2/1.3 destegi net degil.
- OneCare (Essential/Select/SV/Premier/TSS) ve VisibilityIQ kademeleri duzeltildi ama her kademenin hangi yonetim/gorunurluk ozelligini ve API erisimini icerdigi belirsiz.
- Hata/uyari taksonomisi kismi: ~HQES nibble'lari ve hrPrinterDetectedErrorState bit maskesi verilmis ama tam hata/uyari kod haritasi ve bunlarin aksiyon alinabilir durumlara (ticket, escalation) eslenmesi yok.
- Link-OS SDK kapsami yuzeysel: yalnizca setSetting/getSettingValue duzeltmesi var; baglanti yonetimi, discovery, firmware update API'leri, hata/thread modeli ve Multiplatform (C#/JS/Xamarin) SDK'lar islenmemis.
- PPME ve Zebra Data Services/Savanna/SendFileToPrinter API'leri sadece isim olarak geciyor; auth, endpoint, rate limit ve MDM'in dogrudan-yazici mi yoksa Zebra-bulut-aracili mi yonetecegini belirleyen mimari karar yok.

## İleri Araştırma Önerileri

- Mimari karar dokumani hazirla: PPME/Nucleus/Data Services'in resmi REST API/entegrasyon yuzeyini cikar ve MDM'in yazicilari 'dogrudan cihaz' mi yoksa 'Zebra-bulut araciligi' ile mi yonetecegini netlestir (hibrit topoloji dahil).
- Link-OS MQTT connector'i derinlemesine arastir (topic semasi, komut vs telemetri kanallari, broker gereksinimleri) ve olcekte polling yerine push tabanli gercek zamanli yonetim PoC'u tasarla.
- Sertifika yasam dongusu PoC'u: ~DY ile TLS/802.1X/Weblink cert zincirleri, SCEP/EST ile otomatik yenileme ve fleet capinda expiry izleme/rotasyon.
- Referans filo (ZT411, ZD621, ZQ630 mobil, eski ZM400) uzerinde model->OID, model->media.speed ve model->ASM davranisi haritalarini fiziksel cihaz veya emulator ile dogrula.
- En az bir Zebra-disi vendor (Honeywell/SATO) ile ortak yonetim stratejisi arastir; IPP Everywhere ve Printer MIB v2'yi vendor-agnostik yonetim omurgasi olarak degerlendir.
- Olcek testi tasarla: N yazicida SNMP polling vs Weblink push yuk profili, PPME kapasite limitleri, baglanti havuzu ve staggered/canary firmware rollout stratejisi.
- Legacy/non-Link-OS envanteri icin ayri yonetim yolu arastir (ZebraNet Bridge EOL sonrasi), EPL/CPCL dil destegi ve eski firmware guncelleme yollari dahil.
- Config profil/drift ve audit tasarimi: golden config baseline, uyumluluk denetimi, degisiklik gecmisi; ayrica urun icin RBAC ve multi-tenancy mimarisini spec'e baglayin.
- Consumables/predictive maintenance analitigi: odometer + printhead element hatalari + power.* pil verisinden omur tahmini modelleri ve tedarik/siparis entegrasyonu.
- EU RED sonrasi ilk-kurulum akisini (fiziksel USB zorunlulugu, 14+ karakter Protected Mode parolasi, kurtarma yok/decommission) MDM enrollment akisina gomerek dokumante et; PrintSecure yeteneklerini ayrintili cikar.
- Emulasyon/test ortami kur: Labelary ZPL viewer, Zebra emulatoru ve staging fleet ile yonetim akislarini CI'da otomatik dogrula (fiziksel yazici bagimliligini azalt).

