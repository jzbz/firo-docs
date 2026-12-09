---
description: "Practical guide to sending and receiving FIRO: all five address types (a..., 3/4..., sm1..., @sparkname, EXX...), Private vs Transparent balances, the Exchange address rule, 31-byte private memos, InstantSend and ChainLocks, and UTXO consolidation."
---

# Send and receive FIRO

!!! info "Applies to"
    **Firo Core `0.14.18.2`**, **Campfire `2.7.5`**, **Campfire PWA `0.1.22`**, and **Electrum-FIRO `4.1.5.8`** (Checked December 2026).

!!! abstract "In short"
    Firo uses five mainnet destination formats: **Spark addresses (`sm1...`)** and **Spark Names (`@name`)** for private transfers, **transparent addresses (`a...` / `3...` / `4...`)** for public compatibility, and **Exchange addresses (`EXX...`)** for compliant exchange deposits. Consensus forbids sending directly from Spark to an `EXX...` address—always unshield to your own transparent `a...` address first, wait `1` confirmation, and then forward to `EXX...`.

## Firo address types (mainnet)

| Type | Prefix / format | Length | Privacy | Typical use |
| --- | --- | --- | --- | --- |
| **Spark address** | `sm1...` (Bech32m) | `144` characters | **Private** (hides sender, receiver, amount) | Everyday private receiving between Spark wallets (Firo Core, Campfire, Campfire PWA) |
| **Spark Name** | `@name` (`1`–`20` chars: `0-9`, `a-z`, `-`, `.`) | Short, case-insensitive | **Private** (resolves on-chain to a Spark address) | Sharing a memorable private address aloud or in text |
| **Transparent P2PKH** | `a...` (occasionally `Z...`) | `34` characters | Public | Exchange withdrawals, mining payouts, masternode collateral/payouts, Rosen Bridge |
| **Transparent P2SH** | `3...` or `4...` | `34` characters | Public | Multi-signature and script-based transparent addresses |
| **Exchange address** | `EXX...` (`OP_EXCHANGEADDR`) | `36` characters | Public (enforced transparent origin) | Deposits to centralized exchanges requiring transparent provenance |

*(On testnet, prefixes are `st1...` for Spark, `T...` for P2PKH, `2...` for P2SH, and `EXT...` for Exchange addresses.)*

## Sending from Private (Spark) vs. Transparent balance

Before confirming a payment in Firo Core or Campfire, check which balance you are spending from:

```mermaid
flowchart LR
    T["Transparent Balance (a...)"] -->|"Mint (Make Private)"| S["Spark Balance (sm1...)"]
    S -->|"Private spend (hidden)"| S2["Recipient Spark (sm1... / @name)"]
    S -->|"Unshield (exit amount public)"| T2["Your own Transparent (a...)"]
    T2 -->|"1 conf + normal send"| EX["Exchange Address (EXX...)"]
    T -->|"Normal transparent send"| EX
```

- **Private (Spark) → Spark (`sm1...` / `@name`)**: Maximum privacy. Sender, recipient, amount, and optional memo are hidden on-chain. Up to `15` recipient outputs (plus `1` change output = `16` total shielded outputs) per transaction.
- **Private (Spark) → Transparent (`a...`)**: Unshields the specified amount publicly to the destination transparent address while keeping your Spark source private. Note the consensus transparent-exit cap: **`50,000 FIRO` per transaction** and **`100,000 FIRO` per block**.
- **Transparent → Spark (`sm1...`)**: Mints transparent coins into Spark. The input transparent address and minted amount are public on-chain, while the resulting Spark coin enters the private anonymity set.
- **Transparent → Transparent (`a...` / `3...` / `EXX...`)**: Fully public transaction, identical in visibility to Bitcoin.

## The Exchange address (`EXX...`) rule

Centralized exchanges that support Firo often assign deposit addresses starting with **`EXX...`**. At the consensus level, these addresses use the `OP_EXCHANGEADDR` (`0xe0`) script prefix, which instructs every Firo node to **reject** any transaction paying an `EXX...` output directly from:

- A **Spark spend** or **Spark mint**, or
- A **mining/masternode coinbase** transaction.

### How to deposit to an `EXX...` address from your Spark balance

