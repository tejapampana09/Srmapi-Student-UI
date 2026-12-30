# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 14)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Attendance` · `Capture` · `Timetable` · `More`
- **New in v14:**
  - **Poppins Font Globally:** Exact website `Poppins` (300–800) loaded across every screen, header, button & input
  - **Glass Blur Top Nav Bar:** Native `BlurView` translucent top bar with `SRMAP PORTAL`, pulsing/spinning refresh, and emerald-ringed initials avatar
  - **Floating Glass Pill Bottom Dock:** Native `BlurView` rounded pill with circular blue active icon badge
  - **`More Features` Popup Sheet:** Exact website bottom-sheet (`Exams → Internals / Past Internals / Semester Results`, `CGPA Calculator`, `Academic Calendar`, `Hourly Attendance`, `Attendance History`, `Registered Subjects`, `Feedback`, plus `Student Profile` & `Settings`)
  - **Website Attendance UI:** Overall attendance hero removed; grouped card with 4-row subject layout (`OD/ML`, `Safe bunks`, `Need +N classes`, `Simulate: Plan Bunks | Target %`, `Calculate Today`, `History`, `Sort`)
  - **Website Timetable UI:** `Live Now` emerald banner with live countdown timer, `< Mon Tue Wed Thu Fri >` day strip with today dot, vertical slot cards with `NOW` / `Free` / past fade
  - **Website Capture UI:** Centered monospace `A 1 2 3 4 5 6` code input, dark `#0F172A` Fingerprint **`MARK ATTENDANCE`** button, and `Today's Attendance` card
- **Kept from v13:** Cleanly centered original logo (zero white halo), exact `#F2F6FF` light entry splash with breathing pulse, Home dashboard, and local class notification reminders (`Profile → On this device → Class reminders`)
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `911b85a32d93a809db59cd4b0bbed42447ecd8ae7839e9250cf1d1866c6d8229`
