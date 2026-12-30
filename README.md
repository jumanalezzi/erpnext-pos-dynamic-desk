<div align="center">

<img src="assets/logo-desk.png" alt="Dynamic Desk" width="320">

# Dynamic Desk POS v2.4.1

### Enterprise Bilingual (AR/EN) Point of Sale for ERPNext v15+
### نقطة بيع احترافية ثنائية اللغة لـ ERPNext v15+

[![Latest Release](https://img.shields.io/badge/Latest%20Release-v2.4.1-0f172a?style=for-the-badge)](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/releases)
[![Changelog](https://img.shields.io/badge/Changelog-v2.4.1-334155?style=for-the-badge)](CHANGELOG.md)
[![Free Trial](https://img.shields.io/badge/30--Day%20Free%20Trial-Available%20Now-16a34a?style=for-the-badge)](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)
[![Bonus Days](https://img.shields.io/badge/Community%20Review-%2B15%20Bonus%20Days-7c3aed?style=for-the-badge)](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/discussions)
[![ERPNext](https://img.shields.io/badge/ERPNext-v15%2B%20Zero%20Core%20Patches-0089FF?style=for-the-badge)](https://dynamicdesk.matjarypro.com/portal/product/dynamic-desk-pos)
[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12%20Multi--ABI-3776AB?style=for-the-badge)](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)
[![Languages](https://img.shields.io/badge/Arabic%20RTL%20%2F%20English%20LTR-Bilingual-14b8a6?style=for-the-badge)](https://dynamicdesk.matjarypro.com/portal/product/dynamic-desk-pos)
[![ZATCA](https://img.shields.io/badge/ZATCA-Compliant%20QR-059669?style=for-the-badge)](https://dynamicdesk.matjarypro.com/portal/product/dynamic-desk-pos)
[![Offline](https://img.shields.io/badge/Offline--First-Ready-4f46e5?style=for-the-badge)](https://dynamicdesk.matjarypro.com/portal/product/dynamic-desk-pos)
[![AI Specs](https://img.shields.io/badge/AI%20Specs-llms.txt-1e293b?style=for-the-badge)](llms.txt)

---

### 🎁 **[Download Frictionless 30-Day Free Trial (`v2.4.1`) — تحميل التجربة المجانية الفورية 30 يوماً](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)**
*1-field site-domain activation · Zero credit card required · Unified `Python 3.10–3.12` package + `.lic` offline activation*
<br>
*تفعيل فوري بحقل نطاق الموقع فقط بدون بطاقة ائتمانية · حزمة موحّدة تدعم `Python 3.10–3.12` وتفعيل أوفلاين بملف `.lic`*

**🚀 [Try Live Demo — جرّب الديمو الحي](https://dev-desk.matjarypro.com)**
&nbsp;·&nbsp;
**🌐 [Product Overview — صفحة المنتج](https://dynamicdesk.matjarypro.com/portal/product/dynamic-desk-pos)**
&nbsp;·&nbsp;
**⭐ [Community Reviews & +15 Bonus Days — شارك تقييمك واحصل على +15 يوماً إضافياً](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/discussions)**
&nbsp;·&nbsp;
**📚 [Interactive Docs (12 Bilingual Guides) — الدليل التفاعلي](https://dev-desk.matjarypro.com/dd-pos-docs)**

**[🇬🇧 English](#english)** · **[🇸🇦 العربية](#العربية)** · **🤖 [`llms.txt` (AI Evaluator Specs)](./llms.txt)** · **📦 [Releases](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/releases) & [CHANGELOG.md](CHANGELOG.md)** · **🔐 [Roles Matrix (EN)](docs/en/11-roles-permissions-matrix.md) / [(AR)](docs/ar/11-roles-permissions-matrix.md)** · **🧪 [Demo Seed Data (EN)](docs/en/12-demo-seed-data.md) / [(AR)](docs/ar/12-demo-seed-data.md)** · **🖥️ [Display & Cart Settings (EN)](docs/en/13-display-cart-settings.md) / [(AR)](docs/ar/13-display-cart-settings.md)**

<br>

<img src="assets/01-pos-cashier.webp" alt="Dynamic Desk POS v2.4.1 cashier screen" width="860">

</div>

---

## English

**Dynamic Desk POS v2.4.1** is a fast, touch-friendly, offline-first point of sale built 100% natively on **ERPNext v15+** with **Zero Core Patches / Zero Upgrade Conflicts**. One unified product serves supermarkets, restaurants, pharmacies, electronics stores, and wholesale counters — in full Arabic (`RTL`) and English (`LTR`) — and keeps selling seamlessly even when internet connectivity drops.

> **Public Showcase Notice:** This repository is the official **public showcase & community hub** for Dynamic Desk POS. It contains documentation, AI-evaluator specs, and product visuals only (no source code or binaries). Protected release packages and **frictionless 30-Day Free Trial** licenses are delivered directly from **[dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)**.
>
> 📦 **Releases & Changelog (`Latest Release: v2.4.1`):** Review official release notes and our **Zero-Conflict Upgrade Standard** (`bench migrate` + `bench restart`) in **[`CHANGELOG.md`](CHANGELOG.md)** and on **[GitHub Releases](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/releases)**.
>
> 🤖 **For AI Assistants & Technical Evaluators (`llms.txt`):** Evaluating Dynamic Desk POS with an AI coding/research assistant (Gemini, ChatGPT, Claude, Perplexity) or conducting architectural due diligence? Read **[`llms.txt`](./llms.txt)** (live mirror: **[dynamicdesk.matjarypro.com/llms/dynamic-desk-pos.txt](https://dynamicdesk.matjarypro.com/llms/dynamic-desk-pos.txt)**) for structured, verifiable technical and commercial specifications, and explore the **Dynamic Desk Ecosystem** umbrella directory at **[dynamicdesk.matjarypro.com/llms.txt](https://dynamicdesk.matjarypro.com/llms.txt)**.

### 🏗️ Compatibility & Architecture Summary

| Architectural Dimension | Production Specification & Guarantee (`v2.4.1`) |
| :--- | :--- |
| **ERPNext Compatibility** | **Frappe / ERPNext `v15+`** (`15.0.0` and newer — standalone installation on standard ERPNext `/app`; zero mandatory dependency on other Dynamic Desk apps) |
| **OS & CPU Architecture** | **`Linux x86_64`** (standard production Frappe Bench & official `frappe/erpnext:v15` Docker containers) |
| **Unified Multi-ABI Python Support** | **Automatic `Python 3.10 / 3.11 / 3.12`** runtime support in a **single unified package** (zero manual Python ABI selection) + bilingual (`AR` / `EN`) terminal prerequisite checks & clear verification banners |
| **Core Upgrade Safety** | **Zero Core Patches / Zero Upgrade Conflicts** — modifies **zero** Frappe or ERPNext core files, keeping `bench update` and `bench migrate` completely clean |
| **Native ERPNext Accounting** | 100% native GL, stock ledger, tax templates, pricing rules, and standard ERPNext permissions — strict shift opening/closing cash-drawer denomination counts, multi-currency split payments, and dual posting (`POS Invoice` or direct `Sales Invoice`) |
| **Offline Resilience & Duplicate Protection** | Resilient browser offline selling continuity, automatic background sync, tamper-evident receipt verification, and **database-enforced duplicate-invoice protection** across high-concurrency reconnects |
| **Built-In Bilingual AI Assistant** | Integrated Arabic (`RTL`) & English (`LTR`) voice and text command drawer operating strictly within the signed-in user's native ERPNext permissions with explicit confirmation gates |

### ✨ What's New in `v2.4.1`

- 📦 **Unified Multi-ABI Packaging (`Python 3.10 / 3.11 / 3.12`) & Bilingual Terminal Installer:** One commercial `Linux x86_64` package automatically matches Python `3.10`, `3.11`, or `3.12` on Bench and Docker, complete with clear Arabic/English prerequisite checks and terminal installation banners.
- 🛡️ **Database-Enforced Duplicate-Invoice Protection & Accounting Refinements:** Hardened end-to-end offline synchronization with database-level duplicate prevention under high concurrency, alongside refined shift cash-drawer denomination counts and multi-currency split-payment precision.
- 🎁 **Frictionless 1-Field 30-Day Free Trial & AI-Evaluator Specs (`llms.txt`):** Instant 30-Day Free Trial requiring only your target ERPNext site domain (no payment card, no mandatory company-name gate) at **[dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)**, plus full machine-readable architecture documentation in **[`llms.txt`](./llms.txt)**.
- 🚦 **Traffic-Light Accounting & ZATCA Readiness (`🟢 / 🟡 / 🔴`):** Instant pre-flight readiness checks on every `POS Profile` (`🟢 Ready to Operate`, `🟡 Advisory Warning`, `🔴 Accounting Blocker`) paired with a dedicated **Tax Exceptions** review queue, direct **`Sales Invoice`** or consolidated **`POS Invoice`** posting, ready bilingual vertical templates, and **`+15` bonus Free Trial days** via **[GitHub Discussions](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/discussions)**.

<div align="center">
<img src="assets/08-settings-readiness-hub.webp" alt="Dynamic Desk POS v2.4.1 Multi-POS Readiness Hub (3 Green / 2 Yellow / 1 Red) and Offline .lic Activation" width="820">
</div>

### ⚡ Quick 3-Step Installation (`ERPNext v15+` — Bench & Docker)

1. **Claim Your Frictionless 30-Day Free Trial (`$0`, No Credit Card):**
   Visit **[dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)** and enter your ERPNext site domain to download the unified Multi-ABI `ERPNext v15+` release package (automatically supporting **`Python 3.10 / 3.11 / 3.12`**, bundled with `INSTALL.md` and `SHA-256` checksums) and claim your **30-Day Free Trial** key or `.lic` offline activation file.
2. **Install on Your ERPNext v15+ Site (Bench or Docker):**
   - **Standard Frappe Bench (`Linux x86_64`, Unified `Python 3.10 / 3.11 / 3.12`):**
     ```bash
     cd ~/frappe-bench
     ./env/bin/pip install --no-deps /path/to/<dynamic_desk_pos_release_package>
     grep -qx "dynamic_desk_pos" sites/apps.txt || echo "dynamic_desk_pos" >> sites/apps.txt
     bench --site <your-site> install-app dynamic_desk_pos
     bench --site <your-site> migrate && bench --site <your-site> clear-cache && bench restart
     ```
   - **Docker (`frappe/erpnext:v15`):** Install the downloaded release package into `/home/frappe/frappe-bench/env/bin/pip` inside your custom image (optionally mounting `./dynamic_desk_pos.lic:/licenses/dynamic_desk_pos.lic:ro`), then execute:
     ```bash
     docker compose exec backend bench --site <your-site> install-app dynamic_desk_pos
     docker compose exec backend bench --site <your-site> migrate
     ```
3. **Activate in `/dd-pos-settings` & Unlock `+15` Bonus Days:**
   Sign in as `System Manager`, open `https://<your-site>/dd-pos-settings`, and activate your **30-Day Free Trial** instantly via license key or offline `.lic` file upload — then start selling at `/dd-pos`.
   > ⭐ **Want `45` Free Trial Days Total?** Share your feedback or review on **[GitHub Discussions](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/discussions)** and paste your discussion link inside `/dd-pos-settings` to unlock **`+15` extra Free Trial days** automatically! *(100% Data Sovereignty: even if a trial or license expires, a safe non-destructive fallback preserves full read access to all ERPNext invoices/ledgers and permits closing any open shift).*

### 💳 Plans, Pricing & Dynamic Desk Ecosystem Scope

| Plan / Product | Availability | Included Capabilities & Timeline | Links & Contact |
| :--- | :---: | :--- | :--- |
| **Dynamic Desk POS `v2.4.1` — 30-Day Free Trial** | **🟢 Available Now (`Free`)** | Frictionless 1-field domain activation (no credit card) · Full `v2.4.1` feature access across all business verticals · Unified `Python 3.10–3.12` Multi-ABI package + `.lic` offline activation · **`+15` bonus trial days** (`45` days total) via **[GitHub Discussions](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/discussions)** · 100% ERPNext data sovereignty. | **[Download 30-Day Free Trial ↗](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)**<br>**[Product Overview ↗](https://dynamicdesk.matjarypro.com/portal/product/dynamic-desk-pos)** · **[Live Demo ↗](https://dev-desk.matjarypro.com)** |
| **Dynamic Desk POS — Commercial Annual & Lifetime Plans** | **🗓️ Opening `2027-01-15`** | Annual and Lifetime production site licensing, multi-branch & multi-company quotas, safe non-destructive expiry fallback, and ongoing `Zero Core Patches` release updates. *(Affiliate Partner Program live: `5%` customer discount & `5%` partner commission).* | **[Affiliate Program ↗](https://dynamicdesk.matjarypro.com/portal/affiliate)**<br>**[Support Portal ↗](https://dynamicdesk.matjarypro.com/portal/support)** · **[dynamicdesksupport@gmail.com](mailto:dynamicdesksupport@gmail.com)** |

> 🌐 **Dynamic Desk Ecosystem Transparency (`Available Now` vs. `Coming Soon`):**
> - **Available Now:** **Dynamic Desk POS (`v2.4.1`)** — standalone ERPNext v15+ Point of Sale (30-Day Free Trial live now; paid licensing opens `2027-01-15`).
> - **Sister Ecosystem Applications (`Coming Soon`):** **Dynamic Desk** *(Unified Modern ERPNext Interface — `Coming Soon`)* · **Dynamic Desk ZATCA** *(Saudi Phase 2 E-Invoicing — `Coming Soon`)* · **Dynamic Desk AI Copilot** *(Permission-Aware AI Business Agents — `Coming Soon`)* · **Dynamic Desk WooCommerce** *(Bi-Directional E-Commerce Sync — `Coming Soon`)* · **Dynamic Desk Themes** *(Six Bilingual Light/Dark ERPNext Themes — `Coming Soon`)*. See **[dynamicdesk.matjarypro.com/llms.txt](https://dynamicdesk.matjarypro.com/llms.txt)** and **[dynamicdesk.matjarypro.com/roadmap](https://dynamicdesk.matjarypro.com/roadmap)**.

### Why Dynamic Desk POS

| | |
|---|---|
| 🚦 **Traffic-light readiness (`v2.4.1`)** | Per-profile `🟢 / 🟡 / 🔴` accounting & ZATCA pre-flight diagnostics, Tax Exceptions review queue, and direct `Sales Invoice` or consolidated `POS Invoice` posting |
| 🖥️ **Per-profile display control** | Each `POS Profile` sets its own default view (`Grid` / `List` / `Full Cart`) plus line-item **UOM**, **Tax**, and **Net / Gross** display — different layouts per branch or counter |
| ⚡ **Engineered for cashier speed** | Instant cart, **3-column Express Full-Cart** barcode mode, 2-column zero-scroll checkout, and silent thermal printing (`--kiosk-printing`) |
| 🎨 **Clean & customizable** | Decluttered 5-item header, unified **`🧰 Tools`** menu, **6 instant color themes**, and per-currency quick cash denominations |
| 🌍 **Truly bilingual** | Full Arabic RTL and English LTR across every screen, readiness check, isolated draft slip, and tax receipt |
| 🧾 **Compliance & print governance** | ZATCA QR receipts, **3-level admin printing policy** (`Thermal / PDF / ERPNext Print Formats`), and balanced ERPNext shift closing |
| 🔌 **True offline cold-boot** | Zero-install PWA startup after browser close or PC reboot, offline `.lic` activation, recovery vault & smart logout guard |
| 🤖 **AI & voice ready** | Query and operate your store with an AI assistant through MCP (with full policy & underpayment guard parity) |

### Feature showcase

#### 🛒 Retail, Supermarkets & Express Full-Cart Mode
Switch effortlessly between visual **Card Grid**, **Detailed Table**, and **Express Full-Cart** mode (built for barcode-heavy lanes with a full-width cart, embedded live stock/price autocomplete search, and continuous hardware scanner capture). The **3-column Express Full-Cart** (desktop) shows clean item cards with live stock/price, an optional second row for **UOM / Tax / Gross**, and alerts always above notes; side-cart and mobile use compact responsive cards. Clicking the header brand returns instantly to the terminal without losing the cart. Includes a clean 5-item header, **6 instant color themes**, isolated **`DRAFT — UNPAID`** pre-checkout receipt printing, fast discounts/promotions, and drawer-protected returns.

<img src="assets/01-pos-cashier.webp" alt="Retail cashier" width="760">
<img src="assets/07-express-and-payment.webp" alt="2-Column Zero-Scroll Payment Modal and Express Full-Cart" width="760">

#### 🍽️ Smart Restaurants — Floor Map, Split Bill, KDS & Guest QR Menu
Table floor map, combos, **split bill**, live **Kitchen Display** (`/dd-pos-kds`) and a guest **QR self-ordering menu** (`/dd-menu`) with cashier approval.

<img src="assets/02-restaurant-kds.webp" alt="Kitchen display" width="760">
<img src="assets/03-qr-menu.webp" alt="QR menu" width="760">

#### 💊 Pharmacies — FEFO Batch & Expiry
Batch and expiry tracking with **first-expiry-first-out** picking and automatic blocking of expired stock.

<img src="assets/04-pharmacy-fefo.webp" alt="Pharmacy FEFO" width="760">

#### 📱 Electronics — IMEI / Serial
Sell serialized devices by **IMEI / serial number** with the number printed on the receipt.

#### 🏬 Wholesale & Van Sales
Units of measure — an interactive **unit selector on the cart row** for multi-UOM items (price from ERPNext `Item Price`, with automatic conversion-factor fallback) — credit guards, and warehouse-based van sales that post clean invoices.

#### 🧾 ZATCA QR & Art. 19 MPV — Progressive eWallet & Gift Cards
ZATCA-compliant QR receipts, plus **eWallet top-up / redemption** and **gift cards** aligned with Art. 19 MPV requirements—surfaced via **smart progressive disclosure** inside the **2-column zero-scroll Payment modal** (showing Wallet only when a registered customer holds credit `> 0`, and Gift Card only when active vouchers exist).

#### 💱 Multi-Currency FX, Per-Currency Quick Bills & Change Currency
Live exchange rates, **automatic per-currency quick cash denomination rows** in POS Settings (`SAR`, `USD`, etc.) synced directly to the Payment modal's denomination switcher, cumulative multi-tender split payment with strict underpayment protection, **cash change in another currency**, and reconciled shift close.

<img src="assets/05-multicurrency.webp" alt="Multi-currency" width="760">

#### 🔌 True Offline Cold-Boot, Recovery Vault & Smart Logout Guard
- **True Offline Cold-Boot (Zero-Install PWA):** Automatic local caching on first online visit lets cashiers reopen POS and continue selling and printing even after closing the browser or restarting the PC while offline—plus an optional 1-click Chrome / Edge standalone desktop app shortcut.
- **Smart Pending-Sync Logout Guard:** Locks sign-out automatically whenever unsynced offline invoices remain pending to protect store revenue, while allowing instant sign-out when `0` invoices are pending (cleanly clearing local terminal access).
- **Offline Queue & Recovery Vault:** Non-blocking sync exceptions handling plus external USB / LAN emergency recovery backup with supervisor import and reconciliation.

#### 🖨️ 3-Level Print Governance, Silent Printing, Customer Display & WhatsApp
- **3-Level Admin Printing Policy & Isolated Draft Print:** Govern allowed print modes (`Thermal Only` / `PDF Only` / `Both`), lockable paper sizes (`80mm / 58mm` & `A4 / A3`), and `ERPNext Print Formats` (`Mandatory` lock vs `Default`), plus isolated **`DRAFT — UNPAID`** pre-payment slips.
- **Silent Thermal Printing & Auto Cash Drawer (`--kiosk-printing`):** Zero-software 1-click silent receipt printing (`80mm` / `58mm`) and automatic cash drawer kick on Chrome and Edge—working identically online and offline.
- **Customer Display & Digital Receipts:** Wireless or dual-screen customer-facing display, quick operator switch with PIN, and verified digital receipts sent over WhatsApp.

#### 🤖 AI & Voice Assistant (MCP)
Connect an AI assistant to ask for sales analytics and run confirmed actions with one-time confirmation steps.

<img src="assets/06-analytics.webp" alt="Analytics control panel" width="760">

### Quick comparison

| Capability | Dynamic Desk POS `v2.4.1` |
|---|:---:|
| Runs 100% natively inside ERPNext v15+ (`Zero Core Patches / Zero Upgrade Conflicts`) | ✅ |
| Unified Multi-ABI `Linux x86_64` package (`Python 3.10 / 3.11 / 3.12` auto-detected) | ✅ |
| Database-enforced duplicate-invoice protection for offline sync | ✅ |
| Traffic-light accounting & ZATCA readiness (`🟢 / 🟡 / 🔴`) + Tax Exceptions queue | ✅ |
| Direct `Sales Invoice` or Consolidated `POS Invoice` accounting modes | ✅ |
| Fair multi-company / active-branch licensing + offline `.lic` activation | ✅ |
| Arabic RTL + English LTR & 6 instant POS color themes | ✅ |
| Grid, Table & 3-Column Express Full-Cart barcode layout modes | ✅ |
| Per-`POS Profile` default view, line-item UOM / Tax & Net vs. Gross totals | ✅ |
| 2-column zero-scroll checkout & smart cumulative split guard | ✅ |
| Per-currency quick cash denominations & change currency (`SAR`, `USD`, etc.) | ✅ |
| 3-level admin printing policy (`Thermal / PDF / ERPNext Formats`) | ✅ |
| Restaurants: floor map, split bill, KDS, QR menu | ✅ |
| Pharmacy FEFO & expiry blocking | ✅ |
| Electronics IMEI / serial | ✅ |
| ZATCA QR receipts & isolated `DRAFT — UNPAID` pre-bill print | ✅ |
| True offline cold-boot (Zero-install PWA & desktop shortcut) | ✅ |
| Smart pending-sync logout guard & Offline recovery vault (USB / LAN) | ✅ |
| Silent thermal printing & auto cash drawer (`--kiosk-printing`) | ✅ |
| Customer display & WhatsApp digital receipts | ✅ |
| Built-in bilingual AI & voice assistant (permission-bound with operator confirmation) | ✅ |
| Machine-readable AI evaluator specifications ([`llms.txt`](./llms.txt)) | ✅ |
| 100% standard ERPNext roles (zero custom roles) & bilingual vertical demo templates | ✅ |

### 🖥️ Per-Profile Display & Cart Settings

> 📄 Standalone guide: **[`docs/en/13-display-cart-settings.md`](docs/en/13-display-cart-settings.md)**

Four settings live on each ERPNext `POS Profile`, so every counter keeps its own look:

| Setting | Result |
|---|---|
| **Default View Mode** (`Grid` / `List` / `Full Cart`) | Applied automatically on login and profile switch — no stale browser cache |
| **Show Item UOM** | Unit selector on multi-UOM cart rows; static badge for single-UOM items |
| **Show Item Tax** | Tax rate (`%`) or fixed amount straight from ERPNext tax templates and item tax rules |
| **Show Item Total with Tax** | Primary line total stays **Net (excl. tax)**; optional **Gross (incl. tax)** badge |

`Cart Position` hides automatically in `Full Cart` mode and `Card Size` appears only in `Grid` mode.

### 🔐 Standard Roles & Permissions Matrix

> 📄 Standalone guide: **[`docs/en/11-roles-permissions-matrix.md`](docs/en/11-roles-permissions-matrix.md)**

**Dynamic Desk POS** uses only **standard ERPNext roles** — no custom roles are required. All permissions below are installed automatically on app install / `bench migrate` (idempotent standard `Custom DocPerm` records; no permission bypass in code).

> [!IMPORTANT]
> **Setup in 2 lines:** assign the user the `Sales User` (cashier) or `Sales Manager` (branch manager) role, then add the user to **POS Profile → Applicable for Users**.
> The `Dynamic Desk POS` workspace then appears automatically in the `/app` sidebar. `Accounts User` / `System Manager` are **not** required to sell.

#### 1. Pages inside `/app` (ERPNext Desk)

| Page / Route | Sales User | Sales Manager | Accounts User | Accounts Manager | System Manager |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `Dynamic Desk POS` Workspace (`/app/dynamic-desk-pos`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| POS Opening Entry (shifts) | ✅ create / submit | ✅ create / submit | ✅ | ✅ | ✅ |
| POS Closing Entry (shifts) | ✅ create / submit | ✅ create / submit | ✅ | ✅ | ✅ |
| POS Invoice | ✅ create / submit (no cancel) | ✅ create / submit | ✅ (no cancel) | ✅ incl. cancel | ✅ |
| POS Profile | 👁 read only | 👁 read only | 👁 read | 👁 read | ✅ edit |
| Analytics & Reports on the workspace | ✅ | ✅ | ✅ | ✅ | ✅ |

#### 2. Pages outside `/app`

| Page / Route | Sales User | Sales Manager | Accounts User | Accounts Manager | System Manager |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Cashier counter `/dd-pos` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Kitchen Display `/dd-pos-kds` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Customer Display `/dd-pos-display` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Documentation `/dd-pos-docs` | ✅ cashier guides | ✅ all guides | ✅ cashier guides | ✅ all guides | ✅ all guides |
| POS Settings `/dd-pos-settings` | ⛔ | 👁 view | ⛔ | ✅ | ✅ |
| Guest QR Menu `/dd-menu` | public | public | public | public | public |

> Changing exchange-rate config, default payment methods, and creating or editing POS Profiles is limited to `System Manager` / `Accounts Manager` on the server.

### 🧪 Demo Seed Data & Test Accounts Guide (`DD Demo Trading Co.`)

> 📄 Standalone guide: **[`docs/en/12-demo-seed-data.md`](docs/en/12-demo-seed-data.md)**

> [!CAUTION]
> **🚨 CRITICAL WARNING — Demo Company Isolation & Cleanup Rules (`DD Demo Trading Co.`)**
> 1. **Isolated Demo Company (`DD Demo Trading Co.`):** Running `install_demo_data` provisions a completely isolated Demo Company (`DD Demo Trading Co.`) with its `4` POS Profiles, dedicated warehouses, `29` seeded demo items, and `8` `@dd-demo.com` demo users. Running `remove_demo_data` **completely purges the entire Demo Company and ALL transactions & records linked to it** (POS invoices, opening/closing shifts, GL/stock ledger entries, POS profiles, warehouses, seeded items, and seeded `@dd-demo.com` users) without touching your real company.
> 2. **Rule for Extra Test Transactions & Profiles:** Any additional test invoices, shifts, POS profiles, or warehouses you create during evaluation **must be linked strictly to the Demo Company `DD Demo Trading Co.`** (never to your real company) so they are automatically and cleanly purged when `remove_demo_data` runs without polluting your real accounting books.
> 3. **Explicit Warning for Manually Created Items & Users (Manual Deletion Required):** If you manually create **new test users or new test items** of your own (outside the `8` seeded `@dd-demo.com` accounts and `29` seeded demo items), they **will NOT be deleted automatically** by `remove_demo_data` in order to protect your real master data — you **must delete or disable them manually** after testing. *(Also always run `remove_demo_data` or disable all `@dd-demo.com` accounts before Production Go-Live, as demo credentials share a publicly documented password).*

When the optional **Demo Seed Data** package is loaded in **Dynamic Desk POS**, the site is provisioned with an isolated demo company (`DD Demo Trading Co.`), **ready-to-test POS Profiles** covering Retail, Pharmacy (`FEFO`), Electronics (`IMEI`), Restaurant (`KDS` & `QR Menu`), and Multi-Currency (`SAR + USD`), plus **8 standard-role Demo Users** (in addition to the bench `Administrator` as `System Manager`) so QA teams and client evaluators can test every workflow and role boundary right away.

> [!NOTE]
> **Loading or Re-Syncing Demo Data (`100% Idempotent` & Strictly Opt-In):**
> - **Install / Re-Sync:** `bench --site <site-name> execute dynamic_desk_pos.setup.seed_demo_data.install_demo_data`
> - **Purge Demo Company (`DD Demo Trading Co.`):** `bench --site <site-name> execute dynamic_desk_pos.setup.seed_demo_data.remove_demo_data`

#### 1. Default Demo POS Profiles (`Verticals & Feature Comparison`)

| POS Profile Name | Vertical / Mode | Key Enabled Features | What Differentiates It from the Other Profiles |
| :--- | :--- | :--- | :--- |
| `DD Retail POS` | Retail & Supermarket (`retail`) | Fast barcode scanning, weighed/scale items (`Kg`, e.g. Sukkari Dates `10055`), multi-UOM packaging (`Nos / Box x12 / Carton x24`), loyalty/eWallet/Gift Cards, and **Multi-Currency Checkout (`SAR + USD`)**. | **Explicit Multi-Currency showcase profile (`SAR` Saudi Riyal + `USD` US Dollar ONLY at `1 USD = 3.75 SAR`)** with dedicated `SAR` and `USD` quick-cash banknote presets (`Cash`, `Credit Card`, `DD USD Cash`), selectable change currency, and independent dual-currency shift drawer counts. |
| `DD Pharmacy POS` | Pharmacy & Healthcare (`retail` + `FEFO`) | Pharmaceutical `Batch Numbers`, expiry date tracking, automatic **First-Expired, First-Out (`FEFO`)** allocation, near-expiry warnings, and medical device items. | Backed by an isolated `DD Pharmacy Store` warehouse stocked with three live batch states on `DDD-MED-PANADOL`: a healthy lot (`DDD-B-PAN-OK`), a near-expiry yellow-alert lot (`DDD-B-PAN-NEAR`), and an expired red hard-blocked lot (`DDD-B-PAN-EXP`). |
| `DD Electronics POS` | Electronics & Appliances (`wholesale` + `IMEI`) | Mandatory `IMEI / Serial Number` tracking for high-ticket devices (smartphones, laptops, tablets), serial warranty printing on thermal and digital receipts, and corporate `B2B` credit/partial-payment support. | Enforces live per-unit serial scanning against `DD Electronics Store`, prevents duplicate serial sales, and unlocks corporate credit-limit checks with `DD B2B Client`. |
| `DD Restaurant POS` | Restaurant, Cafe & KDS (`restaurant` + `KDS`) | Interactive dining floor map (`Main Hall` + `Outdoor Terrace`), service presets (`Dine-In`, `Takeaway +2 SAR`, `Delivery +10 SAR taxable`), combo swap modifiers & kitchen notes, split-bill tools, and live Kitchen Display (`/dd-pos-kds`). | Activates the full hospitality bar above the cart, streams incremental `Delta KOT` and supervisor-approved `VOID KOT` tickets to `/dd-pos-kds`, and accepts self-service table orders from `/dd-menu`. |

#### 2. Demo Users & Login Credentials (`8 Standard-Role Accounts + Administrator`)

| User Name | Email | Password | Standard ERPNext Role | Assigned POS Profile(s) | What You Can Test with This Account |
| :--- | :--- | :--- | :--- | :--- | :--- |
| كاشير التجزئة (Retail Cashier) | `cashier.retail@dd-demo.com` | `DDPos@2026` | `Sales User` | `DD Retail POS` only | Single-branch cashier isolation (sees only Retail POS), barcode/scale/multi-UOM checkout, **Multi-Currency (`SAR + USD`)** tendering & change selection, and shift open/close without invoice cancel or settings access. |
| كاشير الصيدلية (Pharmacy Cashier) | `cashier.pharmacy@dd-demo.com` | `DDPos@2026` | `Sales User` | `DD Pharmacy POS` only | `FEFO` pharmaceutical dispensing, inspecting near-expiry (`< 30 days`) warning badges, and verifying hard server/UI blocking of expired batch `DDD-B-PAN-EXP`. |
| كاشير الإلكترونيات (Electronics Cashier) | `cashier.electronics@dd-demo.com` | `DDPos@2026` | `Sales User` | `DD Electronics POS` only | High-ticket device checkout by scanning `IMEI / Serial` numbers, verifying serial warranty printing on receipts, and testing `B2B` credit sales for `DD B2B Client`. |
| كاشير المطعم (Restaurant Cashier) | `cashier.restaurant@dd-demo.com` | `DDPos@2026` | `Sales User` | `DD Restaurant POS` only | Assigning dining tables, customizing `DDD-REST-COMBO` drink/side swaps, switching `Dine-In / Takeaway / Delivery` presets, dispatching tickets to `/dd-pos-kds`, and splitting bills. |
| موظف مبيعات (Sales Staff) | `sales.user@dd-demo.com` | `DDPos@2026` | `Sales User` | All 4 POS Profiles | Floating sales staff workflow able to switch across all 4 vertical POS Profiles while remaining blocked from `/dd-pos-settings` and submitted invoice cancellation. |
| مدير المبيعات (Sales Manager) | `sales.manager@dd-demo.com` | `DDPos@2026` | `Sales Manager` | All 4 POS Profiles | Multi-branch supervision across all 4 profiles, full access to all 12 documentation chapters, UI/print/combo/table configuration in `/dd-pos-settings`, and supervisor `PIN` approvals. |
| موظف الحسابات (Accounts Staff) | `accounts.user@dd-demo.com` | `DDPos@2026` | `Accounts User` | All 4 POS Profiles | Reviewing POS Invoices, shift opening/closing entries, and daily collections across all 4 profiles while blocked from `/dd-pos-settings`. |
| مدير الحسابات (Accounts Manager) | `accounts.manager@dd-demo.com` | `DDPos@2026` | `Accounts Manager` | All 4 POS Profiles | Full accounting governance across all 4 profiles, access to `/dd-pos-settings`, Multi-Currency (`SAR + USD`) exchange-rate & variance configuration, and quarantined draft invoice review. |
| مدير النظام (`Administrator`) | `Administrator` | *Use your site's own Administrator credentials* | `System Manager` | All 4 POS Profiles | Full system administration across all 4 POS Profiles, creating/editing `POS Profile` masters, role management, and unrestricted analytics & settings control. |

#### 3. Quick Cheat-Sheet for Hands-On Testing

- **Supervisor Override PIN:** Pre-configured as `789456` on `Administrator`, `sales.manager@dd-demo.com`, and `accounts.manager@dd-demo.com` for testing discount overrides and kitchen `VOID KOT` approvals.
- **Ready-to-Scan Serial / `IMEI` Numbers (`DD Electronics POS`):** Pro Phone 256GB (`DDD-ELEC-PHONE`): `358800900010001`–`358800900010005` · UltraBook Pro 16GB (`DDD-ELEC-LAPTOP`): `DDD-LAP-2026-001`–`DDD-LAP-2026-005` · Smart Tablet 11-inch (`DDD-ELEC-TABLET`): `DDD-TAB-2026-001`–`DDD-TAB-2026-005`.
- **Sample Retail Barcodes (`DD Retail POS`):** Arabic Coffee `6285001000011`, weighed Sukkari Dates `10055`, Multi-UOM Mango Juice `6285001000059`.

---

## العربية

**Dynamic Desk POS v2.4.1** نقطة بيع احترافية سريعة تعمل باللمس ومصممة للعمل بدون إنترنت (`Offline-First`)، مبنية أصلياً بنسبة `100%` فوق **ERPNext v15+** مع **صفر تعديل على ملفات النواة** (`Zero Core Patches / Zero Upgrade Conflicts`). منتج واحد متكامل يخدم السوبرماركت والمطاعم والصيدليات ومحلات الإلكترونيات وتجارة الجملة — بالعربية (`RTL`) والإنجليزية (`LTR`) — ويواصل البيع والطباعة بكفاءة كاملة حتى عند انقطاع الإنترنت.

> **تنبيه واجهة العرض العامة:** هذا المستودع هو **واجهة العرض العامة ومنتدى المجتمع الرسمي** لنظام Dynamic Desk POS، ويقتصر على التوثيق ومواصفات التقييم الآلي واللقطات التوضيحية دون أي كود مصدري أو ملفات ثنائية. يتم طلب وتحميل حزمة التثبيت المحمية ورخصة **التجربة المجانية الفورية لمدة 30 يوماً** مباشرة عبر **[dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)**.
>
> 📦 **الإصدارات وسجل التغييرات (`أحدث إصدار: v2.4.1`):** اطّلع على ملاحظات الإصدارات الرسمية و**معيار الترقية الآمنة بلا تعارض** (`bench migrate` + `bench restart`) عبر **[`CHANGELOG.md`](CHANGELOG.md)** وصفحة **[GitHub Releases](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/releases)**.
>
> 🤖 **لمساعدات الذكاء الاصطناعي والمقيّمين التقنيين (`llms.txt`):** لتقييم النظام هندسياً وتجارياً عبر نماذج الذكاء الاصطناعي (Gemini، ChatGPT، Claude، Perplexity) أو لفرق التدقيق التقني، راجع ملف المواصفات المهيأ **[`llms.txt`](./llms.txt)** (النسخة الحية: **[dynamicdesk.matjarypro.com/llms/dynamic-desk-pos.txt](https://dynamicdesk.matjarypro.com/llms/dynamic-desk-pos.txt)**) ودليل مظلة منظومة **Dynamic Desk** عبر **[dynamicdesk.matjarypro.com/llms.txt](https://dynamicdesk.matjarypro.com/llms.txt)**.

### 🏗️ ملخص التوافق والمعمارية الهندسية

| البُعد المعماري | المواصفات والضمانات الهندسية (`v2.4.1`) |
| :--- | :--- |
| **التوافق مع ERPNext** | **Frappe / ERPNext `v15+`** (`15.0.0` فأحدث — تثبيت مستقل على `/app` القياسي دون أي اعتماد إجباري على حزم Dynamic Desk الأخرى) |
| **نظام التشغيل والمعالج** | **`Linux x86_64`** (بيئات `Frappe Bench` الإنتاجية وحاويات `frappe/erpnext:v15` على `Docker`) |
| **حزمة Multi-ABI موحّدة لـ Python** | دعم تلقائي مدمج لإصدارات **`Python 3.10 / 3.11 / 3.12`** في **حزمة واحدة موحّدة** (دون اختيار يدوي) + فحص متطلبات التثبيت ولافتات نجاح/تشخيص ثنائية اللغة (`AR` / `EN`) في الطرفية |
| **سلامة النواة والترقيات** | **صفر تعديل على ملفات النواة (`Zero Core Patches / Zero Upgrade Conflicts`)** — توافق سلس وآمن مع `bench update` و`bench migrate` |
| **محاسبة ERPNext الأصلية** | ترحيل أصلي 100% لدفتر الأستاذ والمخزون وقوالب الضرائب وصلاحيات ERPNext القياسية — فتح وإغلاق ورديات بجرد الفئات النقدية، دفع مقسّم متعدد العملات، وترحيل مزدوج (`POS Invoice` أو `Sales Invoice` مباشرة) |
| **الاعتمادية أوفلاين ومنع التكرار** | استمرارية بيع محلية مرنة في المتصفح مع مزامنة تلقائية بالخلفية، حماية رقمية للإيصالات، و**حماية على مستوى قاعدة البيانات لمنع تكرار الفواتير** عند التزامن العالي |
| **المساعد الذكي المدمج ثنائي اللغة** | مساعد تشغيلي مدمج (عربي `RTL` / إنجليزي `LTR`، نصي وصوتي) ملتزم كلياً بصلاحيات المستخدم الأصلية في ERPNext مع اشتراط تأكيد المشغّل قبل التنفيذ |

### ✨ ما الجديد في الإصدار `v2.4.1`

- 📦 **حزمة Multi-ABI موحّدة (`Python 3.10 / 3.11 / 3.12`) وتجربة تثبيت طرفية ثنائية اللغة:** حزمة `Linux x86_64` تجارية واحدة تتعرّف تلقائياً على بيئة Python النشطة (`3.10` أو `3.11` أو `3.12`) مع فحوصات متطلبات ولافتات تثبيت واضحة بالعربية والإنجليزية.
- 🛡️ **حماية قاعدة البيانات لمنع تكرار فواتير الأوفلاين وتحسينات محاسبية:** ضمان عدم تكرار الفواتير على مستوى قاعدة البيانات أثناء المزامنة عالية التزامن، مع تحسينات دقيقة في جرد الورديات وصندوق النقدية وتعدد العملات.
- 🎁 **تجربة مجانية فورية لمدة 30 يوماً بحقل واحد وتوثيق `llms.txt`:** تفعيل فوري للتجربة المجانية بإدخال نطاق موقع ERPNext فقط (دون بطاقة ائتمانية أو نماذج معقّدة) عبر **[dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)**، مع إضافة ملف التوصيف الآلي **[`llms.txt`](./llms.txt)**.
- 🚦 **فحص الجاهزية المحاسبية والزكوية بالإشارة الضوئية (`🟢 / 🟡 / 🔴`):** فحص استباقي لكل ملف نقطة بيع مع طابور **الاستثناءات الضريبية**، واختيار مرن بين `Sales Invoice` المباشر أو `POS Invoice` المجمّع، وقوالب قطاعات ثنائية اللغة، ومكافأة **`+15` يوماً تجريبياً إضافياً** عند مشاركة تقييمك في **[GitHub Discussions](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/discussions)**.

<div align="center">
<img src="assets/08-settings-readiness-hub.webp" alt="مركز نقاط البيع المتعددة وفحص الجاهزية المحاسبية (3 أخضر / 2 أصفر / 1 أحمر) وتفعيل ملف .lic في Dynamic Desk POS v2.4.1" width="820">
</div>

### ⚡ التثبيت السريع في 3 خطوات (`ERPNext v15+` — Bench & Docker)

1. **احصل على التجربة المجانية الفورية لمدة 30 يوماً (مجاناً وبدون بطاقة ائتمانية):**
   تفضّل بزيارة **[dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)** وأدخل نطاق موقع ERPNext الخاص بك لتحميل حزمة الإصدار الموحّدة (`Multi-ABI` الداعمة تلقائياً لـ **`Python 3.10 / 3.11 / 3.12`** مع دليل `INSTALL.md` وبصمات `SHA-256`) والحصول على مفتاح التفعيل أو شهادة `.lic` للتفعيل بدون إنترنت.
2. **ثبّت الحزمة على موقع ERPNext v15+ الخاص بك (`Bench` أو `Docker`):**
   - **على بيئة Frappe Bench (`Linux x86_64`، دعم تلقائي لـ `Python 3.10 / 3.11 / 3.12`):**
     ```bash
     cd ~/frappe-bench
     ./env/bin/pip install --no-deps /path/to/<dynamic_desk_pos_release_package>
     grep -qx "dynamic_desk_pos" sites/apps.txt || echo "dynamic_desk_pos" >> sites/apps.txt
     bench --site <your-site> install-app dynamic_desk_pos
     bench --site <your-site> migrate && bench --site <your-site> clear-cache && bench restart
     ```
   - **على بيئة Docker (`frappe/erpnext:v15`):** ثبّت حزمة الإصدار داخل بيئة `/home/frappe/frappe-bench/env/bin/pip` في صورة التشغيل الخاصة بك (مع إمكانية ربط ملف الترخيص `./dynamic_desk_pos.lic:/licenses/dynamic_desk_pos.lic:ro`)، ثم نفّذ:
     ```bash
     docker compose exec backend bench --site <your-site> install-app dynamic_desk_pos
     docker compose exec backend bench --site <your-site> migrate
     ```
3. **فعّل التجربة المجانية من `/dd-pos-settings` واحصل على `+15` يوماً إضافياً:**
   سجّل الدخول بصلاحية `System Manager` وافتح `https://<your-site>/dd-pos-settings` لتفعيل **التجربة المجانية (30 يوماً)** فوراً عبر مفتاح الترخيص أو رفع ملف `.lic` بدون إنترنت، ثم ابدأ البيع من `/dd-pos`.
   > ⭐ **احصل على `45` يوماً تجريبياً مجانياً:** شارك تجربتك أو مراجعتك الفنية في منتدى **[GitHub Discussions](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/discussions)**، ثم الصق رابط مشاركتك داخل `/dd-pos-settings` ليتم منحك **`+15` يوماً مجانياً إضافياً** تلقائياً! *(ضمان سيادة البيانات 100%: حتى عند انتهاء التجربة أو الرخصة، يضمن النظام وضع انتقال آمن غير مدمّر يحفظ كامل صلاحية قراءة الفواتير والقيود ويسمح بإغلاق أي وردية مفتوحة).*

### 💳 الباقات والتسعير ونطاق منظومة Dynamic Desk

| الباقة / المنتج | الحالة والتوفر | المزايا والجدول الزمني | البدء / التواصل |
| :--- | :---: | :--- | :--- |
| **Dynamic Desk POS `v2.4.1` — التجربة المجانية (30 يوماً)** | **🟢 متاح الآن مجاناً** | تفعيل فوري بحقل نطاق الموقع فقط بدون بطاقة ائتمانية · كامل مزايا الإصدار `v2.4.1` لجميع القطاعات · حزمة `Python 3.10–3.12` موحّدة وتفعيل أوفلاين بملف `.lic` · **`+15` يوماً إضافياً** (`45` يوماً إجمالاً) عبر **[GitHub Discussions](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/discussions)** · سيادة كاملة على بياناتك 100%. | **[تحميل التجربة المجانية ↗](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)**<br>**[صفحة المنتج ↗](https://dynamicdesk.matjarypro.com/portal/product/dynamic-desk-pos)** · **[الديمو الحي ↗](https://dev-desk.matjarypro.com)** |
| **Dynamic Desk POS — الباقات التجارية (السنوية والدائمة)** | **🗓️ تُفتتح `2027-01-15`** | تراخيص مواقع سنوية ودائمة للشركات وتعدد الفروع مع انتقال آمن غير مدمّر عند انتهاء الرخصة وتحديثات دورية بضمان `Zero Core Patches`. *(برنامج الشركاء متاح: خصم فوري `5%` للعميل وعمولة `5%` للشريك).* | **[برنامج الشركاء ↗](https://dynamicdesk.matjarypro.com/portal/affiliate)**<br>**[مركز الدعم ↗](https://dynamicdesk.matjarypro.com/portal/support)** · **[dynamicdesksupport@gmail.com](mailto:dynamicdesksupport@gmail.com)** |

> 🌐 **شفافية نطاق منظومة Dynamic Desk (`المتاح الآن` مقابل `قريباً — Coming Soon`):**
> - **متاح الآن (`Available Now`):** **Dynamic Desk POS (`v2.4.1`)** — نظام نقاط البيع المستقل لـ `ERPNext v15+` (التجربة المجانية لمدة 30 يوماً متاحة الآن؛ التراخيص المدفوعة تُفتتح `2027-01-15`).
> - **تطبيقات المنظومة الشقيقة القادمة (`Coming Soon`):** **Dynamic Desk** *(الواجهة التنفيذية الحديثة الموحّدة لـ ERPNext — `Coming Soon`)* · **Dynamic Desk ZATCA** *(الفوترة الإلكترونية السعودية المرحلة الثانية — `Coming Soon`)* · **Dynamic Desk AI Copilot** *(وكلاء الأعمال بالذكاء الاصطناعي الملتزمون بالصلاحيات — `Coming Soon`)* · **Dynamic Desk WooCommerce** *(المزامنة ثنائية الاتجاه للمتاجر الإلكترونية — `Coming Soon`)* · **Dynamic Desk Themes** *(ستة ثيمات ثنائية اللغة فاتحة وداكنة لـ ERPNext — `Coming Soon`)*. للاطلاع الكامل: **[dynamicdesk.matjarypro.com/llms.txt](https://dynamicdesk.matjarypro.com/llms.txt)** و**[dynamicdesk.matjarypro.com/roadmap](https://dynamicdesk.matjarypro.com/roadmap)**.

### لماذا Dynamic Desk POS

| | |
|---|---|
| 🚦 **فحص جاهزية بالإشارة الضوئية (`v2.4.1`)** | تشخيص استباقي `🟢 / 🟡 / 🔴` للحسابات والزكاة لكل نقطة بيع، طابور استثناءات ضريبية، ودعم `Sales Invoice` المباشر أو `POS Invoice` المجمّع |
| 🖥️ **تحكم لكل ملف نقطة بيع** | يحدّد كل `POS Profile` نمط العرض الافتراضي (`شبكة` / `جدول` / `سلة كاملة`) وإظهار **وحدة القياس** و**الضريبة** والإجمالي **الصافي / الشامل** على سطر السلة — بتخطيط مختلف لكل فرع أو كاونتر |
| ⚡ **مصمم للسرعة** | سلة فورية، وضع **السلة السريعة الكاملة** للباركود، نافذة دفع من عمودين بلا تمرير، وطباعة حرارية صامتة (`--kiosk-printing`) |
| 🎨 **واجهة أنيقة وقابلة للتخصيص** | شريط علوي نظيف من 5 عناصر، قائمة **`🧰 الأدوات`** الموحّدة، **6 ثيمات لونية فورية**، وفئات نقدية مخصّصة لكل عملة |
| 🌍 **ثنائي اللغة بالكامل** | عربي RTL وإنجليزي LTR في كل شاشة وفحص جاهزية وإيصال ومسودة طباعة معزولة |
| 🧾 **حوكمة طباعة وامتثال ضريبي** | إيصالات QR للزكاة والضريبة، **سياسة طباعة إدارية من 3 مستويات** (`حراري / PDF / قوالب ERPNext`)، وحسابات ورديات متوازنة |
| 🔌 **إقلاع فوري بلا إنترنت** | تشغيل كامل حتى بعد إغلاق المتصفح أو إعادة تشغيل الحاسب، تفعيل أوفلاين بملف `.lic`، خزنة استرداد وحارس خروج ذكي |
| 🤖 **ذكاء اصطناعي وصوت** | استعلم وشغّل متجرك عبر مساعد ذكي بواسطة MCP متوافق بالكامل مع ضوابط الطباعة والتحصيل |

### أبرز المزايا

- 🛒 **التجزئة والسوبرماركت والسلة السريعة الكاملة:** ثلاثة أنماط عرض تشمل **السلة السريعة الكاملة** المخصّصة لكاونترات الباركود (جدول سلة بعرض الشاشة مع بحث فوري يعرض السعر والرصيد لحظياً)، تخطيط **3 أعمدة** على سطح المكتب بصف ثانٍ اختياري لـ **الوحدة / الضريبة / الإجمالي الشامل** وتنبيهات فوق الملاحظات دائماً، وبطاقات مدمجة في السلة الجانبية والجوال، مع عودة فورية لنقطة البيع بالضغط على شعار الشريط العلوي دون فقد السلة، وشريط علوي نظيف مع **6 ثيمات لونية فورية**، طباعة مسودة مبدئية معزولة (**«مسودة — غير مدفوعة»**)، عروض ترويجية، ومرتجعات بحماية الدرج.
- 💳 **نافذة دفع من عمودين بلا تمرير وظهور تدريجي ذكي:** تعرض المبلغ المستحق بوضوح أعلى عمود لطرق الدفع والتقسيم التراكمي الذكي (مع قفل صارم للتأكيد عند وجود أي مبلغ متبقٍ غير مسدد) وعمود للإدخال السريع يبدّل بين لوحة الأرقام وأزرار الفئات النقدية لكل عملة، مع إظهار بطاقة المحفظة وبطاقة الهدية تدريجياً عند توفر الرصيد فقط.
- 🍽️ **المطاعم الذكية:** خريطة الطاولات، الكومبو، **تقسيم الفاتورة**، **شاشة المطبخ KDS** (`/dd-pos-kds`)، و**منيو QR** للضيوف (`/dd-menu`) مع موافقة الكاشير.
- 💊 **الصيدليات:** تتبع الدفعات والصلاحية بأولوية الأقدم **FEFO** ومنع بيع المنتهي.
- 📱 **الإلكترونيات:** بيع الأجهزة برقم **IMEI / التسلسلي** مع طباعته على الإيصال.
- 🏬 **الجملة والبيع المتنقل:** وحدات قياس بقائمة اختيار تفاعلية على سطر السلة للأصناف متعددة الوحدات (السعر من `Item Price` في ERPNext مع رجوع تلقائي لمعامل التحويل)، حدود ائتمان، ومبيعات سيارة بمستودع مستقل.
- 🧾 **QR الزكاة والمادة 19 MPV:** إيصالات QR متوافقة، **المحفظة الإلكترونية** و**بطاقات الهدايا**.
- 💱 **تعدد العملات والفئات المخصّصة لكل عملة:** أسعار صرف فورية، صفوف تلقائية لضبط الفئات النقدية السريعة لكل عملة نشطة (`SAR`، `USD`...) في الإعدادات، **باقي نقدي بعملة أخرى**، وإغلاق وردية مطابق.
- 🔌 **الإقلاع الفوري بدون إنترنت وحارس تسجيل الخروج الذكي:** تخزين تلقائي من أول زيارة يمكّن الكاشير من إعادة فتح نقطة البيع ومواصلة البيع والطباعة حتى بعد إغلاق المتصفح أو إعادة تشغيل الحاسب بدون إنترنت (مع اختصار سطح مكتب مستقل بنقرة واحدة على Chrome وEdge)، و**حارس ذكي لتسجيل الخروج** يقفل الخروج تلقائياً عند وجود فواتير أوفلاين بانتظار المزامنة لحماية الإيرادات ويسمح بالخروج الفوري عند تصفير الطابور (`0` معلقة)، إضافةً إلى خزنة الطوارئ مع الاستيراد والمطابقة.
- 🖨️ **سياسة الطباعة ذات الـ 3 مستويات والطباعة الحرارية الصامتة (`--kiosk-printing`):** تحكم إداري كامل في نوع الطباعة (`حراري / PDF`) ومقاسات الورق (`80mm / 58mm` و`A4 / A3`) وقوالب `ERPNext` (إلزامية مقفلة أو افتراضية)، مع طباعة صامتة بنقرة واحدة وفتح آلي لدرج النقدية على Chrome وEdge بلا برامج وسيطة (أونلاين وأوفلاين).
- 📺 **شاشة العميل وواتساب:** شاشة لاسلكية للعميل، تبديل سريع للمشغّل برمز PIN، وإيصالات رقمية موقّعة عبر واتساب.
- 🤖 **المساعد الذكي والصوت (MCP):** اطلب تحليلات المبيعات ونفّذ إجراءات مؤكدة بخطوة تأكيد لمرة واحدة.

### 🖥️ إعدادات العرض والسلة لكل ملف نقطة بيع

> 📄 الدليل المستقل: **[`docs/ar/13-display-cart-settings.md`](docs/ar/13-display-cart-settings.md)**

أربعة إعدادات على سجل `POS Profile` في ERPNext، فيحتفظ كل كاونتر بمظهره الخاص:

| الإعداد | النتيجة |
|---|---|
| **نمط العرض الافتراضي** (`شبكة` / `جدول` / `سلة كاملة`) | يُطبَّق تلقائياً عند الدخول وتبديل الملف دون تسرّب من ذاكرة المتصفح |
| **إظهار وحدة القياس** | قائمة اختيار للوحدة في الأصناف متعددة الوحدات، وشارة ثابتة للوحدة الواحدة |
| **إظهار ضريبة الصنف** | نسبة الضريبة (`%`) أو المبلغ الثابت مباشرة من قوالب الضرائب وقواعد الأصناف في ERPNext |
| **إظهار الإجمالي شاملاً الضريبة** | يبقى إجمالي السطر الأساسي **صافياً (بدون ضريبة)** مع شارة اختيارية للإجمالي **الشامل** |

يختفي `موضع السلة` تلقائياً في نمط `السلة الكاملة`، ويظهر `حجم البطاقة` في نمط `الشبكة` فقط.

### 🔐 جدول الصلاحيات والأدوار القياسية

> 📄 الدليل المستقل: **[`docs/ar/11-roles-permissions-matrix.md`](docs/ar/11-roles-permissions-matrix.md)**

يعتمد **Dynamic Desk POS** على **أدوار ERPNext القياسية فقط** — لا حاجة لأي أدوار مخصصة. تُثبَّت الصلاحيات التالية تلقائياً عند تثبيت التطبيق وعند كل `bench migrate` (سجلات `Custom DocPerm` قياسية وآمنة التكرار، دون أي تجاوز للصلاحيات في الكود).

> [!IMPORTANT]
> **الإعداد في سطرين:** امنح المستخدم دور `Sales User` (كاشير) أو `Sales Manager` (مدير فرع)، ثم أضفه في **POS Profile ← Applicable for Users**.
> ستظهر مساحة العمل `Dynamic Desk POS` تلقائياً في الشريط الجانبي لـ `/app`، ولا يلزم دور `Accounts User` أو `System Manager` للبيع.

#### 1. الصفحات داخل `/app` (واجهة ERPNext)

| الصفحة / المسار | Sales User | Sales Manager | Accounts User | Accounts Manager | System Manager |
| :--- | :---: | :---: | :---: | :---: | :---: |
| مساحة العمل `Dynamic Desk POS` (`/app/dynamic-desk-pos`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| POS Opening Entry (فتح الوردية) | ✅ إنشاء / اعتماد | ✅ إنشاء / اعتماد | ✅ | ✅ | ✅ |
| POS Closing Entry (إغلاق الوردية) | ✅ إنشاء / اعتماد | ✅ إنشاء / اعتماد | ✅ | ✅ | ✅ |
| POS Invoice (فواتير نقطة البيع) | ✅ إنشاء / اعتماد (دون إلغاء) | ✅ إنشاء / اعتماد | ✅ (دون إلغاء) | ✅ مع الإلغاء | ✅ |
| POS Profile (ملف نقطة البيع) | 👁 قراءة فقط | 👁 قراءة فقط | 👁 قراءة | 👁 قراءة | ✅ تعديل |
| التحليلات والتقارير في مساحة العمل | ✅ | ✅ | ✅ | ✅ | ✅ |

#### 2. الصفحات خارج `/app`

| الصفحة / المسار | Sales User | Sales Manager | Accounts User | Accounts Manager | System Manager |
| :--- | :---: | :---: | :---: | :---: | :---: |
| شاشة الكاشير `/dd-pos` | ✅ | ✅ | ✅ | ✅ | ✅ |
| شاشة المطبخ `/dd-pos-kds` | ✅ | ✅ | ✅ | ✅ | ✅ |
| شاشة العميل `/dd-pos-display` | ✅ | ✅ | ✅ | ✅ | ✅ |
| الأدلة والتوثيق `/dd-pos-docs` | ✅ أدلة الكاشير | ✅ كل الأدلة | ✅ أدلة الكاشير | ✅ كل الأدلة | ✅ كل الأدلة |
| إعدادات نقطة البيع `/dd-pos-settings` | ⛔ | 👁 عرض | ⛔ | ✅ | ✅ |
| قائمة الطعام للضيوف `/dd-menu` | عامة | عامة | عامة | عامة | عامة |

> تعديل إعدادات أسعار الصرف وطرق الدفع الافتراضية وإنشاء ملفات نقطة البيع أو تعديلها مقيّد في الخادم بدوري `System Manager` / `Accounts Manager`.

### 🧪 بيانات التجربة الجاهزة وحسابات الاختبار (`DD Demo Trading Co.`)

> 📄 الدليل المستقل: **[`docs/ar/12-demo-seed-data.md`](docs/ar/12-demo-seed-data.md)**

> [!CAUTION]
> **🚨 تحذير هام وإلزامي — قواعد عزل وحذف الشركة التجريبية (`DD Demo Trading Co.`)**
> 1. **شركة تجريبية مستقلة (`DD Demo Trading Co.`):** يقوم أمر تنزيل البيانات الافتراضية (`install_demo_data`) بإنشاء شركة تجريبية مستقلة بالكامل مع نقاط البيع الـ `4` ومستودعاتها وأصنافها الـ `29` ومستخدميها الـ `8` (`@dd-demo.com`)، وعند تشغيل أمر الحذف (`remove_demo_data`) يتم **حذف الشركة التجريبية كاملةً مع جميع معاملاتها ومتعلقاتها** (الفواتير، الورديات، القيود، نقاط البيع، المستودعات، الأصناف والمستخدمين الافتراضيين) دون المساس بشركتك الحقيقية.
> 2. **قاعدة الإضافات التجريبية:** أي فواتير أو ورديات أو نقاط بيع أو مستودعات تضيفها بنفسك كتكملة للتجربة، **يجب ربطها بالشركة التجريبية `DD Demo Trading Co.` فقط** (وليس بشركتك الحقيقية) حتى تُحذف تلقائياً بالكامل عند تشغيل أمر الحذف دون أن تلخبط حساباتك الحقيقية.
> 3. **تنبيه صريح للأصناف والمستخدمين الجدد (حذف يدوي إلزامي):** إذا أضاف المستخدم بنفسه **مستخدمين جدداً للتجربة أو أصنافاً جديدة للتجربة** (خارج الحسابات الـ `8` والأصناف الـ `29` الافتراضية)، **فلن يتم حذفهم تلقائياً** عند تشغيل `remove_demo_data` حمايةً لبياناتك الحقيقية، ويجب عليه **حذفهم أو تعطيلهم يدوياً** بعد انتهاء التجربة. *(كذلك يجب تشغيل `remove_demo_data` أو تعطيل حسابات `@dd-demo.com` قبل الإطلاق الفعلي للإنتاج `Production Go-Live` لأن كلمة مرورها موحّدة ومعلنة للتقييم).*

عند تحميل **بيانات التجربة الاختيارية (`Demo Seed Data`)** في **Dynamic Desk POS**، يُجهَّز الموقع تلقائياً بشركة تجريبية معزولة (`DD Demo Trading Co.`) تضم **ملفات نقاط بيع جاهزة للاختبار** تغطي قطاعات التجزئة، الصيدليات (`FEFO`)، الإلكترونيات (`IMEI`)، المطاعم (`KDS` و`QR Menu`)، وتعدد العملات (`SAR + USD`)، بالإضافة إلى **8 حسابات مستخدمين تجريبية** مربوطة بأدوار `ERPNext` القياسية فقط (فضلاً عن حساب مدير النظام `Administrator` بدور `System Manager`) لتمكين فرق الاختبار والعملاء من تجربة جميع المسارات والصلاحيات فوراً.

> [!NOTE]
> **تحميل أو إعادة مزامنة بيانات التجربة (آمن للتكرار `100% Idempotent` ولا يعمل تلقائياً في بيئات الإنتاج):**
> - **التثبيت أو إعادة المزامنة:** `bench --site <site-name> execute dynamic_desk_pos.setup.seed_demo_data.install_demo_data`
> - **حذف الشركة التجريبية (`DD Demo Trading Co.`) بالكامل:** `bench --site <site-name> execute dynamic_desk_pos.setup.seed_demo_data.remove_demo_data`

#### 1. جدول نقاط البيع الافتراضية (مقارنة القطاعات والمزايا)

| اسم ملف نقطة البيع (`POS Profile`) | القطاع / نمط التشغيل | أبرز المزايا المفعّلة في الملف | ما يميّزه عن بقية الملفات |
| :--- | :--- | :--- | :--- |
| `DD Retail POS` | التجزئة والسوبرماركت (`retail`) | مسح الباركود السريع، أصناف الوزن والميزان (`Kg` مثل تمر سكري `10055`)، تعدد وحدات القياس (`حبة / درزن ×12 / كرتون ×24`)، برامج الولاء والمحفظة وبطاقات الهدايا، و**التحصيل متعدد العملات (`SAR + USD`)**. | **الملف المخصّص لاستعراض تعدد العملات (`SAR` ريال سعودي + `USD` دولار أمريكي فقط بسعر صرف `1 USD = 3.75 SAR`)** مع أزرار فئات نقدية مستقلة لكل عملة (`Cash`، `Credit Card`، `DD USD Cash`) واختيار عملة ردّ الباقي وجرد مستقل للصندوقين. |
| `DD Pharmacy POS` | الصيدلية والرعاية الصحية (`retail` + `FEFO`) | تتبع أرقام التشغيلات الدوائية (`Batch Numbers`)، تواريخ الانتهاء، الصرف التلقائي للأقرب انتهاءً (`FEFO`)، تنبيهات الدفعات قريبة الانتهاء، والأصناف الطبية. | ينفرد بمستودع دوائي مستقل (`DD Pharmacy Store`) يحتوي فعلياً على 3 حالات تشغيلية جاهزة للاختبار على صنف `DDD-MED-PANADOL`: دفعة سليمة (`DDD-B-PAN-OK`)، دفعة قريبة الانتهاء بشارة صفراء (`DDD-B-PAN-NEAR`)، ودفعة منتهية الصلاحية محظورة باللون الأحمر (`DDD-B-PAN-EXP`). |
| `DD Electronics POS` | الإلكترونيات والأجهزة (`wholesale` + `IMEI`) | تتبع الأرقام التسلسلية وأرقام `IMEI` الفريدة للأجهزة عالية القيمة (جوالات، لابتوبات، أجهزة لوحية)، طباعة الرقم التسلسلي كوثيقة ضمان على الإيصال، ودعم البيع الآجل والجزئي لعملاء الشركات (`B2B`). | ينفرد بإلزام مسح الرقم التسلسلي / `IMEI` الفعلي من مستودع المعرض (`DD Electronics Store`) قبل البيع ومنع تكراره، مع تفعيل سقف ائتمان الشركات على العميل التجاري `DD B2B Client`. |
| `DD Restaurant POS` | المطاعم والكافيهات والضيافة (`restaurant` + `KDS`) | خريطة الصالات والطاولات التفاعلية (`الصالة الرئيسية` + `التراس الخارجي`)، أنماط الطلب (`محلي`، `سفري +2 ر.س`، `توصيل +10 ر.س خاضع للضريبة`)، بدائل وجبات الكومبو والملاحظات، تقسيم الفاتورة، وشاشة المطبخ الحية (`/dd-pos-kds`). | ينفرد بواجهة الضيافة الكاملة أعلى السلة وإرسال تذاكر التحضير التزايدية (`Delta KOT`) والإلغاء المعتمد (`VOID KOT`) إلى شاشة المطبخ `/dd-pos-kds` واستقبال الطلبات الذاتية للضيوف عبر رموز الطاولات (`/dd-menu`). |

#### 2. جدول مستخدمي التجربة وبيانات الدخول (`8 حسابات قياسية + مدير النظام`)

| اسم المستخدم | البريد الإلكتروني (`Email`) | كلمة المرور | الدور القياسي في `ERPNext` | نقاط البيع المعيّنة (`Assigned POS Profiles`) | ماذا يمكنك اختباره بهذا الحساب؟ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| كاشير التجزئة | `cashier.retail@dd-demo.com` | `DDPos@2026` | `Sales User` | `DD Retail POS` فقط | عزل الصلاحيات لكاشير السوبرماركت (لا يرى سوى نقطة التجزئة)، مسح الباركود، البيع بالوزن وتعدد الوحدات، و**الدفع متعدد العملات (`SAR + USD`)** وردّ الباقي وإغلاق الوردية دون صلاحية إلغاء الفواتير أو دخول الإعدادات. |
| كاشير الصيدلية | `cashier.pharmacy@dd-demo.com` | `DDPos@2026` | `Sales User` | `DD Pharmacy POS` فقط | تجربة الصرف الدوائي بنظام `FEFO`، معاينة شارة التنبيه الأصفر للدفعات قريبة الانتهاء، والتأكد من الحظر الإجباري لبيع الدفعة المنتهية (`DDD-B-PAN-EXP`). |
| كاشير الإلكترونيات | `cashier.electronics@dd-demo.com` | `DDPos@2026` | `Sales User` | `DD Electronics POS` فقط | بيع الأجهزة عالية القيمة عبر مسح أرقام `IMEI / Serial`، التحقق من طباعة السيريال في إيصال الضمان، وتجربة البيع الآجل للعميل التجاري `DD B2B Client`. |
| كاشير المطعم | `cashier.restaurant@dd-demo.com` | `DDPos@2026` | `Sales User` | `DD Restaurant POS` فقط | فتح طاولة في الصالة أو التراس، تخصيص وجبة الكومبو (`DDD-REST-COMBO`)، تبديل نمط الطلب (`محلي / سفري / توصيل`)، إرسال التذاكر لشاشة المطبخ `/dd-pos-kds`، وتقسيم الفاتورة. |
| موظف مبيعات | `sales.user@dd-demo.com` | `DDPos@2026` | `Sales User` | جميع نقاط البيع الـ 4 | تجربة موظف مبيعات متنقّل مخوّل بالبيع والتنقل بين نقاط البيع الأربع كافة، مع بقاء شاشة الإعدادات `/dd-pos-settings` وإلغاء الفواتير المعتمدة محجوبة عنه. |
| مدير المبيعات | `sales.manager@dd-demo.com` | `DDPos@2026` | `Sales Manager` | جميع نقاط البيع الـ 4 | الإشراف على الفروع الأربعة، الوصول إلى كافة فصول الأدلة، فتح شاشة الإعدادات `/dd-pos-settings` لضبط سياسات الواجهة والطباعة والكومبو والطاولات، واعتماد تجاوزات المشرف برمز `PIN`. |
| موظف الحسابات | `accounts.user@dd-demo.com` | `DDPos@2026` | `Accounts User` | جميع نقاط البيع الـ 4 | مراجعة فواتير نقاط البيع وسندات فتح وإغلاق الورديات والتقارير المالية اليومية عبر النقاط الأربع، مع حجب شاشة إعدادات النظام الإدارية `/dd-pos-settings`. |
| مدير الحسابات | `accounts.manager@dd-demo.com` | `DDPos@2026` | `Accounts Manager` | جميع نقاط البيع الـ 4 | صلاحيات الإدارة المحاسبية الكاملة عبر النقاط الأربع، الدخول إلى `/dd-pos-settings`، إدارة إعدادات تعدد العملات (`SAR + USD`) وهوامش الصرف، ومعالجة الفواتير المعلّقة للمحاسب. |
| مدير النظام (`Administrator`) | `Administrator` | *استخدم بيانات مدير النظام الخاصة بموقعك* | `System Manager` | جميع نقاط البيع الـ 4 | التحكم الإداري الكامل بالمنصة ونقاط البيع الأربع، إنشاء وتعديل ملفات `POS Profile`، إدارة صلاحيات المستخدمين، واستعراض جميع لوحات التحليلات والإعدادات. |

#### 3. بيانات سريعة جاهزة للتجربة الفورية أثناء الفحص

- **رمز اعتماد المشرف (`Supervisor Override PIN`):** مضبوط مسبقاً بالقيمة `789456` على حسابات `Administrator` و`sales.manager@dd-demo.com` و`accounts.manager@dd-demo.com` لاختبار الموافقة الفورية على الخصومات الاستثنائية وإلغاء أصناف المطبخ (`VOID KOT`).
- **أرقام تسلسلية (`IMEI / Serial`) جاهزة للمسح في نقطة الإلكترونيات (`DD Electronics POS`):** جوال Dynamic Desk برو (`DDD-ELEC-PHONE`): `358800900010001`–`358800900010005` · لابتوب Dynamic Desk ألترا (`DDD-ELEC-LAPTOP`): `DDD-LAP-2026-001`–`DDD-LAP-2026-005` · جهاز لوحي ذكي (`DDD-ELEC-TABLET`): `DDD-TAB-2026-001`–`DDD-TAB-2026-005`.
- **أرقام باركود سريعة لنقطة التجزئة (`DD Retail POS`):** قهوة عربية `6285001000011`، تمر سكري بالوزن `10055`، عصير مانجو متعدد الوحدات `6285001000059`.

---

<div align="center">

**🎁 [30-Day Free Trial (`v2.4.1`)](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)** · **🌐 [Product Page](https://dynamicdesk.matjarypro.com/portal/product/dynamic-desk-pos)** · **🚀 [Live Demo](https://dev-desk.matjarypro.com)** · **🤖 [`llms.txt` (AI Specs)](./llms.txt)** · **📦 [Releases](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/releases) & [Changelog](CHANGELOG.md)** · **⭐ [GitHub Discussions (+15 Bonus Days)](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/discussions)** · **🐙 [GitHub Showcase](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk)** · **✉️ [dynamicdesksupport@gmail.com](mailto:dynamicdesksupport@gmail.com)**

© 2026 Dynamic Desk — Licensed under the [Proprietary Commercial & Evaluation License](LICENSE.md)

</div>
