# نهایة‌الحکمة — نسخه قابل نصب (PWA)

این پوشه برای انتشار با GitHub Pages آماده شده است.

## انتشار در GitHub

1. در GitHub یک repository جدید با نام `nahaye-hekmah` بسازید.
2. فایل ZIP را روی رایانه استخراج کنید.
3. تمام محتویات داخل پوشه `Nahaye_Hekmah_PWA` را (نه خود پوشه را) در ریشه repository بارگذاری کنید:
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
   - پوشه `icons`
   - `.nojekyll`
4. در repository وارد `Settings` ← `Pages` شوید.
5. در قسمت `Build and deployment` گزینه `Deploy from a branch` را انتخاب کنید.
6. Branch را `main` و Folder را `/(root)` بگذارید و `Save` را بزنید.
7. پس از پایان انتشار، نشانی سایت به شکل زیر خواهد بود:
   `https://YOUR-USERNAME.github.io/nahaye-hekmah/`

## نصب روی گوشی

- Android: لینک را با Chrome باز کنید و دکمه «نصب» داخل برنامه یا گزینه Install app در منوی مرورگر را بزنید.
- iPhone: لینک را در Safari باز کنید، Share را بزنید، سپس Add to Home Screen و در پایان Add را انتخاب کنید.

## نکته

این خروجی یک PWA است، نه فایل APK. پس از اولین بارگذاری موفق، پوسته برنامه و فایل‌های لازم توسط Service Worker ذخیره می‌شوند تا در مراجعه‌های بعدی امکان باز شدن آفلاین فراهم باشد. برای دریافت نسخه‌های به‌روزشده، اتصال اینترنت لازم است.
