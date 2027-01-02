# <img src="../assets/foxdetector-logo.png" width="40" height="40" align="absmiddle" style="vertical-align: middle; transform: translateY(-0.06em);" alt=""> FoxDetector · 無料プロキシノードのサブスクリプション

FoxDetector は、公開されているプロキシノードを収集し、Xray と sing-box で個別に接続を検証する無料のサービスです。Clash/Mihomo、V2Ray、sing-box 用のサブスクリプションを取得したり、プロトコルや出口 IP の地域別に検証結果を確認したりできます。

**[Top 500 を見てサブスクリプションを取得](https://www.foxdetector.com/ja/top500/?utm_campaign=repository&utm_content=readme_top500_primary&utm_medium=referral&utm_source=github)**

[出口地域数](https://www.foxdetector.com/ja/location/?utm_campaign=repository&utm_content=readme_countries&utm_medium=referral&utm_source=github) · [クライアントへの追加ガイド](https://www.foxdetector.com/ja/clients/?utm_campaign=repository&utm_content=readme_clients&utm_medium=referral&utm_source=github)

**言語**  
[English](../README.md) · [العربية](../ar/README.md) · [简体中文](../zh-cn/README.md) · [繁體中文](../zh-hant/README.md) · **日本語** · [فارسی](../fa-ir/README.md) · [Русский](../ru-ru/README.md) · [Türkçe](../tr-tr/README.md) · [اردو](../ur-pk/README.md) · [Tiếng Việt](../vi-vn/README.md)

[世界トップ500](top500.md) · [出口地域数](countries/README.md) · [プロトコル](protocols/README.md)

## 最新の検証データ

**直近の検証完了時刻** · 2027-01-02 00:29:01 UTC

**検証に合格したノード** · 6142  
**出口拠点** · 71  
**プロトコル** · 7  
**推奨ノード** · 500  
**総ノード数** · 88142  
**重複を除いたノード** · 50341  
**安定ノード** · 5395  
**プロトコル** · AnyTLS, Hysteria2, Shadowsocks, Trojan, TUIC, VLESS, VMess  
**合格率** · 95.4% (81580/85543)  
**採用コア** · Xray 5645 · sing-box 497 · 不明 0

[統計](https://www.foxdetector.com/ja/statistics/?utm_campaign=repository&utm_content=readme_statistics&utm_medium=referral&utm_source=github)

## どのサブスクリプションを選ぶ？

| クライアント | 形式 | ガイド |
| --- | --- | --- |
| Clash / Mihomo (Clash Verge Rev, FlClash, Clash Meta for Android, NekoBox for Android, Karing, Clash Mi) | YAML | [ガイド](https://www.foxdetector.com/ja/clients/?utm_campaign=repository&utm_content=readme_format_clash&utm_medium=referral&utm_source=github) |
| V2Ray (v2rayN, v2rayNG) | Base64 | [ガイド](https://www.foxdetector.com/ja/clients/?utm_campaign=repository&utm_content=readme_format_v2ray&utm_medium=referral&utm_source=github) |
| sing-box (Hiddify) | JSON | [ガイド](https://www.foxdetector.com/ja/clients/?utm_campaign=repository&utm_content=readme_format_singbox&utm_medium=referral&utm_source=github) |

Clash / Mihomo には完全な YAML プロファイル、sing-box には完全な JSON 設定、v2rayN などの対応クライアントには Base64 形式のサブスクリプションを選びます。クライアントが読み込める形式を確認してください。

## 世界トップ500のプレビュー

| 順位 | ノード | 出口拠点 | プロトコル | 遅延と測定地点 | 連続合格回数 | 直近の検証結果 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 🇨🇦 カナダ · G41R | 🇨🇦 カナダ | Shadowsocks | 94 ms (🇫🇷 フランス) | 20 | 28/28 |
| 2 | 🇱🇺 ルクセンブルク · 9P8G | 🇱🇺 ルクセンブルク | Shadowsocks | 13 ms (🇫🇷 フランス) | 20 | 22/22 |
| 3 | 🇩🇪 ドイツ · MGZ3 | 🇩🇪 ドイツ | Shadowsocks | 18 ms (🇫🇷 フランス) | 20 | 28/28 |
| 4 | 🇪🇪 エストニア · V09P | 🇪🇪 エストニア | Shadowsocks | 11 ms (🇫🇷 フランス) | 20 | 28/28 |
| 5 | 🇺🇸 アメリカ合衆国 · Z1P8 | 🇺🇸 アメリカ合衆国 | Shadowsocks | 84 ms (🇫🇷 フランス) | 20 | 28/28 |

[全ランキングとインポート方法を見る](https://www.foxdetector.com/ja/top500/?utm_campaign=repository&utm_content=readme_top500_after_preview&utm_medium=referral&utm_source=github) · [ランキングのプレビューを見る](top500.md)

## よくある質問

### どのサブスクリプションを選ぶ？

Clash / Mihomo には完全な YAML プロファイル、sing-box には完全な JSON 設定、v2rayN などの対応クライアントには Base64 形式のサブスクリプションを選びます。クライアントが読み込める形式を確認してください。

### 「現在利用可能な全ノード」とは？

その出口の地域またはプロトコルに該当し、現在の一覧にあり、直近の有効なテストに合格したノードです。

### 最も速いノードの一覧ですか？

いいえ。連続合格と遅延の変動を優先し、その後に現在の遅延、合格した測定地点、直近の合格時刻を考慮します。

### クライアントによってノード数が違うのはなぜですか？

対応するプロトコル、転送方式、セキュリティ設定の組み合わせが異なるためです。非対応のノードは各サブスクリプションから除外されます。

### 読み込み後にノードが表示されない場合は？

まずリンクの形式がクライアントに対応しているか確認し、読み込んだプロファイルやサブスクリプショングループを更新して有効にします。一覧が空のままなら、ノードのプロトコルやトランスポート設定にクライアントが対応しているか確認してください。サイトの最終検査時刻も参考になります。以前の検査で合格したノードも利用できなくなることがあります。

### 免責事項

運営者が接続を記録する場合があります。運営者と許可を確認し、不明なノードに機密情報を流さず、漏れた認証情報は失効させてください。

[FoxDetector を開く](https://www.foxdetector.com/ja/?utm_campaign=repository&utm_content=readme_home&utm_medium=referral&utm_source=github) · [検証方法](https://www.foxdetector.com/ja/methodology/?utm_campaign=repository&utm_content=readme_methodology&utm_medium=referral&utm_source=github)

