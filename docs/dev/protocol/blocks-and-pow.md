---
description: "Firo block header formats across Legacy, MTP, and FiroPoW eras, ProgPoW 0.9.4 DAG clamping, Boris difficulty retargeting, block limits, and coinbase subsidies."
---

# Blocks and proof of work

Firo block headers evolved across three distinct wire formats—**Legacy**, **MTP**, and **ProgPoW (FiroPoW)**—dispatched by header timestamp. Any parser, SPV verifier, miner, or indexer must decode the correct layout for each era, handle `ZC_GENESIS_BLOCK_TIME`, and apply Firo's custom difficulty and subsidy rules.

!!! info "Applies to"
    Firo Core `v0.14.18.2` (`src/primitives/block.h`, `src/primitives/block.cpp`, `src/pow.cpp`, `src/validation.cpp`, `src/chainparams.cpp`). Checked December 2026.

## Three-era block header wire format

In `src/primitives/block.h` (`CBlockHeader::SerializationOp`), every header starts with the same 76-byte prefix:

| Offset | Size | Field | Type |
|---:|---:|---|---|
| `0` | `4` | `nVersion` | `int32_t` LE |
| `4` | `32` | `hashPrevBlock` | `uint256` |
| `36` | `32` | `hashMerkleRoot` | `uint256` |
| `68` | `4` | `nTime` | `uint32_t` LE |
| `72` | `4` | `nBits` | `uint32_t` LE |

The remaining bytes depend on `IsProgPow()` and `IsMTP()` (`src/primitives/block.cpp`):

```cpp
bool CBlockHeader::IsMTP() const {
    return (nTime > ZC_GENESIS_BLOCK_TIME && nTime >= Params().GetConsensus().nMTPSwitchTime);
}

bool CBlockHeader::IsProgPow() const {
    return (nTime > ZC_GENESIS_BLOCK_TIME && nTime >= Params().GetConsensus().nPPSwitchTime);
}
```

### The `ZC_GENESIS_BLOCK_TIME` decoding rule

`ZC_GENESIS_BLOCK_TIME` is `1414776286` (`2014-10-31 17:24:46 UTC`). Because `CChainParams()` hashes the genesis block before `Params()` is initialized, `IsMTP()` and `IsProgPow()` short-circuit to `false` whenever `nTime <= ZC_GENESIS_BLOCK_TIME`. On **devnet**, where `nMTPSwitchTime = 0`, skipping this check would misparse the genesis block as an MTP header instead of an 80-byte Legacy header.

### Era 1: Legacy (`!IsProgPow() && !IsMTP()`) — 80 bytes

| Offset | Size | Field | Type |
|---:|---:|---|---|
| `0..76` | `76` | Common prefix | — |
| `76` | `4` | `nNonce` | `uint32_t` LE |

Mainnet historical PoW algorithms during the Legacy era:

1. **Scrypt-N** — Genesis (`0`) to `499`
2. **Lyra2Var** — `500` to `8,191`
3. **Lyra2** — `8,192` to `20,499`
4. **Lyra2Z** — `20,500` to `117,563`

### Era 2: MTP (`!IsProgPow() && IsMTP()`) — 180 bytes (+ `CMTPHashData`)

Active on mainnet from `nMTPSwitchTime = 1544443200` (block `117,564`, December 10, 2018) until `nPPSwitchTime = 1635228000`.

| Offset | Size | Field | Type |
|---:|---:|---|---|
| `0..76` | `76` | Common prefix | — |
| `76` | `4` | `nNonce` | `uint32_t` LE |
| `80` | `4` | `nVersionMTP` | `int32_t` LE (default `0x1000`) |
| `84` | `32` | `mtpHashValue` | `uint256` |
| `116` | `32` | `reserved[0]` | `uint256` |
| `148` | `32` | `reserved[1]` | `uint256` |
| `180` | variable | `mtpHashData` (`CMTPHashData`) | Present on P2P/disk; **omitted under `SER_GETHASH`** |

