---
description: "Using Campfire (v2.7.5) on mobile and desktop and Campfire PWA (v0.1.22) in the browser: Spark V2, Spark Names, Spark ownership proofs, built-in Tor, masternode management, Rosen Bridge / rsFIRO, and custom ElectrumX servers."
---

# Campfire and Campfire PWA

!!! info "Applies to"
    **Campfire `2.7.5`** (Android, iOS, Linux, macOS, Windows) and **Campfire PWA `0.1.22`** (`https://pwa.buyfiro.app`). Checked December 2026.

!!! abstract "In short"
    **Campfire** is Firo's official cross-platform light wallet powered by `libsparkmobile`. It syncs in minutes via ElectrumX while keeping private keys and Spark zero-knowledge proving strictly on your device. **Campfire** (`2.7.5`) runs natively on mobile and desktop with built-in Tor and masternode management; **Campfire PWA** (`0.1.22`) runs directly in any modern browser with WebAssembly Spark V2, Spark Names, and built-in **Rosen Bridge / `rsFIRO`** support.

## Campfire (`2.7.5`) — Native mobile & desktop

Campfire is built on the open-source Stack Wallet framework and tailored for Firo's full privacy and masternode feature set.

### Supported platforms & downloads

- **Android**: Google Play Store or signed APK from [github.com/firoorg/campfire/releases](https://github.com/firoorg/campfire/releases)
- **iOS**: Apple App Store (via [firo.org](https://firo.org/))
- **Linux**: AppImage or Flatpak from GitHub Releases
- **macOS & Windows**: Native desktop installers from GitHub Releases

For APKs and desktop binaries downloaded from GitHub, verify checksums and signatures via [Verify downloads](../security/verify-downloads.md).

### Key features in Campfire `2.7.5`

- **Spark V1 & V2 privacy**: Receive directly to `sm1...` Spark addresses, anonymize (mint) transparent balances in one tap, send private Spark-to-Spark payments with encrypted 31-byte memos, or unshield to transparent addresses.
- **Spark Names**: Register, renew, and send privately to human-readable `@name` Spark Names directly from the wallet.
- **Spark address ownership proofs**: Sign and verify Spark address ownership proofs (using Firo's `"Zcoin Signed Message:\n"` message signing format) to prove control of a Spark address without exposing your spend key or balance.
- **Transparent & Exchange addresses**: Receive exchange withdrawals to `a...` addresses and send from your transparent balance to `EXX...` Exchange addresses.
- **Built-in Tor**: Enable Tor inside Campfire's network settings to route ElectrumX traffic over Tor, hiding your IP address from ElectrumX servers without installing an external Tor client.
- **Firo masternode management**: Manage deterministic masternode operations directly from Campfire on desktop and mobile.
- **Custom ElectrumX servers**: Point Campfire at your own ElectrumX-Firo server (`TCP :50001` or `SSL :50002`) so you do not rely on public infrastructure.

### Getting started in Campfire

1. Launch Campfire, set a device PIN (and optional biometrics), and choose **Create new wallet** (or **Restore wallet**).
2. Write down the 24-word BIP39 recovery phrase on paper and complete the confirmation check.
3. Wait for initial ElectrumX and Spark coin-set sync to finish.
4. Open **Receive** to copy your **Spark address (`sm1...`)** for private transfers or switch to **Transparent (`a...`)** for exchange withdrawals.
5. If funds arrive on your transparent balance, tap **Anonymize** to mint them into your private Spark balance.

### Connecting Campfire to your own ElectrumX server

By default, Campfire connects to community-operated ElectrumX-Firo servers. For stronger privacy and self-verification, run your own `firod` + `electrumx-firo` node and configure it in Campfire:

1. Open **Settings > Manage Nodes > Firo > Add Node**.
2. Enter your server hostname (or `.onion` address if Tor is enabled), port (`50002` for SSL/TLS), and enable **Use SSL**.
3. Select the new node as your active Firo node and allow the wallet to reconnect.

See [Run an ElectrumX server (Developer)](../../dev/operate/electrumx-server.md) for setup instructions.

---

## Campfire PWA (`0.1.22`) — Browser wallet {#campfire-pwa}

**Campfire PWA** (`https://pwa.buyfiro.app`) is an installable, zero-bundler ES-module Progressive Web App that compiles `libsparkmobile` to **WebAssembly** and runs entirely inside your browser—no app store approval required, no account, and no custodial server.

### Installing Campfire PWA

- Visit **`https://pwa.buyfiro.app`** in a modern browser (Safari on iOS, Chrome/Brave/Firefox on Android or desktop).
- Use your browser's **Add to Home Screen** or **Install App** prompt to install it as a standalone app icon.
- **Signed service-worker updates**: Campfire PWA verifies cryptographic signatures on service-worker updates before applying them.

### What Campfire PWA supports

- **Private Spark V1 & V2 payments**: Receive at `sm1...`, mint transparent FIRO to private Spark in one tap, send with private 31-byte memos, and unshield to transparent addresses.
- **Spark Names**: Register and pay `@name` Spark Names directly in the browser.
- **Buy & sell FIRO**: Built-in purchase flow via `buyfiro.app` (using BTC, ETH, USDT, and other coins); purchased FIRO lands on your transparent balance and the app guides you through privatizing it into Spark.
- **Built-in `rsFIRO` & Rosen Bridge**: Includes a companion Ethereum & BNB Chain wallet to acquire `rsFIRO` (via Uniswap / PancakeSwap / NEAR Intents) and bridge **FIRO ↔ `rsFIRO`** over Rosen Bridge with fees previewed before confirmation.
- **Multi-wallet, QR scanner, & 12+ languages**: Supports multiple wallets, local payment notifications, encrypted backup files, and custom ElectrumX WebSocket servers (`wss://:50004`).

### Browser storage security

Campfire PWA encrypts all wallet seeds and state locally inside browser storage using **AES-256-GCM**, with key derivation protected by **scrypt** (password) or **WebAuthn PRF** (Face ID, Touch ID, or hardware passkey unlock where supported by your browser and OS).

!!! danger "Back up BOTH recovery phrases in Campfire PWA"
    Browser site data can be cleared by OS storage cleanup or browser resets. Always keep offline paper backups of your **Firo recovery phrase**—and if you use the companion Ethereum/BNB wallet for `rsFIRO`, also write down its **separate Ethereum/BNB recovery phrase**.

---

## Important operational warning: Do not share an active Spark seed

!!! warning "One Spark seed, one active wallet"
    Never run the same BIP39 recovery phrase simultaneously in **Campfire**, **Campfire PWA**, and **Firo Core**. Concurrent use causes Spark coin-set and diversifier state to drift out of sync. If you accidentally used the same seed in two wallets and see stuck or incorrect balances, close the other wallet and clear Campfire's local cache to trigger a clean rescan. See [Troubleshooting](troubleshooting.md#wrong-or-stuck-balance-after-using-one-seed-in-two-wallets).

## Next steps

- [Send and receive](send-and-receive.md): address formats, memos, and Exchange address rules.
- [Use Spark](../privacy/use-spark.md): practical Spark privacy habits.
- [Trading and bridges](../trading/index.md): deep dive into Rosen Bridge and `rsFIRO`.
- [Troubleshooting](troubleshooting.md): fixing ElectrumX sync or cache issues in Campfire.

*[AES-256-GCM]: Advanced Encryption Standard 256-bit in Galois/Counter Mode
*[APK]: Android Package
*[BIP39]: Bitcoin Improvement Proposal 39
*[BTC]: Bitcoin
*[ES]: ECMAScript
*[ETH]: Ether
*[IP]: Internet Protocol
*[OS]: operating system
*[PIN]: personal identification number
*[PRF]: Pseudo-Random Function
*[PWA]: progressive web app
*[QR]: Quick Response
*[SSL]: Secure Sockets Layer
*[TCP]: Transmission Control Protocol
*[TLS]: Transport Layer Security
*[USDT]: Tether USD
*[WebAuthn]: Web Authentication API
*[WSS]: WebSocket Secure
