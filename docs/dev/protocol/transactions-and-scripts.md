---
description: "Wire format of Firo v1/v2/v3 transactions, TxType 0..=11, vExtraPayload caps, negative nVersion rejection, OP_EXCHANGEADDR, OP_SPARK*, and OP_SPARKNAMEID."
---

# Transactions and scripts

Firo extends Bitcoin's transaction wire format with Dash DIP2 **version 3 special transactions** (`nType` packed into the upper 16 bits of the 32-bit version word plus a trailing `vExtraPayload`) and adds five Firo-specific script opcodes for Spark privacy, Spark Names, and Exchange addresses.

!!! info "Applies to"
    Firo Core `v0.14.18.2` (`src/primitives/transaction.h`, `src/script/script.h`, `src/script/script.cpp`, `src/validation.cpp`, `src/evo/specialtx.cpp`). Checked December 2026.

## Wire format (v1, v2, and v3 transactions)

In `src/primitives/transaction.h` (`UnserializeTransaction` / `SerializeTransaction`), the leading 4 bytes are read as a little-endian `int32_t n32bitVersion` and unpacked into two signed 16-bit fields:

```cpp
tx.nVersion = (int16_t)(n32bitVersion & 0xffff);
tx.nType    = (int16_t)((n32bitVersion >> 16) & 0xffff);
```

When serializing:

```cpp
int32_t n32bitVersion = tx.nVersion | (tx.nType << 16);
```

### Wire layout

```text
[4B  n32bitVersion = nVersion | (nType << 16)]
[optional 2B BIP144 marker=0x00, flag=0x01 if witness present]
[CompactSize vin_count]  [vin_0 ... vin_n]
[CompactSize vout_count] [vout_0 ... vout_m]
[optional witness stacks if flag & 1]
[4B  nLockTime]
[ONLY if nVersion == 3 && nType != 0: CompactSize payload_len || vExtraPayload]
```

### Version and payload consensus rules

- **Negative `nVersion` rejection (`src/validation.cpp`):** After `DIP0003Height`, any transaction with `tx.nVersion < 0` is rejected as `bad-txns-type`. Because `tx.nVersion | (tx.nType << 16)` sign-extends a negative `int16_t nVersion` into the upper 16 bits (`nType == -1`), rejecting `tx.nVersion < 0` guarantees consistent rejection regardless of whether the `nType == 0` or sign-extended encoding arrives.
- **Pre-v3 types:** When `nVersion < 3`, `nType` must be `TRANSACTION_NORMAL (0)`.
- **Pre-DIP0003 versions:** Before `DIP0003Height`, any `nVersion >= 3` transaction is rejected.
- **`vExtraPayload` size cap:**
  - Before mainnet block `1,104,500` (`nSigmaEndBlock`): max `MAX_TX_EXTRA_PAYLOAD = 150,000` bytes.
  - From mainnet block `1,104,500` onward: max `NEW_MAX_TX_EXTRA_PAYLOAD = 230,000` bytes.
- **Empty `vin` / `vout`:** Rejected with `bad-txns-vin-empty` / `bad-txns-vout-empty` for every transaction type **except** `TRANSACTION_QUORUM_COMMITMENT (6)`, which sets `allowEmptyTxInOut = true`.

## Complete `TxType` table (`0..=11`)

Defined in `src/primitives/transaction.h` and validated in `src/validation.cpp` and `src/evo/specialtx.cpp`:

