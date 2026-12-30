# الخطة الشاملة لتطبيق TechnoLabs (`technolabs.online`)
## المراجعة الأمنية الكاملة، خطة إغلاق الثغرات، ومعمارية التحويل إلى تطبيق iOS أصلي (Native)

**تاريخ الإعداد:** 2026-12-30  
**الإصدار المفحوص:** `technolabs-online` v3.5.0 (Legacy Clinical Suite V10.0 Pro)  
**المصدر المستورد:** `Jemo1417/lab-inventory-last` (يضم ملفات Google AI Studio: `metadata.json`, `firebase-applet-config.json`, `firebase-blueprint.json`, `firestore.rules` + إصدار Google Antigravity: `ANTIGRAVITY_HANDOFF.md`)

---

## 1. ملخص الوضع الحالي وصحة المشروع (Current State & Health Audit)

### 1.1 نتائج الفحص الآلي والبناء
| الفحص | النتيجة | التفاصيل |
|---|---|---|
| TypeScript (`npm run lint`) | **نجح (0 أخطاء)** | `tsc --noEmit` سليم بالكامل |
| الاختبارات (`npm test`) | **264 / 265 نجح** | الفشل الوحيد في `server/cloudflare.test.ts:90` بسبب استثناء ملفات `.github/workflows/{ci,deploy-cloudflare}.yml` مؤقتاً أثناء الجلب التلقائي |
| فحص Cloudflare (`npm run cf:verify`) | **15 / 17 نجح** | نفس البندين المتعلقين بملفي GitHub Actions فقط |
| البناء الإنتاجي (`npm run build`) | **نجح (909ms)** | الحزمة الرئيسية ضخمة (`1,648.54 kB` / `480 kB gzip`)، والـ PWA يُخزّن **13.3 MB** مسبقاً (71 ملفاً) |
| فحص الحزم (`npm audit --omit=dev`) | **4 ثغرات متوسطة** | `esbuild <= 0.24.2` عبر `drizzle-kit` (علماً أن `drizzle-kit` و `eslint` و `@vitejs/plugin-react` موضوعة خطأً في `dependencies` بدل `devDependencies`) |

### 1.2 التشخيص المعماري الحرج
1. **انقسام معماري حاد (62% من المنطق السريري محبوس داخل HTML قديم):**
   - واجهة React الحديثة (`src/`): **35,011 سطر كود** (29 مكوّناً + 37 مكتبة).
   - التطبيقات القديمة المضمّنة (`public/technolabs/`): **34,687 سطر كود** (منها `public/technolabs/index.html` وحده **18,685 سطراً / 1.024 MB**!) + **17.3 MB** ملفات WASM/OCR (`Tesseract` 16 MB + `ZXing` 1.28 MB).
   - **تداخل Iframes ثلاثي:** غلاف React (`src/App.tsx:932`) ← يحمّل `<iframe src="/technolabs/?embedded=1">` ← وبداخله `<iframe src="/?embed=critical-trends">` (`public/technolabs/index.html:3479`) الذي يُشغّل نسخة ثانية كاملة من تطبيق React!
   - **ازدواجية في البيانات والواجهة:**
     - لوحة المخزون في React (`InventoryDashboard.tsx`) تستخدم `localStorage["technolab_inventory_v1"]` ببيانات تجريبية إنجليزية، بينما مخزون المختبر الفعلي في `public/technolabs/index.html` يستخدم `technolab_v8_ai_master` (انقسام حالة Split-Brain).
     - وجود شريطي تنقل سفليين متعارضين على الجوال (`MobileBottomNav.tsx` و `#tlMobileBottomNav` في `pro-upgrade-suite.js:2025`) وملفي Service Worker متضاربين (`/sw.js` و `/technolabs/sw.js`).
     - فتح حتى **3 اتصالات SSE متزامنة** (`/api/sync/stream`) لنفس التبويب.
2. **تشتّت الخلفية عبر 4 أنظمة غير متطابقة:**
   - `server.ts` (Express — 54+ مسار API، يحفظ في `.data/technolab-db.json`).
   - `functions/api/*` (Cloudflare Pages Functions — ينفّذ **19 مساراً فقط**؛ أكثر من 15 مساراً إدارياً يعيد `404` في الإنتاج، مع اختلافات عقود API في `/api/admin/sessions/revoke`, `/api/worker/tables`, `/api/sync/stream`, `/api/sessions/heartbeat`).
   - `worker.js` (Worker قديم v2.5 يكتب مباشرة في KV/D1 دون أي حماية أو فلترة).
   - `src/db/*` و `src/middleware/auth.ts` (كود ميت غير مستورد في أي مسار، وقاعدة PostgreSQL مضبوطة بـ `ssl: false`).

---

## 2. سجل الثغرات الأمنية الكامل (Security Vulnerability Register)

> تم فحص جميع ملفات الخادم و Cloudflare Functions و Firestore Rules و Google Workspace والواجهة الأمامية والملفات المضمّنة في `public/technolabs/`.

### 2.1 الثغرات الحرجة — P0 (Critical — يجب إغلاقها فوراً قبل أي تشغيل أو تطوير iOS)

