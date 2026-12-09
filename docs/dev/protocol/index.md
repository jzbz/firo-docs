---
description: "Consensus-level protocol specification for Firo builders: wire serialization, block headers, FiroPoW, transactions, scripts, keys, Spark V2, and LLMQs."
---

# Protocol for builders

This section specifies the exact wire encodings, cryptographic primitives, and consensus validation rules enforced by Firo Core. Use it when writing parsers, indexers, wallets, light clients, mining software, or alternate implementations.

!!! info "Applies to"
    Firo Core `v0.14.18.2` (`firoorg/firo`, `PROTOCOL_VERSION = 90031`). Checked December 2026.

## Protocol deep dives

<div class="grid cards" markdown>

-   **[Blocks and proof of work](blocks-and-pow.md)**

    ---

    3-era block headers (Legacy, MTP, ProgPoW), FiroPoW DAG clamping, Boris difficulty retargeting, and Stage 4/tail emission coinbase rules.

-   **[Transactions and scripts](transactions-and-scripts.md)**

    ---

    v1/v2/v3 wire framing, `TxType` `0..=11`, `vExtraPayload` caps, `OP_EXCHANGEADDR`, `OP_SPARK*`, and `OP_SPARKNAMEID`.

-   **[Keys and addresses](keys-and-addresses.md)**

    ---

    Base58Check, Exchange `EXX...`, BIP39/BIP44 (`136'`), Spark `s2_generation`, F4Grumble Bech32m (`sm1...`), and signed messages.

-   **[Spark V1 and V2](spark.md)**

    ---

    secp256k1 generators, 34-byte `SparkPoint`, ChaCha20-Poly1305 AEAD, Grootle, Bulletproofs+, Chaum V2, cover sets, and Spark Names.

-   **[Evolution, LLMQs, and Dandelion++](evo-and-llmq.md)**

    ---

    DIP2/DIP3 special transactions, BLS12-381 Legacy scheme, PoSe penalties, LLMQs, ChainLocks, InstantSend, and Dandelion++.

</div>

## Canonical consensus specification

`firod` (`v0.14.18.2`) is the canonical specification of Firo consensus. Whenever a third-party SDK, explorer, or protocol summary diverges from `firod`, `firod` is authoritative. Every byte layout, constant, and activation height in this section has been verified directly against `firoorg/firo` `v0.14.18.2`.

## Common wire serialization conventions

Firo inherits Bitcoin Core's `CDataStream` binary serialization (`src/serialize.h`):

- **Byte order:** All fixed-width integers (`uint16_t`, `int32_t`, `uint32_t`, `int64_t`, `uint64_t`) are serialized in **little-endian** order unless a cryptographic primitive explicitly specifies big-endian (such as secp256k1 scalars, `SparkPoint` x-coordinates, and BLS12-381 field elements).
- **`CompactSize` (varint):** Variable-length counts (vector lengths, script lengths, `vExtraPayload` lengths, strings) use Bitcoin's `CompactSize` encoding:
  - `0x00`–`0xfc`: 1 byte (`uint8_t`)
  - `0xfd`: `0xfd` followed by 2-byte little-endian `uint16_t`
  - `0xfe`: `0xfe` followed by 4-byte little-endian `uint32_t`
  - `0xff`: `0xff` followed by 8-byte little-endian `uint64_t`
- **Reversed-hex `uint256` display:** 32-byte hashes (`txid`, block hash, `hashPrevBlock`, `hashMerkleRoot`, `proTxHash`) are serialized on the wire in internal byte order (matching raw double-SHA-256 output), but displayed in RPC JSON, block explorers, and CLI arguments in **byte-reversed hexadecimal**. For example, the mainnet genesis hash is displayed as `4381deb85b1b2c9843c222944b616d997516dcbd6a964e1eaf0def0830695233`, while its first wire byte is `0x33`.
- **Serialization modes (`SER_NETWORK`, `SER_DISK`, `SER_GETHASH`):** Most structures serialize identically across modes, with critical exceptions:
  - MTP block headers omit `CMTPHashData` when `SER_GETHASH` is set.
  - Transactions exclude witness data when `SERIALIZE_TRANSACTION_NO_WITNESS` (`0x40000000`) is set (used when computing `txid`).

## Mainnet genesis block

| Field | Value |
|---|---|
| **Hash (display hex)** | `4381deb85b1b2c9843c222944b616d997516dcbd6a964e1eaf0def0830695233` |
| **Merkle root (display hex)** | `365d2aa75d061370c9aefdabac3985716b1e3b4bb7c4af4ed54f25e5aaa42783` |
| **Timestamp (`ZC_GENESIS_BLOCK_TIME`)** | `1414776286` (`2014-10-31 17:24:46 UTC`) |
| **Coinbase message** | `"Times 2014/10/31 Maine Judge Says Nurse Must Follow Ebola Quarantine for Now"` |
| **Genesis reward** | `0 FIRO` |

## Next steps

- [Read Blocks and proof of work](blocks-and-pow.md) for the 3-era header format and FiroPoW.
- [Read Transactions and scripts](transactions-and-scripts.md) for v3 payloads and Firo opcodes.
- [Read Keys and addresses](keys-and-addresses.md) for HD paths and Spark address encoding.
- [Explore `firo-rs`](../libraries/firo-rs.md) for a clean-room Rust implementation of these wire formats.

*[AEAD]: authenticated encryption with associated data
*[BIP]: Bitcoin Improvement Proposal
*[BLS]: Boneh-Lynn-Shacham
*[CLI]: command-line interface
*[DAG]: directed acyclic graph
*[DIP]: Dash Improvement Proposal
*[HD]: hierarchical deterministic
*[LLMQ]: Long-Living Masternode Quorum
*[MTP]: Merkle Tree Proof
*[PoSe]: Proof of Service
*[RPC]: remote procedure call
*[SDK]: software development kit
