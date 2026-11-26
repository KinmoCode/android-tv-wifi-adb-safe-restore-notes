# Non-Root Wi-Fi ADB Safety & One-Line Restore Notes for Android TV / Google TV

Reference notes for safely managing user-level promotional bloatware on Android TV and Google TV over local Wi-Fi ADB (`port 5555`) without root access.

## Safety Rules
- Never disable `com.google.android.gms`, `com.google.android.katniss` (voice search, if used), hardware media codecs, or system input methods.
- Always install and verify a secondary launcher *before* disabling the stock home launcher for user `0`.
- Re-enabling any disabled package for user `0` requires a single non-destructive command: `adb shell cmd package install-existing <package_name>`.

## Full 472-TV Compatibility & Setup Guide
- **Documentation**: [CleanYourTV 3.4 — Android TV & Google TV Guide](https://cleanyourtv.wiki/)
