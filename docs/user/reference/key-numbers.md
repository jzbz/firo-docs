---
description: Single-page quick reference of key Firo protocol parameters — block timing, supply and tail emission, masternodes, LLMQs, Spark limits, Spark Names fees, FiroPoW, ports, and activation heights.
---

# Key numbers

!!! abstract "In short"
    Every core Firo consensus constant, limit, port, fee tier, and mainnet activation height on one page, verified directly against Firo Core `v0.14.18.2`.

!!! info "Applies to"
    Firo Core `v0.14.18.2` and ElectrumX-Firo `v1.19.0` (Checked December 2026).

## Chain, blocks, and supply

| Parameter | Mainnet value | Notes |
|---|---|---|
| **Ticker & precision** | `FIRO` (`10^-8 FIRO` = 1 base unit) | `COIN = 100,000,000` |
| **Target block spacing** | **2.5 minutes (`150` seconds)** | Since Stage 3 (block `486,221`); previously 5 min, originally 10 min |
| **Coinbase maturity** | **`100` blocks** | ~4 hours 10 minutes before mined rewards can be spent |
| **Max block size / weight** | **`2,000,000` bytes (2 MB)** | `MAX_BLOCK_SERIALIZED_SIZE = MAX_BLOCK_WEIGHT`; no 4× witness discount |
| **Max `vExtraPayload` size** | **`230,000` bytes** | Raised from `150,000` bytes at block `1,104,500` |
| **Current block subsidy** | **`6.25 FIRO`** | Blocks `958,655`–`1,798,654` (`840,000` blocks, ~4 years) |
| **Tail emission** | **`1 FIRO` / block** | Permanent starting at block **`1,798,655`** (total supply is uncapped) |
| **Reward split** | **70% / 5% / 15% / 10%** | Masternodes / Miners (+ tx fees) / Dev Fund / Community Fund |
| **Current split amounts (`6.25 FIRO`)** | `4.375` / `0.3125` / `0.9375` / `0.625 FIRO` | Becomes `0.70` / `0.05` / `0.15` / `0.10 FIRO` in tail emission |
| **Dev Fund address** | `a7GJ9bYfbZqvXmEmxzxZyZYtUTQmzckpjG` | Active since Stage 4.1 (block `1,205,100`) |
| **Community Fund address** | `aFA2TbqG9cnhhzX5Yny2pBJRK5EaEqLCH7` | Also receives Spark Name fees since block `1,205,100` |
| **BIP44 coin type** | **`136'`** (`0x88`) | Testnet/devnet/regtest use `1'` |
| **Protocol version** | `90031` | `MIN_PEER_PROTO_VERSION = 90030` |

## Masternodes and LLMQs

| Parameter | Mainnet value | Notes |
|---|---|---|
| **Masternode collateral** | **Exactly `1,000 FIRO`** | Single transparent UTXO; **`15` confirmations** required |
| **Operator key scheme** | **BLS12-381 Legacy** (`LegacySchemeMPL`) | 32-byte sk, 48-byte pk, 96-byte signature (`-znodeblsprivkey`) |
| **PoSe ban threshold** | `max(100, totalMNs)` | `+66%` penalty per missed/invalid DKG (2 missed DKGs → ban); `-1`/block decay |
| **InstantSend quorum (`llmq_50_60`)** | **`50` members, threshold `30`** | DKG every `18` blocks; locks transparent inputs & Spark linking tags |
| **ChainLocks quorum (`llmq_400_60`)** | **`400` members, threshold `240`** | DKG every `144` blocks; 1-confirmation finality (`CLSIG`) |
| **Additional quorum defined** | `llmq_400_85` | 400 members, threshold 340 |

## Spark privacy limits

