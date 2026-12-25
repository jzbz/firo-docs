---
description: Upgrade Firo Core nodes, masternodes, and wallets safely before mandatory block-height hard forks, verify ChainLocks, and recover interrupted reindexes.
---

# Upgrades and hard forks

!!! abstract "In short"
    Firo activates protocol upgrades at fixed block heights. Always back up `wallet.dat` and recovery seeds before upgrading, verify new binaries against Firo's GPG key, stop `firod` cleanly before replacing executables, and confirm sync and ChainLock status afterward.

!!! info "Applies to"
    Firo Core `v0.14.18.2`, Campfire `v2.7.5`, Campfire PWA `v0.1.22`, and Electrum-FIRO `4.1.5.8` (Checked December 2026).

## How Firo activates network upgrades

Firo schedules consensus changes—often called **mandatory upgrades** or **hard forks**—to activate automatically at fixed mainnet block heights hardcoded into Firo Core. Nodes that have not upgraded before the activation block reject new valid blocks (or stay stuck on the old ruleset) and fall out of consensus.

Recent mainnet activation milestones illustrate how height-based upgrades work:

| Upgrade | Mainnet block height | Approximate date | Key changes |
|---|---|---|---|
| **Stage 4 Tokenomics** | `958,655` | Sept 2024 | Kept `6.25 FIRO` subsidy for `840,000` blocks; shifted split to 70% MN / 5% Miner / 15% Dev / 10% Community; scheduled `1 FIRO` tail emission |
| **Evo Sporks Sunset** | `1,028,515` | Jan 2025 | Permanently ended dynamic Evo spork overrides |
| **Spark Names V1** | `1,104,500` | May 2025 | Enabled Spark Name registrations; closed legacy Sigma pool; raised `vExtraPayload` limit to `230,000` bytes |
| **Spark Names V2 / DAG Clamp / Stage 4.1** | `1,205,100` | Nov 2025 | Added Spark Name transfers; clamped FiroPoW DAG at epoch `650`; raised Spark transparent caps 5× (`50,000 FIRO`/tx, `100,000 FIRO`/block); updated Dev Fund address |
| **Lelantus Disabled** | `1,223,500` | Dec 2025 | Permanently closed legacy Lelantus pool (code removed in `v0.14.16.1`) |
| **Spark Names V2.1** | `1,329,000` | June 2026 | Set 15-year max duration, renewal carryover, and `OP_SPARKNAMEID` tagged fee outputs |
| **Spark V1 Single-Input Restriction** | `1,355,970` | Aug 2026 | Emergency security restriction (`v0.14.17.2`) limiting Spark V1 spends to 1 input |
| **Spark V2 (Chaum V2)** | `1,371,000` | Sept 2026 | Activated `TRANSACTION_SPARK_V2` (`v0.14.18.0`), restoring `1–100` multi-input Spark spends with hardened proofs; **no coin migration required** |

See [Key numbers](../reference/key-numbers.md) for the complete mainnet activation table.

## Step 1: Back up before every upgrade

Before touching binaries or restarting any wallet or node:

1. **Firo Core (`wallet.dat`):** Copy `wallet.dat` while `firod` / `firo-qt` is stopped—or run `firo-cli backupwallet "/path/to/backup/wallet-YYYYMMDD.dat"` while running—and store the copy off the host.
2. **HD wallets (Campfire, Campfire PWA, Electrum-FIRO):** Confirm your 12- or 24-word recovery phrase (and any BIP39 passphrase) is written down accurately and accessible offline.
3. **Masternode config:** Confirm you still have a backup of your `firo.conf` (especially `znodeblsprivkey`) and your local masternode registration details.

Never skip backups because an upgrade is labeled "minor" or "maintenance"—database schema updates or interrupted shutdowns can always happen.

## Step 2: Upgrade by role

```mermaid
flowchart TD
    A["1. Back up wallet.dat & seed phrases"] --> B["2. Download & GPG-verify new release"]
    B --> C["3. Stop firod / wallet cleanly"]
    C --> D["4. Replace binaries & start daemon"]
    D --> E["5. Verify block height, peers & ChainLocks"]
    E --> F{"Masternode?"}
    F -->|Yes| G["Check protx info & PoSe score"]
    F -->|No| H["Done"]
```

### Upgrading a standalone Firo Core node

1. Download the new release archive from `https://github.com/firoorg/firo/releases` and [verify its GPG signature and SHA-256 hash](../security/verify-downloads.md).
2. Stop the running daemon cleanly and wait until the process exits completely (do not use `kill -9`):

    === "Systemd (`firod.service`)"

        ```bash
        sudo systemctl stop firod
        ```

    === "Manual `firod`"

        ```bash
        firo-cli stop
        ```

