<<<<<<< HEAD
# TravelingApp
=======
# user_app_frontend

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

flutter clean
rm ios/Podfile.lock pubspec.lock
rm -rf ios/Pods ios/.symlinks ios/Flutter/Flutter.framework ios/Runner.xcworkspace
flutter pub get
cd ios
pod install
pod install --repo-update
cd ..
flutter run
>>>>>>> 0c6b6de (first commit)
