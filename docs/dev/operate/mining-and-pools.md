---
description: "Operating solo FiroPoW mining against firod and designing Firo mining pools: Stage 4 coinbase outputs, IsTxSafeForMining, epoch 650 DAG clamp, and Stratum compatibility."
---

# Mining and pool infrastructure

!!! info "Applies to"
    Firo Core `v0.14.18.2` and Firominer `v1.6.0` (Checked December 2026).

!!! abstract "In short"
    Solo miners point `firominer` `v1.6.0` at a local `firod` node over `getwork://` using `getblocktemplate` and `pprpcsb` (with optional `--coinbase-message` up to 80 UTF-8 bytes); mining pools must construct Stage 4 mandatory coinbase outputs (70% masternode, 15% Dev Fund, 10% Community Fund, 5% miner + fees), respect `IsTxSafeForMining` InstantSend/ChainLock filtering, and handle FiroPoW's 1-block program period and epoch 650 DAG clamp.

## Solo mining against `firod`

`firod` exposes two ways to mine FiroPoW blocks directly:

1. **Daemon-assembled ProgPoW work (`getblocktemplate` + `pprpcsb`)**: Used by `firominer` in `getwork://` mode. `firod` builds the full block (including mandatory masternode, Dev Fund, and Community Fund coinbase outputs), caches up to `64` recent templates in `mapPPBlockTemplates`, returns the ProgPoW `header_hash` and `target`, and accepts solutions via `pprpcsb "<header_hash>" "<mix_hash>" "<nonce>"`.
2. **Full custom block submission (`getblocktemplate` + `submitblock`)**: Used by mining pools and custom stratum servers that assemble coinbase transactions, merkle trees, and extranonces themselves before submitting the complete serialized block hex via `submitblock`.

### `firo.conf` for solo mining

```ini
server=1
listen=1
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
rpcport=8888
rpcauth=miner:<salt>$<hmac_sha256_hash>
```

### Launching `firominer` `v1.6.0` in solo mode

`firominer` `v1.6.0` requires `-r` / `--reward-address` (a **standard transparent `a...` address**, never an `EXX...` Exchange address or Spark `sm1...` address, because consensus forbids coinbase payouts to `OP_EXCHANGEADDR` and coinbase outputs are transparent) and `--firopow-network` matching the daemon's chain (`mainnet`, `testnet`, `devnet`, or `regtest`):

```bash
# NVIDIA (CUDA) solo mining on mainnet
firominer -U \
  -P getwork://miner:your_rpc_password@127.0.0.1:8888 \
  --firopow-network mainnet \
  -r aYourTransparentMinerAddress... \
  --coinbase-message "solo-rig-01"

# AMD / OpenCL solo mining on testnet
firominer -G \
  -P getwork://miner:your_rpc_password@127.0.0.1:18888 \
  --firopow-network testnet \
  -r TYourTestnetTransparentAddress...
```

(Because `-P` embeds the RPC password in argv, it is visible to local process listings and shell history—use a dedicated `rpcauth` credential on loopback.)

### Custom `coinbase_message` (`v0.14.18.2`)

Firo Core `v0.14.18.2` adds an optional `"coinbase_message"` parameter to `getblocktemplate` (exposed in `firominer` `v1.6.0` as `--coinbase-message <text>`):

- **Limit**: At most `80` valid UTF-8 bytes (`MAX_COINBASE_MESSAGE_SIZE = 80` in `src/rpc/mining.cpp`).
- **Solo-only**: `firominer` rejects `--coinbase-message` when connected to a Stratum pool because pools construct their own coinbase `scriptSig`.
- **Direct JSON-RPC usage**:

```bash
firo-cli getblocktemplate '{"coinbase_message": "pool-tag-example"}'
```

When accepted, `getblocktemplate` echoes `"coinbase_message"` in its response alongside the standard template fields.

## Pool architecture considerations

Building or adapting a Stratum pool (such as Yiimp, Miningcore, or a custom pool server) for Firo requires four Firo-specific consensus and mempool rules beyond standard Bitcoin/ProgPoW pools.

### 1. Mandatory Stage 4 coinbase outputs and `CbTx` payload

Every mainnet block in Stage 4 (blocks `958,655`–`1,798,654` at `6.25 FIRO` subsidy; permanent `1.0 FIRO` tail emission starting at block `1,798,655`) **must** split the block subsidy across four recipients in the coinbase transaction:

| Share | Stage 4 amount (`6.25 FIRO`) | Tail emission (`1.0 FIRO`) | Destination |
| --- | --- | --- | --- |
| **70% Masternodes** | `4.375 FIRO` | `0.70 FIRO` | Deterministic payee returned in `getblocktemplate`'s `znode` array (`znode_payments_enforced: true`). |
| **15% Development Fund** | `0.9375 FIRO` | `0.15 FIRO` | Mainnet `a7GJ9bYfbZqvXmEmxzxZyZYtUTQmzckpjG` (since Stage 4.1 block `1,205,100`). |
| **10% Community Fund** | `0.625 FIRO` | `0.10 FIRO` | Mainnet `aFA2TbqG9cnhhzX5Yny2pBJRK5EaEqLCH7`. |
| **5% Miner (+ tx fees)** | `0.3125 FIRO` + fees | `0.05 FIRO` + fees | Pool's transparent payout address (`a...` / `3...`, never `EXX...`). |

