---
description: "Ways to acquire FIRO: centralized exchanges and Exchange addresses, non-custodial swaps with FiroDEX, Rosen Bridge and rsFIRO, GPU mining, masternode rewards, and withdrawing to self-custody."
---

# Get FIRO

!!! info "Applies to"
    **Firo Core `0.14.18.2`**, **Campfire `2.7.5`**, **Campfire PWA `0.1.22`**, **FiroDEX `0.9.7+0`**, and **Firominer `1.6.0`** (Checked December 2026).

!!! abstract "In short"
    You can acquire FIRO through centralized exchanges, non-custodial atomic swaps (**FiroDEX**), cross-chain bridging (**Rosen Bridge** / `rsFIRO`), built-in swap services in **Campfire PWA** (`buyfiro.app`), or by earning block rewards from **FiroPoW GPU mining** and **masternodes**. Always withdraw purchased FIRO to your own wallet and mint it into Spark if you want privacy.

## Option 1: Centralized exchanges

Centralized exchanges remain the most common on-ramp for buying FIRO with fiat currency or major cryptocurrencies (BTC, USDT, etc.). Current exchange listings are maintained on [firo.org](https://firo.org/).

### Withdrawing from an exchange

1. Generate a **transparent receiving address** (`a...`) in [Campfire](../wallets/campfire.md) or [Firo Core](../wallets/firo-core.md). Most centralized exchanges only support withdrawals to transparent addresses, not `sm1...` Spark addresses.
2. Start with a small test withdrawal first.
3. Wait for `1` confirmation, verify the funds appear in your wallet, and then **Make Private / Anonymize** those coins into Spark.

### Note on Exchange addresses (`EXX...`)

Many exchanges use Firo's special **Exchange addresses** (starting with `EXX...`) for customer deposits so they can enforce transparent-origin compliance at the protocol level.

- When you **withdraw** from an exchange to your wallet, you give the exchange your regular `a...` transparent address.
- When you later **deposit** back to an exchange that gives you an `EXX...` address, Firo's consensus rules **forbid sending directly from Spark** (or from a mining coinbase) to an `EXX...` address. You must first send from Spark to your own transparent `a...` address, wait for confirmation, and then send from that transparent address to `EXX...`. See [Exchange addresses](../privacy/exchange-addresses.md).

!!! warning "Do not leave coins on an exchange"
    An exchange holds the private keys to your balance. Withdraw to a self-custody wallet where you control the BIP39 recovery phrase.

## Option 2: Non-custodial swaps and bridges

If you already hold another cryptocurrency and want to acquire FIRO without creating a custodial exchange account, three decentralized paths are available:

### FiroDEX (atomic swaps)

**FiroDEX** (`v0.9.7+0`) is a non-custodial multi-coin wallet and peer-to-peer atomic swap application powered by the Komodo DeFi Framework. Trades execute directly between participants without depositing funds with an intermediary.

- **Important limitation**: FiroDEX supports **transparent FIRO only** (no Spark). After completing a swap in FiroDEX, transfer your FIRO to Campfire or Firo Core and mint it into Spark for privacy.
- See [Trading and bridges](../trading/index.md) for setup details.

### Rosen Bridge and `rsFIRO`

**`rsFIRO`** is a 1:1 wrapped representation of FIRO bridged via the decentralized **Rosen Bridge** on Ethereum and BNB Chain:

| Network | `rsFIRO` token contract | Decimals |
| --- | --- | --- |
| Ethereum | `0x2744ea5ac9b11cb5e3cd63d3a88e858336aeddc2` | `8` |
| BNB Chain | `0x13cdb5f7f398f6af2cc3b34eb04476af3488853f` | `8` |

You can swap for `rsFIRO` on decentralized exchanges (such as Uniswap on Ethereum or PancakeSwap on BNB Chain) and bridge it back to native FIRO through Rosen Bridge.

- **Built-in flow**: [Campfire PWA](../wallets/campfire.md#campfire-pwa) (`https://pwa.buyfiro.app`) integrates an Ethereum/BNB wallet, `rsFIRO` swaps, and direct **FIRO ↔ `rsFIRO` bridging**, as well as buying FIRO with BTC, ETH, USDT, and other coins via `buyfiro.app`.
- **Transparent address rule**: Rosen Bridge transactions require a standard transparent P2PKH (`a...`) address—Spark (`sm1...`) and Exchange (`EXX...`) addresses are not accepted by the bridge.

### Instant swap services in Campfire

Campfire (`2.7.5`) includes optional third-party swap integrations for exchanging other coins into FIRO directly inside the app. Check the quoted rate, spread, and service terms before confirming a swap, and mint received transparent FIRO into Spark once confirmed.

## Option 3: Earn FIRO by participating in the network

### GPU mining (FiroPoW)

Anyone with a modern GPU with at least **8 GB of VRAM** can mine FIRO using [Firominer](../mining/firominer.md) (`1.6.0`). Miners earn `5%` of the block subsidy (`0.3125 FIRO` per block during Stage 4.1, then `0.05 FIRO` in tail emission) plus `100%` of transaction fees. Pool mining provides steady smaller payouts, while solo mining against `firod` pays the full miner share when you find a block. See [Mining FIRO](../mining/index.md).

### Operating a masternode

Holders with **`1,000 FIRO`** can lock that collateral in a deterministic masternode and earn **`70%` of the block subsidy** (`4.375 FIRO` per payout during Stage 4.1, then `0.70 FIRO` in tail emission) on a deterministic rotation. Masternodes require an always-online server with a static IPv4 address (or a hosting provider). See [Masternodes](../masternodes/index.md).

## After you acquire FIRO: self-custody checklist

1. **Move coins off custodial platforms** into a wallet whose 24-word seed phrase you backed up offline.
2. **Mint transparent coins into Spark** so your holdings are not publicly linked to your exchange or bridge address.
3. **Avoid reusing transparent addresses** across multiple exchange withdrawals or public payments.

## Next steps

- [Choose a wallet](../wallets/index.md): compare every official wallet before withdrawing funds.
- [Trading and bridges](../trading/index.md): detailed guide to FiroDEX atomic swaps and Rosen Bridge (`rsFIRO`).
- [Use Spark](../privacy/use-spark.md): privatize newly acquired FIRO and check your privacy practices.
- [Mining FIRO](../mining/index.md): start mining FiroPoW on your GPU.

*[BIP39]: Bitcoin Improvement Proposal 39
*[BTC]: Bitcoin
*[ETH]: Ether
*[GPU]: graphics processing unit
*[IPv4]: Internet Protocol version 4
*[P2PKH]: Pay-to-Public-Key-Hash
*[PWA]: progressive web app
*[USDT]: Tether USD
*[VRAM]: video random-access memory
