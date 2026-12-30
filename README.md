# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 17)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint circle) · `Attendance` · `More`
- **New in v17:**
  - **Borderless Seamless Top Navbar:** Removed `borderBottomWidth` completely so the top bar merges into `#F8FAFC` at rest, plus added a soft `10dp` SVG `#F8FAFC` gradient feather so scrolled cards dissolve smoothly underneath
  - **Exact Web Glass Opacity (Header & Floating Dock):** Switched Android `BlurView` from over-opaque `tint="light"` (`0.78`) to pure `tint="default"` (`0.44`) at max `25px` radius (`intensity={100}`, `blurReductionFactor={4}`):
    - **Top Navbar:** combined `~0.70` `#F8FAFC`/white glass matching web `bg-white/70`
    - **Floating Dock (`.liquid-dock`):** combined `~0.55` white glass matching web `rgba(255,255,255,0.55)`, crisp white glass rim (`rgba(255,255,255,0.72)`), top `1dp` specular sheen, and removed Android gray `elevation` bleed
- **Kept from v16/v15:** Direct splash → login (no landing/nav picker), `Home · Capture (Fingerprint circle) · Attendance · More` dock, on-device multi-account capture (`+ Add` + parallel submit + status card), `Registered Subjects` merged into Profile, `On this device` + `Sign out` moved to Settings, Academic Calendar removed, unified `Attendance` & `Exams` tabs, Poppins font globally, centered original logo, and `#F2F6FF` entry splash
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `8a294e10236a994b946148e5641999097879e4b9222b5413b0824f8f89ef777d`
