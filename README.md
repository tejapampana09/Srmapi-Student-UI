# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 28)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v28 (supersedes v27):**
  - **Per-Account Session Pool (`accountPool.ts` + SecureStore):** Caches `JSESSIONID` separately for every saved account (not just the active one), eliminating repeated login/captcha delays on multi-account submit
  - **Silent Background Pre-Warm & Keep-Alive:** Opens/validates selected sessions automatically when `Capture` focuses (via tab, Shake, or Quick Settings Tile), on adding a new account, and every 8 min while open — ready before the code is announced
  - **Instant Parallel Submit + Silent Auto Re-Login:** All selected accounts fire immediately in parallel (`12s` timeout) using warm cached sessions; any expired account silently re-logins once (single-flight lock) and retries automatically with zero manual reconnect
  - **Merged Home Redesign & South Mess Menu (`1916d14`):** Shows current/next class, room, campus breaks, attendance summary, and today's South Mess menu in `More`
- **Kept from v26/v25/v24/v23/v22/v21/v20:** Quick Settings Tile (`Mark Attendance`), Shake-to-Capture, Smart Alarm Sync, Semester Wrapped animated story cards + PNG share, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders, 3D logo intro, Dark Mode + Header Sign Out, `9:16` Banner A login, Android `Poppins` clipping fix, and expanded `Exams` cards
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `d6de9e374642c041cf95759ee938dfc292b21b8015a55659ca22e3940af7aa46`
