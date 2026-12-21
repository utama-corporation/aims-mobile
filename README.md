# AIMS Mobile

Flutter-based Android client for AIMS Mobile.

## Requirements

- Flutter 3.50+ / Dart 3.14+
- Android device or emulator (minSdk 28)
- Reachable backend API endpoint

## Getting started

```bash
flutter pub get
flutter run --dart-define=API_BASE_URL=https://<api-host>
```

Notes:

- Debug builds fall back to `http://10.0.2.2:4000` when `API_BASE_URL` is omitted (Android emulator host loopback). Pass `API_BASE_URL` when running on a physical device or against a remote API.
- Release builds require `API_BASE_URL`; the value is provided at build time from `config/release.json`.

## Quality checks

```bash
flutter analyze
flutter test
```

Device smoke test:

```bash
flutter test integration_test -d <device-id>
```

## Release build

```bash
bash tool/build_release.sh
```

The script builds `flutter build apk --release --dart-define-from-file=config/release.json` and writes a versioned APK to `build/app/outputs/flutter-apk/aims-mobile-<version>.apk`.

- Raise the build number in `pubspec.yaml` before publishing a new release.
- Release signing uses local-only, gitignored files: `android/keystore/aims-release.jks` and `android/key.properties`. Back these up securely.
- Losing the signing key means installed apps can no longer be updated in place. APKs signed with a different key require an uninstall, which clears local app data.

## Download and distribution

- Download APK: https://github.com/ridhoauliama97/aims-mobile-releases/releases/latest/download/aims-mobile.apk
- Release notes: https://github.com/ridhoauliama97/aims-mobile-releases/releases/latest

Install manually by opening the APK on the Android device, allowing installation from unknown sources for the browser/file manager, and confirming any Play Protect prompt. Install over the previous version to keep local data.

When publishing a new release, upload the built APK as an asset named `aims-mobile.apk` in a new GitHub Release in `ridhoauliama97/aims-mobile-releases` (tag format containing `build.<N>`, e.g. `v1.0.0-build.20`). The download link above always points to the latest release.

In-app update checks the latest release in that distribution repository and opens the Android installer after downloading the APK. Devices running an older build without the updater need one manual install first.

## Project layout

```text
lib/                Application source
test/               Unit and widget tests
integration_test/   Device smoke tests
tool/               Build and maintenance scripts
```

## Notes

- Keep the release keystore and signing properties local; they are gitignored and must not be committed.
- Local app data and pending changes are stored per signed-in account. Uninstalling the app or clearing its data removes them.
