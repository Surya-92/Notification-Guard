# NotificationGuard
 
An early Android app that sorts your notifications into **Urgent**, **Normal** and **Noise**, on your phone.
 
> **Early test build (v1.3).** Expect mistakes, and don’t rely on it for anything critical.
 
## What it does
 
- Sorts new notifications using keyword rules plus weights learned from your taps (no LLM)
- Optionally auto-dismisses noise (off by default)
- Alerts you when a silently delivered notification looks urgent
- Keeps the last 100 notifications, with a **Clear history** option
 
## Privacy
 
The app has no internet permission. Notification text, **which can include OTPs and bank messages**, is stored in the app’s private storage on your phone. Notification access is sensitive, so install only if you’re comfortable with that.
 
## Install
 
Requires Android 8.0 or later.
 
1. Download `NotificationGuard.apk` from **Releases**.
2. Open it and allow installs from that source. Android may show a warning.
3. Open the app, allow notifications and tap **Grant notification access**.
4. If you see “Restricted setting”, go to Settings → Apps → NotificationGuard → ⋮ → **Allow restricted settings**, then repeat step 3.
 
## Quieter notifications
 
Set distracting apps to **Silent** in your phone’s settings. NotificationGuard will alert you when something from them looks urgent. Keep banking, calls and other critical apps on normal sound.
 
## Known limitations
 
- Keywords are English only
- It can misjudge notifications, so you may miss an alert
- The phone may stop it in the background
- Android 15 and later can hide OTP text from apps like this
- This test build is signed with a temporary debug key, so you may need to uninstall it before installing a later one
 
## Feedback
 
Open an issue with your phone model, Android version, what you expected and what happened. Please **remove personal details** from screenshots.
