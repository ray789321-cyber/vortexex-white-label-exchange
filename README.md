<div align="center">

# VortexEx — Turnkey White-Label Crypto Exchange & Dynamic Market Engine

**Tier-1 Market Feed Mirror + Proprietary Dynamic Market Engine + Open-UI Architecture — deploy a 10-language crypto spot & perpetual futures platform on your own Linux VPS in 5 minutes.**

[English](README.md) · [繁體中文](docs/README.zh-TW.md) · [简体中文](docs/README.zh-CN.md) · [Русский](docs/README.ru.md) · [Tiếng Việt](docs/README.vi.md) · [Español](docs/README.es.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md)

[![Live Interactive Sandbox](https://img.shields.io/badge/FREE_SANDBOX-Try_Interactive_Demo-00c896?style=for-the-badge)](https://demo.vortexex.cymru)
[![Official Storefront](https://img.shields.io/badge/DEPLOY_NOW-vortexex.cymru-0ea5e9?style=for-the-badge)](https://vortexex.cymru)
[![Reseller & Agency](https://img.shields.io/badge/WHOLESALE-Telegram_%40ANTolllo-26A5E4?style=for-the-badge)](https://t.me/ANTolllo)

</div>

---

## Free Online Interactive Sandbox (`$0` — No Registration Required)

Experience the live dual-screen trading terminal and custom token market simulator directly in your browser (browser sandbox only; there is no `$0` self-serve download package):

- **Interactive Dual-Screen Sandbox (`$0`)**: [https://demo.vortexex.cymru](https://demo.vortexex.cymru)
- **Live 1080p Full Product Walkthrough (English, 2:30)**: [https://vortexex.cymru/media/VortexEx_Showcase_EN_1080p.mp4](https://vortexex.cymru/media/VortexEx_Showcase_EN_1080p.mp4)
- **Live 1080p Full Product Walkthrough (繁體中文, 3:06)**: [https://vortexex.cymru/media/VortexEx_Showcase_ZH_1080p.mp4](https://vortexex.cymru/media/VortexEx_Showcase_ZH_1080p.mp4)
- **Official Storefront & Automated License Delivery**: [https://vortexex.cymru](https://vortexex.cymru)
- **Reseller & Agency Wholesale Desk**: [https://t.me/ANTolllo](https://t.me/ANTolllo)

> **What you can test live right now:**
> - Launch a custom token with your own ticker and starting price in one click with instant historical K-line backfill
> - Inspect real-time candlestick charts and 15-level order book depth synced with Tier-1 mainstream market feeds
> - Test multi-stage wave scheduling, millisecond wick simulation, and Futures Automatic Long/Short Liquidity Balance in real time

---

## Core Competitive Architecture

### 1. Tier-1 Market Feed Mirror + Proprietary Dynamic Market Engine
SMB operators and agencies can deliver a Tier-1 exchange candlestick and order book experience across **70+ mainstream spot & perpetual futures pairs** without locking millions of dollars in external liquidity deposits. Pair major exchange liquidity feeds with VortexEx's proprietary **Dynamic Market Engine** featuring **Futures Automatic Long/Short Liquidity Balance**, custom token issuance, 48-hour trajectory previews, and multi-stage trend orchestration.

### 2. Open-UI Architecture + Hardened Closed-Core
- **100% Open-Source Frontend UI**: Plaintext HTML/CSS/JS across all three frontend surfaces (`frontend`, `frontend_admin`, `frontend_portal_admin`) with **10 native idiomatic languages** (`EN`, `ZH-TW`, `ZH-CN`, `JA`, `KO`, `RU`, `VI`, `ES`, `PT`, `TH`). Buyers and agencies customize themes, layouts, and branding freely with zero vendor lock-in.
- **Hardened Closed-Core Binary Engine**: Compiled core execution, risk, and market engine services protected by Ed25519 cryptographic license verification and a **7-day offline grace window**.

### 3. 4-Role Commercial Permission Isolation
Built for real-world commercial teams and outsourced operations without exposing treasury or system controls:

| Role | Identifier | Permissions & Strict Isolation |
| :--- | :--- | :--- |
| **Boss Super-Admin** | `SUPER_ROOT` | Full control over liquidity engine, balances, wallet pools/`xpub`, risk parameters, system halt, and operator accounts. |
| **Promoter / Affiliate** | `affiliate` | Dedicated referral tracking, commission tiers, downline analytics, and Telegram performance lookup. |
| **Outsource Site Operator** | `SITE_OPERATOR` | **5-Tab Visual Screenshot-Guided Portal CMS** (branding, banners, notices, links, SEO/copy) + **isolated KYC review queue**. Strictly **zero access** to balances, wallets, or system halt controls. |
| **Trader** | `user` | Spot & perpetual futures trading, multi-network deposits/withdrawals, portfolio analytics, and instant 10-language switching. |

### 4. Watch-Only `xpub` Deposit Derivation (Zero Private Keys on VPS)
Support optional **HD `xpub` watch-only auto-address derivation** so your server generates unique user deposit addresses with **zero private keys ever stored on the VPS**, seamlessly compatible with manual deposit wallet pools for flexible treasury workflows.

### 5. 5-Minute Self-Serve Docker Deployment
Deploy on any clean Ubuntu 22.04 / 24.04 VPS in ~5 minutes via a single automated Docker installer—supporting both **Single-Node** deployments and **Dual-Node WireGuard Air-Gapped Topology** (`DLC-C`).

---

## Why Teams Replace Legacy PHP Exchange Scripts with VortexEx

| Capability | Legacy PHP / Laravel Scripts | VortexEx Commercial Turnkey |
| :--- | :--- | :--- |
| **Deployment Time** | 2–5 days of manual PHP/Nginx/Queue debugging | **~5 minutes** via self-serve Docker installer |
| **Market & Liquidity Feel** | Broken scrapers, frequent chart white-screens | **Tier-1 mainstream market feed mirror** + **Dynamic Market Engine** with Futures Long/Short Liquidity Balance |
| **Frontend Customization** | Tangled server-side templates | **100% Open-UI** (`frontend`, `frontend_admin`, `frontend_portal_admin`) + **5-tab Visual Screenshot-Guided Portal CMS** |
| **Role Isolation** | Single shared admin login | **4-Role Commercial Isolation** (`SUPER_ROOT`, `affiliate`, `SITE_OPERATOR`, `user`) |
| **Deposit Security** | Hot-wallet private keys exposed on server | **Watch-Only `xpub` HD Derivation** (zero private keys on VPS) + manual pool compatibility |
| **Global Localization** | Single language or broken machine copy | **10 idiomatic native languages** built in across trading UI, admins, and bots |
| **Mobile Experience** | Desktop-only or blocked by App Store review | **Responsive mobile UI** + **DLC-E** Fullscreen PWA & Sign-Free iOS WebClip |
| **Infrastructure Sovereignty** | Vendor SaaS lock-in | **100% self-hosted on your Linux VPS** (Single-Node or Dual-Node WireGuard) |

---

## Modular V1 Platform & Enterprise DLCs

Start with a Monthly Subscription or V1 Lifetime Buyout and unlock enterprise modules anytime without reinstalling:

- **V1 Base White-Label Exchange (`base_exchange`)**: 70+ mainstream pairs via Tier-1 market feed mirror, single-node 5-minute Docker installer, 4-role permission isolation, 5-tab Visual Screenshot-Guided Portal CMS, watch-only `xpub` / manual wallet pool deposits, 10 native languages, and **1-way Telegram deposit/withdrawal alerts**.
- **DLC-A — Proprietary Dynamic Market Engine (`dynamic_engine`)**: One-click custom token listing, instant historical K-line backfill, 48-hour trajectory preview, multi-stage wave scheduling, millisecond wick testing, and **Futures Automatic Long/Short Liquidity Balance** (also available as a standalone REST + WebSocket engine).
- **DLC-B — High-Speed Kline Relay Hub (`kline_hub`)**: Server-side multi-timeframe K-line caching and relay hub to eliminate regional client disconnects and chart blanking.
- **DLC-C — Dual-Node WireGuard Isolation (`dual_wg`)**: Air-gapped edge proxy node and isolated core ledger node connected over an encrypted WireGuard tunnel with zero public business ports on the core host.
- **DLC-D — Interactive Telegram Ops & Affiliate Bots (`tg_suite`)**: Two-way Telegram operations commands, emergency risk controls, and affiliate performance query bots.
- **DLC-E — Fullscreen PWA + Sign-Free iOS WebClip (`pwa_webclip`)**: Branded Android/desktop PWA and dynamic Apple `.mobileconfig` WebClip generator for full-screen mobile installs without App Store review.
- **DLC-F — High-Frequency Matching Engine Port (`high_freq_matching`)**: Standardized low-latency execution port for plugging in custom external matching engines.

---

## Commercial Licensing & Pricing

All plans are **100% self-serve turnkey software licenses** with automated delivery at [https://vortexex.cymru](https://vortexex.cymru).

### Online Sandbox, Launch Intro Promo & 3-Tier Monthly Subscriptions

| Plan Tier | Price | Included Modules & Scope | Updates & V2 Perks |
| :--- | :--- | :--- | :--- |
| **Free Online Sandbox** | **`$0`** | Browser-only interactive demo at [demo.vortexex.cymru](https://demo.vortexex.cymru) *(no self-serve `$0` download package)* | Live evaluation |
| **Seasonal / Launch Intro Promo** *(When Active)* | **`$99` (1st Month)** | Standard tier scope (`V1 Base` + 1-way TG alerts + `DLC-A` + `DLC-B`). Limit **1x per host/domain**; **100% creditable toward buyout**. | L1 Security & Stability Updates |
| **Standard Monthly** | **`$399 / mo`** | Single-Node **V1 Base** + 1-way Telegram deposit/withdrawal alerts + **DLC-A** (Dynamic Market Engine & Futures Liquidity Balance) + **DLC-B** (High-Speed Kline Relay Hub) | **L1** Security & Stability Updates |
| **Pro Monthly** | **`$699 / mo`** | Everything in Standard + **DLC-D** (Interactive Telegram Ops & Affiliate Bots) + **DLC-E** (Fullscreen PWA + Sign-Free iOS WebClip) | **L2** Growth Updates + **50% off V2 DLCs** |
| **Flagship Monthly VIP** | **`$999 / mo`** | **All 7 V1 Modules** (adds **DLC-C** Dual-Node WireGuard Isolation + **DLC-F** High-Frequency Matching Engine Port) | **L3 VIP Season Pass**: all future **V2 DLCs auto-unlocked** during active subscription + priority docs troubleshooting |

### V1 Lifetime Buyout (`$2,800` Base / `$8,100` V1 All-In)

Permanent self-hosted V1 licensing with **1 free server rebind per 180 days** (or **`$200` instant early rebind** anytime):

| V1 Module / Bundle | Lifetime Price | Notes |
| :--- | :--- | :--- |
| **V1 Base Exchange (`base_exchange`)** | **`$2,800`** | Core exchange, Open-UI, 4-role isolation, `xpub` derivation, 1-way TG alerts |
| **DLC-A (`dynamic_engine`)** | **`$1,500`** *(or **`$800`** standalone)* | Integrated add-on (`$1,500`) or standalone REST+WS engine (`$800`) |
| **DLC-B (`kline_hub`)** | **`$600`** | High-Speed Kline Relay Hub |
| **DLC-C (`dual_wg`)** | **`$900`** | Dual-Node WireGuard Air-Gapped Isolation |
| **DLC-D (`tg_suite`)** | **`$500`** | Interactive Telegram Ops & Affiliate Bots |
| **DLC-E (`pwa_webclip`)** | **`$600`** | Fullscreen PWA + Sign-Free iOS WebClip |
| **DLC-F (`high_freq_matching`)** | **`$1,200`** | High-Frequency Matching Engine Port |
| **V1 All-In Lifetime Bundle** | **`$8,100`** | All 7 V1 Modules permanently unlocked |

### V2 DLC Roadmap (Coming Soon)
- **Staking / Earn DLC** — Flexible & fixed-term yield vaults
- **Options DLC** — Short-cycle & binary/vanilla options module
- **New Chain Scanners** — Expanded automated multi-chain deposit indexing
- *Access Policy*: **Auto-unlocked** for active **`$999/mo` Flagship VIP** subscribers; **50% off** for **`$699/mo` Pro** subscribers; available as optional à la carte add-on DLCs for **V1 Lifetime Buyout** owners.

---

## 5-Minute 100% Self-Serve Deployment Workflow

Any clean Ubuntu 22.04 / 24.04 VPS (minimum 2 vCPU / 4 GB RAM) is ready to launch:

1. **Select your plan** at [https://vortexex.cymru](https://vortexex.cymru) and complete automated on-chain settlement (USDT or native coins across 6 major networks: TRC20, ERC20, BEP20, Solana, Polygon, Arbitrum).
2. **Instant automated delivery**: Receive your license key (`LIC-XXXXX`), 24-hour signed release download link (SHA-256 verified), and a pre-filled 3-line Docker terminal command.
3. **Paste & launch on your own VPS**: The self-serve installer verifies package integrity, builds containers, initializes the database, and prints your randomized private admin URLs.
4. **Configure visually**: Log into the 5-tab Screenshot-Guided Portal CMS to upload your brand logo, colors, notices, and tokens—and go live.

---

## Security, OPSEC & Clean Software Delivery Guarantee

- **100% Self-Serve Turnkey Software Delivery**: We ship clean, self-hosted commercial software with comprehensive deployment documentation. We never ask for your server SSH credentials, database passwords, or wallet keys, and never access buyer infrastructure.
- **Zero Private Keys on VPS**: Watch-only HD `xpub` deposit derivation keeps signing keys completely offline.
- **Zero Backdoors & SHA-256 Verification**: Every release bundle is checksum-verified and runs exclusively inside your own isolated server and database.
- **Randomized Private Admin Paths**: Default `/admin` and `/console` routes return `404`; your management consoles mount on randomized private paths generated at install time.
- **7-Day Offline License Grace Window**: Cryptographically signed Ed25519 license tickets ensure brief network outages never interrupt trading.

---

## Global Reseller & Agency Wholesale Program

Web development agencies, turnkey integrators, and regional software distributors can partner directly with VortexEx:

- Customize the 100% Open-UI frontend (`frontend`, `frontend_admin`, `frontend_portal_admin`) under your own client branding and pricing.
- Access volume wholesale software licensing, rapid license rebind/upgrade channels, and clean self-hosted release bundles.
- **Partner Contact (Telegram)**: [@ANTolllo](https://t.me/ANTolllo)

---

<details>
<summary>Related Topics & Use Cases</summary>

`white-label crypto exchange` · `turnkey crypto exchange` · `self-hosted crypto exchange` · `docker crypto exchange` · `one-click exchange installer` · `perpetual futures liquidity balance` · `custom token market engine` · `kline candlestick relay` · `xpub watch-only crypto deposit` · `open-ui crypto exchange` · `multi-language trading platform` · `alternative to php exchange script` · `hollaex alternative` · `opendax alternative`

</details>
