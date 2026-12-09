---
description: Developer guide to firoorg/sparkmobile (libsparkmobile) — C++17 architecture, building and running all 16 Boost.Test suites, the include/spark.h API, Spark V2 and Spark Names, light-wallet sync, and FFI/WASM integration.
---

# `libsparkmobile` (C++17)

**`libsparkmobile`** (`firoorg/sparkmobile`) is Firo's official C++17 cryptographic library for light wallets. It implements the full **Spark V1 and V2** privacy protocol — key derivation, F4Grumble/Bech32m address encoding, coin identification, mint construction, cover-set spend proving/verification, and Spark Name proofs — without requiring a full `firod` node.

!!! info "Applies to"
    Verified against **`firoorg/sparkmobile`** (`include/spark.h`, `src/spark.cpp`, `src/aead.cpp`, `build`, `run_all_tests`, `doc/H2_INTEGRATION.md`, `doc/SPARK_WALLET_INTEGRATION.md`). Checked December 2026.

## Architecture and cryptographic primitives

`libsparkmobile` compiles into a single static archive (`libsparkmobile.a`) paired with its vendored `libsecp256k1.a`. All Spark types live in the `spark::` namespace, while adapted Bitcoin Core serialization, script, and memory-cleansing utilities (`CScript`, `CAmount`, `uint256`, `memory_cleanse`) live in the global namespace.

| Component | Source files | Implementation details |
| --- | --- | --- |
| **Elliptic curve** | `secp256k1/` (vendored) | Configured with `--enable-experimental --enable-module-ecdh --with-bignum=no --enable-endomorphism`. No git submodule init required. |
| **AEAD encryption** | `src/aead.cpp`, `src/aead.h` | OpenSSL **`EVP_chacha20_poly1305()`** with a 32-byte key commitment (`SparkUtils::commit_aead`) and a fixed zero nonce (safe in Spark because each coin derives a fresh one-time prekey; never reuse externally). |
| **Range proofs** | `src/bpplus.cpp` | **Bulletproofs+** 64-bit value range proofs. |
| **Membership proofs** | `src/grootle.cpp` | **Grootle** one-of-many anonymity-set proofs (`n = 8, m = 5`, up to `32,768` coins per cover set). |
| **Ownership & unlinkability** | `src/chaum.cpp` | **Chaum V1** (single-input) and **Chaum V2** (multi-input, activated at mainnet height `1,371,000`). |
| **Authorization & balance** | `src/schnorr.cpp`, `src/transcript.cpp` | Schnorr proofs and domain-separated Fiat-Shamir transcripts. |
| **Addresses** | `src/f4grumble.cpp`, `src/bech32.cpp` | 84-byte **F4Grumble** Feistel obfuscation encoded as 144-character **Bech32m** (`sm1...` mainnet, `st1...` testnet, `sd1...` devnet, `sr1...` regtest). |
| **Spark Names** | `src/sparkname.cpp` | Extension commitment (`getSparkNameCommitment`) and ownership-proof script generation (`GetSparkNameScript`). |

---

## Building and running the test suite

### Prerequisites

- `g++` with C++17 support
- OpenSSL development libraries (`libssl`, `libcrypto`)
- Boost Unit Test Framework (`libboost_unit_test_framework`)
- Autotools for the vendored `libsecp256k1` (`autoconf`, `automake`, `libtool`, `make`)
- `pthreads`

### Build and run all 16 test suites

The `build` script requires an explicit output directory argument. It configures and builds `secp256k1/` if needed, compiles all `src/*.cpp` and `bitcoin/**/*.cpp` units into `<output_dir>/libsparkmobile.a`, and links all 16 Boost.Test executables:

```bash
git clone https://github.com/firoorg/sparkmobile.git
cd sparkmobile

# Build libsparkmobile.a and all 16 Boost.Test suites into ./bin
JOBS=4 ./build bin

# Run all 16 suites sequentially
./run_all_tests bin
```

On platforms where Boost ships a suffixed library name (for example MSYS2), pass `BOOST_TEST_LIB`:

```bash
BOOST_TEST_LIB=boost_unit_test_framework-mt ./build bin
```

To link an external C++17 binary against the built static libraries:

```bash
g++ my_wallet.cpp bin/libsparkmobile.a \
  -Iinclude -Isecp256k1/include secp256k1/.libs/libsecp256k1.a \
  -lssl -lcrypto -lpthread -std=c++17 -o my_wallet
```

The 16 test binaries executed by `./run_all_tests` are: `spark_tests`, `spark_name_tests`, `address_tests`, `ownership_tests`, `spark_aead_tests`, `spark_bpplus_tests`, `spark_coin_tests`, `spark_chaum_tests`, `spark_encrypt_tests`, `spark_f4grumble_tests`, `spark_schnorr_tests`, `spark_grootle_tests`, `spark_mint_transaction_tests`, `spark_spend_transaction_tests`, `spark_transcript_tests`, and `full_test`.

---

## Public API reference (`include/spark.h`)

### Protocol constants

```cpp
const uint32_t DEFAULT_SPARK_NCOUNT = 1;
#define BIP44_SPARK_INDEX  0x6
#define SPARK_OUT_LIMIT_PER_TX         16      // 15 user outputs + 1 change
#define SPARK_VALUE_SPEND_LIMIT_PER_TRANSACTION (10000 * COIN) // base constant; mainnet raised 5x to 50,000 FIRO at block 1,205,100
#define OP_SPARKSPEND 0xd3
#define TRANSACTION_SPARK 9                    // Spark V1 (single-input)
#define TRANSACTION_SPARK_V2 11                // Spark V2 / Chaum V2 (multi-input, mainnet >= 1,371,000)
#define SPARK_TX_VERSION 3
const uint32_t SPARK_CHANGE_D = 0x270F;        // Diversifier 9999 reserved for change
```

### 1. Key hierarchy and addresses

Spark keys follow a one-way derivation chain. Derive the 32-byte input key at BIP44 path `m/44'/136'/0'/6/1` (`coin_type = 1'` on testnet/devnet/regtest; `BIP44_SPARK_INDEX = 0x6`, `DEFAULT_SPARK_NCOUNT = 1`).

```cpp
class SpendKeyData {
public:
    SpendKeyData(const unsigned char* keydata, int32_t index = DEFAULT_SPARK_NCOUNT);
    ~SpendKeyData(); // calls memory_cleanse(keydata, 32)
};

spark::SpendKey        createSpendKey(const SpendKeyData& data);
spark::FullViewKey     createFullViewKey(const spark::SpendKey& spendKey);
spark::IncomingViewKey createIncomingViewKey(const spark::FullViewKey& fullViewKey);
spark::Address         getAddress(const spark::IncomingViewKey& incomingViewKey, uint64_t diversifier);
```

- **Persist** `FullViewKey` and `IncomingViewKey` so the wallet can scan incoming coins and spent linking tags while locked.
- **Never persist** `SpendKey` in plaintext; reconstruct `SpendKeyData` on demand when signing a spend or Spark Name proof (its destructor automatically zeroes the 32-byte buffer via `memory_cleanse`).
- `createSpendKey` hashes `SHA256d("r_generation" || keydata[32] || ascii(index))` into a scalar `r` via `memberFromSeed`, matching Firo Core's `CSparkWallet::generateSpendKey`.

### 2. Coin identification and recovery

```cpp
spark::IdentifiedCoinData identifyCoin(spark::Coin coin, const spark::IncomingViewKey& incoming_view_key);
CSparkMintMeta            getMetadata(const spark::Coin& coin, const spark::IncomingViewKey& incoming_view_key);
spark::Coin               getCoinFromMeta(const CSparkMintMeta& meta, const spark::IncomingViewKey& incomingViewKey);
spark::InputCoinData      getInputData(spark::Coin coin, const spark::FullViewKey& full_view_key, const spark::IncomingViewKey& incoming_view_key);
spark::InputCoinData      getInputData(std::pair<spark::Coin, CSparkMintMeta> coin, const spark::FullViewKey& full_view_key);
```

