# CHINAMAARKS V2 – Android build package

## What is included
- Fixed web app in `www/index.html`
- PWA manifest and service worker
- Capacitor Android wrapper configuration
- Firestore rules starter file
- GitHub Actions workflow to build a test APK

## Important: Firebase setup
1. Open Firebase Console and select your project.
2. Authentication → Sign-in method → enable Email/Password.
3. Firestore Database → create database.
4. In Firestore Rules, review and publish the contents of `firestore.rules`.
5. Project settings → General → Your apps → Web app. Copy the Web App config values:
   - apiKey
   - authDomain
   - projectId
   - appId
6. Open CHINAMAARKS and enter those four values on the setup screen.
7. Create teacher accounts in Firebase Authentication.

The API key is a public Firebase project identifier, not an administrator password. Never share teacher passwords. The included Firestore rule allows any authenticated teacher to read/write this school's assessments; add teacher-specific authorization before using it for sensitive or wider deployment.

## Build a test APK without installing Android Studio
1. Create/sign in to GitHub.
2. Create a new **private** repository named `chinamarks-v2-android`.
3. Extract this ZIP on your computer.
4. Upload all extracted files and folders (including `.github`) to the repository; commit to the `main` branch.
5. Open the repository → **Actions** → **Build CHINAMAARKS Android APK** → **Run workflow**.
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run, find **Artifacts**, and download `CHINAMAARKS-debug-APK`.
8. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.
9. Transfer `app-debug.apk` to your Android phone and install it. If Android asks, allow installation from that file manager/browser.

## Notes
- This package builds a debug/testing APK, not a Play Store release APK.
- The app needs internet access for Firebase login and online marks storage.
- If you change `www/index.html`, run the GitHub build workflow again.
- Do not publish Firebase administrator credentials or upload private student data to a public repository.
