### Gradle tasks (examples)
- Assemble debug APK:
  ```bash
  ./gradlew :app:assembleDebug
  ```
- Install on a connected device:
  ```bash
  ./gradlew :app:installDebug
  ```
- Clean build:
  ```bash
  ./gradlew clean
  ```

### Release build notes
- The app includes `app/proguard-rules.pro`. Check ProGuard/R8 configuration before publishing.
- Ensure signing config is set in `app/build.gradle.kts` (or provide a signing config via a local properties or CI secret).

### Troubleshooting
- If Gradle sync fails, run `File > Sync Project with Gradle Files` in Android Studio.
- If you get a missing SDK or compile error, install the SDK platform indicated by Android Studio or check `compileSdk` in `app/build.gradle.kts`.