| # | الثغرة | المواقع المؤكدة | الأثر والاستغلال | الحل الإلزامي |
|---|---|---|---|---|
| **C-01** | **كشف قاعدة البيانات كاملة وكلمات المرور بنص صريح دون مصادقة** | `server.ts:193-227`, `functions/api/worker.ts:81-165`, `worker.js:24-46`, `server/adminTurboCore.ts:461-485` | `GET /api/worker` مفتوح لأي زائر مع `CORS: *` ويُرجع `master_state` كاملاً شاملاً `staffPasswords` (وكلمة مرور المدير `32726`) و `deletedArchive._savedPassword` ونتائج المرضى الحرجة وبيانات الموظفين → **استيلاء كامل وفوري على لوحة المدير خلال ثانية واحدة**. | فصل كلمات المرور نهائياً عن `master_state`، تشفيرها بـ **Argon2id / scrypt** مع Salt فريد لكل مستخدم في جدول/مخزن خادمي مغلق، وفرض مصادقة إلزامية على `GET /api/worker` وإزالة حقول الأسرار من كل الردود والنسخ الاحتياطية. |
| **C-02** | **كلمة مرور مدير ثابتة (`admin0000`) ومصادقة على جهة العميل فقط** | `public/technolabs/index.html:5522,5570,5718-5721,12194-12257`, `server/adminTurboCore.ts:3-6`, `functions/api/_governance.ts:29-31`, `src/App.tsx:78-94` | كلمة مرور المدير الافتراضية `admin0000` مكتوبة صراحةً في HTML والخادم، وكلمة مرور كل موظف هي رقمه الوظيفي المنشور في نفس الملف، والتحقق يتم في المتصفح مع منح صلاحيات المدير من `sessionStorage`. | إزالة `admin0000` تماماً، إنشاء `/api/auth/login` خادمي حصري يُصدر جلسة `HttpOnly; Secure; SameSite=Strict` (أو JWT قصير العمر لـ iOS)، وإلزام تغيير كلمة المرور عند أول دخول. |
| **C-03** | **تجاوز كامل للمصادقة على نقاط التعديل والتخريب (`POST /api/worker*`)** | `server.ts:1104-1492`, `functions/api/worker.ts:624-748`, `functions/api/worker/delta.ts:14-69`, `functions/api/inventory/sync-queue.ts:25-138`, `worker.js:144-158` | أي مهاجم يرسل `POST /api/worker/delta` أو يزوّر `X-Actor-Emp-Id: 32726` أو يرسل `_explicitPasswordResetEmpId` يستطيع تغيير كلمة مرور المدير، تعديل رقم جوال استرداد OTP، تعطيل الحوكمة، أو تزوير المخزون وسجل النتائج الحرجة والتدقيق. | فرض مصادقة خادمية على جميع عمليات الكتابة، استخراج هوية المستخدم من الجلسة الموقّعة فقط، منع تعديل الحقول الحساسة (`staff`, `accessGovernance`, `adminControls`, `auditLogs`) إلا عبر نقاط مدير محمية، وحذف `worker.js` القديم. |
| **C-04** | **179 نقطة حقن HTML/DOM XSS (بما فيها حقن عبر ردود الذكاء الاصطناعي)** | `public/technolabs/index.html:7749,10237,13749,17803` (130 نقطة)، `pro-upgrade-suite.js` (27)، `lot_verification_app_v2.5.html` (9)، `lab_quality_kpi_system_v3.5.html` (8)، `bridge.js` (3)، `lot-verification-rows.js` (2) | حقن رد Gemini مباشرة في `box.innerHTML` (`index.html:13749`)، وحقن بيانات الباركود/المخزون والنتائج الحرجة و `document.write` دون ترميز → تنفيذ جافاسكربت خبيث وسرقة جلسة المدير وتنفيذ إجراءات إدارية. | استبدال `innerHTML`/`document.write` بـ `textContent` أو DOM آمن مع دالة ترميز صارمة، والانتقال الكامل لـ React/SwiftUI للتخلص من الملفات القديمة نهائياً. |
| **C-05** | **نقاط تحكم Cloudflare و DevOps وتصدير الكود المصدري مفتوحة دون مصادقة** | `server.ts:1651-1903`, `server/cloudflare.ts:246-1580`, `server/projectBundle.ts:242-344`, `src/components/DevOpsPanel.tsx`, `src/components/AdminReportsWorkspace.tsx` | أي شخص على الإنترنت يستطيع حذف سجلات DNS لـ `technolabs.online` (`DELETE /api/cloudflare/dns/:id`)، خفض `security_level`، تشغيل `POST /api/cloudflare/deploy`، تعديل `wrangler.toml` على القرص، أو تحميل كامل كود المستودع عبر `GET /api/devops/export-zip` (مع DoS متزامن). | إزالة نقاط إدارة البنية وتصدير ZIP من بيئة الإنتاج بالكامل (حصرها في CI/CD)، أو إغلاقها خلف مصادقة مدير صارمة + MFA + قوائم بيضاء ثابتة، مع إغلاق تبويب `AdminReportsWorkspace` خادمياً. |
| **C-06** | **ثغرات `postMessage` والثقة العشوائية بنطاقات `*.pages.dev` و `*.run.app`** | `src/App.tsx:440-645`, `src/lib/deploymentBlueprint.ts:59-79`, `public/technolabs/bridge.js:29-39,134` | قبول `event.origin` الفارغ، عدم التحقق من `event.source` قبل إرسال Firebase ID Token أو حفظ `adminToken`، استخدام `"*"` في `bridge.js:35`، وقبول أي تطبيق خارجي على `*.pages.dev` أو `*.run.app` كمصدر OAuth موثوق. | فرض `event.origin === window.location.origin` و `event.source === expectedFrame`، منع تمرير أي توكنات عبر `postMessage`، وحصر `isTrustedOAuthOrigin` في نفس النطاق HTTPS فقط. |
| **C-07** | **ربط بيئة المعاينة (`preview`) مباشرة بقواعد بيانات الإنتاج الحية** | `wrangler.toml:37-45, 80-88, 106-114` | `[env.preview]` مرتبط بنفس `TECHNOLAB_KV` و `DB` (`technolabs_db`) الخاصة بالإنتاج؛ أي فرع تجريبي أو Pull Request يقرأ ويعدّل بيانات المستشفى الحية! | إنشاء مساحات KV و D1 مستقلة تماماً لبيئة `preview` و `staging` وفصلها عن الإنتاج فوراً. |
| **C-08** | **تسريب بيانات شخصية حقيقية لـ 17 موظفاً بالمستشفى في HTML العام (مخالفة PDPL)** | `public/technolabs/index.html:5388-5405`, `AdminCommandCenter.tsx:107-112`, `wrangler.toml:53-103` | أسماء 17 موظفاً كاملة، أرقامهم الوظيفية، جوالاتهم السعودية `05xxxxxxxx`، إيميلاتهم الشخصية، وتواريخ تعيينهم مضمّنة للعموم في ملفات الواجهة دون تسجيل دخول. | إزالة كل البيانات الحقيقية من الكود المصدري وتاريخ Git (وتبديل كلمات المرور)، وتحميل بيانات الموظفين من الخادم فقط بعد المصادقة وفق الصلاحية. |

