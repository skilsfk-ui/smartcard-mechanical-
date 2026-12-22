# SmartCAD Mechanical — Android APK project

Phone-only route (no PC needed):

1. Create a free GitHub account and connect GitHub to Muse, **or** create a new
   empty GitHub repository and upload this project's files to it.
2. GitHub Actions (`.github/workflows/build-apk.yml`) builds the APK in the cloud
   automatically on every push to `main`.
3. Open the repository → **Actions** → latest run → download the
   **SmartCAD-Mechanical-APK** artifact, unzip it, and install `app-debug.apk`
   on the phone (Android will ask to allow installs from your browser/files app).

Notes:
- This is a debug-signed test APK for installing on your own phone.
- Play Store release needs a signed AAB (`bundleRelease` with your own keystore)
  and a Play Console account — a separate step.
- The app itself is `app/src/main/assets/index.html` (the standalone SmartCAD
  file). Exports (DXF/SVG/PDF/PNG/.SCM) save to the phone's Downloads folder,
  and drawing import uses the Android file picker.
