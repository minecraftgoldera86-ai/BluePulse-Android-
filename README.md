# BluePulse Android APK project

This project wraps the BluePulse web app in an Android WebView. It builds a debug APK using GitHub Actions.

## Build the APK on GitHub (phone-friendly)
1. Create a new GitHub repository named `BluePulse-Android`.
2. Upload the **contents** of this folder to the repository root (including the hidden `.github` folder).
3. Open the repository's **Actions** tab and select **Build BluePulse APK**.
4. Tap **Run workflow**. Wait for the run to finish successfully.
5. Open the completed run and download the artifact named **BluePulse-debug-apk**.
6. Extract the downloaded artifact ZIP and install `app-debug.apk` on Android. If Android asks, allow Chrome/Files to install unknown apps.

The APK is unsigned for Play Store release (debug-signed for personal testing). The current BluePulse app remains a prototype: chats are not connected to a real server and do not sync between devices.
