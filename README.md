# 9K Club Manager (Android Studio project)

## Features
- Add and remove 20+ account labels and mobile/user IDs.
- Account list is stored locally on the device using SharedPreferences.
- Open https://9kclub2.com in the phone's browser.
- Does not store passwords or OTPs and does not automate/bypass website login, OTP, CAPTCHA, or security checks.

## Build APK
1. Install Android Studio (latest stable) on a computer.
2. Open this folder in Android Studio.
3. Allow Gradle sync to finish (Android Gradle Plugin 8.6.1; compile SDK 35).
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Find the APK under `app/build/outputs/apk/debug/app-debug.apk`.

This is a source project, not a prebuilt APK. Review the website and its terms before use.

## Build APK using only a phone (GitHub Actions)
1. Create a GitHub account and sign in using Chrome.
2. Create a new repository (Public or Private).
3. Upload the extracted project files and folders to the repository root. Include the hidden `.github/workflows/android.yml` file.
4. Open the repository's Actions tab, select **Build 9K Club Manager APK**, then choose **Run workflow**.
5. When the run finishes successfully, open that run, find **Artifacts**, and download `9K-Club-Manager-debug-apk`. Extract it to get `app-debug.apk`.
6. Open the APK on your phone and allow installation from that source if Android asks.

Cloud builds require a GitHub account and internet access. This workflow builds a debug APK; it does not automate 20 simultaneous logins.
