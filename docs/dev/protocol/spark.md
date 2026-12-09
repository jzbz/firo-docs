---
description: "Technical specification of Firo Spark V1 and V2: secp256k1 generators, 34-byte SparkPoint, coin commitments, AEAD, Grootle, Bulletproofs+, Chaum V2, cover sets, and Spark Names."
---

# Spark V1 and V2 protocol

Spark is Firo's zero-knowledge shielded transaction protocol built on **secp256k1** without a trusted setup. It hides transaction amounts, sender coins (via Grootle many-out-of-many membership proofs), and recipient addresses (via diversified Spark addresses and encrypted memos). In September 2026 (`v0.14.18.0`, mainnet block `1,371,000`), Firo activated **Spark V2 (`TRANSACTION_SPARK_V2 = 11`)**, introducing per-input **Chaum V2** proofs, bound cover-set hashes, `extension_commitment`, and canonical output ordering.

!!! info "Applies to"
    Firo Core `v0.14.18.2` (`src/libspark/`, `src/spark/`, `src/sparkname.h`, `src/validation.cpp`). Checked December 2026.

## Global secp256k1 generators and `SparkPoint`

Spark operates over secp256k1 using the standard base point **`G`** plus three nothing-up-my-sleeve generators derived deterministically via `SparkUtils::hash_generator` (`src/libspark/params.cpp`, protocol label `"SPARK"`):

- **`G`** — standard secp256k1 generator
- **`F`** — `hash_generator("F")`
- **`H`** — `hash_generator("H")`
- **`U`** — `hash_generator("U")`
- Vector generators for Bulletproofs+ (`"G_RANGE i"`, `"H_RANGE i"`) and Grootle (`"G_GROOTLE i"`, `"H_GROOTLE i"`).

### 34-byte `SparkPoint` wire format (`secp_primitives::GroupElement`)

Unlike standard 33-byte SEC1 compressed points, every Spark group element (`GroupElement::serialize_size = 34`) is serialized as:

| Offset | Size | Field | Semantics |
|---:|---:|---|---|
| `0` | `32` | `x` | Big-endian affine x-coordinate (`0` for point at infinity) |
| `32` | `1` | `oddness` | `0` for even `y`, `1` for odd `y` |
| `33` | `1` | `infinity` | `0` for finite point; non-zero for point at infinity |

!!! warning "Consensus-critical `oddness >= 2` decoding rule"
    `GroupElement::deserialize` delegates to `secp256k1_ge_set_xo_var`, where passing `oddness >= 2` does **not** treat `oddness` as a boolean or `oddness & 1`—it **always negates** the canonical square-root `y` value (`if (y_is_odd != oddness) y = -y`, which is always true when `oddness >= 2`). Because `hash_generator` and `Hash::finalize_group` invoke this path with arbitrary hash bytes, alternate implementations (such as `firo-rs`) must reproduce `oddness >= 2` exactly to derive identical generators and commitments.

## Coin structure, serials, and linking tags

Every Spark coin (`spark::Coin`, `src/libspark/coin.h`) carries a `type` byte (`COIN_TYPE_MINT` for transparent mints in `OP_SPARKMINT`, `COIN_TYPE_SPEND` for shielded outputs in `OP_SPARKSMINT`) and commits to three group elements plus encrypted recovery data:

- **`K`** — diversified recipient address key commitment
- **`S`** — serial commitment committing to serial `s` and blinding randomness
- **`C`** — Pedersen value commitment committing to amount `v` (in satoshis, 64-bit) and value blinding factor
- **`r_enc` / AEAD ciphertext** — encrypted recovery payload (see below)

### Serial `s` and linking tag `T`

- A coin's secret serial **`s`** is derived from the spend randomness and the transaction's **`serial_context`**.
- When spending a coin, the prover publishes its **linking tag** **`T`**:

```text
T = (U - D) * s^(-1)
```

where `D = r * G` is the owner's `FullViewKey.D`. Consensus tracks every spent linking tag `T` in a global nullifier set; re-using any `T` is rejected as a double spend.

### Two `serial_context` formats (`src/spark/state.cpp`)

To guarantee that every newly minted coin has a unique serial even if the sender reuses randomness, `getSerialContext(tx)` binds the transaction's inputs:

1. **Transparent mint (`OP_SPARKMINT`, non-Spark-spend tx):** Serializes every `CTxIn` in `tx.vin` with its `scriptSig` cleared (`input.scriptSig.clear()`), concatenated into a byte vector.
2. **Shielded mint (`OP_SPARKSMINT`, inside a Spark spend tx):** Serializes the vector of linking tags `T` consumed by the spend transaction.

