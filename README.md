# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 32)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v32 (includes v31):**
  - **Formatted Gmail Reader & Inline Images:** Full-screen HTML `WebView` reader with zoom, clickable links, resolved inline `cid:` JPGs (no more `[image: ...]` or `*bold*` artifacts), and downloadable/shareable email attachments
  - **Home Screen Mail Preview:** Compact `Student Mail` card right on Home showing the latest 3 inbox emails (or 1-tap `Connect` shortcut)
  - **Classroom Sync Fix & Error Diagnostics:** Clears stale cached tokens after `addScopes`, prioritizes `Current Sem` first (`concurrency 2` + retry), paginates all feeds, keeps attachment-only announcements, surfaces any exact HTTP/API error banner with `Reconnect & Allow All Scopes`, and aggregates unique docs across `Material`, `Message`, `Task`, and `Submitted`
  - **Subject Due Dates:** Each Classroom subject card now highlights the earliest pending/overdue assignment due date & title directly underneath the course name
  - **In-App Faculty Document Preview + Native Download:** Tapping any Drive PDF/Doc/Slide/Sheet, YouTube video, or link opens a full-screen `WebView` preview modal; 1-tap `Download` uses `drive.readonly` (requested on demand) to export Google Docs/Slides/Sheets to PDF or download raw files and open them natively via Android Share / PDF viewer
- **Kept from v30/v29/v28/v26/v25/v24/v23/v22/v21/v20:** Resumable Drive upload on assignments (with `Open Assignment` fallback for teacher-created coursework), Transient Submission Status (`6s`/`8s` auto-clear), per-account session pool + silent background pre-warm + instant parallel submit, Home redesign + South Mess menu (`1916d14`), Quick Settings Tile (`Mark Attendance`), Shake-to-Capture, Smart Alarm Sync, Semester Wrapped animated story cards + PNG share, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders, 3D logo intro, Dark Mode + Header Sign Out, `9:16` Banner A login, Android `Poppins` clipping fix, and expanded `Exams` cards
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `0d21639076437cde1a24701439a68815bebbf3d05d38f9afd2553b4158be4b77`
