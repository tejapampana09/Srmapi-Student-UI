# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — public direct download (and auto-installed in-app starting on **v34+**).

## Build Details (v1.1.4 / versionCode 41)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v41:**
  - **HD PDF Preview (~1985 px wide):** Upgraded `pdf.js` canvas rendering from ~720 px to ~1850–2100 px (matching SORA's native `1985×2807` A4 scans) so pinch-zoom stays crisp, plus a **1-tap `Share / Open in PDF app` button** in the preview toolbar
  - **Merged Subject Folders:** Groups all papers of the same subject title (e.g., `CSE 302`, `CSC 302`, & uncoded `Operating Systems`) into **one clean folder** displaying all subject codes inside
  - **Strict `My Sem` & Code Search:** Fixed substring matching so `CSE 426 Distributed Operating Systems` no longer falsely matches `CSE 302 Operating Systems`
  - **Exam Type & Variant Badges:** Lazily resolves SORA PDF filenames when opening a folder to label **`End Term` / `Mid Term`**, **`Set I` (`QP-I`)**, **`Set II` (`QP-II`)**, **`Re-Reg (RR)`**, **`Ph.D`**, and file sizes (plus clean title casing & honest note that SORA currently hosts End Term papers)
  - **Clean Wrapped Filters:** Replaced clipped horizontal row with non-clipping flex-wrapped Year & Semester chips
- **Kept from v40/v39/v38/v37/v36/v35/v34/v33/v32/v30/v29/v28/v26/v25/v24/v23/v22/v21/v20:** SRM AP SORA PYQs (779+ papers, zero login, offline cache & Downloads save, Home Global Search), Play Protect fix (zero `BIND_NOTIFICATION_LISTENER_SERVICE`), HTTPS + SHA-256 verified in-app APK updater (`ApkVerifier`), Capture dedupe & Classroom sync fixes, 8:00 AM Morning Briefing, PDF Reader upgrades (Resume, Search, Bookmarks), Auto Roll-No. Highlighter, "When Are Friends Free?" QR Timetable Compare (`SP1:`), Clipboard Attendance-Code Auto-Paste, True background Classroom checks (`WorkManager`), Upcoming-only assignment dues + 24h/2h alerts, Auto-Silent (DND) during classes, Timetable change diff alerts, Native `"Download complete"` notification popup, 0ms disk caching + delta sync, direct `MediaStore` Downloads saving, South Mess meal-start notifications, persistent Google session fix, Zero-Login Faculty PDF/Image Preview, Subject-Wise & Topic-Wise Classroom Docs, Quick Settings Tile, Shake-to-Capture, Smart Alarm Sync, Semester Wrapped, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders
- **Android:** `minSdk 24` → `targetSdk 36` (`CAMERA` for QR only, no mic; zero `BIND_NOTIFICATION_LISTENER_SERVICE`; `ACCESS_NOTIFICATION_POLICY`, `REQUEST_INSTALL_PACKAGES`, `POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `3fc5e89171e9d8a8a3454bf32d54780b3611ab39f417ffa2978ca35f15c49372`
