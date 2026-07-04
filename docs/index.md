# Zebra Yazıcı Yönetimi — Teknik Dökümantasyon

Zebra yazıcılarının **merkezî / uzaktan yönetimi** üzerine, ağırlıklı olarak **resmi Zebra kaynaklarından** derlenmiş ve **çok-ajanlı doğrulama** ile fact-check edilmiş bir teknik bilgi bütünü.

!!! info "Bağlam"
    Bir MDM firması olarak, ağa bağlı (WiFi) Zebra yazıcı filosunu (~432 adet **ZQ630 Plus**) merkezî yönetecek güvenli ve ölçeklenebilir bir platform tasarlamak. Araştırma **SNMP** ekseninde başlayıp tüm yönetim kanallarını (SGD/ZPL over TCP, FTP/Mirror, Weblink/bulut, Android/Bluetooth) kapsayacak şekilde genişletildi.

## Nereden başlamalı?

<div class="grid cards" markdown>

-   :material-book-open-variant:{ .lg .middle } **Temel Kavramlar**

    ---

    Ekosistem, iletişim kanalları, SGD & ZPL komutları — yönetimin ABC'si.

    [:octicons-arrow-right-24: Genel bakış](01-genel-bakis-ekosistem.md)

-   :material-lan-connect:{ .lg .middle } **SNMP & İzleme**

    ---

    MIB / OID'ler, durum sorgulama, alarmlar; neyin nasıl okunduğu.

    [:octicons-arrow-right-24: SNMP yönetimi](05-snmp-yonetimi.md)

-   :material-shield-lock:{ .lg .middle } **Güvenlik & EU RED**

    ---

    Protected Mode, PrintSecure, sertifika yaşam döngüsü — geleceğe uyum.

    [:octicons-arrow-right-24: Güvenlik](10-guvenlik-eu-red-protected-mode.md)

-   :material-sitemap:{ .lg .middle } **Mimari & Yol Haritası**

    ---

    Kanal→yetenek matrisi, hibrit push-merkezli mimari önerisi, fazlar.

    [:octicons-arrow-right-24: Mimari değerlendirme](27-mimari-kararlar-ve-yol-haritasi-guncelleme.md)

-   :material-magnify-scan:{ .lg .middle } **Rakip Analizi**

    ---

    "Spooler" ürününün mimari, veri modeli ve güvenlik analizi.

    [:octicons-arrow-right-24: Rakip analizi](14-rakip-analizi-spooler.md)

-   :material-link-variant:{ .lg .middle } **Kaynakça**

    ---

    Tüm resmi Zebra kaynakları, konuya göre gruplu.

    [:octicons-arrow-right-24: Kaynaklar](kaynaklar.md)

</div>

## Öne çıkan bulgular

!!! abstract "Özet"
    - **Yönetim çok kanallıdır:** SNMP (izleme) + TCP 6101/9100 SGD/ZPL (komut) + FTP/Mirror/Weblink (firmware) + Android/Bluetooth (mobil). "SNMP projesi" aslında hibrittir.
    - **Zebra'yı SNMP ile tanı:** `sysObjectID = 1.3.6.1.4.1.10642.1.1`, kurumsal numara **10642**.
    - **Mobil (ZQ630 Plus):** birincil ham baskı portu **6101**; pil telemetrisi (`power.*`) birinci sınıf izleme ekseni.
    - **EU RED / Protected Mode:** yeni Zebra'lar kutudan admin şifresi zorunlu, firmware indirme varsayılan kapalı → klasik auth'suz mimariyi kırar.
    - **Önerilen mimari:** hibrit, **push-merkezli** (outbound MQTTS + Weblink); doğrudan SNMP/9100 yalnızca staging.

!!! note "Belgelerin niteliği"
    Bölümlerin çoğu (**01–13, 17–26**) *nötr bilgi/referans*tır — yönetimde **neyin mümkün olduğunu** anlatır, tek bir yolu dayatmaz. Yalnızca **[15](15-yol-haritasi.md)** (yol haritası) ve **[27](27-mimari-kararlar-ve-yol-haritasi-guncelleme.md)** (mimari) *öneri* niteliğindedir; bunlar da seçenekleri karşılaştırıp gerekçeli bir tercih sunar, kesin dayatma değildir.

---

<small>:material-check-decagram: İçerik, iki tur çok-ajanlı araştırma + bağımsız doğrulama ile üretilmiştir. Her belgenin sonunda **güven düzeyi** ve **doğrulanamayan noktalar** belirtilir. Sürüme/modele bağlı değerler fiziksel cihaz/emülatörle teyit edilmelidir.</small>
