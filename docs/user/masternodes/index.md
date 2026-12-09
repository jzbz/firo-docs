---
description: "How Firo masternodes (Evolution Znodes) work: 1,000 FIRO collateral, 70% block reward share, LLMQ duties for InstantSend and ChainLocks, PoSe scoring, and key separation."
---

# Masternodes

Firo masternodes—also called **Evolution Znodes** (`evoznode`) in the Firo Core codebase—are collateralized full nodes that form cryptographic quorums to provide **InstantSend** transaction locks and **ChainLocks** 51%-attack protection. In return for operating reliable infrastructure, masternodes receive **70%** of the block subsidy.

!!! abstract "In short"
    Every masternode is backed by an unspent **1,000 FIRO** collateral output (confirmed for at least 15 blocks), registered on-chain via a deterministic `ProRegTx` transaction, and operated using a separate BLS operator key. Masternodes that stay online and participate in quorum sessions rotate through a deterministic payout queue; nodes that go offline accumulate Proof-of-Service (PoSe) penalties and are banned from payouts until fixed and revived.

<div class="grid cards" markdown>

-   **[Run a masternode](run-a-masternode.md)**

    ---

    Step-by-step Linux guide: server prerequisites, `firod` configuration (`znode=1`, `znodeblsprivkey`), `protx register`, status checks, and PoSe revival.

-   **[Hardware wallets and hosting](hardware-and-hosting.md)**

    ---

    Keep the 1,000 FIRO collateral on a cold or hardware wallet using `protx register_prepare`, Campfire, or Firo Masternode Tool, and split operator fees safely.

</div>

## Collateral and block rewards

To run a masternode on mainnet, an operator must hold a single transparent UTXO of **exactly `1,000 FIRO`** (not `999.99` and not `1,001`).

- **Maturity:** The 1,000 FIRO collateral transaction requires **`15` confirmations** before a `ProRegTx` referencing it can be mined (or the collateral can be created and registered atomically with `protx register_fund`).
- **Non-custodial:** Collateral coins stay in the owner's wallet—even on a hardware wallet—and are never sent to a third party. Spending the 1,000 FIRO UTXO at any time immediately removes the masternode from the active list and returns the coins to normal spending.
- **Reward share:** Since Stage 4 tokenomics (block `958,655`, September 2024), masternodes earn **70%** of each block's subsidy. One active masternode is paid per block in deterministic rotation.

| Emission era | Mainnet block range | Block subsidy | Masternode share (70%) |
| --- | --- | --- | --- |
| Stage 4 | `958,655` – `1,798,654` | `6.25 FIRO` | `4.375 FIRO` per winning block |
| Tail emission | `1,798,655` onward | `1.00 FIRO` | `0.70 FIRO` per winning block |

Because one masternode is paid every 2.5 minutes (`576` blocks per day), the expected interval between payouts for a single masternode scales linearly with the total number of active, non-banned masternodes on the network. See [Supply and issuance](../start/supply-and-issuance.md) for the full emission schedule.

## What masternodes do: LLMQs, InstantSend, and ChainLocks

Masternodes are selected deterministically from the on-chain masternode list to form **Long-Living Masternode Quorums (LLMQs)** via Distributed Key Generation (DKG). Once formed, quorum members sign threshold BLS signatures without revealing individual votes or relying on any single node.

| Mainnet LLMQ | Members | Signing threshold | DKG cadence | Network function |
| --- | --- | --- | --- | --- |
| `llmq_50_60` | `50` | `30` (60%) | Every `18` blocks | **InstantSend** locks (transparent inputs and Spark linking tags) |
| `llmq_400_60` | `400` | `240` (60%) | Every `144` blocks | **ChainLocks** (`CLSIG`, 1-block finality against deep reorgs) |

- **InstantSend** (enforced in block filtering since block `421,150`): Locks transaction inputs within seconds of broadcast. On Firo, InstantSend locks both transparent UTXOs and **Spark linking tags**, preventing double-spends on private and public transactions alike before a block is even mined.
- **ChainLocks** (enforced since block `341,100`): When a valid block is seen first by at least 240 of 400 quorum members, they produce a threshold `CLSIG` signature. Nodes treat ChainLocked blocks as final, neutralizing 51% mining reorganization attacks.

## Deterministic registration (`ProRegTx`)

Firo uses deterministic masternode lists (activated at block `278,300` and enforced since `284,400`). Every masternode's registration, service endpoint, key updates, and revocations are recorded as consensus-validated special transactions (`nVersion = 3`):

