# VortexEx — Self-Hosted Multi-Asset Trading & Modular Execution Platform

> **Official Storefront & Modular Configurator:** https://vortexex.cymru  
> **Zero-Signup Dual-Screen Live Sandbox:** https://demo.vortexex.cymru  
> **Official Telegram:** [@ANTolllo](https://t.me/ANTolllo) · **Channel:** [@VortexExOfficial](https://t.me/VortexExOfficial) · **Email:** `support@vortexex.cymru`

**VortexEx** is a 5-minute Docker self-hosted trading infrastructure built on **Node.js 20 + compiled Go Binary Sidecar + PostgreSQL `NUMERIC(32,8)` ACID ledger** — zero custody, zero revenue share, 10-language open UI, and 4-role operator isolation.

*(This public showcase repository provides architecture documentation, live sandbox links, and transparent scope boundaries. Compiled release bundles are provisioned via Ed25519 licensing at [vortexex.cymru](https://vortexex.cymru).)*

---

## 3-Way Platform Comparison (Plain-English Breakdown)

We show where our modern stack crushes 1995-era PHP scripts and where `$100K+` enterprise white-label vendors still hold extras we honestly mark **`✕`** today (V1 ships rock-solid Spot & Perpetual Futures first; V2 expands step by step).

| What Matters | Old PHP + MySQL Scripts (1995-Era · `$500–$3K`) | **VortexEx (Node.js + Go Engine + PostgreSQL)** | Enterprise White-Label (`$50K–$250K+`) |
| :--- | :--- | :--- | :--- |
| **Setup & Maintenance** | ✕ Messy manual server setup (Baota/cPanel, PHP 7 plugins, Nginx); breaks often | **✓ Paste 3 commands on a blank Linux VPS; live in 5 mins (Docker Compose)** | ✓ Managed Kubernetes, but 3–6 month onboarding & DevOps retainers |
| **Money & Balance Safety** | ✕ Floating-point drift & missing row locks cause double-withdrawal exploits | **✓ Exact 8-decimal accounting with strict locks (`NUMERIC(32,8)` ACID)** | ✓ Institutional multi-region ACID ledger |
| **Charts & Smoothness** | ✕ Cron-job polling freezes, drops candles, jagged fake K-lines | **✓ Silky-smooth 6-market feeds & matching (compiled Go Binary Sidecar)** | ✓ Direct institutional LP feeds (high LP deposits & feed bills) |
| **Control & Security** | ✕ Cracked scripts at `/admin` notorious for SQLi & hidden backdoors | **✓ 100% on your VPS, random admin URL, 4-role isolation, watch-only `xpub`, optional WireGuard Dual-Node** | ✓ SOC2/HSM custody, but vendor controls your backend |
| **Fixed-Time Options & Staking/Earn** | Unstable third-party PHP plugins | **✕ Not in V1 yet (V2 Roadmap — catching up). V1 ships Spot & Perpetual Futures only.** | ✓ Paid add-on modules (`$20K–$50K` extra) |
| **Wall St. `<1ms` FIX 4.4 / FPGA** | ✕ None | **✕ Not included (built for Web/API retail & broker concurrency)** | ✓ Available on `$150K+` institutional tiers |
| **Bank Rails & Legal Licenses** | ✕ None | **✕ Software only — buyer handles local licensing & rails (0% custody, 0% rev share)** | ✓ Bundled legal/banking advisory (heavy KYC + 10–20% rev share) |
| **Real Cost & Go-Live** | `$500–$3K` + endless dev repair bills | **✓ `$399/mo` or `$2,800–$8,100` flat buyout · 5 mins · 0% Rev Share** | `$50K–$250K` setup + `$5K–$20K/mo` + 10–20% rev share · 3–6 mos |

---

## Transparent Pricing & Licensing

- **Free Online Sandbox:** `$0` — Test both Trader Terminal and 48H Trajectory Preview immediately at [demo.vortexex.cymru](https://demo.vortexex.cymru) (no registration).
- **1st-Month Launch Intro Promo:** `$99` (100% creditable toward buyout).
- **Monthly Plans:** Standard `$399/mo` · Pro `$699/mo` · Flagship VIP `$999/mo`.
- **Lifetime Buyout:** V1 Base `$2,800` · Standalone Package A (`dynamic_engine`) `$800` · V1 All-In Bundle `$8,100`.
- **Machine Rebind Policy:** Ed25519 signed tickets with 7-day offline grace and **1 free machine rebind every 180 days** (`$200` self-service early transfer within 180 days).
- **Compliance & OpSec:** 100% self-hosted software delivery via direct storefront ([vortexex.cymru](https://vortexex.cymru)) or Escrow (Contra). We never request server SSH keys or wallet private keys. Buyers are solely responsible for local financial licensing and regulatory compliance.

👉 **Try the zero-signup dual-screen sandbox:** https://demo.vortexex.cymru  
👉 **Configure & deploy in 5 minutes:** https://vortexex.cymru
