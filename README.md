# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — tap the file and click **Download raw file** (while signed into GitHub).

## Build Details (v1.1.1 / versionCode 23)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v23:**
  - **3D Portal Mark Intro (`feature/portal-3d-intro`):** Integrated the extruded 3D SVG logo animation docking directly into the Login header on signed-out cold launch, honoring reduced motion and saved theme, with caption width/spacing fixed so `Student Portal` & `SRM UNIVERSITY AP` never clip
  - **Fixed White Screen After Login & Logout:** Set theme-matched `contentStyle` + root wrapper background on root `Stack`, `#010F32` on `(public)` stack, and `animation: 'none'` on auth guard switches so login and logout never flash white
  - **Fixed Android `Poppins` Text Clipping Everywhere:** Awaited `useFonts()` via `SplashScreen.preventAutoHideAsync()` before laying out text (prevents narrow Roboto width caching), added `textBreakStrategy="simple"` + `android_hyphenationFrequency="none"` globally on custom `Text`, split `SRMAP` & `PORTAL` into sibling `<Text>` nodes, added `adjustsFontSizeToFit` on `More`, replaced `textTransform: 'uppercase'` with literal uppercase on `MARK ATTENDANCE` / `ATTENDANCE CODE` / `SUBMISSION STATUS`, stretched `RecordNote` empty text, and relaxed tight `letterSpacing` + added `flexShrink: 0` on `+ Add`, `Sign in`, and brand labels
- **Kept from v22/v21/v20/v19:** Header Dark Mode toggle (`Moon`/`Sun`) + Sign Out (`LogOut`), reload button removed, real persistent obsidian `#090D16` dark mode, matched navbar colors over real `25px` Android blur, full-screen `9:16` Banner A login with animated slide-up sheet, edge-to-edge keyboard fix, 1s subject attendance hero ticker, expanded rounded `Exams` cards, on-device multi-account capture, and `Registered Subjects` in Profile
- **Android:** `minSdk 24` → `targetSdk 36` (`POST_NOTIFICATIONS`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `8fa47074617b7c20201b97283c069888e6ac7da46e3b04db4b4150359d5a170b`
