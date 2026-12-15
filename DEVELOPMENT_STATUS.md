# SentinelX development status — Android integration increment

## Implemented in the delivered source

- Native Kotlin / Jetpack Compose app for Android 10+.
- User-authorized single-file scanning and streaming SHA-256 hashing.
- Multi-select Gallery photo/video scanning through Android Photo Picker (selected items only).
- Google Drive / cloud-provider file selection through Android Storage Access Framework when the provider is installed and signed in; selected files are streamed locally for hashing.
- User-authorized SAF folder-tree scanning with traversal limits.
- Installed-app inventory and APK SHA-256 scanning where Android grants read access.
- Local EICAR test hash matching and explainable permission-risk heuristics.
- Conservative MALICIOUS / RISKY / UNKNOWN results; no false SAFE verdict.
- Room scan history, copy hash, delete entry, clear history, and cancellable scans.
- Python APK static inspection, signed indicator database tooling, ML data/training pipeline, and copy-only quarantine/restore.

## Verification

- Python tools: 26/26 tests passed in the delivered workspace.
- Android unit tests added for EICAR, unknown hashes, and permission heuristics, but could not be executed in this environment.
- APK compilation, device installation, and real-device permission behavior have not been verified here because Android SDK / Gradle tooling is not installed in this environment and the original starter archive lacked the Gradle wrapper JAR.

## Access and privacy boundaries

- Gallery and cloud-file access are granted per selected item by Android pickers; SentinelX does not request blanket gallery, storage, or Google Drive access.
- Google Drive access depends on the Drive app/provider being available in the Android file picker. SentinelX does not use broad Google Drive API scopes.
- No SMS permission or SMS-reading feature is included.

## Not implemented / not claimed

- No trained ML model (no validated labelled corpus was supplied).
- Android-side signed threat-bundle verification and remote MalwareBazaar lookup.
- Android APK binary-manifest static analysis (the Python tool supports it).
- Android quarantine/restore UI, scheduled WorkManager scans, or real-time protection.
- No kernel access, private-data inspection, or system-call monitoring; normal Android apps cannot obtain those capabilities.

## Version 0.3.0 changes

- Installed-app scoring rewritten. Verdicts are now Dangerous, Risky, Worth a look, Nothing suspicious, Built in (system app) and No match (files). There is still no "safe" verdict.
- Scoring uses what an app has actually been *granted* (not just requested), whether an accessibility service is switched on, device-admin status, and where the app was installed from. Apps from a trusted store have their score halved; sideloaded apps get extra weight. Specific combinations (text messages plus screen control) add more.
- System apps are no longer flagged and no longer get an uninstall button. They are skipped in scan history.
- Every result carries a list of plain-language reasons; the assistant reads from them.
- UI redesigned: calm light/dark theme, serif headline, list-style actions, grouped results ("Worth a look" first; the rest collapsed), app icon, "Made by Indraneel" in the header, footer and assistant.
- ThreatEngine logic checked with a standalone Kotlin run (11 checks). The Android code and Compose UI still need a build and a run on a device.


## Repository packaging note (2026-12-16)

- The 26 Python tests were rerun from the repository root and passed in the packaging environment.
- Android Gradle compilation and Android unit tests have not been verified here because Android SDK and Gradle are not installed.
- A GitHub Actions workflow is included to build the Android app on a GitHub-hosted runner and upload the debug APK as a workflow artifact.
