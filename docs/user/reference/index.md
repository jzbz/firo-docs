---
description: Official Firo websites, code repositories, community channels, block explorers, bug reporting, private vulnerability disclosure, and anti-scam tips.
---

# Community and getting help

!!! abstract "In short"
    Use only verified official Firo websites, GitHub repositories, block explorers, and community channels. Ask troubleshooting questions publicly, report security vulnerabilities privately, and treat every unsolicited direct message offering wallet support as a scam.

!!! info "Applies to"
    Firo Core `v0.14.18.2`, Campfire `v2.7.5`, Campfire PWA `v0.1.22`, Electrum-FIRO `4.1.5.8`, and Firominer `v1.6.0` (Checked December 2026).

<div class="grid cards" markdown>

-   **[FAQ](faq.md)**

    ---

    Direct answers to common questions about Spark, Exchange addresses, supply, ChainLocks, legacy pools, masternodes, and mining.

-   **[Glossary](glossary.md)**

    ---

    Alphabetical definitions of Firo cryptographic, wallet, masternode, and consensus terms.

-   **[Key numbers](key-numbers.md)**

    ---

    Single-page quick reference for block times, subsidies, Spark limits, ports, LLMQ sizes, and mainnet activation heights.

-   **[What's changed](whats-changed.md)**

    ---

    Catch-up guide for returning users and readers of older Zcoin or pre-Spark documentation.

</div>

## Official channels

Bookmark these URLs directly rather than relying on search engine ads or forwarded invite links:

| Resource | Official URL | Purpose |
|---|---|---|
| **Website** | `https://firo.org/` | Official project home, downloads, and release signing key (`https://firo.org/reuben.asc`) |
| **GitHub organization** | `https://github.com/firoorg` | Source code, release binaries, `SHA256SUMS`, and issue trackers for Firo Core, Campfire, Electrum-FIRO, Firominer, and ecosystem tools |
| **Discord** | `https://discord.gg/TGZPRbRT3Y` | Live community support, developer discussion, masternode and mining help |
| **Telegram (community)** | `https://t.me/firoorg` | General community chat and user questions |
| **Telegram (announcements)** | `https://t.me/fironews` | Read-only official announcements for mandatory upgrades, hard forks, and security releases |
| **Reddit** | `https://www.reddit.com/r/firoproject/` | Long-form community discussion and updates |
| **X (Twitter)** | `https://twitter.com/firoorg` (`@firoorg`) | Public project announcements and release alerts |
| **Linux node guide & installer** | `https://firo.one/` · `https://node.firo.one` | One-command GPG-verified systemd installer (`firod.service`) for running `firod` on Linux |

## Official block explorers

Use official explorers to check chain height, confirm transactions, or verify whether a recent block is ChainLocked:

| Network | Explorer URL |
|---|---|
| **Mainnet** | `https://explorer.firo.org/` |
| **Testnet** | `https://testexplorer.firo.org/` |

!!! note "What explorers can and cannot show for Spark"
    Block explorers show transparent transactions (`a...`, `EXX...`), block heights, ChainLock status, and masternode lists in full. For Spark transactions (`sm1...`), explorers display the public transaction envelope (fees, coin commitments, linking tags, and any transparent inputs/outputs), while shielded senders, recipients, memos, and amounts remain encrypted and hidden.

## Reporting bugs vs. security vulnerabilities

Choose the right reporting channel depending on whether an issue is a normal software bug or an exploitable security vulnerability:

### Normal bugs and feature requests

Open a public issue in the appropriate repository under `https://github.com/firoorg` (for example `firoorg/firo`, `firoorg/campfire`, `firoorg/electrum-firo`, or `firoorg/firominer`). Include:

- Exact software version (e.g., `Firo Core v0.14.18.2` or `Campfire v2.7.5`) and operating system.
- Clear steps to reproduce the problem, expected behavior, and observed behavior.
- Relevant log excerpts (such as `debug.log` lines around the error) with any private keys, wallet passphrases, RPC passwords, or personal IP addresses removed.

### Security vulnerabilities (private disclosure)

!!! danger "Do not post security vulnerabilities in public channels"
    Never disclose consensus flaws, cryptographic bugs, remote crashes, or wallet key-exposure issues in public GitHub issues, Discord channels, Telegram chats, or social media. Public disclosure before a fix is deployed puts user funds and network consensus at immediate risk.

Report suspected security vulnerabilities privately:

1. Use **GitHub Private Vulnerability Reporting** (under the repository's **Security → Advisories** tab on `https://github.com/firoorg/<repo>/security`) when available, or reach out privately to the core maintainers via `reuben@firo.org`.
2. Encrypt sensitive technical reports using Firo's published PGP key (`https://firo.org/reuben.asc`, fingerprint `0186 454D 63E8 3D85 EF91  DE4E 1290 A1D0 FA7E E109`).
3. Include a minimal reproduction, affected versions, and impact assessment so maintainers can validate and coordinate a fix before public disclosure.

## Avoiding support scammers

Cryptocurrency community servers are heavily targeted by impersonators monitoring support channels for users asking questions.

- **Keep troubleshooting in public channels:** Legitimate maintainers and moderators answer questions publicly in Discord or Telegram so other contributors can verify the advice. Anyone moving you into a private DM to "fix your wallet" is almost certainly an attacker.
- **Never share secret material:** Nobody helping with a sync, balance, or masternode issue ever needs your 12- or 24-word seed phrase, BIP39 passphrase, private key (`dumpprivkey`), `wallet.dat` file, or remote screen control.
- **Ignore "wallet synchronization" and "dapp validation" links:** There is no web portal to "sync," "validate," "unfreeze," or "migrate" a Firo wallet or Spark coins.
- **Verify identity through official roles and signed releases:** Usernames and profile avatars on Discord, Telegram, and X are trivial to clone. Always verify software updates via `https://github.com/firoorg` and [GPG signature checks](../security/verify-downloads.md).

## Next steps

- [FAQ](faq.md) — check answers to the most common Firo questions before opening a support thread.
- [Troubleshooting](../wallets/troubleshooting.md) — diagnose common wallet sync, balance, and transaction issues.
- [Keep your FIRO safe](../security/index.md) — review self-custody security practices.
- [Contributing](../../dev/contributing/index.md) — learn how to contribute code, testing, or documentation to Firo.

*[BIP39]: Bitcoin Improvement Proposal 39 (mnemonic seed phrases)
*[DM]: direct message
*[GPG]: GNU Privacy Guard
*[PGP]: Pretty Good Privacy
*[PWA]: Progressive Web App
*[RPC]: remote procedure call