## Authenticated encryption and padded memos

Each `OP_SPARKSMINT` (and `OP_SPARKMINT`) coin encrypts recovery metadata (`v`, `d`, `k`, and `memo`) to the recipient's `IncomingViewKey` using **ChaCha20-Poly1305 key-committing AEAD**:

- Includes a **32-byte key commitment** preventing invisible-salamander multi-key decryption attacks.
- **Memo field:** Fixed **31-byte padded** plaintext (`memo_bytes = 31`, with length encoded in 1 byte so every coin ciphertext has identical size regardless of memo length).
- Wallet scanning iterates newly confirmed Spark coins, attempts AEAD decryption with `IncomingViewKey`, checks that the decrypted `(v, d, k)` recomputes `(K, S, C)` identically, and stores recovered coins.

## Zero-knowledge proof building blocks

| Proof component | Transcript label | Purpose & parameters |
|---|---|---|
| **Schnorr mint / balance proofs** | `SCHNORR_V1` | Proves valid coin construction during transparent minting and zero net balance across shielded inputs, outputs, transparent change, and fee |
| **Grootle proofs** | `GROOTLE_V1` | One-of-many membership proof that each spent input's `(S1, C1)` matches a real coin in its cover set. Parameters: **`n = 8`, `m = 5`** (`8^5 = 32,768` max cover-set capacity) |
| **Bulletproofs+ range proofs** | `BULLETPROOF_PLUS_V1` | Aggregated **64-bit** range proofs proving every shielded output amount `v` lies in `[0, 2^64 - 1]`. **`max_M = 16`** outputs per spend (`15` user outputs + `1` change output) |
| **Chaum V1** | `CHAUM_V1` | Historical spend ownership/tag proof in `TRANSACTION_SPARK (9)`. Restricted to **single-input only** from mainnet block `1,355,970` (`v0.14.17.2`) |
| **Chaum V2** | `CHAUM_V2` | Active multi-input spend proof in **`TRANSACTION_SPARK_V2 (11)`** since mainnet block `1,371,000` (`v0.14.18.0`) |

## Spark V1 vs Spark V2 (`TRANSACTION_SPARK_V2 = 11`)

```mermaid
flowchart LR
    V1["Spark V1 (txType = 9)<br/>Blocks 819,300 .. 1,355,969<br/>Multi-input Chaum V1"] -->|"Block 1,355,970<br/>(v0.14.17.2)"| V1S["Spark V1 Single-Input Only<br/>txType = 9 (1 input max)"]
    V1S -->|"Block 1,371,000<br/>(v0.14.18.0)"| V2["Spark V2 / Chaum V2<br/>txType = 11 (1-100 inputs)<br/>Per-input proofs + bound context"]
```

### Why Spark V2 replaced Chaum V1

In `ChaumProofV1` (`src/libspark/chaum_proof.h`), multiple spent inputs shared a single scalar commitment `A1` and single responses `t2, t3`. As an emergency hardening step at mainnet block `1,355,970`, consensus restricted `TRANSACTION_SPARK (9)` to single-input spends (`verify_single_input`). At block `1,371,000`, `TRANSACTION_SPARK_V2 (11)` activated **Chaum V2**, restoring full multi-input privacy with zero coin migration required:

- **Input count:** `1` to `MAX_CHAUM_V2_INPUTS = 100` inputs per transaction.
- **Per-input proof components (`ChaumProofV2`):** Independent vectors `A1[i]`, `A2[i]`, `t1[i]`, `t2[i]`, `t3[i]` for every input `i`, eliminating shared cross-input commitments.
- **Bound `ChaumV2Context` (`src/libspark/chaum.h`):** The Fiat-Shamir challenge transcript (`CHAUM_V2`) explicitly commits to:
  - `fee` and `transparent_value`
  - `serialized_outputs` in **canonical output ordering**
  - `extension_commitment` (`uint256` committing to any trailing extension payload such as `CSparkNameTxData`, or zero when absent)
  - `serialized_cover_set_references` binding every input's `cover_set_id` to its exact `set_id_blockHash`
- **Duplicate mint rejection:** Consensus rejects transactions containing duplicate minted Spark coin commitments.
- **Backward compatibility:** Existing unspent Spark coins minted before block `1,371,000` are directly spendable in `TRANSACTION_SPARK_V2` with no wallet migration.

## Cover sets, limits, and confirmation rules

