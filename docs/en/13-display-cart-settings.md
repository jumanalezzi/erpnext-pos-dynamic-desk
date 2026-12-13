[🏠 Showcase Home](../../README.md) · [📚 Docs Index](../README.md) · [⬅ Demo Seed Data & Test Accounts](12-demo-seed-data.md) · [🇸🇦 النسخة العربية](../ar/13-display-cart-settings.md)

---

# Per-Profile Display & Cart Settings (v2.2)

**Dynamic Desk POS v2.2** lets every branch decide how its terminal looks and what each cart line shows. The four settings below live directly on the standard ERPNext **`POS Profile`** (section **Display & Cart Settings — Dynamic Desk POS**), so each counter, branch or vertical keeps its own configuration.

## 1. The four profile-level settings

| Setting | What it does |
| :--- | :--- |
| **Default View Mode** (`Grid` / `List` / `Full Cart`) | Each `POS Profile` enforces its own default terminal layout automatically on login and whenever the cashier switches profile — no stale browser cache carries over from the previous profile. |
| **Show Item UOM** | Multi-UOM items show an interactive unit selector right on the cart row; single-UOM items show a clean static unit badge. The unit price is resolved from the ERPNext `Item Price` for the active price list and currency, with an automatic `conversion_factor` fallback. |
| **Show Item Tax** | Shows the applicable tax rate (`%`) or fixed amount on the line, taken straight from your ERPNext tax templates and item tax rules — there is no manual tax override to clutter the screen. |
| **Show Item Total with Tax** | The primary line total always stays **Net (excl. tax)**, correctly reconciled even when tax is included in the print rate. An optional **Gross (incl. tax)** badge sits beside it. |

> [!NOTE]
> The **Cart Position** setting hides automatically while `Full Cart` is active, and **Card Size** appears only in `Grid` mode — so the settings screen only shows options that apply to the chosen layout.

## 2. Express Full-Cart: 3-column layout

On desktop screens (`>= 768px`), **Express Full-Cart** presents the cart as a spacious **3-column card grid** under the instant barcode/search bar:

1. **Row 1:** item name, quantity stepper (− / input / +), **Net line total**, delete button.
2. **Row 2 (optional):** appears only when UOM, Tax or Gross display is enabled — unit selector/badge, tax, and Gross total.
3. **Alerts** (batch/expiry, serial/IMEI, stock warnings) always sit **above** the line **Notes**.

On the side cart and on mobile (`< 768px`) the same information is shown in compact, zero-overflow cards with the same ordering, in both Arabic (RTL) and English (LTR).

## 3. Instant POS navigation

Click the brand logo/name in the header to return instantly to the POS terminal from any screen — your open cart is preserved.

## 4. Typical examples

- **Supermarket lane:** `Full Cart` as default, `Show Item UOM` off, `Show Item Tax` off — fastest scanning.
- **Wholesale counter:** `List` as default, `Show Item UOM` on (`Piece / Box / Carton`), `Show Item Total with Tax` on — B2B customers see Net and Gross side by side (for example `SAR 1,000.00` Net / `SAR 1,150.00` Gross).
- **Restaurant or cafe:** `Grid` as default with a card size that suits the touch screen.

> [!TIP]
> Because the settings belong to the `POS Profile`, you can run a different layout on every counter of the same company without any code or custom role.
