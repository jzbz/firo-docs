---
description: Store FIRO offline with hardware wallets, air-gapped seed backups, watch-only transparent and Spark view-key monitoring, and cold masternode collateral.
---

# Cold storage

!!! abstract "In short"
    Cold storage keeps private keys off internet-connected devices. Transparent FIRO can be secured on Trezor or Ledger hardware wallets (via Electrum-FIRO, or Trezor via FiroDEX), while Spark balances require offline seed/key generation because no mainstream hardware wallet currently implements Spark proofs.

!!! info "Applies to"
    Firo Core `v0.14.18.2`, Campfire `v2.7.5`, Electrum-FIRO `4.1.5.8`, FiroDEX `v0.9.7+0`, and Firo Masternode Tool `v1.0.7` (Checked December 2026).

## Cold storage options compared

Choose a cold storage workflow based on whether you need hardware-wallet signing, Spark privacy, or masternode collateral lockup:

| Method | Address type | Signing device | Watch-only monitoring | Best suited for |
|---|---|---|---|---|
| **Hardware wallet + Electrum-FIRO** | Transparent (`a...`, `EXX...`) | Trezor or Ledger | Yes (`xpub` in Electrum-FIRO) | Long-term transparent storage and regular cold spending |
| **Hardware wallet + FiroDEX** | Transparent (`a...`) | Trezor | Via device/xpub | Users trading via atomic swaps with hardware signing |
| **Offline Spark seed backup** | Spark (`sm1...`) & transparent | Offline/air-gapped device | Full View Key (`dumpsparkviewkey`) | Private long-term storage without exposing funds on-chain |
| **Cold masternode collateral** | Transparent (`a...`, exact `1,000 FIRO` UTXO) | Hardware wallet or offline Firo Core | Yes (transparent address / `xpub`) | Masternode owners separating collateral from the VPS |

!!! warning "Hardware wallets are transparent-only"
    Trezor and Ledger do not sign Spark transactions or generate Spark zero-knowledge proofs. Funds held directly on a hardware wallet live on transparent addresses (`a...`) and are publicly visible on block explorers. If you want privacy before depositing to a hardware wallet, shield funds through Spark in Firo Core or Campfire first, then unshield to a fresh hardware-wallet address—keeping [privacy best practices](../privacy/privacy-practices.md) in mind (for example, avoiding exact-amount correlation).

## Hardware wallets (transparent FIRO)

### Trezor and Ledger with Electrum-FIRO

[Electrum-FIRO](../wallets/electrum-firo.md) (`4.1.5.8`) is the primary desktop interface for Trezor and Ledger hardware wallets on Firo.

1. Download and [verify Electrum-FIRO](verify-downloads.md).
2. Initialize your Trezor or Ledger device directly on the hardware screen, record its recovery seed offline, and install the Firo app on Ledger (via Ledger Live) if using Ledger.
3. Open Electrum-FIRO, create a new wallet, select **Standard wallet → Use a hardware device**, and choose your connected device.
4. Confirm the derivation path (`m/44'/136'/0'` for standard Firo BIP44 accounts).
5. On every receive and spend, verify the receiving address and transaction amount on the **hardware wallet's physical screen**—never trust the computer display alone.

### Trezor with FiroDEX

FiroDEX (`v0.9.7+0`) supports Trezor hardware signing for transparent FIRO balances alongside atomic swaps. As with Electrum-FIRO, FiroDEX handles transparent FIRO only and does not support Spark addresses.

## Offline key and seed generation (Spark and transparent)

Because Spark is not supported on hardware wallets, cold storage for Spark requires generating and storing the recovery seed offline:

1. **Prepare a clean offline environment:** Boot a dedicated offline computer—or a verified live Linux USB with networking physically disabled—containing a [verified](verify-downloads.md) copy of Firo Core (`v0.14.18.2`) or Campfire (`v2.7.5`).
2. **Generate the wallet offline:** Create a new wallet and record its recovery seed phrase on paper or metal.
3. **Export only receiving addresses and monitoring keys:**
    - Copy one or more Spark receiving addresses (`sm1...`) to receive deposits.
    - Optionally export the Spark Full View Key (see [Spark view-key monitoring](#spark-view-key-monitoring-dumpsparkviewkey)) if you want to track incoming and outgoing activity without keeping the spending key online.
4. **Verify the backup before funding:** Wipe or restart the offline session, restore the wallet from your written seed phrase, and confirm it reproduces the exact same Spark address (`sm1...`).
5. **Erase temporary state:** Shut down the live session (or keep the air-gapped device permanently offline) so the spend key never touches a networked machine.

!!! tip "Send a small test deposit first"
    Before moving a large balance into an offline Spark wallet, send a small test amount and—if you set up monitoring—confirm it is visible. When you eventually spend from cold Spark storage, plan to sweep the wallet or treat the seed as hot once it has been loaded on an internet-connected machine.

## Metal and paper seed backups

Paper degrades from fire, water, humidity, and ink fading. For substantial holdings:

- **Paper:** Use acid-free archival paper and waterproof pigment ink stored in sealed moisture-resistant sleeves inside a locked safe.
- **Metal:** Stamp or engrave the recovery words (or BIP39 word indices) onto stainless steel or titanium backup plates rated for house-fire temperatures.
- **Geographic separation:** Keep at least two independent copies in separate secure physical locations so a single fire, flood, or burglary cannot destroy every copy.
- **Tamper evidence:** Store physical backups inside numbered tamper-evident bags so unauthorized inspection is detectable.
- **Passphrase separation:** If you use an additional BIP39 passphrase, store it separately from the seed words so finding one location alone does not compromise the wallet, while ensuring you can still recover both.

## Watch-only monitoring

Watch-only setups let an internet-connected device track balances and incoming transactions without holding the private keys needed to spend funds.

### Transparent watch-only (`xpub` and `importaddress`)

- **Electrum-FIRO (`xpub`):** Open your hardware or offline wallet, open **Wallet → Information**, and copy the Master Public Key (`xpub...`). On an online machine, create a new Electrum-FIRO wallet using **Import Firo addresses or private keys** (or **Standard wallet → Use a master key**) and paste the `xpub...`. Electrum-FIRO tracks all derived transparent addresses and can build unsigned transactions for offline signing, while remaining unable to spend.
- **Firo Core (`importaddress` / `importpubkey`):** Import individual transparent addresses into an online full node without private keys:

    ```bash
    firo-cli importaddress "aYourTransparentAddressHere" "cold-storage" true
    ```

    Pass `false` instead of `true` for the final `rescan` argument if you are importing multiple addresses in a batch, then pass `true` on the final address to trigger a single rescan.

!!! warning "An `xpub` exposes your entire transparent transaction history"
    Anyone who obtains your `xpub` can derive every past and future transparent address in that account and see its balance. Treat an `xpub` as privacy-sensitive even though it cannot spend coins.

### Spark view-key monitoring (`dumpsparkviewkey`)

Spark separates viewing authority from spending authority using distinct key levels:

```mermaid
flowchart LR
    Seed["Seed / Spend Key (Keep Offline)"] --> FVK["Full View Key (dumpsparkviewkey)"]
    FVK --> IVK["Incoming View Key (Detect Received Coins)"]
    FVK --> Tag["Linking Tags (Detect When Coins Are Spent)"]
    Seed --> Spend["Spend Authority (Sign Proofs & Transactions)"]
```

In Firo Core (`v0.14.18.2`), `dumpsparkviewkey` exports the hex-serialized **Full View Key** for the wallet:

```bash
firo-cli dumpsparkviewkey
```

Key facts about `dumpsparkviewkey`:

- **Cannot spend funds:** The Full View Key cannot generate spend proofs or move FIRO.
- **Reveals both incoming and outgoing activity:** Unlike an Incoming View Key (which only identifies received Spark coins), a Full View Key can identify both received coins and when those coins are spent on-chain via their linking tags. Share it only with auditing tools or people you trust with your complete Spark balance and spend history.
- **External monitoring tools:** Firo Core exports the Full View Key via `dumpsparkviewkey` (there is no `importsparkviewkey` RPC in `firod`). The exported key is intended for external Spark viewing/auditing software built on `libsparkmobile` or `firo-rs`.

## Keeping masternode collateral cold

Running a Firo masternode requires locking exactly `1,000 FIRO` in a single transparent UTXO (`15` confirmations on mainnet), but **the collateral private key must never reside on the masternode server (VPS)**.

Firo's deterministic masternode model (`DIP0003`) splits responsibilities across four distinct roles:

| Role | Key type | Where the key belongs |
|---|---|---|
| **Collateral** | Transparent UTXO (`1,000 FIRO`) | Cold wallet (Trezor/Ledger or offline Firo Core) |
| **Owner** | ECDSA key | Cold or tightly controlled local wallet (controls `ProUpRegTx` / updates) |
| **Voting** | ECDSA key | Local wallet (cannot reuse collateral or payout key) |
| **Operator** | BLS12-381 key (`-znodeblsprivkey`) | Masternode VPS only (signs quorum messages; **cannot spend collateral or payouts**) |
| **Payout** | Transparent P2PKH/P2SH address | Any cold or hot address you control (cannot reuse owner or voting key) |

Because the VPS only holds the BLS operator key (`-znodeblsprivkey`), a complete compromise of the hosting server cannot steal the `1,000 FIRO` collateral or redirect payouts—an attacker can only knock the node offline (triggering a PoSe ban). You can register and manage cold-collateral masternodes with Campfire (`v2.7.5`), Firo Core, or Firo Masternode Tool (`v1.0.7`, which supports Trezor, Ledger, and KeepKey hardware wallets). See [Run a masternode](../masternodes/run-a-masternode.md) for the complete registration sequence.

## Next steps

- [Back up and restore](../wallets/back-up-and-restore.md) — test recovery steps before moving funds to cold storage.
- [Electrum-FIRO](../wallets/electrum-firo.md) — set up Trezor or Ledger hardware wallets with Electrum-FIRO.
- [Run a masternode](../masternodes/run-a-masternode.md) — register a deterministic masternode with cold collateral.
- [Privacy best practices](../privacy/privacy-practices.md) — avoid linking cold transparent wallets to shielded activity.

*[BIP39]: Bitcoin Improvement Proposal 39 (mnemonic seed phrases)
*[BIP44]: Bitcoin Improvement Proposal 44 (multi-account HD hierarchy)
*[BLS12-381]: Barreto-Lynn-Scott pairing-friendly elliptic curve used for masternode signatures
*[ECDSA]: Elliptic Curve Digital Signature Algorithm
*[HD]: hierarchical deterministic
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[PoSe]: Proof of Service
*[RPC]: remote procedure call
*[UTXO]: unspent transaction output
*[VPS]: virtual private server
