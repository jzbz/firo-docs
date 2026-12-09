---
description: Developer guide to jzbz/firo-rs v0.1.0 — 10-crate pure-Rust library suite for Firo consensus, Spark V1/V2, FiroPoW, Evo/BLS, P2P, typed JSON-RPC, and a unified transparent + Spark HD wallet.
---

# `firo-rs` (Rust)

**`firo-rs`** (`jzbz/firo-rs`, `v0.1.0`) is a MIT-licensed, 10-crate pure-Rust library suite built directly against `firoorg/firo` as the specification. It targets **Rust Edition 2024** (MSRV **`1.85`**), enforces `#![forbid(unsafe_code)]` across every crate, and supports `#![no_std]` with `alloc` across all consensus, cryptography, FiroPoW, Spark, and Evolution crates.

!!! info "Applies to"
    Verified against **`jzbz/firo-rs` `v0.1.0`** (interoperability verified against **Firo Core `v0.14.18.2`**). Checked December 2026.

!!! warning "Audit status and testing boundaries"
    - **Not independently audited**: Wire formats and cryptographic primitives are pinned against `firoorg/firo`, official test vectors, real mainnet on-chain fixtures (including mainnet FiroPoW block `1,426,174` and a 21.7 KiB Spark V2 spend at height `1,426,172`), property-based fuzzing (`proptest`), and two-way live `firod v0.14.18.2 -regtest` interoperability. That does **not** replace an independent security audit for logic, side-channel, or memory-handling bugs.
    - **Untested live network flows**: Live mainnet/testnet P2P sync and live LLMQ ChainLock / InstantSend / `mnlistdiff` wire sessions against a masternode network have **not yet been tested**. Test thoroughly on regtest and testnet before handling mainnet funds.

---

## Security design highlights

- **No `unsafe` code**: `#![forbid(unsafe_code)]` is enforced workspace-wide. Low-level curve, hash, and cipher primitives are delegated to widely used Rust crates (`k256`, `ark-bls12-381`, `sha2`, `sha3`, `ripemd`, `hmac`, `aes`, `chacha20poly1305`, `bip39`, `bech32`, `bs58`).
- **Zeroization and redacted `Debug`**: `SecretKey`, `ExtendedPrivKey`, `SpendKey`, `FullViewKey`, and intermediate BIP39/Spark derivation seeds implement `Zeroize` / `ZeroizeOnDrop`. `SecretKey`, `SpendKey`, and `ExtendedPrivKey` redact secret bytes in `Debug` output.
- **Deterministic ECDSA**: RFC 6979 deterministic nonces with low-S normalization.
- **Bounded deserialization**: `CompactSize` rejects non-minimal encodings; consensus vector decoding enforces a `32 MiB` pre-allocation ceiling; `firo-p2p` checks network magic, ASCII command framing, payload size (`<= 32 MiB`), and `SHA256d` checksums before decoding.
- **Exchange-address guardrail**: `firo-wallet` refuses to build any Spark spend that pays a transparent output to an Exchange address (`EXX`/`EXT`/`EXD`/`EXR`), returning `WalletError::ExchangeAddressForbidden`.
- **Legacy privacy systems out of scope**: Zerocoin, Sigma, and Lelantus proving/verification are omitted, while their script opcodes and `TxType` discriminants (`0..=11`) remain in `firo-primitives` so historical blocks parse cleanly.

!!! tip "Enable release overflow checks in consuming binaries"
    Cargo ignores `[profile]` sections inside library crates. Every binary crate that depends on `firo-rs` should enable arithmetic overflow checks in release mode:

    ```toml
    [profile.release]
    overflow-checks = true
    ```

---

## Workspace crates (10 crates)

