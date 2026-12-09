---
description: Frequently asked questions about Firo — Spark privacy, Exchange addresses, tail emission, ChainLocks vs InstantSend, Electrum-FIRO, legacy pools, Spark V2, masternodes, and GPU mining.
---

# Frequently asked questions

!!! abstract "In short"
    Answers to the most common questions about using Firo, verified directly against Firo Core `v0.14.18.2` and current ecosystem software.

!!! info "Applies to"
    Firo Core `v0.14.18.2`, Campfire `v2.7.5`, Campfire PWA `v0.1.22`, Electrum-FIRO `4.1.5.8`, and Firominer `v1.6.0` (Checked December 2026).

## Privacy and addresses

### What is the difference between Spark and transparent addresses?

Firo has three mainnet address formats, each with a distinct role:

| Format | Prefix | Privacy | Typical use |
|---|---|---|---|
| **Spark** | `sm1...` (144 chars, Bech32m) | Shielded (sender, recipient, amount, and 31-byte memo hidden) | Default private payments, holdings, and [Spark Names](../privacy/spark-names.md) |
| **Transparent** | `a...` (P2PKH) or `3...`/`4...` (P2SH) | Public (addresses and amounts visible on-chain) | Masternode collateral, hardware wallets, Rosen Bridge (`rsFIRO`), and transparent intermediaries |
| **Exchange** | `EXX...` (Base58, `OP_EXCHANGEADDR`) | Public and consensus-restricted | Exchange deposit addresses requiring transparent origin |

See [How Spark privacy works](../privacy/index.md) and [Send and receive](../wallets/send-and-receive.md) for practical workflows.

### Why can't Spark send directly to an `EXX...` Exchange address?

Exchange addresses (`EXX...`, activated at mainnet block `819,300`) use a dedicated 26-byte script (`OP_EXCHANGEADDR` + P2PKH). Firo consensus **forbids coinbase outputs and any Spark transaction (both Mint and Spend) from paying an `EXX...` output directly**.

This gives exchanges a protocol-enforced guarantee that incoming deposits come from a regular transparent transaction rather than directly from a shielded pool. To deposit shielded FIRO to an `EXX...` address, use a two-step flow:

1. Unshield from your Spark balance to your own regular transparent address (`a...`).
2. Send from that transparent address (`a...`) to the exchange's `EXX...` deposit address.

Single-hop transparent provenance (`Spark → a... → EXX...`) is valid at the consensus level. See [Exchange addresses](../privacy/exchange-addresses.md) for details.

### Can legacy Zerocoin, Sigma, or Lelantus coins still be spent or recovered?

**No.** Every legacy privacy pool before Spark has been permanently closed at the consensus level and its spending code has been removed from Firo Core:

- **Zerocoin:** Disabled at mainnet block `157,000`.
- **Sigma:** Closed at mainnet block `1,104,500`; code stripped in Firo Core `v0.14.15.0`.
- **Lelantus:** Disabled at mainnet block `1,223,500`; code stripped in Firo Core `v0.14.16.1`.

No legitimate software update, developer, or website can spend or recover coins left in Zerocoin, Sigma, or Lelantus. Treat anyone offering a "legacy privacy coin recovery service" as a scam.

### Why was Spark V1 restricted and upgraded to Spark V2?

In August 2026, a security issue was identified affecting multi-input Spark V1 (`TRANSACTION_SPARK = 9`) Chaum-Pedersen proofs. Firo Core `v0.14.17.2` deployed an immediate mitigation at mainnet block `1,355,970` that restricted Spark V1 spends to **single-input** transactions, neutralizing the issue while the full protocol fix was finalized.

In September 2026, Firo Core `v0.14.18.0` activated **Spark V2 / Chaum V2** (`TRANSACTION_SPARK_V2 = 11`) at mainnet block `1,371,000`. Spark V2 restored multi-input spends (`1–100` inputs per transaction) and hardened verification with per-input Chaum V2 proofs, bound cover-set hashes, canonical ordering, `extension_commitment`, and duplicate mint rejection.

**Existing Spark coins did not require any migration**—coins minted before block `1,371,000` remain spendable under Spark V2 rules once your wallet is updated to Firo Core `v0.14.18.x`, Campfire `v2.7.5`, or Campfire PWA `v0.1.22`.

## Supply, consensus, and confirmations

### Does Firo have a 21 million hard supply cap?

**No.** Although Firo originally inherited a 21 million supply schedule (and `MAX_MONEY = 21,000,000 * COIN` remains in Firo Core strictly as a per-output/per-transaction sanity bound), Firo's **Stage 4 tokenomics** upgrade (activated at mainnet block `958,655` in September 2024) replaced the hard cap with a permanent **tail emission of `1 FIRO` per block**:

- Blocks `958,655`–`1,798,654` (`840,000` blocks, ~4 years): subsidy remains **`6.25 FIRO`** per block.
- Block `1,798,655` onward: permanent tail emission of **`1 FIRO`** per block (~`210,240 FIRO`/year at 2.5-minute block spacing).
- Block reward split (both during `6.25 FIRO` and `1 FIRO` tail emission): **70% Masternodes**, **5% Miners** (plus transaction fees), **15% Development Fund**, and **10% Community Fund**.

