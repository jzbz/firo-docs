---
description: Compare every official Firo wallet—Firo Core, Campfire, Campfire PWA, Electrum-FIRO, FiroDEX, and firod/firo-cli—by privacy support, hardware wallets, sync model, and platform.
---

# Choose a wallet

!!! info "Applies to"
    **Firo Core `0.14.18.2`**, **Campfire `2.7.5`**, **Campfire PWA `0.1.22`**, **Electrum-FIRO `4.1.5.8`**, and **FiroDEX `0.9.7+0`** (Checked December 2026).

!!! abstract "In short"
    Pick **Campfire** for fast mobile and desktop Spark privacy without downloading the full blockchain, **Campfire PWA** for browser-based Spark and Rosen Bridge (`rsFIRO`) access, **Firo Core** for maximum sovereignty as a full validating node, or **Electrum-FIRO** if you specifically need **Trezor or Ledger hardware wallet support** (transparent FIRO only—no Spark).

## Wallet comparison

| Wallet | Version | Platforms | Sync model | Spark V2 & Spark Names | Hardware wallets | Exchange addrs (`EXX...`) | Masternode management |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[Firo Core (`firo-qt`)](firo-core.md)** | `0.14.18.2` | Linux (tarball/Flathub), macOS, Windows | Full node | Yes | No | Yes | Yes |
| **[Campfire](campfire.md)** | `2.7.5` | Android, iOS, Linux, macOS, Windows | Light client (ElectrumX) | Yes | No | Yes | Yes |
| **[Campfire PWA](campfire.md#campfire-pwa)** | `0.1.22` | Any modern browser (`pwa.buyfiro.app`) | Light client (ElectrumX `wss://`) | Yes | No | Yes | No |
| **[Electrum-FIRO](electrum-firo.md)** | `4.1.5.8` | Linux, macOS, Windows | Light client (ElectrumX) | **No (transparent-only)** | **Yes (Trezor, Ledger)** | Yes | No (use Firo Masternode Tool) |
| **[FiroDEX](../trading/index.md)** | `0.9.7+0` | Linux, macOS, Windows | Light client (KDF) | **No (transparent-only)** | Trezor | Transparent only | No |
| **[Command line (`firod` / `firo-cli`)](command-line.md)** | `0.14.18.2` | Linux, macOS, Windows | Full node | Yes | No | Yes | Yes |

!!! warning "Transparent-only wallets cannot hold or send Spark"
    **Electrum-FIRO** (`4.1.5.8`) and **FiroDEX** (`0.9.7+0`) do **not** support Spark balances, Spark addresses (`sm1...`), or Spark Names. Electrum-FIRO safely parses Spark spend transactions so transparent history stays accurate when someone pays your transparent address from Spark, but it cannot receive to a Spark address or mint private coins. Use **Campfire**, **Campfire PWA**, or **Firo Core** for Spark privacy.

## Match a wallet to your goal

<div class="grid cards" markdown>

-   **[Firo Core (`firo-qt`)](firo-core.md)**

    ---

    Best for desktop users who want full-node validation, Spark privacy, embedded Tor, and direct masternode control.

-   **[Campfire & Campfire PWA](campfire.md)**

    ---

    Best for everyday private Spark payments on mobile, desktop, or browser—with built-in Tor, Spark Names, and Rosen Bridge (`rsFIRO`) in the PWA.

-   **[Electrum-FIRO](electrum-firo.md)**

    ---

    Best for **transparent-only** cold storage with **Trezor or Ledger** hardware wallets.

-   **[Command line (`firod` / `firo-cli`)](command-line.md)**

    ---

    Best for headless servers, automation, scripting, merchants, and node operators.

-   **[How wallets work](how-wallets-work.md)**

    ---

    Understand transparent vs. Spark balances, HD paths, view keys, and why you must never run one Spark seed in two wallets simultaneously.

-   **[Back up and restore](back-up-and-restore.md)**

    ---

    Protect BIP39 recovery phrases and `wallet.dat` files, and test recovery safely.

-   **[Send and receive](send-and-receive.md)**

    ---

    Address formats (`a...`, `sm1...`, `@name`, `EXX...`), memos, InstantSend, and UTXO consolidation.

-   **[Troubleshooting](troubleshooting.md)**

    ---

    Fix sync stalls, cache mismatches, Exchange address rejections, and missing post-restore balances.

</div>

## Using more than one wallet

It is common to combine wallets for different roles—for example:

- **Firo Core** on a desktop for full-node verification and long-term Spark storage, paired with **Campfire** on a phone as a daily spending wallet.
- **Electrum-FIRO + Ledger/Trezor** for transparent cold storage or masternode collateral, paired with **Campfire** for private spending.

Whenever you use multiple wallets, **generate a separate seed phrase for each wallet** and transfer FIRO between them on-chain. Never import the same Spark seed into two active wallets at the same time—doing so causes Spark coin-state desynchronization.

## Next steps

- [How wallets work](how-wallets-work.md): learn how seeds, Spark keys, view keys, and light vs. full nodes work under the hood.
- [Your first Firo wallet](../start/first-wallet.md): guided setup for beginners.
- [Verify downloads](../security/verify-downloads.md): check GPG signatures and checksums before installing any wallet.
- [Cold storage](../security/cold-storage.md): protect larger balances with offline or hardware-backed setups.

*[BIP39]: Bitcoin Improvement Proposal 39
*[GPG]: GNU Privacy Guard
*[HD]: hierarchical deterministic
*[KDF]: Komodo DeFi Framework
*[PWA]: progressive web app
*[UTXO]: unspent transaction output
