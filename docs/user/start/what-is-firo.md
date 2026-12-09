---
description: "Plain-language overview of Firo: Spark zero-knowledge privacy, Spark Names, deterministic masternodes with ChainLocks and InstantSend, FiroPoW GPU mining, and how Firo compares to Bitcoin."
---

# What is Firo?

!!! abstract "In short"
    Firo (ticker: `FIRO`) is a proof-of-work cryptocurrency built for private, fast, and final digital cash. It combines **Spark** zero-knowledge privacy, **Spark Names** for human-readable private addresses, **FiroPoW** GPU mining, and a **deterministic masternode** layer that provides near-instant transaction locks (InstantSend) and 1-block finality against 51% attacks (ChainLocks).

## Four pillars of Firo

### 1. Spark privacy

On transparent blockchains like Bitcoin, anyone with a block explorer can trace every coin's history, check address balances, and link senders to recipients. Firo supports transparent addresses for compatibility with exchanges and hardware wallets, while placing everyday transactions on **Spark**, its native zero-knowledge privacy protocol.

When coins move into Spark (minting), their link to prior transparent history is severed. Subsequent Spark-to-Spark transfers hide the sender, the recipient, and the amount on-chain using zero-knowledge proofs (Grootle proofs and Bulletproofs+), while preserving full cryptographic verification that no extra FIRO was created. Spark V2 (activated at block `1,371,000` in September 2026) supports multi-input private spends of up to 100 inputs and 16 outputs per transaction with encrypted 31-byte memos.

### 2. Spark Names

Standard Spark addresses (`sm1...`) are 144 characters long—safe for QR codes and copy-paste, but inconvenient to share aloud or type by hand. **Spark Names** let users register short, case-insensitive identifiers (1–20 characters, such as `@alice` or `shop.firo`) directly on-chain. Wallets resolve a Spark Name to its underlying Spark address automatically, keeping payments private while remaining human-readable. Registration and renewal fees flow directly to the on-chain Community Fund.

### 3. Deterministic masternodes, InstantSend, and ChainLocks

Firo runs a second-tier network of **deterministic masternodes** (also historically called Znodes). Each masternode locks an exact `1,000 FIRO` collateral output on-chain and runs an always-online server participating in Long-Living Masternode Quorums (LLMQs) using BLS12-381 threshold signatures.

These quorums deliver two security features on top of proof-of-work:

- **InstantSend (`llmq_50_60`)**: A 50-masternode quorum signs a lock on a transaction's inputs—including Spark linking tags—within seconds of broadcast, making 0-confirmation payments resistant to double-spending.
- **ChainLocks (`llmq_400_60`)**: A 400-masternode quorum signs the first valid block seen at each height, locking it against deeper reorganizations. Even an attacker with a majority of mining hash rate cannot rewrite ChainLocked blocks.

### 4. FiroPoW GPU mining

Firo uses **FiroPoW** (based on ProgPoW 0.9.4), a memory-hard proof-of-work algorithm designed to run efficiently on commodity graphics cards (GPUs) while resisting specialized ASIC hardware. FiroPoW changes its randomized compute sequence on every block (`period_length = 1`) and uses a directed acyclic graph (DAG) that grows over time. To keep standard 8 GB GPUs viable long term, DAG growth was permanently clamped at `6,736 MiB` (~`6.58 GiB` / `7.06 GB`) at block `1,205,100` in November 2025.

## How the pieces fit together

```mermaid
flowchart TD
    User["User Wallet (Firo Core / Campfire)"] -->|"Dandelion++ relay"| Net["P2P Network"]
    Net -->|"Tx inputs & Spark tags"| IS["InstantSend Quorum (llmq_50_60)"]
    IS -->|"0-conf lock"| Net
    Net -->|"Pending txs"| Miner["FiroPoW GPU Miners"]
    Miner -->|"New block (~2.5 min)"| CL["ChainLock Quorum (llmq_400_60)"]
    CL -->|"1-block finality (CLSIG)"| Chain["Finalized Blockchain"]
    Chain -->|"70% MN / 5% Miner / 15% Dev / 10% Community"| Payout["Block Subsidy Payout"]
```

## Firo vs. Bitcoin

Firo descends from the Bitcoin Core codebase and shares the UTXO model, P2PKH/P2SH scripts, and BIP39/BIP44 key derivation, while diverging significantly in privacy, finality, mining, and tokenomics.

