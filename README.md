# ATAYE Android UI

An Android visual demo with the supplied ATAYE background, two display-only feature rows (AIM SILENT and ESP), and a START/STOP demo state button. It does not connect to Free Fire, read or modify game memory, automate aiming, or provide ESP functionality.

## Build from an iPhone with GitHub Actions
1. Create a new GitHub repository.
2. Upload the **contents** of this folder to the repository root (including `.github`).
3. Open the repository's **Actions** tab and choose **Build ATAYE APK**.
4. Tap **Run workflow** (or push to `main`).
5. Open the completed run and download the `ATAYE-APK` artifact. It contains `app-debug.apk`.

APK files install on Android, not iPhone. This workspace does not have the Android SDK installed, so the APK must be built by GitHub Actions.