| `nType` | Enum constant | Status in `v0.14.18.2` | Payload / purpose |
|---:|---|---|---|
| `0` | `TRANSACTION_NORMAL` | Active | Standard transparent transaction (also used for `OP_SPARKMINT` mints); **no** `vExtraPayload` |
| `1` | `TRANSACTION_PROVIDER_REGISTER` | Active | `ProRegTx` — register a DIP3 deterministic masternode (`1,000 FIRO` collateral) |
| `2` | `TRANSACTION_PROVIDER_UPDATE_SERVICE` | Active | `ProUpServTx` — update masternode IP/port, operator payout, or revive from PoSe ban |
| `3` | `TRANSACTION_PROVIDER_UPDATE_REGISTRAR` | Active | `ProUpRegTx` — rotate operator BLS key, voting key, or payout script |
| `4` | `TRANSACTION_PROVIDER_UPDATE_REVOKE` | Active | `ProUpRevTx` — operator revokes its own service key |
| `5` | `TRANSACTION_COINBASE` | Active | `CbTx` — block coinbase committing `nHeight`, `merkleRootMNList`, and `merkleRootQuorums` |
| `6` | `TRANSACTION_QUORUM_COMMITMENT` | Active | `QcTx` — finalized LLMQ DKG commitment (`vin` and `vout` may be empty) |
| `7` | `TRANSACTION_SPORK` | Sunsetted | Evo Spork tx; accepted only while `nEvoSporkStartBlock <= height < nEvoSporkStopBlock` (`1,028,515` on mainnet) |
| `8` | `TRANSACTION_LELANTUS` | Disabled / stripped | Historical Lelantus spends; disabled at mainnet `1,223,500`, code stripped in `v0.14.16.1` |
| `9` | `TRANSACTION_SPARK` | Restricted (single-input) | Spark V1 spend (`SpendTransaction` + optional `CSparkNameTxData`); restricted to 1 input since mainnet `1,355,970` |
| `10` | `TRANSACTION_ALIAS` | **Unused & rejected** | Enum value exists in `transaction.h`, but is **omitted** from the allowlist in `validation.cpp` and rejected with `bad-txns-type`. Spark Names are carried inside `TRANSACTION_SPARK (9)` / `TRANSACTION_SPARK_V2 (11)` payloads instead. |
| `11` | `TRANSACTION_SPARK_V2` | **Active (current Spark)** | Versioned Spark Chaum V2 spend (`1–100` inputs, per-input Chaum V2 proofs, bound cover-set hashes, `extension_commitment`); active since mainnet `1,371,000`. Rejected as `bad-txns-spark-v2-premature` prior to activation. |

## Firo script opcodes

Declared in `src/script/script.h`:

| Opcode | Hex | Script role |
|---|---:|---|
| `OP_SPARKMINT` | `0xd1` | Output script minting a transparent `nValue` into a serialized Spark coin (`script[1]` must equal `spark::COIN_TYPE_MINT`) |
| `OP_SPARKSMINT` | `0xd2` | Output script for a shielded Spark coin minted inside a Spark spend (`script[1]` must equal `spark::COIN_TYPE_SPEND`; `nValue` must be `0` since Spark Names v2.1) |
| `OP_SPARKSPEND` | `0xd3` | Input `scriptSig` marker on a Spark spend transaction (with null `prevout`; cryptographic proof is in `vExtraPayload`) |
| `OP_EXCHANGEADDR` | `0xe0` | Prefix byte of a 26-byte Exchange address output script (`EXX...` on mainnet) |
| `OP_SPARKNAMEID` | `0xe1` | Tag opcode on Spark Names v2.1 Community Fund fee outputs |

!!! note "Coin type consistency (`HasConsistentSparkCoinTypes`)"
    `CheckTransaction` verifies that every `OP_SPARKMINT` output carries `spark::COIN_TYPE_MINT` at `script[1]` and every `OP_SPARKSMINT` output carries `spark::COIN_TYPE_SPEND` at `script[1]`, rejecting mismatches with `bad-spark-coin-type`. After `nSparkNamesV21StartBlock` (`1,329,000` mainnet), any `OP_SPARKSMINT` output with `nValue != 0` is rejected with `bad-spark-smint-nvalue`.

## `OP_EXCHANGEADDR` (`0xe0`) consensus validation rules

An Exchange address (`EXX...` on mainnet) compiles to a 26-byte `scriptPubKey` consisting of `OP_EXCHANGEADDR` followed by a standard 25-byte P2PKH script:

