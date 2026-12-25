---
description: "Firo Evolution protocol specification: DIP2/DIP3 masternodes, BLS12-381 Legacy scheme, PoSe penalties, LLMQs, ChainLocks, InstantSend with Spark, Sporks, and Dandelion++."
---

# Evolution, LLMQs, and Dandelion++

Firo layers Dash's **Evolution** deterministic masternode architecture (DIP2, DIP3, and DIP6/DIP8 LLMQs) on top of PoW to provide 1-block **ChainLocks** finality and 0-conf **InstantSend** locks (including for Spark spends), while using **Dandelion++** to obfuscate transaction origin at the P2P layer.

!!! info "Applies to"
    Firo Core `v0.14.18.2` (`src/evo/`, `src/llmq/`, `src/bls/`, `src/dandelion.cpp`, `src/chainparams.cpp`). Checked December 2026.

## DIP2 / DIP3 deterministic masternode transactions

Every Evolution state change is a `nVersion = 3` special transaction carrying its payload in `vExtraPayload` (active on mainnet since `DIP0003Height = 278,300`, enforced from `284,400`):

| `nType` | Payload | Purpose |
|---:|---|---|
| `1` | `ProRegTx` | Registers a masternode backed by a `1,000 FIRO` collateral UTXO (`15` confirmations on mainnet; or inline in the same tx). Commits owner, voting, operator BLS public key, payout script, IPv4:port (`8168` on mainnet), and operator reward share. |
| `2` | `ProUpServTx` | Signed by the **operator BLS key**. Updates IPv4:port or operator payout address, and resets a PoSe-banned masternode back to active (`PoSeBanHeight = -1`). |
| `3` | `ProUpRegTx` | Signed by the **owner ECDSA key**. Rotates the operator BLS public key, voting key, or owner payout script. |
| `4` | `ProUpRevTx` | Signed by the **operator BLS key**. Permanently revokes the operator's own key (with a reason code), pausing service until the owner registers a new operator via `ProUpRegTx`. |
| `5` | `CbTx` | Block coinbase payload committing `nHeight`, `merkleRootMNList` (Deterministic MN List Merkle root), and `merkleRootQuorums` (active LLMQ commitments root). |
| `6` | `QcTx` | Finalized LLMQ Distributed Key Generation (DKG) commitment (`CFinalCommitment`) mined into a block during the quorum's mining window. |

### Key separation and collateral rules

- **Owner key (ECDSA, `CKeyID`):** Controls `ProUpRegTx` updates. **Cannot** be reused as the collateral address or the payout address.
- **Voting key (ECDSA, `CKeyID`):** Reserved for governance voting. **Cannot** be reused as the collateral or payout address.
- **Operator key (BLS12-381):** Runs on the hot masternode (`-znode=1`, `-znodeblsprivkey=<hex>`). Signs DKG messages, `CLSIG`, `ISLOCK`, `ProUpServTx`, and `ProUpRevTx`. Cannot touch the `1,000 FIRO` collateral.
- **Payout script:** Standard P2PKH or P2SH receiving the 70% masternode block reward share.
- **Collateral:** Exactly `1,000 FIRO`; spending the collateral outpoint immediately removes the masternode from the Deterministic MN List.

## BLS12-381 Legacy scheme (`LegacySchemeMPL`)

!!! danger "Firo uses BLS12-381 **Legacy** scheme, NOT IETF/Basic scheme"
    Firo Core (`bls-dash 1.1.0` + Relic) uses Dash's **Legacy** BLS12-381 scheme (`LegacySchemeMPL`), which is **wire-incompatible** with standard IETF BLS12-381 (`BasicSchemeMPL` / Zcash / Ethereum 2.0) libraries.

Exact differences required for interoperability:

- **Key and signature sizes:** `32`-byte secret key (big-endian scalar), `48`-byte G1 public key, `96`-byte G2 signature.
- **G2 coordinate order:** Relic Legacy serializes G2 points as **`x.c0 || x.c1`** (48 B + 48 B), whereas IETF/Zcash uses `x.c1 || x.c0`.
- **Sign and infinity flags:** Byte `0` uses bit **`0x80`** as the sign bit (testing `y.c1 > (p - 1) / 2`, or `y.c0` if `y.c1 == 0`) with no separate IETF `0x20` sign flag; point at infinity is `0xc0` followed by zero bytes.
- **Hash-to-curve:** Uses Relic's **`ep2_map_legacy`** (Shallue–van de Woestijne map + Budroni-Pintore cofactor clearing), **not** RFC 9380 `expand_message_xmd`.
- **Threshold aggregation:** Uses Shamir secret sharing over BLS12-381 scalars with Lagrange interpolation at `0` for quorum threshold signature recovery.

