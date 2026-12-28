# Free Unlimited AI Video Maker — Android Studio Project

This archive contains the complete Kotlin + Gradle Android Studio project (`com.freeaivideomaker.app`) configured for:

- **Debug APK** (`app-debug.apk` — ready to install and test on Android phones)
- **Signed Release APK** (`app-release.apk` — signed automatically when signing credentials are provided)
- **Android App Bundle** (`app-release.aab` — ready for Google Play Console upload)

## Why the APK/AAB must be compiled with Android SDK

This cloud web workspace does not include the Android SDK or Java compiler, so the app exports the complete build-ready Android project instead of a fake APK. You can compile the real APK/AAB using **either** Option 1 (no PC needed) or Option 2 (Android Studio).

---

## Option 1: Build APK & AAB on GitHub Actions (No PC Required)

1. Create a new GitHub repository and upload the contents of this ZIP folder.
2. Open the **Actions** tab on GitHub.
3. Click **Build Android APK & AAB** -> **Run workflow**.
4. When the run finishes (~2–4 min), download:
   - `app-debug-apk` (`app-debug.apk`) for instant phone testing
   - `app-release-apk` (`app-release.apk`)
   - `app-release-aab` (`app-release.aab`) for Google Play

### Signing the Release APK/AAB (Optional)
Add these 4 repository secrets in **GitHub Settings → Secrets and variables → Actions**:
- `ANDROID_KEYSTORE_BASE64`: base64 contents of your `.jks` keystore file
- `ANDROID_KEYSTORE_PASSWORD`: your keystore password
- `ANDROID_KEY_ALIAS`: your key alias
- `ANDROID_KEY_PASSWORD`: your key password

---

## Option 2: Build in Android Studio (Windows / Mac / Linux)

1. Install **Android Studio** (Ladybug or newer).
2. Open this folder (`File → Open`).
3. Wait for Gradle Sync to complete (it downloads Android SDK 35 dependencies automatically).
4. Update `APP_BASE_URL` in `gradle.properties` only if you move the backend to a custom domain.
5. Build APK:
   - Debug APK: **Build → Build Bundle(s) / APK(s) → Build APK(s)**
   - Signed Release APK or AAB: **Build → Generate Signed Bundle / APK...**
   - Or copy `keystore.properties.example` to `keystore.properties`, fill in your keystore info, and run:
     ```bash
     gradle assembleRelease bundleRelease
     ```

---

## How to Install the APK on Your Android Phone

1. Transfer `app-debug.apk` (or signed `app-release.apk`) to your Android phone.
2. Tap the APK file in **Files** or **Downloads**.
3. If prompted, allow **Install unknown apps** for your browser or file manager.
4. Tap **Install** and open **Free Unlimited AI Video Maker**.

---

## বাংলা নির্দেশনা (সংক্ষিপ্ত)

1. এই ZIP ফাইলটি আনজিপ করে **Android Studio**-তে খুলুন (অথবা GitHub-এ আপলোড করে **Actions** ট্যাব থেকে ক্লাউডেই APK ও AAB ডাউনলোড করুন)।
2. কোনো পেইড সাবস্ক্রিপশন বা কয়েন লাগবে না — এটি সরাসরি আপনার লাইভ Free Unlimited AI Video Maker ব্যাকএন্ডের সাথে যুক্ত থাকবে।
3. **Android ফোনে ইনস্টল করতে:** ডাউনলোড করা `.apk` ফাইলে ট্যাপ করুন → **Install unknown apps** অনুমতি দিন → **Install** চাপুন।
4. তাৎক্ষণিক ব্যবহারের জন্য Chrome ব্রাউজার থেকে অ্যাপের **Install App** বাটনে ট্যাপ করেও সরাসরি ফোনের হোম স্ক্রিনে ইনস্টল করতে পারবেন।
