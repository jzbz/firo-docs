---
description: Catch-up guide for returning Firo and Zcoin users — rebranding artifacts, removed legacy privacy pools, FiroPoW and DAG clamping, Stage 4 tail emission, Spark V2, and deprecated flags.
---

# What's changed

!!! abstract "In short"
    Many older articles, videos, and forum threads still describe Zcoin, MTP mining, a 21 million hard cap, Sigma/Lelantus privacy, Autotools builds, or obsolete flags. This page maps every major historical change to how Firo works today.

!!! info "Applies to"
    Firo Core `v0.14.18.2`, Campfire `v2.7.5`, Electrum-FIRO `4.1.5.8`, and Firominer `v1.6.0` (Checked December 2026).

## Zcoin → Firo rename and lingering artifacts

Firo launched as **Zcoin (XZC)** in 2016 and rebranded to **Firo (FIRO)** in late 2020. The binaries and configuration files were renamed (`zcoind` → `firod`, `zcoin-qt` → `firo-qt`, `zcoin-cli` → `firo-cli`, `zcoin.conf` → `firo.conf`), but a few intentional backward-compatibility artifacts remain in Firo Core `v0.14.18.2`:

- **Legacy data directory fallback:** On Linux, `firod` uses `~/.firo` by default, but falls back to `~/.zcoin` if an existing `~/.zcoin` directory is present.
- **Signed message prefix:** Message signing (`signmessage`, `verifymessage`, and `signmessagewithsparkaddress`) still uses `"Zcoin Signed Message:\n"` as its protocol magic string for both transparent and Spark signatures.
- **Masternode naming:** Configuration and RPC commands retain the historical `znode` prefix (`-znode=1`, `-znodeblsprivkey=<hex>`, `znsync` / `evoznsync`) rather than `masternode`.
- **Legacy `Z...` transparent addresses:** Early Zcoin addresses starting with `Z` share the same P2PKH version byte (`82`) as modern `a...` addresses and remain valid transparent addresses.

## Privacy protocol evolution: Zerocoin → Sigma → Lelantus → Spark V1 → Spark V2

Firo went through four privacy generations before reaching Spark V2. Every protocol before Spark has been permanently retired:

```mermaid
flowchart LR
    ZC["Zerocoin (Disabled 157,000)"] --> SG["Sigma (Closed 1,104,500)"]
    SG --> LL["Lelantus (Disabled 1,223,500)"]
    LL --> S1["Spark V1 (819,300; 1-input at 1,355,970)"]
    S1 --> S2["Spark V2 / Chaum V2 (Active since 1,371,000)"]
```

| Protocol | Status in `v0.14.18.2` | What returning users need to know |
|---|---|---|
| **Zerocoin** | Permanently disabled (`157,000`) | Cannot be spent or reminted |
| **Sigma** | Permanently closed (`1,104,500`); code stripped in `v0.14.15.0` | Cannot be spent or migrated |
| **Lelantus** | Permanently disabled (`1,223,500`); code stripped in `v0.14.16.1` | Cannot be spent or migrated; `TRANSACTION_LELANTUS = 8` is disabled |
| **Spark V1** | Superseded (`TRANSACTION_SPARK = 9`) | Activated at `819,300`; restricted to single-input at `1,355,970` (`v0.14.17.2`) |
| **Spark V2 (Chaum V2)** | **Current active protocol** (`TRANSACTION_SPARK_V2 = 11`) | Activated at `1,371,000` (`v0.14.18.0`); restores `1–100` inputs; **no migration needed for existing Spark coins** |

!!! warning "Beware of legacy pool recovery scams"
    If you have an old `wallet.dat` from the Zerocoin, Sigma, or Lelantus eras, any **transparent** balance (`a...`/`Z...`) is still spendable after upgrading to Firo Core `v0.14.18.2`. Any coins left inside the Zerocoin, Sigma, or Lelantus privacy pools are permanently unspendable. No tool or support agent can unlock them.

## Mining evolution: MTP → FiroPoW + DAG clamp

- **Older guides mention Lyra2Z or MTP (`ccminer` / `t-rex`):** Firo retired MTP (`117,564`) and switched to **FiroPoW** (ProgPoW 0.9.4) at mainnet block `419,264` (October 2021).
- **DAG clamping for 8 GB GPUs:** At mainnet block `1,205,100` (November 2025), Firo clamped the FiroPoW DAG epoch from `nMaxPPEpoch = 926` down to `nTerminalPPEpoch = 650` (`6,736 MiB ≈ 6.58 GiB / 7.06 GB`), ensuring 8 GB GPUs can mine Firo indefinitely.
- **Current official miner:** Use [Firominer](../mining/firominer.md) (`v1.6.0`), available in `cuda12.9-opencl` and `opencl` builds.

