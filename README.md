# CinemaBoxTV APK (Android 5.0+)

تطبيق **سينما بوكس للتلفاز** (`co.albox.cinematv.clone`) — الإصدار `1.1.7` (`versionCode = 18`)
متوافق مع **Android 5.0 فما فوق** (`minSdkVersion = 21`، `targetSdkVersion = 35`).

## روابط التحميل المباشرة

- **نسخة Release (موصى بها — 6.4 MB):**
  [تحميل CinemaBoxTV-release-android5plus.apk](https://github.com/abrahim44ali55-dev/CinemaBoxTV-APK/raw/main/CinemaBoxTV-release-android5plus.apk)
- **نسخة Debug (كاملة — 8.2 MB):**
  [تحميل CinemaBoxTV-debug-android5plus.apk](https://github.com/abrahim44ali55-dev/CinemaBoxTV-APK/raw/main/CinemaBoxTV-debug-android5plus.apk)

## أبرز تحديثات v1.1.7
- **تقسيم JSON القائمة الرئيسية بالتدفق (`JsonReader`):** قراءة رد `/home` وحفظ كل قسم في ملف مستقل صغير بدون تحميل كامل الـ JSON في الرام دفعة واحدة.
- **تحميل جزئي وتحرير الأقسام خارج الشاشة:** يتم تحميل بيانات القسم فقط عند دخوله أو اقترابه من الشاشة (`±1`)، ويُفرغ محتواه وقياساته وصوره مؤقتاً بمجرد خروجه منها (`itemViewCacheSize = 0`).
- **تخفيف لاك الصور والتمرير:** تأجيل تحميل الصور أثناء التمرير السريع، وإلغاء طلبات `Coil` وإفراغ الصور عند خروج البطاقات من الشاشة، وتخفيض كاش الذاكرة إلى `15%` وتصغير صورة الخلفية إلى `960×540`.
- **إصلاح المواسم الطويلة ذات الحلقات الكثيرة (مثل ون بيس):** قراءة متدفقة ومهلة أطول (`45s`)، وتمرير قائمة الحلقات عبر الذاكرة لتجاوز حد `1MB` في أندرويد `Intent`، وإلغاء سقف الـ 7 عناصر لصفوف المواسم، وإعادة تدوير صور الحلقات.

*(كلتا النسختين موقّعتان بمفتاح Debug وجاهزتان للتثبيت مباشرة على أجهزة Android 5.0+).*
