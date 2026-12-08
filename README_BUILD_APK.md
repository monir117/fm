# ViaInsta Browser — Build APK

## Android Studio
1. Extract this ZIP.
2. Open the `ViaInstaBrowser-Android` folder in Android Studio.
3. Install Android SDK Platform 34 and use JDK 17.
4. Wait for Gradle Sync.
5. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Build using GitHub Actions (without Android Studio)
1. Upload the extracted project files to a GitHub repository.
2. Open **Actions** and run **Build Android APK** (or push to `main`/`master`).
3. Download the `ViaInstaBrowser-APK` artifact from the completed workflow.

## Included bottom-bar actions
- **View Cookie** opens the cookie viewer.
- **Clear Data** asks for confirmation, then clears WebView cookies, website storage, cache, form data, and browsing history.
