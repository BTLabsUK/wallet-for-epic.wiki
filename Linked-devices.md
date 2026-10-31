The same recovery phrase can open the same wallet on a phone and a computer. The blockchain gives
each device the balance and every confirmed payment, so the money always adds up. What it does
not show is what only the device that made a payment knows: who was paid, the message, a payment
still under way.

**Linking** two devices adds that. Each tells the other when it starts a payment and how it ends,
encrypted, over the Epicbox servers, so the two do not spend the same coins and each shows the
other's payments with their details.

## Link two devices

Both devices must already have the wallet, restored from the same recovery phrase: linking does
not create it on the other device.

1. Open Settings › This wallet › **Linked devices** on both and choose **Link a device**.
2. One device shows a code; the other scans it or pastes it.
3. Both show four pictures. Choose **They match** on each only if they are the same, in the same
   order.

Each device should use its own Epicbox server; the app offers to move one when they match.

## Good to know

- One other device can be linked. Remove it to link a different one.
- Each link has its own keys, made when the devices link; they cannot be worked out from the
  recovery phrase alone. Only the linked devices can read a notice; the servers cannot.
- Sync works only while the app is open; it catches up when the app starts, resumes or unlocks.
- The blockchain decides: a notice is a heads-up, and a payment counts once the chain shows it.
- **Pause sync** stops the notices for a while.
- Coins a linked device is spending are **held** on this one until its payment ends; **Release**
  frees them by hand.

## A lost device

Choose it under Linked devices and **Remove**: the link ends on both devices. Removing does not
protect the money: the lost device still holds the recovery phrase. If it may be in someone
else's hands, make a new wallet with a new phrase and send all the coins to it.
