---
description: "Complete guide to installing and using Firo Core (firo-qt 0.14.18.2): installers and Flathub, initial sync, all six tabs, Make Private and Automint, Consolidate outputs, Export View Key, Tor Quickstart, Rosen Bridge OP_RETURN, and Light/Dark theme."
---

# Firo Core (`firo-qt`)

!!! info "Applies to"
    **Firo Core `0.14.18.2`** (`firo-qt`, Qt 6.7.3) on Linux, macOS, and Windows (Checked December 2026).

!!! abstract "In short"
    **Firo Core** (`firo-qt`) is the official desktop full-node wallet. It downloads and validates the entire Firo blockchain locally without trusting third-party servers, and includes full support for Spark V2 privacy, Spark Names, masternode browsing, Tor Quickstart (`-torsetup`), UTXO consolidation, Spark view key export, and Rosen Bridge `OP_RETURN` sends.

## Installing Firo Core

Download Firo Core `0.14.18.2` only from official distribution channels:

- **GitHub Releases**: [github.com/firoorg/firo/releases](https://github.com/firoorg/firo/releases) (Linux `.tar.gz`, macOS `.dmg`, Windows installer `.exe` / `.zip`).
- **Linux Flathub**: Install the verified Flatpak package **`org.firo.firo-qt`**:

  ```bash
  flatpak install flathub org.firo.firo-qt
  ```

Before launching a downloaded binary or installer from GitHub, verify its SHA-256 hash and GPG signature using [Verify downloads](../security/verify-downloads.md).

### Data directory locations

Firo Core stores blockchain blocks, indexes, configuration (`firo.conf`), and `wallet.dat` in:

- **Linux**: `~/.firo` (falls back to `~/.zcoin` if an older Zcoin directory already exists; Flatpak uses `~/.var/app/org.firo.firo-qt/data/firo`)
- **macOS**: `~/Library/Application Support/firo`
- **Windows**: `%APPDATA%\firo`

## Initial launch and sync

1. On first launch, choose your data directory (ensure enough free SSD space for the full blockchain plus indexes—Firo Core enables `txindex=1` by default).
2. Create a new wallet (write down the 24-word BIP39 recovery phrase on paper) or restore an existing recovery phrase.
3. Immediately encrypt your wallet via **Settings > Encrypt Wallet...** with a strong passphrase.
4. Wait for initial block download (IBD) to reach 100%. Depending on internet bandwidth and CPU speed, full verification from genesis takes several hours.

!!! tip "Syncing with limited disk space"
    Firo Core enables `-txindex=1` by default. If you want a pruned full node to save disk space, you must explicitly add **both** `txindex=0` and `prune=2000` (or another size in MB, minimum `550`) to `firo.conf` **before** syncing. Pruned nodes cannot serve historical blocks or run as masternodes, and switching between pruned and unpruned later requires a full `-reindex`.

## Navigating the six tabs

Firo Core `0.14.18.2` organizes every feature into six sidebar tabs:

### 1. Overview

Displays your **Private (Spark)** and **Transparent** balances (available and pending/unconfirmed), recent transactions, and quick links to Send and Receive.

- **Automint notification & Make Private**: Whenever you have confirmed transparent funds, Firo Core displays a prompt to **Make Private** (minting transparent outputs into your Spark balance). You can trigger this on demand to move transparent coins into Spark in a single transaction.

### 2. Send

Send FIRO from either your **Private (Spark)** balance or your **Transparent** balance:

- **Recipients**: Paste a Spark address (`sm1...`), a Spark Name (`@name`), a transparent address (`a...`, `3...`, `4...`), or an Exchange address (`EXX...`).
- **Memos**: When sending to a Spark address or Spark Name, you can attach a private encrypted memo (up to `31` bytes, fixed-padded on-chain so memo length does not leak).
- **Exchange address guard**: Firo Core prevents sending directly from Spark to an `EXX...` Exchange address because consensus forbids it. Send to your own transparent address first, wait for confirmation, and then send from your transparent balance to `EXX...`.
- **Rosen Bridge `OP_RETURN` support**: Firo Core supports attaching validated Rosen Bridge metadata as an `OP_RETURN` output when bridging FIRO to `rsFIRO` on Ethereum or BNB Chain. Rosen Bridge sends require your **Transparent** balance (not Spark) and cannot be combined with "subtract fee from amount".

### 3. Receive

Generate fresh receiving addresses with QR codes and `firo:` payment URIs:

- **Spark addresses (`sm1...`)**: Recommended for all private payments between Firo wallets.
- **Transparent addresses (`a...`)**: Use for centralized exchange withdrawals, mining payouts, or Rosen Bridge returns.

### 4. Transactions

Filter, search, and inspect every incoming, outgoing, minted, and masternode payout transaction. Double-click any row to inspect the full transaction details, confirmation count, InstantSend / ChainLock status, and transaction ID (`txid`).

### 5. Spark Names

Register, renew, inspect, and transfer human-readable on-chain **Spark Names** (`1`–`20` characters, case-insensitive) bound to your wallet's Spark addresses. See [Spark Names](../privacy/spark-names.md) for pricing tiers and transfer rules.

### 6. Masternodes

Browse the global deterministic masternode list (DIP0003), filter active vs. PoSe-banned nodes, inspect payout queues, and monitor your own masternodes if you manage them from Firo Core. See [Run a masternode](../masternodes/run-a-masternode.md).

## Key wallet tools and settings

### Consolidate outputs (`File > Consolidate outputs...`)

If you receive many small transparent payouts—such as frequent mining payouts or masternode rewards—trying to spend or mint them all at once can exceed the `250 KB` standard transaction size limit.

1. Wait until the node is fully synced and unlock your wallet if encrypted.
2. Open **File > Consolidate outputs...**
3. Select the transparent address with many small UTXOs and preview the consolidation batch.
4. Confirm to combine confirmed, unlocked outputs back to the same transparent address (standard network fee applies; known `1,000 FIRO` masternode collateral outputs are automatically excluded for safety).

### Export Spark View Key (`File > Export View Key...`)

Export your wallet's **Spark Full View Key** for read-only auditing or balance monitoring without exposing spend keys. Go to **File > Export View Key...** and unlock the wallet when prompted. Store or share the exported view key carefully—anyone holding it can see your Spark transaction history.

### Tor Quickstart (`-torsetup`)

Firo Core `0.14.18.2` embeds Tor (`0.4.9.11`) directly in-process so you do not need to install or configure a separate Tor daemon:

- Toggle **Tor Quickstart** in **Settings > Options > Network** (requires restarting Firo Core), or enable it persistently by adding `torsetup=1` to `firo.conf` (or launching with `firo-qt -torsetup=1`).
- Note that setting `-torsetup` explicitly in `firo.conf` or on the command line overrides the GUI toggle for that session.
- A Tor status badge appears in the status bar when active. Initial sync over Tor is slower than clearnet, so many users sync first or accept the slower download speed for full IP privacy.

### Light and Dark theme

Switch between **Light** and **Dark** appearance in **Settings > Options > Display**. Theme updates apply live across all dialogs, sidebar icons, and transaction tables without restarting.

### Debug window & console (`Window > Debug window`)

Access peer connection info, network traffic graphs, and an interactive RPC console directly inside `firo-qt` without launching `firo-cli` separately.

## Next steps

- [Command-line wallet (`firod` and `firo-cli`)](command-line.md): run Firo Core headless or automate wallet RPCs.
- [Send and receive](send-and-receive.md): detailed guide to address formats, memos, and confirmations.
- [Back up and restore your wallet](back-up-and-restore.md): protect `wallet.dat` and your 24-word seed.
- [Troubleshooting](troubleshooting.md): fix reindex restarts, prune errors, and UTXO size limits.

*[BIP39]: Bitcoin Improvement Proposal 39
*[CPU]: central processing unit
*[DIP0003]: Dash Improvement Proposal 3
*[GPG]: GNU Privacy Guard
*[GUI]: graphical user interface
*[IBD]: initial block download
*[IP]: Internet Protocol
*[PoSe]: Proof of Service
*[QR]: Quick Response
*[RPC]: remote procedure call
*[SHA-256]: Secure Hash Algorithm 256-bit
*[SSD]: solid-state drive
*[URI]: Uniform Resource Identifier
*[UTXO]: unspent transaction output
*[UTXOs]: unspent transaction outputs