`CMTPHashData` starts with `hashRootMTP[16]`. When MTP proof data has been stripped (`IsMTPDataStripped()`), `hashRootMTP` is 16 zero bytes and nothing follows it (total header + stripped proof = `196` bytes). When unstripped, `nBlockMTP` and `nProofMTP` follow.

!!! warning "`SER_GETHASH` excludes `mtpHashData`"
    When computing a block's identity hash (`GetHash()`), `CBlockHeader::SerializationOp` checks `!(s.GetType() & SER_GETHASH)` and **does not hash `mtpHashData`**. Only the fixed 180-byte MTP header is hashed.

### Era 3: ProgPoW / FiroPoW (`IsProgPow()`) — 120 bytes

Active on mainnet since `nPPSwitchTime = 1635228000` (block `419,264`, October 26, 2021). Note that `nNonce` (4 bytes) is **absent** and replaced by `nHeight`, `nNonce64`, and `mix_hash`:

| Offset | Size | Field | Type |
|---:|---:|---|---|
| `0..76` | `76` | Common prefix | — |
| `76` | `4` | `nHeight` | `uint32_t` LE |
| `80` | `8` | `nNonce64` | `uint64_t` LE |
| `88` | `32` | `mix_hash` | `uint256` |

## FiroPoW (ProgPoW 0.9.4) and DAG clamping

FiroPoW is Firo's instantiation of **ProgPoW 0.9.4**:

- **Program period:** `period_length = 1` — the pseudo-random math/memory kernel program changes on **every single block**, maximizing ASIC resistance.
- **Hash primitive:** `Keccak-f[800]` (matching ProgPoW 0.9.4) with header hash computed over the 80-byte ProgPoW header pre-image (`nVersion .. nBits || nHeight`, excluding `nNonce64` and `mix_hash`), combined with `nNonce64` and the DAG lookup loop to produce `(mix_hash, final_hash)`.
- **Epoch length:** `1,300` blocks (`epoch = nHeight / 1300`).
- **DAG size formula:** Initial dataset `1.5 GiB` (`1,536 MiB`) growing by `8 MiB` per epoch (`1,536 + 8 * epoch` MiB, rounded down to prime item count).

### Per-network epoch clamping (`nMaxPPEpoch` and `nTerminalPPEpoch`)

To keep FiroPoW mineable on 8 GB consumer GPUs indefinitely, Firo activated DAG epoch clamping at Stage 4.1 (`SPARK_NAME_TRANSFER_*_START_BLOCK`): once `epoch > nMaxPPEpoch`, the DAG epoch is clamped permanently to `nTerminalPPEpoch`.

| Network | Activation height | `nMaxPPEpoch` | `nTerminalPPEpoch` | Clamped DAG size |
|---|---:|---:|---:|---|
| **Mainnet** | `1,205,100` (Nov 2025) | `926` | `650` | `6,736 MiB` (`≈ 6.58 GiB` / `7.06 GB`) |
| **Testnet** | `189,800` | `145` | `100` | `2,336 MiB` (`≈ 2.28 GiB`) |
| **Devnet** | `3,900` | `2` | `1` | `1,544 MiB` (`≈ 1.51 GiB`) |
| **Regtest** | *(when ProgPoW enabled)* | `2` | `1` | `1,544 MiB` (`≈ 1.51 GiB`) |

## Difficulty adjustment: `BorisRidiculouslyNamedDifficultyFunction`

Firo does not use Bitcoin's 2,016-block retarget or Dash's DGW3. Its active retargeting function in `src/pow.cpp` is literally named `BorisRidiculouslyNamedDifficultyFunction`:

