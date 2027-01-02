# Student Portal — Android APK

Built from **`tejapampana09/Student-Portal/mobile`** (`com.srmap.studentportal`) with the **website UI hybrid** (glass blur top nav, floating glass pill dock, `More Features` popup, `Poppins` font, website Attendance/Timetable/Capture screens), cleanly centered original logo, exact `#F2F6FF` splash screen, and class notification reminders.

## Download APK
- **[Srmapi-Student-UI.apk](./Srmapi-Student-UI.apk)** — public direct download (and auto-installed in-app starting on **v34+**).

## Build Details (v1.1.3 / versionCode 40)
- **App Name:** Student Portal
- **Package ID:** `com.srmap.studentportal` *(zero `srmapi` references; installs separately from Play Store apps)*
- **Source Code:** https://github.com/tejapampana09/Student-Portal/tree/main/mobile
- **Floating Pill Bottom Dock:** `Home` · `Capture` (Fingerprint) · `Attendance` · `More`
- **New in v40:**
  - **Question Papers (PYQs) — SRM AP SORA Repository (No login!):** Browse 779+ public previous year question papers from `sora.srmap.edu.in`, automatically organized into **per-subject folders**
  - **Current Semester Auto-Matching:** Pins your enrolled semester subjects at the top (`My Sem`), matching exact subject code first plus same-subject title variants
  - **Search & Filters:** Search by subject code (`CSE 201` / `cse201`), acronym (`DAA`), title, or department; filter by `All / My Sem / Offline`, dynamic Year, and `Odd / Even` semester
  - **In-App PDF Preview & Offline Access:** Reuses the `pdf.js` reader (Resume Page, In-PDF Search, Star/Bookmarks, dark mode); saves PDFs locally for offline opening and exports directly to `Downloads/Student Portal/`
  - **Delta Auto-Refresh:** Disk-cached catalog loads in 0 ms and checks SORA page 0 for newly uploaded papers (plus pull-to-refresh)
  - **Home Global Search:** Typing `DAA`, `CSE 201`, etc. in the Home search bar surfaces PYQs directly (`PYQs` chip)
- **Kept from v39/v38/v37/v36/v35/v34/v33/v32/v30/v29/v28/v26/v25/v24/v23/v22/v21/v20:** Play Protect fix (zero `BIND_NOTIFICATION_LISTENER_SERVICE`), HTTPS + SHA-256 verified in-app APK updater (`ApkVerifier`), Capture dedupe & Classroom sync fixes, 8:00 AM Morning Briefing, PDF Reader upgrades, Auto Roll-No. Highlighter, "When Are Friends Free?" QR Timetable Compare (`SP1:`), Clipboard Attendance-Code Auto-Paste, True background Classroom checks (`WorkManager`), Global Search on Home, Upcoming-only assignment dues + 24h/2h alerts, Auto-Silent (DND) during classes, Timetable change diff alerts, Native `"Download complete"` notification popup, 0ms disk caching + delta sync, direct `MediaStore` Downloads saving, South Mess meal-start notifications, persistent Google session fix, Zero-Login Faculty PDF/Image Preview, Subject-Wise & Topic-Wise Classroom Docs, Quick Settings Tile, Shake-to-Capture, Smart Alarm Sync, Semester Wrapped, Home Screen Widget, Attendance Change Alerts, Biometric App Lock, Holiday-aware Timetable & Reminders
- **Android:** `minSdk 24` → `targetSdk 36` (`CAMERA` for QR only, no mic; zero `BIND_NOTIFICATION_LISTENER_SERVICE`; `ACCESS_NOTIFICATION_POLICY`, `REQUEST_INSTALL_PACKAGES`, `POST_NOTIFICATIONS`, `USE_BIOMETRIC`, `SET_ALARM`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`)
- **Signature:** Verified (APK Signature Scheme v2)
- **SHA-256:** `6b6c21e634217327387972fbb000da48b7c33feef1c0774867990dc9bbb04279`
