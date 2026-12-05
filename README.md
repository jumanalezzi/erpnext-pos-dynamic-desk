<div align="center">

<img src="assets/logo-desk.png" alt="Dynamic Desk" width="320">

# Dynamic Desk POS v2.2

### Enterprise Bilingual (AR/EN) Point of Sale for ERPNext v15
### نقطة بيع احترافية ثنائية اللغة لـ ERPNext v15

[![ERPNext](https://img.shields.io/badge/ERPNext-v15-0089FF?style=for-the-badge)](https://dynamicdesk.matjarypro.com/)
[![Languages](https://img.shields.io/badge/Arabic%20RTL%20%2F%20English%20LTR-bilingual-14b8a6?style=for-the-badge)](https://dynamicdesk.matjarypro.com/)
[![ZATCA](https://img.shields.io/badge/ZATCA-Compliant%20QR-059669?style=for-the-badge)](https://dynamicdesk.matjarypro.com/)
[![Offline](https://img.shields.io/badge/Offline--First-Ready-4f46e5?style=for-the-badge)](https://dynamicdesk.matjarypro.com/)
[![AI](https://img.shields.io/badge/AI%20MCP-Ready-f59e0b?style=for-the-badge)](https://dynamicdesk.matjarypro.com/)

**🌐 [Official Portal & Free 30-Day Trial / Purchase](https://dynamicdesk.matjarypro.com/)**
&nbsp;·&nbsp;
**🚀 [1-Click Live Interactive Demo](https://dynamicdesk.matjarypro.com/portal/demo)**
&nbsp;·&nbsp;
**📚 [Complete Documentation — 10 Bilingual Guides · 62 Annotated Screenshots](https://dev-desk.matjarypro.com/dd-pos-docs)**

<br>

<img src="assets/01-pos-cashier.webp" alt="Dynamic Desk POS cashier screen" width="860">

</div>

---

## English

**Dynamic Desk POS** is a fast, touch-friendly point of sale built natively on **ERPNext v15**. One product serves supermarkets, restaurants, pharmacies, electronics shops and wholesale — in Arabic (RTL) and English (LTR) — and keeps selling when the internet drops.

> This repository is a **public showcase**. It contains no source code and no binaries. Trial, purchase and downloads are delivered from the [official portal](https://dynamicdesk.matjarypro.com/).

### Why Dynamic Desk POS

| | |
|---|---|
| ⚡ **Built for speed** | Instant cart, barcode, touch checkout, and zero-software silent thermal printing (`--kiosk-printing`) |
| 🌍 **Truly bilingual** | Full Arabic RTL and English LTR across every screen and receipt |
| 🧾 **Compliance-ready** | ZATCA QR receipts, tax-aware pricing and clean accounting inside ERPNext |
| 🔌 **True offline cold-boot** | Zero-install PWA startup after browser close or PC reboot, recovery vault & smart logout guard |
| 🤖 **AI & voice ready** | Query and operate your store with an AI assistant through MCP |

### Feature showcase

#### 🛒 Retail & Supermarkets
Barcode-first checkout, fast discounts and promotions, returns with drawer protection, cash-drawer and shift close, and multiple POS profiles with role-based access.

<img src="assets/01-pos-cashier.webp" alt="Retail cashier" width="760">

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
Units of measure, credit guards, and warehouse-based van sales that post clean invoices.

#### 🧾 ZATCA QR & Art. 19 MPV — eWallet and Gift Cards
ZATCA-compliant QR receipts, plus **eWallet top-up / redemption** and **gift cards** aligned with Art. 19 MPV requirements.

#### 💱 Multi-Currency FX & Change Currency
Live exchange rates, multi-currency payments, **cash change in another currency**, and reconciled shift close.

<img src="assets/05-multicurrency.webp" alt="Multi-currency" width="760">

#### 🔌 True Offline Cold-Boot, Recovery Vault & Smart Logout Guard
- **True Offline Cold-Boot (Zero-Install PWA):** Automatic local caching on first online visit lets cashiers reopen POS and continue selling and printing even after closing the browser or restarting the PC while offline—plus an optional 1-click Chrome / Edge standalone desktop app shortcut.
- **Smart Pending-Sync Logout Guard:** Locks sign-out automatically whenever unsynced offline invoices remain pending to protect store revenue, while allowing instant sign-out when `0` invoices are pending (cleanly clearing local terminal access).
- **Offline Queue & Recovery Vault:** Non-blocking sync exceptions handling plus external USB / LAN emergency recovery backup with supervisor import and reconciliation.

#### 🖨️ Silent Thermal Printing, Auto Cash Drawer, Customer Display & WhatsApp
- **Silent Thermal Printing & Auto Cash Drawer (`--kiosk-printing`):** Zero-software 1-click silent receipt printing (`80mm` / `58mm`) and automatic cash drawer kick on Chrome and Edge—working identically online and offline.
- **Customer Display & Digital Receipts:** Wireless or dual-screen customer-facing display, quick operator switch with PIN, and verified digital receipts sent over WhatsApp.

#### 🤖 AI & Voice Assistant (MCP)
Connect an AI assistant to ask for sales analytics and run confirmed actions with one-time confirmation steps.

<img src="assets/06-analytics.webp" alt="Analytics control panel" width="760">

### Quick comparison

| Capability | Dynamic Desk POS |
|---|:---:|
| Runs natively inside ERPNext v15 | ✅ |
| Arabic RTL + English LTR | ✅ |
| Restaurants: floor map, split bill, KDS, QR menu | ✅ |
| Pharmacy FEFO & expiry blocking | ✅ |
| Electronics IMEI / serial | ✅ |
| Multi-currency & change currency | ✅ |
| ZATCA QR receipts | ✅ |
| True offline cold-boot (Zero-install PWA & desktop shortcut) | ✅ |
| Smart pending-sync logout guard | ✅ |
| Offline recovery vault (USB / LAN) & sync reconciliation | ✅ |
| Silent thermal printing & auto cash drawer (`--kiosk-printing`) | ✅ |
| Customer display & WhatsApp digital receipts | ✅ |
| AI & voice (MCP) | ✅ |

### Quick start & licensing
1. Open the **[official portal](https://dynamicdesk.matjarypro.com/)** and sign in with your e-mail.
2. Start a **free 30-day trial** or buy an **Annual / Lifetime** license (Lifetime includes one year of free updates).
3. Download your license and install files, then follow the **[documentation](https://dev-desk.matjarypro.com/dd-pos-docs)**.
4. Prefer to look first? Try the **[live demo](https://dynamicdesk.matjarypro.com/portal/demo)** in one click.

---

## العربية

**Dynamic Desk POS** نقطة بيع سريعة تعمل باللمس مبنية أصلاً على **ERPNext v15**. منتج واحد يخدم السوبرماركت والمطاعم والصيدليات ومحلات الإلكترونيات والجملة — بالعربية (RTL) والإنجليزية (LTR) — ويواصل البيع حتى عند انقطاع الإنترنت.

> هذا المستودع **واجهة عرض عامة** لا يحتوي على كود مصدري ولا ملفات ثنائية. التجربة والشراء والتحميل عبر **[البوابة الرسمية](https://dynamicdesk.matjarypro.com/)**.

### لماذا Dynamic Desk POS

| | |
|---|---|
| ⚡ **مصمم للسرعة** | سلة فورية وباركود وكاشير لمسي وطباعة حرارية صامتة (`--kiosk-printing`) لأوقات الذروة |
| 🌍 **ثنائي اللغة بإتقان** | عربي RTL وإنجليزي LTR في كل شاشة وإيصال |
| 🧾 **جاهز للامتثال** | إيصالات QR للزكاة والضريبة وحسابات نظيفة داخل ERPNext |
| 🔌 **إقلاع فوري بلا إنترنت** | تشغيل كامل حتى بعد إغلاق المتصفح أو إعادة تشغيل الحاسب، مع خزنة استرداد وحارس خروج ذكي |
| 🤖 **ذكاء اصطناعي وصوت** | استعلم وشغّل متجرك عبر مساعد ذكي بواسطة MCP |

### أبرز المزايا

- 🛒 **التجزئة والسوبرماركت:** كاشير بالباركود، خصومات وعروض، مرتجعات بحماية الدرج، إغلاق الوردية، وملفات نقاط بيع متعددة بصلاحيات.
- 🍽️ **المطاعم الذكية:** خريطة الطاولات، الكومبو، **تقسيم الفاتورة**، **شاشة المطبخ KDS** (`/dd-pos-kds`)، و**منيو QR** للضيوف (`/dd-menu`) مع موافقة الكاشير.
- 💊 **الصيدليات:** تتبع الدفعات والصلاحية بأولوية الأقدم **FEFO** ومنع بيع المنتهي.
- 📱 **الإلكترونيات:** بيع الأجهزة برقم **IMEI / التسلسلي** مع طباعته على الإيصال.
- 🏬 **الجملة والبيع المتنقل:** وحدات قياس، حدود ائتمان، ومبيعات سيارة بمستودع مستقل.
- 🧾 **QR الزكاة والمادة 19 MPV:** إيصالات QR متوافقة، **المحفظة الإلكترونية** و**بطاقات الهدايا**.
- 💱 **تعدد العملات:** أسعار صرف فورية، دفع بعملات متعددة، **باقي نقدي بعملة أخرى**، وإغلاق وردية مطابق.
- 🔌 **الإقلاع الفوري بدون إنترنت وحارس تسجيل الخروج الذكي:** تخزين تلقائي من أول زيارة يمكّن الكاشير من إعادة فتح نقطة البيع ومواصلة البيع والطباعة حتى بعد إغلاق المتصفح أو إعادة تشغيل الحاسب بدون إنترنت (مع اختصار سطح مكتب مستقل بنقرة واحدة على Chrome وEdge)، و**حارس ذكي لتسجيل الخروج** يقفل الخروج تلقائياً عند وجود فواتير أوفلاين بانتظار المزامنة لحماية الإيرادات ويسمح بالخروج الفوري عند تصفير الطابور (`0` معلقة)، إضافةً إلى خزنة الطوارئ مع الاستيراد والمطابقة.
- 🖨️ **الطباعة الحرارية الصامتة وفتح الدرج تلقائياً (`--kiosk-printing`):** طباعة فورية بنقرة واحدة دون نافذة معاينة وفتح آلي لدرج النقدية على Chrome وEdge بلا أي برامج وسيطة (أونلاين وأوفلاين).
- 📺 **شاشة العميل وواتساب:** شاشة لاسلكية للعميل، تبديل سريع للمشغّل برمز PIN، وإيصالات رقمية موقّعة عبر واتساب.
- 🤖 **المساعد الذكي والصوت (MCP):** اطلب تحليلات المبيعات ونفّذ إجراءات مؤكدة بخطوة تأكيد لمرة واحدة.

### البدء والترخيص
1. افتح **[البوابة الرسمية](https://dynamicdesk.matjarypro.com/)** وسجّل الدخول ببريدك.
2. ابدأ **تجربة مجانية 30 يوماً** أو اشترِ ترخيصاً **سنوياً / دائماً** (الدائم يشمل سنة تحديثات مجانية).
3. حمّل الترخيص وملفات التثبيت واتبع **[التوثيق](https://dev-desk.matjarypro.com/dd-pos-docs)**.
4. تفضّل المعاينة أولاً؟ جرّب **[الديمو الحي](https://dynamicdesk.matjarypro.com/portal/demo)** بنقرة واحدة.

---

<div align="center">

© 2026 Dynamic Desk — Licensed under the [Proprietary Commercial & Evaluation License](LICENSE.md)

</div>
