Epic Cash Desktop for Linux is an AppImage for 64-bit x86 (x86_64). It runs on current desktop
distributions without installing anything.

## Install

1. Download `EpicCashDesktop-<version>-x86_64.AppImage` from the downloads page,
   [epiccash.btlabs.uk/releases](https://epiccash.btlabs.uk/releases/).
2. Make it executable: right-click › Properties › Permissions › **Allow executing file as
   program**, or in a terminal:

   ```bash
   chmod +x EpicCashDesktop-<version>-x86_64.AppImage
   ```

3. Run it (double-click, or `./EpicCashDesktop-<version>-x86_64.AppImage`).

The AppImage needs FUSE (`fusermount3`), which default desktops have. Without FUSE, run it with
`--appimage-extract-and-run`.

Keep the AppImage in a folder you can write to: in-app updates replace the file in place.

Your wallets and settings live in `~/.epic_cash_desktop`, apart from the AppImage.

## Check the download (optional)

```bash
sha256sum EpicCashDesktop-<version>-x86_64.AppImage
```

Compare the result with the checksum on the downloads page.

## Without Tor

Each release also has a build without Tor (`notor` in the file name). An update keeps you on the
build you installed.

Next: [Your first wallet](Your-first-wallet).
