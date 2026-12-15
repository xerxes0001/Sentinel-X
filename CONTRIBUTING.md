# Contributing

1. Open an issue describing the bug or proposed change.
2. Keep changes focused and document Android permission/privacy implications.
3. Run Python tests: `python -m unittest discover -s tools/tests -v`.
4. For Android changes, run `gradle testDebugUnitTest` and `gradle assembleDebug` with JDK 21, Gradle 8.9 and Android SDK 35.
5. Never commit credentials, signing keys, private malware samples or personal data.

Do not describe an item as safe solely because no signature matched.
