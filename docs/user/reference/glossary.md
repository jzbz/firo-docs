---
description: Alphabetical glossary of Firo terms — address types, Spark cryptography, Spark Names, deterministic masternodes, LLMQs, ChainLocks, InstantSend, FiroPoW, and Rosen Bridge.
---

# Glossary

!!! abstract "In short"
    Plain-language definitions of Firo's addresses, Spark cryptographic primitives, deterministic masternode components, and network terminology.

!!! info "Applies to"
    Firo Core `v0.14.18.2` and current Firo ecosystem software (Checked December 2026).

---

### Address types (`a...`, `sm1...`, `EXX...`)
Firo mainnet supports three primary user-facing address types:

- **Transparent P2PKH (`a...` or legacy `Z...`, version byte `82` / `0x52`)** and **P2SH (`3...`/`4...`, version byte `7` / `0x07`)**: Public addresses visible on block explorers, used for general transparent transfers, hardware wallets, masternode collateral, and Rosen Bridge (`rsFIRO`).
- **Spark (`sm1...`, 144-character Bech32m)**: Shielded privacy addresses hiding sender, recipient, amount, and encrypted 31-byte memo. Testnet uses `st1...`, devnet `sd1...`, and regtest `sr1...`.
- **Exchange (`EXX...`, Base58 prefix `{0x01, 0xb9, 0xbb}`)**: Transparent-only addresses governed by `OP_EXCHANGEADDR` that reject direct coinbase and Spark transactions at the consensus layer.

### Bech32m
An error-detecting checksummed address encoding (defined in BIP350) used by Spark addresses (`sm1...` on mainnet). Spark addresses encode an 84-byte F4Grumble-obfuscated payload into a 144-character Bech32m string.

### BLS12-381
A pairing-friendly elliptic curve used by Firo's deterministic masternodes and LLMQs for threshold signatures (ChainLocks and InstantSend). Firo Core uses the **BLS12-381 Legacy scheme** (`LegacySchemeMPL`) with 32-byte secret keys, 48-byte public keys, and 96-byte signatures.

### Bulletproofs+
A zero-knowledge range-proof system requiring no trusted setup. Spark uses Bulletproofs+ 64-bit range proofs to prove that shielded output amounts are non-negative and within valid bounds without revealing the amounts.

### ChainLocks
A 51%-attack defense and 1-confirmation finality mechanism enforced on Firo mainnet since block `341,100`. A 400-member masternode quorum (`llmq_400_60`, threshold `240`) signs the first valid block seen at each height with a `CLSIG` signature; once ChainLocked, nodes reject any competing chain that attempts to reorganize past that block.

### Chaum-Pedersen V2
The upgraded zero-knowledge proof construction introduced in **Spark V2** (`TRANSACTION_SPARK_V2 = 11`, activated at mainnet block `1,371,000`). It replaces the earlier Spark V1 Chaum proof with per-input Chaum V2 proofs, bound cover-set hashes, canonical ordering, and an `extension_commitment`, safely supporting `1–100` shielded inputs per transaction.

### Cover set (anonymity set)
The pool of previously minted Spark coins from which a spender proves ownership of one coin without revealing which one. In Firo, Spark cover sets hold up to **`32,000` coins** per group with an **`8,000`-coin overlap** between consecutive groups (capacity `32,768` via Grootle `n=8, m=5`). A minted coin is spendable after `1` confirmation once at least `2` coins exist in its set.

### Dandelion++
A peer-to-peer transaction propagation protocol enabled by default in `firod` (`-dandelion=1`, automatically disabled on masternodes with `-znode=1`) to obscure the originating IP address of a transaction. Transactions travel along a randomized "stem" path (2 outbound peers shuffled roughly every 600 seconds, 10% probability per hop to transition to normal broadcast "fluff," with a `10s + Poisson(20s)` mainnet embargo timer) before flooding the full network.

### Deterministic Masternode (Evo Znode)
A Firo masternode registered on-chain under DIP0003 (`ProRegTx`) with a locked `1,000 FIRO` transparent collateral UTXO (`15` confirmations). Deterministic masternodes have separate Owner, Voting, Operator (BLS12-381), and Payout keys, participate in LLMQs for ChainLocks and InstantSend, and earn 70% of the block subsidy. Configured in `firo.conf` via `-znode=1` and `-znodeblsprivkey=<hex>`.

### Diversifier
An index used in Spark address derivation to generate multiple unlinkable `sm1...` receiving addresses from a single wallet key. Firo wallets use diversifier `0` for the default Spark address and reserve diversifier `9999` (`0x270F`) for internal Spark change outputs.

### Exchange address
A special transparent address (`EXX...` on mainnet, `EXT...` on testnet) backed by the 26-byte script `OP_EXCHANGEADDR (0xe0) + P2PKH`. Activated at block `819,300`, consensus forbids coinbase outputs and any Spark transaction (Mint or Spend) from paying an Exchange address directly, ensuring single-hop transparent provenance (`Spark → a... → EXX...`).

### FiroPoW
Firo's GPU-friendly Proof-of-Work mining algorithm (a ProgPoW 0.9.4 variant activated at mainnet block `419,264` in October 2021). FiroPoW rotates its random compute program every block (`period_length = 1`) and uses a memory-hard DAG with `1,300`-block epochs, clamped since block `1,205,100` to `nTerminalPPEpoch = 650` (~`6.58 GiB` / `7.06 GB`) so 8 GB GPUs can mine indefinitely.