| Parameter | Value | Notes |
|---|---|---|
| **Cover set (anonymity set)** | **Max `32,000` coins**, **`8,000` overlap** | Grootle `n=8, m=5` (`32,768` matrix capacity) |
| **Mint maturity to spend** | **`1` confirmation** | Requires `>= 2` coins in the cover set |
| **Shielded inputs per tx** | **`1–100` inputs** | Spark V2 (`TRANSACTION_SPARK_V2 = 11`, since block `1,371,000`) |
| **Shielded outputs per tx** | **Max `16`** | `15` recipient outputs + `1` change output |
| **Encrypted memo size** | **`31` bytes** | Fixed-padded inside ChaCha20-Poly1305 AEAD payload |
| **Transparent output cap** | **`50,000 FIRO`/tx**, **`100,000 FIRO`/block** | Raised 5× (from `10k`/`20k`) at block `1,205,100` |
| **Spark address format** | `sm1...` (**144 chars**, Bech32m) | 84-byte F4Grumble payload; HD path `m/44'/136'/0'/6/1`, change diversifier `9999` |
| **Range proofs** | **Bulletproofs+ (64-bit)** | No trusted setup |

## Spark Names rules and annual fees

- **Characters:** `1–20` characters (`0-9`, `A-Z`, `a-z`, `-`, `.`), case-insensitive.
- **Extra metadata:** `additionalInfo` up to `1,024` bytes.
- **Duration:** Multiples of `1` year (**`210,240` blocks/year**), maximum **`15` years**, with renewal carryover since V2.1 (block `1,329,000`).
- **Fee destination:** Paid to the Community Fund (`OP_SPARKNAMEID = 0xe1` tagged output since V2.1).

| Name length | Annual fee (`210,240` blocks) |
|---|---|
| **1 character** | **`1,000 FIRO`** |
| **2 characters** | **`100 FIRO`** |
| **3–5 characters** | **`10 FIRO`** |
| **6–20 characters** | **`1 FIRO`** |

## Proof of Work (FiroPoW) and difficulty

| Parameter | Value | Notes |
|---|---|---|
| **Algorithm** | **FiroPoW** (ProgPoW 0.9.4) | `period_length = 1` (random program every block) |
| **Epoch length** | **`1,300` blocks** | ~2.25 days per epoch at 2.5-minute blocks |
| **DAG growth formula** | `1.5 GiB` + `8 MiB` / epoch | Clamped since block `1,205,100` |
| **DAG clamp** | **`nTerminalPPEpoch = 650`** | Clamped from `nMaxPPEpoch = 926`; **`6,736 MiB` (~`6.58 GiB` / `7.06 GB`)** max |
| **Difficulty retarget** | **Every `12` blocks** (~30 min) | `BorisRidiculouslyNamedDifficultyFunction` (adaptive 6 h–7 d lookback) |

## Network ports and address prefixes

| Service / Parameter | Mainnet | Testnet (`-testnet`) | Devnet (`-devnet`) | Regtest (`-regtest`) |
|---|---|---|---|---|
| **`firod` P2P port** | **`8168`** | `18168` | `38168` | `18444` |
| **`firod` JSON-RPC port** | **`8888`** | `18888` | `38888` | `28888` |
| **ElectrumX TCP / SSL / WSS** | **`50001` / `50002` / `50004`** | — | — | — |
| **ElectrumX admin RPC** | `127.0.0.1:8000` | — | — | — |
| **Transparent P2PKH prefix** | `a` / `Z` (`82`) | `T` (`65`) | `T` (`66`) | `T` (`65`) |
| **Transparent P2SH prefix** | `3` / `4` (`7`) | `2` (`178`) | `2` (`179`) | `2` (`178`) |
| **Exchange address prefix** | `EXX...` | `EXT...` | `EXD...` | `EXR...` |
| **Spark Bech32m HRP** | `sm` (`sm1...`) | `st` (`st1...`) | `sd` (`sd1...`) | `sr` (`sr1...`) |

## Major mainnet activation heights

