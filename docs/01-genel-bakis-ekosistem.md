[← Dökümantasyon indeksi](index.md)

## Zebra Yazici Yonetimi Ekosistemi ve Araclar

Zebra yazicilarinin yonetimi tek bir programa degil, ortak bir isletim sistemi (**Link-OS**) uzerine kurulmus bir yazilim ekosistemine (**Zebra DNA for Printers / Print DNA**) dayanir. Bu bolum, ekosistemin temel katmanlarini, Zebra'nin resmi yonetim araclarini (her birinin islevi ve kullandigi baglanti kanali ile birlikte) ve yerinde (on-prem) ile bulut tabanli yonetim yaklasimlarinin karsilastirmasini sunar.

### 1. Link-OS Nedir?

**Link-OS**, akilli Zebra cihazlari icin bir isletim sistemini guclu yazilim uygulamalariyla birlestiren acik bir platformdur; cihazlarin herhangi bir konumdan kolayca entegre edilmesini, yonetilmesini ve bakiminin yapilmasini saglar (kaynak: https://www.zebra.com/us/en/software/printer-software/link-os.html). Link-OS, uzerinde **Zebra DNA** yazilim yeteneklerinin (built-in applications, utilities and tools) calismasini saglayan katmandir.

- Yayin tarihi itibariyla en guncel surum **Link-OS v7.6.2**'dir ve yukseltme sirasinda ozel yazici adlarinin otomatik gecisini (automated network hostname migration) tanitir (kaynak: https://www.zebra.com/us/en/software/printer-software/link-os.html).
- Cogu yonetim aracinin on kosulu **Link-OS 5.0 ve uzeri**dir (ornegin PPME ve Nucleus Connector; kaynak: https://www.zebra.com/us/en/software/printer-software/profile-manager-enterprise.html).

Zebra, urun ailelerini tek harfli bir on ekle siniflandirir. Link-OS, tum modern Zebra termal yazici ailelerinde bulunur (kaynak: https://www.zebra.com/us/en/support-downloads/software/printer-software/link-os-multiplatform-sdk.html):

| On ek | Aile | Kullanim / tip | Link-OS ornekleri |
|-------|------|----------------|-------------------|
| **ZT** | Industrial | Endustriyel masa ustu / yuksek gorev dongusu | ZT2xx, ZT4xx, ZT5xx, ZT6x0 |
| **ZD** | Desktop | Masaustu / tezgah / hafif kullanim | ZD4x0, ZD4x1, ZD5xx, ZD6x0, ZD6x1 |
| **ZQ / ZR / QLn** | Mobile | Mobil / tasinabilir baski | ZQ Series, ZR Series (ve eski QLn) |
| **ZE** | Print Engine | OEM / uygulayici baski motorlari | ZE5xx, ZE5x1 |
| **ZXP / ZC** | Card | Kart yazicilari | ZXP Series 1, 3, 7, 8 (kart yazicilar icin ayri "SDK for Card Printers" mevcuttur) |
| **TTP / KR** | Kiosk | Kiosk / self-servis baski | ornek: TTPM3 Kiosk Printer |

> Link-OS Multiplatform SDK'nin resmi olarak listeledigi aileler ZQ Series, ZR Series, Desktop (ZD), Industrial (ZE) ve ZT Series'tir; ZXP kart yazicilari ve TTP kiosk yazicilari da tarihsel olarak Link-OS kapsamindadir (kaynak: https://www.zebra.com/us/en/support-downloads/software/printer-software/link-os-multiplatform-sdk.html). Kart ve kiosk ailelerinde surume gore ozellik farkliliklari olabilir; her modelin tam destegi icin techdocs.zebra.com'daki model dokumaninin dogrulanmasi onerilir.

### 2. Zebra DNA for Printers (Print DNA)

**Zebra DNA for Printers** (kisaca **Print DNA**), Link-OS yazicilarin uzerinde calisan, "Set Up. Secure. Manage. Optimize." sloganiyla ozetlenen ozel yazilim paketidir (kaynak: https://www.zebra.com/us/en/software/printer-software/print-dna.html). Asagidaki tablo, resmi fact sheet ve urun sayfasinda gruplanan araclari gosterir (kaynak: https://www.zebra.com/us/en/software/printer-software/print-dna.html):

| Kategori | Iceren araclar (birebir) |
|----------|--------------------------|
| **Set Up** | Zebra Nucleus Connector, Pairing Solutions, Zebra Printer Setup Utilities, Printer Profile Manager Enterprise, ZDownloader |
| **Secure & Manage** | PrintSecure, Zebra Nucleus, ZebraNet Bridge Enterprise, Mirror, MDM/EMM Support |
| **Optimize** | Zebra Print for Android, Link-OS Multiplatform SDK, ZebraDesigner, PDF Direct, Print Station App, PrintConnect, Cloud Connect, Zebra Basic Interpreter 2.0, Printer Emulations, Global Printing Solution |

### 3. Resmi Zebra Yonetim Araclari

Asagida her aracin islevi, calistigi platform ve kullandigi **baglanti kanali** ozetlenmistir.

#### 3.1 Zebra Setup Utilities (ZSU)

Windows PC uzerinde calisan, secili Zebra industrial, mobile ve desktop yazicilarini "kutudan cikar cikmaz" yapilandirmak icin kullanilan ucretsiz bir araciktir (kaynak: https://www.zebra.com/us/en/software/printer-software/zebra-setup-utility.html).

- **Icerdigi sihirbazlar / araclar:** `Printer Settings Wizard`, `Print Quality Wizard` (speed/darkness optimizasyonu), `Connectivity Wizard` (network ve Bluetooth), `Font and Graphics Downloader`, `File Editor and Terminal Window` (komut yazma/gonderme), Quick Tools tanilama araclari ve USB icin "Staged Microsoft certified Windows driver".
- **Platform:** Windows.
- **Baglanti kanali:** USB (plug-and-play), network (LAN), Bluetooth ile yerel/dogrudan yapilandirma.
- Kurulum ve kullanim adimlari icin Zebra destek makalesi: https://support.zebra.com/article/Zebra-Setup-Utilities-Downloading-ZSU-Configuring-Printer-Settings

#### 3.2 Zebra Nucleus Connector (onceki adi: Zebra Printer Setup Utility)

Android ve iOS icin ucretsiz mobil uygulamadir; **Zebra Printer Setup Utility artik Nucleus Connector olarak adlandirilir** (kaynak: https://www.zebra.com/us/en/software/printer-software/zebra-nucleus-connector.html). Tum kurulum, baglanti, yapilandirma ve guncelleme adimlarini tek bir uygulamada birlestirir.

- **Yapilandirma alanlari:** connectivity, security, media ve Nucleus enrollments; bunlar profil (printer profiles) olarak kaydedilip **NFC tap-and-pair** ile hizli dagitilabilir (kaynak: https://www.zebra.com/us/en/software/printer-software/zebra-nucleus-connector.html).
- **Rolu:** Ayni zamanda **Zebra Nucleus** icin cihaz kayit (enrollment) araci olarak calisir.
- **Platform:** Android, iOS.
- **Baglanti kanali:** Bluetooth Classic, network ve USB On-The-Go (OTG); ayrica NFC (kaynak: https://play.google.com/store/apps/details?id=com.zebra.atssetuputility). Link-OS 5.0 ve uzeri yazicilari ve belirli CPCL/ESC-POS modellerini (ZQ200 series, ZQ112, ZQ120, ZR118, ZR138) destekler; `Zebra Assist` ozelligi ile yapilandirma dogrudan Zebra destek ekibine gonderilebilir (kaynak: Printer Setup Utility for Android User Guide, https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/psu-android-ug-en.pdf).

#### 3.3 Printer Profile Manager Enterprise (PPME)

Aginizdaki tum Zebra DNA yazicilarini herhangi bir yerden, herhangi bir zamanda yonetmenizi saglayan **tarayici tabanli (browser-based)** kurumsal uzak yonetim cozumudur (kaynak: https://www.zebra.com/us/en/software/printer-software/profile-manager-enterprise.html).

- **Baslica yetenekler:** Agdaki Zebra DNA yazicilarini kesfetme (discovery), tarayiciden yapilandirma olusturup zamanlanmis sekilde dagitma, her yaziciya **built-in, direct encrypted connection**, ve WLAN sertifikalarini otomatik yenileyen **Automated Wi-Fi Certificate Management**.
- **Baglanti kanali:** Yazici, PPME sunucusuna baglanmak icin **HTTPS** (Weblink) kullanir ve baglanirken hostname verification yapar; Advanced Printer Connection **SHA-2** sertifikalari kullanir (kaynak: PPME User Guide / Zebra, https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/ppme-ig-en.pdf). Baglanti sorunlari `Weblink Info` / `Force reconnect` ile ayiklanir.
- **On kosul:** Yazicilar **Link-OS 5.0 veya uzeri** olmalidir (kaynak: https://www.zebra.com/us/en/software/printer-software/profile-manager-enterprise.html).
- **Lisanslama:** Yazici sayisina gore olceklenir (ornek lisans kademeleri 1-25'ten 1-1500 yaziciya kadar); tam ozellikli 60-gunluk deneme sunulur (kaynak: https://www.zebra.com/us/en/support-downloads/software/printer-software/profile-manager-enterprise.html).

#### 3.4 ZebraNet Bridge Enterprise (eski/legacy — End of Sale)

IT ekiplerinin dagitik Zebra yazicilarini tek bir PC'den merkezi olarak dagitmasini, yonetmesini ve izlemesini saglayan Windows tabanli yazilimdir (kaynak: https://www.zebra.com/us/en/software/printer-software/zebranet-bridge-enterprise.html).

- **Onemli:** Resmi urun sayfasinda **"End of Sale Notice"** yer alir; urun satistan kaldirilmaktadir ancak mevcut musteriler desteklenmeye devam eder. Yeni kurulumlar icin yerini **PPME** ve **Zebra Nucleus** alir.
- **Baglanti kanali / protokol:** Yazici uyarilarini **SNMP** ve **TCP/IP** uzerinden yakalar (alert logging via SNMP and TCP/IP) ve agdaki yazicilari yapilandirilabilir bir **discovery port** ile otomatik kesfeder (kaynak: https://www.zebra.com/content/dam/zebra_dam/en/fact-sheet/zebranet-bridge-enterprise-fact-sheet-en-us.pdf; ayrica supportcommunity.zebra.com/s/article/Discover-and-Configure-TCP-IP-Settings-Using-ZebraNet-Bridge).
- **Ozellikler:** application heartbeat, gorsel uyarilar (visual alerts), surukle-birak dosya kopyalama, ZebraLink-enabled yazicilar ve ZebraNet print server'lari gercek zamanli izleme.

#### 3.5 Zebra Nucleus (birlesik/bulut yonetim platformu)

**Zebra Nucleus**, Zebra'nin katma degerli DNA yazilim ekosistemini birlestirerek cihaz filolarinin kurulum, guvenlik, yonetim ve optimizasyonunu tek bir platformda basitlestiren birlesik bir platformdur (kaynak: https://www.zebra.com/gb/en/support-downloads/software/zebra-nucleus.html). Yazicilar filoya **Nucleus Connector** uygulamasi ile kaydedilir (enrollment). Modern, bulut merkezli filo yonetimi icin ZebraNet Bridge Enterprise'in yerini alan yaklasimdir.

#### 3.6 Cloud Connect (Weblink)

Link-OS yazicilarda, yazici ile on-prem veya bulut uygulamalari arasinda ara katman (middleware) olmadan dogrudan, guvenli iletisim saglayan bir firmware ozelligidir (kaynak: https://www.zebra.com/us/en/software/printer-software/cloud-connect.html).

- **Protokoller:** **WebSocket** (cift yonlu iletisim) ve **HTTPS** (sifreli baglanti); firewall-friendly protokoller sayesinde ozel yapilandirma gerektirmeden mevcut aglara entegre olur.
- **Kapsam:** Link-OS Basic modelleri disindaki tum Link-OS yazicilarda mevcuttur.
- PPME, SendFileToPrinter API, AirWatch Connector ve VisibilityIQ gibi urunler Cloud Connect uzerinden guvenli iletisim kurar. Bulut baski icin **SendFileToPrinter API**, ZPL komutlarini iceren dosyalari (10 MB'a kadar) herhangi bir Print DNA yaziciya gonderebilir (kaynak: https://developer.zebra.com/blog/use-sendfiletoprinter-api-your-cloud-based-printing-needs).

#### 3.7 Zebra Savanna / Zebra Data Services

**Zebra Savanna**, Zebra cihazlarindan ve sensorlerinden gercek zamanli veri toplayip analiz eden bir veri zekasi platformudur. **Zebra Data Services**, Savanna'nin zenginlestirilmis API katmanidir ve baglantili cihazlardan verileri bulut tabanli, birlesik API'lerle disari acar (kaynak: https://developer.zebra.com/content/data-services). Gelistiricilerin cihaz verisi uzerine olceklenebilir uygulamalar kurmasi icindir.

#### 3.8 Zebra OneCare (destek/servis) ve VisibilityIQ OneCare

**Zebra OneCare**, uretici garantisinin otesine gecen kapsamli bir destek/servis sozlesmesidir; normal asinma ve kazara hasari kapsar, teknik ve yazilim destegi, onarim, Android guvenlik guncellemeleri ve LifeGuard raporlarini icerir (kaynak: https://www.zebra.com/us/en/services/support-services/zebra-onecare-support-services.html).

Zebra OneCare tek bir ikili kademe degildir; yazicilar icin **baslica iki bakim plani Essential ve Select** olmakla birlikte, urun ailesi bununla sinirli degildir. Genel OneCare portfoyu ayrica **Special Value (SV)** ve tam ozellestirilebilir **Premier** kademelerini, bunun yaninda bagimsiz **Technical & Software Support (TSS)** ve **On-Site Support** seceneklerini de icerir (kaynak: https://www.zebra.com/us/en/services/support-services/zebra-onecare-support-services.html; ayrica "Zebra OneCare Essential and Select Maintenance Plans" fact sheet, https://www.zebra.com/content/dam/zebra_dam/en/fact-sheet/zebra-onecare-essential-and-select-support-services-fact-sheet-a4.pdf). Kisaca: **Essential** temel kademedir ( or. 3 is gunu depo onarimi, comprehensive coverage), **Select** buna 7/24 canli telefon destegi ve ertesi is gunu "like new" cihaz degisimi ekler, **Special Value (SV)** deger seviyesi cihazlar icin ekonomik bir secenektir ve **Premier** tamamen ozellestirilebilir bir pakettir.

Onarim, destek vakalari, sozlesmeler ve raporlara bulut tabanli bir panelden erisim **VisibilityIQ OneCare** ile saglanir (kaynak: https://www.zebra.com/us/en/support-downloads/services/visibilityiq-support/visibilityiq-onecare-support.html).

### 4. Araclarin Ozet Tablosu (islev + kanal)

| Arac | Tur | Platform | Baglanti / kanal | Kaynak URL |
|------|-----|----------|------------------|------------|
| Zebra Setup Utilities (ZSU) | Yerel kurulum araci | Windows | USB, LAN, Bluetooth | zebra.com/.../zebra-setup-utility.html |
| Zebra Nucleus Connector | Mobil kurulum + enrollment | Android, iOS | Bluetooth Classic, network, USB OTG, NFC | zebra.com/.../zebra-nucleus-connector.html |
| Printer Profile Manager Enterprise (PPME) | On-prem fleet management (browser) | Web arayuzu | HTTPS (Weblink), SHA-2 | zebra.com/.../profile-manager-enterprise.html |
| ZebraNet Bridge Enterprise (End of Sale) | Legacy fleet management | Windows | SNMP, TCP/IP, discovery port | zebra.com/.../zebranet-bridge-enterprise.html |
| Zebra Nucleus | Birlesik/bulut fleet management | Bulut / web | Cloud Connect (HTTPS/WebSocket) | zebra.com/gb/.../zebra-nucleus.html |
| Cloud Connect (Weblink) | Firmware baglanti ozelligi | Yazici firmware | WebSocket + HTTPS | zebra.com/.../cloud-connect.html |
| Zebra Savanna / Data Services | Bulut veri/API platformu | Bulut | Unified cloud APIs | developer.zebra.com/content/data-services |
| Zebra OneCare + VisibilityIQ OneCare | Destek/servis (Essential, Select, SV, Premier + TSS/On-Site) + bulut pano | Sozlesme / bulut pano | Cloud dashboard | zebra.com/.../zebra-onecare-support-services.html |

### 5. Yerinde (On-Prem) vs Bulut Yonetim Karsilastirmasi

| Kriter | Yerinde (On-Prem) | Bulut (Cloud) |
|--------|-------------------|----------------|
| Tipik araclar | ZSU (yerel), PPME (kurumun kendi sunucusunda barinan browser uygulamasi), ZebraNet Bridge Enterprise (legacy) | Zebra Nucleus, VisibilityIQ OneCare, Savanna Data Services; taban katman Cloak/Cloud Connect (Weblink) |
| Barindirma | Musterinin kendi sunucu/PC'si ve agi | Zebra tarafindan barindirilan bulut |
| Erisim | Genellikle kurum agindan (LAN/VPN) | Internet uzerinden her yerden |
| Baglanti | LAN/USB/Bluetooth, SNMP/TCP; PPME HTTPS/Weblink | Cloud Connect ile firewall-friendly WebSocket/HTTPS |
| Guclu yanlari | Veri kurum agi icinde kalir; internet baglantisiz da calisir | Kolay olceklenir, middleware gerektirmez, uzaktan/coklu-site yonetim |
| Ornek senaryo | Tek tesis, siki IT/veri politikalari | Cok tesisli, dagitik filo, saha cihazlari |

> Not: PPME "browser-based, anywhere-anytime" erisim sunar ancak tipik olarak kurumun kendi altyapisinda calistirilir; bulut merkezli, Zebra tarafindan barindirilan filo yonetimi icin yonlendirilen guncel urun **Zebra Nucleus**'tur (kaynaklar: https://www.zebra.com/us/en/software/printer-software/profile-manager-enterprise.html, https://www.zebra.com/gb/en/support-downloads/software/zebra-nucleus.html).

---

## Kaynaklar

- [Zebra Link-OS](https://www.zebra.com/us/en/software/printer-software/link-os.html)
- [Link-OS Multiplatform SDK](https://www.zebra.com/us/en/support-downloads/software/printer-software/link-os-multiplatform-sdk.html)
- [Zebra Print DNA (Zebra DNA for Printers)](https://www.zebra.com/us/en/software/printer-software/print-dna.html)
- [Zebra Setup Utilities](https://www.zebra.com/us/en/software/printer-software/zebra-setup-utility.html)
- [Zebra Nucleus Connector](https://www.zebra.com/us/en/software/printer-software/zebra-nucleus-connector.html)
- [Printer Setup Utility for Android User Guide (PDF)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/psu-android-ug-en.pdf)
- [Printer Profile Manager Enterprise (PPME)](https://www.zebra.com/us/en/software/printer-software/profile-manager-enterprise.html)
- [PPME User/Install Guide (PDF)](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/ppme-ig-en.pdf)
- [PPME download and licensing](https://www.zebra.com/us/en/support-downloads/software/printer-software/profile-manager-enterprise.html)
- [ZebraNet Bridge Enterprise](https://www.zebra.com/us/en/software/printer-software/zebranet-bridge-enterprise.html)
- [ZebraNet Bridge Enterprise Fact Sheet (PDF)](https://www.zebra.com/content/dam/zebra_dam/en/fact-sheet/zebranet-bridge-enterprise-fact-sheet-en-us.pdf)
- [Zebra Nucleus](https://www.zebra.com/gb/en/support-downloads/software/zebra-nucleus.html)
- [Cloud Connect](https://www.zebra.com/us/en/software/printer-software/cloud-connect.html)
- [Use the SendFileToPrinter API for cloud-based printing](https://developer.zebra.com/blog/use-sendfiletoprinter-api-your-cloud-based-printing-needs)
- [Zebra Data Services](https://developer.zebra.com/content/data-services)
- [Zebra OneCare Support Services](https://www.zebra.com/us/en/services/support-services/zebra-onecare-support-services.html)
- [Zebra OneCare Essential and Select Maintenance Plans Fact Sheet (PDF)](https://www.zebra.com/content/dam/zebra_dam/en/fact-sheet/zebra-onecare-essential-and-select-support-services-fact-sheet-a4.pdf)
- [VisibilityIQ OneCare](https://www.zebra.com/us/en/support-downloads/services/visibilityiq-support/visibilityiq-onecare-support.html)


> **Güven düzeyi:** Yüksek · **Kaynak sayısı:** 18
>
> **Doğrulanamayan / eksik noktalar:**
>  - Orijinal keyFacts ve sources listeleri gorevde verilmedigi icin bunlar bolum icerigine gore yeniden olusturuldu; onceki numaralandirma (or. Fact 12) birebir korunamamis olabilir.
>  - OneCare kademelerinin tam kapsam/response-time ayrintilari ulke ve cihaz tipine (yazici vs mobil bilgisayar) gore degisebilir; kesin kapsam icin ilgili bolgesel fact sheet dogrulanmalidir.
