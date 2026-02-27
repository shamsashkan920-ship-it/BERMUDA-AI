# BERMUDA AI

اپلیکیشن اندرویدی BERMUDA AI - شبکه اجتماعی ورزشی با مدیریت هوشمند تورنمنت و بازی‌های چندنفره

## ویژگی‌ها

- 🔐 احراز هویت با Supabase (Email/Password و Google Sign-In)
- 📱 شبکه اجتماعی ورزشی با پست، کامنت و لایک
- 🤖 مدیریت هوشمند تورنمنت با Gemini AI
- 🎤 کنترل صوتی با wake word "برمودا"
- 🎮 سه بازی multiplayer (Carrom، 8-Ball Pool، Street Soccer)
- 🏆 سیستم Leaderboard و چالش‌های دوستانه
- 🔔 اعلان‌های Push با Firebase
- 📊 آمار و تحلیل بازیکنان

## پیش‌نیازها

### 1. نصب Flutter

#### ویندوز:

1. **دانلود Flutter SDK:**
   - به [flutter.dev/docs/get-started/install/windows](https://docs.flutter.dev/get-started/install/windows) بروید
   - فایل ZIP را دانلود کنید
   - در مسیر `C:\src\flutter` استخراج کنید

2. **افزودن به PATH:**
   - Windows Key + "Environment Variables" را تایپ کنید
   - "Edit the system environment variables" را انتخاب کنید
   - روی "Environment Variables" کلیک کنید
   - در "User variables" روی "Path" کلیک کنید و "Edit" را بزنید
   - "New" را بزنید و `C:\src\flutter\bin` را اضافه کنید
   - OK را بزنید

3. **بررسی نصب:**
   ```powershell
   flutter doctor
   ```

### 2. نصب Android Studio

1. [Android Studio](https://developer.android.com/studio) را دانلود و نصب کنید
2. Android SDK را نصب کنید (از طریق SDK Manager)
3. یک Android Virtual Device (AVD) ایجاد کنید

### 3. نصب Git

- [Git for Windows](https://git-scm.com/download/win) را دانلود و نصب کنید

## راه‌اندازی پروژه

### 1. نصب Dependencies

```bash
flutter pub get
```

### 2. تنظیم Environment Variables

فایل `.env` را در root پروژه ایجاد کنید:

```env
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
GEMINI_API_KEY=your_gemini_api_key
```

### 3. تنظیم Firebase

1. به [Firebase Console](https://console.firebase.google.com/) بروید
2. پروژه جدید ایجاد کنید
3. اپلیکیشن Android اضافه کنید با package name: `com.bermuda.bermuda_ai`
4. فایل `google-services.json` را دانلود کنید
5. آن را در `android/app/` قرار دهید

### 4. تنظیم Supabase

1. به [Supabase](https://supabase.com/) بروید
2. پروژه جدید ایجاد کنید
3. URL و Anon Key را در `.env` قرار دهید

### 5. تنظیم Gemini AI

1. به [Google AI Studio](https://makersuite.google.com/app/apikey) بروید
2. API Key ایجاد کنید
3. آن را در `.env` قرار دهید

## اجرای پروژه

### حالت Development

```bash
flutter run
```

### ساخت APK برای تست

```bash
flutter build apk --debug
```

### ساخت APK نهایی (Release)

```bash
flutter build apk --release
```

یا برای App Bundle (توصیه می‌شود برای Google Play):

```bash
flutter build appbundle --release
```

## تست

### اجرای تست‌های Unit

```bash
flutter test
```

### اجرای تست‌های Integration

```bash
flutter test integration_test
```

## ساختار پروژه

```
lib/
├── core/                 # کدهای مشترک
│   ├── error/           # مدیریت خطا
│   ├── navigation/      # مسیریابی
│   ├── services/        # سرویس‌ها (AI، Voice، Notification)
│   └── utils/           # توابع کمکی
├── features/            # ماژول‌های اصلی
│   ├── auth/           # احراز هویت
│   ├── social/         # شبکه اجتماعی
│   ├── tournament/     # مدیریت تورنمنت
│   ├── games/          # بازی‌ها
│   ├── profile/        # پروفایل کاربر
│   └── ai/             # AI و کنترل صوتی
└── shared/             # ویجت‌ها و تم مشترک
```

## مشکلات رایج

### Flutter command not found

اطمینان حاصل کنید که Flutter به PATH اضافه شده است. PowerShell جدید باز کنید.

### Android licenses not accepted

```bash
flutter doctor --android-licenses
```

### Gradle build failed

```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
```

## مستندات

- [Flutter Documentation](https://docs.flutter.dev/)
- [Supabase Flutter](https://supabase.com/docs/reference/dart/introduction)
- [Firebase Flutter](https://firebase.google.com/docs/flutter/setup)
- [Flame Engine](https://docs.flame-engine.org/)

## لایسنس

این پروژه تحت لایسنس MIT است.
