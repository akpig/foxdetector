# <img src="../assets/foxdetector-logo.png" width="40" height="40" align="absmiddle" style="vertical-align: middle; transform: translateY(-0.06em);" alt=""> FoxDetector | 狐探 · 免費代理節點訂閱

FoxDetector（狐探）是免費的代理節點彙整與檢測平台，使用 Xray 和 sing-box 兩套核心分別檢測公開來源的代理節點。你可以取得 Clash/Mihomo、V2Ray 和 sing-box 訂閱，並依協定或出口地區瀏覽檢測結果。

**[查看 Top 500 並取得訂閱](https://www.foxdetector.com/zh-hant/top500/?utm_campaign=repository&utm_content=readme_top500_primary&utm_medium=referral&utm_source=github)**

[出口位置](https://www.foxdetector.com/zh-hant/location/?utm_campaign=repository&utm_content=readme_countries&utm_medium=referral&utm_source=github) · [用戶端匯入指南](https://www.foxdetector.com/zh-hant/clients/?utm_campaign=repository&utm_content=readme_clients&utm_medium=referral&utm_source=github)

**語言**  
[English](../README.md) · [العربية](../ar/README.md) · [简体中文](../zh-cn/README.md) · **繁體中文** · [日本語](../ja/README.md) · [فارسی](../fa-ir/README.md) · [Русский](../ru-ru/README.md) · [Türkçe](../tr-tr/README.md) · [اردو](../ur-pk/README.md) · [Tiếng Việt](../vi-vn/README.md)

[全球 Top 500](top500.md) · [出口位置](countries/README.md) · [通訊協定](protocols/README.md)

## 最新檢測快照

**最近完成檢測** · 2027-01-02 06:24:41 UTC

**通過節點** · 6620  
**出口位置** · 74  
**通訊協定** · 7  
**推薦節點** · 500  
**節點總數** · 85709  
**不重複節點** · 48517  
**穩定節點** · 5384  
**通訊協定** · AnyTLS, Hysteria2, Shadowsocks, Trojan, TUIC, VLESS, VMess  
**檢測通過率** · 96.3% (82333/85510)  
**採用核心** · Xray 6043 · sing-box 577 · 未知 0

[資料統計](https://www.foxdetector.com/zh-hant/statistics/?utm_campaign=repository&utm_content=readme_statistics&utm_medium=referral&utm_source=github)

## 該選哪種訂閱？

| 用戶端 | 訂閱格式 | 教學 |
| --- | --- | --- |
| Clash / Mihomo (Clash Verge Rev, FlClash, Clash Meta for Android, NekoBox for Android, Karing, Clash Mi) | YAML | [教學](https://www.foxdetector.com/zh-hant/clients/?utm_campaign=repository&utm_content=readme_format_clash&utm_medium=referral&utm_source=github) |
| V2Ray (v2rayN, v2rayNG) | Base64 | [教學](https://www.foxdetector.com/zh-hant/clients/?utm_campaign=repository&utm_content=readme_format_v2ray&utm_medium=referral&utm_source=github) |
| sing-box (Hiddify) | JSON | [教學](https://www.foxdetector.com/zh-hant/clients/?utm_campaign=repository&utm_content=readme_format_singbox&utm_medium=referral&utm_source=github) |

Clash / Mihomo 請選完整 YAML 設定檔，sing-box 請選完整 JSON 設定檔，v2rayN 等相容用戶端請選 Base64 訂閱。請依用戶端支援的匯入格式選擇。

## 全球 Top 500 預覽

| 排名 | 節點 | 出口位置 | 通訊協定 | 觀測點延遲 | 連續通過 | 近期通過紀錄 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 🇨🇦 加拿大 · G41R | 🇨🇦 加拿大 | Shadowsocks | 90 ms (🇫🇷 法國) | 20 | 28/28 |
| 2 | 🇱🇺 盧森堡 · 9P8G | 🇱🇺 盧森堡 | Shadowsocks | 11 ms (🇫🇷 法國) | 20 | 23/23 |
| 3 | 🇨🇦 加拿大 · 1HZK | 🇨🇦 加拿大 | Shadowsocks | 93 ms (🇫🇷 法國) | 20 | 28/28 |
| 4 | 🇩🇪 德國 · MGZ3 | 🇩🇪 德國 | Shadowsocks | 17 ms (🇫🇷 法國) | 20 | 28/28 |
| 5 | 🇪🇪 愛沙尼亞 · V09P | 🇪🇪 愛沙尼亞 | Shadowsocks | 12 ms (🇫🇷 法國) | 20 | 28/28 |

[查看完整排行榜和匯入方式](https://www.foxdetector.com/zh-hant/top500/?utm_campaign=repository&utm_content=readme_top500_after_preview&utm_medium=referral&utm_source=github) · [瀏覽排行榜預覽](top500.md)

## 常見問題

### 該選哪種訂閱？

Clash / Mihomo 請選完整 YAML 設定檔，sing-box 請選完整 JSON 設定檔，v2rayN 等相容用戶端請選 Base64 訂閱。請依用戶端支援的匯入格式選擇。

### 「所有目前可用」是什麼意思？

指符合該出口位置或協定、仍在目前節點清單中，且通過最近一次有效偵測的節點。

### 這些是最快的節點嗎？

不一定。排名優先考量連續通過及延遲波動，再考量目前延遲、通過的觀測點及最近通過時間。

### 為什麼不同用戶端的節點數不同？

各用戶端支援的協定、傳輸方式及安全設定組合不同。不相容的節點會從對應訂閱中排除。

### 匯入訂閱後沒有節點怎麼辦？

先確認訂閱網址符合用戶端支援的格式，再更新並啟用已匯入的設定或訂閱群組。如果清單仍是空的，請檢查用戶端是否支援節點的通訊協定和傳輸設定。網站的最近檢測時間可供查閱。先前通過檢測的節點仍可能失效。

### 免責聲明

業者可能記錄連線。請確認營運者及權限，避免透過不可信節點傳送敏感資料。憑證外洩請立即撤銷。

[開啟狐探](https://www.foxdetector.com/zh-hant/?utm_campaign=repository&utm_content=readme_home&utm_medium=referral&utm_source=github) · [查看檢測方法](https://www.foxdetector.com/zh-hant/methodology/?utm_campaign=repository&utm_content=readme_methodology&utm_medium=referral&utm_source=github)

