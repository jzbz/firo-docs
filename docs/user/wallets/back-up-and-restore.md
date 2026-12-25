---
description: "How to back up and restore Firo wallets safely: BIP39 recovery phrases, optional passphrases, wallet.dat backups, restoring in Firo Core with -wcdate, restoring in Campfire, and verifying backups before holding large balances."
---

# Back up and restore your wallet

!!! info "Applies to"
    **Firo Core `0.14.18.2`**, **Campfire `2.7.5`**, **Campfire PWA `0.1.22`**, and **Electrum-FIRO `4.1.5.8`** (Checked December 2026).

!!! abstract "In short"
    Your **BIP39 recovery phrase** (12 or 24 words) is the master backup for both your transparent and Spark balances. Write it down offline on paper or metal, never store it digitally, and pair it with a `wallet.dat` backup in Firo Core if you want to preserve labels, transaction notes, and pre-HD imported keys. When restoring in Firo Core, you can speed up rescans with `-wcdate`.

## What your backups actually protect

| Backup type | Recovers transparent HD coins | Recovers Spark coins | Preserves labels & notes | Recovers imported non-HD keys |
| --- | --- | --- | --- | --- |
| **BIP39 seed phrase** (12/24 words) | Yes | Yes (in Spark wallets) | No | No |
| **BIP39 seed + optional passphrase** | Yes (exact passphrase required) | Yes (exact passphrase required) | No | No |
| **`wallet.dat`** (Firo Core) | Yes | Yes | Yes | Yes |
| **Encrypted backup file** (Campfire / Campfire PWA) | Yes | Yes | Yes | — |

## Backing up a BIP39 recovery phrase

1. **Record every word in exact numbered order** using pen on archival paper, or stamp the words onto fireproof metal.
2. **Double-check spelling** against the official BIP39 English word list (many words differ by one or two letters, such as `exact` vs. `exist`).
3. **Note the wallet creation date** (month and year) alongside the backup. Knowing when the wallet was created lets you skip scanning years of earlier blocks during a Firo Core restore (`-wcdate`).
4. **Store backups offline in at least two separate physical locations** (for example, a home safe and a secondary secure location) to survive fire, flood, or theft.

!!! danger "Optional BIP39 passphrases have zero recovery"
    If you add an optional BIP39 passphrase (sometimes called a "25th word"), it acts as part of the cryptographic seed itself. A single typo—extra space, wrong capitalization, or forgotten character—opens a valid but completely empty wallet. If you use a BIP39 passphrase, store it offline separately from the 24 words so you cannot lose it.

!!! warning "Campfire PWA `rsFIRO` uses a second seed"
    If you use the built-in Ethereum / BNB Chain wallet in **Campfire PWA** (`0.1.22`) for `rsFIRO` and Rosen Bridge, it maintains its **own separate recovery phrase** alongside your Firo recovery phrase. Write down **both** phrases.

## Backing up `wallet.dat` in Firo Core

In addition to your 24-word seed, backing up `wallet.dat` preserves address-book labels, transaction metadata, and any manually imported private keys.

### Encrypt the wallet first

Before copying `wallet.dat` anywhere, encrypt it so an unencrypted copy never lands on backup media:

- **GUI (`firo-qt`)**: Go to **Settings > Encrypt Wallet...** and choose a strong passphrase you will not forget. Firo Core restarts to finish encryption.
- **CLI (`firo-cli`)**: Run `firo-cli -stdin encryptwallet` (enter the passphrase, then `Ctrl+D`, so it stays out of shell history), then restart `firod`.

### Create a clean backup

Never copy `wallet.dat` directly from the filesystem while `firod` or `firo-qt` is running—open database writes can corrupt the copy. Use one of these safe methods instead:

- **GUI**: **File > Backup Wallet...** and save to an external encrypted drive or USB stick.
- **CLI**: Run:

  ```bash
  firo-cli backupwallet "/path/to/backup/wallet-backup.dat"
  ```

- **Cold copy**: Stop Firo Core completely, wait for the process to exit, and then copy `wallet.dat` from the data directory:
  - Linux: `~/.firo/wallet.dat`
  - macOS: `~/Library/Application Support/firo/wallet.dat`
  - Windows: `%APPDATA%\firo\wallet.dat`

## Restoring in Firo Core

### Method A: Restore from a 24-word BIP39 seed phrase

