# NEWMIX PHONE Android wrapper

This repository packages the supplied NEWMIX PHONE V5.9.1 HTML app as a local Android WebView app.

## Build
GitHub Actions builds a debug APK on every push to `main`, or by manual `workflow_dispatch`.
Download `NEWMIX-PHONE-V5.9.1-APK` from the workflow run's Artifacts section.

Package: `com.newmix.phone`
Version: `5.9.1` (versionCode 591)

The HTML app is bundled at `android/app/src/main/assets/index.html`.
