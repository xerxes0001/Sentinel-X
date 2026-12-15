# First device-build checklist

- [ ] Open the project in Android Studio with JDK 17 and Android SDK 35 installed.
- [ ] Generate the Gradle 8.9 wrapper if needed (`gradle wrapper --gradle-version 8.9`).
- [ ] Sync and run Android unit tests (`testDebugUnitTest`).
- [ ] Install on an Android 10+ test device.
- [ ] Scan a known EICAR test file and verify it is reported as the EICAR test signature (use only the standard harmless EICAR test string).
- [ ] Scan a folder containing ordinary files and confirm they show UNKNOWN unless they match the bundled test signature.
- [ ] Scan installed apps; confirm inaccessible APKs are skipped without crashing.
- [ ] Test cancellation during a large scan and rotate the device during a scan.
- [ ] Confirm scan history is local and survives app restart.
- [ ] Review QUERY_ALL_PACKAGES eligibility before any Google Play submission.
- [ ] Do not publish claims of real-time/system-wide protection or a validated ML detector until those capabilities are implemented and tested.
