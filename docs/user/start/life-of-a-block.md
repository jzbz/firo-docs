---
description: "Step-by-step lifecycle of a Firo transaction and block: Dandelion++ relay, InstantSend 0-conf locks including Spark, FiroPoW mining, ChainLocks 1-block finality, and block reward distribution."
---

# Life of a transaction and a block

!!! abstract "In short"
    When a wallet broadcasts a Firo transaction, **Dandelion++** obscures its network origin before gossiping it across peers. Within seconds, an **InstantSend** masternode quorum (`llmq_50_60`) locks the transaction's inputs—whether transparent UTXOs or Spark linking tags. A **FiroPoW** GPU miner includes the transaction in a block (targeting 2.5 minutes), a **ChainLock** quorum (`llmq_400_60`) signs that block for 1-block finality, and the block's coinbase splits the subsidy `70% / 5% / 15% / 10%`.

## End-to-end flow

```mermaid
sequenceDiagram
    participant W as "Sender Wallet"
    participant D as "Dandelion++ Stem Peers"
    participant P as "P2P Network"
    participant IS as "InstantSend Quorum (llmq_50_60)"
    participant M as "FiroPoW GPU Miner"
    participant CL as "ChainLock Quorum (llmq_400_60)"

    W->>D: "Broadcast tx (stem phase)"
    D->>P: "Fluff broadcast (public gossip)"
    P->>IS: "Validate inputs / Spark linking tags"
    IS-->>P: "Broadcast ISLOCK (0-conf lock, seconds)"
    P->>M: "Collect locked & valid mempool txs"
    M->>P: "Mine FiroPoW block (~2.5 min target)"
    P->>CL: "Validate block & reward split"
    CL-->>P: "Broadcast CLSIG (1-block finality)"
```

## Stage 1: Network privacy with Dandelion++

On a standard peer-to-peer network, a new transaction is broadcast to every connected peer at once. Network observers running listening nodes can often guess which IP address originated a transaction by watching where it appears first.

Firo enables **Dandelion++** by default on regular nodes (`-dandelion=1`; masternodes disable it automatically because `-znode=1` forces `-dandelion=0`). Transaction propagation happens in two phases:

1. **Stem phase**: The originating node picks one of two randomly selected outbound stem peers (shuffled roughly every 600 seconds) and forwards the transaction privately along a single path. At each hop, the receiving node either forwards it to another stem peer or transitions to the fluff phase (with a `10%` fluff probability per hop, backed by a `10s + Poisson(20s)` embargo timer on mainnet so transactions never stall).
2. **Fluff phase**: Once a node decides to fluff, it announces the transaction normally to all of its peers across the network.

To outside observers, the transaction appears to originate from the fluff node rather than the sender's wallet. For even stronger IP-level privacy, Firo Core and Campfire both support routing peer traffic over Tor.

## Stage 2: InstantSend lock (`llmq_50_60`)

As soon as the transaction enters the public mempool, Firo's **InstantSend** system kicks in—without requiring extra fees or special opt-in flags.

- **Quorum selection**: Mainnet uses the `llmq_50_60` quorum type—50 deterministic masternodes selected deterministically via Distributed Key Generation (DKG) every 18 blocks.
- **What gets locked**: For transparent transactions, the quorum checks and locks each input UTXO. For **Spark transactions**, Firo adapts each Spark input's unique **linking tag** (via `isutils::AdaptSparkTx`) so InstantSend locks Spark spends using the exact same anti-double-spend mechanism as transparent UTXOs.
- **Threshold signature**: Once at least `30` of the `50` quorum members (`60%`) sign the lock, they broadcast a combined BLS threshold signature (`ISLOCK`) across the network.

An `ISLOCK` typically arrives within a few seconds. Once a wallet sees a valid `ISLOCK`, the network rejects any conflicting transaction attempting to spend the same transparent UTXO or Spark linking tag—even before the first block is mined. InstantSend enforcement has been active in block filtering on mainnet since block `421,150`.

!!! note "Zero-confirmation vs. one-confirmation finality"
    InstantSend makes 0-confirmation payments practical for retail and everyday transfers. For high-value settlements or exchange deposits, waiting for 1 block plus its ChainLock adds full blockchain finality on top of the InstantSend lock.

## Stage 3: FiroPoW mining

While transactions wait in the mempool, GPU miners compete to assemble the next valid block:

