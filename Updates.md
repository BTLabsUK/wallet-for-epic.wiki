The app checks for a new version shortly after the wallet opens and from time to time while it
runs. When one is out it tells you; nothing is installed without your click.

| Platform | How it updates |
|---|---|
| Windows | **Restart to update** runs the new installer silently, then opens the app again. |
| Linux | **Restart to update** replaces the AppImage in its folder and starts it again. |
| macOS | The app opens the new disk image; drag the new app into Applications over the old one. |
| Android | The app downloads the new APK and hands it to Android, which asks you to install it. |

You can also check by hand: Settings › About › Updates (desktop).

## How an update is checked

- The release information is a file signed by BT Labs. The app checks the signature with keys
  built into it before it reads anything; an unsigned, forged, expired or older file is ignored.
- The download is checked against the size and SHA-256 the signed file names.
- On Android, the system itself also insists on the same app, a higher version and the same
  signing key.
- A build without Tor only ever updates to a build without Tor, and a Tor build to a Tor build.
- With Tor on, the app checks and downloads over Tor.

Turn the check off with `update_check = false` in the [settings file](Nodes-and-Epicbox-servers#the-settings-file);
in the **Node only** and **Kill switch** modes it is off.

## Versions

Versions are dates: `26.10.25` is year 26, month 10, release 25 of that month. Settings › About
shows yours. Only the latest release receives fixes.

## An update that did not finish (Windows)

If the installer was stopped part way, the wallet notices at the next start and offers
**Try again**.
