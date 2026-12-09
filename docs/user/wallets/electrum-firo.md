---
description: "Using Electrum-FIRO 4.1.5.8: transparent-only scope (no Spark wallet or Spark Names), Trezor and Ledger hardware wallet support, Exchange addresses, Electrum/BIP39/SLIP39 seeds, custom ElectrumX servers, Tor proxy, and data directory locations."
---

# Electrum-FIRO

!!! info "Applies to"
    **Electrum-FIRO `4.1.5.8`** (Python / PyQt5 desktop thin client) on Linux, macOS, and Windows (Checked December 2026).

!!! abstract "In short"
    **Electrum-FIRO** is a lightweight desktop wallet for **transparent FIRO only**. Its primary role is **Trezor and Ledger hardware wallet support**, watch-only transparent wallets, multi-signature transparent setups, and cold signing. It does **not** support Spark balances, Spark addresses (`sm1...`), or Spark Names—use [Campfire](campfire.md) or [Firo Core](firo-core.md) whenever you need Spark privacy.

!!! warning "Transparent-only scope — no Spark support"
    Electrum-FIRO `4.1.5.8` **cannot** create Spark addresses, hold Spark balances, mint coins into Spark, or resolve Spark Names.
    
    It *does* parse incoming Spark V1 and V2 spend transactions (special transaction types `9` and `11`) when someone unshields Spark coins to your transparent `a...` address, so your transparent history and balance sync cleanly without errors. However, any coins held in Electrum-FIRO are fully transparent on the public blockchain.

## When to use Electrum-FIRO

Electrum-FIRO is the right choice when you want:

- **Hardware wallet cold storage** with a **Trezor** or **Ledger** device (the primary use case).
- **Transparent multi-signature wallets** (e.g., 2-of-3 across hardware devices or air-gapped computers).
- **Masternode collateral custody** paired with a hardware wallet (managing the `1,000 FIRO` transparent collateral UTXO, alongside Firo Masternode Tool `1.0.7` if using hardware registration).
- **Exchange-ready transparent balances** that send directly to `EXX...` Exchange addresses or Rosen Bridge without needing to unshield first.

For everyday private spending or holding private FIRO, use [Campfire](campfire.md) or [Firo Core](firo-core.md) instead.

## Installing Electrum-FIRO

Download Electrum-FIRO `4.1.5.8` from [github.com/firoorg/electrum-firo/releases](https://github.com/firoorg/electrum-firo/releases) (Linux AppImage / tarball, macOS `.dmg`, Windows installer / portable `.exe`) and verify the release signature against the official Firo GPG signing key. See [Verify downloads](../security/verify-downloads.md).

### Data directory locations

Electrum-FIRO stores its wallet files, headers, and configuration in:

- **Linux & macOS**: `~/.electrum-firo`
- **Windows**: `%APPDATA%\Electrum-FIRO`

## Connecting a Trezor or Ledger hardware wallet

1. **Prepare the hardware device**:
   - **Ledger**: Open Ledger Live, ensure firmware is current, and install the **Firo** app (or the compatible Bitcoin-derived app required by your Ledger firmware version). Open the Firo app on the device and unlock it before launching Electrum-FIRO.
   - **Trezor**: Ensure firmware is current, connect via USB, and unlock the device.
2. Launch Electrum-FIRO and create a new wallet (**File > New/Restore**).
3. Choose **Standard wallet** → **Use a hardware device**.
4. Select your detected Trezor or Ledger device.
5. Confirm the derivation type (**legacy `p2pkh`**, path **`m/44'/136'/0'`** on mainnet).
6. Optionally encrypt the local watch-only wallet file with a password (your private keys never leave the hardware device).

Whenever you send FIRO, Electrum-FIRO constructs the transaction and displays the destination address, amount, and fee on your hardware wallet's physical screen for confirmation before signing.

## Seed formats supported

When creating or restoring software wallets (without a hardware device), Electrum-FIRO supports three seed formats:

- **Electrum native seeds**: Default when creating a new software wallet in Electrum-FIRO (fast checksum-versioned seeds; not directly interchangeable with BIP39 wallets like Firo Core or Campfire).
- **BIP39 seeds**: Click **Options > BIP39 seed** during restore and select legacy derivation path `m/44'/136'/0'` to restore transparent addresses from a Firo Core, Campfire, or hardware-wallet BIP39 seed. *(Only transparent balances appear; Spark balances on that seed will remain invisible in Electrum-FIRO.)*
- **SLIP39 (Shamir Backup)**: Restore multi-share Shamir backups produced by compatible hardware wallets such as Trezor Model T / Safe 3.

## Sending to Exchange addresses (`EXX...`)

Electrum-FIRO `4.1.5.8` natively validates and sends to Firo **Exchange addresses (`EXX...`)** as well as standard `a...` (P2PKH) and `3...`/`4...` (P2SH) transparent addresses. Because Electrum-FIRO spends regular transparent UTXOs, deposits from Electrum-FIRO to `EXX...` Exchange addresses satisfy Firo's single-hop transparent provenance rule directly (provided the UTXO is not an unspent mining coinbase output).

## Custom ElectrumX servers and Tor proxy

By default, Electrum-FIRO connects automatically to community ElectrumX-Firo servers over SSL (`port 50002`). To avoid exposing your IP address or address queries to public servers:

### Pointing to your own ElectrumX server

1. Click the network status icon (green/red circle) in the bottom-right corner to open **Network** settings.
2. Uncheck **Select server automatically**.
3. Enter your ElectrumX-Firo server's hostname and port (typically `50002` for SSL/TLS) and close the dialog.

### Routing over Tor

1. Ensure a local Tor daemon (or Tor Browser) is running (`127.0.0.1:9050` for system Tor, or `127.0.0.1:9150` for Tor Browser).
2. Open **Network > Proxy**.
3. Check **Use Tor proxy at port 9050** (or manually select `SOCKS5`, host `127.0.0.1`, port `9050` / `9150`).
4. Verify the network indicator turns blue (connected through proxy) before transacting.

## Privacy trade-off when pairing with Spark wallets

If you store long-term transparent funds on a Ledger or Trezor in Electrum-FIRO and move spending funds to Campfire or Firo Core:

- Withdraw from your hardware wallet to a fresh transparent `a...` address in Campfire or Firo Core, then **mint into Spark** immediately.
- Remember that any funds sent back from Spark to your Electrum-FIRO transparent address unshield the exact exit amount on-chain. See [Privacy practices](../privacy/privacy-practices.md).

## Next steps

- [Cold storage](../security/cold-storage.md): hardware wallets, air-gapped signing, and physical backup practices.
- [Choose a wallet](index.md): compare Electrum-FIRO with Spark-enabled wallets.
- [Exchange addresses](../privacy/exchange-addresses.md): how `EXX...` deposits work across wallets.
- [Run an ElectrumX server (Developer)](../../dev/operate/electrumx-server.md): host your own private ElectrumX backend for Electrum-FIRO.

*[BIP39]: Bitcoin Improvement Proposal 39
*[GPG]: GNU Privacy Guard
*[IP]: Internet Protocol
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[SLIP39]: SatoshiLabs Improvement Proposal 39
*[SOCKS5]: Socket Secure version 5
*[SSL]: Secure Sockets Layer
*[TLS]: Transport Layer Security
*[USB]: Universal Serial Bus
*[UTXO]: unspent transaction output
*[UTXOs]: unspent transaction outputs
