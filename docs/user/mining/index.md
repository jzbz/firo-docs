---
description: "How GPU mining works on Firo with FiroPoW (ProgPoW 0.9.4), DAG clamping for 8 GB GPUs, 5% miner rewards plus fees, 12-block difficulty retargeting, and pool vs. solo trade-offs."
---

# Mining

Firo secures block production with **FiroPoW**, a GPU-oriented Proof-of-Work algorithm based on ProgPoW `0.9.4`, paired with masternode **ChainLocks** for 1-block finality. Because Firo permanently clamped its DAG growth at block `1,205,100`, standard **8 GB GPUs** remain eligible to mine Firo indefinitely.

!!! abstract "In short"
    Miners compete to solve FiroPoW blocks every **2.5 minutes** (`150` seconds). Each mined block pays miners **5%** of the block subsidy (`0.3125 FIRO` during Stage 4, then `0.05 FIRO` in tail emission) **plus 100% of transaction fees**, maturing after `100` blocks. Difficulty retargets every `12` blocks (~30 minutes).

<div class="grid cards" markdown>

-   **[Mine with Firominer](firominer.md)**

    ---

    Download, configure, and run Firominer `v1.6.0` for CUDA or OpenCL GPUs on mining pools or solo against a local `firod` node.

-   **[Supply and issuance](../start/supply-and-issuance.md)**

    ---

    Review Firo's Stage 4 reward split, permanent tail emission at block `1,798,655`, and block subsidy math.

-   **[Mining and pools (operators)](../../dev/operate/mining-and-pools.md)**

    ---

    Technical reference for pool operators integrating `getblocktemplate`, FiroPoW headers, and coinbase splits.

</div>

## How FiroPoW works

Firo transitioned through several PoW algorithms over its history (Scrypt-N → Lyra2Var → Lyra2 → Lyra2Z → MTP) before activating **FiroPoW** on mainnet at block `419,264` (October 26, 2021).

FiroPoW implements **ProgPoW `0.9.4`** with parameters tuned for commodity GPUs and resistance to specialized ASICs:

- **1-block program period (`period_length = 1`):** Unlike ProgPoW variants that keep the same random math sequence for 10 or 50 blocks, FiroPoW generates a new pseudorandom inner-loop program on **every single block**. Fixed-function hardware cannot specialize around a static pipeline.
- **Memory-hard DAG access:** Every hash performs random reads across a multi-gigabyte Directed Acyclic Graph (DAG) stored in GPU VRAM, making memory bandwidth the primary bottleneck rather than raw ALU clock speed.
- **Epoch length:** `1,300` blocks (~2.25 days at 2.5-minute block spacing). Historically, the DAG started at `1.5 GiB` and grew by `8 MiB` per epoch.

## DAG clamping for 8 GB GPUs

Without an upper bound, linear DAG growth would eventually push the dataset past 8 GB of GPU VRAM and lock out mainstream consumer cards.

At mainnet block **`1,205,100`** (November 2025), Firo activated **DAG clamping**:

| Parameter | Value |
| --- | --- |
| Activation height | Block `1,205,100` |
| Unclamped ceiling (`nMaxPPEpoch`) | Epoch `926` |
| Terminal clamped epoch (`nTerminalPPEpoch`) | **Epoch `650`** |
| Permanent clamped DAG size | **`6,736 MiB`** (`≈ 6.58 GiB` / `≈ 7.06 GB`) |

Once the chain passed the clamp point, the DAG size stopped growing at ~6.58 GiB while the epoch seed and random program continue to advance normally. This leaves ~1.4 GiB of headroom on 8 GB GPUs for display drivers, OS overhead, and miner buffers—keeping 8 GB cards mineable indefinitely.

!!! note "VRAM headroom on desktop GPUs"
    A GPU that also drives desktop monitors on Windows reserves extra VRAM for the display compositor. On an 8 GB card running Windows, closing GPU-heavy desktop apps or running the display on integrated graphics ensures enough free VRAM for the ~6.58 GiB DAG.