1. Generate a fresh **transparent address (`a...`)** in your own wallet.
2. Send the exact amount you want to deposit (plus a small buffer for the second transaction's network fee) from your **Private (Spark)** balance to your own `a...` address.
3. Wait for **`1` confirmation** (~2.5 minutes, finalized by ChainLocks).
4. Send from your **Transparent** balance to the exchange's **`EXX...`** address.

This single-hop transparent transfer satisfies the protocol rule cleanly. See [Exchange addresses](../privacy/exchange-addresses.md) for more detail.

## Private encrypted memos (Spark only)

When sending to a **Spark address (`sm1...`)** or **Spark Name (`@name`)**—either via mint or Spark spend—you can attach a short **encrypted memo**:

- **Maximum length**: **`31` bytes** (roughly 31 ASCII characters; multi-byte UTF-8 characters or emojis take more bytes).
- **Privacy**: Encrypted with the recipient's key using ChaCha20-Poly1305 AEAD and fixed-padded on-chain so outside observers cannot even see whether a memo was included or how long it is.
- **Transparent outputs do not support Spark memos.** Never rely on memos when sending to transparent `a...` or `EXX...` addresses.

## Confirmations, InstantSend, and ChainLocks

| Status | Typical wait | What it means |
| --- | --- | --- |
| **Broadcast + InstantSend lock (`ISLOCK`)** | A few seconds (0 confs) | A 50-masternode quorum (`llmq_50_60`) locked the inputs (including Spark linking tags) against double-spends. |
| **1 confirmation + ChainLock (`CLSIG`)** | ~2.5 minutes | Included in a mined block and finalized by a 400-masternode quorum (`llmq_400_60`). Reorgs past a ChainLocked block are rejected by consensus. Your received transparent or Spark coins are now spendable (provided the Spark anonymity set holds at least 2 coins). |
| **100 confirmations (`COINBASE_MATURITY`)** | ~4 hours 10 minutes | Required **only** for newly mined coinbase rewards (miner and masternode payouts) before they can be spent. |

Exchanges may still display a higher internal confirmation requirement (such as 6 or 10 blocks) based on their own deposit policy, even though Firo blocks reach protocol finality after 1 ChainLocked block.

## Consolidating transparent UTXOs

Every time you receive a transparent payout (mining rewards, masternode payouts, or small transfers), your wallet stores a separate unspent output (UTXO). Spending hundreds of small transparent UTXOs in one transaction—or trying to automint them all at once—can hit Firo Core's **`250 KB`** standard transaction size limit.

- **In Firo Core GUI**: Open **File > Consolidate outputs...**, pick the transparent address with many small outputs, and run a consolidation batch back to the same address.
- **In `firo-cli`**: Preview with `firo-cli consolidateaddress "<address>"`, then execute with `firo-cli consolidateaddress "<address>" false`.
- **Safety**: Consolidation excludes known `1,000 FIRO` masternode collateral outputs automatically even if unlocked.
- **Privacy reminder**: Only consolidate UTXOs that already share the same transparent address (or that you do not mind linking together on-chain). Avoid combining unrelated transparent addresses if you want to keep their histories separate; instead, mint them separately into Spark.

## Checklist before clicking Send

1. Confirm the **address prefix** matches your intent (`sm1...` or `@name` for private, `a...` for transparent, `EXX...` for exchange deposits from transparent).
2. Double-check the **first 6 and last 6 characters** after pasting an address to catch clipboard-hijacking malware.
3. For large or first-time recipients, send a small **test payment** first and confirm receipt before sending the full amount.

## Next steps

- [Use Spark](../privacy/use-spark.md): learn Spark privacy mechanics and good habits.
- [Spark Names](../privacy/spark-names.md): register and manage your own `@name`.
- [Exchange addresses](../privacy/exchange-addresses.md): full explanation of `EXX...` provenance rules.
- [Troubleshooting](troubleshooting.md): resolve rejected Exchange sends, `250 KB` size errors, and sync issues.

*[AEAD]: Authenticated Encryption with Associated Data
*[ASCII]: American Standard Code for Information Interchange
*[CLSIG]: ChainLock signature
*[GUI]: graphical user interface
*[ISLOCK]: InstantSend lock
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[PWA]: progressive web app
*[UTF-8]: Unicode Transformation Format - 8-bit
*[UTXO]: unspent transaction output
*[UTXOs]: unspent transaction outputs