## Deterministic MN List, `MnListDiff`, and PoSe penalties

- **Deterministic MN List (`CDeterministicMNList`):** Computed deterministically at every block from `ProRegTx` / `ProUp*` transactions and collateral spends. Light clients and SPV verifiers can sync the active masternode and quorum sets incrementally using P2P `getmnlistd` / `mnlistdiff` messages (`CMNListDiff`) anchored to `CbTx.merkleRootMNList` and `CbTx.merkleRootQuorums`.
- **Proof-of-Service (PoSe) scoring (`src/evo/deterministicmns.cpp`):**
  - **Ban threshold:** `GetMaxPenaltyScore() = max(100, totalRegisteredMNs)`.
  - **DKG failure penalty:** Whenever a mined LLMQ final commitment marks a quorum member invalid (bad or missing DKG contribution), `PoSePunish` adds `CalcPenalty(66)` (**+66%** of the maximum penalty score). Two unrecovered DKG failures exceed `100%` and trigger a PoSe ban (`nPoSeBanHeight` set), removing the node from payouts and future quorums.
  - **Decay:** Active (non-banned) masternodes with a non-zero penalty decay by **`-1` per block**.
  - **Revival:** A banned masternode stays banned indefinitely until the operator submits a valid `ProUpServTx` (`protx update_service`).

## Long-Living Masternode Quorums (LLMQs)

All five quorum types defined in `src/chainparams.cpp`:

| Quorum name | Type ID | Size (`n`) | Min size | Threshold (`t`) | DKG interval (blocks) | Mining window (blocks) | Active quorums | Primary role |
|---|---:|---:|---:|---:|---:|---|---:|---|
| **`llmq_50_60`** | `LLMQ_50_60` | `50` | `40` | `30` (60%) | `18` | `10`–`16` | `16` | **Mainnet InstantSend** (`ISLOCK`) |
| **`llmq_400_60`** | `LLMQ_400_60` | `400` | `300` | `240` (60%) | `144` | `20`–`28` | `4` | **Mainnet ChainLocks** (`CLSIG`) |
| **`llmq_400_85`** | `LLMQ_400_85` | `400` | `350` | `340` (85%) | `288` | `20`–`48` | `4` | High-threshold signalling (defined on mainnet) |
| **`llmq_10_70`** | `LLMQ_10_70` | `10` | `8` | `7` (70%) | `24` | `10`–`18` | `2` | **Testnet** ChainLocks and InstantSend |
| **`llmq_5_60`** | `LLMQ_5_60` | `5` | `3` | `3` (60%) | `24` | `10`–`18` | `2` | **Devnet / Regtest** ChainLocks and InstantSend |

## ChainLocks (`CLSIG`)

Enforced on mainnet since `DIP0008Height = 341,100` (`src/llmq/quorums_chainlocks.cpp`):

- **Signing request ID:** `requestId = SHA256d("clsig" || int32_t(nHeight))` (`SerializeHash(std::make_pair("clsig", nHeight))`).
- **Signed message hash:** `msgHash = blockHash`.
- **Safe-transaction gate (`WAIT_FOR_ISLOCK_TIMEOUT = 600` seconds):** Before signing a newly mined block, quorum members verify that every non-coinbase transaction in the block is either already InstantSend-locked or has been known to the node for at least **600 seconds (10 minutes)** (`IsTxSafeForMining`). This prevents a secret miner from mining a conflicting private transaction and immediately ChainLocking it ahead of an active InstantSend lock.
- **Reorg invalidation:** Once a valid `CLSIG` for `(nHeight, blockHash)` is recovered by `llmq_400_60` (240/400 shares), every node enforces `EnforceBestChainLock()`: any competing block at `nHeight` (or fork branching before `nHeight`) fails `HasConflictingChainLock` and is invalidated, eliminating 51% reorg attacks beyond 1 confirmation.

## InstantSend (`ISLOCK`) and `isutils::AdaptSparkTx`

