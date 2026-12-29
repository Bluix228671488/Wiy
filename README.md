# WiFi Key Finder

Android Studio project, Kotlin + Jetpack Compose.

## Build APK online with GitHub Actions
1. Create a new GitHub repository and upload all files from this folder, including `.github/workflows/build-apk.yml`.
2. The workflow needs the Gradle wrapper (`gradlew`, `gradlew.bat`, and `gradle/wrapper/gradle-wrapper.jar`).
3. In the repository, open Actions → Build Android APK → Run workflow.
4. When it finishes, open the run and download the `WiFiKeyFinder-debug-apk` artifact.
5. Extract the downloaded artifact ZIP; it contains `app-debug.apk`.

## Build locally
Open this folder in Android Studio with JDK 17 and Android SDK 35, then build `:app:assembleDebug`.

## Android limitation
A normal third-party app cannot read saved Wi-Fi passwords from Android's protected credential store. This app opens system Wi-Fi settings and guides the device owner through Android's built-in Share network screen, which may display a QR code and, depending on Android/OEM version, the password.
