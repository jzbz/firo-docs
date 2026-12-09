---
description: "Architecture of the Firo software ecosystem: full nodes, wallets, ElectrumX, miners, libraries, network ports, and retired components."
---

# Firo software stack

A production Firo deployment typically combines `firod` as the consensus and P2P layer with one or more indexing, wallet, mining, or payment services on top. This page maps every active repository, its runtime role, and the exact ports and protocols connecting them.

!!! info "Applies to"
    Firo Core `v0.14.18.2`, Campfire `v2.7.5`, Campfire PWA `v0.1.22`, Electrum-FIRO `4.1.5.8`, ElectrumX-Firo `v1.19.0`, Firominer `v1.6.0`, FiroDEX `v0.9.7+0`, `libsparkmobile`, BTCPay Server Firo Plugin `v1.0.0`, and `firo-rs` `v0.1.0`. Checked December 2026.

!!! abstract "In short"
    Every component ultimately relies on **`firod`** for block validation, Spark cover-set state, and masternode quorum verification. Light wallets (Campfire, Campfire PWA, Electrum-FIRO) connect through **ElectrumX-Firo**; merchants running BTCPay Server and solo miners connect directly to **`firod` JSON-RPC**.

## System topology

```mermaid
flowchart LR
    P2P["Firo P2P Network<br/>(TCP 8168)"] <-->|"P2P + LLMQ + Dandelion++"| FIROD["firod (v0.14.18.2)<br/>txindex=1 default"]
    FIROD -->|"JSON-RPC HTTP :8888"| EX["ElectrumX-Firo (v1.19.0)<br/>spark.* + Evo index"]
    FIROD -->|"JSON-RPC HTTP :8888<br/>blocknotify / walletnotify"| BTCPAY["BTCPay Server<br/>Firo Plugin (v1.0.0)"]
    FIROD -->|"ZMQ pub/sub<br/>(4 topics)"| INDEXER["Custom Indexers /<br/>Exchange Backends"]
    FIROD <-->|"getwork HTTP :8888<br/>(solo mining)"| MINER["Firominer (v1.6.0)<br/>FiroPoW GPU"]
    POOL["Mining Pool<br/>Stratum Server"] <-->|"getblocktemplate /<br/>submitblock :8888"| FIROD
    MINER <-->|"Stratum TCP"| POOL
    EX <-->|"TCP :50001 / SSL :50002"| CAMPFIRE["Campfire (v2.7.5)<br/>libsparkmobile"]
    EX <-->|"WSS :50004"| PWA["Campfire PWA (v0.1.22)<br/>sparkmobile WASM"]
    EX <-->|"SSL :50002"| EF["Electrum-FIRO (4.1.5.8)<br/>Transparent only"]
    CLI["firo-cli / firo-rs"] -->|"JSON-RPC :8888"| FIROD
```

## Ports and connections

| Connection | Default port (mainnet) | Protocol | Notes |
|---|---|---|---|
| Peer-to-peer network | `8168` (`18168` testnet, `38168` devnet, `18444` regtest) | Firo P2P binary protocol (`PROTOCOL_VERSION = 90031`) | Masternodes must be reachable on IPv4 port `8168` on mainnet. |
| `firod` JSON-RPC & HTTP REST | `8888` (`18888` testnet, `38888` devnet, `28888` regtest) | Plain HTTP/1.1 JSON-RPC (and `/rest/*` when `-rest=1`) | Plain HTTP only (`-rpcssl` fails at startup). Bind to `127.0.0.1` or tunnel over SSH/TLS proxy. |
| `firod` ZeroMQ | Unset (operator-chosen, e.g. `tcp://127.0.0.1:28332`) | ZeroMQ PUB/SUB | Four topics: `hashblock`, `hashtx`, `rawblock`, `rawtx`. |
| ElectrumX-Firo TCP | `50001` | Electrum JSON-RPC over newline-delimited TCP | Plaintext; use only on trusted networks or behind Tor. |
| ElectrumX-Firo TLS | `50002` | Electrum JSON-RPC over TLS | Default endpoint for Campfire and Electrum-FIRO. |
| ElectrumX-Firo WebSocket | `50004` | Electrum JSON-RPC over WSS | Required by Campfire PWA browser clients. |
| ElectrumX-Firo admin RPC | `127.0.0.1:8000` | Local TCP JSON-RPC | Server status, peer management, and `electrumx_rpc` control. |

