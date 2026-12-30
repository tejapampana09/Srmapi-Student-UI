# Student Portal — Android APK

Built from `StoreVia/Srmapi-Native` with exact `StudentPortal-Direct` zip-style UI, centered 3D realistic app icon, splash & reload status bar, Home dashboard, class notification reminders, and a clean 6-tab bottom navigation bar.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 12)
- **App Name:** Student Portal
- **Package ID:** `com.srmapi.student` *(installs side-by-side with Play Store `com.srmapi.app`)*
- **Bottom Nav Bar (6 tabs):** Home, Attendance, Timetable, Marks, Capture *(renamed from Att Code)*, Feedback
- **New in v12:**
  - **Centered 3D Realistic App Icon:** Sculpted metallic sapphire hexagonal `S` emblem mathematically centered in Android adaptive circle/squircle safe zone on `#0C141F`
  - **Opening Splash Screen:** Seamless `#0C141F` animated opening splash matching native Android 12+ splash screen
  - **Reload / Sync Status Bar:** Spinning header refresh icon + `Updating from SRM…` / `Connected to SRM` pills
  - **Zip Home Screen:** Date eyebrow, greeting, SVG ring hero with campus banner, `CGPA` & `Classes today` stat cards, upcoming timeline slots (`NOW`/`NEXT`), and `Attendance watch` top 3 lowest subjects
  - **Class Notification Reminders:** Toggle in Profile (`On this device → Class reminders`, 10 min before class · next 7 days) via `expo-notifications`
- **Inline Zip Segments & Header Profile:**
  - `Attendance` → `Subjects | Hourly | History`
  - `Timetable` → `Timeline | Week grid` + `Registered subjects` accordion
  - `Marks` → `Internals | Past | Results | CGPA`
  - Top-right initials avatar → `Profile` (with Class reminders, Reconnect session, Switch account, Sign out)
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `87ddf789a7afb28b84332cc1180dd6a53df0fa6b1f020027f05a416298b9c4f1`
