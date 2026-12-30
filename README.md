# Student Portal — Android APK

Built from `StoreVia/Srmapi-Native` with exact `StudentPortal-Direct` zip-style UI, app logo/icon, and a clean 5-tab bottom navigation bar.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 11)
- **App Name:** Student Portal
- **Package ID:** `com.srmapi.student` *(installs side-by-side with Play Store `com.srmapi.app`)*
- **Bottom Nav Bar (5 tabs):** Attendance, Timetable, Marks, Capture *(renamed from Att Code)*, Feedback
- **Inline Zip Segments & Header Profile:**
  - `Attendance` → `Subjects | Hourly | History`
  - `Timetable` → `Timeline | Week grid` + `Registered subjects` accordion
  - `Marks` → `Internals | Past | Results | CGPA`
  - Top-right initials avatar → `Profile` (with Reconnect session, Switch account, Sign out)
- **Zip-Style UI & Fixes:** Rebuilt header, SVG ring hero with campus banner, expandable attendance cards with inline `Attend`/`Miss`/`OD-ML` steppers, timeline slots with `NOW`/`NEXT` badges, grouped accordion cards, Feedback & Capture cards, Android input focus/typing fix, zip launcher icon & splash screen (`#0B1220`)
- **Android:** `minSdk 24` → `targetSdk 36`
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `7ff33b1bcd88d9a115cb6b61aa48b4bde9d1f596f50b6397d2bd59d33e5285ca`
