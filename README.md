# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 25)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v25 (includes `origin/main` v24 navigation + cleanup merge):**
  - **Android Home Screen Widget (`withHomeWidget`):** Native AppWidget showing next/live class, room number, holiday/break banner, and lowest attendance watch — long-press Home Screen → **Widgets** → **Student Portal** *(tap widget row in Settings to force-sync)*
  - **Attendance Change Alerts:** Local high-priority notification whenever attendance refreshes with a newly marked absent or drops below 75% (toggleable in Settings)
  - **Biometric App Lock (`expo-local-authentication`):** Fingerprint / face / screen-lock gate on dashboard open & after returning from background (>3s), with device PIN/pattern fallback and `USE_BIOMETRIC` enabled cleanly in the APK manifest
  - **Holiday-aware Timetable & Reminders:** Detects official holidays plus Winter & Summer breaks from the academic calendar, pauses class reminders on those dates, hides `Live Now`, and shows clear holiday/break banners on Home & Timetable
  - **Sign-in / Sign-out Navigation (`origin/main` v24):** Restores preferred tab on sign-in, goes straight to login on sign-out, and organizes `PortalIntro` cleanly under `features/intro/`
- **Kept from v23/v22/v21/v20:** 3D extruded logo intro, zero white flashes on login/logout, global Android `Poppins` clipping fix, Header Dark Mode toggle (`Moon`/`Sun`) + Sign Out (`LogOut`), reload button removed, real persistent obsidian `#090D16` dark mode, matched glass navbars, full-screen `9:16` Banner A login, edge-to-edge keyboard fix, 1s subject hero ticker, expanded rounded `Exams` cards, and on-device multi-account capture
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `44f6998f66927a28b49755808ebf128f4b4824c585b2ebbfaa1d6f792c51915a`
