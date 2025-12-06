**Q**: Where do I find the source code?
  
**A**: The Android source is in `app/src`. Open the project in Android Studio to browse packages and files.

**Q**: Where can I download the app?
  
**A**: You have two primary options:

- Google Play (recommended):
  
  <a href="https://play.google.com/store/apps/details?id=com.yg.mileage&utm_source=na_Med" target="_blank" rel="noopener noreferrer">
    <img width="239" height="71" alt="GetItOnGooglePlay_Badge_Web_color_English" src="https://github.com/user-attachments/assets/861fa019-7887-4dc7-a451-54f665979d8b" />
  </a>

- GitHub Releases: Download release artifacts or APK files from https://github.com/yg-sudo/MyMileage/releases to sideload the app onto your device.

**Q**: Is there a backend required?  

**A**: There is a Firebase config file included (`app/google-services.json`), which suggests the app communicates with Firebase services. Confirm which Firebase products are used by inspecting the code under `app/src` (Auth, Firestore, Realtime DB, Analytics, etc.).

**Q**: How do I add a new vehicle type or setting?  

**A**: Add model objects and persist them in the chosen storage (local DB or Firebase). Update the ViewModel and UI screens accordingly and add migrations if using a local DB.