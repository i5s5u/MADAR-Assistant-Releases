# Installing MADAR Assistant · تثبيت مساعد مدار

## بالعربي

1. نزل ملف `madar-assistant-…-arm64.apk` على الموبايل. هذا يكفي لأغلب الناس. الملف اللي بيه `full` حجمه أكبر لأن بيه نموذج الكلام بدون إنترنت.
2. افتحه. إذا سألك أندرويد عن المصدر، اسمح للمتصفح أو لمدير الملفات.
3. **إذا عندك 0.1.1 أو أحدث، لا تحذفها.** ثبت فوگها وتبقى كل بياناتك. نسخة 0.1.0 كانت بتوقيع تجربة، فاحذفها أول.
4. افتح مدار، واسمح بالمايكروفون. الباقي اختياري.
5. التحديثات الجاية من داخل التطبيق: كل الصفحات ← مركز التحديث.

بشاومي وPOCO: افتح «إعداد شاومي وPOCO» داخل مدار وكمل الخطوات. بسامسونگ ممكن Auto Blocker يمنع التثبيت، وتلگاه بـ Settings ← Security and privacy.

لا تطفي Play Protect ولا حماية الموبايل. مدار ما يحتاج هالشي.

## English

1. Download `madar-assistant-…-arm64.apk` on the phone. It is the right one for almost everybody. The file with `full` is larger because it contains the offline
   speech model.
2. Open it. If Android asks about the source, allow it for your browser or file manager.
3. **If you have 0.1.1 or later, do not uninstall it.** Install over it and everything stays. 0.1.0 had a test key, so uninstall that one first.
4. Open MADAR and allow the microphone. Everything else is optional.
5. Later updates come inside the app: All pages → Update center.

Xiaomi and POCO: open *Xiaomi and POCO setup* in MADAR and follow the steps. Samsung: Auto Blocker may stop the installation; it is under *Settings → Security and
privacy*.

Do not switch off Play Protect or your phone's protection. MADAR does not need that.

## Checking the file

`SHA256SUMS.txt` lists the checksums of all files. The certificate of every MADAR release has this SHA-256:

```
447db291aba97228c14a0eedb730ab2543366fb5d3d2dd5b6ee563d7b9c95cf0
```

Needs Android 10 or later and a 64-bit ARM processor.