| Feature | Bitcoin | Firo |
| --- | --- | --- |
| Default privacy | Transparent ledger | Native zero-knowledge privacy (**Spark V2**) + Dandelion++ network relay |
| Human-readable addresses | None at protocol level | On-chain **Spark Names** (`@name`) |
| Block time target | ~10 minutes | **2.5 minutes** (`150` seconds) |
| Finality | Probabilistic (6+ blocks common) | **InstantSend** (seconds, 0-conf) + **ChainLocks** (1-block finality) |
| Mining algorithm | SHA-256d (ASIC) | **FiroPoW** / ProgPoW 0.9.4 (GPU, DAG clamped at ~6.58 GiB) |
| Difficulty adjustment | Every 2,016 blocks (~2 weeks) | Every 12 blocks (~30 minutes, adaptive lookback) |
| Supply cap | 21,000,000 BTC fixed cap | **Uncapped**; permanent `1 FIRO`/block tail emission starting at block `1,798,655` |
| Block subsidy split | 100% miners | **70%** masternodes, **5%** miners (+ fees), **15%** Dev Fund, **10%** Community Fund |
| Exchange compliance option | Standard addresses | Optional **Exchange addresses (`EXX...`)** rejecting direct Spark/coinbase inputs |

## Key milestones

Firo launched in 2016 as **Zcoin** (genesis timestamp October 31, 2014) and rebranded to **Firo** in late 2020. Its protocol history reflects continuous iteration on cryptographic privacy and network security:

- **2016–2018 (Zerocoin & Znodes)**: Launched with Zerocoin privacy and introduced masternodes (Znodes). Switched PoW to MTP in December 2018 (block `117,564`).
- **2019–2020 (Sigma, Deterministic Masternodes & ChainLocks)**: Replaced Zerocoin with Sigma (removing trusted setup), activated deterministic masternodes (DIP0003, block `278,300`), and enabled ChainLocks (block `341,100`).
- **2021 (Lelantus, FiroPoW & InstantSend)**: Activated Lelantus privacy, transitioned mining to FiroPoW (block `419,264`), and enforced InstantSend (block `421,150`).
- **2022 (Stage 3 Tokenomics)**: Halved block time to 2.5 minutes (block `486,221`) and introduced the on-chain Community Fund.
- **2024 (Spark V1, Exchange Addresses & Stage 4)**: Activated Spark privacy and `EXX...` Exchange addresses (block `819,300`, January 2024), followed by Stage 4 tokenomics with the 70/5/15/10 split and planned tail emission (block `958,655`, September 2024).
- **2025 (Spark Names & Stage 4.1)**: Launched Spark Names (block `1,104,500`), closed Sigma, disabled Lelantus (block `1,223,500`), clamped the FiroPoW DAG at ~6.58 GiB, and updated the Dev Fund address (block `1,205,100`, November 2025).
- **2026 (Spark V2)**: Activated Spark V2 / Chaum V2 (block `1,371,000`, September 2026) with upgraded multi-input proofs and bound cover-set commitments.

## What to keep in mind

- **Privacy requires using Spark.** Transparent `a...` addresses have the same public visibility as Bitcoin addresses. Coins become private only after they are minted into Spark or received directly at a Spark address.
- **Exchanges often require transparent deposits.** Centralized exchanges that use `EXX...` Exchange addresses cannot receive funds directly from Spark—consensus rejects it. Send from Spark to one of your own transparent addresses first, then deposit from that transparent address. See [Exchange addresses](../privacy/exchange-addresses.md).
- **Legacy privacy pools are retired.** Zerocoin, Sigma, and Lelantus are permanently disabled and stripped from current software. Only Spark is active.
- **Self-custody is irreversible.** Neither developers nor masternodes can recover a lost seed phrase or reverse a confirmed transaction.

## Next steps

- [Life of a transaction and a block](life-of-a-block.md): trace how Dandelion++, InstantSend, FiroPoW, and ChainLocks work together.
- [Supply and issuance](supply-and-issuance.md): understand FIRO emission, reward splits, and tail emission.
- [Your first Firo wallet](first-wallet.md): install a wallet and make your first private transaction.
- [Privacy with Spark](../privacy/index.md): learn how Spark protects transaction data and what metadata remains visible.

*[ASIC]: application-specific integrated circuit
*[BIP39]: Bitcoin Improvement Proposal 39
*[BIP44]: Bitcoin Improvement Proposal 44
*[BLS12-381]: Barreto-Lynn-Scott pairing-friendly elliptic curve
*[DAG]: directed acyclic graph
*[DIP0003]: Dash Improvement Proposal 3 (Deterministic Masternode Lists)
*[GPU]: graphics processing unit
*[LLMQ]: Long-Living Masternode Quorum
*[LLMQs]: Long-Living Masternode Quorums
*[MTP]: Merkle Tree Proof
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[PoW]: proof-of-work
*[UTXO]: unspent transaction output
