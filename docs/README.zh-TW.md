<div align="center">

# VortexEx Gen-3 — 全球多資產交易與模組化商業執行引擎

**三層解耦全球多資產架構（純淨 22 檔美股底座 ＋ 免費無限自訂標的 ＋ 可下載 SHA-256 純 JSON 市場擴展包，含港歐英股、大宗外匯、可選數位資產並陸續擴展全球市場）· V1 現貨與永續合約上線 · Node.js 20 ＋ 編譯態 Go 二進位 Sidecar ＋ PostgreSQL `NUMERIC(32,8)` ACID 帳本 · 5 分鐘 Docker 部署**

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Español](README.es.md) · [Português](README.pt.md) · [ภาษาไทย](README.th.md)

[![免費線上雙屏沙盒](https://img.shields.io/badge/免費沙盒-多資產互動體驗-00c896?style=for-the-badge)](https://demo.vortexex.cymru)
[![官方網站與自動發貨](https://img.shields.io/badge/立即部署-vortexex.cymru-0ea5e9?style=for-the-badge)](https://vortexex.cymru)
[![代理與中介批發](https://img.shields.io/badge/代理批發-Telegram_%40ANTolllo-26A5E4?style=for-the-badge)](https://t.me/ANTolllo)

</div>

---

## 免費線上互動沙盒（`$0` — 免註冊即開即試）

無需註冊帳號，直接在瀏覽器開啟左右雙屏多資產互動展廳（僅供線上沙盒評估，不提供 `$0` 自助下載包）：

- **免費雙屏多資產體驗站（`$0`）**：[https://demo.vortexex.cymru](https://demo.vortexex.cymru)
- **1080p 全流程實機影片（英文，2:30）**：[https://vortexex.cymru/media/VortexEx_Showcase_EN_1080p.mp4](https://vortexex.cymru/media/VortexEx_Showcase_EN_1080p.mp4)
- **1080p 全流程實機影片（繁體中文，3:06）**：[https://vortexex.cymru/media/VortexEx_Showcase_ZH_1080p.mp4](https://vortexex.cymru/media/VortexEx_Showcase_ZH_1080p.mp4)
- **官方產品與全自動授權發貨台**：[https://vortexex.cymru](https://vortexex.cymru)
- **全球代理／建站機構批發對接**：[https://t.me/ANTolllo](https://t.me/ANTolllo)

> **現在開啟沙盒即可實測：**
> - 一鍵快切**美股（`AAPL/USD`、`NVDA/USD`）**、**港股（`0700.HK/HKD`）**、**黃金（`XAU/USD`）**與**外匯（`EUR/USD`）**即時走勢與市場開盤徽章
> - 自由新增任意**自訂資產標的**與計價幣種（`USD`、`HKD`、`EUR`、`GBP`、`USDT`），秒級生成多週期 K 線與盤口
> - 即時驗證多週期圖表、15 檔動態盤口、**48 小時情境推演回放**、毫秒影線壓力測試與**多空風險敞口自動遙測**

---

## 三層解耦多資產架構與純 JSON 市場擴展包（Market Pack Store）

告別傳統單一資產腳本，**VortexEx Gen-3** 採用嚴格的**三層解耦架構**：

- **Layer 1 — 純淨核心底座（出廠內建）**：預設發佈包僅內建 **22 檔美股（US Equities）**（開箱免 Key 即時 Yahoo 圖表行情 ＋ Pro API 插槽）與 **免費不限量自訂標的（`CUSTOM`）**，搭配真實開休市假日引擎。**出廠預設套件內物理零加密貨幣檔案。**
- **Layer 2 — 可下載純 JSON 市場擴展包（總後台一鍵 Market Pack Store）**：按需安裝 **港股**、**歐英股**、**大宗商品與指數**、**外匯** 及 **可選數位資產／加密貨幣市場包**，且**更多全球區域與資產類別市場包將陸續開放**。每個市場包均為**純數據 `.json`**（零可執行代碼）、**SHA-256 校驗**、下載後**預設未勾選（UNCHECKED）**、支援**乾淨移除**與**離線 `.json` 匯入**。
- **Layer 3 — 商業功能模組（`1 Base + 6 DLC`）**：隨時熱解鎖進階企業功能，無需重裝核心。

| 層級與資產類別 | 標的覆蓋 | 開休市與假日引擎 | 交付方式與預設狀態 |
| :--- | :--- | :--- | :--- |
| **Layer 1：US Equities 美股（預設首頁）** | 22 檔美股權值股＆ETF（`AAPL`, `NVDA`, `TSLA`, `MSFT`, `AMZN`, `META`, `GOOGL`, `SPY`, `QQQ` 等） | `America/New_York` 自動處理 DST 夏冬令時、盤前/正規/盤後時段與美股休市日曆 | **出廠核心內建（預設開啟）** |
| **Layer 1：Custom Instruments 自訂標的** | **基礎版即免費無限新增** — 自由設定標的代碼、計價幣種、報價源與交易時段 | 可綁定交易所日曆、自訂時段或 `SIMULATION_24X7` 模式 | **出廠核心內建（全方案免費）** |
| **Layer 2 市場包：HK Equities 港股** | 港交所核心龍頭（`0700.HK`, `9988.HK`, `3690.HK`, `1810.HK`, `2800.HK` 等） | `Asia/Hong_Kong` 早盤＋**12:00–13:00 午休精準攔截**＋午盤＋港股假日 | **純 JSON 市場包** *(下載後預設未勾選)* |
| **Layer 2 市場包：UK / EU Equities 歐英股** | 倫敦／歐陸藍籌（`SHEL.L` 自動 GBP 便士換算、`HSBA.L`, `AZN.L`, `ASML.AS`, `LVMH.PA`, `SAP.DE` 等） | `Europe/London` & `Europe/Berlin` 交易所時區與假日 | **純 JSON 市場包** *(下載後預設未勾選)* |
| **Layer 2 市場包：Commodities & Indices 大宗＆指數** | `XAU/USD`, `XAG/USD`, `WTI`, `SPX500`, `NAS100`, `HSI`, `UK100` | 週一至週五 **24/5** 連續交易時段＋週末自動休市 | **純 JSON 市場包** *(下載後預設未勾選)* |
| **Layer 2 市場包：Forex Majors 主流外匯** | `EUR/USD`, `GBP/USD`, `USD/JPY`, `AUD/USD`, `USD/CAD`, `USD/CHF` | 全球銀行間 **24/5** 連續外匯交易時段 | **純 JSON 市場包** *(下載後預設未勾選)* |
| **Layer 2 市場包：數位資產／加密貨幣（可選）** | 可選主流現貨與永續數位資產幣對 | 24/7 全年無休 | **可選純 JSON 市場包** *(核心零檔案；下載後預設未勾選)* |
| **Layer 2 市場包：更多全球市場陸續開放** | 持續擴充其他區域股市、指數與資產類別 JSON 市場包 | 原生交易所日曆 ＋ 離線 `.json` 匯入 | **陸續開放中** |

### 雙層行情適配器 ＋ 前後端開休市同步防呆
1. **Tier-1 開箱免 Key 實時行情層**：部署後 5 分鐘內不填寫任何外部 API Key，即可即時展示美股、港股、歐英股、黃金、指數與外匯真實 K 線與報價。
2. **Tier-2 Pro API 生產熱切換插槽**：總後台支援填入 **Twelve Data**、**Finnhub** 或 **Polygon.io** API Key 即時切換高併發商業數據源，並具備故障自動降級保護。
3. **前後端同步休市攔截 ＋ 24/7 測試總開關**：週末／假日／港股午休時前後端同步攔截不合法委託（`403 MARKET_CLOSED`），並可在總後台一鍵切換 `REAL_SCHEDULE` <-> `SIMULATION_24X7` 進行全天候測試。

---

## 核心工程與商業防護架構

- **三代混合架構（Node.js 20 ＋ Go 二進位 Sidecar ＋ PostgreSQL `NUMERIC(32,8)` ACID 帳本）**：核心帳本嚴守全域昇序行鎖與雙帳號資金隔離，前端採統一 USD/USDT 雙向保證金體驗；高併發推演引擎透過編譯態 Go 守護進程 + Unix Socket + HMAC-SHA256 IPC 隔離運行。
- **100% Open-UI 10 語開放前端 ＋ 加固閉源核心**：交易前台、總後台與門面後台均支援 **10 國原生語言**（`EN`、`ZH-TW`、`ZH-CN`、`JA`、`KO`、`RU`、`VI`、`ES`、`PT`、`TH`），明文開放換皮不鎖死；核心授權採用 Ed25519 簽章＋**7 天離線寬限**。
- **四重商業權限隔離 ＋ Watch-Only `xpub` 純觀察派生**：嚴格區分 `SUPER_ROOT`（隨機 `/ctrl-<hex>/` 私密控制台，公開 `/admin` 回傳 `404`）、`affiliate`（推廣分潤席位隔離）、`SITE_OPERATOR`（5 分頁視覺門面 CMS ＋ 獨立 KYC 審核，**零資金／停盤權限**）與 `user`（交易員）；支援 `xpub` 純公鑰地址派生，VPS 零私鑰風險。
- **誠實 V1 功能邊界與 V2 路線圖**：**V1 目前已完整上線現貨（Spot）與永續合約（Perpetual Futures）交易。****秒合約／固定期限期權（Fixed-Time / Binary Options）與質押理財（Staking / Earn）目前尚未在 V1 上線**，屬 **Phase 2 / V2 DLC 路線圖模組**（底層已預留 `V2DerivativeModulePort` 擴展介面；L3 `$999/月` VIP 季票於發佈時自動解鎖，L2 `$699/月` 享 5 折優惠）。

---

## 模組化商業定價（`1 Base + 6 DLC`）

所有授權均於 [https://vortexex.cymru](https://vortexex.cymru) 全自動鏈上核銷發貨，或透過支援的第三方合約託管（Escrow）交付：

| 方案層級 | 價格 | 包含模組與授權範圍 | 更新與 V2 權益 |
| :--- | :--- | :--- | :--- |
| **免費線上沙盒** | **`$0`** | 瀏覽器線上多資產展示 [demo.vortexex.cymru](https://demo.vortexex.cymru) *(無 `$0` 下載包)* | 即時線上實測 |
| **限時首月體驗** *(活動開啟時)* | **`$99`（首月）** | 同標準版範圍（`V1 Base` ＋ 免費無限自訂標的 ＋ `DLC-A` ＋ `DLC-B`）；**100% 可折抵終身買斷** | L1 安全穩定更新 |
| **標準月費版（Standard）** | **`$399 / 月`** | 單機 **V1 Base**（純淨美股底座＋免費自訂標的＋Market Pack Store＋1 向 TG 通知）＋ **DLC-A** ＋ **DLC-B** | **L1** 安全穩定更新 |
| **專業月費版（Pro）** | **`$699 / 月`** | 標準版全套 ＋ **DLC-D**（雙向互動 TG 機器人）＋ **DLC-E**（全螢幕 PWA ＋ 免簽 iOS WebClip） | **L2** 功能更新 ＋ **V2 DLC 5 折** |
| **旗艦 VIP 月費版（Flagship）** | **`$999 / 月`** | **V1 全套 7 大模組**（再加 **DLC-C** 雙機 WireGuard 氣隙隔離 ＋ **DLC-F** 高頻外部撮合介面） | **L3 VIP 季票**：訂閱期內**自動免費解鎖所有未來 V2 DLC** ＋ 優先文件支援 |
| **V1 終身買斷** | **`$2,800` 起**<br>V1 全套 **`$8,100`** | 地基 **`$2,800`**（純淨美股底座／免費自訂標的／純 JSON 市場包商店／現貨＆永續／免 Key 行情／4 角色隔離／`xpub`／單向 TG，每 180 天 1 次免費換綁）；DLC 選配：`A` `$1,500`（獨立單買 `$800`）｜`B` `$600`｜`C` `$900`｜`D` `$500`｜`E` `$600`｜`F` `$1,200` | 永久自架（V2 DLC 按需選購） |

---

## 安全與純淨軟體交付承諾

- **100% 純商業軟體自助交付**：附完整雙語安裝文件與 5 分鐘 Docker 腳本，絕不索取買家 SSH 密碼、資料庫帳密或錢包私鑰。
- **VPS 零私鑰風險＆SHA-256 校驗**：支援純觀察 `xpub` 派生充幣；所有發佈包附 SHA-256 校驗值，完全運行於買家私有主機與獨立 PostgreSQL 實例。
- **全球代理／建站機構批發對接（Telegram）**：[@ANTolllo](https://t.me/ANTolllo)
