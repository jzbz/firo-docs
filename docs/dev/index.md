---
description: "Developer documentation for building on Firo: consensus protocol, JSON-RPC and ElectrumX APIs, SDKs, integration guides, and node operations."
---

# Firo developer documentation

Firo is a proof-of-work UTXO cryptocurrency combining the **Spark** zero-knowledge privacy protocol, **Spark Names**, **Evolution** deterministic masternodes with **LLMQ** ChainLocks and InstantSend, and **FiroPoW** (ProgPoW 0.9.4) mining. This section documents the wire formats, cryptographic primitives, RPC and ElectrumX interfaces, client libraries, and operational requirements for building software on Firo.

!!! info "Applies to"
    Verified against **Firo Core `v0.14.18.2`** (`firoorg/firo`, released October 16, 2026) and the ecosystem releases listed below. Checked December 2026.

## Pick your path

<div class="grid cards" markdown>

-   **[Software stack](start/software-stack.md)**

    ---

    Map of `firod`, wallets, ElectrumX, miners, libraries, ports, and how components connect.

-   **[Firo for Bitcoin developers](start/firo-for-bitcoin-developers.md)**

    ---

    Exact differences from Bitcoin Core: 3-era headers, v3 special transactions, Spark, Evo, and RPC quirks.

-   **[Networks and environments](environment/index.md)**

    ---

    Mainnet, testnet, devnet, and regtest parameters, building `firod` from source, and local regtest workflows.

-   **[Protocol for builders](protocol/index.md)**

    ---

    Consensus-level specifications for blocks, FiroPoW, scripts, keys, Spark V1/V2, and Evolution LLMQs.

-   **[APIs](api/index.md)**

    ---

    `firod` JSON-RPC, HTTP REST, ZeroMQ notifications, and the ElectrumX-Firo `spark.*` protocol.

-   **[Libraries and SDKs](libraries/index.md)**

    ---

    `libsparkmobile` (C++/FFI/WASM) for Spark light wallets and `firo-rs` (pure Rust) for protocol tooling.

-   **[Integration guides](integrate/index.md)**

    ---

    End-to-end guides for exchanges (`EXX...` addresses), multi-asset wallets, and BTCPay Server merchants.

-   **[Run infrastructure](operate/index.md)**

    ---

    Hardening production `firod` nodes, running ElectrumX-Firo servers, and operating mining pools.

</div>

## Consensus reference

Firo does not publish a single standalone specification PDF that supersedes running code. **`firod` (`firoorg/firo`, currently `v0.14.18.2`) is the canonical consensus reference** for block validation, script execution, Spark V1/V2 zero-knowledge proofs, Spark Names, and Evolution deterministic masternode quorums. When an external library, wallet, or documentation summary disagrees with `firod`, `firod`'s validation logic defines network consensus.

For developers reading the source directly, consensus-critical code is concentrated in:

- `src/chainparams.cpp` and `src/firo_params.h` — network magic, ports, activation heights, LLMQ parameters, and subsidy schedules.
- `src/primitives/block.h`, `src/primitives/transaction.h`, and `src/pow.cpp` — 3-era block headers, v3 special transaction framing, and difficulty adjustment.
- `src/validation.cpp` and `src/script/` — block/transaction validation, `OP_EXCHANGEADDR`, and `OP_SPARKNAMEID`.
- `src/libspark/`, `src/spark/`, and `src/sparkname.h` — Spark V1/V2 cryptography, cover-set state, and Spark Names.
- `src/evo/` and `src/llmq/` — DIP2/DIP3 special transactions, deterministic masternode lists, DKG, ChainLocks, and InstantSend.

## Verified software versions

