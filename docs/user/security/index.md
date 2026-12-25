---
description: Practical self-custody security for Firo — protecting seed phrases and wallet files, verifying releases, avoiding scams, and staying updated for mandatory forks.
---

# Keep your FIRO safe

!!! abstract "In short"
    Self-custody puts you in full control of your FIRO, which means no support desk can reverse a theft or recover a lost backup. Protect your seed phrase offline, encrypt wallet files, verify every software download against the Firo signing key, and treat unsolicited help or links as hostile.

!!! info "Applies to"
    Firo Core `v0.14.18.2`, Campfire `v2.7.5`, Campfire PWA `v0.1.22`, Electrum-FIRO `4.1.5.8`, and Firominer `v1.6.0` (Checked December 2026).

<div class="grid cards" markdown>

-   **[Verify downloads](verify-downloads.md)**

    ---

    Check GPG signatures and SHA-256 checksums before running Firo Core, Campfire, Electrum-FIRO, or Firominer.

-   **[Cold storage](cold-storage.md)**

    ---

    Use hardware wallets, offline backups, watch-only monitoring, and cold masternode collateral setups.

-   **[Back up and restore](../wallets/back-up-and-restore.md)**

    ---

    Step-by-step backup and recovery procedures for mnemonic seeds and `wallet.dat` files.

-   **[Upgrades and hard forks](../run/upgrades.md)**

    ---

    Keep nodes and wallets current ahead of mandatory network upgrades and security patches.

</div>

## The self-custody threat model

Every FIRO balance is controlled by cryptographic private keys. Security failures almost always fall into four categories:

| Threat | How it happens | Primary defense |
|---|---|---|
| **Loss of keys** | Hardware failure, lost phone, forgotten passphrase, or destroyed single paper copy | Offline mnemonic or encrypted `wallet.dat` backups stored in separate physical locations, tested before holding large sums |
| **Compromised software** | Downloading a trojanized installer from a lookalike website, search ad, or unverified mirror | Download only from official sources and [verify GPG signatures and SHA-256 hashes](verify-downloads.md) |
| **Endpoint malware** | Clipboard hijackers swapping pasted addresses, keyloggers, or infostealers harvesting `wallet.dat` | Encrypt wallets, verify destination addresses out-of-band, and keep large balances in [cold storage](cold-storage.md) |
| **Social engineering** | Fake support staff, phishing links, malicious browser extensions, or fake airdrop/staking sites | Never share a seed phrase, private key, or `wallet.dat` file with anyone under any circumstance |

## Seed phrase and passphrase security

HD wallets such as Campfire, Campfire PWA, Electrum-FIRO, and modern Firo Core wallets derive keys from a recovery seed phrase (typically 12 or 24 words). Anyone who reads those words can spend every transparent and Spark coin derived from them.

- **Keep seeds off networked devices.** Do not photograph a seed phrase, store it in cloud notes, email it, or paste it into a password manager synced to the internet. Write it on archival paper or stamp it into fire- and water-resistant metal.
- **Understand optional passphrases.** A BIP39 passphrase (sometimes called a "25th word") acts as a second factor combined with the seed words to derive a completely different wallet. If used, it must be backed up with the same care as the seed phrase—losing the passphrase permanently loses access to those funds, even with the 12 or 24 words intact.
- **Test recovery before depositing large balances.** Restore a brand-new wallet from its written backup onto a clean device (or verify the first receiving address matches) while the balance is still empty or small.
- **Note multi-chain wallets.** Campfire PWA maintains a separate Ethereum/BNB Chain recovery phrase alongside the Firo recovery phrase for `rsFIRO` bridging; both phrases must be backed up independently.

## Encrypting `wallet.dat`

Firo Core stores keys and Spark metadata in `wallet.dat` inside the data directory (`~/.firo` on Linux, `~/Library/Application Support/firo` on macOS, `%APPDATA%\firo` on Windows). By default, a newly created `wallet.dat` is unencrypted.

1. Encrypt the wallet immediately in Firo-Qt via **Settings → Encrypt Wallet**, or via `firo-cli -stdin encryptwallet` (type the passphrase, press Enter, then `Ctrl+D`, keeping it out of shell history).
2. Use a long, unique passphrase that is not reused on any website or device login.
3. After encryption, Firo Core restarts; take a fresh backup of `wallet.dat` immediately after encrypting so that older unencrypted copies are replaced and securely wiped.

