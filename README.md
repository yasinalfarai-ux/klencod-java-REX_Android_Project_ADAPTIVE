# REX Android — YASIN TECH

مشروع Android أصلي لتشغيل نظام REX داخل WebView، مع دعم التخزين المحلي والطباعة واختيار ملفات Excel/CSV من الهاتف.

## ما تم ضبطه في هذه النسخة
- الحفاظ على ملف النظام `app/src/main/assets/index.html` ووظائفه الحالية، مع ضبط CSS لمنع تكبير النص غير المقصود وتوحيد مساحة الأيقونات الأساسية.
- ضبط WebView على عرض CSS viewport ثابت وسلوك نص موحد بين الشركات المصنّعة، وإيقاف التكبير العشوائي باللمس.
- إضافة منتقي ملفات Android عبر `ACTION_OPEN_DOCUMENT` حتى تعمل حقول رفع XLSX/XLS/CSV من داخل التطبيق.
- الإبقاء على جسر الطباعة الأصلي وتحديد ورق A4 ودقة 300 DPI.
- إضافة أيقونة تشغيل متكيفة ومتعددة الكثافات من شعار YASIN TECH المتاح ضمن ملفات المستخدم.
- الإبقاء على معرّف التطبيق `com.yasintec.rex` وإعداد وحدة Android Gradle Plugin من نوع `com.android.application`.

## متطلبات البناء
- JDK 17
- Android SDK Platform 35 وBuild Tools مناسبة
- Gradle 8.9
- Android Gradle Plugin 8.7.3

## البناء محلياً
من مجلد المشروع:
```bash
gradle --no-daemon clean :app:assembleDebug
```
الناتج المتوقع:
`app/build/outputs/apk/debug/app-debug.apk`

## البناء عبر GitHub Actions
ارفع محتويات مجلد المشروع إلى مستودع GitHub على فرع `main` أو `master`، أو شغّل Workflow يدوياً من تبويب Actions. يقوم الـWorkflow بتجهيز Gradle 8.9، والتحقق من وجود وحدة Android، ثم بناء APK Debug ورفعه كـArtifact.

## تنبيهات مهمة
- بيانات النظام محلية على الجهاز، ولا تنتقل تلقائياً إلى هاتف آخر. أنشئ نسخة احتياطية وانقلها يدوياً عند الحاجة.
- لا يتضمن هذا المشروع مفتاح توقيع Release؛ APK الناتج من Workflow مخصص للاختبار والتثبيت، وليس إصداراً موقعاً للنشر في المتجر.
- تم تضمين شعار YASIN TECH الموجود في ملفات المستخدم. إذا رغبت بشعار/نسخة مختلفة، يجب استبدال ملف المصدر المعتمد.
- لا يمكن ضمان تطابق بصري 100% على كل الأجهزة؛ تختلف أحجام الشاشات وخطوط النظام وإصدارات WebView، لذلك يلزم اختبار APK فعلياً على أجهزة متعددة.


## Cross-device layout updates

- Native host layouts use ConstraintLayout with `0dp` match-constraints and Android `dp` dimensions.
- Android automatically selects `res/layout-sw600dp/activity_main.xml` on devices whose smallest width is at least 600dp.
- The WebView content uses responsive CSS breakpoints and fluid sizing for phones, tablets, and landscape screens. CSS `px` are CSS reference pixels in WebView and are not physical display pixels; do not mechanically replace every CSS px with Android dp/sp.
- Launcher icon resources use mipmap density variants and an Android adaptive icon on API 26+.
- WebView text zoom remains fixed at 100% to avoid manufacturer-specific automatic text scaling; users' Android accessibility font/display settings remain available at system level.

A full Android release build and device matrix test still require Android SDK/Gradle and physical or emulated devices.
