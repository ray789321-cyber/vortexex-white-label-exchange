<div align="center">

# VortexEx Gen-3 — Zero-DevOps Multi-Asset Trading Platform (With Built-In AI Setup Assistant)

**Tired of `$199` PHP exchange scripts that break on install, leak balances, and force you to hire a `$2,000/mo` developer just to keep them running?**  
VortexEx Gen-3 is built so **the owner can deploy, brand, and operate everything themselves** — 5-minute Docker Compose + **Double-Click AI Setup Assistant (Windows/Mac + `$50` Complimentary API Credit)** · Full Operator Back-Office (**Withdrawal Approval Queue, Balance Adjustments, Account Freeze, Withdrawal Pause, Pair & Fee Controls**) · Clean 22-Symbol US Equities Base + 1-Click Pure-JSON Market Packs (HK, UK/EU, Gold, Forex & Optional Crypto) · Node.js 20 + Go Binary Sidecar + PostgreSQL `NUMERIC(32,8)` ACID Ledger.

[English](README.md) · [繁體中文](docs/README.zh-TW.md) · [简体中文](docs/README.zh-CN.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md) · [Русский](docs/README.ru.md) · [Tiếng Việt](docs/README.vi.md) · [Español](docs/README.es.md) · [Português](docs/README.pt.md) · [ภาษาไทย](docs/README.th.md)