- **Block template**: Miners select transactions from the mempool, prioritizing valid fee-paying transactions and respecting InstantSend locks as well as consensus limits (such as the `2,000,000`-byte serialized block size cap and the `100,000 FIRO`/block transparent-output limit on Spark spends).
- **Proof-of-work**: Miners hash the block header using **FiroPoW** (ProgPoW 0.9.4), which pulls pseudo-random reads from a ~`6.58 GiB` DAG in GPU memory and changes its compute sequence every block (`period_length = 1`).
- **Block cadence and difficulty**: Mainnet targets **2.5 minutes (`150` seconds)** per block. Difficulty adjusts every 12 blocks (~30 minutes) using Firo's adaptive lookback algorithm (`BorisRidiculouslyNamedDifficultyFunction`, examining between 6 hours and 7 days of history with damping bounds to prevent sudden oscillations).

When a miner finds a header hash below the current difficulty target, the miner broadcasts the new block to the peer-to-peer network.

## Stage 4: ChainLock finality (`llmq_400_60`)

In pure proof-of-work networks, a newly mined block can still be orphaned if another miner builds a longer secret chain (a 51% attack or selfish mining reorganization). Firo eliminates this threat with **ChainLocks**, enforced on mainnet since block `341,100`.

1. **First-seen signing**: Members of the active `llmq_400_60` quorum—400 masternodes formed via DKG every 144 blocks—validate the newly received block and sign the first valid block hash they see at that height.
2. **Threshold aggregation**: When at least `240` of the `400` members (`60%`) agree on the same block, the quorum produces a single BLS threshold signature called a **ChainLock signature (`CLSIG`)** and broadcasts it to all nodes.
3. **Finality rule**: Every Firo node enforces a consensus rule refusing to reorganize past a valid `CLSIG`. A single mined block with a valid ChainLock is effectively final, protecting exchanges, merchants, and everyday users against 51% chain reorganizations.

## Stage 5: Block reward distribution

Every block's first transaction—the **coinbase transaction**—creates the new block subsidy and pays out collected transaction fees. Nodes reject any block whose coinbase does not pay every required share to the exact satoshi.

Under Stage 4 / Stage 4.1 tokenomics (blocks `958,655` through `1,798,654`), the block subsidy is `6.25 FIRO` (transitioning to a permanent `1 FIRO` tail emission at block `1,798,655`), split as follows:

| Recipient | Share | Current amount (`6.25 FIRO`) | Tail emission (`1 FIRO`) | Notes |
| --- | --- | --- | --- | --- |
| Deterministic masternode | `70%` | `4.375 FIRO` | `0.70 FIRO` | Paid to the next eligible masternode in the deterministic payment queue |
| Block miner | `5%` | `0.3125 FIRO` | `0.05 FIRO` | Plus `100%` of transaction fees in the block |
| Development Fund | `15%` | `0.9375 FIRO` | `0.15 FIRO` | Mainnet address `a7GJ9bYfbZqvXmEmxzxZyZYtUTQmzckpjG` |
| Community Fund | `10%` | `0.625 FIRO` | `0.10 FIRO` | Mainnet address `aFA2TbqG9cnhhzX5Yny2pBJRK5EaEqLCH7` |

Newly minted coinbase outputs require **`100` confirmations** (`COINBASE_MATURITY = 100`, ~4 hours 10 minutes) before miners, masternode operators, or fund custodians can spend them. Regular user transactions (both transparent and Spark) can be spent after just **`1` confirmation** (provided the Spark cover set holds at least 2 coins).

## Next steps

- [Supply and issuance](supply-and-issuance.md): inspect Firo's full historical subsidy schedule and tail emission rules.
- [Send and receive](../wallets/send-and-receive.md): see how confirmations and InstantSend locks appear in your wallet.
- [Masternodes](../masternodes/index.md): learn how masternodes earn the 70% share and participate in LLMQs.
- [Evo and LLMQs (Developer)](../../dev/protocol/evo-and-llmq.md): protocol-level specification of quorums, InstantSend, and ChainLocks.

*[BLS]: Boneh-Lynn-Shacham
*[CLSIG]: ChainLock signature
*[DAG]: directed acyclic graph
*[DKG]: Distributed Key Generation
*[GPU]: graphics processing unit
*[IP]: Internet Protocol
*[ISLOCK]: InstantSend lock
*[LLMQ]: Long-Living Masternode Quorum
*[LLMQs]: Long-Living Masternode Quorums
*[P2P]: peer-to-peer
*[UTXO]: unspent transaction output
*[UTXOs]: unspent transaction outputs
