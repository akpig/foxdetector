# <img src="../assets/foxdetector-logo.png" width="40" height="40" align="absmiddle" style="vertical-align: middle; transform: translateY(-0.06em);" alt=""> FoxDetector · Ücretsiz Proxy Düğümü Abonelikleri

FoxDetector, herkese açık kaynaklardan proxy düğümleri toplayan ve her düğümü Xray ve sing-box ile ayrı ayrı test eden ücretsiz bir platformdur. Clash/Mihomo, V2Ray ve sing-box aboneliklerini alabilir, test sonuçlarını protokole veya çıkış konumuna göre inceleyebilirsiniz.

**[İlk 500 düğümü görün ve abonelik alın](https://www.foxdetector.com/tr-tr/top500/?utm_campaign=repository&utm_content=readme_top500_primary&utm_medium=referral&utm_source=github)**

[Çıkış konumları](https://www.foxdetector.com/tr-tr/location/?utm_campaign=repository&utm_content=readme_countries&utm_medium=referral&utm_source=github) · [İstemci kurulum kılavuzu](https://www.foxdetector.com/tr-tr/clients/?utm_campaign=repository&utm_content=readme_clients&utm_medium=referral&utm_source=github)

**Diller**  
[English](../README.md) · [العربية](../ar/README.md) · [简体中文](../zh-cn/README.md) · [繁體中文](../zh-hant/README.md) · [日本語](../ja/README.md) · [فارسی](../fa-ir/README.md) · [Русский](../ru-ru/README.md) · **Türkçe** · [اردو](../ur-pk/README.md) · [Tiếng Việt](../vi-vn/README.md)

[İlk 500](top500.md) · [Çıkış konumları](countries/README.md) · [Protokoller](protocols/README.md)

## En güncel veriler

**Son testin tamamlanma zamanı** · 2027-01-02 00:29:01 UTC

**Testi geçen düğümler** · 6142  
**Çıkış konumları** · 71  
**Protokoller** · 7  
**Önerilen düğümler** · 500  
**Toplam düğüm** · 88142  
**Benzersiz düğümler** · 50341  
**Kararlı** · 5395  
**Protokoller** · AnyTLS, Hysteria2, Shadowsocks, Trojan, TUIC, VLESS, VMess  
**Başarı oranı** · 95.4% (81580/85543)  
**Seçilen çekirdek** · Xray 5645 · sing-box 497 · Bilinmiyor 0

[İstatistik](https://www.foxdetector.com/tr-tr/statistics/?utm_campaign=repository&utm_content=readme_statistics&utm_medium=referral&utm_source=github)

## Hangi aboneliği seçmeliyim?

| İstemci | Abonelik biçimi | Kılavuz |
| --- | --- | --- |
| Clash / Mihomo (Clash Verge Rev, FlClash, Clash Meta for Android, NekoBox for Android, Karing, Clash Mi) | YAML | [Kılavuz](https://www.foxdetector.com/tr-tr/clients/?utm_campaign=repository&utm_content=readme_format_clash&utm_medium=referral&utm_source=github) |
| V2Ray (v2rayN, v2rayNG) | Base64 | [Kılavuz](https://www.foxdetector.com/tr-tr/clients/?utm_campaign=repository&utm_content=readme_format_v2ray&utm_medium=referral&utm_source=github) |
| sing-box (Hiddify) | JSON | [Kılavuz](https://www.foxdetector.com/tr-tr/clients/?utm_campaign=repository&utm_content=readme_format_singbox&utm_medium=referral&utm_source=github) |

Clash / Mihomo için tam YAML profili, sing-box için tam JSON yapılandırması, v2rayN ve diğer uyumlu istemciler için Base64 aboneliği seçin. İstemcinizin içe aktarabildiği biçimi kullanın.

## Dünya genelinde ilk 500 önizlemesi

| Sıra | Düğüm | Çıkış konumu | Protokol | Gecikme ve test konumu | Art arda başarılı testler | Son test sonuçları |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 🇨🇦 Kanada · G41R | 🇨🇦 Kanada | Shadowsocks | 94 ms (🇫🇷 Fransa) | 20 | 28/28 |
| 2 | 🇱🇺 Lüksemburg · 9P8G | 🇱🇺 Lüksemburg | Shadowsocks | 13 ms (🇫🇷 Fransa) | 20 | 22/22 |
| 3 | 🇩🇪 Almanya · MGZ3 | 🇩🇪 Almanya | Shadowsocks | 18 ms (🇫🇷 Fransa) | 20 | 28/28 |
| 4 | 🇪🇪 Estonya · V09P | 🇪🇪 Estonya | Shadowsocks | 11 ms (🇫🇷 Fransa) | 20 | 28/28 |
| 5 | 🇺🇸 Amerika Birleşik Devletleri · Z1P8 | 🇺🇸 Amerika Birleşik Devletleri | Shadowsocks | 84 ms (🇫🇷 Fransa) | 20 | 28/28 |

[Tam sıralamayı ve aktarma seçeneklerini gör](https://www.foxdetector.com/tr-tr/top500/?utm_campaign=repository&utm_content=readme_top500_after_preview&utm_medium=referral&utm_source=github) · [Sıralama önizlemesine göz at](top500.md)

## Sık sorulan sorular

### Hangi aboneliği seçmeliyim?

Clash / Mihomo için tam YAML profili, sing-box için tam JSON yapılandırması, v2rayN ve diğer uyumlu istemciler için Base64 aboneliği seçin. İstemcinizin içe aktarabildiği biçimi kullanın.

### “Şu anda kullanılabilir tüm düğümler” ne demek?

Seçilen çıkış konumuna veya protokole uyan, güncel listede bulunan ve son geçerli testi geçen düğümleri kapsar.

### Bunlar en hızlı düğümler mi?

Hayır. Önce art arda başarı ve gecikme değişimi, sonra güncel gecikme, başarılı ölçüm noktaları ve son başarı zamanı değerlendirilir.

### Düğüm sayısı neden istemciye göre değişiyor?

İstemciler farklı protokol, taşıma ve güvenlik ayarı birleşimlerini destekler. Uyumsuz düğümler aboneliğe eklenmez.

### Aboneliği içe aktardıktan sonra neden düğüm görünmüyor?

Bağlantının istemcinizle uyumlu biçimde olduğunu kontrol edin, ardından içe aktarılan profili veya abonelik grubunu yenileyip etkinleştirin. Liste hâlâ boşsa istemcinizin düğümlerin protokollerini ve taşıma ayarlarını desteklediğini kontrol edin. Sitedeki son test zamanı düğümlerin ne zaman sınandığını gösterir. Daha önce testi geçen bir düğüm erişilemez hâle gelebilir.

### Sorumluluk reddi

İşletmeciler bağlantıları kaydedebilir. Yetkiyi ve işletmeciyi doğrulayın. Güvenmediğiniz düğümlere hassas veri göndermeyin. Sızan anahtarları iptal edin.

[FoxDetector’ı aç](https://www.foxdetector.com/tr-tr/?utm_campaign=repository&utm_content=readme_home&utm_medium=referral&utm_source=github) · [Test yöntemi](https://www.foxdetector.com/tr-tr/methodology/?utm_campaign=repository&utm_content=readme_methodology&utm_medium=referral&utm_source=github)

