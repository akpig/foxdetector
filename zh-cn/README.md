# <img src="../assets/foxdetector-logo.png" width="40" height="40" align="absmiddle" style="vertical-align: middle; transform: translateY(-0.06em);" alt=""> FoxDetector | 狐探 · 免费代理节点订阅

FoxDetector（狐探）是一个免费的代理节点聚合与检测平台，使用 Xray 和 sing-box 双内核独立检测公开来源的代理节点。提供 Clash/Mihomo、V2Ray 和 sing-box 订阅，支持按协议和出口地区浏览检测结果。

**[查看 Top 500 并获取订阅](https://www.foxdetector.com/zh-cn/top500/?utm_campaign=repository&utm_content=readme_top500_primary&utm_medium=referral&utm_source=github)**

[出口位置](https://www.foxdetector.com/zh-cn/location/?utm_campaign=repository&utm_content=readme_countries&utm_medium=referral&utm_source=github) · [客户端导入指南](https://www.foxdetector.com/zh-cn/clients/?utm_campaign=repository&utm_content=readme_clients&utm_medium=referral&utm_source=github)

**语言**  
[English](../README.md) · [العربية](../ar/README.md) · **简体中文** · [繁體中文](../zh-hant/README.md) · [日本語](../ja/README.md) · [فارسی](../fa-ir/README.md) · [Русский](../ru-ru/README.md) · [Türkçe](../tr-tr/README.md) · [اردو](../ur-pk/README.md) · [Tiếng Việt](../vi-vn/README.md)

[全球 Top 500](top500.md) · [出口位置](countries/README.md) · [协议](protocols/README.md)

## 最新检测快照

**最近检测完成** · 2027-01-02 06:24:41 UTC

**通过节点** · 6620  
**出口位置** · 74  
**协议** · 7  
**推荐节点** · 500  
**总节点数** · 85709  
**去重节点数** · 48517  
**稳定节点** · 5384  
**协议** · AnyTLS, Hysteria2, Shadowsocks, Trojan, TUIC, VLESS, VMess  
**检测通过率** · 96.3% (82333/85510)  
**采用内核** · Xray 6043 · sing-box 577 · 未知 0

[数据统计](https://www.foxdetector.com/zh-cn/statistics/?utm_campaign=repository&utm_content=readme_statistics&utm_medium=referral&utm_source=github)

## 该选哪种订阅？

| 客户端 | 订阅格式 | 教程 |
| --- | --- | --- |
| Clash / Mihomo (Clash Verge Rev, FlClash, Clash Meta for Android, NekoBox for Android, Karing, Clash Mi) | YAML | [教程](https://www.foxdetector.com/zh-cn/clients/?utm_campaign=repository&utm_content=readme_format_clash&utm_medium=referral&utm_source=github) |
| V2Ray (v2rayN, v2rayNG) | Base64 | [教程](https://www.foxdetector.com/zh-cn/clients/?utm_campaign=repository&utm_content=readme_format_v2ray&utm_medium=referral&utm_source=github) |
| sing-box (Hiddify) | JSON | [教程](https://www.foxdetector.com/zh-cn/clients/?utm_campaign=repository&utm_content=readme_format_singbox&utm_medium=referral&utm_source=github) |

Clash / Mihomo 选完整 YAML 配置，sing-box 选完整 JSON 配置，v2rayN 等兼容客户端选 Base64 订阅。请按客户端支持的导入格式选择。

## 全球 Top 500 预览

| 排名 | 节点 | 出口位置 | 协议 | 观察点延时 | 连续通过 | 近期通过记录 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 🇨🇦 加拿大 · G41R | 🇨🇦 加拿大 | Shadowsocks | 90 ms (🇫🇷 法国) | 20 | 28/28 |
| 2 | 🇱🇺 卢森堡 · 9P8G | 🇱🇺 卢森堡 | Shadowsocks | 11 ms (🇫🇷 法国) | 20 | 23/23 |
| 3 | 🇨🇦 加拿大 · 1HZK | 🇨🇦 加拿大 | Shadowsocks | 93 ms (🇫🇷 法国) | 20 | 28/28 |
| 4 | 🇩🇪 德国 · MGZ3 | 🇩🇪 德国 | Shadowsocks | 17 ms (🇫🇷 法国) | 20 | 28/28 |
| 5 | 🇪🇪 爱沙尼亚 · V09P | 🇪🇪 爱沙尼亚 | Shadowsocks | 12 ms (🇫🇷 法国) | 20 | 28/28 |

[查看完整榜单和导入方式](https://www.foxdetector.com/zh-cn/top500/?utm_campaign=repository&utm_content=readme_top500_after_preview&utm_medium=referral&utm_source=github) · [浏览榜单预览](top500.md)

## 常见问题

### 该选哪种订阅？

Clash / Mihomo 选完整 YAML 配置，sing-box 选完整 JSON 配置，v2rayN 等兼容客户端选 Base64 订阅。请按客户端支持的导入格式选择。

### “全部当前可用”是什么意思？

指属于该出口位置或链接类型、仍在当前节点集合中且通过最近一次有效检测的节点。

### Top 500 是否代表速度最快？

不是。推荐首先考虑连续成功和延时波动，再考虑当前延时、通过观察点数和最近通过时间。

### 为什么不同客户端的节点数不同？

不同客户端能够安全表达的协议、传输和安全参数不同，生成订阅时会排除无法兼容的节点。

### 导入订阅后没有节点怎么办？

先确认订阅地址与客户端支持的格式匹配，再刷新并启用已导入的配置或订阅分组。如果列表仍为空，检查客户端是否支持节点的协议和传输设置。可查看网站的最近检测时间，了解节点何时测过。此前通过检测的节点也可能失效。

### 免责声明

第三方节点可能记录连接信息。请核实运营者和使用权限，避免通过不可信节点传输敏感信息。发现凭证泄露时，请先撤销或更换凭证。

[打开狐探](https://www.foxdetector.com/zh-cn/?utm_campaign=repository&utm_content=readme_home&utm_medium=referral&utm_source=github) · [查看检测方法](https://www.foxdetector.com/zh-cn/methodology/?utm_campaign=repository&utm_content=readme_methodology&utm_medium=referral&utm_source=github)