- **Target block spacing:** `150` seconds (2.5 minutes) since Stage 3 (`stage3StartTime = 1655380800`, mainnet block `486,221`; previously 5 minutes from block `118,600`, originally 10 minutes).
- **Retarget cadence:** Every **12 blocks** (~30 minutes at 2.5-minute spacing). Between retarget heights, `nBits` stays equal to the previous block's `nBits`.
- **Adaptive lookback window:** Walks backward from `BlockLastSolved` over a minimum lookback of **6 hours** up to a maximum of **7 days**, maintaining a running average of compact target values (`bnPastTargetAverage`). At each step past `PastBlocksMin`, it computes `nBlockTimeRatio = nTargetSeconds / nActualSeconds` and stops early if the ratio crosses the precomputed Poisson confidence bounds (`SlowBlocksLimit[nPastBlocks - 1]` or `FastBlocksLimit[nPastBlocks - 1]`).
- **Two-stage damping:**
  1. `bnPastTargetAverage` is clamped to `[prevTarget / 2, prevTarget * 2]` (at most a 2× change in the baseline target).
  2. `nActualSeconds` is clamped to `[nTargetSeconds / 3, 3 * nTargetSeconds]` before scaling `bnNew = bnPastTargetAverage * nActualSeconds / nTargetSeconds` (at most a 3× step from the clamped average).
  3. Final `bnNew` is capped by `bnProofOfWorkLimit`.

## Block size, weight, and coinbase rules

- **Block size and weight (`src/consensus/consensus.h`):**
  - `MAX_BLOCK_SERIALIZED_SIZE = 2,000,000` bytes
  - `MAX_BLOCK_WEIGHT = 2,000,000` bytes
  - There is **no 4× witness weight discount**: `GetBlockWeight(block)` equals the serialized block size in bytes.
- **Coinbase transaction (`CbTx`):**
  - Since `DIP0003Height` (`278,300` on mainnet), `block.vtx[0]` must be a v3 special transaction with `nType = TRANSACTION_COINBASE (5)`.
  - Because `CbTx` carries `nHeight` in its extra payload, the coinbase `scriptSig` minimum length drops from 2 bytes to 1 byte (max 100 bytes).
  - Coinbase outputs **cannot** pay an `OP_EXCHANGEADDR` (`EXX...`) script.
  - Coinbase outputs require `COINBASE_MATURITY = 100` confirmations before spending.

### Stage 4 and tail emission subsidy schedule (mainnet)

| Era | Mainnet height range | Total block subsidy | Masternodes (70%) | Miners (5%) + fees | Dev Fund (15%) | Community Fund (10%) |
|---|---|---:|---:|---:|---:|---:|
| **Stage 4** | `958,655` – `1,798,654` (`840,000` blocks) | `6.25 FIRO` | `4.375 FIRO` | `0.3125 FIRO` | `0.9375 FIRO` | `0.625 FIRO` |
| **Tail emission** | `1,798,655` onward (permanent) | `1.00 FIRO` | `0.70 FIRO` | `0.05 FIRO` | `0.15 FIRO` | `0.10 FIRO` |

Mainnet consensus fund addresses (`src/chainparams.cpp`):

- **Development Fund (15%):** `a7GJ9bYfbZqvXmEmxzxZyZYtUTQmzckpjG` since Stage 4.1 (block `1,205,100`, November 2025; previously `aLgRaYSFk6iVw2FqY1oei8Tdn2aTsGPVmP`).
- **Community Fund (10%):** `aFA2TbqG9cnhhzX5Yny2pBJRK5EaEqLCH7` (also receives Spark Name registration/renewal fees since block `1,205,100`).

`MAX_MONEY = 21,000,000 * COIN` is enforced strictly as a per-output and per-transaction upper bound; cumulative coin supply is **uncapped**.

## Next steps

- [Inspect transaction wire formats and Firo opcodes](transactions-and-scripts.md).
- [Review Evolution `CbTx` and ChainLocks finality](evo-and-llmq.md).
- [Compare activation heights across all 4 networks](../environment/index.md).
- [Configure mining pools and Firominer](../operate/mining-and-pools.md).

*[ASIC]: application-specific integrated circuit
*[DAG]: directed acyclic graph
*[DGW3]: Dark Gravity Wave 3
*[DIP]: Dash Improvement Proposal
*[GPU]: graphics processing unit
*[LE]: little-endian
*[MTP]: Merkle Tree Proof
*[P2P]: peer-to-peer
*[PoW]: proof of work
*[SPV]: simplified payment verification
