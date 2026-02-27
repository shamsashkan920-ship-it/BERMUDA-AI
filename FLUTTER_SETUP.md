# راهنمای سریع نصب Flutter

## مشکل فعلی

خطای `flutter : The term 'flutter' is not recognized` به این معنی است که Flutter در PATH سیستم شما تنظیم نشده است.

## راه‌حل سریع

### گزینه 1: نصب با Chocolatey (ساده‌ترین روش)

1. PowerShell را به عنوان Administrator باز کنید
2. این دستور را اجرا کنید:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

3. سپس Flutter را نصب کنید:

```powershell
choco install flutter
```

4. PowerShell جدید باز کنید و تست کنید:

```powershell
flutter doctor
```

### گزینه 2: نصب دستی

1. **دانلود Flutter:**
   - به https://docs.flutter.dev/get-started/install/windows بروید
   - روی "Download Flutter SDK" کلیک کنید
   - فایل ZIP را دانلود کنید

2. **استخراج فایل:**
   - فایل ZIP را در `C:\src\flutter` استخراج کنید
   - مطمئن شوید که مسیر نهایی `C:\src\flutter\bin` است

3. **افزودن به PATH:**
   
   **روش A: از طریق GUI**
   - Windows Key را بزنید
   - "Environment Variables" تایپ کنید
   - "Edit the system environment variables" را انتخاب کنید
   - روی "Environment Variables" کلیک کنید
   - در قسمت "User variables" روی "Path" کلیک کنید
   - "Edit" را بزنید
   - "New" را بزنید
   - `C:\src\flutter\bin` را وارد کنید
   - OK را بزنید و همه پنجره‌ها را ببندید
   
   **روش B: از طریق PowerShell (Administrator)**
   ```powershell
   [Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\src\flutter\bin", "User")
   ```

4. **تست نصب:**
   - PowerShell جدید باز کنید (مهم!)
   - این دستور را اجرا کنید:
   ```powershell
   flutter doctor
   ```

### گزینه 3: استفاده از Git Clone

```powershell
# در PowerShell
cd C:\src
git clone https://github.com/flutter/flutter.git -b stable
```

سپس مراحل 3 و 4 از گزینه 2 را دنبال کنید.

## بعد از نصب Flutter

### 1. قبول کردن Android Licenses

```bash
flutter doctor --android-licenses
```

### 2. نصب Android Studio

اگر Android Studio ندارید:
1. از https://developer.android.com/studio دانلود کنید
2. نصب کنید
3. Android SDK را نصب کنید
4. یک AVD (Android Virtual Device) ایجاد کنید

### 3. بررسی نصب

```bash
flutter doctor -v
```

باید چیزی شبیه این ببینید:

```
[✓] Flutter (Channel stable, 3.x.x, on Microsoft Windows)
[✓] Android toolchain - develop for Android devices
[✓] Android Studio (version 2023.x)
[✓] VS Code (version 1.x.x)
[✓] Connected device (1 available)
```

## اجرای پروژه BERMUDA AI

بعد از نصب موفق Flutter:

```bash
# نصب dependencies
flutter pub get

# اجرای پروژه
flutter run

# یا ساخت APK
flutter build apk --debug
```

## مشکلات رایج

### "cmdlet not found" بعد از نصب

- PowerShell را ببندید و دوباره باز کنید
- یا سیستم را restart کنید

### "Android SDK not found"

```bash
flutter config --android-sdk "C:\Users\YourUsername\AppData\Local\Android\Sdk"
```

### "Unable to locate Android SDK"

Android Studio را نصب کنید و SDK Manager را باز کنید.

### خطای Gradle

```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
```

## کمک بیشتر

- مستندات رسمی: https://docs.flutter.dev/get-started/install/windows
- Flutter Discord: https://discord.gg/flutter
- Stack Overflow: https://stackoverflow.com/questions/tagged/flutter

## بررسی سریع PATH

برای بررسی اینکه Flutter در PATH است:

```powershell
$env:Path -split ';' | Select-String flutter
```

اگر خروجی خالی بود، Flutter در PATH نیست.
