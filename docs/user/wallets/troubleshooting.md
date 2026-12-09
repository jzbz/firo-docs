---
description: "Troubleshooting Firo wallets and nodes: sync stalls and reindex resume in v0.14.18.2, Campfire cache resets after dual-wallet seed use, rejected Exchange address sends from Spark, Spark V2 vs single-input errors, -zapwalletmints, -prune with txindex=1, and missing funds after restore."
---

# Wallet troubleshooting

!!! info "Applies to"
    **Firo Core `0.14.18.2`**, **Campfire `2.7.5`**, **Campfire PWA `0.1.22`**, and **Electrum-FIRO `4.1.5.8`** (Checked December 2026).

!!! abstract "In short"
    Most Firo wallet issues fall into seven predictable causes: running an outdated client from before Spark V2 (block `1,371,000`), interrupted reindexes, using the same Spark seed in two wallets simultaneously, sending directly from Spark to an `EXX...` Exchange address, enabling `-prune` without setting `txindex=0`, hitting the `250 KB` transparent UTXO limit, or restoring with a `-wcdate` set too late.

---

## Sync stalls, interrupted reindexes, or old client versions

### Node stuck at an old block height (e.g., before block `1,371,000`)

**Cause**: Firo activated **Spark V2 (Chaum V2)** at mainnet block `1,371,000` (September 2026). Nodes running Firo Core older than `0.14.18.0` reject valid Spark V2 blocks and stall or fork off the network.

**Fix**:

