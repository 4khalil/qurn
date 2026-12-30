# بوابة القرآن الكريم — Qurn

مستودع مشروع بوابة القرآن الكريم. يتضمن إصدار Android غلاف WebView للموقع، وإعدادات AdMob وGPS وتوقيع إصدار Google Play.

## إعدادات Android
- Application ID: `com.qurn.portal`
- AdMob App ID: `ca-app-pub-0723586826159605~2001001744`
- AdMob Banner Unit ID: `ca-app-pub-0723586826159605/8168980965`
- Compile / Target SDK: 35
- Java: 17
- Gradle: 8.9

## ملاحظات أمان
لا ترفع ملف keystore أو كلمات مروره أو ملفات `.env` أو APK/AAB إلى المستودع. احتفظ بنسخة احتياطية آمنة من مفتاح الرفع؛ فقدان المفتاح قد يعقّد تحديث التطبيق المنشور.

## بناء APK وAAB
أضف أسرار Actions التالية في Settings → Secrets and variables → Actions:
- `QURN_KEYSTORE_BASE64`: محتوى ملف keystore بعد تحويله إلى Base64.
- `QURN_STORE_PASSWORD`: كلمة مرور مخزن المفاتيح.
- `QURN_KEY_PASSWORD`: كلمة مرور المفتاح.
- `QURN_KEY_ALIAS`: `qurn-upload`.

بعد إضافة مجلد `android/` وملفات التطبيق إلى المستودع، افتح Actions وشغّل **Build Qurn Android release**. سيظهر ملفا APK وAAB ضمن Artifacts عند نجاح البناء.

## حالة الرفع
هذا المستودع يحتوي حاليًا على إعدادات البناء الأولية فقط. يجب رفع ملفات المشروع الفعلية (خصوصًا `android/` وملفات واجهة الموقع `www/`) قبل تشغيل سير البناء.
