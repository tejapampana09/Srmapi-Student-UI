# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — public direct download (and auto-installed in-app starting on **v34+**).

## Build Details (v1.1.1 / versionCode 34)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v34:**
  - **True In-App APK Auto-Updater:** Checks public `mobile/version.json` on launch (and in `Settings → Check for updates`), shows changelog popup, streams the APK natively in Kotlin with live `%` / `MB` progress, and launches Android's PackageInstaller directly (zero browser!)
  - **Zero-Login Faculty Doc Preview:** Renders private SRM Drive PDFs & exported Google Docs/Slides/Sheets inside the app via `pdf.js` and images via `data:` URIs using your existing `drive.readonly` OAuth token — no more Google WebView Sign-In screen
  - **Subject-Wise & Topic-Wise Classroom Docs:** `Docs` tab now filters per subject (`All` + subject chips) with collapsible subject cards grouped by exact Classroom Topics (`Lab Exercises`, `Materials`, `Syllabus`, etc.) and exact posted/due dates
  - **Smooth Full-Screen Subject Modal & Cleaner Tabs:** Removed redundant `Messages` tab (`Classes · Tasks · Docs`); tapping any class opens a smooth-scrolling full-screen modal with `Classwork · Stream · Docs`
  - **Gmail Attachment Filenames Fix:** Fixed collapsed `0px` filenames inside horizontal attachment chips so full filenames & sizes display cleanly
- **Kept from v33/v32/v30/v29/v28/v26/v25/v24/v23/v22/v21/v20:** Single-flight `getTokens()` mutex (`25/25` mails + all Classroom feeds), formatted Gmail HTML `WebView` reader + inline `cid:` JPGs, Home Screen `Student Mail` preview, Subject due dates on course cards, Resumable Drive upload, Transient Submission Status (`6s`/`8s` auto-clear), per-account session pool + silent background pre-warm + instant parallel submit, Home redesign + South Mess menu (`1916d14`), Quick Settings Tile (`Mark Attendance`), Shake-to-Capture, Smart Alarm Sync, Semester Wrapped animated story cards + PNG share, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders, 3D logo intro, Dark Mode + Header Sign Out, `9:16` Banner A login, Android `Poppins` clipping fix, and expanded `Exams` cards
- **Android:** `minSdk 24` → `targetSdk 36` (`REQUEST_INSTALL_PACKAGES`, `POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `94ae639034ecb9ee2968e3dcda4abfdaca20ab7ff2c23622f74f80b95327ce4a`
