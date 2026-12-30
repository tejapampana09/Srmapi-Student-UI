# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 15)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Attendance` · `Capture` · `Timetable` · `More`
- **New in v15:**
  - **Real Android Frosted Glass Blur Header & Dock:** Wired `BlurTargetView` + `blurMethod="dimezisBlurView"` so both `DashboardHeader` and `BottomBar` blur scrolling content natively on Android
  - **Sleeker Top Nav Bar:** Tighter height (`54dp`), soft translucent slate scrim, subtle shadow & refined `SRMAP PORTAL` / `Student Cockpit` lockup with clean rounded Refresh & emerald-ringed initials avatar
  - **Circular Bottom Dock Focus Badge:** Fixed the square active icon highlight on Android using a clipped circular `iconActiveBg` layer (`34×34`, `borderRadius: 17`, no `elevation` clipping bug); `Attendance` stays highlighted on `Hourly` and `History`
  - **Unified Attendance / Hourly / History UI:** Added shared website-styled `SegmentTabs` (`Subjects | Hourly | History`) across `AttendanceScreen`, `HourlyScreen`, and `HistoryScreen`, and restyled `HistoryScreen`, `HourlyScreen`, and `SummaryCard` to match the website layout
  - **Combined `Exams` Entry in More Sheet:** Collapsed `Internals`, `Past Internals`, and `Semester Results` into a single **Exams** row (removed redundant `Hourly Attendance` / `Attendance History` rows since they live inside `Attendance`) and renamed the `Marks` heading across all 4 exam screens to **Exams**
- **Kept from v14/v13:** Poppins font globally, website Attendance/Timetable/Capture screens, cleanly centered original logo (zero white halo), exact `#F2F6FF` light entry splash with breathing pulse, Home dashboard, and local class notification reminders
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `324a7937bb22a1ce9d7bc5c5ba930ca51e7c610b337ec25e30189f1cc2155c13`
