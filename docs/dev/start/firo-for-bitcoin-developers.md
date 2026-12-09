---
description: "Technical diff guide for Bitcoin Core developers adopting Firo: block headers, special transactions, block weight, RPC quirks, Spark, and Evolution."
---

# Firo for Bitcoin developers

Firo Core (`firod`) descends from Bitcoin Core (`0.14` lineage) and incorporates Dash Evolution (DIP2/DIP3/LLMQs), Firo's own privacy protocols, and a custom PoW and difficulty history. Reusing Bitcoin libraries without accounting for these divergences produces silent hash mismatches, deserialization errors, or rejected transactions.

!!! info "Applies to"
    Firo Core `v0.14.18.2` (`firoorg/firo`). Checked December 2026.

!!! abstract "In short"
    Firo is **not** wire-compatible with Bitcoin for block headers (3 distinct eras), transactions (v3 special transactions with `nType` and `vExtraPayload`), block weight (no 4× SegWit discount), difficulty retargeting, privacy scripts (`OP_SPARK*`, `OP_EXCHANGEADDR`), or finality (LLMQ ChainLocks and InstantSend).

## Summary of consensus and runtime differences

| Area | Bitcoin Core | Firo Core (`v0.14.18.2`) |
|---|---|---|
| **Block header size** | Fixed 80 bytes | **3 eras:** Legacy 80 B, MTP 180 B + optional `CMTPHashData`, ProgPoW 120 B |
| **Transaction version** | `int32_t nVersion` | `nVersion <= 2` standard; `nVersion == 3` packs `nVersion \| (nType << 16)` + `vExtraPayload` |
| **Block weight / SegWit** | `4 MB` weight, 4× witness discount | `MAX_BLOCK_WEIGHT = MAX_BLOCK_SERIALIZED_SIZE = 2,000,000` bytes; **no witness discount** |
| **Difficulty retarget** | Every 2,016 blocks (~2 weeks) | `BorisRidiculouslyNamedDifficultyFunction` every **12 blocks** (~30 min) |
| **Supply cap** | 21,000,000 BTC hard cap | **Uncapped** — permanent **1 FIRO/block** tail emission from block `1,798,655` |
| **Finality & 0-conf** | Probabilistic PoW only | **ChainLocks** (1-block finality via `llmq_400_60`) and **InstantSend** (`llmq_50_60`) |
| **Privacy** | None at consensus | **Spark V1/V2** (`OP_SPARKMINT`, `OP_SPARKSMINT`, `OP_SPARKSPEND`), **Spark Names**, **Dandelion++** |
| **Compliance outputs** | None | **`OP_EXCHANGEADDR` (`0xe0`)** — consensus rejects direct coinbase or Spark payouts |
| **Signed message magic** | `"Bitcoin Signed Message:\n"` | `"Zcoin Signed Message:\n"` (used for both ECDSA and Spark ownership proofs) |
| **`txindex` default** | `0` (off) | **`1` (on by default)**; `-prune` requires `-txindex=0` |
| **Multi-wallet RPC URI** | `/wallet/<name>` | **Not supported** — single `"/"` endpoint, single wallet per `firod` |
| **RPC TLS (`-rpcssl`)** | Removed | **Removed** — passing `-rpcssl` fails at startup; plain HTTP only |

## 1. Three-era block headers and `ZC_GENESIS_BLOCK_TIME`

A Bitcoin header parser fails on Firo mainnet after December 2018 (MTP) and October 2021 (FiroPoW). In `src/primitives/block.h`, `CBlockHeader::SerializationOp` branches on `nTime`:

1. **Legacy era (80 bytes):** `nVersion (4)` + `hashPrevBlock (32)` + `hashMerkleRoot (32)` + `nTime (4)` + `nBits (4)` + `nNonce (4)`.
2. **MTP era (`nTime >= nMTPSwitchTime` and `< nPPSwitchTime`):** Legacy 80 bytes plus `nVersionMTP (4)`, `mtpHashValue (32)`, `reserved[0] (32)`, `reserved[1] (32)` (180 bytes total), followed on the wire by `CMTPHashData` (which may be stripped to 16 zero bytes). Crucially, `CMTPHashData` is **omitted when `SER_GETHASH` is set**, so the block hash only commits to the 180-byte fixed MTP header.
3. **ProgPoW / FiroPoW era (`nTime >= nPPSwitchTime`):** Replaces `nNonce (4)` with `nHeight (4)`, `nNonce64 (8)`, and `mix_hash (32)` (120 bytes total).

