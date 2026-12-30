# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 20)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v20:**
  - **Real Android Frosted Blur Fix (`expo-blur` workaround):** Fixed the `ExpoBlurView.kt` initialization bug where Dimezis Gaussian blur stayed disabled on Android when `blurMethod` mounted before `blurTargetId`. Real `25px` frosted blur now activates on both the top header and floating bottom pill dock (and re-arms after keyboard close)
  - **Unified Edge-to-Edge Top Header:** Moved `paddingTop: insets.top` inside `styles.scrim` so the status bar and `SRMAP PORTAL` bar share the exact same `#F8FAFC`/82% frosted glass veil with zero horizontal cut line, fading smoothly over `18dp` below
  - **Option 1 Blue-Hour Campus Login + Animated Sheet:** Replaced static direct login boxes with a full-screen blue-hour SRM University AP hero (gentle Ken Burns breathing zoom, seamless edge feathers, frosted quick-login chips for saved accounts, gradient `Sign in` button) that springs open into a smooth slide-up sign-in sheet with back-button & tap-outside dismiss
- **Kept from v19/v18/v17/v16:** Expanded rounded `Exams` cards (`Internals` & `Past`), fixed duplicate `Updated` labels, sleek `56dp` floating pill dock with uniform `30×30` gradient circle across all 4 tabs, direct splash → login, on-device multi-account capture (`+ Add` + parallel submit + status card), `Registered Subjects` merged into Profile, `On this device` + `Sign out` moved to Settings, Academic Calendar removed, unified `Attendance` & `Exams` tabs, Poppins font globally, centered original logo, and `#F2F6FF` entry splash
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `55aec4d3bb7d40521b499e0073a6b0e2f41d5245521d47c95534b561d96bc0cb`