## Block rewards and coinbase maturity

Under Stage 4 tokenomics (active since mainnet block `958,655`, September 2024), PoW miners receive **5%** of the block subsidy plus **100% of transaction fees** in every block they mine:

| Emission era | Mainnet block range | Total subsidy | Miner share (5%) | Transaction fees |
| --- | --- | --- | --- | --- |
| Stage 4 | `958,655` – `1,798,654` | `6.25 FIRO` | `0.3125 FIRO` | 100% to miner |
| Tail emission | `1,798,655` onward | `1.00 FIRO` | `0.05 FIRO` | 100% to miner |

- **Coinbase maturity:** Newly mined coinbase outputs require **`100` confirmations** (`COINBASE_MATURITY = 100`, roughly 4 hours and 10 minutes) before they can be spent.
- **Payout address rule:** Mining rewards **must** go to a regular transparent address (`a...` / `Z...`). Consensus forbids paying coinbase outputs to Exchange addresses (`EXX...`), and Spark addresses (`sm1...`) cannot be used as raw coinbase targets. After mining payouts arrive on a transparent address, mint them into Spark if privacy is desired.

## Difficulty retargeting

Firo adjusts mining difficulty using **`BorisRidiculouslyNamedDifficultyFunction`**—an adaptive Kimoto Gravity Well / Poisson-threshold lookback algorithm (not Dark Gravity Wave 3).

- **Retarget interval:** Every **`12` blocks** (~30 minutes at 2.5-minute spacing).
- **Adaptive lookback window:** Scans between **6 hours** and **7 days** of recent block history, adapting smoothly to sudden hashrate spikes or drops.
- **Damping bounds:** Per-retarget difficulty changes are clamped to `[0.5×, 2×]` of the lookback average and `[1/3, 3×]` of the measured timespan so single-interval variance cannot trigger runaway oscillations.

## Pool mining vs. solo mining

Choosing between a mining pool and solo mining comes down to payout variance versus infrastructure overhead:

| Factor | Pool mining | Solo mining |
| --- | --- | --- |
| **Payout variance** | Low — steady proportional payouts based on submitted shares | High — you earn `0` until your rig finds a full block |
| **Fees** | Pool fee (typically 0.5%–1.5%) | `0%` pool fee (only electricity and hardware costs) |
| **Software needed** | GPU + `firominer` only | GPU + `firominer` + fully synced local `firod` node |
| **Protocol setup** | Stratum (`stratum+tcp://...`) | Local HTTP `getwork://` (`getblocktemplate`) |
| **Network effect** | Concentrates block template construction if one pool dominates | Maximizes decentralization because your own `firod` selects transactions |

!!! tip "Avoid concentrating hashrate in the largest pool"
    Even though ChainLocks protect Firo against 51% reorganization attacks, spreading hashrate across smaller pools—or solo mining if your hashrate can find blocks within a reasonable timeframe—keeps block template selection decentralized and censorship-resistant.

## Next steps

- [Mine with Firominer](firominer.md) — install Firominer `v1.6.0`, list GPUs, configure pool failover or solo `getwork`, and set thermal limits.
- [Choose a wallet](../wallets/index.md) — set up a transparent payout address before starting your miner.
- [Blocks and PoW specification](../../dev/protocol/blocks-and-pow.md) — header layout, FiroPoW constants, and difficulty math.
- [Key numbers](../reference/key-numbers.md) — quick reference for block times, DAG limits, and reward shares.

*[ALU]: arithmetic logic unit
*[ASIC]: application-specific integrated circuit
*[DAG]: directed acyclic graph
*[GPU]: graphics processing unit
*[MTP]: Merkle Tree Proof
*[OS]: operating system
*[PoW]: Proof of Work
*[VRAM]: video random-access memory
