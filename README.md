# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 33)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v33:**
  - **Google Sign-In `getTokens()` Concurrency Fix:** Added a single-flight token mutex + 45-minute in-memory token cache (plus serialized `clearStoredToken` & `401` refresh) so Android never overwrites concurrent `getTokens()` promises — fixes **all 4 Classroom feeds** (`messages`, `tasks`, `docs`, `submissions`) AND loads **all 25/25 Gmail messages + inline JPG images** (instead of dropping 4 out of every batch of 5)
- **Kept from v32/v30/v29/v28/v26/v25/v24/v23/v22/v21/v20:** Formatted Gmail HTML `WebView` reader + inline `cid:` JPGs + downloadable attachments, Home Screen `Student Mail` preview, Classroom sync diagnostics + `Reconnect & Allow All Scopes`, Subject due dates on course cards, In-app Faculty Document Preview (`WebView`) + 1-tap `Download` via `drive.readonly`, Resumable Drive upload on assignments, Transient Submission Status (`6s`/`8s` auto-clear), per-account session pool + silent background pre-warm + instant parallel submit, Home redesign + South Mess menu (`1916d14`), Quick Settings Tile (`Mark Attendance`), Shake-to-Capture, Smart Alarm Sync, Semester Wrapped animated story cards + PNG share, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders, 3D logo intro, Dark Mode + Header Sign Out, `9:16` Banner A login, Android `Poppins` clipping fix, and expanded `Exams` cards
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `0a82288d0f7f7b57419b275003f7f074128400362407e67f817c4816f7267df2`