- `identifyCoin` attempts to decrypt a candidate `spark::Coin` with the wallet's `IncomingViewKey` and throws an exception if the coin does not belong to the wallet.
- `getMetadata` wraps `identifyCoin` and populates a `CSparkMintMeta` struct (`v`, `memo`, `d`, `i`, `k`, `serial_context`, `type`, `coin`). The host wallet fills in `nHeight`, `nId` (anonymity-set group ID), `txid`, and `isUsed`.
- To detect when an owned coin is spent on-chain, recover its linking tag `T` using `FullViewKey` and hash it with `primitives::GetLTagHash`:

```cpp
spark::IdentifiedCoinData id = identifyCoin(coin, incomingViewKey);
spark::RecoveredCoinData recovered = coin.recover(fullViewKey, id);
uint256 lTagHash = primitives::GetLTagHash(recovered.T);
```

### 3. Minting (`transparent → Spark`)

```cpp
std::vector<CRecipient> createSparkMintRecipients(
    const std::vector<spark::MintedCoinData>& outputs,
    const std::vector<unsigned char>& serial_context,
    bool generate);
```

- Each `spark::MintedCoinData` holds `{address, v, memo}` (`memo` max `31` bytes).
- `serial_context` must be the concatenation of the serialized unsigned transparent inputs (`CTxIn` with empty `scriptSig` and no leading `CompactSize` count).
- Pass `generate = true` to produce and self-verify the mint Schnorr proof. The returned `CRecipient` entries contain `OP_SPARKMINT || serialized_coin` scripts ready to attach as outputs of a standard transparent transaction.

### 4. Coin selection and spending (`Spark → transparent / Spark`)

#### `SelectSparkCoins`

```cpp
std::pair<CAmount, std::vector<CSparkMintMeta>> SelectSparkCoins(
    CAmount required,
    bool subtractFeeFromAmount,
    std::list<CSparkMintMeta> coins,
    std::size_t mintNum,
    std::size_t utxoNum,
    std::size_t additionalTxSize,
    spark::SpendTransactionVersion version);
```

Returns `{estimatedFee, selectedCoins}` sorted by ascending cover-set group ID `nId`. For `SpendTransactionVersion::V2`, it enforces `1..MAX_CHAUM_V2_INPUTS` and automatically accounts for the V2 proof overhead (`+32` bytes plus `+98` bytes for each additional input beyond the first). FFI wrappers should call `SelectSparkCoins` rather than duplicating fee math.

#### `createSparkSpendTransaction`

```cpp
void createSparkSpendTransaction(
    const spark::SpendKey& spendKey,
    const spark::FullViewKey& fullViewKey,
    const spark::IncomingViewKey& incomingViewKey,
    const std::vector<std::pair<CAmount, bool>>& recipients,
    const std::vector<std::pair<spark::OutputCoinData, bool>>& privateRecipients,
    std::list<CSparkMintMeta> coins,
    const std::unordered_map<uint64_t, spark::CoverSetData>& cover_set_data_all,
    const std::map<uint64_t, uint256>& idAndBlockHashes_all,
    const uint256& txHashSig,
    std::size_t additionalTxSize,
    spark::SpendTransactionVersion version,
    const uint256& extensionCommitment,
    CAmount& fee,
    std::vector<uint8_t>& serializedSpend,
    std::vector<std::vector<unsigned char>>& outputScripts,
    std::vector<CSparkMintMeta>& spentCoinsOut);
```

Key requirements for callers:

- **Transaction header**: Set `n32bitVersion = SPARK_TX_VERSION | (nType << 16)` where `nType = TRANSACTION_SPARK_V2 (11)` for `SpendTransactionVersion::V2` (required at mainnet height `>= 1,371,000`; use `chainTipHeight + 1` when building spends) and `TRANSACTION_SPARK (9)` for `V1`.
- **`txHashSig`**: Hash of the incomplete transaction **before** populating `vExtraPayload` and Spark output scripts (with `nVersion`, `nType`, dummy `OP_SPARKSPEND` input, and transparent outputs already in place). `createSparkSpendTransaction` appends `txHashSig` to each group's 32-byte `cover_set_representation` (`setHash` from ElectrumX/`firod`).
- **`extensionCommitment`**: Pass 32 zero bytes (`uint256()`) for ordinary spends. For Spark Name registrations/renewals/transfers on `V2`, pass `getSparkNameCommitment(sparkNameData)`. Passing a non-zero `extensionCommitment` with `V1` throws `std::invalid_argument`.
- **Single-input rule on `V1`**: Passing `SpendTransactionVersion::V1` throws if coin selection chooses more than one input.
- **Outputs**: Place `serializedSpend` into the transaction's `vExtraPayload` and append one zero-value `CTxOut` per entry in `outputScripts` (each already prefixed with `OP_SPARKSMINT`), preserving order. Change is minted automatically to `SPARK_CHANGE_D` (`9999`).