| Component | Repository | Version | Role |
|---|---|---|---|
| **Firo Core** (`firod`, `firo-qt`, `firo-cli`, `firo-tx`) | [`firoorg/firo`](https://github.com/firoorg/firo) | `v0.14.18.2` | Reference full node, consensus engine, desktop GUI, CLI, and tx utility |
| **Campfire** | [`firoorg/campfire`](https://github.com/firoorg/campfire) | `v2.7.5` | Flutter/Dart Spark-native desktop and mobile wallet |
| **Campfire PWA** | [`firoorg/campfire-firo-pwa`](https://github.com/firoorg/campfire-firo-pwa) | `v0.1.22` | Zero-bundler browser PWA compiling `sparkmobile` to WebAssembly |
| **Electrum-FIRO** | [`firoorg/electrum-firo`](https://github.com/firoorg/electrum-firo) | `4.1.5.8` | Python/PyQt5 transparent-only thin wallet (Trezor and Ledger support) |
| **ElectrumX-Firo** | [`firoorg/electrumx-firo`](https://github.com/firoorg/electrumx-firo) | `v1.19.0` | Python Electrum server with `spark.*` and Evo protocol extensions |
| **Firominer** | [`firoorg/firominer`](https://github.com/firoorg/firominer) | `v1.6.0` | C++17 CUDA/OpenCL GPU miner for FiroPoW (ProgPoW 0.9.4) |
| **libsparkmobile** | [`firoorg/sparkmobile`](https://github.com/firoorg/sparkmobile) | `main` (`libsparkmobile.a`) | C++17 Spark V1/V2 and Spark Names proving/verification library |
| **BTCPay Server Firo Plugin** | [`firoorg/btcpayserver-firo-plugin`](https://github.com/firoorg/btcpayserver-firo-plugin) | `v1.0.0` | `.NET 10.0` BTCPay plugin using direct `firod` JSON-RPC and Spark invoices |
| **firo-rs** | [`jzbz/firo-rs`](https://github.com/jzbz/firo-rs) | `v0.1.0` | Pure-Rust 10-crate protocol, Spark, Evo, P2P, RPC, and wallet suite (unaudited) |

## Upstream source documentation

The `firoorg/firo` repository includes additional design and build notes in its `doc/` tree. Keep in mind that some legacy upstream build guides still reference Autotools (`./autogen.sh`), which was removed in favor of CMake >= 3.22; see [Build from source](environment/build-from-source.md) for current instructions.

| Upstream file | Scope |
|---|---|
| `doc/REST-interface.md` | Unauthenticated HTTP REST endpoints enabled by `-rest=1` |
| `doc/zmq.md` | ZeroMQ topic framing and socket configuration |
| `doc/tor.md` | Running `firod` over Tor and hidden services |
| `doc/developer-notes.md` | C++ coding style, locking conventions, and serialization guidelines |
| `doc/release-notes/` | Per-release consensus changes, RPC updates, and upgrade notes |
| `ZNODE.md` | Masternode setup notes in the repository root |

## Where to ask and security disclosure

- **Developer discussion and support:** [Firo Discord](https://discord.gg/TGZPRbRT3Y), [Firo Telegram](https://t.me/firoorg), and GitHub Issues on the relevant [`firoorg`](https://github.com/firoorg) repository.
- **Release verification:** Official Firo Core, Campfire, and Electrum-FIRO release checksums are signed with the release GPG key (`reuben@firo.org`, Ed25519 fingerprint `0186 454D 63E8 3D85 EF91 DE4E 1290 A1D0 FA7E E109`, published at `https://firo.org/reuben.asc` and `reuben.asc` in `firoorg/firo`).
- **Security vulnerabilities:** Do not open public GitHub issues for consensus, cryptographic, or wallet vulnerabilities. Report security findings privately through the security contact channels listed on [firo.org](https://firo.org/) or encrypted to the release GPG key.

## Next steps

- [Explore the Firo software stack](start/software-stack.md) to see how nodes, wallets, ElectrumX, and miners fit together.
- [Read Firo for Bitcoin developers](start/firo-for-bitcoin-developers.md) if you already know Bitcoin Core.
- [Set up a local regtest node](environment/regtest.md) to mint Spark V2 coins and test RPC calls locally.
- [Make your first JSON-RPC call](api/first-rpc-call.md) against a running `firod`.
- [Review the contributing guide](contributing/index.md) before opening pull requests.

*[CLI]: command-line interface
*[DKG]: distributed key generation
*[FFI]: foreign function interface
*[GPG]: GNU Privacy Guard
*[GUI]: graphical user interface
*[LLMQ]: Long-Living Masternode Quorum
*[PWA]: progressive web application
*[RPC]: remote procedure call
*[SDK]: software development kit
*[UTXO]: unspent transaction output
*[WASM]: WebAssembly
