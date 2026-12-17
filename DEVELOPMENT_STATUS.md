# SentinelX development status

Last updated: 2026-12-17

## Where the project stands

SentinelX is published at the design-and-scaffolding stage. This repository holds documentation, Gradle build configuration and a `.gitignore`. It does not hold app source, Python tooling, tests, a Gradle wrapper, a trained model or a built APK. Nothing in this repository has been compiled, run or tested, and no test results are claimed.

## In the repository today

- Documentation: `README.md`, `DEVELOPMENT_STATUS.md`, `CONTRIBUTING.md`, `RELEASE_CHECKLIST.md`, `SECURITY.md`.
- Build configuration: `build.gradle.kts` (Android Gradle Plugin 8.7.3, Kotlin 2.0.21, Compose, KSP), `settings.gradle.kts`, `gradle.properties`.
- `.gitignore`.

`settings.gradle.kts` includes the `:app` module. That module is not in the tree, so Gradle sync and builds fail until it is published.

## Not in the repository yet

- Android app source: no `app/` module, no Kotlin, no Compose UI.
- Gradle wrapper: no `gradlew` or `gradle-wrapper.jar`.
- Python tooling: no `tools/` directory, no APK inspection, no signed-indicator bundle tooling, no ML pipeline, no quarantine/restore primitives.
- Tests: none, Android or Python.
- CI: no `.github/workflows`.
- A trained ML model, a signed release, and any APK artifact.

## Verification status

- No Android build, unit test, APK assembly or device run has been performed from this repository. The Android SDK and Gradle tooling needed for that are not set up here.
- No Python test suite is present in this repository, so no pass count is reported.
- Earlier revisions of this file quoted a Python test count and listed app features as "implemented in the delivered source". Those lines are removed: the tests and the source they referred to are not published here, so neither can be seen or rerun from this repository.

## Planned increments

1. Publish the `app/` module: Compose dashboard, SAF file and folder scanning with traversal limits, Photo Picker multi-select, streaming SHA-256, installed-app inventory, EICAR test hash, permission-based heuristics, MALICIOUS / RISKY / UNKNOWN verdicts, Room scan history, cancellable scans.
2. Publish `tools/`: APK ZIP and binary manifest inspection with resource limits, ECDSA P-256 signed threat-indicator bundles with tamper and rollback checks, ML feature extraction and training utilities, copy-only quarantine and hash-verified restore, plus unit tests for each.
3. Add the Gradle wrapper and a GitHub Actions workflow that runs both test suites and uploads a debug APK artifact.
4. Run `RELEASE_CHECKLIST.md` on a physical Android 10+ device and record the results here.
5. Only then: on-device signature updates and a trained detector, once a labelled dataset and a real validation exist.

## Design boundaries

- Verdicts are conservative: `MALICIOUS`, `RISKY` or `UNKNOWN`. There is no "safe" verdict, and an unmatched hash is never reported as clean.
- Access is granted per selected item through Android pickers; no blanket gallery, storage or Drive access, and no broad Drive API scopes.
- Scan metadata stays in the app's private Room database.
- No kernel access, no inspection of other apps' private data, no system-call monitoring. A normal Android app cannot obtain those capabilities, and SentinelX does not claim them.
