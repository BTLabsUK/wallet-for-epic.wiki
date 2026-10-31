Epic Cash Desktop runs on 64-bit Windows 10 and 11.

## Install

1. Open the downloads page, [epiccash.btlabs.uk/releases](https://epiccash.btlabs.uk/releases/), and
   download the Windows installer, `epic-cash-desktop-<version>-windows-x64-setup.exe`.
2. Run it. The installer is not code-signed yet, so SmartScreen shows **Windows protected your PC**
   the first time: choose **More info**, then **Run anyway**.
3. Follow the installer. It installs for your user only and needs no administrator rights.

The app installs under `%USERPROFILE%\Apps\EpicWallet`. Your wallets and settings live
separately, in `%USERPROFILE%\.epic_cash_desktop`, so uninstalling or reinstalling the app does not
touch them.

## Check the download (optional)

In PowerShell or Command Prompt:

```
certutil -hashfile epic-cash-desktop-<version>-windows-x64-setup.exe SHA256
```

Compare the result with the checksum shown on the downloads page.

## Without Tor

Each release also has a build without Tor (`notor` in the file name), for places where Tor is
not wanted or not allowed. It works the same, without the Tor options. An update keeps you on the
build you installed.

Next: [Your first wallet](Your-first-wallet).
