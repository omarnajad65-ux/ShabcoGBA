# Shabco Global Build Assist (Android)

Android wrapper for the Shabco GBA prototype. The whole app lives in
`app/src/main/assets/index.html` and runs offline inside a WebView.

## Get the APK without installing anything (GitHub)
1. Create a free account at github.com and make a new repository.
2. Upload every file in this folder (keep the folders, including `.github`).
3. Open the **Actions** tab. The "Build APK" job runs by itself (about 5 minutes).
4. Open the finished run and download **Shabco-GBA-apk**. Unzip it to get `app-debug.apk`.
5. Send the APK to an Android phone, open it and allow "Install unknown apps".

## Build on a computer (Android Studio)
Open this folder in Android Studio, wait for sync, then
**Build > Build App Bundle(s) / APK(s) > Build APK(s)**.

## For the Play Store
Use **Build > Generate Signed App Bundle** to make a signed `.aab`, and keep the
keystore file and passwords safe: every future update must be signed with it.

To change the app, edit `app/src/main/assets/index.html` and raise
`versionCode` / `versionName` in `app/build.gradle`.
