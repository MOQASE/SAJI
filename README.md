# اليومية الإلكترونية — سيما للطباعة

> نظام يومية مالية مكتبي (Windows Desktop) بمعمارية **Client / Server** عبر الشبكة المحلية (LAN)
> واجهة عربية بالكامل (RTL) · قاعدة بيانات SQLite · صلاحيات دقيقة · محرك تقارير احترافي (معاينة = PDF = طباعة)

<div dir="rtl">

| | |
|---|---|
| **المنتج** | اليومية الإلكترونية |
| **الجهة** | سيما للطباعة |
| **الإصدار** | 1.0.0 |
| **المنصة** | Windows 10/11 x64 (Electron 33) |
| **التقنيات** | TypeScript · Electron · Express · SQLite (better-sqlite3) · Vite |

</div>

---

## 1) نظرة عامة

تطبيق سطح مكتب لإدارة اليومية المالية اليومية لمؤسسة «سيما للطباعة»: تسجيل المبيعات، التحصيل،
المشتريات، المصروفات، مستحقات الموظفين، سداد الموردين، والملاحظات — مع نظام تقارير احترافي قابل
للطباعة وتصدير PDF بجودة مطابقة تماماً للمعاينة على الشاشة.

يعمل الجهاز الأول كـ **خادم (Server)** يحتفظ بقاعدة البيانات وملفات التخزين، وتتصل به بقية أجهزة
الشبكة المحلية كـ **عملاء (Clients)** عبر HTTP API. **لا يصل أي عميل إلى ملف قاعدة البيانات مباشرة.**

### المزايا الرئيسية

- 🧾 **يومية يومية/شهرية/سنوية** بهيكل ملفات منظم `DailyJournal/YYYY/MM/DD`.
- 🔐 **صلاحيات دقيقة (68 صلاحية)** مستقلة عن الأدوار (مطور / مدير / مستخدم) — يُفرض التحقق في الخادم.
- 🖨️ **محرك تقارير WYSIWYP**: نفس مستند HTML يُستخدم للمعاينة والطباعة و PDF — لا قالب طباعة منفصل.
- 🗑️ **سلة محذوفات** + **سجل عمليات (Audit Log)** + **سجل تعديلات (Change Log)** لكل حقل.
- 💾 **نسخ احتياطي** يدوي/تلقائي مع تحقق سلامة واستعادة.
- 🛡️ **حماية التخزين** عبر NTFS ACL + كشف أي تعديل خارجي على الملفات المحمية.
- 🌗 **الوضع الفاتح/الداكن** بتصميم Fluent Minimal (Royal Indigo + Soft Turquoise).
- ⌨️ **اختصارات لوحة المفاتيح** الكاملة و**لوحة أوامر** (Ctrl+K).

---

## 2) التشغيل السريع (بيئة تطوير)

```bash
# 1) تثبيت الاعتماديات
npm install

# 2) بناء كل الحزم (المكتبات + الواجهة)
npm run build

# 3) تهيئة بيانات تجريبية (اختياري)
npm run seed

# 4) تشغيل كل الاختبارات (اختياري)
npm test

# 5) تشغيل الخادم وحده (بدون Electron)
SEEMA_CONFIG_DIR=./data SEEMA_DATA_ROOT=./data/DailyJournal node packages/server/dist/bin/serve.js
#   ← يفتح على http://0.0.0.0:4780 ويخدم الواجهة أيضاً

# 6) تشغيل تطبيق سطح المكتب (يتطلب بيئة رسومية)
npm run start:desktop
```

### حسابات الاختبار (بعد `npm run seed`)

| المستخدم | كلمة المرور | الدور |
|---|---|---|
| `developer` | `Seema@Dev2026` | مطور — كل الصلاحيات |
| `manager` | `Seema@Mgr2026` | مدير |
| `user` | `Seema@Usr2026` | مستخدم |

