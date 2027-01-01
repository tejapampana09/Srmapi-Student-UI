# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — public direct download (and auto-installed in-app starting on **v34+**).

## Build Details (v1.1.1 / versionCode 36)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v36:**
  - **0ms Disk Caching + Delta Sync:** Gmail (inbox + last 12 opened bodies), Home `Student Mail` preview, and Classroom (courses + posts + cached topics) load instantly from disk with `"Synced Xm ago"`, refreshing only new emails/posts incrementally
  - **Classroom Update Notification Alerts:** Local alerts for new announcements, assignments & materials (baseline-silent on first sync, deduped via persisted IDs, checked automatically on launch/resume/every 20 min while open; toggle in `Settings → On this device`)
  - **South Mess Meal-Start Alerts:** Local notifications at exact IST start times (7:00 AM weekday / 7:30 AM weekend Breakfast, 12:00 PM Lunch, 4:30 PM Snacks, 7:00 PM Dinner) showing that meal's menu dishes (toggle in `Settings → On this device`, tapping opens `South Mess`)
  - **Direct Download to File Explorer:** Tapping Download on Classroom docs, PDF previews, or Gmail attachments saves directly to **`Downloads/Student Portal/`** via Android `MediaStore` (zero storage permission needed on Android 10+; `Open in Native Viewer` kept for PPT/Word/Video)
- **Kept from v35/v34/v33/v32/v30/v29/v28/v26/v25/v24/v23/v22/v21/v20:** Persistent Google session fix (`getTokens()` direct), True In-App APK Auto-Updater (`REQUEST_INSTALL_PACKAGES` + Kotlin streaming download + PackageInstaller), Zero-Login Faculty PDF/Image Preview (`pdf.js` + `drive.readonly`), Subject-Wise & Topic-Wise Classroom Docs (`Lab Exercises`, `Materials`, `Syllabus`) with dates, Full-Screen Course Modal (`Classwork · Stream · Docs`), Gmail attachment filenames fix, Single-flight `getTokens()` mutex (`25/25` mails + all Classroom feeds), formatted Gmail HTML `WebView` reader + inline `cid:` JPGs, Home Screen `Student Mail` preview, Subject due dates on course cards, Resumable Drive upload, Transient Submission Status (`6s`/`8s` auto-clear), per-account session pool + silent background pre-warm + instant parallel submit, Home redesign + South Mess menu (`1916d14`), Quick Settings Tile (`Mark Attendance`), Shake-to-Capture, Smart Alarm Sync, Semester Wrapped animated story cards + PNG share, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders, 3D logo intro, Dark Mode + Header Sign Out, `9:16` Banner A login, Android `Poppins` clipping fix, and expanded `Exams` cards
- **Android:** `minSdk 24` → `targetSdk 36` (`REQUEST_INSTALL_PACKAGES`, `POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `ae7231ecaff8f200648f32e312490fd09d9d69bf23a7292eb86e0afda53e7fef`