---

### 2.2 الثغرات عالية الخطورة — P1 (High)

| # | الثغرة | المواقع المؤكدة | الحل الإلزامي |
|---|---|---|---|
| **H-01** | **سياسة CORS مفتوحة للجميع (`*`) على جميع Cloudflare Functions بما فيها `/api/admin/*`** | `functions/api/_governance.ts:22-26`, `functions/api/worker.ts:19-24`, `chat.ts`, `whatsapp`, `worker.js` | استبدال `*` بقائمة نطاقات مسموحة صريحة (`https://technolabs.online`, `https://www.technolabs.online`) مع `Vary: Origin`. |
| **H-02** | **غياب `CSP` و `X-Frame-Options` + تخزين `adminToken` في `sessionStorage` + كسر `geolocation=()`** | `public/_headers:1-8`, `server.ts:124-190`, `src/App.tsx:96,470,1027` | إضافة `Content-Security-Policy` صارمة مع `frame-ancestors 'self'` و `X-Frame-Options: SAMEORIGIN` و `Cache-Control: no-store` لـ `/api/*` في `_headers` و `server.ts`، نقل التوكن إلى `HttpOnly` Cookie، وتعديل `geolocation=(self)`. |
| **H-03** | **استغلال غير مصادق لبوابة WhatsApp وتحويل رقم التنبيهات وكشف السجلات/PHI** | `server.ts:1505-1571`, `functions/api/whatsapp/[[route]].ts:189-301` | حماية كل مسارات WhatsApp بالمصادقة (تغيير الرقم والسجلات للمدير فقط)، تحديد سقف للمستلمين من دليل الموظفين المعتمد فقط، وتنقية `apiResponse` من أي أسرار. |
| **H-04** | **وكيل Gemini AI غير مصادق بدون Rate Limit + حقن System Instructions** | `server.ts:1589-1630`, `functions/api/chat.ts:44-152`, `functions/api/worker.ts:171-622`, `server/gemini.ts:169-174` | اشتراط المصادقة + Rate Limiting صارم + حدود لحجم الصور والنصوص، عدم دمج `liveContext`/`promptText` داخل `systemInstruction`، وعدم تمرير أسماء/أرقام ملفات المرضى إلى Gemini (توافق PDPL). |
| **H-05** | **نقاط البريد الإلكتروني غير مصادقة + Stored HTML/XSS Injection وكشف بيانات مرضى** | `server.ts:1573-1587`, `server/emailDispatcher.ts:27-166` | اشتراط المصادقة، ترميز كل الحقول داخل `formatLabEmailHtml()` عبر `escapeHtml()`، وحصر السجلات في المدير. |
| **H-06** | **ثغرة SSRF غير مصادقة عبر DNS Rebinding وتجاوز IPv6 + قبول شهادات TLS مزورة** | `server.ts:1658-1669`, `server/domainVerify.ts:15-53,199-280,328-378` | حصر الفحص في المدير وعلى نطاقات مملوكة فقط، فحص جميع نطاقات IPv4/IPv6 بالتمثيل الرقمي الكامل مع تثبيت الـ IP المفحوص في الاتصال (IP Pinning)، واشتراط `socket.authorized === true`. |
| **H-07** | **فشل إدارة جلسات المدير، غياب Rate Limiting، سر توقيع مؤقت، وخطأ يطرد كل الجلسات** | `server.ts:323-386,709,1041`, `functions/api/_governance.ts:346-399`, `functions/api/admin/[[route]].ts:35-58,132` | إلزام وجود `ADMIN_SESSION_SECRET` (≥32 بايت) وفشل التشغيل عند غيابه، إضافة Rate Limit/Lockout لـ `/api/admin/auth` وسياسة كلمة مرور ≥12 خانة، ربط التوكن بـ `tokenVersion`/`jti` لإبطاله فور تغيير كلمة المرور أو الطرد، وتوحيد `emp_id` vs `targetEmpId`. |
| **H-08** | **ثغرات Firestore Rules & Auth: حذف الملاحظات المؤرشفة، اختبارات Regex وهمية، ومدير Gmail ثابت** | `firestore.rules:22,108,117,159,188,195,226`, `firestore.rules.test.ts`, `src/middleware/auth.ts`, `src/lib/firebaseDb.ts:88-98` | منع حذف `lab_notes` المؤرشفة لغير المدير في `firestore.rules:188`، استبدال Regex Tests بـ `@firebase/rules-unit-testing` على Firestore Emulator، الانتقال إلى Firebase Auth Custom Claims (`admin == true`) بدل Gmail الثابت، حذف فحص `/test/connection`، وتفعيل `verifyIdToken(token, true)` + `email_verified`. |
| **H-09** | **مشاركة النسخ الاحتياطية على Google Drive للعموم (`type: "anyone"`) افتراضياً** | `src/components/GoogleDriveVault.tsx:119,599,681`, `src/components/AntigravityDrivePanel.tsx:58,226` | تغيير الوضع الافتراضي إلى `"user"` (بريد محدد فقط) ومنع المشاركة العامة `"anyone"` نهائياً على النسخ الاحتياطية JSON وملفات CSV والتقارير السريرية PDF. |
| **H-10** | **13 صلاحية Google OAuth مفرطة دفعة واحدة دون Revocation + ثغرات GitHub OAuth** | `src/lib/googleDrive.ts:19-33,93-96`, `src/lib/googleWorkspaceApi.ts:21-51`, `server/githubAuth.ts:36-76,152-174` | تطبيق **Incremental Authorization** (طلب الصلاحية عند استخدام الميزة فقط)، إلغاء التوكن عند الخروج عبر `oauth2.googleapis.com/revoke`، تصحيح نص الخصوصية في `GoogleDriveVault.tsx:522`، وتأمين GitHub OAuth (`SameSite=Lax/Strict` + تقليل الصلاحيات + إلغاء التوكن + منع Host Header Injection). |
| **H-11** | **حقن معادلات CSV / Google Sheets (CWE-1236) في 5 مسارات تصدير** | `AdminCommandCenter.tsx:881`, `GoogleDriveVault.tsx:47`, `annualReport.ts:206`, `adminTurboCore.ts:624`, `googleWorkspaceApi.ts:105` | توحيد دالة `sanitizeSpreadsheetCell()` لوضع `'` قبل `[=+\-@\t\r]` في جميع صادرات CSV، وتغيير `valueInputOption` إلى `RAW` في `createLabSpreadsheet`. |

