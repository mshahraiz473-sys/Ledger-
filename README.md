# Ledger Android App — GitHub Build Project

This repository is a Kotlin + Jetpack Compose Android app designed to work offline.

## Features currently implemented
- Dark navy and electric-blue interface
- Dashboard totals: balance, income, expenses, give and receive
- Add, edit and delete transactions
- Separate Give and Receive people lists with phone and address
- Person-linked Give/Receive entries
- Search transactions
- Personal diary: add, edit, favourite and delete notes
- Reports and CSV export
- Currency symbol setting
- JSON backup and restore through Android's file picker
- Local on-device storage; no account or internet required for normal use

## Build an APK on GitHub
1. Upload the contents of this project to the root of a GitHub repository (keep the `.github/workflows/build.yml` file).
2. Open the repository's **Actions** tab.
3. Select **Build Ledger APK** and press **Run workflow**, or push a commit to `main`.
4. Wait for the run to finish successfully.
5. Open the successful run and download the **Ledger-APK** artifact.
6. Extract the downloaded artifact ZIP and install `app-debug.apk` on your Android phone.

## Important status
This is a debug APK build project. The APK has not been compiled or device-tested in this environment. GitHub Actions must complete successfully before the APK can be considered built. A production release should also be tested on real devices and signed with a release key.

## Not implemented
Cloud sync/login, biometric or PIN lock, photo receipts, voice notes, and PDF reports are not included in this offline version.