| Crate | `no_std + alloc` | Responsibility |
| --- | :---: | --- |
| `firo-hashes` | Yes | `Sha256`, `Sha256d`, `Hash160`, `Uint256`, and typed digests (`BlockHash`, `Txid`, `Wtxid`, `MerkleRoot`, `MixHash`, `PubkeyHash`, `ScriptHash`) with Firo Core reversed-hex display. |
| `firo-primitives` | Yes | Canonical `CompactSize` / `CDataStream` codec, Mainnet/Testnet/Devnet/Regtest `ChainParams`, `Amount`/`FeeRate`, 3-era `BlockHeader` (`Legacy` / `MTP` / `ProgPoW`), `Block`, v1/v2/v3 `Transaction` + `TxType`, `ScriptBuf` & Firo opcodes, transparent & Exchange addresses. |
| `firo-crypto` | Yes | secp256k1 keys & WIF, RFC 6979 low-S ECDSA, BIP32/39/44 (`136'`), `"Zcoin Signed Message:\n"`, legacy/v3/SegWit-v0 sighash, and Dash/Firo **BLS12-381** (`BlsScheme::Legacy` & IETF `BlsScheme::Basic` with Lagrange threshold recovery). |
| `firo-pow` | Yes | **FiroPoW** (`ProgPoW 0.9.4`, 1-block period) Keccak-f[800], Ethash light-cache/dataset item generation, per-network epoch clamping (`max_pp_epoch` / `terminal_pp_epoch`), and `verify_header`. |
| `firo-spark` | Yes | Pure-Rust `libspark`: 34-byte `SparkPoint` + Pippenger MSM, `SparkHash`/`SparkKdf`, `F4Grumble`, key-committing ChaCha20-Poly1305 AEAD, `SpendKey`/`FullViewKey`/`IncomingViewKey`, Bech32m `SparkAddress`, `OwnershipProof`, `Coin`, `MintTransaction`, Schnorr / Chaum (`V1` & `V2`) / Grootle / Bulletproofs+, `SpendTransaction` (`V1` & `V2`), and `SparkNameTxData`. |
| `firo-evo` | Yes | DIP2/DIP3 special txs (`ProRegTx`, `ProUpServTx`, `ProUpRegTx`, `ProUpRevTx`, `CbTx` v1/v2, `SporkTx`), `ServiceAddr` & canonical `DynBitSet`, `SimplifiedMnList` / `MnListDiff`, LLMQ `FinalCommitment`, `ChainLockSig` (`CLSIG`), and `InstantSendLock` (`ISLOCK`). |
| `firo-p2p` | `std` | 24-byte `CMessageHeader` framing, `PROTOCOL_VERSION = 90031` messages (`mnauth`, Dandelion++, `getmnlistd`/`mnlistdiff`, `qfcommit`, `clsig`, `islock`), and async `tokio` TCP `PeerConnection`. |
| `firo-rpc` | `std` | Async `firod` JSON-RPC client with HTTP Basic and `.cookie` auth, request batching, raw block/tx decoding, and typed methods for blockchain, mining, Evo/LLMQ, Spark, and Spark Names. |
| `firo-wallet` | `std` | Unified BIP44 transparent + Spark HD keyring (`m/44'/136'/0'/6/1`, change diversifier `0x270F`), pluggable `WalletStore` (`MemoryStore` & atomic `JsonFileStore`), coin selection, transparent P2PKH / Spark Mint / Spark Spend (`V1` & `V2`) builders, block/tx scanner, and Exchange-address guardrail. |
| `firo` | Optional | Top-level umbrella crate re-exporting all sub-crates behind Cargo feature flags. |

---

## Feature flags and `no_std + alloc`

Add the umbrella crate with only the features needed:

```toml
[dependencies]
firo = { version = "0.1", features = ["full"] }
```