!!! warning "Genesis timestamp special case (`ZC_GENESIS_BLOCK_TIME`)"
    Both `IsMTP()` and `IsProgPow()` explicitly check `nTime > ZC_GENESIS_BLOCK_TIME` (`1414776286`, `2014-10-31 17:24:46 UTC`) before comparing against `nMTPSwitchTime` or `nPPSwitchTime`. This ensures genesis blocks—including on devnet where `nMTPSwitchTime = 0`—always serialize as 80-byte Legacy headers.

See [Blocks and proof of work](../protocol/blocks-and-pow.md) for full byte layouts and FiroPoW DAG rules.

## 2. Version 3 special transactions

Bitcoin Core treats `nVersion` as a plain 32-bit signed integer. Firo adopts Dash DIP2 (`src/primitives/transaction.h`):

- The wire header reads a 32-bit little-endian integer `n32bitVersion`.
- `nVersion = (int16_t)(n32bitVersion & 0xffff)` and `nType = (int16_t)((n32bitVersion >> 16) & 0xffff)`.
- When `nVersion >= 3` and `nType != TRANSACTION_NORMAL (0)`, a `CompactSize`-prefixed `vExtraPayload` byte vector is appended **after** `nLockTime`.
- Negative `nVersion` is rejected; `vExtraPayload` is capped at `230,000` bytes on mainnet since block `1,104,500` (previously `150,000`).
- `nType` values `1`–`7` cover Evolution (masternode registration/updates, `CbTx`, `QcTx`, SporkTx); `8` is disabled Lelantus; `9` is Spark V1; `10` (`TRANSACTION_ALIAS`) is unused and rejected; `11` is **Spark V2 (`TRANSACTION_SPARK_V2`)**.

See [Transactions and scripts](../protocol/transactions-and-scripts.md) for the complete `TxType` table.

## 3. Block weight, size limits, and dust

Although `WITNESS_SCALE_FACTOR = 4` appears as a legacy constant in `src/primitives/transaction.h`, Firo does **not** apply a 4× witness weight discount:

- `MAX_BLOCK_SERIALIZED_SIZE = 2,000,000` bytes and `MAX_BLOCK_WEIGHT = 2,000,000` bytes (`src/consensus/consensus.h`).
- `GetBlockWeight(block)` returns the serialized block size in bytes, and `GetTransactionWeight(tx)` scales linearly with serialized size without SegWit discount.
- `CTxOut::IsDust()` returns `false` in Firo Core (dust check is disabled in `src/primitives/transaction.h`), though standardness and fee-rate rules still govern mempool relay.

## 4. Difficulty retargeting and uncapped tail emission

- **Difficulty (`src/pow.cpp`):** Firo does not use Bitcoin's 2,016-block window or Dash's Dark Gravity Wave 3. It uses `BorisRidiculouslyNamedDifficultyFunction`, an adaptive KGW/Poisson-threshold algorithm that retargets every **12 blocks** (~30 minutes at 2.5-minute spacing) over a dynamic 6-hour to 7-day lookback with `[0.5x, 2x]` average clamping and `[1/3, 3x]` timespan clamping.
- **Supply and subsidy:** `MAX_MONEY = 21,000,000 * COIN` is enforced only as a per-output and per-transaction sanity bound. Total supply is **uncapped**: after Stage 4 (`6.25 FIRO/block` from block `958,655` to `1,798,654`), a permanent **1 FIRO/block tail emission** begins at block `1,798,655`, split 70% Masternodes, 5% Miners, 15% Development Fund, and 10% Community Fund.

## 5. Privacy scripts and `OP_EXCHANGEADDR`

Firo adds five protocol opcodes (`src/script/script.h`):

