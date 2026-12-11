# بیلد APK در GitHub Actions

## ساختار مهم

محتویات پوشه **`Android/`** باید **ریشهٔ ریپو** باشد:

```
your-repo/
  ├── .github/workflows/build-apk.yml
  ├── app/
  ├── gradle/
  ├── gradlew
  ├── settings.gradle.kts
  ├── build.gradle.kts
  └── gradle.properties
```

❌ اشتباه: آپلود کل `NaghlNow-split` بدون باز کردن `Android`  
✅ درست: فقط فایل‌های داخل `Android/` در ریشه

## مراحل

1. ریپوی جدید در GitHub بسازید (مثلاً `naghl-now`)
2. ZIP نسخهٔ فعلی را باز کنید
3. وارد پوشه `NaghlNow-split/Android` شوید
4. همهٔ فایل‌های آنجا را commit و push کنید روی `main`
5. به **Actions** بروید → workflow **Build APK** را ببینید
6. بعد از موفقیت: **Artifacts** → `NaghlNow-debug-apk` را دانلود کنید

یا دستی: **Actions → Build APK → Run workflow**

## اگر بیلد شکست خورد

- لاگ را باز کنید و خط `e: file://` یا `Could not resolve` را کپی کنید
- خطای وابستگی FFmpeg/Tesseract معمولاً شبکه/ریپو است (JitPack در settings هست)