---

### 2.3 الثغرات المتوسطة والمنخفضة — P2 / P3 (Medium & Low)

1. **تزوير الصلاحيات عبر معامل `?role=` (`functions/api/governance/effective.ts:13-22`):** المعامل في رابط URL يتجاوز الدور المسجل في قاعدة البيانات؛ يجب اشتقاق الدور من الجلسة الموثقة فقط.
2. **ثغرات استرداد كلمة مرور المدير (`server.ts:389-606`, `adminPasswordRecovery.ts`):** تخزين OTP وعداد المحاولات بالذاكرة فقط، كشف `hasActiveOtp` دون مصادقة، فحص رقم الجوال قبل Rate Limiting، وعدم تفعيل `checkRevoked: true` على توكن Firebase.
3. **Timing Side-Channel (`_governance.ts:358`, `adminPasswordRecovery.ts:46`, `adminTurboCore.ts:481`):** إرجاع `false` فور اختلاف طول كلمة المرور قبل المقارنة الثابتة؛ الحل: مقارنة نواتج Hashing ثابتة الطول.
4. **إرسال `GEMINI_API_KEY` في Query String (`functions/api/worker.ts:448`, `chat.ts:95`, `admin/[[route]].ts:183`):** نقله إلى ترويسة `x-goog-api-key`.
5. **حقن ترويسات MIME (`src/lib/gmailMailer.ts:116-175`) وحقن استعلام Drive (`src/lib/googleDrive.ts:156`) وروابط غير مفحوصة (`GoogleWorkspaceHub.tsx:837`) + Regex `*.google.com` واسع (`firestore.rules:96`):** تشديد التحقق من العناوين والنطاقات المسموحة حصراً (`docs|drive|calendar|tasks|sheets|slides|forms`).
6. **أختام تحقق غير تشفيرية (`annualReport.ts:62`, `adminReports.ts:710`, `qualityReportPdf.ts:173`):** تستخدم FNV-1a وتُعرض كـ "SHA-256"؛ يجب استبدالها بـ `SHA-256` / `HMAC-SHA256` حقيقي على كامل بايتات التقرير.
7. **غياب `path.sep` في `server.ts:1936`، وفقدان التحديثات المتزامنة (Race Conditions) وابتلاع أخطاء D1 بصمت في `functions/api/worker.ts:703-727`، و 4 ثغرات `esbuild` في `drizzle-kit`، وكشف PII في رسائل أخطاء `firebaseDb.ts:65-86`، وموارد CDN بلا SRI (`font-awesome` في ملفات HTML القديمة)، وغياب `Firebase App Check`، وتخزين سجل البريد المرسل في `localStorage` المشترك.**
8. **التحقق النظيف (Verified Clean):** جميع استعلامات SQL في Cloudflare D1 تستخدم `.bind(?1, ...)` بشكل آمن (لا توجد ثغرة SQL Injection).

