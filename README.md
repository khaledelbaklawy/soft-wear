# Soft Wear — Smart Digital Wardrobe

Flutter smart wardrobe application built with Dart, Cubit, Firebase, local caching, and weather-aware outfit suggestions.

> **Repository status:** the project overview is published. The full source archive has not yet been committed to this repository.

## Features in the project package
- Weather-aware outfit recommendations using local weather and geolocation.
- Digital wardrobe with garment photos, categories, colors, and seasons.
- Firebase Authentication, Cloud Firestore, and Firebase Storage integration.
- Local-first preview and SharedPreferences caching.
- Cubit state management and Light/Dark themes.
- Saved outfit suggestions.

## Add the complete source to this repository
1. Download the `Soft Wear` source ZIP from the ChatGPT conversation where it was generated.
2. Extract it and locate the `soft_wear` project folder.
3. Clone this repository:

   ```bash
   git clone https://github.com/khaledelbaklawy/soft-wear.git
   ```

4. Copy the extracted `soft_wear` folder into the cloned repository.
5. Commit and push the project:

   ```bash
   git add .
   git commit -m "Add Soft Wear Flutter application"
   git push origin main
   ```

## Run the app
From inside the `soft_wear` directory:

```bash
flutter create . --platforms=android,ios
flutter pub get
flutterfire configure
flutter run
```

`flutterfire configure` generates the real `lib/firebase_options.dart` for your Firebase project. Firebase credentials are intentionally not included in this repository.