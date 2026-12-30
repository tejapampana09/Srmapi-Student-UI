# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 22)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v22:**
  - **Removed Top Navbar Reload Button:** Cleaner header (pull-to-refresh on screens still updates data)
  - **Added 1-Tap Dark Mode Toggle (`Moon`/`Sun`) + Sign Out Button (`LogOut`):** Right in the top header next to your avatar, with a confirmation dialog before signing out
  - **Real Persistent Dark Mode (Web Obsidian `#090D16`):** Saved across restarts via `preferences.theme`, switches status bar, frosted glass navbars, `More Features` sheet, and every screen's pre-built light/dark `StyleSheet`s cleanly without inverting white button text or blue primary buttons
  - **Matched Navbar Colors:** Light mode uses `#F8FAFC` header scrim/feather + `#F8FAFC`/bright-white-rim dock matching the page tone seamlessly; dark mode uses `#090D16` header/dock scrim & feather over real `25px` Android blur
- **Kept from v21/v20/v19/v18/v17/v16:** Full-screen `9:16` Banner A login with animated slide-up sheet, centered `Sign in →` button, edge-to-edge keyboard fix, 1s subject attendance hero ticker, expanded rounded `Exams` cards, fixed duplicate `Updated` labels, uniform `30×30` gradient circle dock tabs, on-device multi-account capture, `Registered Subjects` in Profile, `On this device` in Settings, Poppins font globally, centered original logo, and `#F2F6FF` entry splash
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `11715884b328eaeed55a78fa2bc15e9835a4e1090be7e739fd7a6346bf472c59`
