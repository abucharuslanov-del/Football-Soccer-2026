# Super Football 2027 — Android APK

GitHub Actions workflow is configured to build a debug APK.

## Upload the project ZIP

Upload the original archive named `SuperFootball2027-APK-project.zip` to the repository root (same level as this README). A push of that ZIP starts the Android build automatically.

The workflow extracts the archive, installs Node.js dependencies, syncs Capacitor, builds the Android debug APK, and publishes it as the `SuperFootball2027-debug-apk` workflow artifact.

You can also start the workflow manually from **Actions → Build Super Football APK → Run workflow**, after uploading the ZIP.
