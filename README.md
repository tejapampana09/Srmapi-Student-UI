# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — public direct download (and auto-installed in-app starting on **v34+**).

## Build Details (v1.1.5 / versionCode 42)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v42:**
  - **Pure SRMAP Intranet Question Papers (SORA removed):** Direct WordPress SP Client Document Manager (`cdm_premium_public_file_list`) explorer starting at `Question Papers` (`End Term` & `Mid Term` folders, sorted newest-first `May 2026` → `June 2023`) with breadcrumbs, `Go Back`, pull-to-refresh, and disk cache
  - **One-Time Encrypted Sign-In:** Stores your own Intranet credentials & session cookies encrypted on-device in Android `SecureStore` (`WHEN_UNLOCKED_THIS_DEVICE_ONLY`) with silent auto-relogin *(requires campus Wi-Fi / Intranet access for live sync)*
  - **Filters, Badges & Global Search:** `All / My Sem / Offline` scope chips, strict current-semester matching, `End Term` / `Mid Term` / subject code / `Ph.D` / `Re-Reg (RR)` / `Set I` / `Set II` / `Offline` badges, and Home `GlobalSearchModal` reading cached Intranet papers
  - **HD PDF Preview & Offline Downloads:** Follows Intranet download redirects (`%PDF` verified), renders ~1850–2100 px HD previews (`DocumentPreviewModal` + `Share / Open in PDF app`), saves offline + to `Downloads/Student Portal/`, with 1-tap delete
- **Kept from v41/v40/v39/v38/v37/v36/v35/v34/v33/v32/v30/v29/v28/v26/v25/v24/v23/v22/v21/v20:** HD PDF preview (~1850–2100 px wide) + Share button, Play Protect fix (zero `BIND_NOTIFICATION_LISTENER_SERVICE`), HTTPS + SHA-256 verified in-app APK updater (`ApkVerifier`), Capture dedupe & Classroom sync fixes, 8:00 AM Morning Briefing, PDF Reader upgrades (Resume, Search, Bookmarks), Auto Roll-No. Highlighter, "When Are Friends Free?" QR Timetable Compare (`SP1:`), Clipboard Attendance-Code Auto-Paste, True background Classroom checks (`WorkManager`), Upcoming-only assignment dues + 24h/2h alerts, Auto-Silent (DND) during classes, Timetable change diff alerts, Native `"Download complete"` notification popup, 0ms disk caching + delta sync, direct `MediaStore` Downloads saving, South Mess meal-start notifications, persistent Google session fix, Zero-Login Faculty PDF/Image Preview, Subject-Wise & Topic-Wise Classroom Docs, Quick Settings Tile, Shake-to-Capture, Smart Alarm Sync, Semester Wrapped, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders
- **Android:** `minSdk 24` → `targetSdk 36` (`CAMERA` for QR only, no mic; zero `BIND_NOTIFICATION_LISTENER_SERVICE`; `ACCESS_NOTIFICATION_POLICY`, `REQUEST_INSTALL_PACKAGES`, `POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `a4fe3fc688c4cc990d34f0d37f7daef9e999cb84336d9a3728e8239a17cd8ea3`
