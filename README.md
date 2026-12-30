# بوابة القرآن الكريم — Qurn

مستودع مشروع بوابة القرآن الكريم وإعداد بناء Android.

## إعدادات Android
- Application ID: `com.qurn.portal`
- AdMob App ID: `ca-app-pub-0723586826159605~2001001744`
- AdMob Banner Unit ID: `ca-app-pub-0723586826159605/8168980965`
- SDK: 35 — Java 17 — Gradle 8.9

## رفع ملفات المشروع
ارفع ملف `qurn-android-source.zip` إلى جذر المستودع من زر **Add file → Upload files**. سيقوم GitHub Actions بفك مجلد Android وبناء التطبيق. ملف المصدر لا يحتوي على APK أو AAB أو Keystore.

## إعداد توقيع Google Play
استخرج ملف `qurn-keystore-private.zip` على جهازك واحتفظ به في مكان آمن. لا ترفع هذا الملف أو ملف `.jks` أو بياناته إلى المستودع ولا ترسل كلمات المرور في المحادثات.

في Settings → Secrets and variables → Actions أضف:
- `QURN_KEYSTORE_BASE64`: محتوى ملف keystore بعد تحويله إلى Base64.
- `QURN_STORE_PASSWORD`: كلمة مرور keystore من ملف بيانات الاعتماد الخاص.
- `QURN_KEY_PASSWORD`: كلمة مرور المفتاح من ملف بيانات الاعتماد الخاص.
- `QURN_KEY_ALIAS`: `qurn-upload`.

بعد إضافة ملف المصدر وتشغيل workflow **Build Qurn Android release** من تبويب Actions، ستجد APK وAAB في Artifacts إذا نجح البناء. لا تنشر AAB قبل اختباره والتحقق من إعدادات سياسة Google Play وAdMob.
