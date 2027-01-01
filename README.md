# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 30)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v30:**
  - **Student Mail (Gmail):** Native Google Sign-In, inbox search, `All` / `Important` / `Unread` filter chips, `SRMAP` highlight badge, decoded message reader bottom sheet, and `Open in Gmail`
  - **Google Classroom:** Strict current-semester subject filter (`Current Sem` vs `All Active`), 4-tile summary bento, `Classes` / `Messages` / `Tasks` / `Docs` segmented tabs, course detail bottom sheet, and resumable document upload (`expo-document-picker` → Google Drive v3 → Classroom `modifyAttachments`, with graceful fallback to Drive + `Open Assignment` on teacher-created coursework)
- **Kept from v29/v28/v26/v25/v24/v23/v22/v21/v20:** Transient Submission Status (`6s`/`8s` auto-clear), per-account session pool + silent background pre-warm + instant parallel submit, Home redesign + South Mess menu (`1916d14`), Quick Settings Tile (`Mark Attendance`), Shake-to-Capture, Smart Alarm Sync, Semester Wrapped animated story cards + PNG share, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders, 3D logo intro, Dark Mode + Header Sign Out, `9:16` Banner A login, Android `Poppins` clipping fix, and expanded `Exams` cards
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `03f7f2b193a3cfa789d900bfc2080d5fe0740a5de810744ec3e9d5afa7d8ca59`
