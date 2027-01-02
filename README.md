# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — public direct download (and auto-installed in-app starting on **v34+**).

## Build Details (v1.1.6 / versionCode 43)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v43:**
  - **Fixed Intranet PDF Download & Preview:** Always reads binary bytes even if WordPress sends `Content-Type: text/html`, strips leading BOM/whitespace/PHP notices before `%PDF-`, follows `Refresh:` headers + HTML/JS/iframe/viewer redirects on `intranet.srmap.edu.in`, falls back to authenticated `cdm_view_file` for numeric file IDs, bumps binary timeout to 45s, and only re-logs in on real `401/403`/logged-out responses (avoids unnecessary login alerts)
  - **Clear Diagnostics on Failure:** Shows safe HTTP status / content-type / byte size / redacted snippet if the server rejects a download
- **Kept from v42/v41/v40/v39/v38/v37/v36/v35/v34/v33/v32/v30/v29/v28/v26/v25/v24/v23/v22/v21/v20:** Pure SRMAP Intranet Question Papers (zero SORA; `End Term` & `Mid Term` folders, `May 2026` → `June 2023`, `SecureStore` login, breadcrumbs, `My Sem` badges, offline cache, Global Search), HD PDF preview (~1850–2100 px wide) + Share button, Play Protect fix (zero `BIND_NOTIFICATION_LISTENER_SERVICE`), HTTPS + SHA-256 verified in-app APK updater (`ApkVerifier`), Capture dedupe & Classroom sync fixes, 8:00 AM Morning Briefing, PDF Reader upgrades (Resume, Search, Bookmarks), Auto Roll-No. Highlighter, "When Are Friends Free?" QR Timetable Compare (`SP1:`), Clipboard Attendance-Code Auto-Paste, True background Classroom checks (`WorkManager`), Upcoming-only assignment dues + 24h/2h alerts, Auto-Silent (DND) during classes, Timetable change diff alerts, Native `"Download complete"` notification popup, 0ms disk caching + delta sync, direct `MediaStore` Downloads saving, South Mess meal-start notifications, persistent Google session fix, Zero-Login Faculty PDF/Image Preview, Subject-Wise & Topic-Wise Classroom Docs, Quick Settings Tile, Shake-to-Capture, Smart Alarm Sync, Semester Wrapped, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders
- **Android:** `minSdk 24` → `targetSdk 36` (`CAMERA` for QR only, no mic; zero `BIND_NOTIFICATION_LISTENER_SERVICE`; `ACCESS_NOTIFICATION_POLICY`, `REQUEST_INSTALL_PACKAGES`, `POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `2267f0824fca4233c116dae5d42dbe28ac6b6cda6b8b94d117d8397f792fc38e`
