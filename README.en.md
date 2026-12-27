# PWA Dock · PWA2APP

[简体中文](README.md) · English

An Android website/PWA container and launcher. Save a trusted website in a dock and open it in Mozilla GeckoView or create a launcher shortcut. It is not a compiler that turns web code into independent APKs, and not every website is guaranteed to work like a native app.

## Features

- Save a URL and optional name; attempt to discover site icon/theme color.
- Per-site session context in GeckoView with Open, Shortcut, Clear session and Delete actions.
- Web file/permission requests, native form prompts, download and notification paths; actual support depends on the site, GeckoView and Android permissions.
- Fluent-inspired Compose interface and keyboard inset handling.

## Build

Android 8.0 (API 26)+ on ARM64. Use Android Studio and JDK compatible with Gradle 9.4.1 and Android SDK API 36 (minor 1); Java 17 source target.

```bash
git clone https://github.com/NornsInteractive/PWA2APP.git
cd PWA2APP
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

Use `gradlew.bat` on Windows. Debug APK: `app/build/outputs/apk/debug/`. Run via Android Studio or install on your own test device. Releases require a signing configuration; upgrades require matching signatures.

## Example

1. Open PWA Dock and enter a trusted URL in **PWA URL**, e.g. `https://example.com`.
2. Optionally set **App Name (optional)** to Example; choose **Save app**. A saved site card should appear.
3. Select **Open** to enter GeckoView, or **Shortcut** to request an Android launcher entry.
4. Respond to web permissions intentionally. **Clear session** or **Delete** can remove saved site/session data or login state; review before confirming.

## Troubleshooting and boundaries

- Page fails to load: check HTTPS, connectivity and site compatibility before granting additional permissions. Cleartext traffic is allowed by the manifest but should never be used for credentials/sensitive content.
- Logins, camera, microphone, location and notifications depend on site and system authorization. A shortcut is not a separate APK and does not guarantee background push, offline service workers or every web API.
- The container is not a general-purpose security sandbox for untrusted sites; external navigation or download prompts may occur.
- This guide follows current source and Gradle settings; no fresh APK or real-device test was performed.

Source: [MainActivity.kt](app/src/main/java/com/norns/pwa2app/MainActivity.kt), [manifest](app/src/main/AndroidManifest.xml), [app Gradle](app/build.gradle.kts). No standalone root LICENSE was found; dependencies such as GeckoView have their own licenses.
