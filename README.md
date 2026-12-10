# Local Chess Arabic — Android 14 compatibility update

Java Android project for local two-player chess on one phone.

## What changed in this repair
- Raised `targetSdk` from 28 to 35 (Android 15 API level) to remove the legacy-target restriction that triggered Android's old-app warning on modern devices.
- Kept `minSdk 23` and Java-native implementation.
- Added Arabic app label and RTL support.
- Disabled app backup for this local-only game.
- Bumped version to 1.1 / versionCode 2.
- Kept the existing local pass-and-play chess implementation and its rules/UI.

## Build
Import this folder as a Gradle Android project in your IDE, or push to GitHub and run Actions (workflow included). Requires JDK 17 and Android SDK platform 35.

## Note
Changing target SDK addresses the legacy-target warning/restriction; it does not guarantee Play Protect will never show a separate risk notice for a sideloaded APK. This project ZIP was checked for archive integrity; an APK build/device install was not performed in this environment.