1. Ensure Firo Core is stopped. If an existing `wallet.dat` is present in the data directory and holds funds, move it to a safe backup location first—**never delete an old `wallet.dat` until recovery is verified**.
2. Launch `firo-qt` (or `firod` with mnemonic import flags) and follow the first-run **Restore wallet from recovery phrase** screen, entering your 24 words (and optional passphrase if used).
3. **Speed up rescanning with `-wcdate`**: If you know your wallet was created after a certain date, pass `-wcdate=YYYY-MM-DD` (for example, `-wcdate=2025-06-01`) when starting Firo Core. Firo Core begins scanning from the block corresponding to that date instead of scanning the entire chain from genesis.

   ```bash
   firo-qt -wcdate=2025-06-01
   ```

   Pick a date slightly **earlier** than your actual first transaction so no early funds are missed.
4. Let the rescan finish completely, then encrypt the restored wallet via **Settings > Encrypt Wallet...**.

### Method B: Restore from a `wallet.dat` backup

1. Stop Firo Core completely.
2. Rename any existing `wallet.dat` in your data directory (for example, to `wallet.dat.old`).
3. Copy your backed-up `wallet.dat` into the data directory and name it `wallet.dat`.
4. Start Firo Core. If any transactions occurred after the backup was created, launch once with `-rescan` (or `-zapwalletmints` if Spark mints appear out of sync) so the wallet rebuilds its full transaction and Spark state from the synced chain.

## Restoring in Campfire and Campfire PWA

### In Campfire (`2.7.5`)

1. Open Campfire and choose **Restore wallet** (or **Add wallet > Restore**).
2. Select **Firo** and choose your seed length (12 or 24 words).
3. Enter the recovery words carefully in order (and enter your BIP39 passphrase if you set one).
4. Wait for Campfire to finish syncing both transparent history and Spark coin sets from ElectrumX.
5. Set a new device PIN and enable biometric unlock if desired.

Campfire also supports creating and restoring encrypted `.swb` backup files (which include all wallets, labels, and address book entries inside Campfire).

### In Campfire PWA (`0.1.22`)

1. Open `https://pwa.buyfiro.app` and choose **Restore wallet** (from your 24-word recovery phrase or an encrypted backup file).
2. Set a local unlock password or passkey (WebAuthn PRF / Face ID / Touch ID).
3. Wait for the **"Catching up with the network"** Spark coin-set sync to complete.

!!! warning "Close the old wallet before restoring"
    Never leave the same Spark seed actively running on two devices at once. If you are migrating from Firo Core to Campfire (or phone to phone), shut down or wipe the old wallet once the new one is verified.

## Restoring in Electrum-FIRO

Electrum-FIRO (`4.1.5.8`) supports restoring Electrum native seeds, BIP39 seeds (check **Options > BIP39 seed** and confirm derivation path `m/44'/136'/0'`), and SLIP39 Shamir shares. Remember that Electrum-FIRO is **transparent-only**—it will only recover funds held at transparent addresses, never Spark balances.

## Test your recovery safely

Before storing substantial FIRO in a newly created wallet, verify that your written recovery phrase actually reproduces the exact same wallet:

1. Create your wallet, write down the 24 words, and note down the **first transparent receiving address (`a...`)** and **first Spark receiving address (`sm1...`)**. Do not send large funds yet (or send only a tiny test amount).
2. In **Campfire**, either install on a spare clean device or delete the empty test wallet inside Campfire and immediately run **Restore wallet** using only your written paper backup.
3. Confirm that the restored wallet generates the **exact same `a...` and `sm1...` addresses** (and shows any small test deposit).
4. Once confirmed, keep your seed offline and avoid typing it into any device again unless performing a real recovery.

## Next steps

- [How wallets work](how-wallets-work.md): understand HD paths, Spark keys, and why concurrent seed reuse causes issues.
- [Cold storage](../security/cold-storage.md): store high-value holdings with offline or hardware-backed setups.
- [Troubleshooting](troubleshooting.md): what to do if funds are missing after a restore (`-wcdate`, rescan, or cache clear).
- [Firo Core guide](firo-core.md): daily usage of `firo-qt`.

*[BIP39]: Bitcoin Improvement Proposal 39
*[CLI]: command-line interface
*[GUI]: graphical user interface
*[HD]: hierarchical deterministic
*[PIN]: personal identification number
*[PRF]: Pseudo-Random Function
*[PWA]: progressive web app
*[SLIP39]: SatoshiLabs Improvement Proposal 39 (Shamir Backup)
*[USB]: Universal Serial Bus
*[WebAuthn]: Web Authentication API
