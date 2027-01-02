# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — public direct download (and auto-installed in-app starting on **v34+**).

## Build Details (v1.1.2 / versionCode 39)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v39:**
  - **Play Protect Fix:** Removed `CodeNotificationListener` (`BIND_NOTIFICATION_LISTENER_SERVICE`) — the #1 Enhanced Fraud Protection sideload block trigger — while keeping the **in-app auto-updater**, **Clipboard code auto-paste**, **Quick Settings Tile**, and **Shake-to-Capture** intact
  - **Includes latest `main` reliability fixes (`6bc16e0`, `36572f9`):** SHA-256 & HTTPS verified in-app APK updater (`ApkVerifier`), faster Capture typing + duplicate-submission protection during session refresh, and Classroom background sync + keep-alive race fixes
- **Kept from v38/v37/v36/v35/v34/v33/v32/v30/v29/v28/v26/v25/v24/v23/v22/v21/v20:** 8:00 AM Morning Briefing, PDF Reader upgrades (Resume Page, In-PDF Search, Star/Bookmarks), Auto Roll-No. Highlighter (PDFs & Gmail), "When Are Friends Free?" QR Timetable Compare (`SP1:`), Clipboard Attendance-Code Auto-Paste, True background Classroom checks (`WorkManager`), Global Search on Home, Upcoming-only assignment dues + 24h/2h alerts, Auto-Silent (DND) during classes, Timetable change diff alerts, Native `"Download complete"` notification popup, 0ms disk caching + delta sync, direct `MediaStore` Downloads saving, South Mess meal-start notifications, persistent Google session fix, True In-App APK Auto-Updater, Zero-Login Faculty PDF/Image Preview, Subject-Wise & Topic-Wise Classroom Docs, Full-Screen Course Modal, Single-flight `getTokens()` mutex, Gmail HTML `WebView` reader + inline `cid:` JPGs, Resumable Drive upload, multi-account session pool, Quick Settings Tile, Shake-to-Capture, Smart Alarm Sync, Semester Wrapped, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders, 3D logo intro, Dark Mode + Header Sign Out, `9:16` Banner A login, and Android `Poppins` fix
- **Android:** `minSdk 24` → `targetSdk 36` (`CAMERA` for QR only, no mic; zero `BIND_NOTIFICATION_LISTENER_SERVICE`; `ACCESS_NOTIFICATION_POLICY`, `REQUEST_INSTALL_PACKAGES`, `POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `ba8d97efe3187ed85befb08af5feae3ed223cc2d80d067f385c80b2e77f1fde9`
