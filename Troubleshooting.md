### Common issues and solutions

- Gradle build fails with version mismatch:
  - Check `gradle.properties`, root `build.gradle.kts`, and `app/build.gradle.kts` for consistent versions.
- Firebase not working after replacing google-services.json:
  - Re-sync Gradle and rebuild the project. Confirm the package name in Firebase matches the app's package name.
- Runtime crashes on start:
  - Inspect Logcat, reproduce in debug, and create a minimal reproduction. Check for missing runtime permissions (location, storage) that mileage tracking might require.