## 2024 Stage 4 tokenomics and tail emission

Older summaries frequently cite a 21 million FIRO hard supply cap and a 50% miner / 35% masternode reward split. Both changed in **Stage 4** (mainnet block `958,655`, September 2024):

| Parameter | Old pre-Stage 4 description | Current Firo rules (`v0.14.18.2`) |
|---|---|---|
| **Supply cap** | 21,000,000 hard cap (halving to 0) | **Uncapped** — permanent **`1 FIRO`/block tail emission** starting at block `1,798,655` (`MAX_MONEY` is only a per-tx/per-output sanity bound) |
| **Current subsidy** | Halving every 4 years | Held at **`6.25 FIRO`** for `840,000` blocks (`958,655`–`1,798,654`), then drops directly to `1 FIRO` |
| **Reward split** | Legacy splits (e.g., 50% Miner / 35% MN / 15% Dev) | **70% Masternodes / 5% Miners (+ tx fees) / 15% Dev Fund / 10% Community Fund** |
| **Dev Fund address** | `aLgRaYSFk6iVw2FqY1oei8Tdn2aTsGPVmP` | `a7GJ9bYfbZqvXmEmxzxZyZYtUTQmzckpjG` (updated in Stage 4.1 at block `1,205,100`) |

## Evo Sporks sunset

Firo previously used on-chain **Evo Sporks** (`SporkTx`, type `7`, activated at block `336,888`) to toggle network parameters dynamically. Evo Sporks were **permanently sunsetted at mainnet block `1,028,515`** (January 2025). Protocol changes now activate exclusively through consensus code at fixed block heights.

## Spark Names V1 → V2 → V2.1

Spark Names launched at block `1,104,500` (May 2025) and received two major upgrades:

- **V2 (block `1,205,100`, November 2025):** Added on-chain Spark Name ownership transfers (`requestsparknametransfer` / `transfersparkname`) and directed Spark Name fees to the Community Fund.
- **V2.1 (block `1,329,000`, June 2026):** Introduced a 15-year maximum validity window, renewal carryover so early renewals do not forfeit remaining time, and `OP_SPARKNAMEID` (`0xe1`) tagged fee outputs.
- **Note for developers:** Spark Names are carried inside Spark V1/V2 transaction extra payloads—`TRANSACTION_ALIAS = 10` is unused and rejected by consensus.

## Build system and GUI stack: Autotools → CMake and Qt 6

Older build tutorials run `./autogen.sh && ./configure && make`. In Firo Core `v0.14.18.2`:

- **Autotools has been completely removed.** Building from source now requires **CMake `>= 3.22`**, a **C++20** compiler, and **Qt `6.7.3`** for the GUI (`firo-qt`).
- **Installed binaries:** `firod`, `firo-qt`, `firo-cli`, and `firo-tx`. There is **no** `firo-wallet` standalone binary.
- See [Build from source](../../dev/environment/build-from-source.md) for current build commands.

## Deprecated and changed flags

Check old `firo.conf` files and scripts for these common traps before upgrading:

| Old / incorrect flag or assumption | Current behavior in `v0.14.18.2` |
|---|---|
| `-rpcssl` | **Removed — causes `firod` to fail at startup.** JSON-RPC is plain HTTP only; bind to `127.0.0.1` or tunnel over SSH/VPN. |
| `-masternodeblsprivkey=<hex>` | **Wrong flag name.** Firo Core uses **`-znodeblsprivkey=<hex>`** together with **`-znode=1`**. |
| `prune=550` alone | **Fails at startup** because **`txindex=1` is enabled by default** in Firo Core. You must add `txindex=0` alongside `prune=550`. |
| `mnsync status` | Use **`znsync status`** (or **`evoznsync status`**) in `firo-cli`. |
| `/wallet/<name>` RPC URL path | Not used; Firo Core serves JSON-RPC on the single root endpoint `"/"`. |
| Manual system Tor setup required | Built-in **Tor Quickstart (`-torsetup=1`)** embeds Tor `0.4.9.11` directly inside `firod`. |

## Next steps

- [Upgrades and hard forks](../run/upgrades.md) — follow the safe upgrade checklist when migrating an older node or wallet.
- [Key numbers](key-numbers.md) — verify current protocol constants and mainnet activation heights.
- [FAQ](faq.md) — read concise answers on Spark V2, Exchange addresses, supply, and wallets.
- [Use Spark](../privacy/use-spark.md) — start using Firo's current privacy protocol.

*[DAG]: directed acyclic graph
*[MTP]: Merkle Tree Proof
*[P2PKH]: Pay-to-Public-Key-Hash
*[RPC]: remote procedure call
*[VPN]: virtual private network
