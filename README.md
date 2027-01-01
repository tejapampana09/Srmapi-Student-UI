# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — public direct download (and auto-installed in-app starting on **v34+**).

## Build Details (v1.1.1 / versionCode 35)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v35:**
  - **Persistent Google Session Fix:** Kept `GoogleSignin.configure()` free of extra optional scopes (so adding new scopes never breaks `_apiClient.silentSignIn()`), and switched `getGoogleAccessToken()` to call Android Play Services `GoogleAuthUtil.getToken()` directly on persisted logins (with `signInSilently()` only as fallback) — ends repeated `"Google session expired"` prompts on cold starts & updates
- **Kept from v34/v33/v32/v30/v29/v28/v26/v25/v24/v23/v22/v21/v20:** True In-App APK Auto-Updater (`REQUEST_INSTALL_PACKAGES` + Kotlin streaming download + PackageInstaller), Zero-Login Faculty PDF/Image Preview (`pdf.js` + `drive.readonly`), Subject-Wise & Topic-Wise Classroom Docs (`Lab Exercises`, `Materials`, `Syllabus`) with dates, Full-Screen Course Modal (`Classwork · Stream · Docs`), Gmail attachment filenames fix, Single-flight `getTokens()` mutex (`25/25` mails + all Classroom feeds), formatted Gmail HTML `WebView` reader + inline `cid:` JPGs, Home Screen `Student Mail` preview, Subject due dates on course cards, Resumable Drive upload, Transient Submission Status (`6s`/`8s` auto-clear), per-account session pool + silent background pre-warm + instant parallel submit, Home redesign + South Mess menu (`1916d14`), Quick Settings Tile (`Mark Attendance`), Shake-to-Capture, Smart Alarm Sync, Semester Wrapped animated story cards + PNG share, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders, 3D logo intro, Dark Mode + Header Sign Out, `9:16` Banner A login, Android `Poppins` clipping fix, and expanded `Exams` cards
- **Android:** `minSdk 24` → `targetSdk 36` (`REQUEST_INSTALL_PACKAGES`, `POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `77d6686eb902e8aafabe522c429c9dcb36e4197c357da6383024840b2d9596d7`
