# For Sara ♡ — Android project

This is an Android WebView app that packages the romantic letter experience locally. The song streams from the supplied YouTube link and therefore needs an internet connection.

## Build an APK with Android Studio
1. Install Android Studio (with Android SDK 35).
2. Open this folder (`ForSara_Android_Project`) as a project.
3. Let Gradle sync finish.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Build in GitHub Actions
Upload this folder to a GitHub repository. The workflow at `.github/workflows/build-apk.yml` builds the debug APK and makes it available as an Actions artifact.

The project uses a simple native Android activity with a local HTML/CSS/JS experience. No Flutter SDK is required.
