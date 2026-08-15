# Build

## Overview

The project produces four artifacts:
- Go **server** binary;
- **Linux desktop** bundle (Flutter release);
- **Android APK** (release and debug);
- **AppImage** for Linux.

## Prerequisites

| Tool | Purpose |
|---|---|
| Go 1.26+ | Server |
| Flutter SDK (stable) | App |
| Android SDK (`ANDROID_HOME`/`adb`) | APK |
| cmake, ninja, clang, GTK3 dev | Flutter Linux build |
| Java 17 (JDK) | Gradle for Android |
| `appimagetool` | AppImage |
| Python 3 | Build script |

Typical project wrapper env: `export JAVA_HOME=/usr/lib/jvm/java-17-openjdk` and `export PATH="$HOME/Android/Sdk/platform-tools:$PATH"`.

## Automatic build (recommended)

```bash
python3 scripts/build.py --check-only      # environment report only
python3 scripts/build.py                   # full build pipeline
python3 scripts/build.py --download-tools  # fetch appimagetool if missing
```

It checks the toolchain, then builds the server, the Linux bundle, the APK and the AppImage. Artifacts land in `server/dist/`.

Useful flags: `--no-server`, `--no-linux`, `--no-apk`, `--no-appimage`.

Note: the version (`APP_VERSION`) and build timestamp (`APP_BUILD_TIME`) are injected via `--dart-define` and read from `app/pubspec.yaml` (format `x.y.z+build`). Debug builds without the defines show `dev`/`unknown`.

If the AppImage build fails with "Text file busy", delete the output file first:

```bash
rm -f server/dist/passone-*-x86_64.AppImage
```

## Manual build

### Server

```bash
cd server
go build -o passone ./cmd/passone
```

### Linux desktop

```bash
cd app
flutter pub get
flutter build linux --release
./build/linux/x64/release/bundle/passone_app
```

### Android

```bash
cd app
flutter build apk --release      # build/release apk
flutter build apk --debug        # build/debug apk
```

Note: the release signing uses the debug keystore (see `app/android/app/build.gradle.kts`), so the APK can also be installed on a test device with `adb install -r`.

### AppImage

After the Linux build, the bundle is packaged with `appimagetool` (configuration in `scripts/build.py`).

## Cleaning

A clean rebuild requires deleting `app/build/` before relaunching the build.