- `OP_SPARKMINT (0xd1)` — Mints a transparent input amount into a shielded Spark coin commitment.
- `OP_SPARKSMINT (0xd2)` — Shielded mint output created inside a Spark spend (`nValue` must be `0` since Spark Names v2.1).
- `OP_SPARKSPEND (0xd3)` — Marks a Spark spend input (`prevout` is null; proofs live in `vExtraPayload`).
- `OP_EXCHANGEADDR (0xe0)` — 26-byte script `OP_EXCHANGEADDR` + standard 25-byte P2PKH (`EXX...` on mainnet). Consensus (`src/validation.cpp`) forbids coinbase transactions and **any** Spark transaction (both Mint and Spend) from paying an `OP_EXCHANGEADDR` output directly.
- `OP_SPARKNAMEID (0xe1)` — Tagged Community Fund fee output introduced at Spark Names v2.1 (`1,329,000` on mainnet).

## 6. Evolution, LLMQs, ChainLocks, InstantSend, and Dandelion++

- **Deterministic Masternodes (DIP3):** Registered on-chain with `1,000 FIRO` collateral (`ProRegTx`) using **BLS12-381 Legacy scheme** (`LegacySchemeMPL`) operator keys.
- **ChainLocks (`CLSIG`):** Signed by `llmq_400_60` (threshold 240/400). Once a block receives a valid ChainLock, nodes treat it as final and reject competing forks at that height or deeper. Exchanges can rely on ChainLock confirmation rather than waiting for dozens of PoW blocks.
- **InstantSend (`ISLOCK`):** Signed by `llmq_50_60` (threshold 30/50) for both transparent inputs and **Spark spends** (by adapting Spark linking tags into synthetic outpoints via `isutils::AdaptSparkTx`).
- **Dandelion++:** Enabled by default (`-dandelion=1`, forced off on masternodes with `-znode=1`). Relays newly broadcast transactions along a randomized stem phase before fluffing to the public mempool.

## 7. RPC, daemon config, and message signing gotchas

Watch out for these operational traps when adapting Bitcoin tooling:

- **`-txindex=1` is on by default:** You do not need to set `txindex=1` for `getrawtransaction` or ElectrumX. Conversely, enabling `-prune` requires explicitly passing `-txindex=0`.
- **No multi-wallet RPC paths:** All RPC calls go to `POST /` on port `8888`. Sending requests to `/wallet/<name>` returns an error.
- **No `-rpcssl`:** Passing `-rpcssl` aborts `firod` at startup. Use localhost binding, SSH tunnels, or a reverse proxy with TLS.
- **Masternode flags use `znode`:** Configuration uses `-znode=1` and `-znodeblsprivkey=<hex>`, not `-masternode*`.
- **Signed message prefix:** Both transparent `signmessage`/`verifymessage` and Spark address ownership proofs use `"Zcoin Signed Message:\n"` (`0x16` length byte + 22 ASCII characters), **not** `"Firo Signed Message:\n"` or `"Bitcoin Signed Message:\n"`.

## Next steps

- [Review all 4 networks and activation heights](../environment/index.md).
- [Study the 3-era block header and FiroPoW specification](../protocol/blocks-and-pow.md).
- [Inspect v3 transaction types and script opcodes](../protocol/transactions-and-scripts.md).
- [Read the `firod` JSON-RPC reference](../api/firod-json-rpc.md).
- [Follow the exchange integration guide](../integrate/exchange.md) for `EXX...` deposits and ChainLock finality.

*[BLS]: Boneh-Lynn-Shacham
*[DIP]: Dash Improvement Proposal
*[ECDSA]: Elliptic Curve Digital Signature Algorithm
*[KGW]: Kimoto Gravity Well
*[LLMQ]: Long-Living Masternode Quorum
*[MTP]: Merkle Tree Proof
*[P2PKH]: Pay-to-Public-Key-Hash
*[PoW]: proof of work
*[RPC]: remote procedure call
*[SegWit]: Segregated Witness
*[TLS]: Transport Layer Security
*[UTXO]: unspent transaction output
