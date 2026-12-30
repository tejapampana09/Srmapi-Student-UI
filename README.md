# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 19)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v19:**
  - **Expanded Rounded Exams Cards (`Internals` & `Past`):** Removed the `+`/`−` accordion toggle so every subject opens directly with clean rounded-corner cards (`borderRadius: 18`), score pill, color-coded progress bar, and mini rounded boxes for every exam component
  - **Fixed Duplicate `Updated` Label:** Removed repeated `"updated Updated just now"` / `"Updated Updated"` prefixes across Home, Profile, Hourly, Internals, Past, Semester Results, CGPA, and hero cards
- **Kept from v18/v17/v16:** Edge-to-edge Login sky banner, high-frost borderless top header (`~0.94` veil + `14dp` SVG feather), sleek `56dp` floating pill dock with uniform `30×30` gradient circle across all 4 tabs, direct splash → login, on-device multi-account capture (`+ Add` + parallel submit + status card), `Registered Subjects` merged into Profile, `On this device` + `Sign out` moved to Settings, Academic Calendar removed, unified `Attendance` & `Exams` tabs, Poppins font globally, centered original logo, and `#F2F6FF` entry splash
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `e1cd3dd1feb604c8795cbd8baef85b21ed7fb457d698a6a1ea4a3bd3de421edb`
