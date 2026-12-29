# Abay Store — Android

Abay Store is an international Android app store with an Ethiopian identity.
This is the first Android version: Kotlin + Jetpack Compose, dark blue / gold
theme, Abay River inspired icon, home screen with search, categories,
featured apps (BunaChat and Buna VPN), and bottom navigation
(Home, Apps, Games, Profile).

- Package: `com.abaystore.app`
- Min Android: 7.0 (API 24) • Target/compile: API 34
- AGP 8.5.2 • Kotlin 2.0.20 • Gradle 8.9 • JDK 17

## Build the APK with GitHub (phone only, no computer)

1. Create a GitHub repository named `abay-store`.
2. Upload **all files inside this folder** to the repository root
   (not the zip itself). On the phone: open the repository →
   **Add file → Upload files** → choose the files → **Commit changes**.
   - Keep the folder structure, including the hidden `.github` folder —
     it contains the automatic build. If the phone upload skips hidden
     folders, create the file manually: **Add file → Create new file**,
     name it `.github/workflows/build-apk.yml`, and paste the contents
     of that file from this project.
3. Open the **Actions** tab. The "Build Abay Store APK" workflow runs
   automatically on every push to `main` (or tap **Run workflow**).
4. When it finishes with a green check, open the run and download the
   **abay-store-debug-apk** artifact — it contains `app-debug.apk`.
5. Install `app-debug.apk` on the phone (allow "Install unknown apps"
   for your browser/file manager when Android asks).

## Build on a computer (optional)

```bash
gradle assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

Note: this project ships without the Gradle wrapper jar; the GitHub
workflow installs Gradle 8.9 itself. If you open it in Android Studio,
it will offer to create the wrapper for you.

## Next steps

- Real app catalog + developer submissions with review before publishing
- Install/download flow for approved APKs
- Languages: English, Amharic, Arabic (RTL), Afaan Oromoo
