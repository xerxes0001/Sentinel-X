# SentinelX

A privacy-first Android security scanner, in early development. The design and the build scaffolding are published here first. The app source and the Python tooling are not published yet.

## What this repository contains today

Documentation and Gradle scaffolding only:

- `README.md`, `DEVELOPMENT_STATUS.md`, `CONTRIBUTING.md`, `RELEASE_CHECKLIST.md`, `SECURITY.md` — the design, the plan and the working rules.
- `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties` — build configuration for the planned Android module: Android Gradle Plugin 8.7.3, Kotlin 2.0.21, Compose and KSP.
- `.gitignore` — build output, local SDK paths and signing material.

## What is not here yet

- **No Android app source.** There is no `app/` module, no Kotlin file and no Compose UI in the tree. `settings.gradle.kts` already includes `:app`, so a Gradle sync or build fails until that module is published.
- **No Gradle wrapper.** No `gradlew`, no `gradle-wrapper.jar`.
- **No Python tooling.** No `tools/` directory: no APK inspection, no signed threat-indicator bundles, no ML pipeline.
- **No tests.** Neither Android nor Python tests are present, and no test run from this repository is claimed anywhere in the docs.
- **No trained model and no APK.**

## What SentinelX is meant to be

A user-directed scanner for Android 10 (API 29) and newer that runs without root, a custom ROM, bootloader unlocking or replacing Android. It scans what the user picks — files, photos, folders, installed apps — and answers with three verdicts: `MALICIOUS`, `RISKY` or `UNKNOWN`. It never calls an unmatched item safe.

It is not a real-time antivirus and will not claim to be one. A normal Android app cannot read other apps' private data, inspect kernel memory or watch every system call, so the design stays inside those limits.

## Roadmap

1. **Publish the Android module** (`app/`): Compose dashboard, Storage Access Framework file and folder scanning, Photo Picker multi-select, streaming SHA-256, installed-app inventory, the bundled EICAR test hash, permission-based risk heuristics, Room-backed scan history and cancellable scans.
2. **Publish the Python tools** (`tools/`): APK ZIP and binary manifest inspection, ECDSA P-256 signed threat-indicator bundles with tamper and rollback checks, ML feature extraction and training utilities, copy-only quarantine and restore, each with unit tests.
3. **Make the build reproducible**: add the Gradle wrapper and a GitHub Actions workflow that builds the debug APK and runs the Android and Python test suites.
4. **Verify on hardware**: install on an Android 10+ device and work through `RELEASE_CHECKLIST.md`.
5. **After that, and only with evidence**: on-device signature updates and a trained detector, once a labelled dataset and a real validation exist.

There are no dates here. Each step lands when it is tested, and this README changes with it.

## Design boundaries

These are commitments for the code as it lands, not features in the tree today:

- Selected file contents are read locally for hashing and are not uploaded.
- Access comes from Android pickers, per selected item. No blanket gallery, storage or Drive access, and no broad Drive API scopes.
- Scan metadata (display name, size, SHA-256, timestamp) stays in the app's private database.
- `QUERY_ALL_PACKAGES` is declared only because installed-app inventory is a core feature; Google Play distribution would need policy eligibility and a declaration review.
- No SMS-reading feature.
- Quarantine is copy-only and restore is hash-verified.

## Requirements for the planned Android build

- Android Studio (stable release)
- JDK 21 set as the **Gradle JDK** (Gradle 8.9 supports JVM 21)
- Android SDK Platform 35
- Gradle 8.9 for command-line builds
- An Android 10 / API 29 or newer device or emulator

The Android module will target Java/Kotlin bytecode 17 while Gradle itself runs on JDK 21. Those are separate settings.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Two rules matter most: never describe an item as safe only because no signature matched it, and never describe a capability the tree does not contain.

See [DEVELOPMENT_STATUS.md](DEVELOPMENT_STATUS.md) for the current state, and [SECURITY.md](SECURITY.md) for how to report a vulnerability.
