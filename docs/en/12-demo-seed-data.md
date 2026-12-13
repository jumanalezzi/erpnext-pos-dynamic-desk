[🏠 Showcase Home](../../README.md) · [📚 Docs Index](../README.md) · [⬅ Standard Roles & Permissions Matrix](11-roles-permissions-matrix.md) · [🇸🇦 النسخة العربية](../ar/12-demo-seed-data.md) · [Next: Display & Cart Settings ➡](13-display-cart-settings.md)

---

# Demo Seed Data & Test Accounts Guide

> [!CAUTION]
> **🚨 CRITICAL WARNING — Demo Company Isolation & Cleanup Rules (`DD Demo Trading Co.`)**
> 1. **Isolated Demo Company (`DD Demo Trading Co.`):** Running `install_demo_data` provisions a completely isolated Demo Company (`DD Demo Trading Co.`) with its `4` POS Profiles, dedicated warehouses, `29` seeded demo items, and `8` `@dd-demo.com` demo users. Running `remove_demo_data` **completely purges the entire Demo Company and ALL transactions & records linked to it** (POS invoices, opening/closing shifts, GL/stock ledger entries, POS profiles, warehouses, seeded items, and seeded `@dd-demo.com` users) without touching your real company.
> 2. **Rule for Extra Test Transactions & Profiles:** Any additional test invoices, shifts, POS profiles, or warehouses you create during evaluation **must be linked strictly to the Demo Company `DD Demo Trading Co.`** (never to your real company) so they are automatically and cleanly purged when `remove_demo_data` runs without polluting your real accounting books.
> 3. **Explicit Warning for Manually Created Items & Users (Manual Deletion Required):** If you manually create **new test users or new test items** of your own (outside the `8` seeded `@dd-demo.com` accounts and `29` seeded demo items), they **will NOT be deleted automatically** by `remove_demo_data` in order to protect your real master data — you **must delete or disable them manually** after testing. *(Also always run `remove_demo_data` or disable all `@dd-demo.com` accounts before Production Go-Live, as demo credentials share a publicly documented password).*

When the optional **Demo Seed Data** package is loaded in **Dynamic Desk POS**, the site is provisioned with an isolated demo company (`DD Demo Trading Co.`), **4 ready-to-test POS Profiles** covering every supported business vertical with opening stock and `SAR` price lists, and **8 standard-role Demo Users** (in addition to the bench `Administrator` as `System Manager`) so QA teams and client evaluators can test every workflow and role boundary right away.

> [!NOTE]
> **Loading or Re-Syncing Demo Data (`100% Idempotent` & Strictly Opt-In):**
> Demo data never runs automatically on fresh production installs. To load or re-sync all demo profiles, items, stock, and demo users from `frappe-bench`, run:
> ```bash
> bench --site <site-name> execute dynamic_desk_pos.setup.seed_demo_data.install_demo_data
> ```
> To purge the entire Demo Company `DD Demo Trading Co.`, all of its transactions/shifts/invoices, and all 8 `@dd-demo.com` users cleanly back to zero without touching any real company on your site, run:
> ```bash
> bench --site <site-name> execute dynamic_desk_pos.setup.seed_demo_data.remove_demo_data
> ```

## 1. The 4 Default Demo POS Profiles (`Verticals & Feature Comparison`)

| POS Profile Name | Vertical / Mode | Key Enabled Features | What Differentiates It from the Other Profiles |
| :--- | :--- | :--- | :--- |
| `DD Retail POS` | Retail & Supermarket (`retail`) | Fast barcode scanning, weighed/scale items (`Kg`, e.g. Sukkari Dates `10055`), multi-UOM packaging (`Nos / Box x12 / Carton x24`), loyalty/eWallet/Gift Cards, and **Multi-Currency Checkout (`SAR + USD`)**. | **Explicit Multi-Currency showcase profile (`SAR` Saudi Riyal + `USD` US Dollar ONLY at `1 USD = 3.75 SAR`)** with dedicated `SAR` and `USD` quick-cash banknote presets (`Cash`, `Credit Card`, `DD USD Cash`), selectable change currency, and independent dual-currency shift drawer counts. |
| `DD Pharmacy POS` | Pharmacy & Healthcare (`retail` + `FEFO`) | Pharmaceutical `Batch Numbers`, expiry date tracking, automatic **First-Expired, First-Out (`FEFO`)** allocation, near-expiry warnings, and medical device items. | Backed by an isolated `DD Pharmacy Store` warehouse stocked with three live batch states on `DDD-MED-PANADOL`: a healthy lot (`DDD-B-PAN-OK`), a near-expiry yellow-alert lot (`DDD-B-PAN-NEAR`), and an expired red hard-blocked lot (`DDD-B-PAN-EXP`). |
| `DD Electronics POS` | Electronics & Appliances (`wholesale` + `IMEI`) | Mandatory `IMEI / Serial Number` tracking for high-ticket devices (smartphones, laptops, tablets), serial warranty printing on thermal and digital receipts, and corporate `B2B` credit/partial-payment support. | Enforces live per-unit serial scanning against `DD Electronics Store`, prevents duplicate serial sales, and unlocks corporate credit-limit checks with `DD B2B Client`. |
| `DD Restaurant POS` | Restaurant, Cafe & KDS (`restaurant` + `KDS`) | Interactive dining floor map (`Main Hall` + `Outdoor Terrace`), service presets (`Dine-In`, `Takeaway +2 SAR`, `Delivery +10 SAR taxable`), combo swap modifiers & kitchen notes, split-bill tools, and live Kitchen Display (`/dd-pos-kds`). | Activates the full hospitality bar above the cart, streams incremental `Delta KOT` and supervisor-approved `VOID KOT` tickets to `/dd-pos-kds`, and accepts self-service table orders from `/dd-menu`. |

## 2. Demo Users & Login Credentials (`8 Standard-Role Accounts + Administrator`)

Every demo account below uses **100% standard `ERPNext` roles** (zero custom roles) and automatically sees the **`Dynamic Desk POS`** workspace in the `/app` Desk sidebar:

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

## 3. Quick Cheat-Sheet for Hands-On Testing

- **Supervisor Override PIN:** Pre-configured as `789456` on `Administrator`, `sales.manager@dd-demo.com`, and `accounts.manager@dd-demo.com` for testing discount overrides and kitchen `VOID KOT` approvals.
- **Ready-to-Scan Serial / `IMEI` Numbers (`DD Electronics POS`):**
  - Pro Phone 256GB (`DDD-ELEC-PHONE`): `358800900010001` through `358800900010005`.
  - UltraBook Pro 16GB (`DDD-ELEC-LAPTOP`): `DDD-LAP-2026-001` through `DDD-LAP-2026-005`.
  - Smart Tablet 11-inch (`DDD-ELEC-TABLET`): `DDD-TAB-2026-001` through `DDD-TAB-2026-005`.
- **Sample Retail Barcodes (`DD Retail POS`):** Arabic Coffee `6285001000011`, weighed Sukkari Dates `10055`, Multi-UOM Mango Juice `6285001000059`.