In addition, Firo coinbase transactions are **special transactions** (`nVersion = 3`, `nType = 5` `TRANSACTION_COINBASE` / `CbTx`) carrying the deterministic masternode list merkle root and quorum commitment merkle root in `vExtraPayload`. Always copy `coinbase_payload` verbatim from `getblocktemplate` into the assembled coinbase transaction—modifying or dropping `vExtraPayload` causes `submitblock` to reject the block immediately.

!!! warning "Read mandatory outputs dynamically from `getblocktemplate`"
    Do not hardcode the masternode payee or assume static addresses across forks. Parse `znode` and the mandatory community/development payout outputs (and `coinbase_payload`) directly from every `getblocktemplate` response so pool coinbase construction remains valid across masternode rotations and subsidy transitions.

### 2. ChainLocks and InstantSend mempool filtering (`IsTxSafeForMining`)

During template construction (`BlockAssembler::TestPackageTransactions` in `src/miner.cpp`), `firod` filters mempool transactions through `CChainLocksHandler::IsTxSafeForMining(txid)`:

- When ChainLocks and InstantSend block filtering are active (mainnet height `>= 421,150`), a newly seen mempool transaction is **withheld from block templates** until either:
  - The InstantSend quorum (`llmq_50_60`) locks it (`IsLocked(txid) == true`), OR
  - It has been in the node's mempool for at least `WAIT_FOR_ISLOCK_TIMEOUT = 600` seconds (10 minutes).
- `firod` also filters out Spark spends whose transaction format is disallowed at the next block height (`spark::IsSparkSpendFormatAllowed`).
- Pools that pull transaction lists directly from `getblocktemplate` inherit these safety checks automatically. Pools that manually inject unconfirmed mempool transactions outside `getblocktemplate` risk producing blocks rejected by peers due to InstantSend conflicts.

### 3. FiroPoW parameters and epoch 650 DAG clamp

Pool share verifiers (Ethash/ProgPoW C/C++/Rust/Go libraries) must match Firo's exact FiroPoW (ProgPoW `0.9.4`) constants:

| Parameter | Value |
| --- | --- |
| Algorithm | ProgPoW `0.9.4` (FiroPoW variant) |
| Program period (`period_length`) | `1` block (the random inner-loop program changes on every single block height) |
| Epoch length | `1,300` blocks |
| Initial DAG size | `1.5 GiB` + `8 MiB` per epoch |
| **DAG memory clamp** (activated block `1,205,100`) | `nMaxPPEpoch = 926` -> clamped to `nTerminalPPEpoch = 650` (`6,736 MiB ≈ 6.58 GiB`) |
| Retarget algorithm | `BorisRidiculouslyNamedDifficultyFunction` every `12` blocks (~30 min at 2.5-min spacing) |
| Block header size | `120` bytes (`80`-byte base header + `40`-byte ProgPoW extra fields: `nHeight`, `nNonce64`, `mix_hash`) |
| Coinbase maturity | `100` blocks (`~4.17` hours) |

!!! danger "Verify epoch 650 DAG clamping in pool share validators"
    Starting at epoch `927` (`epoch > nMaxPPEpoch`, i.e., `height >= 927 * 1300 = 1,205,100`), Firo clamps DAG memory growth to epoch `650` (`ethash_clamp_memory_usage(926, 650)`). Ensure both pool share-validation daemons and miner binaries include this clamp so share verification matches `firod` and 8 GB GPUs remain supported indefinitely.

### 4. Stratum compatibility with Firominer `v1.6.0`

Firominer `v1.6.0` (`libpoolprotocols/PoolURI.cpp`) supports:

- Auto-detected Stratum schemes: `stratum://`, `stratums://` (TLS), `stratumss://` (TLS 1.2+).
- Explicit Stratum protocol variants: `stratum+tcp://`, `stratum1+tcp://`, `stratum2+tcp://`, `stratum3+tcp://`, plus corresponding `+tls://`, `+tls12://`, and `+ssl://` transports.
- Because `period_length = 1` changes the ProgPoW program on every block, pools must send `height` with every new job and issue fresh work promptly on `zmqpubhashblock` / `blocknotify` events to minimize stale shares (especially with Firo's 2.5-minute block time and ChainLock finality).

## Next steps

- [Blocks and FiroPoW protocol details](../protocol/blocks-and-pow.md)
- [Mine with Firominer (user guide)](../../user/mining/firominer.md)
- [Production `firod` node](production-node.md)
- [JSON-RPC API reference](../api/firod-json-rpc.md)

*[DAG]: Directed Acyclic Graph
*[GPU]: Graphics Processing Unit
*[LLMQ]: Long-Living Masternode Quorum
*[PoW]: Proof-of-Work
*[RPC]: remote procedure call
*[TLS]: Transport Layer Security
*[UTF-8]: Unicode Transformation Format - 8-bit
*[VRAM]: Video Random Access Memory
*[ZMQ]: ZeroMQ
