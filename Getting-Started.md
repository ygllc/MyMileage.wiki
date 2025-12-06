### Prerequisites
- Android Studio (prefer the latest stable release)
- JDK 11+ (as required by the Gradle config)
- Android SDKs and emulators as needed

### Download & Install:
You have three main ways to obtain and run MyMileage:

1. Google Play (recommended if available)  

   <a href="https://play.google.com/store/apps/details?id=com.yg.mileage&utm_source=na_Med" target="_blank" rel="noopener noreferrer">
     <img width="239" height="71" alt="GetItOnGooglePlay_Badge_Web_color_English" src="https://github.com/user-attachments/assets/861fa019-7887-4dc7-a451-54f665979d8b" />
   </a>  

   Installing from Play gives you automatic updates and is the simplest approach for end users.

2. GitHub Releases / APK (manual install)
   - Visit: https://github.com/yg-sudo/MyMileage/releases
   - Download the latest APK (if provided) from a release.
   - On your Android device, enable installation from unknown sources (or use the system prompt) and install the APK.
   - Note: Only install APKs from trusted sources. If you download an unsigned or third-party build, be cautious.

3. Build from source (developer)
   - Clone the repo:
     ```bash
     git clone https://github.com/yg-sudo/MyMileage.git
     cd MyMileage
     ```
   - Open the project in Android Studio and run (or build an APK):
     ```bash
     ./gradlew :app:assembleDebug
     ```
   - Install with:
     ```bash
     ./gradlew :app:installDebug
     ```

Open in Android Studio (if building)
1. Open Android Studio → Open an existing project → choose the cloned MyMileage folder.
2. Let Gradle sync and download dependencies.
3. Select an emulator or device and press Run.

Run on device/emulator
- Select an emulator or connected device and press Run (Shift+F10) in Android Studio.
- Or build from the command line:
```bash
./gradlew :app:assembleDebug
```