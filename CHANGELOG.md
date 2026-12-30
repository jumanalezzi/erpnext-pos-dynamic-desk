# Changelog — سجل الإصدارات والتغييرات

<div align="center">

[![Latest Release](https://img.shields.io/badge/Latest%20Release-v2.4.1-0f172a?style=for-the-badge)](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/releases)
[![30-Day Free Trial](https://img.shields.io/badge/30--Day%20Free%20Trial-Available%20Now-16a34a?style=for-the-badge)](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)
[![ERPNext](https://img.shields.io/badge/ERPNext-v15%2B%20Zero%20Core%20Patches-0089FF?style=for-the-badge)](https://dynamicdesk.matjarypro.com/portal/product/dynamic-desk-pos)
[![Python Multi-ABI](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12-3776AB?style=for-the-badge)](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)
[![AI Specs](https://img.shields.io/badge/AI%20Specs-llms.txt-4f46e5?style=for-the-badge)](llms.txt)

**[🇬🇧 Versioning & Upgrade Standard (EN)](#versioning--zero-conflict-upgrade-standard)** · **[🇸🇦 معيار الترقيم والترقية الآمنة (AR)](#معيار-ترقيم-الإصدارات-والترقية-الآمنة-بلا-تعارض)** · **[📦 2.4.1 Release Notes](#241--2026-12-30)** · **[📦 v2.4.0 Release Notes](#v240--2026-12-26)** · **[🤖 `llms.txt`](llms.txt)** · **[GitHub Releases ↗](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/releases)**

</div>

---

## Versioning & Zero-Conflict Upgrade Standard

- **Semantic Versioning (`MAJOR.MINOR.PATCH`):** Starting with **`v2.4.0`** as the **First Public Downloadable Release** of **Dynamic Desk POS**, all official releases follow clear Semantic Versioning:
  - **`v2.4.x` (Patch / Maintenance Releases):** Backward-compatible maintenance updates, refinements, and bug fixes.
  - **`v2.5.0` (Minor Feature Releases):** Backward-compatible new capabilities, vertical enhancements, and UX workflows.
  - **`v3.0.0+` (Major Platform Releases):** Major ERPNext generation transitions or architectural milestones accompanied by dedicated migration tooling.
- **Zero-Conflict Upgrade Commitment (`ERPNext v15+`):** Every future release of Dynamic Desk POS is engineered for **safe, zero-conflict in-place upgrades** over prior versions using the standard upgrade workflow — install the updated official release package, then run `bench --site <your-site> migrate` and `bench restart` (or the equivalent Docker container update + `bench migrate`).
  - Automatic, idempotent migration patches safely handle any newly introduced or updated `DocTypes`, custom fields, and standard role permissions.
  - Clear **Upgrade Notes** are published with every release entry in this changelog and on **[GitHub Releases](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/releases)**.
  - Existing customer master data, historical invoices, general-ledger entries, stock ledgers, and shift reconciliations remain **100% intact**.

---

## معيار ترقيم الإصدارات والترقية الآمنة بلا تعارض

- **الترقيم الدلالي الواضح (`MAJOR.MINOR.PATCH`):** ابتداءً من الإصدار **`v2.4.0`** بصفته **الإصدار العام الأول القابل للتنزيل** لنظام **Dynamic Desk POS**، تتبع جميع الإصدارات الرسمية معيار الترقيم القياسي:
  - **`v2.4.x` (تحديثات الصيانة والتحسين):** إصلاحات وتحسينات متوافقة كلياً مع الإصدار الحالي دون تغيير في سير العمل.
  - **`v2.5.0` (إصدارات المزايا الجديدة):** مزايا تشغيلية وتطويرات جديدة متوافقة مع البيانات والإعدادات القائمة.
  - **`v3.0.0+` (الإصدارات الجيلية الكبرى):** انتقالات الأجيال الرئيسية لمنصة ERPNext مع أدوات ترقية مخصّصة وموثّقة.
- **التزام الترقية الآمنة بلا تعارض (`Zero-Conflict Upgrade Commitment` لـ `ERPNext v15+`):** صُمِّم كل إصدار قادم ليقبل **الترقية المباشرة الآمنة في نفس الموقع (`In-Place Upgrade`)** فوق الإصدارات السابقة عبر خطوات الترقية القياسية فقط: تثبيت حزمة الإصدار المحدّثة، ثم تنفيذ `bench --site <your-site> migrate` متبوعاً بـ `bench restart` (أو تحديث الحاوية وتشغيل `bench migrate` في بيئات Docker).
  - تتكفّل تحديثات الترحيل التلقائية الآمنة (`Automatic Safe Migration Patches`) بتحديث أي سجلات `DocTypes` أو حقول أو صلاحيات قياسية مضافة دون أي تعارض.
  - يُرفق مع كل إصدار قسم واضح لـ **ملاحظات الترقية (`Upgrade Notes`)** في هذا الملف وفي صفحة **[GitHub Releases](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/releases)**.
  - تظل كافة بيانات العملاء، الفواتير السابقة، قيود الأستاذ العام، أرصدة المخزون، وسجلات الورديات **محفوظة وسليمة بنسبة 100%**.

---

## [2.4.1] — 2026-12-30

### Unified Multi-ABI Packaging (`Python 3.10–3.12`), Hardened Offline Sync & AI-Evaluator Readiness — حزمة Multi-ABI الموحّدة وتعزيز مزامنة الأوفلاين وجاهزية `llms.txt`

#### 🇬🇧 English — What's New in `v2.4.1`

##### ✨ Key Improvements & Hardening
- **Unified Multi-ABI Commercial Package (`Python 3.10`, `3.11`, and `3.12`):** Single `Linux x86_64` distribution package that automatically detects and matches your Frappe Bench or Docker container's active Python runtime (`3.10`, `3.11`, or `3.12`) out of the box — requiring zero manual Python ABI selection.
- **Database-Enforced Duplicate-Invoice Protection:** Hardened end-to-end offline synchronization with strict database-level uniqueness guarantees so high-concurrency reconnects or unstable network retries never create duplicate invoices.
- **Bilingual (`AR` / `EN`) Terminal Installer UX:** Added clear Arabic and English installation prerequisite checks alongside explicit terminal success/failure verification banners for faster, self-diagnosing deployments.
- **Shift, Cash-Drawer & Multi-Currency Accounting Refinements:** Polished shift opening/closing denomination reconciliation, drawer balance checks, and multi-currency split-tender accounting accuracy across `POS Invoice` and direct `Sales Invoice` posting modes.
- **Frictionless 1-Field 30-Day Free Trial & AI-Discoverable Documentation (`llms.txt`):** Streamlined instant **30-Day Free Trial** activation requiring only the target ERPNext site domain (zero payment card and no mandatory company-name form gate) at **[dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)**, paired with machine-readable technical & commercial specs in **[`llms.txt`](llms.txt)** and the umbrella ecosystem directory (**[dynamicdesk.matjarypro.com/llms.txt](https://dynamicdesk.matjarypro.com/llms.txt)**).

##### 🔧 Compatibility & Zero-Conflict Upgrade Notes
- **Platform & Runtime:** Compatible with **`ERPNext v15+`** (`15.0.0+`) on **`Linux x86_64`** across **Python `3.10`, `3.11`, and `3.12`** (Bench & Docker), with **Zero Core Patches / Zero Upgrade Conflicts**.
- **In-Place Upgrade from `v2.4.0`:** Install the `v2.4.1` release package from **[dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)**, then run `bench --site <your-site> migrate && bench --site <your-site> clear-cache && bench restart`. All historical invoices, ledgers, shifts, and POS Profiles remain 100% intact.
- **Commercial Licensing Timeline:** The 30-Day Free Trial is **Available Now**; paid Annual and Lifetime site licenses open on **`2027-01-15`**.

---

#### 🇸🇦 العربية — الجديد في الإصدار `v2.4.1`

##### ✨ أبرز التحسينات والتعزيزات الهندسية
- **حزمة تجارية موحّدة متعددة البيئات (`Multi-ABI` لـ `Python 3.10` و`3.11` و`3.12`):** حزمة تثبيت واحدة لبيئات `Linux x86_64` تتعرّف تلقائياً على إصدار Python النشط في بيئة `Frappe Bench` أو `Docker` (`3.10` أو `3.11` أو `3.12`) وتعمل مباشرة دون أي اختيار يدوي لإصدار Python.
- **حماية على مستوى قاعدة البيانات لمنع تكرار الفواتير أثناء مزامنة الأوفلاين:** تعزيز محرك المزامنة بضمان عدم التكرار على مستوى قاعدة البيانات (`Database-Enforced Duplicate Protection`) لمنع إنشاء أي فاتورة مكررة عند عودة الاتصال أو تزامن الطلبات المتعددة.
- **فحص متطلبات التثبيت ورسائل طرفية واضحة ثنائية اللغة (`AR` / `EN`):** إضافة فحوصات استباقية لمتطلبات البيئة باللغتين العربية والإنجليزية أثناء التثبيت مع لافتات نجاح أو تشخيص خطأ واضحة ومباشرة في الطرفية (`Terminal`).
- **تحسينات محاسبية في الورديات وصندوق النقدية وتعدد العملات:** تدقيق إضافي لمطابقة فئات النقدية وأرصدة الدرج عند فتح وإغلاق الورديات وحسابات الدفع المقسّم متعدد العملات في وضعي `POS Invoice` و`Sales Invoice` المباشر.
- **تفعيل فوري للتجربة المجانية (30 يوماً) بحقل واحد وتوثيق `llms.txt` للمقيّمين والذكاء الاصطناعي:** تبسيط الحصول على **التجربة المجانية لمدة 30 يوماً** بإدخال نطاق الموقع فقط (دون بطاقة ائتمانية أو بوابات نماذج معقّدة) عبر **[dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)**، مع توفير ملف التوصيف الهندسي والتجاري المهيأ للذكاء الاصطناعي **[`llms.txt`](llms.txt)** ودليل مظلة المنظومة (**[dynamicdesk.matjarypro.com/llms.txt](https://dynamicdesk.matjarypro.com/llms.txt)**).

##### 🔧 التوافق وملاحظات الترقية الآمنة بلا تعارض
- **التوافق التقني:** متوافق مع **`ERPNext v15+`** على أنظمة **`Linux x86_64`** وإصدارات **Python `3.10` و`3.11` و`3.12`** تلقائياً، مع **صفر تعديل على ملفات النواة** (`Zero Core Patches / Zero Upgrade Conflicts`).
- **الترقية المباشرة من `v2.4.0`:** ثبّت حزمة الإصدار `v2.4.1` المحدّثة من **[dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos](https://dynamicdesk.matjarypro.com/portal/download/dynamic-desk-pos)** ثم نفّذ `bench --site <your-site> migrate && bench --site <your-site> clear-cache && bench restart` مع الحفاظ التام بنسبة 100% على كافة الفواتير والقيود والورديات.
- **جدول التراخيص التجارية:** التجربة المجانية لمدة 30 يوماً **متاحة الآن**، وتُفتتح التراخيص المدفوعة (السنوية والدائمة) بتاريخ **`2027-01-15`**.

---

## [v2.4.0] — 2026-12-26

### First Public Downloadable Release — الإصدار العام الأول القابل للتنزيل

#### 🇬🇧 English — Release Highlights & Compatibility

##### ✨ Key Highlights
- **30-Day Free Trial + `+15` Bonus Community Days:** Available immediately via **[dynamicdesk.matjarypro.com](https://dynamicdesk.matjarypro.com)** with zero credit card required, supporting instant online activation or offline `.lic` certificate upload. Unlock **`+15` bonus Free Trial days** (`45` days total) directly inside `/dd-pos-settings` by sharing your product review on **[GitHub Discussions](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/discussions)**.
- **Traffic-Light Accounting & ZATCA Readiness Hub (`🟢 / 🟡 / 🔴`):** Pre-flight operational diagnostics per `POS Profile` (`🟢 Ready to Operate`, `🟡 Advisory Warning`, `🔴 Accounting Blocker`) paired with a dedicated **Tax Exceptions** review queue to catch accounting or ZATCA discrepancies before ledger posting.
- **Flexible ERPNext Accounting & Shift Reconciliation:** Per-branch choice between direct **`Sales Invoice`** posting and consolidated **`POS Invoice`** mode, backed by responsive **`POS Opening Entry` / `POS Closing Entry`** multi-tender cash-drawer reconciliation.
- **Ready Bilingual Demo Templates (`AR/EN`):** One-click non-locking business presets and isolated demo profiles (`DD Demo Trading Co.`) covering **Retail & Supermarket**, **Restaurant (Floor Map, Split Bill, Live KDS & Guest QR Menu)**, **Pharmacy (`FEFO` Batch & Expiry Blocking)**, **Electronics (`IMEI` / Serial Warranty)**, and **Multi-Currency (`USD`)** counters.
- **Offline-First POS Engine, Fair Multi-Branch Licensing & 100% Data Sovereignty:** Zero-install PWA cold-boot offline selling with automatic background sync, smart pending-sync logout guard, silent thermal printing (`--kiosk-printing`), fair multi-company / active-branch quota management, and **100% read-only ERPNext data sovereignty** upon trial or license expiry.

##### 🔧 Compatibility, Delivery & Upgrade Notes
- **Platform Compatibility:** Compatible with **`ERPNext v15+`** on both standard **Frappe Bench** (`Linux x86_64`, `Python 3.10+`) and **Docker** (`frappe/erpnext:v15`).
- **Official Package & Installation Guide:** Protected release packages, `SHA-256` checksums, and step-by-step installation instructions (`INSTALL.md`) are delivered officially via **[dynamicdesk.matjarypro.com](https://dynamicdesk.matjarypro.com)**. Live interactive demo available at **[dev-desk.matjarypro.com](https://dev-desk.matjarypro.com)**.
- **Upgrade Baseline:** `v2.4.0` establishes the public production baseline; future `v2.4.x` and `v2.5.0+` releases upgrade cleanly in place via package update + `bench migrate` + `bench restart`.
- **Commercial & Annual Plans:** Coming Soon — for multi-branch or enterprise production inquiries, contact **[dynamicdesksupport@gmail.com](mailto:dynamicdesksupport@gmail.com)**.

---

#### 🇸🇦 العربية — أبرز المزايا والتوافق وملاحظات التثبيت

##### ✨ أبرز مزايا الإصدار
- **تجربة مجانية لمدة 30 يوماً + `+15` يوماً إضافياً لمجتمع المستخدمين:** متاحة الآن فوراً عبر **[dynamicdesk.matjarypro.com](https://dynamicdesk.matjarypro.com)** بدون بطاقة ائتمانية، مع دعم التفعيل السحابي الفوري أو التفعيل بدون إنترنت عبر شهادة `.lic`، وإمكانية الحصول على **`+15` يوماً مجانياً إضافياً** (`45` يوماً إجمالاً) مباشرة من داخل `/dd-pos-settings` عند مشاركة تقييمك في **[GitHub Discussions](https://github.com/jumanalezzi/erpnext-pos-dynamic-desk/discussions)**.
- **مركز فحص الجاهزية المحاسبية والزكوية بنظام الإشارة الضوئية (`🟢 / 🟡 / 🔴`):** تشخيص استباقي فوري لكل ملف `POS Profile` (`🟢 جاهز للتشغيل`، `🟡 تنبيه استشاري`، `🔴 عائق محاسبي`) مقترناً بطابور مخصّص لـ **المراجعة والاستثناءات الضريبية** لضبط سلامة الضرائب والحسابات قبل الترحيل للأستاذ العام.
- **مرونة الترحيل المحاسبي في ERPNext ومطابقة الورديات:** حرية الاختيار لكل فرع بين الترحيل المباشر كفاتورة مبيعات (`Sales Invoice`) أو التجميع عبر فواتير نقطة البيع (`POS Invoice`)، مع واجهة سريعة ومتجاوبة لفتح وإغلاق الورديات ومطابقة الصندوق وطرق الدفع (`POS Opening / Closing Entry`).
- **قوالب أنشطة ثنائية اللغة جاهزة للتشغيل والتجربة (`AR/EN`):** قوالب إعداد ذكية غير قافلة وبيانات شركة تجريبية معزولة (`DD Demo Trading Co.`) تغطي قطاعات **التجزئة والسوبرماركت**، **المطاعم والكافيهات (خريطة الطاولات، تقسيم الفاتورة، شاشة المطبخ KDS، ومنيو QR للضيوف)**، **الصيدليات (تتبع التشغيلات والصلاحية `FEFO` وحظر المنتهي)**، **الإلكترونيات (تتبع وطباعة `IMEI` / السيريال)**، والبيع **متعدد العملات (`USD`)**.
- **محرك بيع أوفلاين متكامل وترخيص عادل وسيادة كاملة على البيانات:** إقلاع فوري بدون إنترنت (`Offline-First PWA`) مع مزامنة تلقائية بالخلفية وحارس ذكي لتسجيل الخروج وطباعة حرارية صامتة (`--kiosk-printing`)، وإدارة عادلة لحصص الشركات والفروع النشطة، مع ضمان **سيادة العميل الكاملة (100%) على بياناته وفواتيره وتقاريره بوضع القراءة والتصدير** عند انتهاء الفترة التجريبية.

##### 🔧 التوافق والتنزيل وملاحظات الترقية
- **التوافق التقني:** متوافق مع **`ERPNext v15+`** على بيئات **Frappe Bench** القياسية (`Linux x86_64`، `Python 3.10+`) وبيئات **Docker** (`frappe/erpnext:v15`).
- **التنزيل الرسمي ودليل التثبيت:** تُسلَّم حزم التثبيت المحمية وبصمات التحقق `SHA-256` ودليل التثبيت التفصيلي (`INSTALL.md`) رسمياً عبر بوابة **[dynamicdesk.matjarypro.com](https://dynamicdesk.matjarypro.com)**، كما يتوفر العرض الحي للتجربة المباشرة عبر **[dev-desk.matjarypro.com](https://dev-desk.matjarypro.com)**.
- **خط الأساس للترقيات القادمة:** يمثّل الإصدار `v2.4.0` خط الأساس الرسمي الأول، وستتم جميع الترقيات اللاحقة (`v2.4.x` و`v2.5.0+`) مباشرة بأمان تام عبر تحديث الحزمة وتشغيل `bench migrate` ثم `bench restart` دون أي مساس ببيانات الموقع.
- **الباقات التجارية والسنوية:** قريباً — للاستفسارات المؤسسية وتراخيص الشركات وتعدد الفروع، يسعدنا تواصلكم عبر **[dynamicdesksupport@gmail.com](mailto:dynamicdesksupport@gmail.com)**.
