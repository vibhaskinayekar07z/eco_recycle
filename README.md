# EcoLoop — Android APK Project

This project wraps the EcoLoop Waste Recycling Marketplace HTML web app into a lightweight native Android WebView APK (`com.ecoloop.marketplace`, Android 7.0+ / API 24–34) with zero external dependencies.

## Features Configured
- Full JavaScript & `localStorage` persistence (`setDomStorageEnabled(true)`)
- Custom emerald adaptive launcher icon matching the EcoLoop recycle logo
- Android Back button closes open modals (`weigh-modal`, `rate-modal`) before exiting
- Status bar (`#047857`) & navigation bar styling matching the web app theme
- `INTERNET` permission enabled so Tailwind CSS CDN and Google Fonts (`Inter`) load properly

## Option 1: Build APK via GitHub Actions (No Local Installs)
1. Create a new repository on GitHub.
2. Upload all files from this folder (including the hidden `.github/workflows/build-apk.yml` file).
3. Open the **Actions** tab in your GitHub repository.
4. Wait for **Build EcoLoop APK** to finish (~1–2 minutes).
5. Download the **EcoLoop-debug-apk** artifact, unzip it, and install `app-debug.apk` on your Android phone.

## Option 2: Build APK via Android Studio
1. Open Android Studio and click **Open**.
2. Select this `EcoLoopApp` folder.
3. Wait for Gradle Sync to finish.
4. Go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Click **locate** in the notification to get `app/build/outputs/apk/debug/app-debug.apk`.
