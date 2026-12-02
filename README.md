# Soft Wear — Smart Digital Wardrobe

Flutter application source package.

## Download the complete source

See [`soft_wear_project.zip`](./soft_wear_project.zip) for the complete Flutter project source, Firebase rules, and Arabic setup guide.

## Features
- Weather-aware outfit recommendations using local weather and location.
- Digital wardrobe with garment photos, categories, colors, and seasons.
- Firebase Authentication, Cloud Firestore, and Firebase Storage integration points.
- Local-first preview and SharedPreferences caching.
- Cubit state management and Light/Dark themes.
- Saved outfit suggestions.

## Setup
1. Download and extract `soft_wear_project.zip`.
2. Open the `soft_wear` folder in VS Code.
3. Run `flutter create . --platforms=android,ios` then `flutter pub get`.
4. Configure Firebase with `flutterfire configure` (generates the project-specific `lib/firebase_options.dart`).
5. Run `flutter run`.

See `soft_wear/README.md` and `soft_wear/دليل_التشغيل.md` inside the archive for full instructions.

> Firebase credentials are intentionally not included. Configure your own Firebase project before enabling cloud services.