3. Replace `firod`, `firo-cli`, and `firo-tx` (and `firo-qt` on desktops) with the verified binaries from the new release. If installed via `https://node.firo.one`, download and inspect the installer before running it with `sudo` (matching [Option 1](index.md#option-1-one-command-automated-linux-setup-firoone)):

    ```bash
    curl -fsSL https://node.firo.one -o firo-install.sh
    less firo-install.sh
    sudo bash firo-install.sh
    ```

    Once you trust and run the installer script, it verifies the Firo Core release archive by GPG and SHA-256, swaps `/usr/local/bin/` binaries atomically, keeps `/var/lib/firo/firo.conf` untouched, and restarts `firod.service` automatically.
4. Start the daemon again (when upgrading manually):

    === "Systemd (`firod.service`)"

        ```bash
        sudo systemctl start firod
        ```

    === "Manual `firod`"

        ```bash
        firod -daemon
        ```

### Upgrading a masternode

Masternodes must upgrade **before** the mandatory block height or protocol version bump takes effect; failing to participate in LLMQ DKG rounds adds a `+66%` PoSe penalty per missed DKG, and two missed DKGs result in a PoSe ban.

1. Follow the standalone node upgrade steps above on your masternode VPS (`stop` → replace binaries → `start`).
2. Keep your existing `znode=1` and `znodeblsprivkey=...` lines in `firo.conf` unchanged (never switch to the deprecated `-masternodeblsprivkey` name).
3. Wait for `znsync status` to reach `MASTERNODE_SYNC_FINISHED`.
4. Confirm your masternode is active and not penalized using `protx info <proTxHash>`: check that `state.PoSePenalty` is `0` and `state.PoSeBanHeight` is `-1`.
5. If your masternode was already PoSe-banned before you upgraded, revive it from your owner/operator wallet with `protx update_service` once the upgraded daemon is fully synced.

### Upgrading light and desktop wallets

- **Firo-Qt (`v0.14.18.2`):** Quit Firo-Qt cleanly via **File → Exit** (wait for the shutdown window to disappear), verify the new installer/archive, install over the old binaries, and reopen. Linux Flathub users can run `flatpak update org.firo.firo-qt`.
- **Campfire (`v2.7.5`):** Update through Google Play / Apple App Store on mobile, or download and verify the latest release from `https://github.com/firoorg/campfire/releases` on desktop/Android APK. Ensure Campfire is updated whenever Spark transaction rules change (for example, `v2.7.5` includes Spark V2 support).
- **Campfire PWA (`v0.1.22`):** Open the app and tap **Check for updates**. The app verifies the release signature and file hashes before switching versions.
- **Electrum-FIRO (`4.1.5.8`):** Download and verify the latest release from `https://github.com/firoorg/electrum-firo/releases`. Even though Electrum-FIRO is transparent-only, it must understand new Spark transaction types (such as type `9` and type `11`) to parse blocks and track transparent balances accurately.

## Step 3: Verify sync and ChainLocks after upgrading

After restarting `firod`, run four quick checks to confirm the node is running the new version and following the ChainLocked mainnet tip:

1. **Check version and peer protocol:**

    ```bash
    firo-cli getnetworkinfo
    ```

    Confirm `subversion` shows `/Firo:0.14.18.2/` (or your target release), `protocolversion` is `90031`, and `connections` is non-zero.

2. **Check chain height and tip hash:**

    ```bash
    firo-cli getblockchaininfo
    ```

    Compare `blocks` and `bestblockhash` against `https://explorer.firo.org/` (or `https://testexplorer.firo.org/` on testnet).

3. **Verify ChainLock finality on the tip block:**

    ```bash
    TIP=$(firo-cli getbestblockhash)
    firo-cli getblockheader "$TIP"
    ```

    Confirm `"chainlock": true` on the recent tip (a brand-new block may take a few seconds to receive its ChainLock signature; checking the previous block should reliably show `true`).

4. **Check masternode/quorum sync status:**

    ```bash
    firo-cli znsync status
    ```

    Confirm `IsSynced` is `true` and `AssetName` reports `MASTERNODE_SYNC_FINISHED`.

## Reindexing and interrupted reindex recovery (`v0.14.18.2`)

Occasionally a major upgrade or corrupted local database requires rebuilding the block index (`-reindex`) or chainstate (`-reindex-chainstate`).

!!! tip "Use `-reindex-chainstate` when block files are intact"
    If only the UTXO/chainstate database needs rebuilding and your `blk*.dat` files on disk are intact, `firod -reindex-chainstate` is faster than a full `-reindex`. Use full `firod -reindex` when block index metadata or a schema upgrade requires re-reading all `blk*.dat` files from disk.

Starting with Firo Core `v0.14.18.2`, interrupted reindexes are handled safely:

- If `firod` receives a shutdown signal or exits before all `blk*.dat` files and pending Spark batch proofs have been verified, it **does not clear** the internal reindexing flag or the Spark batch recovery marker.
- On the next startup, `firod` detects the unfinished state—and if Spark batch proof verification did not finish, logs that it is disabling `-batching` and forcing `-reindex` automatically—rather than treating a partially processed prefix as a completed sync.
- Remember to remove any manual `reindex=1` line you added to `firo.conf` once reindexing completes so the node does not restart a fresh reindex on every subsequent boot.

!!! warning "If your node stayed on the wrong side of a fork"
    If a node ran past a mandatory fork height on an outdated binary, upgrade to the latest release first. In many cases `firod` automatically reorganizes onto the valid ChainLocked chain; if the old fork diverged deeply or database state fails validation, restart once with `-reindex` (or `-reindex-chainstate`) after upgrading.

## Next steps

- [Verify downloads](../security/verify-downloads.md) — validate GPG signatures before installing any upgrade.
- [Run a Firo full node](index.md) — review installation, networking, and pruning settings.
- [Key numbers](../reference/key-numbers.md) — check all mainnet protocol parameters and activation heights.
- [What's changed](../reference/whats-changed.md) — catch up if you are upgrading from an older Zcoin or pre-Spark installation.

*[BIP39]: Bitcoin Improvement Proposal 39 (mnemonic seed phrases)
*[DAG]: directed acyclic graph
*[DKG]: Distributed Key Generation
*[GPG]: GNU Privacy Guard
*[HD]: hierarchical deterministic
*[LLMQ]: Long-Living Masternode Quorum
*[PoSe]: Proof of Service
*[PWA]: Progressive Web App
*[UTXO]: unspent transaction output
*[VPS]: virtual private server
