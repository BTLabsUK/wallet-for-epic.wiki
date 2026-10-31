Epic Cash Mobile runs on Android 7.0 or newer, on 64-bit ARM phones (arm64-v8a), which is nearly
every phone sold in recent years.

## Install

1. On the phone, open the downloads page,
   [epiccash.btlabs.uk/releases](https://epiccash.btlabs.uk/releases/), and download
   `epic-cash-mobile-<version>-arm64-v8a.apk`.
2. Open the file. The first time, Android asks you to allow installs from this source (your
   browser or file manager): allow it, then install.

## Check the download (optional)

The APK is signed with BT Labs' release key. Its certificate SHA-256 is:

```
59e4c290f3922d8e7d3b189eb98e7002dc50754c52d612ea91e82386390ec0aa
```

On a computer with the Android SDK, `apksigner verify --print-certs <file>.apk` prints it. Android
itself refuses an update signed with any other key.

## Without Tor

Each release also has a build without Tor (`notor` in the file name). An update keeps you on the
build you installed.

## iPhone

An iOS version is planned. Until then, the downloads page carries only an unsigned preview build
for testers.

Next: [Your first wallet](Your-first-wallet).
