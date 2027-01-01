# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — public direct download (and auto-installed in-app starting on **v34+**).

## Build Details (v1.1.1 / versionCode 37)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v37:**
  - **True Background Classroom Checks (`expo-background-task`):** Android `WorkManager` periodically checks Classroom updates, upcoming due reminders, and South Mess rolling alerts even when the app isn't open (best-effort OS scheduling, minimum 15 min)
  - **Global Search (One Bar for Everything):** Offline Home search bar across cached Classroom Docs/PDFs (opens `DocumentPreviewModal` in place), Assignments, Gmail circulars, Timetable rooms/subjects, and South Mess dishes
  - **Assignment Due-Date Countdown Alerts (Upcoming Only):** Strictly future unsubmitted assignments (zero overdue!) on Home `Upcoming dues` card + local Android notifications 24h & 2h before deadline (auto-canceled once turned in)
  - **Auto-Silent (DND) During Classes + Timetable Change Diff:** Native Android `ClassDndReceiver` (`AlarmManager` + `ACCESS_NOTIFICATION_POLICY`) silences ringtone during active class windows (skips weekends & holidays, restores previous filter safely after class), plus detects & alerts room/subject/slot timetable changes with a dismissable banner
  - **Native "Download Complete" Popup Notification:** Saving any Classroom doc or Gmail attachment to `Downloads/Student Portal/` now posts an Android heads-up notification — tap to open the saved file directly
- **Kept from v36/v35/v34/v33/v32/v30/v29/v28/v26/v25/v24/v23/v22/v21/v20:** 0ms disk caching + delta sync (`Synced Xm ago`), direct `MediaStore` Downloads saving, South Mess meal-start notifications, persistent Google session fix (`getTokens()` direct), True In-App APK Auto-Updater (`REQUEST_INSTALL_PACKAGES` + Kotlin streaming download + PackageInstaller), Zero-Login Faculty PDF/Image Preview (`pdf.js` + `drive.readonly`), Subject-Wise & Topic-Wise Classroom Docs (`Lab Exercises`, `Materials`, `Syllabus`) with dates, Full-Screen Course Modal (`Classwork · Stream · Docs`), Gmail attachment filenames fix, Single-flight `getTokens()` mutex, formatted Gmail HTML `WebView` reader + inline `cid:` JPGs, Home Screen `Student Mail` preview, Resumable Drive upload, Transient Submission Status (`6s`/`8s` auto-clear), per-account session pool + silent background pre-warm + instant parallel submit, Home redesign + South Mess menu (`1916d14`), Quick Settings Tile (`Mark Attendance`), Shake-to-Capture, Smart Alarm Sync, Semester Wrapped animated story cards + PNG share, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders, 3D logo intro, Dark Mode + Header Sign Out, `9:16` Banner A login, Android `Poppins` clipping fix, and expanded `Exams` cards
- **Android:** `minSdk 24` → `targetSdk 36` (`ACCESS_NOTIFICATION_POLICY`, `REQUEST_INSTALL_PACKAGES`, `POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `89f0309b678a55bf75259e3ffa600f1d022cc5e5c182be01532561f5369e8129`
