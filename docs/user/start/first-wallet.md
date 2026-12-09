---
description: "Beginner walkthrough for setting up your first Firo wallet: choosing Campfire or Firo Core, verifying the download, recording a BIP39 24-word seed phrase, receiving a test amount, and making coins private with Spark."
---

# Your first Firo wallet

!!! info "Applies to"
    **Campfire `2.7.5`** (mobile/desktop light wallet) and **Firo Core `0.14.18.2`** (desktop full node). Checked December 2026.

!!! abstract "In short"
    Most newcomers start with **Campfire** because it syncs in minutes and runs on phones and desktops. Choose **Firo Core** if you want a full validating node on desktop and have the disk space for the blockchain. Either way, verify the download, write your 24-word recovery phrase on paper, receive a small test amount first, and mint transparent coins into Spark so they become private.

## Step 1: Choose Campfire or Firo Core

| Need | Best starting wallet | Sync time | Disk space | Privacy |
| --- | --- | --- | --- | --- |
| Fast setup on Android, iOS, Linux, macOS, or Windows | **[Campfire](../wallets/campfire.md)** (`2.7.5`) | Minutes | Under 1 GB | Full Spark V2 + Spark Names + built-in Tor |
| Independent full-node verification on desktop | **[Firo Core](../wallets/firo-core.md)** (`0.14.18.2`) | Several hours | Tens of GB (growing blockchain) | Full Spark V2 + Spark Names + embedded Tor Quickstart |

Both wallets support Spark V2, Spark Names, transparent addresses, and Exchange addresses (`EXX...`).

!!! tip "Need a hardware wallet?"
    Neither Campfire nor Firo Core supports Ledger or Trezor directly. If hardware-wallet cold storage is your priority, see [Electrum-FIRO](../wallets/electrum-firo.md) (transparent FIRO only—no Spark) and [Cold storage](../security/cold-storage.md).

## Step 2: Download and verify

Always obtain wallet software from official sources:

- **Official site**: [firo.org](https://firo.org/)
- **Campfire releases**: [github.com/firoorg/campfire/releases](https://github.com/firoorg/campfire/releases) (or the official Google Play / Apple App Store listings linked from firo.org)
- **Firo Core releases**: [github.com/firoorg/firo/releases](https://github.com/firoorg/firo/releases) (or Flathub `org.firo.firo-qt` on Linux)

For desktop installers and Android APKs, check the file's SHA-256 checksum and GPG signature against the official Firo release signing key (`0186 454D 63E8 3D85 EF91 DE4E 1290 A1D0 FA7E E109`, `reuben@firo.org`) before running it. Follow [Verify downloads](../security/verify-downloads.md) for exact commands.

## Step 3: Create your wallet and back up the recovery phrase

Both Campfire and Firo Core generate a standard **BIP39 24-word mnemonic recovery phrase** (Campfire also supports 12-word seeds when restoring). That phrase mathematically generates every transparent and Spark key in your wallet.

1. Launch the wallet and choose **Create new wallet**.
2. Set a strong local PIN or wallet encryption passphrase (in Firo Core, encrypt the wallet via **Settings > Encrypt Wallet...** immediately after creation).
3. When the wallet displays your 24 recovery words, write them down **in exact numbered order on paper** (or stamp them onto metal).
4. Complete the wallet's confirmation prompt to prove you recorded the words accurately.
5. Store the written backup somewhere safe, dry, and offline.

!!! danger "Protect your 24 words"
    - Never take a screenshot, photo, or cloud backup of your recovery phrase.
    - Never type your seed phrase into any website or share it with anyone claiming to offer support.
    - **Do not run the same Spark seed in two wallets at the same time.** Simultaneous use causes Spark coin-state desynchronization. See [How wallets work](../wallets/how-wallets-work.md#never-run-the-same-spark-seed-in-two-wallets-at-once).

For deeper backup instructions—including optional BIP39 passphrases and `wallet.dat` backups—read [Back up and restore your wallet](../wallets/back-up-and-restore.md).

## Step 4: Wait for initial sync

- **Campfire**: Connects to an ElectrumX server and downloads Spark coin-set metadata. Wait until the sync indicator finishes before checking balances or sending.
- **Firo Core**: Downloads and verifies the entire Firo blockchain from genesis. On a typical broadband connection, initial sync takes several hours. You can view your receiving addresses immediately, though incoming balances will only appear once the node reaches the block containing your transaction.

## Step 5: Receive a small test amount

Before moving a large balance, test the full receive-and-privatize workflow with a small amount (for example, `0.5` or `1 FIRO`).

1. Open the **Receive** screen in your wallet.
2. Pick the right address type for the sender:
   - **Receiving from another Firo wallet (Campfire, Firo Core, or a Spark-enabled service)**: Copy your **Spark address** (`sm1...`, 144 characters). Incoming funds arrive private immediately—no extra mint step needed.
   - **Withdrawing from a centralized exchange**: Most exchanges only withdraw to **transparent addresses** (`a...`). Switch to the **Transparent** address view, copy the `a...` address, and verify the first and last 6 characters after pasting it into the exchange withdrawal form.
3. Wait for the transaction to arrive. Once it reaches `1` confirmation (about 2.5 minutes, and locked by ChainLocks), it is ready to spend or privatize.

## Step 6: Make transparent coins private with Spark

If your test coins arrived at a transparent `a...` address, their amount and history are publicly visible on the blockchain. Move them into your private Spark balance:

- **In Campfire**: Tap **Anonymize funds** (or send from your transparent balance to your own Spark address). Campfire mints your transparent balance into Spark in one confirmation.
- **In Firo Core**: When transparent funds are detected, Firo Core displays an **Automint** prompt on the **Overview** tab—or click **Make Private** to mint transparent coins into Spark. After `1` confirmation, your coins move from the **Transparent** balance into the **Private** balance.

Once coins sit in your Spark balance, every future Spark-to-Spark payment hides your address, the recipient's address, and the amount on-chain.

## Next steps

- [Get FIRO](get-firo.md): where to acquire FIRO and how to withdraw safely to your new wallet.
- [Back up and restore your wallet](../wallets/back-up-and-restore.md): verify that your recovery phrase works before holding significant value.
- [Send and receive](../wallets/send-and-receive.md): learn the rules for Spark, transparent, Spark Name, and Exchange addresses.
- [Use Spark](../privacy/use-spark.md): best practices for minting, memos, and preserving privacy when spending.

*[APK]: Android Package
*[BIP39]: Bitcoin Improvement Proposal 39
*[GPG]: GNU Privacy Guard
*[PIN]: personal identification number
*[SHA-256]: Secure Hash Algorithm 256-bit
