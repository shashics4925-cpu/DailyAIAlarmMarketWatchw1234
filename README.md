# Daily AI Alarm + Market Watch (Android source)

## Current status
This is a prototype Android app source project. It is **not a finished or device-tested app** and no APK is included.

## Implemented in source
- Basic Android screen and five locally saved watchlist symbol slots.
- Optional closing-report preference.
- WorkManager periodic worker (15-minute periodic scheduling; Android may delay it).
- Yahoo Finance chart-endpoint prototype for market snapshots.
- RSI and Ichimoku calculation helpers.
- Notification channel and test notification.
- GitHub Actions workflow to attempt a debug APK build in CI.

## Not implemented / not guaranteed
- Automatic control of an existing alarm in Android Clock: not implemented.
- Data-source coverage/accuracy for every requested Indian index is not verified; Yahoo Finance symbols may fail or be delayed.
- The worker is not an exact clock scheduler. It runs periodically and checks broad report windows, so reports may be late or missed due to Android scheduling, battery saver, or network availability.
- Not tested on Motorola Android 15 or other real devices.
- No live feed credentials or licensed market-data service configured.

## Build in GitHub Actions
1. Upload this folder's contents to a GitHub repository (repository root must contain `settings.gradle`, `build.gradle`, and `app/`).
2. Open **Actions** and select **Android APK Build**.
3. Run workflow. If it succeeds, download the `DailyAIAlarmMarketWatch-debug-apk` artifact.

## Local build
Requires JDK 17 and Android SDK platform 35/build tools installed, plus Gradle 8.9. From project root run:

```bash
gradle --no-daemon assembleDebug
```

APK output (if successful): `app/build/outputs/apk/debug/app-debug.apk`.

## Permissions
The app uses internet access for data requests and notification permission (Android 13+). It does not currently request accessibility permission because alarm-switch automation has not been implemented.
