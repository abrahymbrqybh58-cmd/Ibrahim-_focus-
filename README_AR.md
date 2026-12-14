# Ibrahim Focus — ملفات المصدر المستعادة

تضم هذه الحزمة الملفات الموجودة في المستودع مع ملفات المصدر والموارد الأصلية المستعادة من `Ibrahim_Focus_logo_corrected.zip`. لم تُنشأ ملفات Kotlin تخمينية؛ ملفات التطبيق الأصلية المتاحة داخل الأرشيف نُقلت كما هي.

## بناء APK عبر GitHub Actions

تم تحديث `.github/workflows/build-apk.yml` ليستعمل Java 17 وAndroid SDK وGradle 8.9 المثبت في بيئة GitHub Actions. هذا المشروع لا يحتوي على Gradle Wrapper (`gradlew`)، لذلك أزيل استدعاء `./gradlew` الخاطئ واستخدم سير العمل أمر `gradle assembleDebug` بعد إعداد Gradle. يبدأ البناء عند push إلى `main` أو `master`، أو يدويًا عبر `workflow_dispatch`. عند نجاحه، يُرفق الملف `app-debug.apk` كـ Artifact باسم `IbrahimFocus-apk`.

في بيئة محلية فيها Android SDK وGradle 8.9 متاحان، نفّذ:

```bash
bash prepare.sh
gradle assembleDebug
```

يُتوقع APK في `app/build/outputs/apk/debug/app-debug.apk`.

## تنبيه بشأن التحقق

تم اختبار `prepare.sh` في مجلد مؤقت، وفحص بناء جملته، وتحليل ملفات XML وJSON وفحص ملف Service Worker. لم يُنتج APK فعلي في هذه الجلسة لعدم توفر Android SDK أو Gradle محليًا، ولم تُرفع تعديلات إلى مستودع GitHub؛ لذلك لا يوجد رابط APK ولا إثبات نجاح GitHub Actions بعد. يجب دفع الملفات إلى المستودع أو تنزيل الحزمة وتشغيل البناء في بيئة GitHub Actions حتى يتوفر Artifact فعلي.

## بيانات المستخدم والتوقيع

لم تُغيّر بيانات التطبيق ولم تُستبدل بأي قيم افتراضية. هذه الحزمة لا تثبت أن بياناتها تساوي ما هو محفوظ حاليًا على هاتف المستخدم. يوجد `debug.keystore` داخل المصدر المرفق؛ لا تستخدمه كتوقيع إصدار Release ولا تعتمد عليه لإثبات قابلية التحديث فوق نسخة مثبتة سابقة. لإصدار موثوق، استخدم مفتاح Release يملكه المستخدم واحفظ بياناته في GitHub Secrets، ولا تضعه في مستودع عام.

لم تُجرَ تغييرات أو رفع إلى GitHub من هذه الجلسة.
