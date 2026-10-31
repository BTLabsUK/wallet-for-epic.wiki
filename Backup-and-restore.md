## The recovery phrase is the backup

A new wallet has a recovery phrase of 24 words. It is the key to the money: with it the wallet can
be restored on any phone or computer, and anyone else who has it can take the EPIC.

- Write the words on paper, in order, and keep the paper somewhere safe and offline.
- Never keep them as a photo, screenshot or file; never type them into a website or chat.
- To see them again: Settings › **Recovery phrase** (desktop) or Settings › Security ›
  **Back up recovery phrase** (phone), then your password or PIN.
- Better not to copy them. If you do, the wallet clears the clipboard after 60 seconds, and when it
  locks or closes.

## What a restore brings back

The phrase brings back everything on the blockchain: the balance. It cannot bring back what was
never on the blockchain: who paid what, notes and labels, contacts, invoices, settings and wallet
names.

Those are kept by the **wallet data file**: Settings › This wallet › **Export wallet data**. Keep
the file somewhere other than the device (on a phone, for example, in email or cloud storage).

The wallet data file is not the recovery phrase. It holds no words and cannot restore a wallet on
its own.

## Restore a wallet

1. Choose **Restore from phrase**: on the first screen; on desktop also Unlock › Add a wallet or
   Settings › All wallets; on the phone also Settings › This wallet.
2. Enter the words and choose a password (desktop) or PIN (phone).
3. The wallet scans the blockchain for its coins. The balance appears after this first scan;
   payments it finds are labelled **Restored**.
4. The app then offers to import a wallet data file, if you have one.

Phrases from other Epic Cash wallets, such as Stack Wallet or Epic Pay, restore the same way.

## Balance looks wrong?

Run **Recheck balance** (Settings › Recheck balance on desktop, Settings › This wallet › Recheck
balance on the phone). It reads the whole blockchain again for this wallet's coins.

## Forgotten password or PIN

Restore the wallet from its recovery phrase and choose a new one. On the phone, delete the wallet
on the unlock screen first. Without the phrase the EPIC cannot be recovered.

## Desktop: the wallet's files

The wallet's files are in Settings › This wallet › **Wallet folder**, inside the data folder
`~/.epic_cash_desktop` (`%USERPROFILE%\.epic_cash_desktop` on Windows). Keep the recovery phrase
even if you copy these files: it works when the files are lost.
