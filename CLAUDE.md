# Order-Preview — معاينة الطلب (`order-preview-worker`)

**الإصدار:** Worker `1.2.0` (`TOOL_VERSION` في `index.js`) · الواجهة `v1.0.0` (`index.html`)
**الأداة:** قراءة بس — الموظف بيكتب رقم الطلب، والـ Worker بيجيب تفاصيله من شوبيفاي (الحالة · العميل ·
العنوان · المنتجات · الشحنات · ميتافيلدات `manual_status`/`status_2_r_e`/`zone`/`courier`).
**صفر كتابة على شوبيفاي.** الكتابة الوحيدة في D1 صفوف `login`/`logout`.

## الروابط

```
الـ Worker : https://order-preview-worker.ecommoda-dev.workers.dev
اسم الـ Worker في الداشبورد: order-preview-worker     ← لازم يطابق name في wrangler.toml
```

## الـ Endpoints

| `?action=` | بيعمل إيه |
|---|---|
| `check_employee` · `register_pin` · `verify_employee` · `log_logout` · `get_employees` | الدخول (كتلة `auth-endpoints.md`) |
| `get_config` | النسخة — مصدر حارس `MIN_WORKER_VERSION` في الواجهة |
| `diag` | الصلاحيات (`read_orders` · `read_all_orders`) + `shopifyApp` + `shopifyApiVersion` (المطلوب · الفعلي) + `throttleStatus` + `actualQueryCost` — **كائن مش مصفوفة** (شكل قديم متساب؛ السطر الفاشل بيبدأ بـ`FAILED:`) |
| `get_logs` | السجل — `limit` (١–١٠٠ · الافتراضي ١٠٠) · `offset` · `employee` · `type` · `search` · `sortBy`/`sortDir` (قايمة مقفولة `LOG_SORT_COLUMNS` — أي قيمة تانية = `timestamp DESC`) |
| `lookup_order` | POST `{ orderNumber }` — بحث بالاسم والتأكد من التطابق الحرفي قبل التفاصيل |

## D1

```
tool : order_preview
type : login · logout        ← بس (log-values.json + LOG_REGISTRY في index.js — يتحدّثوا مع بعض)
```

## بصمة المهارات

| المهارة | الإصدار وقت آخر تعديل |
|---|---|
| ecommoda-worker-builder | v4.6.1 |
| ecommoda-constants | v6.5.0 (§1 API Version فقط — باقي البنود ماتراجعتش) |
| shopify-graphql-helper | v3.4.0 (بنود ترقية 2026-10 فقط §1B — باقي البنود ماتراجعتش) |

## الفحص

```bash
node --check index.js
node check-log-values.mjs    # لازم exit 0 قبل أي تسليم (CHECK_VERSION = 'v3.2')
```
⚠️ مفيش اختبارات آلية في الريبو. ما اتجرّبش على D1 ولا شوبيفاي حقيقيين — `?action=diag` بعد النشر هو الفحص الفعلي.

آخر تحديث: 28-12-2026 — v1.2.0 (`worker-builder` v4.6.1: حارس `WORKER_SECRET` الغايب · الطبقة ٥ في `writeLog` · `get_logs` بـ`parseInt` محروس و`sortBy`/`sortDir` · `diag` بسطرين التطبيق والإصدار و`queryCost` · ثابت `SHOPIFY_API_VERSION` واحد · `check-log-values.mjs` v3.2). السابق: 27-12-2026 — v1.1.0 (ترقية Shopify Admin API 2026-01 → 2026-10).
