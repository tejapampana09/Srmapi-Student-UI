# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 21)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v21:**
  - **Full-Screen `9:16` Banner A Login:** Replaced the cropped landscape band with the full-bleed `9:16` blue-hour SRM University AP portrait (Banner A, seamless `#010F32` sky match, gentle Ken Burns breathing zoom, clean bottom contrast scrim)
  - **Fixed Centered `Sign in →` Button:** Unpadded full-bleed SVG gradient clipped by outer rounded corners with crisp centered `Sign in` + inline arrow (no clipped white circle)
  - **Keyboard Overlap Fix (Android Edge-to-Edge):** Measures root layout vs software keyboard height without double-padding, lifts the login sheet cleanly above the keyboard, compacts vertical spacing, and auto-scrolls on focus so `Password` & `Sign in` stay visible
  - **1-Second Subject Attendance Hero (`Home`):** Removed `Overall attendance` from the top hero card and replaced it with `ZipSubjectHero` cycling subject-by-subject every `1s` with color-coded ring (`>=75%` mint, `65–74%` amber, `<65%` coral), code + counter pill, `present/conducted` status, and progress dots
  - **More Transparent Glass Blur:** Kept real `25px` Dimezis Gaussian blur enabled on Android and lowered frosted veils (`~0.56` header + `~0.53` floating dock) for crisp translucent liquid glass
- **Kept from v20/v19/v18/v17/v16:** Unified borderless status-bar + header scrim, animated slide-up login sheet, expanded rounded `Exams` cards, fixed duplicate `Updated` labels, uniform `30×30` gradient circle across all 4 dock tabs, on-device multi-account capture, `Registered Subjects` in Profile, `On this device` + `Sign out` in Settings, Poppins font globally, centered original logo, and `#F2F6FF` entry splash
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `3a25be4639cb809d70ff533ea00de140195675158a9a96f7e3f75a893c7de921`