### 5. Spark Name helpers

```cpp
uint256 getSparkNameCommitment(const spark::CSparkNameTxData& sparkNameData);
Scalar  getSparkNameOwnershipMessage(const uint256& digest, spark::SpendTransactionVersion version);
size_t  getSparkNameTxDataSize(const spark::CSparkNameTxData& sparkNameData);

void GetSparkNameScript(
    spark::CSparkNameTxData& sparkNameData,
    const uint256& ownershipDigest,
    spark::SpendTransactionVersion version,
    const spark::SpendKey& spendKey,
    const spark::IncomingViewKey& incomingViewKey,
    std::vector<unsigned char>& outputScript);
```

On Spark V2, a Spark Name transaction is a normal `TRANSACTION_SPARK_V2` spend whose `extensionCommitment` equals `getSparkNameCommitment(nameData)` and includes the required `OP_SPARKNAMEID` (`0xe1`) Community Fund fee output. After `createSparkSpendTransaction` fills `serializedSpend`, compute `ownershipDigest`, call `GetSparkNameScript`, and append `outputScript` to the transaction's extra payload.

---

## End-to-end light-wallet sync and spend flow

```mermaid
flowchart TD
    A["Derive BIP44 seed (m/44'/136'/0'/6/1)"] --> B["createSpendKey -> FullViewKey -> IncomingViewKey"]
    B --> C["Persist FullViewKey & IncomingViewKey; discard SpendKey"]
    C --> D["Sync cover sets via ElectrumX spark.getsparkanonymitysetmeta + sector"]
    D --> E["For each coin: identifyCoin(coin, IncomingViewKey)"]
    E --> F["Store CSparkMintMeta + primitives::GetLTagHash(recovered.T)"]
    F --> G["Poll spark.getusedcoinstagstxhashes(lastIdx) & mark spent coins"]
    G --> H["Build spend: SelectSparkCoins + createSparkSpendTransaction (V2)"]
    H --> I["Assemble nVersion=3, nType=11 tx + broadcast via ElectrumX"]
```

## Downstream FFI and WebAssembly integration

`libsparkmobile` is designed to sit beneath thin language bindings:

- **`flutter_libsparkmobile`** (`firoorg/flutter_libsparkmobile`, used by **Campfire** and Stack Wallet): Wraps `include/spark.h` in a C ABI (`cCreateSparkSpendTransaction` taking `spendVersion` and 32-byte `extensionCommitment`, `estimateSparkFee` delegating to `SelectSparkCoins`, `createSparkNameScript` taking `ownershipDigest[32]` and `spendVersion`, plus `getSparkNameCommitment`), then generates Dart bindings via `ffigen`.
- **Campfire PWA** (`firoorg/campfire-firo-pwa`): Compiles `libsparkmobile` to WebAssembly via Emscripten and talks to ElectrumX-Firo over Secure WebSockets (`wss://:50004`), running all Spark coin identification and V2 proving entirely in the browser.

## Next steps

- Review the ElectrumX methods that feed `libsparkmobile` in the [ElectrumX-Firo protocol reference](../api/electrumx-protocol.md).
- Compare with the pure-Rust implementation in [`firo-rs`](firo-rs.md).
- Dive into the underlying cryptography in [Spark protocol](../protocol/spark.md).
- Follow the full wallet checklist in [Wallet integration guide](../integrate/wallet-support.md).

*[AEAD]: authenticated encryption with associated data
*[FFI]: foreign function interface
*[WASM]: WebAssembly
*[PWA]: progressive web app
*[ABI]: application binary interface
*[WSS]: WebSocket Secure
*[UTXO]: unspent transaction output
