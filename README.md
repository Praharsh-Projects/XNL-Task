# XNL-Task

Flutter-based banking UI task project.

## What This Project Is
- A cross-platform Flutter app scaffold focused on banking-style UI screens.
- Includes dashboard/cards interfaces and bottom navigation flow.
- Structured for Android, iOS, Web, macOS, and Windows targets.

## Main Features
- Dashboard screen with account and activity widgets.
- Card management page with swipable card UI.
- Root app with animated bottom navigation.
- Local JSON-like data sources under `lib/data_json`.
- Shared theming via `lib/theme`.

## Tech Stack
- Flutter
- Dart
- `animated_bottom_navigation_bar`
- `flutter_icons`

## Key Folders
- `lib/main.dart` - app entry point.
- `lib/pages/` - core pages (`root_app`, `dashboard_page`, `card_page`).
- `lib/data_json/` - sample structured data.
- `assets/images/` - visual assets.

## Run Locally
```bash
flutter pub get
flutter run
```

Run tests:
```bash
flutter test
```

## Notes
This repository is focused on frontend/mobile task implementation and UI structure.