[![Live Interactive Sandbox](https://img.shields.io/badge/FREE_SANDBOX-Try_Multi--Asset_Demo-00c896?style=for-the-badge)](https://demo.vortexex.cymru)
[![Official Storefront](https://img.shields.io/badge/DEPLOY_NOW-vortexex.cymru-0ea5e9?style=for-the-badge)](https://vortexex.cymru)
[![Telegram Channel](https://img.shields.io/badge/TELEGRAM-@VortexExOfficial-26A5E4?style=for-the-badge)](https://t.me/VortexExOfficial)
[![Reseller & Agency](https://img.shields.io/badge/WHOLESALE-Telegram_%40ANTolllo-1e293b?style=for-the-badge)](https://t.me/ANTolllo)

</div>

---

## Why Operators Ditch `$199` PHP Scripts for VortexEx Gen-3

| Real Operator Pain Point | Typical `$199` PHP / Laravel Scripts | **VortexEx Gen-3 (Zero-DevOps Turnkey)** |
| :--- | :--- | :--- |
| **Installation & Boot** | Broken Composer deps, PHP version conflicts, manual Nginx/cron headaches — often never boots cleanly | **5-Min Docker Compose** OR double-click **`START_AI_SETUP.bat` / `.command`** (includes **`$50` complimentary AI Setup API credit** to guide you step-by-step in your language) |
| **Ongoing Maintenance** | Requires hiring a `$1,500–$3,000/mo` dev to fix bugs and patch plugins | **Owner-Operated Control Plane**: Visual 5-Tab Portal CMS, 1-click Market Pack Store, zero PHP technical debt |
| **Back-Office Controls** | Half-broken admin pages, floating-point balance drift | **Full Operator Suite**: **Withdrawal Approval Queue**, **Balance & Ledger Adjustments**, **Account Freeze**, **Withdrawal Pause**, **Trading Pair & Fee Controls**, Watch-Only `xpub` |
| **Try Before You Buy** | Static screenshots or "book a sales call" | **Live Zero-Signup Dual-Screen Sandbox** (`demo.vortexex.cymru`) + **Contra / Worqen Escrow** |

---

## Free Online Interactive Sandbox (`$0` — No Registration Required)

Experience the live dual-screen global multi-asset trading workstation directly in your browser (browser sandbox only; there is no `$0` self-serve download package):

- **Interactive Dual-Screen Multi-Asset Sandbox (`$0`)**: [https://demo.vortexex.cymru](https://demo.vortexex.cymru)
- **Live 1080p Product Walkthrough (English, 0:55)**: [https://vortexex.cymru/media/VortexEx_Showcase_EN_1080p.mp4](https://vortexex.cymru/media/VortexEx_Showcase_EN_1080p.mp4)
- **Live 1080p Full Product Walkthrough (繁體中文, 3:06)**: [https://vortexex.cymru/media/VortexEx_Showcase_ZH_1080p.mp4](https://vortexex.cymru/media/VortexEx_Showcase_ZH_1080p.mp4)
- **Official Storefront & Automated License Delivery**: [https://vortexex.cymru](https://vortexex.cymru)
- **Protected Card / Fiat Checkout (Contra Escrow)**: [Order on Contra](https://contra.com/s/lcAPMeN6-10-language-multi-asset-trading-and-market-pack-engine-docker)
- **Protected Crypto Escrow (Worqen)**: [Order on Worqen](https://worqen.com/services/01a26826-71d3-7bcb-b68f-f635009512ef)
- **Reseller & Agency Wholesale Desk**: [https://t.me/ANTolllo](https://t.me/ANTolllo)

> **What you can test live right now:**
> - Switch instantly across **US Equities (`AAPL/USD`, `NVDA/USD`)**, **HK Equities (`0700.HK/HKD`)**, **Commodities (`XAU/USD`)**, and **Forex Majors (`EUR/USD`)** with live market status badges
> - Create **custom trading instruments** with selectable quote currencies (`USD`, `HKD`, `EUR`, `GBP`, `USDT`) and starting prices, generating multi-timeframe K-line history in seconds
> - Evaluate real-time candlesticks, 15-level dynamic order books, **48H Scenario Replay**, instant wick stress-testing, and **Automated Long/Short Exposure Telemetry**

---

## 3-Layer Decoupled Multi-Asset Architecture & Market Pack Store

Unlike legacy single-asset monolith scripts, **VortexEx Gen-3** cleanly separates its core engine from regional market data so every deployment starts minimal and compliant:

- **Layer 1 — Clean Core Base (Shipped Out of the Box)**: Includes **22 US Equities** (zero-key Yahoo market feeds out-of-box + hot-swappable Pro API slots) and **FREE unlimited Custom Instruments (`CUSTOM`)**, with a real DST/holiday market-hours engine and full **Buyer DIY & API Guide** (`BUYER_DIY_AND_API_GUIDE.md`). **Physically zero crypto files ship in the default bundle.**
- **Layer 2 — Downloadable Pure-JSON Market Packs (1-Click Boss Admin Market Pack Store)**: Install regional and asset-class packs on demand — **HK Equities**, **UK/EU Equities**, **Commodities & Indices**, **Forex**, and **optional Digital Assets / Crypto**, with **additional regional & asset-class markets progressively expanding**. Every pack is **pure data (`.json`, zero executable code)**, **SHA-256 verified**, **default UNCHECKED after download**, **cleanly removable**, and supports **offline `.json` import**.
- **Layer 3 — Commercial Feature DLCs (`1 Base + 6 DLC`)**: Modular enterprise capabilities unlocked cleanly without reinstalling.

| Layer & Market Class | Coverage | Trading Session & Holiday Engine | Delivery & Default State |
| :--- | :--- | :--- | :--- |
| **Layer 1: US Equities (Default Home)** | 22 US leaders & ETFs (`AAPL`, `NVDA`, `TSLA`, `MSFT`, `AMZN`, `META`, `GOOGL`, `SPY`, `QQQ`, ...) | `America/New_York` DST-aware (`PRE_MARKET`, `REGULAR`, `AFTER_HOURS`, `CLOSED` + US holidays) | **Built-In Core (ON)** |
| **Layer 1: Custom Instruments (`CUSTOM`)** | **Free & Unlimited in Base Edition** — buyer-defined ticker, quote currency, feed source & hours | Choice of exchange schedule, custom time windows, or `SIMULATION_24X7` | **Built-In Core (FREE)** |
| **Layer 2 Pack: HK Equities** | HKEX leaders (`0700.HK`, `9988.HK`, `3690.HK`, `1810.HK`, `2800.HK`, ...) | `Asia/Hong_Kong` Morning, **12:00–13:00 Lunch Break Guard**, Afternoon + HK holidays | **Pure-JSON Pack** *(Default UNCHECKED)* |
| **Layer 2 Pack: UK / EU Equities** | London & European blue chips (`SHEL.L` w/ GBp->GBP scaling, `HSBA.L`, `AZN.L`, `ASML.AS`, `LVMH.PA`, `SAP.DE`, ...) | `Europe/London` & `Europe/Berlin` DST schedules + holidays | **Pure-JSON Pack** *(Default UNCHECKED)* |
| **Layer 2 Pack: Commodities & Indices** | `XAU/USD`, `XAG/USD`, `WTI`, `SPX500`, `NAS100`, `HSI`, `UK100` | Continuous **24/5** Sun 17:00 ET -> Fri 17:00 ET schedule | **Pure-JSON Pack** *(Default UNCHECKED)* |
| **Layer 2 Pack: Forex Majors** | `EUR/USD`, `GBP/USD`, `USD/JPY`, `AUD/USD`, `USD/CAD`, `USD/CHF`, ... | Continuous **24/5** global FX session | **Pure-JSON Pack** *(Default UNCHECKED)* |
| **Layer 2 Pack: Digital Assets / Crypto (Optional)** | Optional liquid digital-asset spot & perpetual pairs | 24/7 continuous trading | **Optional Pure-JSON Pack** *(Zero files in Core; Default UNCHECKED)* |
| **Layer 2 Packs: Progressive Global Expansion** | Additional regional equities, indices & asset-class JSON packs | Native exchange calendars & offline `.json` import | **Progressively Expanding** |

### Two-Tier Market Data Adapter + Session Enforcement
1. **Tier-1 Zero-Key Market Feeds Out of the Box**: Immediately populates global equities, gold, indices, and forex charts within 5 minutes of deployment via built-in server-side polling & persistent disk cache with **$0 external market API keys required**.
2. **Tier-2 Pro API Hot-Swap Slots**: Enter your **Twelve Data**, **Finnhub**, or **Polygon.io** API key in the Boss Console to switch seamlessly to high-concurrency production feeds with automatic Tier-1 failover.
3. **Strict Session Enforcement + 24/7 Testing Override**: Both frontend UI and backend execution (`POST /api/user/trade/order`) block invalid orders during weekends, exchange holidays, and HK lunch breaks (`403 MARKET_CLOSED`), with a single Boss toggle (`REAL_SCHEDULE` <-> `SIMULATION_24X7`) for continuous liquidity scenario testing.

---

## Core Engineering & Commercial Architecture

### 1. Hybrid Node.js 20 Control Plane + Compiled Go Binary Sidecar + PostgreSQL ACID
- **Node.js 20 Business Control Plane**: Modular REST/WS gateway handling authentication, RBAC, multi-asset session evaluation, and PostgreSQL ledger orchestration.
- **Compiled Go Binary Sidecar (`DLC-A`)**: Communicates over hardened Unix Socket + HMAC-SHA256 anti-replay IPC to power multi-asset synthetic liquidity feeds, 48H scenario replay, and risk telemetry (`Lv.2` binary protection).
- **`NUMERIC(32,8)` ACID Ledger**: Double-entry PostgreSQL settlement with canonical ascending row-lock hierarchy, Compare-And-Swap guards, and unified collateral settlement (`USD` UI display / `USDT` 1:1 ACID wallet).
- **Honest V1 Scope vs. Phase-2 V2 Roadmap**: **V1 currently covers Spot & Perpetual Futures trading.** **Fixed-Time / Binary Options and Staking / Earn are NOT live in V1** — they are planned **Phase 2 / V2 DLC roadmap modules** (architecture boundary `V2DerivativeModulePort` is pre-reserved; L3 `$999/mo` VIP Season Pass auto-unlocks V2 modules upon release, and L2 `$699/mo` Pro receives 50% off).

### 2. 100% Open-UI Frontend + Hardened Closed-Core Licensing
- **Open-Source Plaintext UI (`10` Languages)**: `frontend`, `frontend_admin`, and `frontend_portal_admin` ship unencrypted across **10 native languages** (`EN`, `ZH-TW`, `ZH-CN`, `JA`, `KO`, `RU`, `VI`, `ES`, `PT`, `TH`).
- **Ed25519 Air-Gapped Licensing**: Cryptographically signed license tickets with a **7-day offline grace window** and **1 free server rebind per 180 days**.

### 3. 4-Role Commercial Permission Isolation & Watch-Only `xpub`
| Role | Identifier | Permissions & Strict Isolation |
| :--- | :--- | :--- |
| **Boss Super-Admin** | `SUPER_ROOT` | 1-click **Market Pack Store** (SHA-256 pure-JSON packs + offline import), free unlimited custom instruments, **withdrawal approval queue**, **balance & ledger adjustments**, **account freeze & withdrawal pause**, **trading pair & fee controls**, Pro feed keys, risk circuit-breakers, and wallets/`xpub`. |
| **Promoter / Affiliate** | `affiliate` | Strict SQL-isolated referral tracking, commission tiers, and Telegram lookup. |
| **Outsource Site Operator** | `SITE_OPERATOR` | **5-Tab Visual Portal CMS** (logo, banners, notices, links, SEO) + **isolated KYC queue**. Strictly **zero access** to balances, wallets, or system halt controls. |
| **Trader** | `user` | Multi-market terminal (`US`/`HK`/`UK-EU`/Commodities/Forex/Custom + optional Crypto), unified collateral, multi-chain deposits/withdrawals, and 10-language switcher. |

- **Watch-Only `xpub` HD Derivation**: Generate unique user deposit addresses with **zero private keys ever stored on the VPS**, seamlessly compatible with manual wallet pools.
- **Randomized Private Admin URLs**: Public `/admin` and `/console` routes return `404`; your console mounts at an install-time randomized `/ctrl-<hex>/` path.

---

## Modular V1 Platform & Enterprise DLCs

Start lean with Base or a Monthly Subscription and hot-unlock modular upgrades anytime without reinstalling:

- **V1 Base Multi-Asset Platform (`base_exchange`)**: Clean 22-symbol US Equities Core Base + free unlimited custom instruments + 1-click Boss Admin **Market Pack Store** (pure-JSON, SHA-256 verified, default UNCHECKED, cleanly removable, offline `.json` import for HK/UK-EU, Commodities, Forex, optional Digital Assets & progressively expanding regional packs), Spot & Perpetual Futures trading, DST/holiday session engine, zero-key live feeds, **full back-office controls (withdrawal approval queue, balance adjustments, account freeze, withdrawal pause, trading pair & fee controls)**, 5-minute Docker installer, 4-role isolation, 5-tab Visual Portal CMS, watch-only `xpub`, 10 native languages, and **1-way Telegram deposit/withdrawal alerts**.
- **DLC-A — Configurable Market Simulation & Liquidity Engine (`dynamic_engine`)**: Custom scenario asset liquidity, 48H scenario replay, multi-stage liquidity schedules, instant wick stress testing, and **Automated Long/Short Exposure Telemetry** (also offered standalone as REST + WS engine).
- **DLC-B — Multi-Asset High-Speed Kline Relay Hub (`kline_hub`)**: Server-side multi-timeframe candlestick ring cache offloading 80%+ public chart traffic with automatic Pro API failover.
- **DLC-C — Dual-Node WireGuard Air-Gapped Topology (`dual_wg`)**: Encrypted WireGuard tunnel separating public edge proxy from isolated core ledger host with zero public business ports on core.
- **DLC-D — Interactive Telegram Ops & Affiliate Bots (`tg_suite`)**: Two-way Telegram ops commands, risk circuit-breakers, and affiliate analytics.
- **DLC-E — Fullscreen PWA + Sign-Free iOS WebClip (`pwa_webclip`)**: Dynamic white-label desktop PWA and Apple `.mobileconfig` full-screen app profiles without App Store review.
- **DLC-F — High-Frequency Matching Engine Port (`high_freq_matching`)**: Standardized `ExecutionEnginePort` for attaching external Go/Rust memory matching engines.

---

## Commercial Licensing & Pricing

All plans are **100% self-serve turnkey software licenses** with automated delivery at [https://vortexex.cymru](https://vortexex.cymru). Prefer third-party buyer protection? You can also order through platform Escrow:
- **Direct Automated Delivery**: [vortexex.cymru](https://vortexex.cymru) *(instant license ticket & archive delivery)*
- **Card / Fiat Protected Checkout**: [Contra (`$399/mo` Standard Plan)](https://contra.com/s/lcAPMeN6-10-language-multi-asset-trading-and-market-pack-engine-docker)
- **Crypto Escrow Protection**: [Worqen Verified Listing](https://worqen.com/services/01a26826-71d3-7bcb-b68f-f635009512ef)

### Online Sandbox, Launch Intro Promo & 3-Tier Monthly Subscriptions

| Plan Tier | Price | Included Modules & Scope | Updates & V2 Perks |
| :--- | :--- | :--- | :--- |
| **Free Online Sandbox** | **`$0`** | Browser-only interactive multi-asset demo at [demo.vortexex.cymru](https://demo.vortexex.cymru) *(no `$0` download package)* | Live evaluation |
| **Seasonal / Launch Intro Promo** *(When Active)* | **`$99` (1st Month)** | Standard tier scope (`V1 Base` + 1-way TG + `DLC-A` + `DLC-B`). Limit **1x per host/domain**; **100% creditable toward buyout**. | L1 Security & Stability Updates |
| **Standard Monthly** | **`$399 / mo`** | Single-Node **V1 Base** + Free Unlimited Custom Assets + **DLC-A** + **DLC-B** + 1-way Telegram alerts | **L1** Security & Stability Updates |
| **Pro Monthly** | **`$699 / mo`** | Standard + **DLC-D** (Interactive Telegram Bots) + **DLC-E** (Fullscreen PWA + Sign-Free iOS WebClip) | **L2** Growth Updates + **50% off V2 DLCs** |
| **Flagship Monthly VIP** | **`$999 / mo`** | **All 7 V1 Modules** (adds **DLC-C** Dual-Node WireGuard Isolation + **DLC-F** High-Freq Matching Port) | **L3 VIP Season Pass**: all future **V2 DLCs auto-unlocked** + priority docs troubleshooting |

### V1 Lifetime Buyout (`$2,800` Base / `$8,100` V1 All-In)

| V1 Module / Bundle | Lifetime Price | Notes |
| :--- | :--- | :--- |
| **V1 Base Multi-Asset Platform (`base_exchange`)** | **`$2,800`** | Clean 22-symbol US Equities Base, FREE unlimited custom instruments, Pure-JSON Market Pack Store, Spot & Perpetuals, zero-key feeds, DST engine, 4-role isolation, `xpub`, 1-way TG |
| **DLC-A (`dynamic_engine`)** | **`$1,500`** *(or **`$800`** standalone)* | Integrated module (`$1,500`) or standalone REST+WS Go engine (`$800`) |
| **DLC-B (`kline_hub`)** | **`$600`** | Multi-Asset High-Speed Kline Relay Hub |
| **DLC-C (`dual_wg`)** | **`$900`** | Dual-Node WireGuard Air-Gapped Isolation |
| **DLC-D (`tg_suite`)** | **`$500`** | Interactive Telegram Ops & Affiliate Bots |
| **DLC-E (`pwa_webclip`)** | **`$600`** | Fullscreen PWA + Sign-Free iOS WebClip |
| **DLC-F (`high_freq_matching`)** | **`$1,200`** | High-Frequency Matching Engine Port |
| **V1 All-In Lifetime Bundle** | **`$8,100`** | All 7 V1 Modules permanently unlocked |

---

## Security & Pure Software Delivery Guarantee

- **100% Self-Serve Turnkey Software Delivery**: We deliver clean, self-hosted software with full documentation. We never request server SSH keys, database passwords, or wallet secrets, and never access buyer servers.
- **Zero Private Keys on VPS**: Watch-only HD `xpub` derivation keeps signing keys offline.
- **Zero Backdoors & SHA-256 Verified Archives**: Every bundle is checksum-verified and runs solely inside your isolated server & PostgreSQL instance.
- **Partner Contact (Telegram)**: [@ANTolllo](https://t.me/ANTolllo)

---

<details>
<summary>Related Architecture Topics</summary>

`multi-asset trading platform` · `modular trading engine` · `equities forex commodities terminal` · `self-hosted trading infrastructure` · `docker trading system` · `custom financial instruments` · `market session scheduler` · `go binary sidecar` · `postgresql acid ledger` · `xpub watch-only custody` · `open-ui 10-language frontend`

</details>