## Core binaries (`firoorg/firo`)

Firo Core `v0.14.18.2` builds four executables (there is **no** separate `firo-wallet` tool):

- **`firod`** — Headless full node, consensus validator, Spark/Evo state engine, mempool, JSON-RPC/REST/ZMQ server, and built-in Berkeley DB wallet. Runs with `-txindex=1` enabled by default.
- **`firo-qt`** — Qt 6.7.3 desktop application bundling the full node and GUI wallet (transparent, Spark V1/V2, Spark Names, and masternode tabs). Distributed natively and on Flathub (`org.firo.firo-qt`).
- **`firo-cli`** — Lightweight JSON-RPC client for querying and controlling a local or remote `firod` or `firo-qt` instance.
- **`firo-tx`** — Offline transaction construction and inspection tool for transparent transactions.

## Wallets and end-user applications

- **Campfire (`v2.7.5`)** — Official Spark-native light wallet written in Flutter/Dart (forked from Stack Wallet) backed by `flutter_libsparkmobile`. Available on Android, iOS, Linux (AppImage and Flatpak), macOS, and Windows. Supports Spark V1/V2, Spark Names, Spark address ownership proofs, transparent and Exchange addresses (`EXX...`), built-in Tor, custom ElectrumX servers, and Firo masternode management.
- **Campfire PWA (`v0.1.22`)** — Zero-bundler ES-module browser wallet hosted at `https://pwa.buyfiro.app`. Compiles `sparkmobile` to WebAssembly, connects to ElectrumX over `wss://:50004`, encrypts local storage with AES-256-GCM (derived via scrypt or WebAuthn PRF), verifies signed service-worker updates, and integrates Rosen Bridge (`rsFIRO` on Ethereum and BNB Chain).
- **Electrum-FIRO (`4.1.5.8`)** — Python/PyQt5 thin client for **transparent FIRO only**. It parses Spark spend transaction types (`9` and `11`) so transparent history syncs cleanly, but it cannot mint, hold, or spend Spark coins or Spark Names. Supports Trezor and Ledger hardware wallets, Exchange addresses (`EXX...`), and Electrum/BIP39/SLIP39 seeds.
- **FiroDEX (`v0.9.7+0`)** — Flutter/Dart non-custodial multi-coin wallet and atomic swap DEX built on the Komodo DeFi Framework (KDF / `mm2`). Supports transparent FIRO and Trezor hardware wallets; does not support Spark.
- **Firo Masternode Tool (`v1.0.7`)** — Python desktop utility for registering and managing DIP3 masternodes with Trezor, Ledger, and KeepKey hardware wallets (last updated 2024).

## Indexers, miners, payment processors, and libraries

- **ElectrumX-Firo (`v1.19.0`)** — Python (>= 3.10) Electrum server extended with 11 `spark.*` methods (cover-set queries, anonymity-set metadata, coin lookups, Spark Name resolution, and tag checks) plus Evolution/ProTx queries. Requires a non-pruning `firod` with `txindex=1`.
- **Firominer (`v1.6.0`)** — C++17 GPU miner implementing FiroPoW (ProgPoW 0.9.4). Ships `cuda12.9-opencl` (NVIDIA) and `opencl` (AMD/non-NVIDIA) builds plus an optional Qt 6 GUI (`firominer-gui`). Supports Stratum pool mining (`-P stratum+tcp://...`) and `getwork://` solo mining directly against `firod` (`-r <address>`).
- **BTCPay Server Firo Plugin (`v1.0.0`)** — C# / `.NET 10.0` plugin for `BTCPayServer >= 2.1.0`. Talks directly to `firod` JSON-RPC without NBXplorer, issues a unique Spark address per invoice via `getnewsparkaddress`, tracks InstantSend 0-conf and ChainLock 1-conf settlement, and uses `blocknotify`/`walletnotify` hooks.
- **`libsparkmobile` (`firoorg/sparkmobile`)** — C++17 static library (`libsparkmobile.a`) with vendored `libsecp256k1` and ChaCha20-Poly1305 AEAD. Provides Spark V1/V2 proving, verification, coin recovery, and Spark Names for light wallets (via Dart FFI in `flutter_libsparkmobile` and WebAssembly in Campfire PWA).
- **`firo-rs` (`jzbz/firo-rs`, `v0.1.0`)** — 10-crate pure-Rust library suite (`#![forbid(unsafe_code)]`, Rust Edition 2024, MSRV 1.85). Core crates (`firo-hashes`, `firo-primitives`, `firo-crypto`, `firo-pow`, `firo-spark`, `firo-evo`) are `no_std + alloc`, complemented by `firo-p2p`, `firo-rpc`, `firo-wallet`, and the umbrella `firo` crate. Not independently audited.