> ⚠️ في التثبيت الحقيقي لا توجد حسابات مسبقة: أول تشغيل يعرض **معالج التهيئة** لإنشاء حساب المطور.

---

## 3) بناء نسخة التثبيت لويندوز

```bash
npm run dist:win     # ينتج release/SeemaJournal-Setup-1.0.0.exe
```

راجع **[docs/INSTALL-WINDOWS.md](docs/INSTALL-WINDOWS.md)** للتفاصيل الكاملة (المتطلبات، الخادم/العميل،
جدار الحماية، حماية مجلد البيانات، تشغيل الخادم كخدمة).

---

## 4) بنية المشروع

```
seema-journal/
├── packages/
│   ├── shared/         # الأنواع + الصلاحيات + التنسيق (مشتركة بين الخادم والواجهة)
│   ├── report-engine/  # مولّد مستند التقرير + محرك ترقيم الصفحات (يعمل داخل Chromium)
│   ├── core/           # منطق الأعمال: DB, Services, Security, Storage, ACL
│   ├── server/         # Express API (59 نقطة نهاية) + middleware المصادقة والصلاحيات
│   ├── desktop/        # عملية Electron الرئيسية + preload (جسر آمن contextBridge)
│   └── renderer/       # الواجهة: TypeScript + HTML + CSS (Vite) — 18 مساراً
├── assets/             # الخط Cairo.woff2 + أيقونات التطبيق
├── scripts/            # installer.nsh · protect-storage.ps1 · install-service.ps1
├── tests/              # ui.smoke.js · report.render.js
├── docs/               # التوثيق
└── data/               # (تطوير) config.json + DailyJournal/
```

**تسلسل الطبقات (صارم، لا تجاوز):**

```
Renderer (UI)  →  HTTP API / IPC  →  Auth & Authorization  →  Services  →  Data Access  →  SQLite
```

راجع **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

---

## 5) التوثيق

| الملف | المحتوى |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | المعمارية، الطبقات، مخطط قاعدة البيانات، الأمان، محرك التقارير |
| [docs/INSTALL-WINDOWS.md](docs/INSTALL-WINDOWS.md) | التثبيت على ويندوز: خادم، عملاء، جدار حماية، ACL، خدمة |
| [docs/USER-GUIDE.md](docs/USER-GUIDE.md) | دليل المستخدم: الشاشات، الاختصارات، التقارير، الصلاحيات |
| [docs/API.md](docs/API.md) | مرجع الـ API الكامل |
| [docs/TESTING.md](docs/TESTING.md) | الاختبارات المنفذة ونتائجها وحدود بيئة الاختبار |
| [docs/sample-report.html](docs/sample-report.html) | نموذج مستند تقرير حقيقي (شامل شهري) — نفس الملف المستخدم للمعاينة والطباعة و PDF |
| [docs/sample-report-empty.html](docs/sample-report-empty.html) | نموذج تقرير لفترة بلا عمليات |

---

## 6) الأوامر المتاحة

| الأمر | الوظيفة |
|---|---|
| `npm run build` | بناء المكتبات + الواجهة |
| `npm run typecheck` | فحص الأنواع في كل الحزم |
| `npm run dev` | خادم + واجهة في وضع التطوير (Hot reload) |
| `npm run seed` | بذر بيانات تجريبية |
| `npm run start:desktop` | تشغيل تطبيق Electron |
| `npm run dist:win` | إنتاج مثبّت ويندوز (NSIS) |
| `npm test` | تشغيل كل الاختبارات على مجلد بيانات مؤقت معزول |
| `node tests/ui.smoke.js` | اختبار تحميل كل شاشات الواجهة (21 شاشة) |
| `node tests/report.render.js` | اختبار محرك التقارير والترقيم (14 حالة) |
| `node tests/api.integration.js` | اختبار تكامل شامل على تثبيت جديد (93 فحصاً) |

---

<div align="center" dir="rtl">

**طور حصرياً لسيما للطباعة**
**كافة الحقوق محفوظة**

</div>