---

## 3. خطة إغلاق الثغرات وتجهيز الخلفية الموحدة (API v2)

### المرحلة 0 — الإغلاق الإسعافي للثغرات الحرجة (3 إلى 5 أيام)
1. **تطهير الأسرار وبيانات الموظفين:** إزالة `admin0000` و `ALL_STAFF_DEFAULT` وأرقام الجوالات/الإيميلات الشخصية من `public/technolabs/index.html`, `src/`, `server/`, `wrangler.toml` وتدوير جميع المفاتيح وكلمات المرور.
2. **عزل الإنتاج وحذف الكود الخطر:** إنشاء KV و D1 خاصين لـ `[env.preview]` في `wrangler.toml`، حذف `worker.js` القديم، وتعطيل `/api/cloudflare/*` و `/api/devops/export-zip` و `/api/domain/verify` في بيئة الإنتاج.
3. **إغلاق فوري للثقوب المفتوحة:** فرض مصادقة على `/api/worker*`, `/api/inventory/*`, `/api/whatsapp/*`, `/api/email/*`, `/api/chat`, `/api/governance/*`, `/api/sessions/*`، وإزالة `staffPasswords` نهائياً من `master_state`.
4. **إصلاح `public/_headers` و `postMessage` و Firestore:** إضافة `CSP` و `X-Frame-Options: SAMEORIGIN` و `Cache-Control: no-store` لـ `/api/*`، وتصحيح `geolocation=(self)`، وإغلاق `allow delete` على `lab_notes` المؤرشفة، وتشديد فحص `event.origin` و `event.source`.

### المرحلة 1 — التحصين الشامل وتوحيد الخادم (1 إلى 2 أسبوع)
1. **نظام مصادقة موحد (Unified Auth):**
   - تشفير كلمات المرور بـ **scrypt / Argon2id** داخل جدول D1 مستقل (`staff_credentials`).
   - للويب: جلسات `HttpOnly; Secure; SameSite=Strict`.
   - لتطبيق iOS الأصلي: Access Token (JWT قصير العمر 15 دقيقة) + Refresh Token دوّار (Rotating) مخزن في D1 مع `tokenVersion` لإبطال فوري عند الطرد أو تغيير كلمة المرور، مع دعم **Sign in with Apple** (أو SSO المستشفى).
2. **توحيد الحزمة المشتركة (`shared/`):** مشاركة قواعد الحوكمة، التحقق، GS1، Westgard، CLIA 2024 TEa، وعقود الـ API بين `server.ts` و `functions/api/*` لإزالة التشتت بين 19 مساراً و 54 مساراً.
3. **تطهير جميع نقاط الإدخال والتصدير:** إغلاق نقاط XSS في `public/technolabs/` و `emailDispatcher.ts`، حماية 5 صادرات CSV/Sheets من Formula Injection، تشديد SSRF/MIME/Drive، تفعيل Incremental OAuth ومنع مشاركة `"anyone"` على Drive، واستبدال اختبارات Firestore Regex باختبارات Emulator حقيقية.
4. **تنقية بيانات المرضى قبل الذكاء الاصطناعي (PDPL):** إضافة طبقة Redaction خادمية تُزيل اسم المريض ورقم الملف الطبي (MRN) وأرقام الهواتف قبل إرسال أي سياق إلى Gemini API.

### المرحلة 2 — بناء طبقة API v2 المصممة لتطبيق iOS الأصلي (2 أسبوع)
استبدال نموذج المزامنة بملف JSON واحد ضخم (`master_state`) بـ **REST API v2 موثّق بـ OpenAPI 3.1** مبني فوق جداول Cloudflare D1 علائقية مع **Optimistic Concurrency (`version` / `ETag`)**:
- `POST /api/v2/auth/login`, `/refresh`, `/logout`, `/apple`, `/biometric-challenge`
- `GET/POST/PATCH /api/v2/inventory` + `POST /api/v2/inventory/scan-vision` (Gemini Vision محمي ومقنّن)
- `GET/POST/PATCH /api/v2/critical-results` (مع تسجيل `readBackAt`, `readBackBy`, `slaSeconds`)
- `GET/POST /api/v2/cold-chain/fridges` & `/readings`
- `GET/POST /api/v2/lot-verifications` (حفظ نتائج التحقق مع التوقيع الإلكتروني والتشفير SHA-256)
- `GET/POST /api/v2/quality/kpis`, `/capa`, `/devices/qc`
- `GET/POST /api/v2/blood-bank/units` & `/shifts/handovers`
- `POST /api/v2/devices/apns-token` + **Cloudflare Worker لـ APNs** (لإرسال تنبيهات فورية للنتائج الحرجة، انحراف الثلاجات، ونقص المخزون `<= 1`).
- `GET /api/v2/sync/changes?since=<cursor>` (مزامنة تفاضلية سريعة بدون تحميل كامل قاعدة البيانات).

