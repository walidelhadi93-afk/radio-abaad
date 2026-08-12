# إذاعة أبعاد الإلكترونية — Radio ABAAD
"صوت الشباب الحر"

تطبيق Flutter لإذاعة إلكترونية، جاهز للتشغيل على Android وإخراج APK.

---

## 1) بنية المشروع

```
radio_abaad/
├── pubspec.yaml
├── lib/
│   ├── main.dart                     # نقطة الانطلاق
│   ├── app.dart                      # إعداد MaterialApp + RTL
│   ├── theme/                        # الألوان والثيم العام
│   ├── models/                       # نماذج البيانات (برنامج / حلقة)
│   ├── data/                         # قراءة بيانات البرامج
│   ├── constants/                    # نصوص التطبيق وروابط قابلة للتعديل
│   ├── services/                     # خدمة تشغيل الصوت المركزية
│   ├── utils/                        # مشاركة، فتح روابط، أيقونات
│   ├── widgets/                      # القائمة الجانبية، المشغل المصغر
│   └── screens/
│       ├── splash/                   # شاشة البداية المتحركة
│       ├── home/                     # الصفحة الرئيسية
│       ├── program/                  # صفحة حلقات برنامج معيّن
│       ├── player/                   # شاشة المشغل الكاملة
│       ├── about/                    # عن الإذاعة
│       └── contact/                  # تواصل معنا
├── assets/
│   ├── images/                       # الشعار (logo.png)
│   ├── audio/                        # الملفات الصوتية لكل برنامج
│   ├── data/programs.json            # بيانات البرامج والحلقات (قابلة للتعديل)
│   └── fonts/                        # خط Tajawal
└── android_config/                   # ملفات تُستخدم بعد flutter create (انظر أدناه)
```

---

## 2) أين أضع الصور، الشعار، والملفات الصوتية؟

| العنصر | المكان | التفاصيل |
|---|---|---|
| الشعار | `assets/images/logo.png` | مربع 512×512 PNG، شفاف الخلفية. انظر `assets/images/README.md` |
| الملفات الصوتية | `assets/audio/<program_id>/` | مجلد فرعي لكل برنامج. انظر `assets/audio/README.md` |
| بيانات البرامج/الحلقات | `assets/data/programs.json` | أضف/عدّل برامج وحلقات بدون لمس كود Dart |
| الخط | `assets/fonts/` | خط Tajawal (اختياري). انظر `assets/fonts/README.md` |

**إضافة حلقة أو برنامج جديد لا يتطلب أي تعديل في كود Dart** — فقط عدّل
`programs.json` وضع الملف الصوتي في المكان الصحيح.

---

## 3) خطوات التشغيل على Android Studio

> يفترض أن لديك Flutter SDK مثبّتًا (`flutter --version` للتأكد) وAndroid Studio
> مع Android SDK.

### الخطوة أ — توليد مجلدات android/ios (مرة واحدة فقط)
هذا المشروع يحتوي على كود Dart (`lib/`) و`pubspec.yaml` وملفات `assets/`
جاهزة بالكامل، لكن لتوليد مجلد `android/` (وiOS إن رغبت) بأحدث إعدادات
Gradle متوافقة مع نسخة Flutter المثبتة عندك، نفّذ داخل مجلد المشروع:

```bash
cd radio_abaad
flutter create .
```

هذا الأمر **لن يحذف** أي من ملفات `lib/` أو `pubspec.yaml` التي أنشأناها؛
هو فقط يضيف/يحدّث مجلدات المنصات (android, ios, ...) المفقودة.

### الخطوة ب — تطبيق إعدادات أندرويد الخاصة بالتطبيق
بعد تنفيذ `flutter create .`، افتح الملفات التالية وطبّق التعديلات
الموجودة في مجلد `android_config/`:

1. **`android/app/src/main/AndroidManifest.xml`**
   استبدل محتواه بمحتوى `android_config/AndroidManifest.xml`
   (يضيف اسم التطبيق بالعربية، صلاحية الإنترنت، وإعدادات Flutter القياسية).

2. **`android/app/build.gradle`**
   طبّق القيم الموجودة في `android_config/app_build_gradle_snippet.txt`
   داخل قسم `defaultConfig { ... }` (خصوصًا `applicationId` و`minSdkVersion`).

### الخطوة ج — تثبيت الحزم
```bash
flutter pub get
```

### الخطوة د — التشغيل
1. افتح مجلد `radio_abaad` كمشروع في Android Studio.
2. انتظر حتى تنتهي فهرسة Gradle.
3. اختر جهازًا حقيقيًا أو محاكي Android من القائمة العلوية.
4. اضغط زر التشغيل (▶) أو نفّذ:
```bash
flutter run
```

---

## 4) خطوات إنشاء APK

### APK قابل للتوزيع مباشرة (اختبار سريع):
```bash
flutter build apk --release
```
سيكون الملف الناتج في:
```
build/app/outputs/flutter-apk/app-release.apk
```

### App Bundle (الشكل المطلوب للنشر الرسمي على Google Play):
```bash
flutter build appbundle --release
```
الملف الناتج في:
```
build/app/outputs/bundle/release/app-release.aab
```

> ملاحظة: للنشر على Google Play يلزم توقيع (signing) الإصدار النهائي
> بمفتاح خاص بك (keystore). هذه خطوة إضافية عند الجاهزية للنشر الفعلي،
> ولم تُطلب في هذه المرحلة.

---

## 5) أشياء اطلب إضافة الروابط الحقيقية لها لاحقًا

كل هذه موجودة في مكان واحد: `lib/constants/app_config.dart`

- `facebookUrl` — رابط صفحة فيسبوك
- `instagramUrl` — رابط إنستغرام
- `playStoreUrl` — رابط التطبيق على Google Play (يُستخدم في زر "تقييم" وزر "مشاركة")
- `liveStreamUrl` — رابط البث المباشر (بمجرد إضافته، سيتفعل تلقائيًا زر البث المباشر في الرئيسية)

---

## 6) دعم اللغة العربية و RTL

التطبيق بأكمله مضبوط على `Locale('ar')` واتجاه `TextDirection.rtl` بشكل
ثابت من `lib/app.dart`، بحيث تظهر كل الشاشات، القوائم، وعناصر التحكم
(بما فيها عناصر Material الجاهزة) بالعربية ومن اليمين لليسار.
