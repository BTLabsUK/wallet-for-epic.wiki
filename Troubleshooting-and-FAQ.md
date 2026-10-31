## Troubleshooting

**"Node not synced": cannot send.**
Sending opens when the node has caught up. Wait a little, or choose another node
([Nodes and Epicbox servers](Nodes-and-Epicbox-servers)).

**"Epicbox not answering".**
The wallet cannot reach its Epicbox server. Wait a moment; if it stays like this, check your
connection or pick another server. Meanwhile Direct · File Transfer works. Some networks and
internet filters block Epicbox servers; Tor or another network can help.

**A send says "Waiting for recipient".**
Their wallet has not answered yet. Ask them to open it. If they never will, cancel the send in
Activity to unlock the coins ([Sending](Sending#no-answer-or-a-send-to-cancel)).

**A payment has not arrived.**
Check that the node is synced and Epicbox is connected. If you changed Epicbox server, the sender
needs your new address. The sender's wallet also has to finish the transaction; then a few
minutes for the confirmations.

**Tor says "Not connected".**
Tor could not reach its network. Press **Retry**, or turn Tor off; nothing goes out meanwhile.
Tor is blocked in some countries.

**"Port 3415 is used by another program"** (desktop).
Another program, often another Epic wallet, uses the port for Link · HTTP payments. Close it, then
press **Try again** on Receive. Epicbox, Link · Tor and File Transfer keep working.

**"Another Epic program is using this folder"** (desktop).
Another Epic wallet or node has the same files open. Close it and try again.

**An action is greyed out and names a mode, or says "Waiting for Tor".**
Tor only, Node only or Kill switch is on (Settings › Advanced › Network). Set the mode back to
Normal, or wait for Tor to connect ([Tor and network modes](Tor-and-network-modes)).

**The balance looks wrong.**
Run **Recheck balance**. It reads the whole blockchain again for this wallet's coins.

**"Sent from another wallet" or "Received by another wallet".**
A payment made by another wallet that uses the same recovery phrase. If you use no other wallet
with this phrase, switch to another node and run Recheck balance: a node that leaves coins out of
its answers can make them look spent. If they still show spent, someone else may have your
recovery phrase: move the EPIC to a new wallet with a new phrase.

**Forgotten password or PIN.**
Restore the wallet from its recovery phrase and choose a new one
([Backup and restore](Backup-and-restore#forgotten-password-or-pin)).

## FAQ

**Is my recovery phrase sent anywhere?**
No. Keys and coins stay on your device. The app never sends the phrase anywhere, and problem
reports remove secrets from the logs before anything is sent.

**Can I use my phrase from Stack Wallet, Epic Pay or the old GUI wallet?**
Yes: **Restore from phrase**. On desktop, **Import wallets** also brings in the history of the
Epic Cash GUI wallet and the `epic` command-line wallet.

**Can the same wallet run on my phone and my computer?**
Yes, restore the same phrase on both. [Link them](Linked-devices) so each knows what the other
is paying.

**What does the blockchain show about me?**
No addresses and no amounts: Epic Cash uses Mimblewimble. A message on a send goes only to the
other wallet. The node and the Epicbox server do see your IP address; Tor or a VPN hides it.

**How many confirmations before I can spend?**
6 by default, about 6 minutes. Settings › Advanced › Confirmations sets any count from 1 to 30.

**Which languages are there?**
English, German, Polish, Russian, Chinese and Thai, with Help in each.

**What are Pairing and Invoices?**
Experimental features, off by default: Settings › Advanced › Experimental. Pairing adds paired
contacts whose keys are checked; Invoices adds payment requests between paired contacts.

**Where do I report a bug?**
In the app: **Report a problem**. Security issues: **support@btlabs.uk**, never a public issue.
