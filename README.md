# RuView Mobile (Android RSSI Edition)

An Android-native experimental companion inspired by RuView. It samples the RSSI of the phone's **currently connected Wi-Fi access point**, smooths the signal, lets the user establish a short baseline, displays a signal-history graph, and exports CSV. It does not collect CSI.

## What this build does / does not do

- Does: live connected-AP RSSI sampling while the app is visible, simple signal-change index, manual baseline, graph, CSV export.
- Does not: true CSI capture, multi-antenna channel measurements, through-wall human detection, reliable occupancy/person counting, breathing/heart-rate measurement, fall detection, or 17-keypoint pose estimation.
- The signal-change index is an experimental indicator, **not a human detector**. A phone moving, a door closing, interference, router power control, and other RF changes can all alter RSSI.

## Build and install

1. Install Android Studio (current stable) on a computer.
2. Open this `RuViewMobile` folder as an existing project.
3. Let Android Studio install the Android Gradle Plugin / SDK components if prompted (compile SDK 35).
4. Connect the Moto G56 5G with USB debugging enabled, or use Android Studio's wireless debugging.
5. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**, then install the generated debug APK.

No root, external hardware, cloud account, or backend is used. This source project targets Android 8+ and target SDK 35. The user's Android 16 phone is within the target range.

## Phone setup

- Connect the phone to the Wi-Fi network you want to observe.
- Enable Android Location services and grant RuView Mobile the **precise location while using the app** permission. Android requires location permission for Wi-Fi signal details on supported versions; the app does not request GPS location or transmit it.
- Keep the app open during a measurement. Sampling pauses when the app is backgrounded; Android background execution is intentionally not claimed in this first build.
- Tap Start, keep the phone still for at least 10 seconds, tap Calibrate, then compare signal changes while moving around.

## Technical note

RuView's full sensing pipeline relies on CSI from supported radios / ESP32 sensor nodes. Standard Android application APIs expose connection RSSI but do not expose the per-subcarrier CSI needed by the original pipeline. Android Wi-Fi scan results are also permission-gated and throttled, so this first build avoids pretending that repeated scans are a high-rate sensor. It reads the connected link's RSSI instead.

## Project details

- Package: `com.ruview.mobile`
- Version: `0.1.0`
- Min SDK: 26
- Compile SDK: 35
- Language: Kotlin
- UI: native Android Views; no third-party runtime dependencies

This is an independent Android adaptation, not an official RuView release. RuView is MIT-licensed; see the upstream repository for its license and attribution requirements: https://github.com/ruvnet/RuView

## Build an APK with GitHub Actions (no Android SDK on your own computer)

The repository includes `.github/workflows/android.yml`. Upload this project to a GitHub repository, open **Actions → Build Android APK → Run workflow**, and download the `RuViewMobile-debug-apk` artifact from the completed run. The APK is a debug build intended for personal testing; Android will ask you to allow installation from the browser/files app. Review the workflow and source before installing.
