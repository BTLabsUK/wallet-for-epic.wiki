## Your Epicbox address

Open **Receive**. Your Epicbox address is a long code that starts with `es` and ends in `@` and the
name of an Epicbox server, for example:

```
esXXXX…XXXX@epicbox.epiccash.com
```

It is safe to share: people need it to pay you, and nobody can take anything with it. Copy it, or
show its QR code, and give it to the person paying. When reading an address out, compare the
first six and the last six characters.

## What happens next

- The payment arrives by itself. If your wallet is closed when someone pays, the Epicbox server
  holds the payment and the wallet collects it the next time it is unlocked. (On the phone,
  receiving works while the app is open.)
- A new payment first waits for the sender's wallet to finish it, then shows as **Confirming**.
- After 6 confirmations, about 6 minutes, it can be spent. The number of confirmations is a
  setting (Settings › Advanced › Confirmations, 1 to 30).

Receiving needs the node to be synced: the status shows it.

## Other ways to receive

- **Link · Tor**: with [Tor](Tor-and-network-modes) on, the wallet also has a `.onion` address
  that other wallets can pay straight to while yours is open.
- **Link · HTTP** (desktop): another wallet pays straight to `http://<your address>:3415` while
  yours is open. Off while Tor is on.
- **Direct · File**: open a transaction file someone sent you, sign it, and send back the response
  file ([Payment methods](Payment-methods)).
- **Direct · QR** (phone): scan the sender's animated QR code, then show yours back.

## If you change Epicbox server

The part after `@` is your Epicbox server. Choosing another server changes your address: give the
new one to the people who pay you. Payments sent to the old address do not arrive.
