# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 16)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint circle) · `Attendance` · `More`
- **New in v16:**
  - **Direct Splash → Login:** Skipped the landing screen and navigation style chooser (`startRoute` goes straight to `/login` when signed out; removed `Navigation` picker from Settings)
  - **Cleaner Dock & More Sheet:** Trimmed bottom dock to **Home · Capture · Attendance · More**, put **Timetable** inside **More Features**, and removed **Academic Calendar**
  - **Circular Fingerprint Capture Icon:** Replaced `QrCode` with **`Fingerprint`** inside a crisp circle in the bottom dock (`#EFF6FF` tinted circle when inactive, solid `#2563EB` when active)
  - **On-Device Multi-Account Capture:** Select multiple saved SRM accounts directly on Capture, verify & add extra accounts via **`+ Add`** without signing out, submit attendance codes in parallel across isolated sessions, and view per-account **Submission Status**
  - **Stronger Frosted Header & Dock Blur:** Tuned native Android `dimezisBlurView` to max `25px` radius (`intensity={100}`, `blurReductionFactor={4}`) with a balanced milky scrim (`0.28`) so scrolled text never bleeds behind `SRMAP PORTAL`
  - **Profile & Settings Cleanup:** Merged **Registered Subjects** (expandable with faculty/LTP/room details) into **Student Profile**, and moved **On this device** (`Class reminders`, `Reconnect session`, `Switch account`) + **Sign out** into **Settings**
- **Kept from v15/v14/v13:** Unified `Attendance` (`Subjects | Hourly | History`) & `Exams` (`Internals | Past | Results | CGPA`) tabs, Poppins font globally, cleanly centered original logo, and exact `#F2F6FF` light entry splash with breathing pulse
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `d6f79d4ade423c119eaebf4ba3f96151e3501e53e40cbf9c9cda94e5b2bb746e`
