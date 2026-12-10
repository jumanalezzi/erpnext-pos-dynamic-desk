[🏠 Showcase Home](../../README.md) · [📚 Docs Index](../README.md) · [🇸🇦 النسخة العربية](../ar/11-roles-permissions-matrix.md) · [Next: Demo Seed Data & Test Accounts ➡](12-demo-seed-data.md)

---

# Standard Roles & Permissions Matrix

**Dynamic Desk POS** uses only **standard ERPNext roles** — no custom roles are required. All permissions below are installed automatically on app install / `bench migrate` (idempotent standard `Custom DocPerm` records; no permission bypass in code).

> [!IMPORTANT]
> **Setup in 2 lines:** assign the user the `Sales User` (cashier) or `Sales Manager` (branch manager) role, then add the user to **POS Profile → Applicable for Users**.
> The `Dynamic Desk POS` workspace then appears automatically in the `/app` sidebar. `Accounts User` / `System Manager` are **not** required to sell.

## 1. Pages inside `/app` (ERPNext Desk)

| Page / Route | Sales User | Sales Manager | Accounts User | Accounts Manager | System Manager |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `Dynamic Desk POS` Workspace (`/app/dynamic-desk-pos`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| POS Opening Entry (shifts) | ✅ create / submit | ✅ create / submit | ✅ | ✅ | ✅ |
| POS Closing Entry (shifts) | ✅ create / submit | ✅ create / submit | ✅ | ✅ | ✅ |
| POS Invoice | ✅ create / submit (no cancel) | ✅ create / submit | ✅ (no cancel) | ✅ incl. cancel | ✅ |
| POS Profile | 👁 read only | 👁 read only | 👁 read | 👁 read | ✅ edit |
| Analytics & Reports on the workspace | ✅ | ✅ | ✅ | ✅ | ✅ |

## 2. Pages outside `/app`

| Page / Route | Sales User | Sales Manager | Accounts User | Accounts Manager | System Manager |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Cashier counter `/dd-pos` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Kitchen Display `/dd-pos-kds` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Customer Display `/dd-pos-display` | ✅ | ✅ | ✅ | ✅ | ✅ |
| Documentation `/dd-pos-docs` | ✅ cashier guides | ✅ all guides | ✅ cashier guides | ✅ all guides | ✅ all guides |
| POS Settings `/dd-pos-settings` | ⛔ | 👁 view | ⛔ | ✅ | ✅ |
| Guest QR Menu `/dd-menu` | public | public | public | public | public |

> Changing exchange-rate config, default payment methods, and creating or editing POS Profiles is limited to `System Manager` / `Accounts Manager` on the server.
