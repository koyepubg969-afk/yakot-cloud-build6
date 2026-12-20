# YaKot Cloud Build

A minimal Android WebView project that builds a debug APK using GitHub Actions.

## Build
1. Upload all repository files to the root of a GitHub repository.
2. Open the **Actions** tab.
3. Select **YaKot Android Cloud Build**.
4. Click **Run workflow** (or push to `main`).
5. Open the completed run and download the `YaKot-Android-APK` artifact.

The downloaded artifact is a ZIP containing `app-debug.apk`. Extract it before installing.

## Customize
Replace `app/src/main/assets/index.html` with your own app HTML.
For a different package ID, update both `namespace` and `applicationId` in `app/build.gradle`,
and update the Java package declaration and folder path to match.

This workflow produces a debug APK for testing, not a signed Play Store release.
