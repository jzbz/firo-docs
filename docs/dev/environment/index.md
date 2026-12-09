---
description: "Comparison of Firo mainnet, testnet3, devnet, and regtest: flags, ports, magic bytes, DNS seeds, LLMQs, and consensus activation heights."
---

# Networks and environments

Firo Core ships with four built-in network configurations defined in `src/chainparams.cpp`: **mainnet**, **testnet (`testnet3`)**, **devnet**, and **regtest**. Choose the right environment before testing wallet flows, Exchange addresses, Spark V2 spends, or masternode quorums.

!!! info "Applies to"
    Firo Core `v0.14.18.2` (`src/chainparams.cpp`, `src/firo_params.h`). Checked December 2026.

<div class="grid cards" markdown>

-   **[Build from source](build-from-source.md)**

    ---

    Compile `firod`, `firo-qt`, `firo-cli`, and `firo-tx` with CMake >= 3.22 and `depends/`.

-   **[Local regtest guide](regtest.md)**

    ---

    Mine blocks on demand, override activation heights, mint/spend Spark V2, and register Spark Names locally.

</div>

## Choosing a network

- **Mainnet (default):** Production network with real economic value, full FiroPoW DAG (`6.58 GiB` clamped at epoch `650`), and `llmq_400_60` / `llmq_50_60` masternode quorums.
- **Testnet (`-testnet`):** Public test network with lower PoW difficulty, `llmq_10_70` quorums, and public explorer at [`testexplorer.firo.org`](https://testexplorer.firo.org/). Suitable for integration testing against live peers and ElectrumX testnet servers.
- **Devnet (`-devnet`):** Developer staging network with `llmq_5_60` quorums, low activation heights, and clamped terminal FiroPoW epoch `1`.
- **Regtest (`-regtest`):** Private local regression-testing chain with `fPowNoRetargeting = true`, instant on-demand block generation (`generate` / `generatetoaddress`), no DNS seeds, and CLI flags to override PoW and Spark activation heights.

## Network parameters

| Parameter | Mainnet | Testnet (`-testnet`) | Devnet (`-devnet`) | Regtest (`-regtest`) |
|---|---|---|---|---|
| **CLI / config flag** | *(none)* | `-testnet` (`testnet=1`) | `-devnet` (`devnet=1`) | `-regtest` (`regtest=1`) |
| **P2P port** | `8168` | `18168` | `38168` | `18444` |
| **JSON-RPC port** | `8888` | `18888` | `38888` | `28888` |
| **Message magic (`pchMessageStart`)** | `0xe3 0xd9 0xfe 0xf1` | `0xcf 0xfc 0xbe 0xea` | `0xcf 0xfc 0xbe 0xeb` | `0xfa 0xbf 0xb5 0xda` |
| **Data directory subdir** | *(root)* | `testnet3` | `devnet` | `regtest` |
| **DNS seeds** | `amsterdam`, `australia`, `chicago`, `london`, `frankfurt`, `newjersey`, `sanfrancisco`, `tokyo`, `singapore` `.firo.org` | `evo1.firo.org`, `evo2.firo.org` | `devnet1.firo.org`, `devnet2.firo.org` | *(none)* |
| **ChainLocks LLMQ** | `llmq_400_60` | `llmq_10_70` | `llmq_5_60` | `llmq_5_60` |
| **InstantSend LLMQ** | `llmq_50_60` | `llmq_10_70` | `llmq_5_60` | `llmq_5_60` |
| **BIP44 coin type** | `136'` (`0x88`) | `1'` | `1'` | `1'` |
| **Spark Bech32m HRP** | `sm` (`sm1...`) | `st` (`st1...`) | `sd` (`sd1...`) | `sr` (`sr1...`) |
| **Exchange address prefix** | `EXX...` (`0x01 b9 bb`) | `EXT...` (`0x01 b9 b1`) | `EXD...` (`0x01 b9 8e`) | `EXR...` (`0x01 b9 ac`) |
| **Allow min difficulty** | `false` | `true` | `true` | `true` |
| **No retargeting** | `false` | `false` | `false` | `true` |

Default base data directories before appending the network subdirectory:

- **Linux:** `~/.firo` (falls back to `~/.zcoin` if that directory already exists)
- **macOS:** `~/Library/Application Support/firo`
- **Windows:** `%APPDATA%\firo`

## Consensus activation heights and timestamps

All values are verified directly from `src/chainparams.cpp` and `src/firo_params.h` in `v0.14.18.2`.

| Feature / parameter | Mainnet | Testnet | Devnet | Regtest |
|---|---|---|---|---|
| **MTP switch (`nMTPSwitchTime`)** | `1544443200` (block `117,564`, Dec 2018) | `1539172800` | `0` | `INT_MAX` (override: `-mtpswitchtime`) |
| **FiroPoW switch (`nPPSwitchTime`)** | `1635228000` (block `419,264`, Oct 2021) | `1630069200` | `1631261566` | `INT_MAX` (override: `-ppswitchtime`) |
| **2.5-min spacing (`stage3StartTime`)** | `1655380800` (block `486,221`, Jun 2022) | `1653409800` | `1653382800` | `INT_MAX` |
| **DIP0003 deterministic MNs** | `278,300` (enforced `284,400`) | `3,340` (enforced `3,800`) | `800` (enforced `820`) | `500` (enforced `550`) |
| **ChainLocks (`DIP0008Height`)** | `341,100` | `25,000` | `850` | `550` |
| **InstantSend block filtering** | `421,150` | `48,136` | `1,000` | `500` |
| **Evo Sporks active window** | `336,888` – `1,028,515` | `22,000` – `40,000` | `1` – `40,000` | `550` – `950` |
| **Stage 4 tokenomics** | `958,655` | `150,000` | `3,000` | `2,500` |
| **Spark V1 (`nSparkStartBlock`)** | `819,300` | `107,000` | `1,500` | `100` |
| **Exchange addresses (`EXX...`)** | `819,300` | `147,000` | `2,500` | `1,000` |
| **Spark Names V1** | `1,104,500` | `174,000` | `3,500` | `2,000` |
| **Spark Names V2 & Limit V2 & Stage 4.1** | `1,205,100` (5× limit) | `189,800` (5× limit) | `3,900` (3× limit) | `1,500` (Limit V2, 3×) / `2,500` (Names V2) |
| **FiroPoW DAG clamping (`nMaxPPEpoch` -> `nTerminalPPEpoch`)** | `926` -> `650` | `145` -> `100` | `2` -> `1` | `2` -> `1` |
| **Spark Names V2.1 (`OP_SPARKNAMEID`)** | `1,329,000` | `200,000` | `4,100` | `2,700` |
| **Spark V1 single-input restriction** | `1,355,970` | `210,700` | `3,600` | `500` (override: `-sparksingleinputheight`) |
| **Spark V2 / Chaum V2 (`txType = 11`)** | `1,371,000` | `210,800` | `3,700` | `700` (override: `-sparkchaumv2height`) |
| **Tail emission (1 FIRO/block)** | `1,798,655` (`958,655 + 840,000`) | `300,000` (`150,000 + 150,000`) | `13,000` (`3,000 + 10,000`) | `3,500` (`2,500 + 1,000`) |

## Block timing and mining rules

- **Mainnet:** Started at 10-minute target spacing, switched to 5 minutes at block `118,600` (MTP era), and halved to **2.5 minutes (`150` seconds)** at `stage3StartTime` (block `486,221`). Retargets every 12 blocks via `BorisRidiculouslyNamedDifficultyFunction`.
- **Testnet and Devnet:** Started at 5-minute spacing and halved to **2.5 minutes** after `stage3StartTime`. Because `fPowAllowMinDifficultyBlocks = true`, a block whose timestamp is sufficiently beyond the previous block can be mined at minimum difficulty so test chains do not stall when GPU hash rate drops.
- **Regtest:** `nPowTargetSpacing = 1` second, `fPowAllowMinDifficultyBlocks = true`, and `fPowNoRetargeting = true`. Both `nMTPSwitchTime` and `nPPSwitchTime` default to `INT_MAX`, so regtest stays on fast 80-byte Legacy headers unless explicitly overridden via `-mtpswitchtime` or `-ppswitchtime`.

## Next steps

- [Build Firo Core from source](build-from-source.md) using CMake and `depends/`.
- [Run a local regtest workflow](regtest.md) to mint Spark V2 coins and register Spark Names.
- [Inspect address prefixes and key derivation across all 4 networks](../protocol/keys-and-addresses.md).
- [Review `firod.conf` options](../reference/firod-config.md).

*[BIP]: Bitcoin Improvement Proposal
*[CLI]: command-line interface
*[DAG]: directed acyclic graph
*[DIP]: Dash Improvement Proposal
*[DNS]: Domain Name System
*[HRP]: human-readable part
*[LLMQ]: Long-Living Masternode Quorum
*[MTP]: Merkle Tree Proof
*[P2P]: peer-to-peer
*[PoW]: proof of work
*[RPC]: remote procedure call
