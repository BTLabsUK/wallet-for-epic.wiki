The wallet connects to two kinds of server: a **node**, for the blockchain, and an **Epicbox
server**, for messages between wallets. Both are lists; the first server of each list is the one
in use.

## Nodes

The node reads the blockchain for the wallet (balance, confirmations) and posts its transactions
to the network. Sending needs a synced node.

The built-in list, in order:

| Node |
|---|
| `https://node.epiccash.com:3413` (default) |
| `https://node.btlabs.uk` |
| `https://node.epicnet.us:3413` |
| `https://epic.stackwallet.com:3413` |

- **Change it:** Settings › **Node** (desktop) or Settings › Privacy & network › **Node** (phone;
  also by tapping the node icon on the Wallet tab). The list shows each node's state. Pick one to
  switch at once, or type an address to filter the list or add your own.
- **Your own node:** any Epic Cash node works, on this device or your network. A node of your own
  keeps your requests to yourself and answers fast.
- **Local node (desktop):** the desktop can run its own node. Turn on Settings › Advanced ›
  **Built-in node**, then choose **Local node** under Settings › Node. It first downloads the whole
  blockchain, which takes a while and needs disk space; meanwhile the wallet uses a public node.
  On macOS the built-in node runs on Apple silicon.
- **Node failover** (on by default): when your node has not answered for 30 seconds, the wallet
  moves to the next working node in your list for this session only. Your choice stays saved,
  and the wallet is back on it at the next start or as soon as you pick a node yourself.

A public node sees the wallet's IP address and which outputs it asks about. Tor hides the IP
address.

## Epicbox servers

The built-in list, in order:

| Epicbox server |
|---|
| `epicbox.epiccash.com` (default) |
| `epicbox.stackwallet.com` |
| `epicbox.epicnet.us` |
| `epicbox.btlabs.uk` |

- **Change it:** Settings › Transactions › **Epicbox** (desktop) or Settings › Privacy & network ›
  **Epicbox** (phone; also the Epicbox icon on the Wallet tab).
- **The first Epicbox server is part of your address** (`es…@epicbox.epiccash.com`). Choosing
  another changes the part after `@`: give your new address to the people who pay you. Payments
  sent to an old address do not arrive.
- Other Epic Cash wallets use Epicbox too, and two wallets can use different servers.
- [Linked devices](Linked-devices) use the first two servers of the list.

## The settings file

The node and Epicbox lists, and three on/off switches (the server status site, the update check
and prices), are kept in one small file, `settings.toml`. Everything else comes with the app.

- Desktop: `~/.epic_cash_desktop/settings.toml` (Linux and macOS) or
  `%USERPROFILE%\.epic_cash_desktop\settings.toml` (Windows); **Open folder** next to
  Settings › This wallet › App files. You can edit it while the app runs; a saved change applies
  within a moment.
- Phone: the file is changed in the app only.
- A file with an error never costs the last good settings: they stay in use, the desktop names the
  bad line, and before the app writes a new file it keeps the old one as
  `settings.toml.bad-<time>`. A deleted file is written again from the defaults.

```toml
[node]
servers = [
  "https://node.epiccash.com:3413",
  "https://node.btlabs.uk",
  "https://node.epicnet.us:3413",
  "https://epic.stackwallet.com:3413",
]

[epicbox]
servers = [
  "epicbox.epiccash.com",
  "epicbox.stackwallet.com",
  "epicbox.epicnet.us",
  "epicbox.btlabs.uk",
]

[online]
status_site = true   # health of the servers above
update_check = true
price = true         # fiat value of the balance
```
