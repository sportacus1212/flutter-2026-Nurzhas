# Users — Flutter REST Client

A mobile application for browsing users from a REST API,
with authentication, city filtering, offline caching,
and profile photo support.

KBTU — Mobile Development, 2026.

## Run the Application

```bash
cd lab14
flutter pub get
flutter run --dart-define=USE_FAKES=true
```

## Architecture

- Feature-based architecture with screens, models and repositories.
- ChangeNotifier and Provider for state management.
- ApiClient for HTTP requests and error handling.
- Fake repositories for testing and offline demonstrations.
- Shared preferences, secure storage and offline file cache.

## Android Release

- Application ID: kz.nurzhas.users
- Version: 1.0.1+2
- Build mode: release
- Environment: production
- Signed ARM64 APK: 17.5 MB
- Successfully installed on Android emulator.

## Project

Nurzhas Bergenbay — KBTU

Personal contributions:
- Android application configuration.
- Flutter and Gradle compatibility fixes.
- Personal signing key configuration.
- Production APK build and emulator installation.


