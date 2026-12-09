---
description: Overview of Firo developer libraries and SDKs — libsparkmobile (C++17), flutter_libsparkmobile (Dart/Flutter FFI), and firo-rs (pure Rust) — and when to choose each.
---

# Libraries and SDKs

Building Firo wallets, indexers, verifiers, or backend tooling does not require re-implementing Spark zero-knowledge proofs, FiroPoW, or Evolution BLS signatures from scratch. Three maintained libraries cover native mobile, cross-platform Flutter, browser WebAssembly, and pure-Rust environments.

!!! info "Applies to"
    Verified against **`firoorg/sparkmobile`** (H2 / Spark V2), **`firoorg/flutter_libsparkmobile`** (used by Campfire `v2.7.5`), and **`jzbz/firo-rs` `v0.1.0`**. Checked December 2026.

<div class="grid cards" markdown>

-   **[libsparkmobile (C++17)](libsparkmobile.md)**

    ---

    Official C++17 Spark cryptographic engine powering Campfire (via FFI) and Campfire PWA (via Emscripten WASM).

-   **[firo-rs (Rust)](firo-rs.md)**

    ---

    10-crate pure-Rust suite covering consensus primitives, Spark V1/V2, FiroPoW, Evo/BLS, P2P, typed JSON-RPC, and a unified HD wallet.

</div>

## Library comparison

| Feature | `libsparkmobile` (`firoorg/sparkmobile`) | `flutter_libsparkmobile` (`firoorg/flutter_libsparkmobile`) | `firo-rs` (`jzbz/firo-rs`) |
| --- | --- | --- | --- |
| **Language / Runtime** | C++17 static library (`libsparkmobile.a`) | Dart / Flutter FFI plugin wrapping `libsparkmobile` | Pure Rust (Edition 2024, MSRV `1.85`, `#![forbid(unsafe_code)]`) |
| **Embedded / `no_std`** | No (requires OpenSSL, `libsecp256k1`, C++ stdlib) | No (mobile/desktop Flutter targets) | Yes (`no_std + alloc` for all 6 core/crypto/pow/spark/evo crates) |
| **WebAssembly (browser)** | Yes (compiled via Emscripten in Campfire PWA) | No | Core crates target `wasm32` (`no_std + alloc`) |
| **Spark V1 & V2 proofs** | Yes (Chaum V1/V2, Grootle, Bulletproofs+, Schnorr, AEAD) | Yes (exposes `libsparkmobile` via C FFI) | Yes (pure-Rust `firo-spark` over `k256`) |
| **Spark Names** | Yes (`GetSparkNameScript`, commitment & ownership helpers) | Yes | Wire structures (`SparkNameTxData`) |
| **Transparent txs & HD keys** | Partial (`bitcoin/` script & serialization helpers; wallet manages BIP32/UTXOs) | Delegated to host Flutter wallet | Yes (`firo-primitives`, `firo-crypto`, `firo-wallet`) |
| **Exchange-address guardrail** | Enforced by host wallet | Enforced by host wallet | Built-in (`WalletError::ExchangeAddressForbidden`) |
| **FiroPoW & Evo/LLMQ/BLS** | No | No | Yes (`firo-pow`, `firo-evo`, `firo-crypto::bls` Legacy + Basic) |
| **`firod` JSON-RPC / P2P** | No (pair with ElectrumX-Firo) | No (pair with ElectrumX-Firo) | Yes (`firo-rpc` async HTTP, `firo-p2p` async Tokio TCP) |
| **Production track record** | Production engine in Campfire & Campfire PWA | Production plugin in Campfire & Stack Wallet | `v0.1.0`; regtest & mainnet-fixture verified; **not independently audited** |

## When to choose each library

- **Choose `libsparkmobile`** when building a native C++, Swift, Kotlin, or Emscripten WebAssembly wallet that needs Firo's canonical C++ Spark prover/verifier (`Spark V1`, `Spark V2`, and `Spark Names`) backed by ElectrumX-Firo.
- **Choose `flutter_libsparkmobile`** when building a Flutter/Dart application (Android, iOS, Linux, macOS, Windows) and you want ready-made `ffigen` Dart bindings over `libsparkmobile` matching Campfire's integration.
- **Choose `firo-rs`** when building Rust services, CLI tools, hardware/embedded (`no_std`) signers, block/header verifiers (FiroPoW, ChainLocks, InstantSend), typed `firod` JSON-RPC clients, or custom Rust wallets — keeping its audit status in mind before holding mainnet funds.
- **Skip client-side crypto libraries altogether** if your server runs its own trusted `firod` node (for example, an exchange hot wallet or merchant checkout). In that case, call [`firod` JSON-RPC](../api/firod-json-rpc.md) directly instead of re-implementing cover-set syncing.

## Next steps

- Integrate the official C++17 Spark engine with the [`libsparkmobile` guide](libsparkmobile.md).
- Explore the 10-crate Rust workspace in the [`firo-rs` guide](firo-rs.md).
- Connect a light wallet to the [ElectrumX-Firo protocol](../api/electrumx-protocol.md).
- Review end-to-end wallet architecture in the [Wallet integration guide](../integrate/wallet-support.md).

*[SDK]: software development kit
*[FFI]: foreign function interface
*[WASM]: WebAssembly
*[PWA]: progressive web app
*[MSRV]: minimum supported Rust version
*[AEAD]: authenticated encryption with associated data
*[BLS]: Boneh-Lynn-Shacham
*[LLMQ]: long-living masternode quorum
*[UTXO]: unspent transaction output
*[RPC]: remote procedure call