## Active repositories summary

| Repository | Language / runtime | Current version | Spark V2 support |
|---|---|---|---|
| `firoorg/firo` | C++20 / C11 / Qt 6.7.3 | `v0.14.18.2` | Full (consensus + wallet) |
| `firoorg/sparkmobile` | C++17 (`libsparkmobile.a`) | `main` | Full (proving + verification) |
| `firoorg/campfire` | Flutter / Dart + C++ FFI | `v2.7.5` | Full |
| `firoorg/campfire-firo-pwa` | ES Modules + WASM | `v0.1.22` | Full |
| `firoorg/electrumx-firo` | Python >= 3.10 | `v1.19.0` | Full (`spark.*` indexer) |
| `firoorg/btcpayserver-firo-plugin` | C# / `.NET 10.0` | `v1.0.0` | Full (via `firod` RPC) |
| `firoorg/electrum-firo` | Python / PyQt5 | `4.1.5.8` | Parses tx types 9 & 11; transparent-only wallet |
| `firoorg/firominer` | C++17 / CUDA / OpenCL | `v1.6.0` | N/A (PoW miner) |
| `firoorg/firodex` | Flutter / Dart / KDF | `v0.9.7+0` | Transparent-only |
| `jzbz/firo-rs` | Rust (Edition 2024) | `v0.1.0` | Full (unaudited) |

## Retired and removed components

Do not build new integrations against these deprecated systems or expect `firod v0.14.18.2` to execute them:

- **Zerocoin (`libzerocoin`)** — Disabled at mainnet block `157,000`. Legacy Zerocoin coins are unspendable.
- **Sigma** — Closed at mainnet block `1,104,500`; Sigma code was stripped from Firo Core in `v0.14.15.0`.
- **Lelantus (`TRANSACTION_LELANTUS = 8`)** — Disabled at mainnet block `1,223,500`; Lelantus code was stripped from Firo Core in `v0.14.16.1`.
- **Bitcore / Insight legacy explorers** — Superseded by `firod` with built-in indexes (`-txindex`, `-addressindex`, `-spentindex`, `-timestampindex`) and `electrumx-firo`.

## Next steps

- [Compare Firo with Bitcoin Core](firo-for-bitcoin-developers.md) before reusing Bitcoin libraries or RPC clients.
- [Inspect network parameters across mainnet, testnet, devnet, and regtest](../environment/index.md).
- [Run a production `firod` node](../operate/production-node.md) or [deploy ElectrumX-Firo](../operate/electrumx-server.md).
- [Explore `libsparkmobile`](../libraries/libsparkmobile.md) and [`firo-rs`](../libraries/firo-rs.md).

*[AEAD]: authenticated encryption with associated data
*[DEX]: decentralized exchange
*[FFI]: foreign function interface
*[GPU]: graphics processing unit
*[GUI]: graphical user interface
*[LLMQ]: Long-Living Masternode Quorum
*[MSRV]: minimum supported Rust version
*[P2P]: peer-to-peer
*[PoW]: proof of work
*[PWA]: progressive web application
*[RPC]: remote procedure call
*[TLS]: Transport Layer Security
*[WASM]: WebAssembly
*[WSS]: WebSocket Secure
*[ZMQ]: ZeroMQ
