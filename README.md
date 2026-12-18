# Ledger Android Project

This repository is configured to build the Ledger debug APK with GitHub Actions.

## Build APK on GitHub
1. Upload the contents of this ZIP to the root of a new GitHub repository.
2. Make sure the default branch is named `main`.
3. Open the **Actions** tab.
4. Select **Build Ledger APK** and run it, or wait for the build after pushing to `main`.
5. Open the successful workflow run and download the **Ledger-APK** artifact.

The APK is generated at `app/build/outputs/apk/debug/app-debug.apk`.

## Build configuration
- Java target: 17
- Kotlin JVM target: 17
- Gradle: 8.9
- Android Gradle Plugin: 8.7.3

This is a development/debug APK, not a signed Play Store release.