---

## 4. خطة تحويل التطبيق إلى Native لنظام iOS

### 4.1 القرار المعماري: لماذا **Pure Native SwiftUI** وليس Capacitor/WebView؟

| المعيار | Pure Native SwiftUI (iOS 17+) — **موصى به** | React Native | Capacitor / WKWebView — **مرفوض** |
|---|---|---|---|
| **قبول Apple App Store (Guideline 4.2)** | **ممتاز** — تطبيق أصلي بالكامل متوافق مع Apple HIG | جيد (لكن يتطلب إعادة كتابة 34.7k سطر HTML) | **مخاطرة رفض شبه مؤكدة** (تغليف موقع/PWA مع Iframes ينتهك 4.2 و 2.5.2) |
| **الأمان وعزل الثغرات** | **أعلى مستوى** — التخلص الكامل من 179 نقطة XSS ومن WebView | عالٍ (بعد إزالة الـ HTML القديم) | **خطير جداً** — إبقاء 179 نقطة XSS داخل WebView موصول بصلاحيات Native |
| **مسح الباركود GS1 و OCR** | **الأفضل عالمياً:** `VisionKit` (`DataScannerViewController`) + `AVFoundation` (Torch + Macro AF) + `Vision` OCR على Neural Engine (<100ms، **0 MB** بدل 16 MB Tesseract WASM!) | جيد عبر `react-native-vision-camera` (صيانة إضافات) | **ضعيف:** `WKWebView` لا يدعم `torch`/`focusMode`/`vibrate` بشكل موثوق، و 16 MB WASM تسبب انهيار Jetsam |
| **العمل دون إنترنت (Offline-First)** | **صلب وسريري:** `SwiftData` / `SQLite (GRDB)` + تشفير عتادي `NSFileProtectionComplete` + `BGProcessingTask` (لا يتأثر بـ ITP) | جيد (`SQLite` / `WatermelonDB`) | **هش:** Safari/WebKit ITP قد يمسح `localStorage`/IndexedDB بعد 7 أيام |
| **التنبيهات السريرية الحرجة** | **APNs أصلي** + Time-Sensitive + Critical Alerts + زر Read-Back من شاشة القفل و Apple Watch | جيد عبر إضافة APNs | لا يعمل في الخلفية بالوضع الحالي |
| **الطباعة والتقارير والخرائط** | `PDFKit` عربي متجهي + `AirPrint` + **Zebra Link-OS BLE** للملصقات 50×30mm + `MapKit` مجاني + `Swift Charts` | يتطلب عدة مكتبات جسرية | `window.print()` و `window.open` مكسورة داخل Iframe؛ تقارير Canvas غير قابلة للبحث |

> **ملاحظة:** حتى لو اخترت React Native أو Capacitor، ستحتاج لإعادة كتابة 62% من التطبيق (`public/technolabs/`) لإزالة الـ Iframes وثغرات XSS. لذلك فإن بناء **تطبيق SwiftUI أصلي** يمنح أفضل أداء سريري، أماناً عتادياً، وتوافقاً كاملاً مع iPhone و iPad في بيئة المستشفى. (إذا كانت الأولوية المستقبلية إطلاق Android بنفس الوقت، يمكن إعادة استخدام نفس `API v2` ونفس مواصفات المنطق السريري لبناء عميل Android لاحقاً أو اختيار React Native).

### 4.2 البنية المعمارية المقترحة لتطبيق iOS (`TechnoLabs-iOS`)

