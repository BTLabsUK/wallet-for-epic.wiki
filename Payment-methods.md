Both wallets take part in every Epic Cash transaction, so something has to carry the messages
between them. The app has three families of methods.

| Method | How the messages travel | Recipient online? | Desktop | Phone |
|---|---|---|---|---|
| **Epicbox** (default) | through an Epicbox server, which holds them until the other wallet opens | no | yes | yes |
| **Link · HTTP** | straight to the other wallet's web address | yes, open right now | yes | send only |
| **Link · Tor** | straight to the other wallet's `.onion` address, over Tor | yes, open right now | yes | yes |
| **Direct · File Transfer** | as files you pass by hand (email, chat, USB stick) | no | yes | yes |
| **Direct · QR Payment** | as an animated QR code between two phones side by side | both there | no | yes |

Each method is a switch under Settings › **Transactions** (Payment methods). Epicbox is on by
default. A method that is off does not appear on Send and Receive. **Send starts on** sets the
method the Send screen opens with.

## Epicbox

The everyday method. The Epicbox server is a meeting point: it holds a payment sent to you until
your wallet comes online, and carries your wallet's answer back. The messages are encrypted, and
Epicbox cannot spend the coins. See [Nodes and Epicbox servers](Nodes-and-Epicbox-servers).

## Link · HTTP and Link · Tor

The payment goes straight to the recipient's own wallet, which has to be open at that moment.

- Link · HTTP: a web address such as `http://host:3415`. On desktop, receiving by HTTP uses
  port 3415, which has to be reachable from outside to be paid from the internet. Off while Tor
  is on.
- Link · Tor: a 56-character address ending in `.onion`, reached over Tor, with no ports to open.
  Needs [Tor](Tor-and-network-modes) on.

## Direct · File Transfer

The same handshake, carried by hand. Works without Epicbox and without both wallets being online
at the same time.

1. **Sender:** on Send, choose **Direct · File Transfer**, enter the amount and save or share the
   file (it ends in `.tx`). The coins are locked from now on.
2. **Recipient:** opens the file under Receive (desktop: Transaction files › **Sign a transaction
   file**; phone: Direct · File). Their wallet signs it and saves a response file (it ends in
   `.response`). They send that back.
3. **Sender:** opens the response file under Receive (desktop: Transaction files › **Finalize a
   response file**; phone: Direct · File). The wallet finishes and posts the transaction.

Other Epic Cash wallets have their own names for these steps. If the response never comes, cancel
the send in Activity to unlock the coins.

## Direct · QR Payment (phone)

Two phones next to each other pay with an animated QR code, with no connection between them.

1. **Sender:** on Send, choose **Direct · QR Payment**, enter the amount and tap **Show QR**. The
   code counts 3, 2, 1 and hides itself after 40 seconds.
2. **Receiver:** on Receive › Direct · QR, taps **Scan payment QR**, accepts, then shows the reply
   the same way.
3. **Sender:** taps **Scan their reply**. The wallet posts the payment.

Keep the code in the frame until every part is read. Nothing in the code is encrypted, so show it
only to the person you pay. Screenshots are blocked on the code screen.

## Paying from a wallet that is never online

In the **Kill switch** [network mode](Tor-and-network-modes), payments by File Transfer (and QR on
the phone) can be made and finished but not posted. The wallet shows **Finished, not posted**:
save the file (or show the QR) and post it from any online Epic Cash wallet with **Post a
finished payment** (desktop: Receive › Transaction files; phone: the Activity menu). Posting
needs no key.
