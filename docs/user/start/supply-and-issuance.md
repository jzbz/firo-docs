---
description: "Complete guide to Firo tokenomics: historical Stage 1 through Stage 4.1 emission eras, 70/5/15/10 reward split, permanent 1 FIRO tail emission at block 1,798,655, uncapped supply, and gettotalsupply accounting."
---

# Supply and issuance

!!! info "Applies to"
    Firo mainnet consensus rules verified in **Firo Core `0.14.18.2`** (Checked December 2026).

!!! abstract "In short"
    Firo currently issues **`6.25 FIRO` per block** (every ~2.5 minutes) through block `1,798,654`, split `70%` to masternodes, `5%` to miners (plus transaction fees), `15%` to the Development Fund, and `10%` to the Community Fund. At block **`1,798,655`**, issuance switches permanently to a **`1 FIRO` per block tail emission**, making Firo's total supply **uncapped** with a low, steadily declining annual inflation rate.

## Units and supply cap

The base unit is **`1 FIRO`**, divisible to 8 decimal places (`10^-8 FIRO`, or `100,000,000` satoshis per FIRO).

Unlike Bitcoin's hard cap of 21 million coins, **Firo has no maximum total supply**. Following the Stage 4 tokenomics upgrade (activated in September 2024 after a community vote), Firo adopted a permanent `1 FIRO` per block tail emission so masternodes, miners, and ongoing protocol development retain predictable block-level security incentives indefinitely.

!!! note "Why `MAX_MONEY` still equals `21,000,000 FIRO` in source code"
    In Firo Core's codebase, the constant `MAX_MONEY` remains `21,000,000 * COIN`. This constant is **not** a total supply cap—it is only a per-output and per-transaction sanity bound inherited from Bitcoin Core to prevent integer overflow during transaction validation. Total supply grows past 21 million over time via tail emission.

## Emission schedule across eras

Firo's block subsidy has evolved across several governance and consensus stages, verified directly against `GetBlockSubsidyWithMTPFlag` and `GetMasternodePayment` in Firo Core:

| Era | Mainnet blocks | Approx. activation | Block time | Block subsidy | Reward split (MN / Miner / Dev / Community) |
| --- | --- | --- | --- | --- | --- |
| Genesis | `0` | Oct 2014 (timestamp) | — | `0 FIRO` | None |
| Stage 1a (Pre-MTP) | `1`–`117,563` | Sep 2016 | 10 min | `50 FIRO` | Founders' reward era; Znodes introduced at `30%`, remainder to miners |
| Stage 1b (MTP 5-min) | `117,564`–`302,437` | Dec 2018 | 5 min (from `118,600`) | `25 FIRO` | `30%` Znodes, Founders' reward until first halving, remainder to miners |
| Stage 2 (First halving) | `302,438`–`486,220` | Sep 2020 | 5 min | `12.5 FIRO` | `35%` MN / `50%` Miner / `15%` Dev / `0%` Community |
| Stage 3 (2.5-min blocks) | `486,221`–`958,654` | Jun 16, 2022 | 2.5 min | `6.25 FIRO` | `50%` MN / `25%` Miner / `15%` Dev / `10%` Community |
| Stage 4 (Tokenomics) | `958,655`–`1,205,099` | Sep 2024 | 2.5 min | `6.25 FIRO` | `70%` MN / `5%` Miner / `15%` Dev / `10%` Community |
| Stage 4.1 (Current) | `1,205,100`–`1,798,654` | Nov 2025 | 2.5 min | `6.25 FIRO` | `70%` MN / `5%` Miner / `15%` Dev (new addr) / `10%` Community (+ Spark Name fees) |
| **Tail Emission** | **`1,798,655+`** | ~Late 2028 | 2.5 min | **`1 FIRO`** | `70%` MN / `5%` Miner / `15%` Dev / `10%` Community |

### How Stage 4 and tail emission work

When Stage 4 activated at mainnet block `958,655` (the scheduled second halving height), the protocol intentionally kept the block subsidy at `6.25 FIRO` for one final 4-year cycle of `840,000` blocks (`958,655` through `1,798,654`), rather than halving to `3.125 FIRO`. At block `1,798,655` (`958,655 + 840,000`), the subsidy steps directly down to **`1 FIRO` per block forever**.