| Feature (`firo`) | Default | Effect |
| --- | :---: | --- |
| `std` | Yes | Enables `std` across dependencies and `std::error::Error` impls. |
| `crypto` | Yes | Re-exports `firo-crypto` as `firo::crypto`. |
| `pow` | Yes | Re-exports `firo-pow` as `firo::pow`. |
| `spark` | Yes | Re-exports `firo-spark` as `firo::spark`. |
| `evo` | Yes | Re-exports `firo-evo` as `firo::evo`. |
| `p2p` | No | Enables `std` and re-exports `firo-p2p` as `firo::p2p`. |
| `rpc` | No | Enables `std` and re-exports `firo-rpc` as `firo::rpc`. |
| `wallet` | No | Enables `std`, `crypto`, `spark`, and re-exports `firo-wallet` as `firo::wallet`. |
| `serde` | No | Enables `serde` serialization across core, crypto, evo, and p2p types. |
| `full` | No | Enables all features above. |

For `no_std + alloc` targets (such as embedded signers or `wasm32`), disable default features:

```toml
[dependencies]
firo = { version = "0.1", default-features = false, features = ["crypto", "spark", "evo"] }
```

In `firo-rpc`, `rustls-tls` is enabled by default so HTTPS reverse-proxied RPC endpoints work without system OpenSSL; disabling default features builds a minimal HTTP-only client.

---

## Code examples

### 1. Addresses and Exchange-address guardrail

Testnet and Regtest share P2PKH (`65`) and P2SH (`178`) version bytes, so always use `TransparentAddress::parse_for_network` when the target network is known:

```rust
use firo::{Network, TransparentAddress};

let addr = TransparentAddress::parse_for_network(
    "aFrAVZFr8pva5mG8XKaUH8EXcFVVNxLiuB",
    Network::Mainnet,
)?;
assert!(!addr.is_exchange());

let script = addr.script_pubkey(); // OP_DUP OP_HASH160 <20B> OP_EQUALVERIFY OP_CHECKSIG
assert_eq!(
    TransparentAddress::from_script(&script, Network::Mainnet),
    Some(addr),
);
```

### 2. Unified BIP44 transparent + Spark V2 wallet flow

`firo-wallet` derives both transparent (`m/44'/136'/0'/0/i`) and Spark (`m/44'/136'/0'/6/1`, pinned `s2` derivation from `"s2_generation"`) keys from a single BIP39 mnemonic and computes `OP_SPARKMINT` / `OP_SPARKSMINT` `serial_context` automatically:

```rust
use firo::crypto::mnemonic::Mnemonic;
use firo::spark::SpendTransactionVersion;
use firo::wallet::{SparkRecipient, TransparentRecipient, Wallet};
use firo::{Amount, FeeRate, Network};

let mnemonic = Mnemonic::parse("abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about")?;
let mut wallet = Wallet::from_mnemonic_in_memory(&mnemonic, "", Network::Mainnet)?;

let recv_transparent = wallet.new_transparent_address()?; // a...
let recv_exchange = wallet.new_exchange_address()?;       // EXX...
let recv_spark = wallet.spark_default_address()?;         // sm1...

// After scanning funding blocks via `wallet.scan_block(...)`:
let (mint_tx, _mint_proof) = wallet.create_spark_mint_tx(
    &[SparkRecipient {
        address: recv_spark.clone(),
        amount: Amount::from_sat(100_000_000),
        memo: "deposit".into(),
    }],
    FeeRate::from_sat_per_kb(1_000),
)?;

// After scanning the mint and registering the cover-set snapshot:
let (spend_tx, _spend_proof) = wallet.create_spark_spend_tx(
    &[TransparentRecipient {
        address: recv_transparent,
        amount: Amount::from_sat(25_000_000),
    }],
    &[SparkRecipient {
        address: recv_spark,
        amount: Amount::from_sat(50_000_000),
        memo: "private payment".into(),
    }],
    Amount::from_sat(10_000),
    SpendTransactionVersion::V2,
)?;
```

### 3. FiroPoW header verification

Remember to decode raw headers with `BlockHeader::decode_for_network` because Firo headers change wire layout across `Legacy`, `MTP`, and `ProgPoW` eras:

```rust
use firo::pow::{EpochContext, clamped_epoch_number, verify_header};
use firo::{BlockHeader, HeaderPow, Network};

fn check_progpow_header(header: &BlockHeader, network: Network) -> Result<(), &'static str> {
    let HeaderPow::ProgPow { height, .. } = header.pow else {
        return Err("not a ProgPoW header");
    };
    let epoch = clamped_epoch_number(height, network);
    let ctx = EpochContext::new(epoch);
    let _pow_hash = verify_header(header, network, &ctx)?;
    Ok(())
}
```

### 4. ChainLock BLS12-381 verification

Firo's Evolution quorums use Dash's **Legacy** BLS12-381 scheme (`x.c0 || x.c1` G2 order, `0x80` compression bit, Relic `ep2_map_legacy`):

```rust
use firo::crypto::bls::{BlsPublicKey, BlsScheme};
use firo::evo::{ChainLockSig, LlmqType};
use firo::BlockHash;

fn verify_clsig(
    clsig: &ChainLockSig,
    quorum_hash: &BlockHash,
    quorum_pubkey: &BlsPublicKey,
) -> Result<bool, firo::evo::EvoError> {
    clsig.verify(
        LlmqType::Llmq400_60,
        quorum_hash,
        quorum_pubkey,
        BlsScheme::Legacy,
    )
}
```

### 5. Async P2P and `firod` JSON-RPC client

```rust
use firo::p2p::{PeerConfig, PeerConnection};
use firo::rpc::{FiroRpcClient, RpcAuth};
use firo::Network;

async fn query_node() -> Result<(), Box<dyn std::error::Error>> {
    // Async P2P handshake + ping (PROTOCOL_VERSION = 90031)
    let cfg = PeerConfig::new(Network::Mainnet);
    let mut peer = PeerConnection::connect("127.0.0.1:8168".parse()?, &cfg).await?;
    peer.ping(42).await?;

    // Async JSON-RPC with Basic auth (or RpcAuth::from_cookie_file(...))
    let rpc = FiroRpcClient::for_local_network(
        Network::Mainnet,
        RpcAuth::user_pass("firouser", "firopass"),
    )?;
    let info = rpc.get_blockchain_info().await?;
    let spark_bal = rpc.get_spark_balance().await?;
    println!("height={} spark_avail={}", info.blocks, spark_bal.available_balance);
    Ok(())
}
```

---

## Building and running workspace checks

```bash
# Run full unit, vector, mainnet-fixture, and proptest suite in release mode
cargo test --workspace --release --all-features

# Verify no_std + alloc compilation across all 6 core crates + umbrella
cargo check -p firo-hashes -p firo-primitives -p firo-crypto \
  -p firo-pow -p firo-spark -p firo-evo -p firo --no-default-features

# Run bundled end-to-end transparent + Spark V2 wallet demo
cargo run -p firo --features wallet --example wallet_spark_flow --release

# Optional: two-way live interoperability against firod v0.14.18.2 in regtest
FIROD_BIN=/path/to/firod cargo test -p firo --features full \
  --test regtest_interop --release -- --ignored --nocapture
```

## Next steps

- Compare with the official C++17 Spark engine in [`libsparkmobile`](libsparkmobile.md).
- Inspect Firo's RPC methods in the [`firod` JSON-RPC reference](../api/firod-json-rpc.md).
- Review Firo's consensus rules in [Blocks and FiroPoW](../protocol/blocks-and-pow.md), [Spark protocol](../protocol/spark.md), and [Evolution and LLMQs](../protocol/evo-and-llmq.md).
- Set up a local regtest node for `regtest_interop` in the [Regtest guide](../environment/regtest.md).

*[MSRV]: minimum supported Rust version
*[WIF]: Wallet Import Format
*[BLS]: Boneh-Lynn-Shacham
*[LLMQ]: long-living masternode quorum
*[AEAD]: authenticated encryption with associated data
*[MSM]: multi-scalar multiplication
*[MTP]: Merkle Tree Proof
*[RPC]: remote procedure call