| Special transaction | Type ID | CLI command | Purpose |
| --- | --- | --- | --- |
| `ProRegTx` | `1` | `protx register` / `register_fund` / `register_prepare` | Register a masternode on-chain |
| `ProUpServTx` | `2` | `protx update_service` | Update IP/port, set operator payout address, or revive from a PoSe ban |
| `ProUpRegTx` | `3` | `protx update_registrar` | Rotate operator BLS public key, voting address, or owner payout address |
| `ProUpRevTx` | `4` | `protx revoke` | Emergency operator key revocation (places node into PoSe-banned state) |

## Proof of Service (PoSe) scoring and bans

To ensure masternodes actually run synced infrastructure rather than passively collecting rewards, the network tracks a **PoSe penalty score** for every registered masternode:

- **Maximum penalty threshold:** `max(100, totalMasternodes)` at the current block height.
- **DKG failure penalty:** If a masternode is selected for an LLMQ DKG session and fails to participate properly (offline, out of sync, unreachable port `8168`, or wrong BLS key), its PoSe score increases by **`+66%`** of the maximum threshold. Missing two DKG sessions pushes the score past the threshold and marks the node **PoSe-banned**.
- **Score decay:** While a masternode is not banned, its PoSe score decays by **`-1` per block** as it continues operating normally.
- **Effect of a PoSe ban:** A banned masternode stops earning block rewards and is excluded from LLMQ selection. The 1,000 FIRO collateral is never slashed or forfeited.
- **Recovery:** Once the underlying server problem is fixed and the node is synced, the operator revives the masternode on-chain with `protx update_service` (`ProUpServTx`), which resets the PoSe ban and returns the node to the payout queue.

## Key separation

One of the strongest security properties of Firo's deterministic masternode design is strict separation of duties across five distinct keys or addresses:

```mermaid
flowchart TD
    COL["Collateral Key (1,000 FIRO UTXO — stays offline / hardware wallet)"] -->|"Signs ProRegTx once"| REG["On-Chain Masternode Registration"]
    OWN["Owner Key (ECDSA — cold wallet)"] -->|"Signs ProUpRegTx (rotates operator, voting, payout)"| REG
    OP["Operator Key (BLS12-381 — hot server in firo.conf)"] -->|"Runs node, signs LLMQs, ProUpServTx, ProUpRevTx"| REG
    VOT["Voting Key (ECDSA — optional delegation)"] -->|"Governance / voting duties"| REG
    PAY["Payout Address (P2PKH or P2SH)"] -->|"Receives 70% block rewards"| REG
```

| Role | Key type | Where it lives | What it can do |
| --- | --- | --- | --- |
| **Collateral** | ECDSA (P2PKH) | Cold / hardware wallet | Holds the 1,000 FIRO UTXO; signs `ProRegTx`; spending it deregisters the node |
| **Owner** | ECDSA | Cold wallet | Authorizes `ProUpRegTx` to change operator key, voting key, or payout address |
| **Operator** | BLS12-381 (`LegacySchemeMPL`) | Hot masternode server (`znodeblsprivkey`) | Runs the node, signs LLMQ messages, updates IP/port (`ProUpServTx`), or revokes itself (`ProUpRevTx`); **cannot touch collateral or owner payouts** |
| **Voting** | ECDSA | Owner or delegate wallet | Signs governance votes |
| **Payout** | Transparent P2PKH or P2SH | Any wallet you control | Receives masternode block rewards (plus optional operator split via `operatorReward`) |

!!! warning "Key reuse restrictions"
    Consensus forbids reusing the **Owner** or **Voting** key as the **Collateral** address or **Payout** address. Keep collateral, owner, and payout addresses distinct so compromising the hot server never puts funds at risk.

## Next steps

- [Run a masternode](run-a-masternode.md) — full self-hosted Linux installation, configuration, registration, and verification guide.
- [Hardware wallets and hosting](hardware-and-hosting.md) — keep collateral on a Trezor/Ledger or delegate hosting with operator reward splits.
- [Supply and issuance](../start/supply-and-issuance.md) — Stage 4 and tail emission reward math.
- [Evolution and LLMQ specification](../../dev/protocol/evo-and-llmq.md) — protocol-level details on `ProTx`, DKG, InstantSend, and ChainLocks.

*[BLS]: Boneh–Lynn–Shacham
*[DKG]: distributed key generation
*[ECDSA]: Elliptic Curve Digital Signature Algorithm
*[IP]: Internet Protocol
*[LLMQ]: Long-Living Masternode Quorum
*[P2PKH]: pay-to-public-key-hash
*[P2SH]: pay-to-script-hash
*[PoSe]: Proof of Service
*[UTXO]: unspent transaction output
