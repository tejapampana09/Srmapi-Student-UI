# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 26)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v26:**
  - **Android Quick Settings Tile (`Mark Attendance`):** Pull down notification shade → **Edit** → drag **Mark Attendance** next to WiFi/Torch; 1 tap opens `studentportal://submit-code?autofocus=1` directly with the code keyboard open
  - **Shake-to-Capture:** Shake phone twice inside the app (any screen, including the app's Home screen) to vibrate gently and jump straight to Capture with the keyboard open *(foreground-only to save battery & avoid OxygenOS background kills; toggleable in Settings)*
  - **Smart Alarm Sync (First Class Based):** Reads tomorrow's timetable + holiday/break calendar (`Winter Break`, `Summer Break`, weekends → *"No alarm needed!"*), calculates `firstClass - 60/75/90 min`, and opens Android Clock via `ACTION_SET_ALARM` (on both Timetable & Settings)
  - **Semester Wrapped (Animated Video-Style Stories + Share):** 6 full-screen kinetic gradient story slides with animated progress bars, floating orbs, hold-to-pause, tap left/right & swipe navigation, plus a shareable PNG summary poster (`react-native-view-shot` + `expo-sharing`) launched from Home & More
- **Kept from v25/v24/v23/v22/v21/v20:** Android Home Screen Widget (`PortalWidgetProvider`), Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders, preferred-tab sign-in / direct sign-out, 3D extruded logo intro, zero white flashes, Android `Poppins` clipping fix, Header Dark Mode toggle + Sign Out, persistent `#090D16` dark mode, matched glass navbars, `9:16` Banner A login, edge-to-edge keyboard fix, 1s subject hero ticker, expanded rounded `Exams` cards, and on-device multi-account capture
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `a5d598cd10bf33fc4a7da3cd45a098b871b61b9d05748db13105c7e92d9c43b4`
