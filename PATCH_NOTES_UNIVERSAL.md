# DynamicIsland 0.1.17 Release Universal Patch

## Changes
- Package allow/block filtering is bypassed; all app packages are eligible for notification handling.
- The app-filter settings page clears the saved block/allow list and reports all apps enabled.
- Universal notification mode is forced on, including silent notification cards.
- iMotion long-press no longer hides the pill. Existing tap/drag gestures remain.
- The pill is no longer suppressed solely because the device is on the keyguard or dozing.
- Opening the notification shade / Quick Settings no longer fades or shrinks the pill away.
- Event cards continue to be collected while Quick Settings is open.
- Added Wi-Fi and Bluetooth on/off toggle events, alongside existing hotspot, rotation, DND, airplane mode, power saving, torch and battery events.
- Release identity retained as 0.1.17 (versionCode 124; higher than the supplied 0.1.17 base build so it can be installed as an update).

## Build
Requirements: JDK 17, Android SDK Platform 36, Android Gradle Plugin dependencies, and network access on first Gradle sync.

```bash
./gradlew assembleDebug
```

Debug APK output:
`app/build/outputs/apk/debug/app-debug.apk`

## Important limits
- This source patch has not been compiled or device-tested in this environment. The Gradle wrapper could not download Gradle 8.14.3 because network DNS access is unavailable here.
- AOD visibility depends on the device's SystemUI window policy and whether the display is in doze versus fully asleep. It needs testing on the target ROM.
- Android/system notifications with no readable content, protected full-screen call/alarm UIs, and specialized ongoing notifications may continue to use their dedicated handlers or remain excluded; forcing all notification packages does not make every OS event a normal notification card.
