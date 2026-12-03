# Users — Flutter REST Client (Lab 14)

A Flutter application for browsing and filtering users from the JSONPlaceholder REST API. Supports offline caching, profile photos, authentication, and signed Android release builds.

## Run the Application

```bash
flutter pub get

# Default environment
flutter run

# Offline mode with fake data
flutter run --dart-define=USE_FAKES=true

# Local environment
flutter run --dart-define-from-file=env/local.json

# Production build
flutter build apk --release --dart-define-from-file=env/prod.json
```

## Release Build

```bash
flutter build apk --release --split-per-abi --obfuscate \
  --split-debug-info=build/symbols --dart-define-from-file=env/prod.json
```

### Build Information

| Property | Value |
|---|---|
| Application ID | kz.nurzhas.users |
| Version | 1.0.1+2 |
| Flutter | 3.50.1 |
| Dart | 3.14.0 |
| Android compileSdk | 37 |
| Build mode | Release |
| Environment | Production |
| API host | jsonplaceholder.typicode.com |

### APK Sizes

| Build | Size |
|---|---|
| Debug | Approximately 85 MB |
| ARM64 release | 17.5 MB |
| ARM32 release | 14.9 MB |
| x86_64 release | 18.8 MB |

The release APK was successfully built and installed on the Android emulator.

## Architecture

- `features/` — screens, ChangeNotifier models and repositories.
- `core/api/` — API client, HTTP requests and error handling.
- `core/env.dart` — environment configuration.
- Repository interfaces and fake implementations for testing and offline demos.
- Shared preferences, secure storage and local file caching.

## Pre-release Checklist

- [x] 1. **Application identity** — `kz.nurzhas.users`, with matching namespace.
- [x] 2. **Version configuration** — `1.0.1+2`, read from pubspec.yaml.
- [x] 3. **Release signing** — personal RSA 2048-bit signing key configured and release built.
- [x] 4. **Credential protection** — signing key stored outside the repository and key.properties ignored by Git.
- [ ] 5. **Key backup** — secure backup outside the laptop.
- [x] 6. **Production environment** — release built using env/prod.json.
- [ ] 7. **Internet permission** — verify main AndroidManifest.xml.
- [ ] 8. **Application name and icon** — verify launcher configuration.
- [ ] 9. **Splash screen** — verify Android 12 support.
- [ ] 10. **Debug UI** — verify developer options are hidden in release.
- [ ] 11. **Obfuscation and symbols** — build completed, symbol archive pending.
- [ ] 12. **Code quality** — run flutter analyze, flutter test and formatting checks.
- [ ] 13. **Physical device testing** — emulator installation completed; real phone testing pending.
- [ ] 14. **GitHub Release** — publish the ARM64 APK.

## Signing and Security

The release is configured to use a personal signing key stored outside the project. Signing passwords and private key files are excluded from Git.

## Reference

Reference implementation: https://github.com/Dilesss/flutter-1