### Full View Key
A Spark key (exported in Firo Core via `dumpsparkviewkey`) that grants read-only visibility into **both** incoming Spark coins and outgoing spends (via linking tags) without granting permission to spend funds. Compare with [Incoming View Key](#incoming-view-key) and [Spend Key](#spend-key).

### Grootle proof
A zero-knowledge one-of-many membership proof (requiring no trusted setup) used by Spark to prove that each spent coin belongs to a cover set of up to `32,000` coins (`n=8, m=5` matrix, capacity `32,768`) without identifying which specific coin is being spent.

### Incoming View Key
A Spark viewing key derived from the Full View Key that allows a holder to detect and decrypt **incoming** Spark coins and memos sent to the wallet, without revealing when those coins are later spent and without granting spending authority.

### InstantSend
A fast transaction-locking mechanism backed by Firo's 50-member masternode quorum (`llmq_50_60`, threshold `30`, DKG every 18 blocks). InstantSend locks both transparent UTXO inputs and **Spark linking tags** within seconds of broadcast so recipients and merchants can detect double-spend attempts prior to the first block confirmation. Enforced in block filtering since mainnet block `421,150`.

### Linking tag
A deterministic cryptographic tag published on-chain whenever a Spark coin is spent. Each coin produces one unique linking tag; consensus and InstantSend track published linking tags to prevent double-spending the same shielded coin while keeping the link back to the original mint transaction hidden.

### LLMQ
**Long-Living Masternode Quorum** — a deterministic subset of active masternodes selected via Distributed Key Generation (DKG) to sign network-level threshold messages with BLS12-381 keys. On mainnet, `llmq_50_60` (50 members, threshold 30) secures InstantSend and `llmq_400_60` (400 members, threshold 240) secures ChainLocks.

### Mint
The process of converting transparent FIRO into shielded Spark coins (or creating new shielded Spark outputs inside a Spark transaction). Newly minted Spark coins become spendable after `1` block confirmation as long as at least `2` coins exist in their cover set.

### PoSe
**Proof of Service** — the scoring system that tracks whether deterministic masternodes actively participate in LLMQ DKG sessions and network duties. Each invalid or missed DKG adds a `+66%` penalty toward the ban limit (`max(100, totalMNs)`), banning a masternode after two missed DKGs. Scores decay by `-1` per block while unbanned; banned masternodes stop earning rewards until revived with `protx update_service`.

### ProTx
**Provider Transaction** — the family of `nVersion = 3` special transactions that manage deterministic masternodes on-chain: `ProRegTx` (type `1`, register), `ProUpServTx` (type `2`, update IP/operator service or revive from PoSe ban), `ProUpRegTx` (type `3`, update voting/operator/payout settings), and `ProUpRevTx` (type `4`, operator revocation).

### Rosen Bridge (`rsFIRO`)
A cross-chain bridge connecting native FIRO with wrapped `rsFIRO` (8 decimals, 1:1 backed) on Ethereum (`0x2744ea5ac9b11cb5e3cd63d3a88e858336aeddc2`) and BNB Chain (`0x13cdb5f7f398f6af2cc3b34eb04476af3488853f`). Bridging requires a transparent P2PKH (`a...`) Firo address—Spark and Exchange addresses are not accepted.

### Spark
Firo's current trustless privacy protocol, activated as Spark V1 at mainnet block `819,300` (January 2024) and upgraded to **Spark V2** at block `1,371,000` (September 2026). Spark combines Grootle membership proofs, Bulletproofs+ range proofs, Chaum-Pedersen V2 proofs, ChaCha20-Poly1305 encrypted coin payloads, and modular view/spend keys with no trusted setup.

### Spark Name
A human-readable alias (1–20 characters using `0-9`, `A-Z`, `a-z`, `-`, `.`, case-insensitive) mapped on-chain to a Spark address (`sm1...`), with optional `additionalInfo` up to `1,024` bytes. Carried inside Spark transaction extra payloads (not type `10`), Spark Names can be registered or renewed for up to 15 years (`210,240` blocks/year) and transferred between owners; registration fees go to the Community Fund.

### Spend Key
The highest-privilege Spark key (derived from the wallet seed along HD path `m/44'/136'/0'/6/1`). It is required to construct valid spend proofs and move Spark funds, and must remain strictly secret—ideally encrypted or offline.

### Tail emission
A permanent, fixed block subsidy that continues indefinitely instead of dropping to zero. Under Firo's Stage 4 tokenomics, Firo transitions from `6.25 FIRO`/block to a permanent **`1 FIRO`/block** tail emission starting at mainnet block `1,798,655`, split 70% Masternodes / 5% Miners / 15% Development Fund / 10% Community Fund.

## Next steps

- [Key numbers](key-numbers.md) — see exact protocol values and mainnet activation heights in one table.
- [FAQ](faq.md) — practical answers to common user questions.
- [How Spark privacy works](../privacy/index.md) — conceptual walkthrough of Spark mints, spends, and cover sets.
- [Spark cryptographic protocol](../../dev/protocol/spark.md) — developer-level specification of Spark V1/V2 structures and proofs.

*[BIP350]: Bitcoin Improvement Proposal 350 (Bech32m checksums)
*[DAG]: directed acyclic graph
*[DIP0003]: Dash Improvement Proposal 3 (Deterministic Masternode Lists)
*[DKG]: Distributed Key Generation
*[HD]: hierarchical deterministic
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[UTXO]: unspent transaction output
