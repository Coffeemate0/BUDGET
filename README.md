# My Budget Android project

This is the Android Studio project wrapper for the offline-first My Budget HTML app.

## Build the APK
1. Install Android Studio (current stable) with Android SDK Platform 35.
2. Extract this ZIP.
3. In Android Studio choose **Open** and select the `MyBudgetAndroid` folder.
4. Allow Gradle sync to finish.
5. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. Android Studio will show the generated APK location (normally `app/build/outputs/apk/debug/app-debug.apk`).

## App behavior
- The HTML app is bundled inside the APK; no web hosting is needed.
- JavaScript and DOM storage are enabled so the app can use its localStorage data.
- No internet permission is requested. Budget records stay on this device/browser app storage.
- App data is removed if the app is uninstalled or its storage is cleared. Use the app's JSON backup/export feature before changing phones or uninstalling.

## QA status / limitations
- HTML JavaScript syntax check passed after the dashboard update.
- This source project has not been compiled or installed on a physical Android device in this environment. Complete Android Studio build, install, and device QA before public release.
- This is a local single-user expense tracker, not a bank-connected financial product.