1. Upgrade to **Firo Core `0.14.18.2`** (verified from [github.com/firoorg/firo/releases](https://github.com/firoorg/firo/releases) or Flathub `org.firo.firo-qt`).
2. Restart the node. If your local database previously indexed an invalid fork, launch once with `-reindex` (or `-reindex-chainstate`).

### Reindex was interrupted and restarts automatically (`v0.14.18.2`)

**Symptom**: After closing Firo Core or losing power mid-reindex, starting Firo Core logs:

> `Previous run did not finish Spark batch verification, disabling -batching and forcing -reindex for this run`

**Cause**: In Firo Core `0.14.18.2`, if a reindex is interrupted before finishing Spark batch verification and clearing the recovery marker, the node intentionally refuses to treat the partial database as valid and automatically resumes `-reindex` (with `-batching` disabled for safety) on the next launch.

**Fix**: Let the automatic reindex run to completion without killing the process. Once all block files are verified and the tip syncs, subsequent restarts will be fast and normal.

---

## Wrong or stuck balance after using one seed in two wallets

**Symptom**: Campfire or Campfire PWA shows a wrong balance, pending transaction that never confirms, or fails when broadcasting a Spark spend after the same 24-word seed was also opened in Firo Core or on another device.

**Cause**: Spark wallets maintain local caches of coin sets, diversifiers, and linking tags. Spending from one wallet invalidates the local state cached by the other.

**Fix**:

1. **Shut down or remove the wallet from the second device/app** so only **one** wallet actively uses that Spark seed.
2. **In Campfire (`2.7.5`)**: Open the affected Firo wallet's **Settings** and trigger a **Rescan / Clear cache** (or remove the wallet after confirming your 24-word paper backup and restore it cleanly from the seed) so Campfire re-fetches Spark coin sets fresh from ElectrumX.
3. **In Firo Core (`0.14.18.2`)**: Close Firo Core and restart once with `-zapwalletmints` (see below) to rebuild Spark mint state from the local blockchain.
4. Going forward, use a **different seed phrase** on each device and send FIRO between them.

---

## Sending to an Exchange address (`EXX...`) is rejected

**Symptom**: Firo Core or Campfire refuses to build or broadcast a payment to an `EXX...` address, or returns a consensus rejection when using `spendspark`.

**Cause**: Firo consensus **forbids** paying an `OP_EXCHANGEADDR` (`EXX...`) output directly from a Spark spend, a Spark mint, or a mining/masternode coinbase output.

**Fix**:

1. Copy a **transparent address (`a...`)** from your own wallet.
2. Send the desired amount (plus a tiny extra buffer for the second fee) from your **Private (Spark)** balance to your own `a...` address.
3. Wait for **`1` confirmation** (~2.5 minutes).
4. Send from your **Transparent** balance to the exchange's `EXX...` address.

See [Exchange addresses](../privacy/exchange-addresses.md).

---

## Spark spend errors: single-input limit, `spendsparksplit`, and Spark V2

**Symptom**: An older wallet complains that a Spark spend cannot combine multiple coins, or you see references to `spendsparksplit`.

**Background**: Between mainnet blocks `1,355,970` (August 2026, `v0.14.17.2`) and `1,370,999`, Spark V1 was temporarily restricted to single-input spends as a security precaution, and Firo Core added a temporary `spendsparksplit` RPC helper to split payments across single-input transactions.

**Current status**: **Spark V2** activated at mainnet block `1,371,000` (September 2026) and fully restored multi-input Spark spends (`1`–`100` inputs per transaction) with **no coin migration required**.

**Fix**:

- Upgrade Firo Core to **`0.14.18.2`** and Campfire to **`2.7.5`** (or reload Campfire PWA `0.1.22`).
- Use normal **Send** / `spendspark`; you do not need `spendsparksplit` once synced past block `1,371,000`.
- Remember also that unshielding from Spark to transparent addresses is capped by consensus at **`50,000 FIRO` per transaction** and **`100,000 FIRO` per block**. Split larger unshields across multiple transactions/blocks.

---

## Rebuilding Spark wallet state with `-zapwalletmints`

**Symptom**: Firo Core displays incorrect Spark balances, stuck unconfirmed Spark mints, or missing Spark transactions after restoring an old `wallet.dat` or recovering from a crash.

**Fix**:

1. Stop Firo Core cleanly and make a safety copy of `wallet.dat` first.
2. Launch Firo Core once with `-zapwalletmints`:

   ```bash
   firo-qt -zapwalletmints
   # or headless:
   firod -daemon -zapwalletmints
   ```

3. Note that `-zapwalletmints` automatically implies `-reindex=1` and clears cached mint/transaction entries in `wallet.dat` so Firo Core recovers every valid transparent and Spark output directly from the blockchain.
4. Remove `-zapwalletmints` on subsequent launches (never leave it permanently in `firo.conf`).

---

## `-prune` fails at startup (`txindex=1` conflict)

**Symptom**: Adding `prune=2000` (or launching with `-prune=...`) fails immediately with a configuration error complaining about `txindex`.

**Cause**: Unlike Bitcoin Core, Firo Core enables **`txindex=1` by default** (required for masternodes, explorers, and ElectrumX). Transaction indexing and pruning are mutually exclusive.

**Fix**:

1. Set **both** options in `firo.conf`:

   ```ini
   txindex=0
   prune=2000
   ```

2. If your node already synced previously with `txindex=1`, run once with `-reindex-chainstate` (or start with a fresh data directory while keeping your `wallet.dat` backed up):

   ```bash
   firod -daemon -txindex=0 -prune=2000 -reindex-chainstate
   ```

3. Remember: a pruned node cannot operate as a masternode (`-znode=1` requires `txindex=1`) or serve an ElectrumX-Firo backend, and switching back to unpruned later requires a full `-reindex` that re-downloads the entire chain.

---

## "Transaction is too large (size limit: 250Kb)"

**Symptom**: Spending or autominting transparent funds (often after many small mining or masternode payouts) fails with:

> `Transaction is too large (size limit: 250Kb). Select fewer inputs. If many inputs belong to one transparent address, use File > Consolidate outputs in the GUI or the consolidateaddress RPC, then retry after confirmation.`

**Fix**:

- **GUI (`firo-qt`)**: Use **File > Consolidate outputs...** on the affected transparent address, wait for `1` confirmation, and repeat if needed before minting or sending.
- **CLI (`firo-cli`)**: Run `firo-cli consolidateaddress "<address>"` to preview, then `firo-cli consolidateaddress "<address>" false` (with the wallet unlocked) to consolidate one batch at a time.

---

## Missing funds after restoring a wallet

Check these five causes in order:

1. **Wrong wallet app for Spark funds**: **Electrum-FIRO** (`4.1.5.8`) and **FiroDEX** (`0.9.7+0`) are **transparent-only** and cannot see Spark balances. Restore your 24-word BIP39 seed in **Campfire** (`2.7.5`) or **Firo Core** (`0.14.18.2`) to access Spark coins.
2. **`-wcdate` set too late in Firo Core**: If you restored using `-wcdate=YYYY-MM-DD` with a date *after* your earliest deposits, Firo Core skipped scanning those earlier blocks. Restart with `-rescan` (or an earlier `-wcdate`) to scan further back.
3. **Wallet still syncing**: Neither transparent nor Spark funds appear until the node (or ElectrumX client) finishes scanning up to the block height containing your transactions. Check that sync is at 100%.
4. **Optional BIP39 passphrase mismatch or word typo**: A single extra space or wrong capitalization in a BIP39 passphrase derives a completely different, empty wallet. Verify your 24 words and whether a passphrase was set when the wallet was originally created.
5. **Address gap limit on transparent addresses**: If you generated more than 20 unused transparent addresses in a row before receiving funds on a later index, a light wallet may stop scanning before reaching that index. Increase the gap limit in Electrum-FIRO or generate additional receiving addresses / rescan in Firo Core.
6. **Legacy privacy pools (Zerocoin / Sigma / Lelantus)**: Zerocoin, Sigma, and Lelantus have been permanently retired and disabled at consensus (Lelantus was disabled at block `1,223,500` and stripped in `v0.14.16.1`). Unconverted legacy privacy coins from those retired pools are no longer spendable. See [What changed](../reference/whats-changed.md).

## Next steps

- [Back up and restore your wallet](back-up-and-restore.md): safe recovery procedures before attempting rescans or resets.
- [Upgrades and hard forks](../run/upgrades.md): stay on the latest consensus release.
- [FAQ](../reference/faq.md): answers to common questions about Firo, Spark, and masternodes.
- [Reference and community](../reference/index.md): how to ask for help safely in official public channels (never share your seed phrase).

*[BIP39]: Bitcoin Improvement Proposal 39
*[CLI]: command-line interface
*[FAQ]: frequently asked questions
*[GUI]: graphical user interface
*[PWA]: progressive web app
*[RPC]: remote procedure call
*[UTXO]: unspent transaction output
