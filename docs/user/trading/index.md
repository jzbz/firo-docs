---
description: "Non-custodial Firo trading and cross-chain bridges: P2P atomic swaps with FiroDEX (v0.9.7+0) and 1:1 wrapped rsFIRO via Rosen Bridge on Ethereum and BNB Chain."
---

# Trading and bridges

Beyond centralized exchanges (which often require KYC and [Exchange addresses](../privacy/exchange-addresses.md)), Firo supports two primary non-custodial rails for trading and cross-chain liquidity: **FiroDEX** for peer-to-peer atomic swaps and **Rosen Bridge (`rsFIRO`)** for 1:1 wrapped FIRO on Ethereum and BNB Chain.

!!! info "Applies to"
    Verified against **FiroDEX `v0.9.7+0`**, **Firo Core `v0.14.18.2`**, and **Campfire PWA `v0.1.22`** (Checked December 2026).

<div class="grid cards" markdown>

-   **[FiroDEX (`v0.9.7+0`)](#firodex-p2p-atomic-swaps)**

    ---

    Non-custodial peer-to-peer atomic swaps powered by the Komodo DeFi Framework, with Trezor hardware wallet support (transparent FIRO only).

-   **[Rosen Bridge (`rsFIRO`)](#rosen-bridge-and-rsfiro)**

    ---

    Bridge native transparent FIRO 1:1 to `rsFIRO` on Ethereum and BNB Chain, supported directly in Firo Core Qt and Campfire PWA.

-   **[Exchange addresses](../privacy/exchange-addresses.md)**

    ---

    Two-step Spark → transparent → `EXX...` workflow for depositing to centralized exchanges safely.

-   **[Get FIRO](../start/get-firo.md)**

    ---

    Overview of all ways to acquire FIRO, from exchanges and swaps to mining and masternodes.

</div>

## FiroDEX (P2P atomic swaps)

**FiroDEX** (`firoorg/firodex`, version `v0.9.7+0`) is a Flutter/Dart non-custodial multi-coin wallet and decentralized exchange powered by the **Komodo DeFi Framework** (KDF / `mm2`).

### How FiroDEX works

- **Peer-to-peer atomic swaps:** Trades execute via Hashed Time-Locked Contracts (HTLCs) directly between two counterparties' wallets across blockchains. Either both sides of the swap complete or both sides refund automatically after the timelock expires—no exchange holds user deposits.
- **Trezor support:** FiroDEX supports connecting a **Trezor** hardware wallet so private keys remain on the hardware device while trading.
- **Self-custodial seed:** FiroDEX manages its own multi-coin seed phrase locally; back up the seed before funding the wallet.

### Limitations and privacy workflow

- **Transparent FIRO only:** FiroDEX does **not** support Spark mints, Spark spends, or Spark Names. Atomic swap scripts require transparent UTXOs.
- **Restore privacy after swapping:** Once you receive transparent FIRO from a FiroDEX swap, send it to a fresh transparent `a...` address in Firo Core or Campfire and mint it into [Spark](../privacy/use-spark.md).
- **Keep the app open during a swap:** Atomic swaps require multiple on-chain steps (maker payment, taker payment, claim). Keep FiroDEX running and online until the swap reaches completion so timelock claims execute smoothly.

## Rosen Bridge and `rsFIRO`

**Rosen Bridge** connects native Firo with **Ethereum** and **BNB Chain** via **`rsFIRO`**, a 1:1 wrapped token backed by native FIRO locked on the Firo blockchain.

### Verified `rsFIRO` token contracts

Always verify the exact token contract address before swapping or adding `rsFIRO` to an EVM wallet:

| Network | Token symbol | Decimals | Verified contract address |
| --- | --- | --- | --- |
| **Ethereum** | `rsFIRO` | `8` | `0x2744ea5ac9b11cb5e3cd63d3a88e858336aeddc2` |
| **BNB Chain** | `rsFIRO` | `8` | `0x13cdb5f7f398f6af2cc3b34eb04476af3488853f` |

Every `1.00000000 rsFIRO` on Ethereum or BNB Chain corresponds 1:1 to `1.00000000 FIRO` held in Rosen's Firo lock address.

### Strict transparent P2PKH-only requirement

```mermaid
flowchart LR
    FIRO["Transparent FIRO (a... P2PKH)"] -->|"Lock tx + OP_RETURN metadata"| LOCK["Rosen FIRO Lock Address"]
    LOCK -->|"Ergo Watchers + Guards verify"| EVM["rsFIRO on Ethereum / BNB Chain"]
    EVM -->|"rsFIRO.transfer + payload"| EVMLOCK["Rosen EVM Lock"]
    EVMLOCK -->|"Watchers + Guards release"| FIRO2["Transparent FIRO (a... P2PKH only)"]
```

!!! danger "Transparent P2PKH (`a...`) only — no Spark, no `EXX...`, and no refunds"
    Rosen Bridge **only** supports standard transparent P2PKH (`a...`) addresses:

    - **Locking FIRO → EVM:** Must be sent as a transparent transaction containing the exact Rosen `OP_RETURN` payload (destination chain, declared bridge fee, destination network fee, and 20-byte EVM address).
    - **Exiting EVM → FIRO:** The destination must be a transparent **`a...`** P2PKH address. **Spark (`sm1...`) and Exchange (`EXX...`) addresses are rejected.**
    - **No automatic refund:** A bridge lock with a malformed payload, wrong destination chain byte, missing `OP_RETURN`, or declared bridge fee below Rosen's minimum is ignored permanently by Rosen Watchers and the locked coins cannot be automatically refunded.

Because crafting a raw Rosen `OP_RETURN` transaction manually is error-prone, use a wallet with native Rosen Bridge validation.

### Wallet support for Rosen Bridge

- **Campfire PWA (`v0.1.22`, [`pwa.buyfiro.app`](https://pwa.buyfiro.app)):** Includes an integrated Rosen Bridge interface for both **FIRO → Ethereum/BNB Chain** and **Ethereum/BNB Chain → FIRO**. It validates EIP-55 EVM checksums, enforces transparent P2PKH destinations, refuses stale quotes older than 10 minutes so bridge fees are never under-declared, and decodes and verifies its own generated payload bytes before signing.
- **Firo Core Qt (`v0.14.18.2`):** Includes native Rosen Bridge `OP_RETURN` parsing and validation (`RosenBridge::Parse`) in the **Send** UI. When bridging from Firo Core Qt, the wallet parses and displays the target chain, fees, and destination address for confirmation, rejects invalid payloads, and enforces sending from transparent funds only (`RosenBridgeRequiresTransparent`).

### Fee structure and settlement time

Rosen deducts fees directly from the bridged amount (`delivered = amount − bridgeFee − networkFee`):

| Fee component | Amount | Notes |
| --- | --- | --- |
| **Bridge fee** | **`max($10 worth of FIRO, 0.5%)`** | Applies in both directions; above $2,000 value, the 0.5% rate applies |
| **Destination network fee (BNB Chain)** | `~0.0167 FIRO` | Covers destination-chain delivery gas |
| **Destination network fee (Ethereum)** | `~0.05 FIRO` (declared safe figure) | Covers fluctuating Ethereum gas |
| **Destination network fee (Firo)** | `~0.005 FIRO` | Covers FIRO release transaction fee |

Observed crossing times:

- **FIRO → BNB Chain:** ~40 minutes
- **FIRO → Ethereum:** Can take several hours depending on confirmations and gas conditions
- **Ethereum / BNB Chain → FIRO:** ~25 to 60 minutes

### Bridge trust model

Unlike FiroDEX's peer-to-peer atomic swaps, Rosen Bridge is a **federated cross-chain bridge** anchored on the Ergo blockchain with two separated security layers:

1. **Watchers:** Independent nodes monitoring each connected chain (Firo, Ethereum, BNB Chain). Watchers observe lock events and report them to Ergo; they cannot move locked funds.
2. **Guards:** A threshold multisignature federation that independently verifies Watcher reports on the source chain before co-signing mints or releases on the destination chain.

**Trade-offs to weigh honestly:**

- **No bridge smart-contract risk on Firo itself** (Firo locks use standard UTXO scripts), and separating Watchers from Guards reduces single-party abuse.
- **Custodial federation risk still exists:** While holding `rsFIRO`, backing depends on the Guard threshold remaining honest, online, and uncompromised, as well as the security of the `rsFIRO` ERC-20/BEP-20 contracts on Ethereum and BNB Chain.
- **No on-chain privacy across the bridge:** Every Rosen lock and exit is public and transparent on both Firo and the EVM chain. If returning from `rsFIRO` to Firo, receive into a fresh transparent `a...` address and mint into Spark afterward—keeping timing and amount correlation in mind (see [Privacy practices](../privacy/privacy-practices.md)).

## Comparing trading options

| Method | Custody | Privacy | Hardware wallet | Best suited for |
| --- | --- | --- | --- | --- |
| **FiroDEX (`v0.9.7+0`)** | Non-custodial (HTLC atomic swaps) | Transparent FIRO on-chain; mint to Spark after | Trezor | Direct P2P swaps without bridge risk or KYC |
| **Rosen Bridge (`rsFIRO`)** | Federated Guard threshold | Transparent P2PKH on-chain; mint to Spark after | Compatible EVM wallets + Firo Core / Campfire PWA | Accessing Ethereum or BNB Chain DeFi liquidity (Uniswap, PancakeSwap) |
| **Centralized exchanges** | Custodial | Transparent (`EXX...` two-step deposit) + KYC | Withdraw to any wallet | Deep fiat/crypto order books |

## Next steps

- [Exchange addresses](../privacy/exchange-addresses.md) — safe two-step deposits to centralized exchanges using `EXX...`.
- [Use Spark](../privacy/use-spark.md) — mint transparent FIRO obtained from FiroDEX or Rosen Bridge into Spark.
- [Privacy practices](../privacy/privacy-practices.md) — avoid linking bridged or swapped amounts across transparent boundaries.
- [Campfire wallet guide](../wallets/campfire.md) — details on Campfire desktop/mobile and Campfire PWA.
- [Verify downloads](../security/verify-downloads.md) — verify Firo Core and wallet binaries before moving funds.

*[BEP-20]: BNB Smart Chain Token Standard 20
*[DeFi]: decentralized finance
*[DEX]: decentralized exchange
*[EIP-55]: Ethereum Improvement Proposal 55 (mixed-case checksum address encoding)
*[ERC-20]: Ethereum Request for Comments 20 (fungible token standard)
*[EVM]: Ethereum Virtual Machine
*[HTLC]: Hashed Time-Locked Contract
*[KYC]: know your customer
*[P2P]: peer-to-peer
*[P2PKH]: pay-to-public-key-hash
*[PWA]: Progressive Web App
*[UTXO]: unspent transaction output
