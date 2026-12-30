# Student Portal — Android APK

Built from `StoreVia/Srmapi-Native` with exact `StudentPortal-Direct` zip-style UI, cleanly centered original zip logo (no white halo), exact zip entry splash screen, Home dashboard, class notification reminders, and a clean 6-tab bottom navigation bar.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 13)
- **App Name:** Student Portal
- **Package ID:** `com.srmapi.student` *(installs side-by-side with Play Store `com.srmapi.app`)*
- **Bottom Nav Bar (6 tabs):** Home, Attendance, Timetable, Marks, Capture *(renamed from Att Code)*, Feedback
- **Updated in v13:**
  - **Original Zip Logo (Centered, Halo-Free):** Restored the exact original `portal_logo.png` / `512x512.png` blue hexagon-`S` emblem with crisp edges (no white halo), centered in Android adaptive circle/squircle safe zone (`46%` height) on `#090D16`
  - **Exact Zip Entry Splash Screen:** `#F2F6FF` light background + centered `96×96` original blue logo with breathing `opacity 1 ↔ 0.52` pulse (`portal-fade`), matching native Android 12+ splash seamlessly
  - **Zip Header Loading Pulse:** Header logo pulses gently (`opacity 1 ↔ 0.52`, `.loading-mark`) alongside `Updating from SRM…` / `Connected to SRM` text status
- **Included Features:**
  - **Zip Home Screen:** Date eyebrow, greeting, SVG ring hero with campus banner, `CGPA` & `Classes today` stat cards, upcoming timeline slots (`NOW`/`NEXT`), and `Attendance watch` top 3 lowest subjects
  - **Class Notification Reminders:** Toggle in Profile (`On this device → Class reminders`, 10 min before class · next 7 days) via `expo-notifications`
  - `Attendance` → `Subjects | Hourly | History`
  - `Timetable` → `Timeline | Week grid` + `Registered subjects` accordion
  - `Marks` → `Internals | Past | Results | CGPA`
  - Top-right initials avatar → `Profile` (with Class reminders, Reconnect session, Switch account, Sign out)
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `4f77bfa653a059e4a461120bf3cf28431781cfd147e373bb9e18d363c85ceeb6`
