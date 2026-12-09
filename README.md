# Soft Wear

A Flutter wardrobe app that builds outfits out of the clothes you already own. You add your pieces once, and it scores colour combinations, reads the temperature for your location, and remembers what you have worn so the next suggestion is not a repeat.

<p>
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white">
  <img alt="Dart" src="https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white">
  <img alt="State management" src="https://img.shields.io/badge/State-Cubit%20(flutter__bloc)-7C5CFF">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Auth%20%2B%20Firestore%20%2B%20Storage-FFCA28?logo=firebase&logoColor=black">
</p>

## What it does

- **Wardrobe.** Add clothing items with a photo, category, colour, season and style, then browse them by category.
- **Outfit engine.** Scores a top, bottom, shoes and an optional jacket against a colour-harmony model with explicit clash pairs, so an outfit comes back ranked instead of random.
- **Weather aware.** Reads the current temperature for the device location (geolocation plus a weather API) and switches season logic below 15°C and below 25°C, adding a jacket when it is cold or the occasion is formal.
- **Saved outfits.** Keeps the outfits you choose and feeds what you have already worn back into the next suggestion, so recent pieces rank lower.
- **Accounts.** Sign up and sign in with Firebase Authentication; items, photos and saved outfits live in Firestore and Firebase Storage.

## Built with

Flutter and Dart, `flutter_bloc` (Cubit) for state, `dartz` for typed error handling, Firebase Auth, Firestore and Storage, `geolocator` and `http` for the weather call, `shared_preferences` for the local cache, `image_picker` for item photos, `fl_chart` and `curved_navigation_bar` for the interface.

## Project structure

```
lib/
  main.dart                  Firebase init, cache init, app start
  Core/
    AI/                      clothing item model, outfit engine, saved outfit model
    Constants/               API keys and shared constants
    Networking/              API service layer
    Routing/                 named routes and router
    Shared Pref/             cache helper
    Shared/Widgets/          shared UI pieces
    Theme/                   app theme
    Utils/                   helpers
  Features/
    Auth/                    sign in and sign up
    Home/                    weather repository, model and cubit
    Wardrobe/                wardrobe data, repository and cubit
    Add_Item/                add a clothing item
    Main Layout/             navigation shell
```

Each feature keeps its own data, repository and cubit, so the interface talks to a cubit rather than to Firebase or the API directly.

## Run locally

```bash
flutter pub get
flutter run
```

Firebase is configured through the generated `firebase_options` / platform config files, and the weather call needs an API key in `lib/Core/Constants/api_constants.dart`.

## Team

Built as a two-person project with a fellow Flutter developer during our training.
