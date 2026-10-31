The first screen offers three ways in.

| | Desktop | Phone |
|---|---|---|
| **Create a new wallet** | yes | yes |
| **Restore from phrase** (any Epic Cash wallet's recovery phrase, e.g. from Stack Wallet or Epic Pay) | yes | yes |
| **Import wallets** from an older Epic Wallet (the GUI wallet) or the `epic` command-line wallet | yes | no |

## Create a new wallet

**Desktop**

1. Choose **Create a new wallet**, give it a name and a password. The password unlocks the wallet
   on this computer; only the recovery phrase restores the coins.
2. Make sure nobody can see the screen, then **Reveal phrase**. Write the 24 words on paper, in
   order.
3. Tick **I have written down all 24 words** and continue.
4. Setup asks which node and Epicbox server to use. The defaults (`node.epiccash.com` and
   `epicbox.epiccash.com`) work for most people; you can change them later.

**Phone**

1. Choose **Create a new wallet**.
2. Choose a 6-digit PIN. You can also unlock with your fingerprint or face, and later switch to
   a longer passphrase under Settings › Security.
3. Back up the recovery phrase: Settings › Security › **Back up recovery phrase** shows the words.
   Write them on paper.

> The recovery phrase is the only way to get your EPIC back if the device is lost or the
> password or PIN is forgotten. Never store it as a photo, screenshot or file, never type it into
> a website or chat. Nobody from Epic Cash or BT Labs will ever ask for it.

## Restore from a phrase

Choose **Restore from phrase**, enter the words and choose a password (desktop) or PIN (phone). The
wallet then scans the blockchain for its coins; the balance appears after that first scan, and the
payments it finds are labelled **Restored**. More in [Backup and restore](Backup-and-restore).

## Import from an older Epic wallet (desktop)

**Import wallets** looks for the folders of older Epic Wallet versions and of the `epic`
command-line wallet, or lets you pick a folder. Old folders are only read, never changed or
deleted. Ticked wallets are added to the app, and their history is rebuilt by a chain scan.

Before importing, make sure you have the recovery phrase of every wallet: the app asks you to
confirm this once.

## After the first start

- The wallet connects to its node and Epicbox server. Once the node is synced you can
  [receive](Receiving) and [send](Sending).
- Desktop: a short tour shows the main pages. Several wallets can live side by side
  (Settings › All wallets).
- Everything most people never need is hidden under Settings › **Advanced**, off by default.