- **النظام المستهدف:** iOS 17.0+ / iPadOS 17.0+ (دعم كامل للآيباد بواجهة `NavigationSplitView` لمحطات المختبر والآيفون بـ `TabView` للمناوبات).
- **اللغة والواجهة:** Swift 6 (Strict Concurrency) + SwiftUI + `@Observable` + **RTL-First Arabic** عبر Xcode String Catalogs (`.xcstrings`) مع دعم الإنجليزية وتوحيد الأرقام العربية/الإنجليزية.
- **هيكل الحزم البرمجية (Modular Swift Packages):**
  ```text
  TechnoLabs-iOS/
  ├── App/                          # نقطة الدخول، التنقل، APNs Delegate، Face ID Lock
  ├── Packages/
  │   ├── TechnoLabsCore/           # Keychain، Biometrics، التشفير، Logger خالٍ من PII
  │   ├── TechnoLabsDomain/         # نماذج البيانات + محركات سريرية 100% مختبرة:
  │   │                             # GS1Parser, WestgardEngine, CLIA2024TEa (111 analytes),
  │   │                             # FEFORanking, KPIThresholds, BurnRateForecast
  │   ├── TechnoLabsNetwork/        # عميل API v2 (URLSession + Auth Interceptor + Certificate Pinning اختياري)
  │   ├── TechnoLabsStorage/        # SwiftData / GRDB SQLite (NSFileProtectionComplete) + Outbox Sync Engine
  │   ├── TechnoLabsScanner/        # VisionKit DataScanner + AVFoundation Torch/Macro + Vision OCR + CoreHaptics
  │   ├── TechnoLabsReporting/      # UIGraphicsPDFRenderer (عربي RTL متجهي) + AirPrint + Zebra ZPL BLE
  │   └── Features/
  │       ├── AuthFeature/          # تسجيل دخول آمن + Face ID / Touch ID + Sign in with Apple
  │       ├── InventoryFeature/     # المخزون، تنبيهات <=1، FEFO، مسح فوري، بطاقات القفازات 44pt+
  │       ├── CriticalResultsFeature/ # النتائج الحرجة + مؤقت SLA 15 دقيقة + Read-Back
  │       ├── ColdChainFeature/     # ثلاجات 2-8°C وفريزر -30°C + Swift Charts + تنبيهات الانحراف
  │       ├── LotVerificationFeature/ # التحقق Lot-to-Lot (111 فحص CLIA 2024) + توقيع Face ID + SHA-256
  │       ├── QualityKPIsFeature/   # مؤشرات الجودة، Westgard QC، الأجهزة، CAPA، EQA/PT
  │       ├── BloodBankFeature/     # بنك الدم (ABO/Rh، التطابق، الصلاحية)
  │       ├── ShiftsAndPoliciesFeature/ # المناوبات، التسليم بالكاميرا، سياسات CBAHI/CAP/AABB
  │       ├── AiAssistantFeature/   # مساعد ذكي محمي + Apple Speech (ar-SA) على الجهاز
  │       ├── LabNetworkFeature/    # MapKit فروع المختبر ومسارات النقل (بدل Google Maps)
  │       └── AdminGovernanceFeature/ # لوحة المدير، الجلسات النشطة، البث، سجل التدقيق
  ```

### 4.3 التكاملات الأصلية الحاسمة على iOS
1. **المسح والذكاء البصري الهجين (Hybrid On-Device + Cloud Vision):**
   - **الطبقة 1 (<50ms، بدون إنترنت):** `VisionKit` (`DataScannerViewController`) لقراءة GS1-128 / DataMatrix 2D / QR / Code128 + تشغيل الفلاش العتادي (`AVCaptureDevice.torchMode`) + التركيز القريب (Macro) + اهتزاز `CoreHaptics`.
   - **الطبقة 2 (<100ms، بدون إنترنت):** `VNRecognizeTextRequest` (Apple Vision على Neural Engine) لقراءة LOT و EXP و REF من ملصقات العبوات محلياً بدون 16 MB WASM.
   - **الطبقة 3 (اختيارية عند التعقيد):** إرسال صورة مقصوصة مضغوطة إلى `/api/v2/inventory/scan-vision` (Gemini Vision) للعبوات المنحنية أو رموز ISO 15223-1 المعقدة.
2. **المزامنة غير المتصلة (Offline-First Clinical Reliability):**
   - جميع عمليات الصرف، التحقق، وتسجيل درجات الحرارة تُكتب محلياً أولاً في قاعدة بيانات مشفرة عتادياً (`NSFileProtectionComplete`) مع جدول Outbox غير محدود (علاج حد الـ 25 عنصراً في `bridge.js:26`).
   - مزامنة خلفية عبر `URLSessionConfiguration.background` و `BGProcessingTask` و `NWPathMonitor` مع حل تعارضات ذكي عبر أرقام النسخ (`version`).
3. **التنبيهات السريرية عبر APNs:**
   - تفعيل **Time Sensitive Notifications** لتجاوز وضع التركيز (Focus Mode) عند تسجيل نتيجة حرجة أو انحراف درجة حرارة ثلاجة بنك الدم.
   - التقديم على **Critical Alerts Entitlement** من Apple إذا رغب المستشفى بتجاوز زر الصامت للحالات الحرجة.
   - دعم أزرار تفاعلية على شاشة القفل (`تأكيد Read-Back` / `فتح النتيجة`).
4. **التوزيع والامتثال (App Store / ABM / PDPL / CBAHI):**
   - **التوزيع الموصى به:** **Apple Business Manager (ABM) — Custom Apps** لتوزيع التطبيق بشكل خاص وآمن على أجهزة آيفون وآيباد منسوبي مستشفى حياة أبها (أو عبر MDM)، مع إمكانية النشر في App Store العام لاحقاً بشرط توفير **Sign in with Apple (Guideline 4.8)** وحساب اختبار ببيانات وهمية للمراجعين.
   - تضمين `PrivacyInfo.xcprivacy` وأذونات `Info.plist` الواضحة (`NSCameraUsageDescription`, `NSFaceIDUsageDescription`, `NSSpeechRecognitionUsageDescription`, `NSMicrophoneUsageDescription`, `NSLocationWhenInUseUsageDescription`, `NSBluetoothAlwaysUsageDescription` لطابعات Zebra).
   - مراجعة **نظام حماية البيانات الشخصية السعودي (PDPL)** خاصة فيما يتعلق بنقل البيانات عبر الحدود (Cloudflare / Google Cloud / Firebase) وإزالة أي بيانات تعريفية للمرضى قبل استدعاء نماذج الذكاء الاصطناعي.