- **Cover-set rolling (`src/firo_params.h`):**
  - Maximum cover-set size: `ZC_SPARK_MAX_MINT_NUM = 32,000` coins (within Grootle's `8^5 = 32,768` limit).
  - Overlap on rollover: `ZC_SPARK_SET_START_SIZE = 8,000` coins — when a cover set reaches `32,000` coins, the next group ID starts pre-populated with the most recent `8,000` coins so newly minted coins immediately inherit a large anonymity set.
- **Spend maturity:** A Spark coin requires **`1` confirmation** and at least **`2` coins** in its cover set to be spendable.
- **Output cap:** `SPARK_OUT_LIMIT_PER_TX = 16` shielded outputs per spend (`15` recipients + `1` change).
- **Transparent exit limits:** Base limits are `10,000 FIRO/tx` and `20,000 FIRO/block` (`SPARK_VALUE_SPEND_LIMIT_PER_TRANSACTION` / `PER_BLOCK`). Since `nSparkLimitV2StartBlock` (mainnet block `1,205,100`, factor `5`), limits are **`50,000 FIRO/tx`** and **`100,000 FIRO/block`** (`3×` on devnet and regtest).

## Spark Names extension (`CSparkNameTxData`)

Spark Names are **not** sent as `TRANSACTION_ALIAS (10)` (which is rejected by consensus). Instead, a Spark Name operation is appended as an extension inside a `TRANSACTION_SPARK (9)` or `TRANSACTION_SPARK_V2 (11)` extra payload (bound via `extension_commitment` in Spark V2).

### Wire layout (`src/sparkname.h`)

| Field | Type | Description |
|---|---|---|
| `nVersion` | `uint16_t` | `1` (V1 register only) or `2` (`CURRENT_VERSION`, supports transfer/unregister) |
| `inputsHash` | `uint256` | Hash binding the spend's linking tags / inputs |
| `name` | `std::string` | `1`–`20` chars (`0-9`, `A-Z`, `a-z`, `-`, `.`), matched **case-insensitively** |
| `sparkAddress` | `std::string` | Destination Bech32m Spark address |
| `addressOwnershipProof` | `std::vector<uint8_t>` | Zero-knowledge ownership proof of `sparkAddress` |
| `sparkNameValidityBlocks` | `uint32_t` | Registration/renewal duration in blocks (`1 year = 210,240` blocks; max `15` years in V2.1) |
| `additionalInfo` | `std::string` | Arbitrary UTF-8 metadata, up to `1,024` bytes |
| `hashFailsafe` | `uint32_t` | Nonce incremented if the transcript hash cannot map to a valid scalar |
| `operationType` *(v2+)* | `uint8_t` | `0 = opRegister`, `1 = opTransfer`, `2 = opUnregister` |
| `oldSparkAddress` *(v2 `opTransfer`)* | `std::string` | Previous owner's Spark address |
| `transferOwnershipProof` *(v2 `opTransfer`)* | `std::vector<uint8_t>` | Ownership proof signed by `oldSparkAddress` authorizing the transfer |

### Spark Name consensus milestones and fees

- **V1 (mainnet `1,104,500`):** Initial registration and renewal.
- **V2 (mainnet `1,205,100`):** Adds `opTransfer` (with `transferOwnershipProof`) and `opUnregister`, and routes fees to the Community Fund (`aFA2TbqG9cnhhzX5Yny2pBJRK5EaEqLCH7`).
- **V2.1 (mainnet `1,329,000`):** Raises maximum validity to `15` years, carries over remaining validity blocks on renewal, enforces `OP_SPARKNAMEID (0xe1)` tagged fee outputs, and requires `nValue == 0` on all `OP_SPARKSMINT` outputs.
- **Annual fees (`standardSparkNamesFee`, per `210,240` blocks):** `1` char = `1,000 FIRO`, `2` chars = `100 FIRO`, `3`–`5` chars = `10 FIRO`, `6`–`20` chars = `1 FIRO`.

## Next steps

- [Review Spark key derivation and `F4Grumble` address encoding](keys-and-addresses.md).
- [Inspect how InstantSend adapts Spark linking tags](evo-and-llmq.md).
- [Query cover sets and Spark Names over ElectrumX `spark.*`](../api/electrumx-protocol.md).
- [Build with `libsparkmobile`](../libraries/libsparkmobile.md) or [`firo-rs`](../libraries/firo-rs.md).

*[AEAD]: authenticated encryption with associated data
*[BE]: big-endian
*[SEC1]: Standards for Efficient Cryptography 1
*[UTF-8]: Unicode Transformation Format - 8-bit
