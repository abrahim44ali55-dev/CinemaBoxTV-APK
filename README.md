# CinemaBoxTV APK (Android 5.0+)

تطبيق **سينما بوكس للتلفاز** (`co.albox.cinematv.clone`) — الإصدار `1.1.9` (`versionCode = 20`)
متوافق مع **Android 5.0 فما فوق** (`minSdkVersion = 21`، `targetSdkVersion = 35`).

## روابط التحميل المباشرة

- **نسخة Release (موصى بها — 6.4 MB):**
  [تحميل CinemaBoxTV-release-android5plus.apk](https://github.com/abrahim44ali55-dev/CinemaBoxTV-APK/raw/main/CinemaBoxTV-release-android5plus.apk)
- **نسخة Debug (كاملة — 8.2 MB):**
  [تحميل CinemaBoxTV-debug-android5plus.apk](https://github.com/abrahim44ali55-dev/CinemaBoxTV-APK/raw/main/CinemaBoxTV-debug-android5plus.apk)

## أبرز تحديثات v1.1.9
- **تحميل مسبق مؤقت لجميع صور القائمة الرئيسية:** عند فتح التطبيق تظهر دائرة تحميل مع عدّاد تقدّم (`جاري تجهيز صور القائمة...`) حتى تتحمّل الصور داخل كاش ذاكرة مؤقت (`home_tmp:`)، وبعدها تُعرض القائمة جاهزة وفورية.
- **تحرك حر بالريموت دون تقطيع:** عدم تأجيل أو حجب التحرك بالريموت حتى لو تأخرت أو فشلت أي صورة، مع مهلة أمان `18s` حتى لا تعلق دائرة التحميل أبداً.
- **حذف الصور المؤقتة تلقائياً عند الخروج أو الانتقال لشاشة ثانية (`onStop`/`onDestroy`):** لتحرير الرام فوراً، وعند الرجوع للقائمة الرئيسية تظهر دائرة التحميل مجدداً لتجهيز الصور قبل عرضها.
- **يتضمن كل تحسينات v1.1.8 و v1.1.7** (وضع التلفاز الخفيف بدون خلفية ثقيلة أو ظلال `translationZ` أو `clipToOutline`، `RGB_565`، وتصحيح المواسم الطويلة مثل ون بيس).

*(كلتا النسختين موقّعتان بمفتاح Debug وجاهزتان للتثبيت مباشرة على أجهزة Android 5.0+).*