---

## 5. خارطة الطريق التنفيذية (End-to-End Roadmap)

| المرحلة | المدة التقديرية | المخرجات الرئيسية (Deliverables) | معايير القبول (Exit Criteria) |
|---|---|---|---|
| **المرحلة 0: إغلاق الثغرات الحرجة (P0)** | 3 – 5 أيام | تطهير الأسرار وبيانات الموظفين، فصل `env.preview`، حذف `worker.js`، إغلاق `/api/worker*` و `/api/cloudflare/*` و `/api/devops/*`، تشفير كلمات المرور، إصلاح `CSP` و `postMessage` و `firestore.rules` | 0 نقاط حساسة غير مصادقة؛ `GET /api/worker` يعيد `401` دون جلسة؛ لا توجد كلمات مرور نصية أو بيانات موظفين في العميل |
| **المرحلة 1: التحصين وتوحيد الخادم (P1/P2)** | 1 – 2 أسبوع | نظام Auth موحد (Argon2id/scrypt + Token Revocation + Rate Limiting)، حزمة `shared/`، اختبارات Firestore Emulator حقيقية، تطهير XSS/CSV/SSRF/Drive/OAuth، وتنقية PDPL قبل Gemini | اجتياز 100% من اختبارات الأمن و Firestore Emulator؛ 0 ثغرات Critical/High؛ تصفية `npm audit` |
| **المرحلة 2: بناء API v2 + APNs Worker** | 2 أسبوع | جداول D1 علائقية، مسارات `/api/v2/*` موثقة بـ OpenAPI 3.1، مزامنة تفاضلية بالنسخ (`version`)، وخدمة دفع APNs | اختبارات تكامل كاملة لـ API v2؛ إرسال تنبيه APNs فعلي خلال < 3 ثوانٍ؛ استغناء كامل عن `master_state` blob للتطبيق المحمول |
| **المرحلة 3: iOS Native MVP (أرضية المختبر)** | 5 – 6 أسابيع | مشروع SwiftUI نظيف، Auth + Keychain + Face ID، محرك Offline SwiftData، المخزون + `DataScannerViewController`/Vision/Gemini، النتائج الحرجة + SLA + APNs Read-Back، الثلاجات، وتسليم المناوبات | تشغيل كامل دون إنترنت، مسح GS1 DataMatrix في < 0.2 ثانية، تجربة TestFlight مع فنيي المختبر |
| **المرحلة 4: الجودة والاعتماد (iOS)** | 4 – 5 أسابيع | التحقق Lot-to-Lot (111 فحص CLIA 2024)، الأجهزة و Westgard QC، بنك الدم، مؤشرات الجودة و CAPA بـ Swift Charts، تقارير PDF عربية متجهية + AirPrint + طباعة ملصقات Zebra BLE | تطابق حسابات CLIA/Westgard 100% مع الاختبارات المعتمدة؛ طباعة PDF وملصق 50×30mm بنجاح |
| **المرحلة 5: القيادة والتكامل والإطلاق** | 3 – 4 أسابيع | لوحة المدير والحوكمة، خرائط MapKit، المساعد الصوتي العربي `ar-SA`، تكامل Google Workspace المحدود عبر `ASWebAuthenticationSession`، مراجعة Privacy/PDPL، والإطلاق عبر ABM/App Store | اجتياز مراجعة Apple دون رفض 4.2/4.8؛ إطلاق النسخة الإنتاجية 4.0 على iOS و Web |

---

## 6. ملاحظات وقرارات مطلوبة قبل بدء التنفيذ (المرحلة 0)

1. **مزامنة أي تعديلات غير مرفوعة:** تم جلب الكود من مستودعك `Jemo1417/lab-inventory-last` (آخر نسخة مرفوعة بتاريخ 2026-12-07). إذا كانت لديك تعديلات أحدث ما زالت محلية داخل Google AI Studio أو Google Antigravity ولم تُرفع إلى GitHub، يُرجى رفعها/مشاركتها لدمجها قبل البدء.
2. **إعادة ملفات GitHub Actions:** تم استثناء `.github/workflows/ci.yml` و `.github/workflows/deploy-cloudflare.yml` أثناء الجلب التلقائي حفاظاً على صلاحيات سير عمل الوكيل؛ يمكن إضافتهما مباشرة من واجهة GitHub (وتفحصهما `server/cloudflare.test.ts` و `npm run cf:verify`).
3. **قرار التوزيع لـ iOS:** هل تفضل التوزيع الخاص لمستشفى حياة أبها عبر **Apple Business Manager (ABM) Custom Apps**، أم النشر العام في **App Store** (مما يُلزم تفعيل Sign in with Apple)؟
4. **قرار نطاق المنصات:** هل المستهدف **iOS / iPadOS فقط (Pure Native SwiftUI)** أم أنك تحتاج **Android** في نفس الوقت؟
5. **نقطة البداية الفورية:** هل نبدأ فوراً بتنفيذ **المرحلة 0 (إغلاق الثغرات الحرجة P0 في الخلفية والواجهة و Firestore)** هنا في هذا المستودع؟