At a 2.5-minute block target (`576` blocks/day, `210,240` blocks/year):

- **Current issuance (Stage 4.1)**: `6.25 FIRO × 210,240 ≈ 1,314,000 FIRO` per year (`3,600 FIRO`/day).
- **Tail emission issuance (from block `1,798,655`)**: `1 FIRO × 210,240 = 210,240 FIRO` per year (`576 FIRO`/day), representing well under `1%` annual supply growth once circulating supply exceeds `21,000,000 FIRO`, and declining asymptotically toward `0%` over time.

## Current reward distribution (Stage 4.1)

Every block's coinbase transaction enforces four mandatory payouts:

| Share | Percentage | Per block (`6.25 FIRO`) | Tail emission (`1 FIRO`) | Mainnet destination |
| --- | --- | --- | --- | --- |
| **Masternodes** | `70%` | `4.375 FIRO` | `0.70 FIRO` | Next eligible deterministic masternode's payout address |
| **Miners** | `5%` | `0.3125 FIRO` | `0.05 FIRO` | Block finder's coinbase address (plus `100%` of tx fees) |
| **Development Fund** | `15%` | `0.9375 FIRO` | `0.15 FIRO` | `a7GJ9bYfbZqvXmEmxzxZyZYtUTQmzckpjG` |
| **Community Fund** | `10%` | `0.625 FIRO` | `0.10 FIRO` | `aFA2TbqG9cnhhzX5Yny2pBJRK5EaEqLCH7` |

### On-chain fund addresses and Spark Name fees

- **Development Fund**: Funds core protocol engineering, security audits, wallet maintenance, and infrastructure. The mainnet address rotated from `aLgRaYSFk6iVw2FqY1oei8Tdn2aTsGPVmP` (Stage 3 / Stage 4) to `a7GJ9bYfbZqvXmEmxzxZyZYtUTQmzckpjG` at Stage 4.1 (block `1,205,100`).
- **Community Fund**: Governed by the community committee to fund ecosystem grants, marketing, integrations, and community initiatives at `aFA2TbqG9cnhhzX5Yny2pBJRK5EaEqLCH7`. Since Stage 4.1 (block `1,205,100`), all **Spark Name registration and renewal fees** (`1` to `1,000 FIRO` per year depending on name length) are also paid directly to this Community Fund address rather than burned.

## Historical supply adjustments (`gettotalsupply`)

You can query the exact circulating supply from any synced Firo Core node with `firo-cli gettotalsupply`.

Simply summing every block's coinbase subsidy from block 1 to the current tip overstates or understates historical reality because of three well-documented events from the early Zcoin era. Firo Core's `gettotalsupply` RPC applies three explicit historical adjustments to report the accurate effective supply:

1. **Zerocoin forge imbalance (`-498,397 FIRO`)**: Subtracts the historical Zerocoin supply accounting discrepancy caused by the 2017 Zerocoin exploit and subsequent burns/remediations.
2. **CVE-2018-17144 inflation accounting (`+320,841.99803185 FIRO`)**: Adds coins created via the 2018 Bitcoin Core duplicate-input bug before patching.
3. **Unrecoverable burn (`-168,101.68037465 FIRO`)**: Subtracts provably unrecoverable burned coins.

Because Firo Core's consensus ledger enforces these adjustments in the `gettotalsupply` calculation, block explorers such as [explorer.firo.org](https://explorer.firo.org/) and node operators derive identical supply totals directly from chain state without trusting an external database.

## Next steps

- [Life of a transaction and a block](life-of-a-block.md): see how coinbase payouts and ChainLocks finalize every block.
- [Masternodes](../masternodes/index.md): learn how masternodes compete for the 70% block reward share.
- [Mining FIRO](../mining/index.md): understand FiroPoW GPU mining under the 5% + fees structure.
- [Key numbers](../reference/key-numbers.md): quick-reference table of every consensus parameter and activation height.

*[MN]: masternode
*[MTP]: Merkle Tree Proof
*[RPC]: remote procedure call
