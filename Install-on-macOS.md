> The macOS build is a **preview**. It runs on Apple silicon Macs (M1 and later) only.

## Install

1. Download `EpicCashDesktop-<version>-macos.dmg` from the downloads page,
   [epiccash.btlabs.uk/releases](https://epiccash.btlabs.uk/releases/).
2. Open the disk image and drag **Epic Cash Desktop** to Applications.
3. Open it once. The disk image is not signed or notarised by Apple, so Gatekeeper blocks the
   first start. Go to **System Settings › Privacy & Security**, scroll to the Security section,
   click **Open Anyway** and confirm with your Mac login password.

   Or in Terminal:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/Epic Cash Desktop.app"
   ```

4. The keychain asks, once per version, to let the app use its saved data: choose
   **Always Allow**.

Your wallets and settings live in `~/.epic_cash_desktop`.

To update, the app opens the new disk image for you; drag the new app into Applications over the
old one ([Updates](Updates)).

## Check the download (optional)

```bash
shasum -a 256 EpicCashDesktop-<version>-macos.dmg
```

Next: [Your first wallet](Your-first-wallet).
