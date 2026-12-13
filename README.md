# Tourism Guide App

A Flutter app that lists tourist attractions in Egypt, shows details for each one, and keeps a favorites list per account.

## What it does

- Sign up and sign in with Firebase Authentication; the user record lives in Cloud Firestore
- Explore screen with a search field, category filter and attraction cards built from a local data file
- Details screen for each attraction, with the summary and image pulled from the Wikipedia REST API
- Favorites kept per account in Firestore
- Booking screen to pick a date and a number of tickets (no payment, no backend)
- Profile screen with the account details

## Stack

- Flutter and Dart, Material 3
- Provider for state (`AuthProvider`, `PopularProvider`)
- Firebase: `firebase_core`, `firebase_auth`, `cloud_firestore`
- `http` for the Wikipedia API, `url_launcher` for external links

## Run locally

```bash
flutter pub get
flutter create .   # the android and ios folders are not in the repo; this regenerates them
flutter run
```

The app needs its own Firebase project first: add `google-services.json` for Android and `GoogleService-Info.plist` for iOS, since neither is in the repo.

## Structure

- `lib/screens/` splash, login, signup, home (Explore / Favorites / Profile), details, booking
- `lib/provider/` auth state and the attractions/favorites state
- `lib/services/wikipedia_service.dart` Wikipedia summary lookup
- `lib/data/attractions_data.dart` the attraction list
- `lib/models/`, `lib/widgets/`, `lib/constants/`
