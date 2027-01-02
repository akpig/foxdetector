# <img src="assets/foxdetector-logo.png" width="40" height="40" align="absmiddle" style="vertical-align: middle; transform: translateY(-0.06em);" alt=""> FoxDetector · Free Proxy Node Subscriptions

FoxDetector is a free platform that collects proxy nodes from public sources and tests each node separately with Xray and sing-box. Get subscriptions for Clash/Mihomo, V2Ray and sing-box, or browse test results by protocol or exit location.

**[View the Top 500 and get a subscription](https://www.foxdetector.com/top500/?utm_campaign=repository&utm_content=readme_top500_primary&utm_medium=referral&utm_source=github)**

[Exit locations](https://www.foxdetector.com/location/?utm_campaign=repository&utm_content=readme_countries&utm_medium=referral&utm_source=github) · [Client setup guide](https://www.foxdetector.com/clients/?utm_campaign=repository&utm_content=readme_clients&utm_medium=referral&utm_source=github) · [简体中文](zh-cn/README.md)

**Languages**  
**English** · [العربية](ar/README.md) · [简体中文](zh-cn/README.md) · [繁體中文](zh-hant/README.md) · [日本語](ja/README.md) · [فارسی](fa-ir/README.md) · [Русский](ru-ru/README.md) · [Türkçe](tr-tr/README.md) · [اردو](ur-pk/README.md) · [Tiếng Việt](vi-vn/README.md)

[Top 500](top500.md) · [Exit locations](countries/README.md) · [Protocols](protocols/README.md)

## Latest snapshot

**Latest completed test** · 2027-01-02 00:29:01 UTC

**Passed nodes** · 6142  
**Exit locations** · 71  
**Protocols** · 7  
**Recommended nodes** · 500  
**Total nodes** · 88142  
**Unique nodes** · 50341  
**Stable** · 5395  
**Protocols** · AnyTLS, Hysteria2, Shadowsocks, Trojan, TUIC, VLESS, VMess  
**Test pass rate** · 95.4% (81580/85543)  
**Selected core** · Xray 5645 · sing-box 497 · Unknown 0

[Statistics](https://www.foxdetector.com/statistics/?utm_campaign=repository&utm_content=readme_statistics&utm_medium=referral&utm_source=github)

## Which subscription should I choose?

| Client | Format | Guide |
| --- | --- | --- |
| Clash / Mihomo (Clash Verge Rev, FlClash, Clash Meta for Android, NekoBox for Android, Karing, Clash Mi) | YAML | [Guide](https://www.foxdetector.com/clients/?utm_campaign=repository&utm_content=readme_format_clash&utm_medium=referral&utm_source=github) |
| V2Ray (v2rayN, v2rayNG) | Base64 | [Guide](https://www.foxdetector.com/clients/?utm_campaign=repository&utm_content=readme_format_v2ray&utm_medium=referral&utm_source=github) |
| sing-box (Hiddify) | JSON | [Guide](https://www.foxdetector.com/clients/?utm_campaign=repository&utm_content=readme_format_singbox&utm_medium=referral&utm_source=github) |

Use a full YAML profile for Clash / Mihomo, a full JSON configuration for sing-box, or a Base64 subscription for v2rayN and other compatible clients. Choose the format your client can import.

## Global Top 500 preview

| Rank | Node | Exit location | Protocol | Observed latency | Pass streak | Recent passes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 🇨🇦 Canada · G41R | 🇨🇦 Canada | Shadowsocks | 94 ms (🇫🇷 France) | 20 | 28/28 |
| 2 | 🇱🇺 Luxembourg · 9P8G | 🇱🇺 Luxembourg | Shadowsocks | 13 ms (🇫🇷 France) | 20 | 22/22 |
| 3 | 🇩🇪 Germany · MGZ3 | 🇩🇪 Germany | Shadowsocks | 18 ms (🇫🇷 France) | 20 | 28/28 |
| 4 | 🇪🇪 Estonia · V09P | 🇪🇪 Estonia | Shadowsocks | 11 ms (🇫🇷 France) | 20 | 28/28 |
| 5 | 🇺🇸 United States · Z1P8 | 🇺🇸 United States | Shadowsocks | 84 ms (🇫🇷 France) | 20 | 28/28 |

[See the full ranking and import options](https://www.foxdetector.com/top500/?utm_campaign=repository&utm_content=readme_top500_after_preview&utm_medium=referral&utm_source=github) · [Browse the ranking preview](top500.md)

## FAQ

### Which subscription should I choose?

Use a full YAML profile for Clash / Mihomo, a full JSON configuration for sing-box, or a Base64 subscription for v2rayN and other compatible clients. Choose the format your client can import.

### What does “all currently available” mean?

It means nodes in that exit location or protocol category that are still in the current inventory and passed their latest valid test.

### Are these the fastest nodes?

No. Ranking prioritizes consecutive passes and latency variation, then considers current latency, passing vantage points, and the most recent pass.

### Why do node counts differ by client?

Clients support different combinations of protocols, transports, and security settings. Incompatible nodes are excluded from each subscription.

### Why are there no nodes after I import a subscription?

Check that the link matches your client’s format, then refresh and enable the imported profile or subscription group. If it is still empty, check whether your client supports the nodes’ protocols and transport settings. The website’s latest detection time helps you check when nodes were tested. A previously passing node can become unavailable.

### Disclaimer

Operators may log connections. Verify ownership and permission before connecting. Avoid sending sensitive data through untrusted nodes. Revoke exposed credentials promptly.

[Open FoxDetector](https://www.foxdetector.com/?utm_campaign=repository&utm_content=readme_home&utm_medium=referral&utm_source=github) · [How testing works](https://www.foxdetector.com/methodology/?utm_campaign=repository&utm_content=readme_methodology&utm_medium=referral&utm_source=github)

