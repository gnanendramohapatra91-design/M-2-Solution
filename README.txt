# M² SOLUTION Android starter project

This package contains:
- `web/`: mobile-friendly student portal preview (PWA-style web app)
- `android/`: Android Studio WebView wrapper source project

## Preview
Open `web/index.html` in a browser. For the installable PWA experience, serve the `web` folder over HTTPS (or localhost) so the service worker can run.

## Build Android APK
1. Install Android Studio with Android SDK Platform 35.
2. Open the `android/` folder in Android Studio.
3. Allow Gradle sync to complete.
4. Use Build > Build Bundle(s) / APK(s) > Build APK(s).

The APK output will be under `android/app/build/outputs/apk/debug/`.

## Important functionality limits
This is a UI prototype/starter project, not a production-ready coaching platform.
- The login screen is demo-only; it accepts any 10-digit mobile number and non-empty password. No real accounts or password storage exist.
- Live video/audio, chat, screen sharing, class recording, attendance, teacher/admin roles, cloud notes, exam marking and payments are not connected. These require backend services, secure authentication, a WebRTC/video provider or SFU, database/storage, and payment integration.
- Do not use real student personal information or collect payments with this demo.
- The supplied logo image is used as provided.


## Build from an Android phone using GitHub Actions
This ZIP now includes `.github/workflows/build-apk.yml`.
1. Sign in to GitHub in your phone browser and create a new repository.
2. Upload the CONTENTS of this ZIP to the repository (keep folders and paths).
3. Open the repository's Actions tab. If prompted, enable workflows.
4. Choose "Build M2 Solution APK" and tap "Run workflow".
5. When the run finishes successfully, open it and download the artifact named `M2-Solution-debug-APK`. Extract the downloaded artifact ZIP to get `app-debug.apk`.

If GitHub's mobile page makes folder upload difficult, use the browser's desktop-site option. Never share your GitHub password or verification codes with anyone.
