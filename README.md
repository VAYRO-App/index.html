# VAYRO — فايرو

نسخة ربط أولي مع Supabase.

## الملفات
- `index.html`: الواجهة.
- `app.js`: تسجيل الدخول وحفظ/قراءة رحلات العميل من Supabase.
- `styles.css`: التصميم.
- `vercel.json`: إعداد النشر.

## ما يعمل في هذه النسخة
- تسجيل الدخول بالبريد وكلمة المرور.
- إنشاء حساب عميل عبر Supabase Auth.
- إدراج الرحلة في `public.trips` باستخدام `customer_id` للمستخدم الحالي.
- قراءة رحلات العميل الحالي فقط.

## متطلبات قاعدة البيانات والصلاحيات
تعتمد النسخة على وجود جدول `profiles` بالأعمدة `id,email,full_name,country` وجدول `trips` بالأعمدة المستخدمة في `app.js`، وعلى سياسات RLS الحالية التي تسمح للمستخدم بإدراج رحلة يكون `customer_id = auth.uid()` وقراءة رحلاته.
تأكد من تفعيل تأكيد البريد/إعدادات Auth المناسبة. لا تضع مفتاح `service_role` في المتصفح.

## حدود هذه النسخة
- لا يوجد تكامل دفع إلكتروني.
- لا يوجد توزيع آلي للرحلات على السائقين؛ سياسة RLS الحالية لا تسمح بعرض الطلبات غير المعيّنة للسائقين.
- واجهة الإدارة ليست لوحة آمنة مستقلة؛ يجب اختبارها بحساب admin وسياسات الإدارة قبل استخدامها.
- لا تعتمد التعرفة التجريبية كتعرفة تشغيلية.


## PWA files added
- `manifest.json`: VAYRO app identity and store metadata.
- `service-worker.js`: app-shell caching and offline fallback for the main page.
- `icons/`: 192px, 512px, and maskable app icons.

After uploading all files to the repository root, redeploy the site and re-run the URL in PWABuilder. Offline mode caches the app shell; live authentication and trip operations still require an internet connection.
