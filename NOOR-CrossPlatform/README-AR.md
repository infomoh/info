# NOOR | نور — حزمة Android و iPhone

هذه الحزمة تحتوي ملفات موقع NOOR الأصلية داخل `www/`، مع إعدادين تلقائيين على GitHub:

1. نشر نسخة PWA على GitHub Pages لتثبيتها على Android و iPhone من المتصفح.
2. بناء ملف APK تجريبي قابل للتثبيت على Android عبر GitHub Actions.

> ملاحظة: هذا لا ينشئ تلقائياً تطبيق iOS أصلياً بصيغة IPA ولا ينشر التطبيق في App Store. تثبيت PWA على iPhone يتم من Safari. نشر نسخة App Store يحتاج بيئة macOS/Xcode وحساب Apple Developer واستيفاء متطلبات Apple.

## أولا: رفع الملفات إلى GitHub

1. أنشئ مستودعاً جديداً باسم `noor-app` واجعله Public.
2. فك ضغط هذه الحزمة على جهازك.
3. ارفع **كل محتويات المجلد** إلى جذر المستودع، بما في ذلك مجلد `.github` المخفي وملف `capacitor.config.json` و`package.json` ومجلد `www`.
4. تأكد أن المسارات في GitHub تظهر هكذا:

```
.github/workflows/build-android.yml
.github/workflows/deploy-pages.yml
www/index.html
www/manifest.webmanifest
www/sw.js
package.json
capacitor.config.json
```

إذا لم يظهر مجلد `.github` في نافذة اختيار الملفات، فعّل إظهار الملفات المخفية أو ارفع المشروع باستخدام GitHub Desktop أو Git.

## ثانياً: نشر PWA على GitHub Pages

1. افتح المستودع ثم Settings → Pages.
2. في Build and deployment اجعل Source = GitHub Actions.
3. افتح تبويب Actions.
4. اختر `Publish NOOR PWA to GitHub Pages` ثم Run workflow إذا لم يبدأ تلقائياً.
5. بعد نجاح العملية سيظهر رابط Pages في سجل النشر، غالباً بالشكل:
   `https://USERNAME.github.io/noor-app/`

### تثبيت على Android

افتح الرابط في Chrome ثم القائمة ⋮ ثم Install app أو Add to Home screen.

### تثبيت على iPhone

افتح الرابط في Safari ثم زر المشاركة ثم Add to Home Screen ثم Add.

مهم: iPhone لا يثبت ملفات APK. طريقة PWA تثبت الموقع كتطبيق ويب على الشاشة الرئيسية.

## ثالثاً: بناء APK لأندرويد دون Android Studio على جهازك

1. افتح تبويب Actions في المستودع.
2. اختر `Build NOOR Android APK`.
3. اضغط Run workflow.
4. انتظر حتى تصبح المهمة خضراء.
5. افتح نتيجة التشغيل وانزل إلى Artifacts.
6. حمّل `NOOR-Android-APK.zip` وفك ضغطه لتحصل على `app-debug.apk`.
7. انقل APK إلى هاتف Android وثبته. قد يطلب الهاتف السماح بالتثبيت من مصدر الملف الذي استخدمته.

هذا APK مخصص للاختبار. نشر نسخة رسمية على Google Play يتطلب إصداراً موقعاً ومعلومات المطوّر واستيفاء شروط Google Play.

## رابعاً: تحديث NOOR

عدّل ملفات الموقع داخل `www/` ثم ارفع التغييرات إلى فرع `main`. سيعاد نشر PWA تلقائياً، وسيبدأ بناء APK عند تغيير ملفات `www/`.

## محتويات الحزمة

- `www/`: ملفات NOOR الأصلية وأيقوناته وManifest وService Worker.
- `package.json`: اعتماديات Capacitor.
- `capacitor.config.json`: إعدادات تطبيق Android.
- `.github/workflows/`: أتمتة نشر PWA وبناء APK.

## حدود النشر الرسمي

- GitHub Pages يستضيف PWA مجاناً ضمن حدود وسياسات GitHub Pages.
- APK الناتج من هذا المسار نسخة Debug للاختبار، وليس حزمة متجر موقعة.
- نشر iOS الأصلي في App Store يحتاج macOS/Xcode وتوقيع Apple Developer؛ لا يمكن إنتاج ملف IPA نهائي صالح للمتجر من Windows فقط.
- إذا كان صاحب الحساب دون السن المطلوبة لخدمات المطورين، يجب أن يتولى ولي أمر أو بالغ مؤهل التسجيل والنشر بمعلوماته الصحيحة.
