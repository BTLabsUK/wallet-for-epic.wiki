## Send to an address

1. Open **Send** and paste the recipient's address, or pick a contact.
2. Enter the amount. The **Network fee** is shown before you send. **All**, next to the amount,
   fills in the whole spendable balance minus the exact fee.
3. Press **Review send**, check, then **Send … EPIC**.

Send picks the [payment method](Payment-methods) from the address: an Epicbox address (`es…@server`)
goes by Epicbox, a web address by Link · HTTP, a `.onion` address by Link · Tor.

## Why the recipient has to answer

Epic Cash uses Mimblewimble: there are no addresses or amounts on the blockchain. The two wallets
build each transaction together, like a handshake:

1. Your wallet starts it and locks the coins being sent.
2. The recipient's wallet adds its part and signs.
3. Your wallet signs too, finishes the transaction and posts it to the network.

Over Epicbox the recipient does not have to be online: the payment waits until their wallet
opens. When their answer comes back, your wallet finishes and posts the transaction by itself. It
is final after 6 confirmations (a setting).

## Locked amounts and change

The balance is made of separate coins (outputs). A send spends whole outputs and returns the rest
as **change**, so part of the balance can be unavailable for a few minutes after a send:

- **Locked**: coins in a send that is not finished yet. Unlocked if the send is cancelled.
- **Awaiting finalization**: a transaction still waiting for the other wallet.
- **Confirming**: coins in a block with fewer confirmations than needed, including the change.

## No answer, or a send to cancel

After a few minutes without an answer the status says **Waiting for recipient**: ask them to open
their wallet. While a send waits for the answer, **Cancel** is certain and free: the coins are
unlocked at once. A send nobody answers cancels by itself after about a day (1,440 blocks).

Once the answer is in, the wallet finishes the payment and posts it in one step. A payment that
reached the network cannot be cancelled or undone; only the recipient can pay it back. If the
other side already has what it needs to finish a payment, Cancel offers two ways:
**Cancel for sure** moves the coins back to your wallet for the normal network fee, so the old
payment can never go through; **Stop waiting** is free and moves nothing.

Cancel is on the payment in **Activity**.

## Fees

Every transaction pays a small network fee to the miners. It depends on how many outputs the
transaction spends and creates, not on the amount, and is usually a small fraction of one EPIC.
