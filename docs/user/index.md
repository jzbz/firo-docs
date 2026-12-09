---
description: What Firo is, a reading path for newcomers, links to every common task, three safety rules, and the software versions these docs describe.
---

# User docs

These guides cover holding, sending, securing, mining, and staking FIRO for newcomers, everyday wallet users, traders, miners, and masternode operators. No programming background is required; pages that use the command line state so at the top.

## Firo in two sentences

Firo is a privacy-focused proof-of-work cryptocurrency that uses the Spark zero-knowledge protocol so anyone can send and receive FIRO without revealing amounts, senders, or recipients on the public ledger. Alongside GPU mining with FiroPoW, a deterministic masternode network locks transactions in seconds via InstantSend and finalizes blocks after a single confirmation via ChainLocks.

## New here? Read in this order

1. [What is Firo?](start/what-is-firo.md): how Spark privacy, masternodes, and GPU mining fit together in plain language.
2. [Life of a transaction and a block](start/life-of-a-block.md): how a payment moves from broadcast to InstantSend lock, mining, and ChainLock finality.
3. [Supply and issuance](start/supply-and-issuance.md): block rewards, the 70/5/15/10 split, and permanent 1 FIRO tail emission.
4. [Your first Firo wallet](start/first-wallet.md): install a verified wallet, record your recovery phrase, receive a test amount, and make coins private with Spark.
5. [Back up and restore your wallet](wallets/back-up-and-restore.md): how BIP39 seeds and `wallet.dat` backups recover funds safely.
6. [Privacy with Spark](privacy/index.md): what transparent addresses expose, what Spark hides, and how Spark Names and Exchange addresses work.
7. [Masternodes](masternodes/index.md): how 1,000 FIRO collateral nodes secure the network and earn rewards.

Returning after time away from Firo or Zcoin? Legacy privacy protocols (Zerocoin, Sigma, and Lelantus) have been retired and replaced by Spark. See [What changed](reference/whats-changed.md) for a timeline of deprecated features and their replacements.

## Go straight to a task

<div class="grid cards" markdown>

-   **[Choose a wallet](wallets/index.md)**

    ---

    Compare Firo Core, Campfire, Campfire PWA, Electrum-FIRO, and FiroDEX.

-   **[Get FIRO](start/get-firo.md)**

    ---

    Acquire FIRO through exchanges, non-custodial swaps, Rosen Bridge, or mining.

-   **[Send and receive](wallets/send-and-receive.md)**

    ---

    Use Spark addresses, Spark Names, transparent addresses, and Exchange addresses.

-   **[Use Spark privacy](privacy/use-spark.md)**

    ---

    Mint transparent coins into Spark and transact privately.

-   **[Register a Spark Name](privacy/spark-names.md)**

    ---

    Claim a human-readable `@name` for private payments.

-   **[Run a masternode](masternodes/run-a-masternode.md)**

    ---

    Lock 1,000 FIRO collateral and operate a deterministic masternode.

-   **[Mine FIRO](mining/index.md)**

    ---

    Mine FiroPoW on an 8 GB+ GPU with Firominer.

-   **[Trade and bridge](trading/index.md)**

    ---

    Swap without custody via FiroDEX or bridge to `rsFIRO` with Rosen Bridge.

-   **[Back up and restore](wallets/back-up-and-restore.md)**

    ---

    Protect your seed phrase and practice safe recovery.

-   **[Verify a download](security/verify-downloads.md)**

    ---

    Check GPG signatures and SHA-256 hashes before installing wallet software.

-   **[Run a full node](run/index.md)**

    ---

    Verify the entire Firo blockchain independently with `firod` or Firo Core.

-   **[Troubleshoot a wallet](wallets/troubleshooting.md)**

    ---

    Resolve sync stalls, missing balances, Exchange address errors, and UTXO limits.

</div>

## Three safety rules

!!! danger "Three safety rules before you start"

    1. **Your recovery phrase belongs only in an official wallet's restore screen.** Anyone with your 12- or 24-word seed phrase can spend every transparent and Spark coin in the wallet, and confirmed transactions cannot be reversed. Never enter a seed into a website, support form, or chat, and never store it in cloud notes or screenshots.
    2. **Download official software only from firo.org or github.com/firoorg, then verify.** Fake wallets and trojanized installers steal funds. Download from [firo.org](https://firo.org/) or [github.com/firoorg](https://github.com/firoorg) and [verify the download](security/verify-downloads.md) against the official GPG release signing key before launching.
    3. **Legitimate contributors never message you first.** Treat any unsolicited private message offering wallet support, masternode setup help, airdrops, or seed validation as a scam. Ask questions only in public channels.

    See [Security basics](security/index.md) and [Cold storage](security/cold-storage.md) for stronger operational practices.

## Software these docs describe

| Software | Version | Role |
| --- | --- | --- |
| [Firo Core](wallets/firo-core.md) | `0.14.18.2` (October 2026) | Full node and desktop wallet (`firo-qt`, `firod`, `firo-cli`, `firo-tx`); full Spark V2, Spark Names, and masternode support |
| [Campfire](wallets/campfire.md) | `2.7.5` (November 2026) | Light wallet for Android, iOS, Linux, macOS, and Windows; Spark V2, Spark Names, built-in Tor, and masternode management |
| [Campfire PWA](wallets/campfire.md#campfire-pwa) | `0.1.22` | Installable browser wallet (`pwa.buyfiro.app`) with WebAssembly Spark V2, Spark Names, and Rosen Bridge / `rsFIRO` integration |
| [Electrum-FIRO](wallets/electrum-firo.md) | `4.1.5.8` | Transparent-only thin client for desktop with Trezor and Ledger hardware wallet support (no Spark wallet or Spark Names) |
| [Firominer](mining/firominer.md) | `1.6.0` | Open-source GPU miner for FiroPoW (CUDA and OpenCL, CLI and optional Qt 6 GUI) |

Each how-to page lists the exact software versions it was checked against in an **Applies to** box (checked December 2026).

!!! warning "Upgrade older nodes and wallets"
    Nodes running Firo Core older than `0.14.18.0` cannot validate Spark V2 transactions activated at mainnet block `1,371,000` (September 2026). Keep Firo Core on `0.14.18.2` or newer and update Campfire to `2.7.5` to stay on the current consensus rules. See [Upgrades and hard forks](run/upgrades.md).

## Need developer or protocol documentation?

For node operations, JSON-RPC, ElectrumX integration, consensus internals, and cryptographic specifications, see the [Developer docs](../dev/index.md).

## Getting help

Official links and safe support practices live in [Reference and community](reference/index.md). For quick answers and exact network parameters, check the [FAQ](reference/faq.md), [Glossary](reference/glossary.md), and [Key numbers](reference/key-numbers.md).

## Next steps

- [What is Firo?](start/what-is-firo.md): start the newcomer reading path.
- [Choose a wallet](wallets/index.md): pick the right wallet for your device and privacy goals.
- [Your first Firo wallet](start/first-wallet.md): set up a verified wallet and make your first Spark transaction.
- [Verify downloads](security/verify-downloads.md): check release signatures before running wallet software.

*[BIP39]: Bitcoin Improvement Proposal 39 (mnemonic seed phrases)
*[CLI]: command-line interface
*[GPG]: GNU Privacy Guard
*[GPU]: graphics processing unit
*[GUI]: graphical user interface
*[PWA]: progressive web app
*[RPC]: remote procedure call
*[UTXO]: unspent transaction output
