# Live Chase – Android app

## Easiest: build the APK on GitHub (no installs)
1. Create a new GitHub repo and upload everything in this folder (keep `.github/`).
2. Open the **Actions** tab → *Build APK* → wait ~4 min.
3. Download `live-chase-apk` → unzip → install `app-debug.apk` on your phone (allow "install unknown apps").

## Or build locally (Node 18+, JDK 17, Android SDK)
```
npm install
npx cap add android
# add to android/app/src/main/AndroidManifest.xml (inside <manifest>, before <application>):
#   ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION, VIBRATE, WAKE_LOCK permissions
npx cap sync android
cd android && ./gradlew assembleDebug
# APK: android/app/build/outputs/apk/debug/app-debug.apk
```
Or `npx cap open android` and press Run in Android Studio.

Note: map tiles and the Leaflet libraries load from the internet, so the phone needs data.
