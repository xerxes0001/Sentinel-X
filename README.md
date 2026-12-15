# SentinelX

**A privacy-first Android security scanner.** Built with Kotlin, Jetpack Compose and Room.

SentinelX is an early-stage, user-directed scanner for Android 10+ (API 29+). It runs without root, a custom ROM, bootloader unlocking, or replacing Android.

> **Important:** SentinelX is not a complete or real-time antivirus. It cannot inspect other apps' private data, read kernel memory, or monitor every system call. An `UNKNOWN` result does not mean a file or app is safe.

## Features in this source release

### Android app
- Jetpack Compose dashboard and assistant.
- Scan files selected through Android Storage Access Framework (SAF).
- Scan multiple photos/videos selected through Android Photo Picker.
- Scan user-selected folders (read-only; capped at 10,000 files and 32 directory levels).
- Select cloud-provider files, including Google Drive when available in the system picker. Only user-selected items are accessible.
- Discover installed apps using package visibility and inspect readable APKs by SHA-256.
- Built-in EICAR test-file hash signature and permission-based risk heuristics.
- Conservative results: `MALICIOUS`, `RISKY`, or `UNKNOWN`; no claim that an unmatched item is safe.
- Room-backed scan history, cancellable scans, and plain-language explanations.

### Python research/security tools (`tools/`)
- APK ZIP and binary Android manifest inspection with resource limits; APKs are not executed.
- ECDSA P-256 signed threat-indicator bundle creation and verification, including tamper and rollback checks.
- ML feature extraction, dataset preparation, training and evaluation utilities.
- Copy-only quarantine and hash-verified restore primitives.
- Unit tests for APK inspection, signed indicators, ML feature schema and quarantine.

## Requirements
- Android Studio (stable release)
- JDK 21 selected as the **Gradle JDK** (Gradle 8.9 supports JVM 21)
- Android SDK Platform 35
- Android 10 / API 29 or newer device or emulator
- Gradle 8.9 for command-line builds

The Android module targets Java/Kotlin bytecode 17 while Gradle itself runs on JDK 21. These are separate settings.

## Open and run in Android Studio
1. Extract this repository.
2. In Android Studio choose **File → Open** and select the `SentinelX` folder containing `settings.gradle.kts`.
3. Set **Settings → Build, Execution, Deployment → Build Tools → Gradle → Gradle JDK** to JDK 21.
4. Let Android Studio sync and install Android SDK Platform 35 if prompted.
5. Select the `app` run configuration and a connected device/emulator.
6. Click **Run ▶**.

The original project does not include `gradlew` or `gradle-wrapper.jar`. For local command-line builds, install Gradle 8.9 and run `gradle assembleDebug` from the project root.

## Build a shareable debug APK with GitHub Actions
1. Create a GitHub repository and push this project.
2. Open the repository's **Actions** tab and run **Android CI** (or push to `main` / `master`).
3. When successful, open the workflow run and download the `SentinelX-debug-apk` artifact.
4. The APK is `app/build/outputs/apk/debug/app-debug.apk` inside that artifact.

This is a **debug APK** for testing/direct sharing. For a production release, configure secure release signing, review Android/Google Play policies, and test on supported devices. Never commit signing keys or passwords.

## Python tests
Run from the repository root: `python -m unittest discover -s tools/tests -v`. Optional ML dependencies: `python -m pip install -r tools/requirements-ml.txt`.

## Privacy and Android platform boundaries
- Selected file contents are read locally for hashing and are not uploaded by the Android app.
- Scan metadata (display name, size, SHA-256, timestamp) is stored in the app's private Room database.
- Gallery, file, folder and cloud-provider access is granted through Android pickers for selected items.
- Drive access depends on the Drive app/provider being installed and signed in; this is not unrestricted access to the entire Drive.
- No SMS-reading feature is included.
- `QUERY_ALL_PACKAGES` is declared because installed-app inventory is a core feature. Google Play distribution requires policy eligibility and declaration review.

## Known limitations
- Android scanning uses a bundled EICAR hash and permission-risk heuristics; Python signed-indicator tooling is not integrated into Android.
- No remote MalwareBazaar lookup or automatic signature updates.
- Python APK binary-manifest inspection is not ported into Android.
- No trained ML model is shipped; a trustworthy labelled dataset and validation are required.
- Android quarantine/restore UI, scheduled WorkManager scans and real-time protection are not included.
- Android unit tests and APK build must pass in CI and the app must be tested on physical devices before claiming a verified release.

See [DEVELOPMENT_STATUS.md](DEVELOPMENT_STATUS.md) for implementation status.
