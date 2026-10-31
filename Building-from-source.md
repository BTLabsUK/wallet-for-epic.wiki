The app is Flutter; its wallet engine, LEPIC, is Rust. A build first fetches LEPIC and its
Flutter binding at the commits this repository pins, builds the native library, then builds the
app.

## What you need

| Tool | Version | For |
|---|---|---|
| Flutter | 3.47.5 (`scripts/linux/flutter.version`) | the app, every platform |
| Rust | rustup; LEPIC pins its toolchain in `rust-toolchain.toml` | LEPIC |
| Git, a C compiler, CMake | any recent | LEPIC and the desktop runners |
| GTK 3 dev packages, clang, ninja, pkg-config | your distribution's | Linux |
| Android SDK + NDK, Java 21, cargo-ndk | Flutter's default SDK and NDK | Android |
| Visual Studio 2022 Build Tools (C++), PowerShell 7 | 2022 | Windows |
| Xcode | a current release | macOS (Apple silicon) and iOS |

`tools/env.sh` sets the usual paths (Flutter, Java, Android SDK and NDK). Each value is only a
default: set the variable to use your own.

## Get the source and the pinned engine

```bash
git clone https://github.com/BTLabsUK/wallet-for-epic
cd wallet-for-epic
. tools/env.sh
tools/lepic.sh sync
```

`tools/lepic.sh sync` clones lepic-flutter and LEPIC into `app/third_party/` at the commits in
`tools/lepic-flutter.rev` and `tools/lepic.rev`. By default it clones them from GitLab; set
`LEPIC_REPO` and `LEPIC_FLUTTER_REPO` to a local checkout or another URL to use those instead.

## Linux

```bash
tools/lepic.sh build linux
cd app
flutter pub get
flutter run -d linux -t lib/main_desktop.dart
```

The release AppImage is built in an Ubuntu 22.04 container: `scripts/build-linux.sh` (needs
Docker or Podman).

## Android

```bash
tools/lepic.sh build android     # arm64-v8a, armeabi-v7a and x86_64, with cargo-ndk
cd app
flutter run -t lib/main.dart
```

`app/tool/build_android_release.sh` builds a release APK. It needs your own signing key, named by
`WFE_ANDROID_KEY_PROPERTIES`; without one it stops. Your build cannot update an installed copy
from the downloads page, since Android requires the same signing key.

## Windows

In PowerShell 7:

```powershell
pwsh -NoProfile -File app\tool\build_windows.ps1            # a portable folder and zip
pwsh -NoProfile -File app\tool\build_windows_release.ps1    # the installer (needs Inno Setup 6)
```

## macOS and iOS

On a Mac:

```bash
tools/build-apple.sh         # toolchain check, sources, LEPIC, the .app and .dmg, the Simulator app
tools/build-apple.sh help    # every step
```

No Apple account is needed for these: the macOS app is signed ad hoc, and the iOS build is
unsigned.

## Without Tor

`WFE_TOR=0` before any of the commands above builds without Tor: LEPIC without its `tor` feature,
no tor binary, and the Tor settings left out of the app.

## Tests

```bash
cd app
flutter analyze
flutter test                 # needs the Linux library from tools/lepic.sh build linux
```

From the repository root, `tools/check.sh` checks LEPIC at the pin, runs the analyzer and the
tests your change touches (`tools/check.sh --list` shows which). Tests that need the network
(`app/test/*_live_test.dart`) skip themselves unless their environment variables are set.
