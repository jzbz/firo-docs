---
description: "Command-line guide to firod and firo-cli (Firo Core 0.14.18.2): daemon startup, .cookie authentication, encrypting and unlocking the wallet, transparent RPCs, and Spark RPCs."
---

# Command-line wallet (`firod` and `firo-cli`)

!!! info "Applies to"
    **Firo Core `0.14.18.2`** (`firod` and `firo-cli`; note that Firo Core ships `firod`, `firo-qt`, `firo-cli`, and `firo-tx`—there is no separate `firo-wallet` binary). Checked December 2026.

!!! abstract "In short"
    This page is for **command-line and server users**. Run `firod -daemon` to operate a headless full node and wallet, let `firo-cli` authenticate automatically via the generated `.cookie` file, encrypt and unlock your wallet before spending, and manage both transparent and Spark funds via JSON-RPC.

## Starting `firod` and authentication

Start the background daemon on mainnet (default P2P port `8168`, default RPC port `8888`):

```bash
firod -daemon
```

Check sync progress and node health:

```bash
firo-cli getblockchaininfo
```

Wait until `"blocks"` matches `"headers"` and `"initialblockdownload"` is `false` before checking final balances or sending transactions.

### Automatic `.cookie` authentication

When you do not set `rpcuser`/`rpcpassword` or `rpcauth` in `firo.conf`, `firod` automatically creates a random per-session credentials file at `~/.firo/.cookie` (format `__cookie__:<64-hex>`) with owner-only permissions. `firo-cli` running as the same local user reads `.cookie` automatically—no static password needed.

!!! warning "Localhost plain HTTP only"
    `firod`'s JSON-RPC server speaks **plain HTTP only** (passing `-rpcssl` causes `firod` to fail at startup) and serves a single `"/"` endpoint. Keep `rpcbind=127.0.0.1` and never expose port `8888` directly to the internet; use an SSH tunnel if you must administer a remote node.

### Stopping `firod` cleanly

Always shut down `firod` cleanly rather than sending `SIGKILL`, so chainstate and wallet databases flush properly:

```bash
firo-cli stop
```

## Encrypting and unlocking the wallet

Before receiving real FIRO, encrypt the wallet:

```bash
firo-cli encryptwallet "your-strong-passphrase"
```

`firod` automatically shuts down after encrypting `wallet.dat`. Start it again with `firod -daemon`.

Whenever you need to send, mint, export keys, or consolidate outputs, unlock the wallet temporarily (for example, for `120` seconds):

```bash
firo-cli walletpassphrase "your-strong-passphrase" 120
```

Lock the wallet immediately when finished rather than waiting for the timeout:

```bash
firo-cli walletlock
```

!!! tip "Keep passphrases out of shell history"
    Use `firo-cli -stdin walletpassphrase` (or prefix commands with a leading space if `HISTCONTROL=ignorespace` is set in bash) so your wallet passphrase is not saved to `~/.bash_history`. For example:

    ```bash
    firo-cli -stdin walletpassphrase 120
    ```

    Type the passphrase on stdin, press Enter, then press `Ctrl+D`.

## Transparent wallet commands

### Generate a transparent receiving address (`a...`)

```bash
firo-cli getnewaddress
```

### Check transparent balance

```bash
firo-cli getbalance
```

To inspect unconfirmed and immature balances as well:

```bash
firo-cli getwalletinfo
```

### Send transparent FIRO

Unlock the wallet first, then send to a transparent `a...`, P2SH `3...`/`4...`, or Exchange `EXX...` address:

```bash
firo-cli sendtoaddress "aExampleTransparentAddress..." 1.5
```

### Consolidate many small transparent UTXOs

If one transparent address has accumulated many small UTXOs (such as mining or masternode payouts), preview a consolidation batch first (`dryrun` defaults to `true`):

```bash
firo-cli consolidateaddress "aYourTransparentAddress..."
```

Review the estimated input count, batch size, and fee. Known `1,000 FIRO` masternode collateral outputs are excluded automatically even if unlocked. To submit one consolidation batch (wallet must be unlocked):

```bash
firo-cli consolidateaddress "aYourTransparentAddress..." false
```

## Spark privacy commands

### Generate a Spark receiving address (`sm1...`)

```bash
firo-cli getnewsparkaddress
```

Returns a 144-character Bech32m Spark address starting with `sm1...` on mainnet (`st1...` on testnet).

### Check Spark balance

```bash
firo-cli getsparkbalance
```

Returns an object with three fields: `availableBalance` (confirmed and spendable), `unconfirmedBalance` (pending), and `fullBalance` (total).

### Mint transparent coins into Spark

**Option A — Mint all spendable transparent funds into your own Spark balance:**

```bash
firo-cli automintspark
```

**Option B — Mint specific amounts to one or more Spark addresses (with optional 31-byte memos):**

```bash
firo-cli mintspark '{"sm1...":{"amount":2.5,"memo":"savings"}}'
```

You can also pass optional second and third arguments (`subtractFeeFromAmount` boolean and an array of source transparent addresses `["aSourceAddr..."]`).

### Spend Spark coins (Spark → Spark or Spark → Transparent)

Send privately to a Spark address (with optional encrypted memo, up to `31` bytes) or unshield to a regular transparent `a...` address:

```bash
# Private Spark-to-Spark transfer with memo
firo-cli spendspark '{"sm1RecipientAddress...":{"amount":1.25,"memo":"invoice 42","subtractfee":false}}'

# Unshield Spark to your own transparent address (for example, before depositing to an EXX... exchange address)
firo-cli spendspark '{"aYourTransparentAddress...":{"amount":5.0,"subtractfee":false}}'
```

Remember: `spendspark` **cannot** send directly to an `EXX...` Exchange address. Unshield to your own `a...` address first, wait for `1` confirmation, and then use `sendtoaddress` to pay the `EXX...` address.

### Export your Spark Full View Key

To export the read-only Spark Full View Key for auditing or balance monitoring (wallet must be unlocked):

```bash
firo-cli dumpsparkviewkey
```

Treat the returned view key as confidential—anyone with it can inspect your Spark transaction history, though they cannot spend your coins.

## Backing up from the command line

Create a safe hot backup of `wallet.dat` while `firod` is running:

```bash
firo-cli backupwallet "/path/to/secure/wallet-backup.dat"
```

Always keep your offline 24-word BIP39 recovery phrase as your primary backup. See [Back up and restore your wallet](back-up-and-restore.md).

## Next steps

- [Send and receive](send-and-receive.md): rules for address types, Exchange addresses, memos, and confirmations.
- [First RPC call (Developer)](../../dev/api/first-rpc-call.md): querying `firod` over HTTP JSON-RPC from scripts and applications.
- [firod JSON-RPC reference (Developer)](../../dev/api/firod-json-rpc.md): complete RPC catalog including Spark Names and Evo/ProTx commands.
- [firod configuration reference (Developer)](../../dev/reference/firod-config.md): every `firo.conf` flag including `-torsetup`, `-txindex`, `-prune`, and ZMQ.

*[BIP39]: Bitcoin Improvement Proposal 39
*[HTTP]: Hypertext Transfer Protocol
*[JSON-RPC]: JavaScript Object Notation Remote Procedure Call
*[P2P]: peer-to-peer
*[P2SH]: Pay-to-Script-Hash
*[RPC]: remote procedure call
*[SSH]: Secure Shell
*[UTXO]: unspent transaction output
*[UTXOs]: unspent transaction outputs
*[ZMQ]: ZeroMQ