```text
OP_EXCHANGEADDR (0xe0)
OP_DUP (0x76)
OP_HASH160 (0xa9)
0x14 <20-byte pubKeyHash>
OP_EQUALVERIFY (0x88)
OP_CHECKSIG (0xac)
```

In script evaluation (`src/script/interpreter.cpp`), `OP_EXCHANGEADDR` behaves as a no-op once execution reaches it—the security guarantee comes from **transaction-level consensus checks** in `CheckTransaction` (`src/validation.cpp:675-736`):

1. **Forbidden in `scriptSig`:** No transaction input may have `vin.scriptSig[0] == OP_EXCHANGEADDR` (`bad-exchange-address`).
2. **Activation gate:** Any output with `vout.scriptPubKey[0] == OP_EXCHANGEADDR` before `nExchangeAddressStartBlock` (`819,300` mainnet) is rejected (`bad-exchange-address`).
3. **Forbidden in coinbase transactions:** If `tx.IsCoinBase()` and any output starts with `OP_EXCHANGEADDR`, the transaction is rejected (`bad-exchange-address`). Miners cannot mine directly to an Exchange address.
4. **Forbidden in ALL Spark transactions:** If `tx.IsSparkTransaction()` (which covers **both** transparent-to-Spark mints and Spark V1/V2 spends) and any output starts with `OP_EXCHANGEADDR`, the transaction is rejected (`bad-exchange-address`).

Because of rules 3 and 4, every UTXO arriving at an `EXX...` address is guaranteed by consensus to originate from a normal transparent transaction (single-hop transparent provenance: `Spark -> transparent a... -> EXX...` is valid; `Spark -> EXX...` is invalid).

## `OP_SPARKNAMEID` (`0xe1`) tagged fee output layout

Introduced at Spark Names v2.1 (`nSparkNamesV21StartBlock = 1,329,000` mainnet, `200,000` testnet, `4,100` devnet, `2,700` regtest), Spark Name registration and renewal fees paid to the Community Fund carry an explicit tagged script validated by `CScript::IsSparkNameFee()` (`src/script/script.cpp`):

```text
[0..25]   Standard 25-byte P2PKH paying the Community Fund:
          OP_DUP (0x76) OP_HASH160 (0xa9) 0x14 <20B pubKeyHash> OP_EQUALVERIFY (0x88) OP_CHECKSIG (0xac)
[25]      OP_SPARKNAMEID (0xe1)
[26..]    <push spark_name (non-empty)> OP_DROP (0x75)
          <push spark_address (non-empty)> OP_DROP (0x75)
```

Validation constraints:

- No trailing bytes are permitted after the second `OP_DROP`.
- Both pushed data items (name and destination Spark address) must be non-empty.
- Outputs matching `IsSparkNameFee()` are rejected with `bad-sparkname-fee-output` prior to `nSparkNamesV21StartBlock`.
- Because `OP_SPARKNAMEID` is a no-op and the two pushes are immediately popped by `OP_DROP`, the Community Fund spends the output using a normal P2PKH signature.

## Next steps

- [Study key derivation and address encodings](keys-and-addresses.md) for P2PKH, Exchange `EXX...`, and Spark `sm1...`.
- [Read the Spark V1/V2 protocol specification](spark.md) for `TRANSACTION_SPARK` and `TRANSACTION_SPARK_V2` payloads.
- [Inspect Evolution special transaction payloads](evo-and-llmq.md) (`ProRegTx`, `CbTx`, `QcTx`).
- [Integrate Exchange addresses (`EXX...`) in an exchange backend](../integrate/exchange.md).

*[BIP]: Bitcoin Improvement Proposal
*[BLS]: Boneh-Lynn-Shacham
*[DIP]: Dash Improvement Proposal
*[DKG]: distributed key generation
*[LLMQ]: Long-Living Masternode Quorum
*[P2PKH]: Pay-to-Public-Key-Hash
*[PoSe]: Proof of Service
*[UTXO]: unspent transaction output
