<div align="center">

# VortexEx Gen-3 — 全球多资产交易与模块化商业执行引擎

**三层解耦全球多资产架构（纯净 22 只美股底座 ＋ 免费无限自定义标的 ＋ 可下载 SHA-256 纯 JSON 市场扩展包，含港欧英股、大宗外汇、可选数字资产并陆续扩展全球市场）· V1 现货与永续合约上线 · Node.js 20 ＋ 编译态 Go 二进制 Sidecar ＋ PostgreSQL `NUMERIC(32,8)` ACID 账本 · 5 分钟 Docker 部署**

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Español](README.es.md) · [Português](README.pt.md) · [ภาษาไทย](README.th.md)

[![免费在线双屏沙盒](https://img.shields.io/badge/免费沙盒-多资产互动体验-00c896?style=for-the-badge)](https://demo.vortexex.cymru)
[![官方网站与自动发货](https://img.shields.io/badge/立即部署-vortexex.cymru-0ea5e9?style=for-the-badge)](https://vortexex.cymru)
[![代理与建站批发](https://img.shields.io/badge/代理批发-Telegram_%40ANTolllo-26A5E4?style=for-the-badge)](https://t.me/ANTolllo)

</div>

---

## 免费在线互动沙盒（`$0` — 免注册即开即试）

无需注册账号，直接在浏览器打开左右双屏多资产互动展厅（仅供在线体验，不提供 `$0` 自助下载包）：

- **免费双屏多资产体验站（`$0`）**：[https://demo.vortexex.cymru](https://demo.vortexex.cymru)
- **1080p 全流程实机演示（英文，2:30）**：[https://vortexex.cymru/media/VortexEx_Showcase_EN_1080p.mp4](https://vortexex.cymru/media/VortexEx_Showcase_EN_1080p.mp4)
- **1080p 全流程实机演示（中文，3:06）**：[https://vortexex.cymru/media/VortexEx_Showcase_ZH_1080p.mp4](https://vortexex.cymru/media/VortexEx_Showcase_ZH_1080p.mp4)
- **官网与全自动授权发货台**：[https://vortexex.cymru](https://vortexex.cymru)
- **全球代理／建站机构批发对接**：[https://t.me/ANTolllo](https://t.me/ANTolllo)

> **现在打开沙盒即可实测：**
> - 一键切换**美股（`AAPL/USD`、`NVDA/USD`）**、**港股（`0700.HK/HKD`）**、**黄金（`XAU/USD`）**与**外汇（`EUR/USD`）**实时走势与市场状态徽章
> - 自由新增任意**自定义资产标的**与计价币种（`USD`、`HKD`、`EUR`、`GBP`、`USDT`），秒级生成多周期 K 线与盘口
> - 实时体验多周期图表、15 档动态盘口、**48 小时情境推演回放**、毫秒影线压力测试与**多空风险敞口自动遥测**

---

## 三层解耦多资产架构与纯 JSON 市场扩展包（Market Pack Store）

告别传统单一资产脚本，**VortexEx Gen-3** 采用清晰的**三层解耦架构**：

- **Layer 1 — 纯净核心底座（出厂内置）**：默认发布包仅内置 **22 只美股（US Equities）**（开箱免 Key 实时 Yahoo 图表行情 ＋ Pro API 插槽）与 **免费无限自定义标的（`CUSTOM`）**，搭配真实开休市假日引擎。**出厂默认套件物理零加密货币文件。**
- **Layer 2 — 可下载纯 JSON 市场扩展包（总后台一键 Market Pack Store）**：按需安装 **港股**、**欧英股**、**大宗商品与指数**、**外汇** 及 **可选数字资产／加密货币市场包**，且**更多全球区域与资产类别市场包将陆续开放**。每个市场包均为**纯数据 `.json`**（零可执行代码）、**SHA-256 校验**、下载后**默认未勾选（UNCHECKED）**、支持**干净移除**与**离线 `.json` 导入**。
- **Layer 3 — 商业功能模块（`1 Base + 6 DLC`）**：按需热解锁企业级模块，无需重装核心。

| 层级与资产类别 | 标的覆盖 | 开休市与假日引擎 | 交付方式与默认状态 |
| :--- | :--- | :--- | :--- |
| **Layer 1：US Equities 美股（默认首页）** | 22 只美股权重股与 ETF（`AAPL`, `NVDA`, `TSLA`, `MSFT`, `AMZN`, `META`, `GOOGL`, `SPY`, `QQQ` 等） | `America/New_York` 自动处理 DST 夏冬令时、盘前/正规/盘后及美股假日 | **出厂核心内置（默认开启）** |
| **Layer 1：Custom Instruments 自定义标的** | **基础版免费无限新增** — 自由定制代码、计价币种、报价源与开休市规则 | 可选交易所时区、自定义时段或 `SIMULATION_24X7` | **出厂核心内置（全方案免费）** |
| **Layer 2 市场包：HK Equities 港股** | 港交所核心蓝筹（`0700.HK`, `9988.HK`, `3690.HK`, `1810.HK`, `2800.HK` 等） | `Asia/Hong_Kong` 早盘＋**12:00–13:00 午休拦截**＋午盘＋港股假日 | **纯 JSON 市场包** *(下载后默认未勾选)* |
| **Layer 2 市场包：UK / EU Equities 欧英股** | 伦敦/欧陆龙头（`SHEL.L` 自动便士转 GBP、`HSBA.L`, `AZN.L`, `ASML.AS`, `LVMH.PA`, `SAP.DE` 等） | `Europe/London` & `Europe/Berlin` 交易所时段与假日 | **纯 JSON 市场包** *(下载后默认未勾选)* |
| **Layer 2 市场包：Commodities & Indices 大宗与指数** | `XAU/USD`, `XAG/USD`, `WTI`, `SPX500`, `NAS100`, `HSI`, `UK100` | 周一至周五 **24/5** 连续交易，周末自动休市 | **纯 JSON 市场包** *(下载后默认未勾选)* |
| **Layer 2 市场包：Forex Majors 主流外汇** | `EUR/USD`, `GBP/USD`, `USD/JPY`, `AUD/USD`, `USD/CAD`, `USD/CHF` | 全球银行间 **24/5** 连续外汇交易时段 | **纯 JSON 市场包** *(下载后默认未勾选)* |
| **Layer 2 市场包：数字资产／加密货币（可选）** | 可选主流现货与永续数字资产交易对 | 24/7 全年无休 | **可选纯 JSON 市场包** *(核心零文件；下载后默认未勾选)* |
| **Layer 2 市场包：更多全球市场陆续开放** | 持续扩展其他区域股市、指数与资产类别 JSON 市场包 | 原生交易所日历 ＋ 离线 `.json` 导入 | **陆续开放中** |

### 双层行情适配器 ＋ 前后端同步休市守卫
1. **Tier-1 开箱免 Key 实时行情**：部署后 5 分钟内无需任何外部 API Key，即可拉取美股、港股、欧英股、黄金与外汇实时 K 线与报价。
2. **Tier-2 Pro API 热升级插槽**：后台支持填写 **Twelve Data**、**Finnhub** 或 **Polygon.io** Key 切换高并发实时源，异常时自动无缝回退 Tier-1。
3. **严格开休市拦截 ＋ 24/7 仿真测试开关**：周末、交易所假日与港股午休期间前后端同步拦截非法下单（`403 MARKET_CLOSED`），总后台支持一键切换 `REAL_SCHEDULE` <-> `SIMULATION_24X7` 用于压力推演测试。

---

## 核心工程架构与商业定型（`1 Base + 6 DLC`）

- **Node.js 20 ＋ 编译态 Go Sidecar ＋ PostgreSQL `NUMERIC(32,8)` ACID 账本**：全域升序行锁防双花、统一 `USD`/`USDT` 担保品体验、Unix Socket + HMAC-SHA256 IPC 通讯、100% 开源明文 10 国语言 Open-UI + Ed25519 7 天离线宽限授权。
- **四角色物理隔离 ＋ Watch-Only `xpub`**：`SUPER_ROOT`（随机 `/ctrl-<hex>/` 私密后台，`/admin` 固定 404）、`affiliate`（推广员席位隔离）、`SITE_OPERATOR`（5 分页门面 CMS ＋ 独立 KYC，零资金／停盘权限）、`user`（交易员）。
- **诚实 V1 功能边界与 V2 路线图**：**V1 当前已完整上线现货（Spot）与永续合约（Perpetual Futures）交易。****秒合约／固定期限期权（Fixed-Time / Binary Options）与质押理财（Staking / Earn）目前尚未在 V1 上线**，属于 **Phase 2 / V2 DLC 路线图模块**（底层已预留 `V2DerivativeModulePort` 接口；L3 `$999/月` VIP 季票于发布时自动解锁，L2 `$699/月` 享五折优惠）。
- **透明定价（全自动发货 `vortexex.cymru`）**：体验沙盒 `$0`｜首月体验 `$99`（可全额抵扣）｜标准月租 `$399/月`（纯净美股 Base + 市场包商店 + 无限自定义 + DLC-A + DLC-B）｜专业月租 `$699/月`（加 DLC-D/E + V2 五折）｜旗舰 VIP `$999/月`（V1 全 7 模块 + 订阅期免费解锁未来所有 V2 DLC）｜V1 终身买断 `$2,800` 基础版 / `$8,100` 全套（DLC-A `$1,500` 或独立 `$800`、B `$600`、C `$900`、D `$500`、E `$600`、F `$1,200`）。

- **100% 纯软件自助交付**：零远端 SSH、零私私钥驻留（`xpub` 派生）、SHA-256 校验。商务对接 Telegram：[@ANTolllo](https://t.me/ANTolllo)。