See [Supply and issuance](../start/supply-and-issuance.md) for the complete emission schedule and historical supply adjustments.

### What is the difference between 1-confirmation ChainLocks and InstantSend?

Both rely on deterministic masternode quorums (LLMQs), but they protect different stages of a transaction's lifecycle:

- **InstantSend (0-confirmation protection):** A 50-member quorum (`llmq_50_60`, threshold `30`) locks a transaction's inputs within seconds of broadcast—covering **both transparent inputs and Spark linking tags**. Once locked, conflicting double-spend transactions are rejected by honest nodes and miners.
- **ChainLocks (1-confirmation finality):** A 400-member quorum (`llmq_400_60`, threshold `240`) signs the first valid block it sees at each height with a `CLSIG` message. Once a block is ChainLocked, no competing chain can reorganize past it, even against a majority Proof-of-Work hashpower attack.

In practice, InstantSend makes unconfirmed payments resistant to double-spends within seconds, and ChainLocks gives confirmed blocks single-confirmation finality (~2.5 minutes on average).

## Wallets and tools

### Why doesn't Electrum-FIRO support Spark?

Electrum-FIRO (`4.1.5.8`) is a Python/PyQt5 thin client derived from Electrum. It implements parsing for Spark transaction types (`9` and `11`) so it can track transparent inputs/outputs and stay in sync with the chain, but it does **not** embed `libsparkmobile` for Spark zero-knowledge proof generation, shielded coin scanning, or Spark Names.

- Use **Electrum-FIRO** when you specifically want a lightweight **transparent-only** wallet or **Trezor/Ledger** hardware wallet support.
- Use **[Campfire](../wallets/campfire.md)** (`v2.7.5`), **Campfire PWA** (`v0.1.22`), or **[Firo Core](../wallets/firo-core.md)** (`v0.14.18.2`) for full Spark V2 and Spark Names support.

### Can Spark addresses be used with Rosen Bridge (`rsFIRO`)?

No. Bridging between native FIRO and wrapped `rsFIRO` on Ethereum (`0x2744ea5ac9b11cb5e3cd63d3a88e858336aeddc2`) or BNB Chain (`0x13cdb5f7f398f6af2cc3b34eb04476af3488853f`) requires a standard **transparent P2PKH (`a...`) address**. Both Spark (`sm1...`) and Exchange (`EXX...`) addresses are rejected by the bridge. See [Trading and bridges](../trading/index.md).

## Masternodes and mining

### How much collateral does a masternode need, and what is PoSe?

A deterministic masternode requires locking exactly **`1,000 FIRO`** in a single transparent UTXO with at least **`15` confirmations** on mainnet. Your collateral stays in your own cold or local wallet; the VPS only holds the BLS12-381 operator key (`-znodeblsprivkey`) and cannot spend your collateral.

**PoSe (Proof of Service)** scores masternode uptime and LLMQ participation:

- Failing to participate validly in a mined LLMQ DKG round adds a **`+66%`** penalty toward the ban threshold (`max(100, totalMNs)`), meaning **two missed DKGs result in a PoSe ban**.
- While not banned, penalty scores decay by **`-1` per block**.
- A PoSe-banned masternode stops earning rewards until you fix the server and submit `protx update_service` (`ProUpServTx`) to revive it.

See [Run a masternode](../masternodes/run-a-masternode.md) for setup and maintenance details.

### Can 8 GB GPUs still mine Firo after the DAG clamp?

**Yes—indefinitely.** Firo uses **FiroPoW** (a ProgPoW 0.9.4 variant with `1,300`-block epochs and an initial DAG of `1.5 GiB` growing by `8 MiB` per epoch). Without intervention, the DAG would eventually have exceeded 8 GB GPU VRAM.

At mainnet block `1,205,100` (November 2025), Firo activated **DAG clamping**, capping the epoch growth at `nTerminalPPEpoch = 650` (down from `nMaxPPEpoch = 926`). This fixes the maximum DAG size at **`6,736 MiB` (~`6.58 GiB` / `7.06 GB`)**, leaving comfortable headroom for 8 GB GPUs indefinitely. Mine with [Firominer](../mining/firominer.md) (`v1.6.0`), using the `cuda12.9-opencl` build for NVIDIA GPUs or `opencl` for AMD GPUs.

## Next steps

- [Glossary](glossary.md) — look up technical terms mentioned in this FAQ.
- [Key numbers](key-numbers.md) — check exact consensus constants, limits, and activation heights.
- [What's changed](whats-changed.md) — review historical transitions from Zcoin, MTP, and legacy privacy protocols.
- [Choose a wallet](../wallets/index.md) — compare Firo Core, Campfire, Campfire PWA, Electrum-FIRO, and FiroDEX.

*[DAG]: directed acyclic graph
*[DKG]: Distributed Key Generation
*[LLMQ]: Long-Living Masternode Quorum
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[PoSe]: Proof of Service
*[PWA]: Progressive Web App
*[UTXO]: unspent transaction output
*[VPS]: virtual private server
*[VRAM]: video random-access memory
