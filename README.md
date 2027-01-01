# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — public direct download (and auto-installed in-app starting on **v34+**).

## Build Details (v1.1.1 / versionCode 38)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v38:**
  - **8:00 AM Morning Briefing:** Single holiday-aware daily notification summarizing today's classes, first class & room, South Mess Breakfast, next upcoming due, and low attendance watch (toggle in `Settings → On this device`)
  - **PDF Reader Upgrades (`pdf.js`):** Auto-saves last read page (`Resume p. X`), In-PDF text search bar with match counter & Prev/Next stepper, and Star/Bookmarks chip strip
  - **Auto Roll-No. Highlighter:** Automatically scans opened Classroom PDFs & Gmail HTML circulars for your `Register No.` (`AP24…`), highlights matches in amber, and jumps straight to the match
  - **"When Are Friends Free?" (`Friends QR`):** Generate a tiny privacy-safe `SP1:` QR code (`qrcode` + `react-native-svg`), scan friends' QRs with `expo-camera` (no mic permission!), or paste codes to highlight overlapping free periods & lunch windows
  - **Clipboard Attendance-Code Auto-Paste:** Native Android clipboard reader detects `[A-Z][0-9]{3,6}` codes and surfaces a 1-tap `Paste XXXX` chip on Capture
  - **WhatsApp/Telegram Code Notification Action:** Optional `NotificationListenerService` (OFF by default, enable in `Settings → WhatsApp code action`) shows a `Submit XXXX` action button when a friend sends an attendance code — opens Capture pre-filled only when you tap!
- **Kept from v37/v36/v35/v34/v33/v32/v30/v29/v28/v26/v25/v24/v23/v22/v21/v20:** True background Classroom checks (`WorkManager`), Global Search on Home, Upcoming-only assignment dues + 24h/2h alerts, Auto-Silent (DND) during classes, Timetable change diff alerts, Native `"Download complete"` notification popup, 0ms disk caching + delta sync, direct `MediaStore` Downloads saving, South Mess meal-start notifications, persistent Google session fix, True In-App APK Auto-Updater, Zero-Login Faculty PDF/Image Preview, Subject-Wise & Topic-Wise Classroom Docs, Full-Screen Course Modal, Single-flight `getTokens()` mutex, Gmail HTML `WebView` reader + inline `cid:` JPGs, Resumable Drive upload, multi-account session pool, Quick Settings Tile, Shake-to-Capture, Smart Alarm Sync, Semester Wrapped, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders, 3D logo intro, Dark Mode + Header Sign Out, `9:16` Banner A login, and Android `Poppins` fix
- **Android:** `minSdk 24` → `targetSdk 36` (`CAMERA` for QR only, no mic; `ACCESS_NOTIFICATION_POLICY`, `REQUEST_INSTALL_PACKAGES`, `POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `293c21d852a401ed00034c1a42804ca52350b235d9d1f5f8e047e50ec04fe1ab`
