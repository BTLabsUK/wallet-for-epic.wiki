## Tor

Tor hides the wallet's IP address from the servers it talks to. It is built into the app on
desktop and Android, and **off by default**: one switch turns it on.

- Desktop: Settings › Privacy › **Tor**. The Tor row in the sidebar shows its state.
- Phone: Settings › Privacy & network › **Tor network**.

With Tor on:

- the connection to the Epicbox server goes through Tor;
- the wallet has a Tor address of its own (it ends in `.onion`) that other wallets can pay straight
  to, with nothing to forward on your router (**Link · Tor**);
- a send to a `.onion` address goes through Tor; a Link send to an `http(s)` address does not, and
  Send says so;
- on desktop, receiving by Link · HTTP is off.

Turning Tor on does not change the addresses you share. It is slower, and Tor is blocked in some
countries, where it does not connect. While Tor starts or is not connected, whatever goes over Tor
waits: nothing goes around it. **Retry**, or turn Tor off.

Some wallets show a Tor address without `.onion`; both are the same address.

The builds without Tor (`notor` in the file name) leave all of this out.

## Network modes

How much of the internet the wallet uses is one choice: Settings › **Advanced** › Network. Off
Normal, a mark on the title bar (desktop) or Home (phone) names the mode; tap it to change it.

| Mode | What connects |
|---|---|
| **Normal** (default) | everything the wallet is set up for: the node, Epicbox, Link, the status site, price and update checks. Tor is its own switch. |
| **Tor only** | every connection goes through Tor, the node and Epicbox included; nothing touches the open internet. Until Tor is ready nothing connects (**Waiting for Tor**). The Tor switch stays on. |
| **Node only** | only the node in use (the first in your node list). Epicbox, Link, the status site, price, update checks, explorer links, problem reports, pairing and linked devices are off. File Transfer (and QR Payment on the phone) work. |
| **Kill switch** | nothing connects, the node included. The wallet opens with the last known balance and history; you can make, sign and finish payments by File Transfer (and QR Payment), show your address, back up and export. |

Services a mode turns off show as **Off (Node only)** in grey: that is the mode, not an error.
Nothing is cancelled when you switch; a send waiting for its recipient over Epicbox continues
when you leave the mode.

**Why your own node for Node only:** the node in use sees every request the wallet makes. A node
on your own device or network keeps that to yourself.

**Paying from Kill switch:** see [Payment methods](Payment-methods#paying-from-a-wallet-that-is-never-online).
