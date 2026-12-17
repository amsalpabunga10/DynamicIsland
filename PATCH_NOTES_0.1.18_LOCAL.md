# Dynamic Island 0.1.18 local patch

Based on the uploaded `dynamicisland-main.zip` source tree.

## Changes
- Added independent landscape camera alignment offsets (X/Y, -80..+80 dp) to the Position settings page. The offsets are applied in the island's upright coordinate system for either left- or right-edge camera placement.
- Added a reset action for the landscape alignment offsets.
- Added `FLAG_SHOW_WHEN_LOCKED` to the island window so Android can display the island window over keyguard. Lock-screen notification visibility still remains subject to Android/SystemUI notification privacy policy; this patch does not bypass private-notification redaction or device security.
- Kept universal notification mode enabled in `ModuleSettings`: all notifications and silent notification cards are enabled. Incoming-call cards and third-party call support remain enabled by the existing defaults.
- Kept the app filter disabled: the Apps page clears legacy allow/block-list preferences and `appAllowed()` allows all packages.
- Bumped app version to 0.1.18 / versionCode 125.

## Build status
Source-level XML validation passed. Release build was attempted with the included Gradle wrapper, but the environment could not resolve `services.gradle.org` to download Gradle 8.14.3 (network unavailable). Therefore this archive is source-only and has not been verified by a successful Android build or on-device runtime test.