!!! warning "Encryption protects keys at rest, not during use"
    Encrypting `wallet.dat` stops an attacker who steals the file offline from spending funds without guessing the passphrase. However, an attacker with live control of your machine can capture the passphrase when you unlock the wallet. For long-term savings, prefer [cold storage](cold-storage.md).

!!! warning "Keep `wallet.dat` backups synchronized with non-HD keys"
    Although modern Firo Core wallets are HD-based, encrypting the wallet or importing standalone keys still justifies updating your `wallet.dat` backup after major wallet changes. See [Back up and restore](../wallets/back-up-and-restore.md) for the exact backup workflow.

## Verifying releases before running them

Malicious builds of cryptocurrency wallets are frequently distributed via search engine ads, spoofed GitHub accounts, and compromised mirrors. Checking the file's SHA-256 hash against a GPG-signed `SHA256SUMS` file proves the binary matches the exact build signed by Firo's release maintainer (`reuben@firo.org`) and was not altered in transit.

Always verify downloads for Firo Core, Campfire, Electrum-FIRO, and Firominer before running an installer or overwriting an existing binary. Follow the step-by-step instructions in [Verify downloads](verify-downloads.md).

## Recognizing phishing, impersonators, and fake wallets

Common scams targeting Firo users include:

- **Fake support direct messages:** Moderators and developers in Discord, Telegram, Reddit, and X will **never** DM you first, ask for your seed phrase, ask you to "validate" or "synchronize" a wallet on an external website, or request remote desktop access.
- **Lookalike domains and search ads:** Bookmark `https://firo.org/` and `https://github.com/firoorg` directly instead of clicking sponsored search results. Check the exact domain spelling before downloading software or entering any credentials.
- **Fake mobile apps and browser extensions:** Verify publisher details and follow links directly from `https://firo.org/` or `https://github.com/firoorg/campfire/releases`. Be cautious of unofficial browser extensions claiming to be Firo wallets.
- **Clipboard address hijackers:** Malware can silently replace a copied `a...` or `sm1...` address when you paste it. Always compare the beginning, middle, and end of the pasted address—or use a [Spark Name](../privacy/spark-names.md) and confirm the resolved address—before signing.
- **"Recovery" and "migration" scams:** Legacy Zerocoin, Sigma, and Lelantus pools are permanently closed at the consensus level. Anyone claiming to offer a web tool or paid service to "unlock" or "recover" unmigrated legacy privacy coins is running a scam to steal your active keys or FIRO.

!!! danger "No legitimate process ever asks for your seed phrase"
    There is no "wallet validation," "Spark V2 migration portal," or "masternode sync form" that requires typing a seed phrase into a website. Entering your seed phrase on any third-party site gives the operator immediate, irreversible control of your funds.

## Keeping software updated for security and mandatory forks

Running outdated wallet or node software exposes you to both security vulnerabilities and consensus splits:

- **Security patches:** Cryptographic and networking fixes can be time-sensitive. For example, Firo Core `v0.14.17.2` temporarily restricted Spark V1 spends to single-input transactions at block `1,355,970` before `v0.14.18.0` activated Spark V2 at block `1,371,000` to restore full multi-input support with hardened proofs.
- **Mandatory network upgrades:** Firo activates protocol upgrades at fixed block heights. Nodes running outdated consensus rules stall or follow an invalid chain once a mandatory upgrade activates, and masternodes running outdated versions risk PoSe bans and missed payouts.
- **Release channels:** Monitor official announcements on `https://github.com/firoorg/firo/releases`, Telegram (`https://t.me/fironews`), and Discord (`https://discord.gg/TGZPRbRT3Y`) rather than relying on third-party aggregators.

## Next steps

- [Verify downloads](verify-downloads.md) — validate GPG signatures and SHA-256 hashes for official Firo binaries.
- [Cold storage](cold-storage.md) — isolate long-term holdings and masternode collateral from internet-connected machines.
- [Privacy best practices](../privacy/privacy-practices.md) — protect transaction metadata alongside key security.
- [Upgrades and hard forks](../run/upgrades.md) — upgrade Firo nodes, masternodes, and wallets safely.
- [Community and getting help](../reference/index.md) — find verified official channels and report vulnerabilities responsibly.

*[BIP39]: Bitcoin Improvement Proposal 39 (mnemonic seed phrases)
*[DM]: direct message
*[GPG]: GNU Privacy Guard
*[HD]: hierarchical deterministic
*[PoSe]: Proof of Service
*[PWA]: Progressive Web App
*[SHA-256]: Secure Hash Algorithm 256-bit
