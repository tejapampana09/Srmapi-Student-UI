# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 18)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v18:**
  - **Edge-to-Edge Login Sky Banner:** Extended `CampusArt` sky under the status bar (`#12265E` match + `<StatusBar style="light" />`) so the dark top bar above Login is completely gone
  - **Clean Frosted Top Header (No Text Bleed, No Border):** Raised `#F8FAFC` frosted veil (`~0.94`) with a soft `14dp` SVG fade feather below it and removed the tiny `Student Cockpit` subtitle so `SRMAP PORTAL` stays 100% legible over dark scrolled cards while merging seamlessly at `y = 0`
  - **Sleek Uniform Floating Dock:** Matched web `56dp` pill height (`borderRadius: 28`, double border removed), raised frosted white glass (`~0.89`) so text behind the dock doesn't clash, and used a crisp **uniform `30×30` SVG blue→indigo→sky gradient circle** across **all 4 tabs** (`Home`, `Capture`, `Attendance`, `More`) — removed the inconsistent `Capture` idle ring & size mismatch
  - **Cleaner Capture Header:** Moved `+ Add` multi-capture button neatly into the header row when only 1 account is saved
- **Kept from v17/v16:** Direct splash → login, on-device multi-account capture (`+ Add` + parallel submit + status card), `Registered Subjects` merged into Profile, `On this device` + `Sign out` moved to Settings, Academic Calendar removed, unified `Attendance` & `Exams` tabs, Poppins font globally, centered original logo, and `#F2F6FF` entry splash
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `2b3b6a54a6d744a6d6b0b8e03471c72d4dc9afb1bed36f87dae7d82456baf46b`