```mermaid
flowchart LR
    TX["Incoming Transaction"] --> CHECK{"IsSparkSpend()?"}
    CHECK -->|"No (transparent)"| UTXO["Lock each vin[i].prevout<br/>(txid, vout)"]
    CHECK -->|"Yes (txType 9 or 11)"| ADAPT["isutils::AdaptSparkTx()<br/>Extract spent linking tags T"]
    ADAPT --> SYNTH["Synthetic CTxIn per tag:<br/>prevout.hash = GetLTagHash(T)<br/>prevout.n = 0, scriptSig = 34B T"]
    UTXO --> QUORUM["llmq_50_60 threshold sign<br/>(30/50) -> ISLOCK"]
    SYNTH --> QUORUM
```

Enforced in block filtering on mainnet since block `421,150` (`nInstantSendBlockFilteringStartHeight`, `src/llmq/quorums_instantsend.cpp`):

- **Transparent inputs:** `llmq_50_60` members sign each input outpoint `(prevout.hash, prevout.n)` -> `txid`. Once 30/50 shares lock every input to the same `txid`, a recovered `ISLOCK` is broadcast across P2P within seconds.
- **Spark spend adaptation (`isutils::AdaptSparkTx`):** Because Spark spends have a single null `prevout`, `AdaptSparkTx` parses the `SpendTransaction` payload and replaces `vin` with one synthetic `CTxIn` per consumed linking tag `T` (`prevout.hash = primitives::GetLTagHash(T)`, `prevout.n = 0`, `scriptSig = 34-byte serialized T`, `nType = INSTANTSEND_ADAPTED_TX`) while keeping `tx.GetHash()` unchanged. The InstantSend quorum locks these synthetic linking-tag outpoints identically to transparent UTXOs, giving Spark spends 0-conf double-spend protection.

## Evo Sporks sunset

On-chain Evolution Sporks (`TRANSACTION_SPORK = 7`) were active on mainnet from block `336,888` until **`nEvoSporkStopBlock = 1,028,515`** (sunsetted). Any `TRANSACTION_SPORK` past `nEvoSporkStopBlock` is rejected as `bad-txns-type`.

## Dandelion++ transaction propagation

Enabled by default on all non-masternode nodes (`-dandelion=1`; forced to `0` when `-znode=1` so masternodes maintain full mempool visibility for InstantSend and ChainLocks):

1. **Stem phase (`MSG_DANDELION_TX`):** Newly originated transactions are forwarded to a single randomly chosen outbound peer from a small routing table of **`2` outbound destinations** (`DANDELION_MAX_DESTINATIONS = 2`), which is shuffled every **`600` seconds** (`DANDELION_SHUFFLE_INTERVAL`).
2. **Probabilistic fluff:** At each stem hop, the receiving node flips a weighted coin with **`10%` fluff probability** (`DANDELION_FLUFF = 10`) to transition the transaction into normal Bitcoin flooding (`MSG_TX`).
3. **Embargo timer:** To prevent black-holing by uncooperative stem peers, each stem node starts a randomized embargo timer of **`10s + Poisson(20s)`** on mainnet (`DANDELION_EMBARGO_MINIMUM = 10`, `DANDELION_EMBARGO_AVG_ADD = 20`). If the transaction has not been observed fluffed before the embargo expires, the node fluffs it publicly.

## Next steps

- [Review all 4 networks and LLMQ activation heights](../environment/index.md).
- [Inspect `firod` RPC methods for `protx`, `quorum`, and ChainLock status fields](../api/firod-json-rpc.md).
- [Use ChainLocks and InstantSend in exchange integrations](../integrate/exchange.md) and [BTCPay Server](../integrate/merchants-btcpay.md).
- [Run a production node or masternode](../operate/production-node.md).

*[BLS]: Boneh-Lynn-Shacham
*[DIP]: Dash Improvement Proposal
*[DKG]: distributed key generation
*[ECDSA]: Elliptic Curve Digital Signature Algorithm
*[LLMQ]: Long-Living Masternode Quorum
*[P2P]: peer-to-peer
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[PoSe]: Proof of Service
*[PoW]: proof of work
*[RFC]: Request for Comments
*[RPC]: remote procedure call
*[SPV]: simplified payment verification
*[UTXO]: unspent transaction output
