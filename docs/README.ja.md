<div align="center">

# VortexEx Gen-3 — グローバルマルチアセット取引・モジュラー商業エンジン基盤

**6大グローバル市場（米国株・香港株・欧州/英国株・コモディティ/指数・FX ＋ 暗号資産ワンクリック切替）・無料無制限カスタム銘柄・APIキー不要ライブ配信・Node.js 20 ＋ GoバイナリSidecar ＋ PostgreSQL `NUMERIC(32,8)` ACID台帳・5分Docker導入**

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Español](README.es.md) · [Português](README.pt.md) · [ภาษาไทย](README.th.md)

[![無料オンラインサンドボックス](https://img.shields.io/badge/無料デモ-マルチアセット実機体験-00c896?style=for-the-badge)](https://demo.vortexex.cymru)
[![公式サイト・自動納品](https://img.shields.io/badge/今すぐ構築-vortexex.cymru-0ea5e9?style=for-the-badge)](https://vortexex.cymru)
[![代理店・OEM窓口](https://img.shields.io/badge/卸売窓口-Telegram_%40ANTolllo-26A5E4?style=for-the-badge)](https://t.me/ANTolllo)

</div>

---

## 無料デュアル画面サンドボックス（`$0` — 登録不要）

登録不要でブラウザからマルチアセット取引端末と制御ワークベンチを即体験できます（ブラウザ評価専用・`$0`ダウンロード版はございません）：

- **マルチアセット対話型サンドボックス（`$0`）**：[https://demo.vortexex.cymru](https://demo.vortexex.cymru)
- **1080p 実機デモ動画（英語 2:30 / 中文 3:06）**：[EN](https://vortexex.cymru/media/VortexEx_Showcase_EN_1080p.mp4) · [ZH](https://vortexex.cymru/media/VortexEx_Showcase_ZH_1080p.mp4)
- **公式サイト＆自動ライセンス納品**：[https://vortexex.cymru](https://vortexex.cymru) · **窓口**: [@ANTolllo](https://t.me/ANTolllo)

---

## 6大グローバル資産クラス & 無料無制限カスタム銘柄

| 資産クラス | 標準銘柄 | DST・取引時間＆祝日エンジン | 出荷時デフォルト |
| :--- | :--- | :--- | :--- |
| **US Equities (デフォルト表示)** | 20+米国株・ETF (`AAPL`, `NVDA`, `TSLA`, `MSFT`, `SPY`, `QQQ` 等) | `America/New_York` プレ・通常・アフター時間＆米国祝日 | **有効（デフォルトホーム）** |
| **HK Equities** | 12 香港株 (`0700.HK`, `9988.HK`, `3690.HK`, `1810.HK` 等) | `Asia/Hong_Kong` 前場・**昼休み(12:00-13:00)遮断**・後場・香港祝日 | **有効** |
| **UK / EU Equities** | `SHEL.L` (GBp→GBP自動換算), `HSBA.L`, `AZN.L`, `ASML.AS`, `LVMH.PA`, `SAP.DE` | `Europe/London` / `Europe/Berlin` DST＆祝日対応 | **有効** |
| **Commodities & Indices** | `XAU/USD`, `XAG/USD`, `WTI`, `SPX500`, `NAS100`, `HSI`, `UK100` | 24/5 連続セッション＆週末自動クローズ | **有効** |
| **Forex Majors** | `EUR/USD`, `GBP/USD`, `USD/JPY`, `AUD/USD`, `USD/CAD`, `USD/CHF` | 24/5 グローバル為替時間 | **有効** |
| **Crypto (任意モジュール)** | 70+ 暗号資産ペア | 24/7 年中無休 | **管理画面で1クリック切替** *(初期非表示)* |
| **Custom Instruments** | **ベース版で無料無制限** — ティッカー・建値通貨・配信元・取引時間を自由作成 | 市場カレンダーまたは `SIMULATION_24X7` 選択可 | **全プラン無料** |

- **2層マーケットデータアダプタ**：初期導入は **APIキー不要（Tier-1）** で即稼働。本番負荷時は管理画面から **Twelve Data / Finnhub / Polygon.io** へ無停止切替可能。
- **厳格な建築分離 & ライセンス体系 (`1 Base + 6 DLC`)**：Open-UI 10言語、4ロール権限分離、`xpub` 監視専用アドレス生成（VPS秘密鍵ゼロ）、Node.js 20 + Go Sidecar + PostgreSQL ACID。月額 `$399 / $699 / $999`（初月プロモ `$99`）・V1買い切り `$2,800`〜`$8,100`（V2拡張ポート `V2DerivativeModulePort` 完備）。