| Block height | Approximate date | Milestone |
|---|---|---|
| `0` | Oct 31, 2014 | Genesis block (`4381deb85b1b2c9843c222944b616d997516dcbd6a964e1eaf0def0830695233`) |
| `20,500` | Late 2016 | Lyra2Z PoW era |
| `117,564` | Dec 2018 | MTP PoW activation |
| `118,600` | Dec 2018 | Block spacing reduced from 10 min to 5 min |
| `157,000` | Apr 2019 | Legacy Zerocoin disabled |
| `184,200` | Jul 2019 | Legacy Sigma activated |
| `278,300` | Jun 2020 | DIP0003 deterministic masternodes activated |
| `284,400` | Jul 2020 | DIP0003 deterministic masternode enforcement |
| `336,888` | Jan 2021 | Legacy Lelantus and Evo Sporks activated |
| `341,100` | Jan 2021 | LLMQ ChainLocks (DIP0008) enforced |
| `419,264` | Oct 2021 | FiroPoW (ProgPoW 0.9.4) activated |
| `421,150` | Nov 2021 | InstantSend block filtering enforced |
| `486,221` | Jun 2022 | Stage 3: block spacing reduced from 5 min to 2.5 min |
| `819,300` | Jan 2024 | Spark V1 (`TRANSACTION_SPARK = 9`) and Exchange addresses (`EXX...`) activated |
| `958,655` | Sep 2024 | Stage 4 tokenomics: `6.25 FIRO` held for `840,000` blocks, 70/5/15/10 split, tail emission scheduled |
| `1,028,515` | Jan 2025 | Evo Sporks permanently sunsetted |
| `1,104,500` | May 2025 | Spark Names V1 activated; Sigma permanently closed; `vExtraPayload` raised to `230,000` bytes |
| `1,205,100` | Nov 2025 | Spark Names V2 (transfers), FiroPoW DAG clamp (epoch `650`), Spark transparent limit 5× (`50k`/`100k`), Stage 4.1 Dev Fund address |
| `1,223,500` | Dec 2025 | Legacy Lelantus permanently disabled |
| `1,329,000` | Jun 2026 | Spark Names V2.1 (15-year max, renewal carryover, `OP_SPARKNAMEID`) |
| `1,355,970` | Aug 2026 | Emergency Spark V1 single-input restriction (`v0.14.17.2`) |
| `1,371,000` | Sep 2026 | Spark V2 / Chaum V2 (`TRANSACTION_SPARK_V2 = 11`) activated (`v0.14.18.0`) |
| `1,798,655` | ~Late 2028 | Permanent `1 FIRO` / block tail emission begins (`958,655 + 840,000`) |

## Next steps

- [Supply and issuance](../start/supply-and-issuance.md) — detailed explanation of Firo's tokenomics and historical supply adjustments.
- [Life of a block](../start/life-of-a-block.md) — see how FiroPoW, InstantSend, and ChainLocks fit together on every block.
- [What's changed](whats-changed.md) — understand what replaced older Zcoin and pre-Spark features.
- [firod configuration reference](../../dev/reference/firod-config.md) — flags and options controlling ports, indexes, Tor, and masternodes.

*[AEAD]: Authenticated Encryption with Associated Data
*[BIP44]: Bitcoin Improvement Proposal 44 (multi-account HD hierarchy)
*[BLS12-381]: Barreto-Lynn-Scott pairing-friendly elliptic curve
*[DAG]: directed acyclic graph
*[DIP0003]: Dash Improvement Proposal 3 (Deterministic Masternode Lists)
*[DIP0008]: Dash Improvement Proposal 8 (ChainLocks)
*[DKG]: Distributed Key Generation
*[HD]: hierarchical deterministic
*[HRP]: human-readable part
*[LLMQ]: Long-Living Masternode Quorum
*[MTP]: Merkle Tree Proof
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[PoSe]: Proof of Service
*[RPC]: remote procedure call
*[SSL]: Secure Sockets Layer
*[TCP]: Transmission Control Protocol
*[UTXO]: unspent transaction output
*[WSS]: WebSocket Secure
