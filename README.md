# Crypto Wallet (Android)

A Jetpack Compose Android portfolio tracker and Web3j testnet wallet built with **Hilt**, **Room**, **Coroutines/Flow**, and **Android Keystore–backed AES-256-GCM signing**.

> Testnet Only: Do not import mainnet keys holding real funds.

## Upgraded Toolchain (v5)
- **Gradle:** 9.9.4
- **Android Gradle Plugin (AGP):** 8.9.1
- **Kotlin & Compose Compiler Plugin:** 2.0.21
- **Annotation Processing:** KSP 2.0.21-1.0.27 (replaced `kapt`)
- **DI:** Hilt 2.52
- **Room:** 2.6.1
- **Android SDK:** `compileSdk 35`, `targetSdk 35`, `build-tools 35.0.0`, JDK 17

## Build
- GitHub Actions workflow at `.github/workflows/build-app.yml` builds `app/build/outputs/apk/debug/app-debug.apk`.
