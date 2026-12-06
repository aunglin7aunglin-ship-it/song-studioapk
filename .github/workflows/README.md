# Song Studio v4 (Android APK + Offline PWA)

## Structure
- `.github/workflows/build-apk.yml` — GitHub Actions workflow to build `app-debug.apk`
- `app/src/main/assets/` — Offline PWA files (`index.html`, `manifest.json`, `sw.js`, `logo.png`, `icon.svg`)
- `app/src/main/java/com/songstudio/app/MainActivity.kt` — Android WebView with Blob/JSON/TXT download & file chooser support
