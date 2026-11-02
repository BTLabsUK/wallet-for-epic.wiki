# Epic Cash Desktop and Epic Cash Mobile

Epic Cash Desktop (Windows, Linux, macOS preview) and Epic Cash Mobile (Android, iOS preview): the Flutter app on top of the [LEPIC](https://github.com/BTLabsUK/lepic/wiki) wallet core.

The full documentation, with search, is at **[docs.btlabs.uk](https://docs.btlabs.uk)**. These wiki pages are generated from it.

## Use the wallet

- [User guide](User-guide): What the two wallets are, what they run on, and where to start.
- [Install](Install): Download and install Epic Cash Desktop or Epic Cash Mobile on each platform.
- [Your first wallet](Your-first-wallet): Create a wallet, choose a password or PIN, and write down the recovery phrase.
- [Recovery phrase](Recovery-phrase): The words that are the backup and the key to the money.
- [Send and receive](Send-and-receive): Receive your first EPIC, send to someone, and what happens in between.
- [Payment methods](Payment-methods): Epicbox, Link · HTTP, Link · Tor, Direct · File Transfer and Direct · QR Payment, and when to use each.
- [Addresses](Addresses): What an Epicbox, HTTP or Tor address looks like, and how to check one.
- [Cancelling a payment](Cancelling-a-payment): When Cancel is certain, when it is not, and what happens to the coins.
- [Contacts, pairing and invoices](Contacts-pairing-and-invoices): Contacts, pairing with a contact once, verifying, and invoices between paired contacts.
- [Linked devices](Linked-devices): One wallet on two or more of your own devices, kept in step with encrypted notices.
- [Nodes and your own node](Nodes-and-your-own-node): What a node does for the wallet, public nodes, the built-in node, and your own node.
- [Epicbox](Epicbox): The server that carries payments between wallets and holds them while the other wallet is offline.
- [Tor](Tor): One switch routes the wallet's connections through Tor and gives it its own .onion address.
- [Network modes](Network-modes): Standard, Tor only and Offline, and what each one lets the wallet reach.
- [Privacy](Privacy): What is on the blockchain, what the wallet sends and to whom, and what never leaves the device.
- [Backups and wallet data](Backups-and-wallet-data): The recovery phrase backs up the money; the wallet data file backs up everything else.
- [Restore and move a wallet](Restore-and-move-a-wallet): Restore from the recovery phrase, bring back wallet data, and import wallets from older Epic Cash apps.
- [Updates](Updates): How each build gets new versions, and how the app checks an update before installing it.
- [Advanced settings](Advanced-settings): The switches that add the parts most people never need, and the experimental features.
- [How Epic Cash works](How-Epic-Cash-works): Why both wallets take part, confirmations, outputs and change, fees.
- [Troubleshooting](Troubleshooting): The usual causes when something goes wrong, and what to do.
- [FAQ](FAQ): Short answers to common questions about Epic Cash Desktop and Epic Cash Mobile.
- [Glossary](Glossary): The words the app uses, in plain language.

## Build the app

- [Developer guide](Developer-guide): The three repositories behind Epic Cash Desktop and Epic Cash Mobile, and where to start reading.
- [Architecture](Architecture): How Epic Cash Desktop and Mobile, the lepic-flutter binding and the LEPIC wallet core fit together.
- [Build from source](Build-from-source): How the app, LEPIC and lepic-flutter fit together for a build, and where to find the steps for each platform.
- [Build for Linux](Build-for-Linux): Build the Epic Cash Desktop AppImage in an Ubuntu 22.04 container.
- [Build for Windows](Build-for-Windows): Build the Epic Cash Desktop installer on Windows with PowerShell.
- [Build for Android](Build-for-Android): Build the signed Epic Cash Mobile APK, or the App Bundle, with the release script.
- [Build for macOS and iOS](Build-for-macOS-and-iOS): Build the macOS and iOS previews on a Mac with tools/build-apple.sh.
- [Build variants](Build-variants): Build without Tor, and build for Google Play, F-Droid or the Microsoft Store.
- [Dev environment](Dev-environment): The toolchain versions the app and LEPIC build with, the variables tools/env.sh sets, and editor setup.
- [Testing](Testing): How to run the app's checks and LEPIC's test, interop, conformance and fuzz suites.
- [Releases](Releases): How the app and LEPIC are versioned and what cutting a release involves.
- [Contributing](Contributing): How to propose a change to the app, LEPIC or lepic-flutter: commit format, sign-off and checks.
- [Report a security issue](Report-a-security-issue): How to report a vulnerability in Epic Cash Desktop, Epic Cash Mobile, LEPIC or lepic-flutter.
