# Soft Wear — Smart Digital Wardrobe

Flutter smart wardrobe application built with Dart, Cubit, Firebase integration, local caching, and weather-aware outfit suggestions.

## Complete source

The complete Flutter source package is available in [`soft_wear_project.tar.xz`](./soft_wear_project.tar.xz). Download it from the repository and extract it to get the `soft_wear/` project folder, Firebase security rules, and Arabic setup guide.

Extract on Linux/macOS/Git Bash with:

```bash
tar -xJf soft_wear_project.tar.xz
```

## Features
- Weather-aware outfit recommendations using local weather and geolocation.
- Digital wardrobe with garment photos, categories, colors, and seasons.
- Firebase Authentication, Cloud Firestore, and Firebase Storage integration.
- Local-first preview and SharedPreferences caching.
- Cubit state management and Light/Dark themes.
- Saved outfit suggestions.

## Run the app
From inside the extracted `soft_wear/` directory:

```bash
flutter create . --platforms=android,ios
flutter pub get
flutterfire configure
flutter run
```

`flutterfire configure` generates the project-specific `lib/firebase_options.dart` for your Firebase project. Firebase credentials are intentionally not included; configure your own Firebase project before enabling cloud services.

## Notes
The source package is provided as a Flutter starter project. Generate the Android/iOS platform folders using the command above and configure Firebase before running against your own backend.