<div align="center">

# VortexEx — Turnkey White-Label Crypto Exchange & Dynamic Market Engine

**Launch a self-hosted, 10-language crypto trading & perpetual futures simulation platform on a single Linux VPS in 5 minutes.**

[English](README.md) · [繁體中文](docs/README.zh-TW.md) · [简体中文](docs/README.zh-CN.md) · [Русский](docs/README.ru.md) · [Tiếng Việt](docs/README.vi.md) · [Español](docs/README.es.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md)

[![Live Interactive Demo](https://img.shields.io/badge/LIVE_SANDBOX-Try_Interactive_Demo-00c896?style=for-the-badge)](https://demo.vortexex.cymru)
[![Official Storefront](https://img.shields.io/badge/DEPLOY_NOW-vortexex.cymru-0ea5e9?style=for-the-badge)](https://vortexex.cymru)
[![Reseller & Agency](https://img.shields.io/badge/WHOLESALE-Telegram_%40ANTolllo-26A5E4?style=for-the-badge)](https://t.me/ANTolllo)

</div>

---

## Live Interactive Sandbox (No Registration Required)

Test the live trading interface and custom token market simulation side-by-side directly in your browser:

- **Interactive Dual-Screen Demo**: [https://demo.vortexex.cymru](https://demo.vortexex.cymru)
- **Official Product & Licensing Portal**: [https://vortexex.cymru](https://vortexex.cymru)
- **Reseller / Agency Wholesale Inquiry**: [https://t.me/ANTolllo](https://t.me/ANTolllo)

> **What you can test in the Live Demo right now:**
> - Create a custom token with your own ticker and initial price in one click
> - Preview real-time candlestick charts and 15-level order book depth
> - Test multi-stage trend scheduling, instant wick simulation, and liquidity balance controls in real time

---

## Why Teams Switch from Traditional PHP Exchange Scripts to VortexEx

Traditional self-installed PHP/Laravel exchange scripts typically require manual PHP version pinning, separate Node.js/Queue/PM2 daemons, custom Nginx WebSocket reverse-proxy headers, and external chart feed wiring—leading to high setup overhead and frequent blank-chart or disconnect issues. VortexEx packages all runtime services, charting pipelines, and multilingual interfaces into a standardized single-command Docker bundle built for reliable self-hosted operations.

| Capability | Traditional Self-Installed PHP Scripts | VortexEx Commercial Turnkey |
| :--- | :--- | :--- |
| **Deployment Time** | 2–5 days of manual environment debugging | **~5 minutes** via single-command Docker installer |
| **Custom Token Listing** | Hardcoded static charts or broken mock loops | **One-click custom token listing** with real-time dynamic market engine |
| **Mainstream Market Pairs** | Manual API scraping, frequent chart white-screens | **70+ mainstream pairs** out of the box with multi-timeframe K-lines |
| **Brand Customization** | Editing HTML/CSS/PHP templates by hand | **Zero-code visual brand console** (logo, domain, colors, copy, languages) |
| **Global Localization** | Single language or broken machine translation | **10 native languages** built in with instant runtime switching |
| **Mobile Experience** | Desktop-only or requires App Store review | **Responsive mobile UI** + optional PWA & iOS WebClip profile |
| **Infrastructure Ownership** | Often tied to vendor SaaS lock-in | **100% self-hosted on your own Linux VPS** — full data sovereignty |

---

## Core Modules (Modular Add-On Licensing)

Start with the Base Exchange or the standalone Dynamic Market Engine, and unlock additional enterprise modules anytime without reinstalling:

1. **Base White-Label Exchange (`base_exchange`)**
   - 70+ mainstream spot & perpetual futures simulation pairs
   - Automated single-server Docker installer with reverse proxy & SSL support
   - Zero-code visual storefront & operations console
   - Native 10-language frontend (`EN`, `ZH-TW`, `ZH-CN`, `JA`, `KO`, `RU`, `VI`, `ES`, `PT`, `TH`)
2. **Proprietary Dynamic Market Engine (`dynamic_engine` — Also Available Standalone)**
   - One-click custom token creation with instant multi-timeframe historical backfill
   - 48-hour trajectory preview, multi-stage wave scheduling, and millisecond wick testing
   - Available either integrated into the exchange or as a standalone REST + WebSocket engine for existing platforms
3. **High-Speed Market Relay Hub (`kline_hub`)**
   - Server-side multi-timeframe K-line caching and relay to eliminate regional client connection drops
4. **Dual-Server Private Network Topology (`dual_wg`)**
   - Separate edge proxy server and isolated core ledger server connected over an encrypted private tunnel
5. **Operations & Affiliate Bot Suite (`tg_suite`)**
   - Lightweight Telegram operations alerts, affiliate performance lookup, and emergency controls
6. **PWA + iOS WebClip Full-Screen App (`pwa_webclip`)**
   - Branded home-screen installation and Apple `.mobileconfig` profile generation without App Store review
7. **Pluggable High-Frequency Execution Port (`high_freq_matching`)**
   - Standardized execution interface for plugging in external custom matching engines

---

## Flexible Licensing & Open-UI Architecture

Choose a licensing model that fits your rollout stage at [https://vortexex.cymru](https://vortexex.cymru):

| Plan Tier | Pricing | Duration & Scope | Server Rebind Policy |
| :--- | :--- | :--- | :--- |
| **7-Day Full Trial** | **$99** | 7 days, all 7 enterprise modules unlocked for full evaluation | Evaluation window |
| **Monthly Subscription** | **$399 / 30 days** | 30 days, all 7 enterprise modules unlocked | 1 free rebind per 30-day cycle |
| **Lifetime One-Time Buyout** | **From $2,800** | Permanent license (`base_exchange` $2,800 / `pkg_a_standalone` $800 / `flagship_all_in` $8,100) | 1 free server rebind every 180 days |

- **Open-UI Customization**: Plaintext HTML/CSS/JS across the trading frontend and dual operations admin consoles — customize themes, layouts, and copy directly without vendor lock-in.
- **Lv.2 Protected Core**: Compiled core services protected by Ed25519 cryptographic license verification for clean, self-hosted commercial stability.
- **Full 10-Language Coverage**: Native localization (`EN`, `ZH-TW`, `ZH-CN`, `JA`, `KO`, `RU`, `VI`, `ES`, `PT`, `TH`) spanning the user frontend, dual admin consoles, and Telegram operation bots.

---

## 5-Minute Self-Hosted Deployment Workflow

No manual dependency installation required. Any clean Ubuntu 22.04 / 24.04 VPS (2 vCPU / 4 GB RAM minimum) is sufficient:

1. **Select your package** at [https://vortexex.cymru](https://vortexex.cymru) and complete automated on-chain settlement (USDT or native coins across 6 major networks: TRC20, ERC20, BEP20, Solana, Polygon, Arbitrum).
2. **Receive instant delivery**: Your unique license key (`LIC-XXXXX`), 24-hour signed release package download link, and a pre-filled 3-line terminal install command.
3. **Paste into your Linux VPS terminal**: The installer automatically verifies package integrity (SHA-256), provisions containers, initializes the database, and outputs your private admin console URLs.
4. **Configure your brand visually**: Log into the visual console to upload your logo, set your brand name, manage tokens, and go live.

---

## Security & Clean Delivery Guarantee

- **Zero Backdoors**: Every release package is checksum-verified (SHA-256) and runs exclusively inside your own isolated server and database.
- **No Remote Vendor Access**: We never ask for your server SSH credentials, database passwords, or private wallet keys.
- **Isolated Admin Paths**: Standard `/admin` and `/console` paths return `404`; your operations console is mounted on a randomized private path generated during installation.
- **Offline Grace Protection**: Cryptographically signed license tickets include a 7-day offline grace window so brief network interruptions never disrupt operations.

---

## Global Reseller & Agency Wholesale Program

Web development agencies, turnkey deployment teams, and regional software distributors are welcome to partner with us:

- You handle client onboarding, custom deployment, and ongoing retainers under your own pricing.
- We provide clean self-hosted commercial release packages, volume wholesale licensing, and rapid license rebind/upgrade channels.
- **Partner Contact (Telegram)**: [@ANTolllo](https://t.me/ANTolllo)

---

<details>
<summary>Related Topics & Use Cases</summary>

`white-label crypto exchange` · `turnkey crypto exchange` · `crypto exchange script` · `ready-made crypto trading platform` · `self-hosted crypto exchange` · `docker crypto exchange` · `one-click exchange installer` · `perpetual futures simulator` · `paper trading exchange` · `custom token market maker` · `kline candlestick engine` · `multi-language trading platform` · `build your own crypto exchange` · `alternative to php exchange script` · `hollaex alternative` · `opendax alternative`

</details>
