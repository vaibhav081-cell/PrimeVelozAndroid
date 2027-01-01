# PrimeVeloz Android app

This is a starter Android WebView app for the PrimeVeloz Roblox Session Portal.

## What it does
- Opens https://visionary-valkyrie-ccfdae.netlify.app/
- Adds a branded dark header and loading indicator.
- Supports Android back navigation.
- Uses HTTPS and enables JavaScript/DOM storage for the website.

## Build an APK from an Android tablet (free cloud build)
1. Extract this ZIP.
2. Create a free GitHub account at https://github.com/ if you don't already have one.
3. Create a new **public** repository named `PrimeVelozAndroid` (public is needed for the simplest free GitHub Actions access).
4. Upload the extracted project files and folders to the repository. Keep the `.github/workflows/build-apk.yml` path intact.
5. Open the repository's **Actions** tab and select **Build PrimeVeloz APK**.
6. Tap **Run workflow**. When it finishes, open the run and download the `PrimeVeloz-debug-apk` artifact.
7. Extract the downloaded artifact ZIP to get `app-debug.apk`.

## Important
- This is a WebView wrapper, so the website's current design and features are shown inside the app. It does not rewrite the website's pages into a new native interface.
- The debug APK is for testing/sideloading, not a Play Store release. A signed release build would need a signing key.
- Do not put passwords, API keys, or other secrets in this repository.
- The APK cannot be built inside this chat runtime; GitHub Actions performs the build.
