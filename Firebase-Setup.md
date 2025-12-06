The repository includes `app/google-services.json`, which indicates Firebase services are configured. Follow these steps to set up your own Firebase project or update the existing config.

1. Go to https://console.firebase.google.com and create a new project (or use the existing one if you have access).
2. Add an Android app to the Firebase project using the app's package name (verify package name in `app/src/main/AndroidManifest.xml`).
3. Download the generated `google-services.json` and replace `app/google-services.json` in the repository.
4. Make sure the Firebase SDK entries (if any) are present in `app/build.gradle.kts`. Run a Gradle sync.

### Security note
- Do not commit secrets (API keys beyond what Firebase puts in google-services.json) or service account files to the public repo. If you need to store sensitive credentials for CI, use secret storage.