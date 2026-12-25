---
description: "Firo key derivation and address encodings: Base58Check P2PKH/P2SH/Exchange, WIF, BIP32/39/44, Spark s2_generation quirk, AES diversifiers, F4Grumble Bech32m, and message signing."
---

# Keys and addresses

Firo supports three transparent Base58Check address types (P2PKH, P2SH, and 3-byte Exchange addresses) alongside **Spark** Bech32m shielded addresses derived from the same BIP39/BIP32 seed. Wallet authors must implement exact version bytes, the Spark `s2_generation` derivation quirk, AES-256-CBC diversifier encryption, and 4-round `F4Grumble` address scrambling to remain interoperable with Firo Core and Campfire.

!!! info "Applies to"
    Firo Core `v0.14.18.2` (`src/chainparams.cpp`, `src/libspark/keys.cpp`, `src/libspark/util.cpp`, `src/libspark/f4grumble.cpp`, `src/spark/sparkwallet.cpp`). Checked December 2026.

## Base58Check prefixes and BIP32 versions

All four networks use double-SHA-256 Base58Check checksums (`4`-byte trailing checksum) for transparent addresses, WIF private keys, and BIP32 extended keys:

| Encoding | Mainnet | Testnet (`-testnet`) | Devnet (`-devnet`) | Regtest (`-regtest`) |
|---|---|---|---|---|
| **P2PKH prefix** | `0x52` (`82`, `a`/`Z`) | `0x41` (`65`, `T`) | `0x42` (`66`, `T`) | `0x41` (`65`, `T`) |
| **P2SH prefix** | `0x07` (`7`, `3`/`4`) | `0xb2` (`178`, `2`) | `0xb3` (`179`, `2`) | `0xb2` (`178`, `2`) |
| **Exchange address (3-byte)** | `0x01 0xb9 0xbb` (`EXX...`) | `0x01 0xb9 0xb1` (`EXT...`) | `0x01 0xb9 0x8e` (`EXD...`) | `0x01 0xb9 0xac` (`EXR...`) |
| **WIF private key** | `0xd2` (`210`, `Y`/`8`) | `0xb9` (`185`, `U`/`7`) | `0xba` (`186`, `U`/`7`) | `0xef` (`239`, `c`/`9`) |
| **BIP32 `xpub`** | `0x0488B21E` | `0x043587CF` | `0x043587D0` | `0x043587CF` |
| **BIP32 `xprv`** | `0x0488ADE4` | `0x04358394` | `0x04358395` | `0x04358394` |
| **Spark Bech32m HRP** | `sm` (`sm1...`, 144 chars) | `st` (`st1...`, 144 chars) | `sd` (`sd1...`, 144 chars) | `sr` (`sr1...`, 144 chars) |
| **BIP44 coin type** | `136'` (`0x88`) | `1'` | `1'` | `1'` |

### Exchange address payload (`EXX...`)

An Exchange address encodes the exact same 20-byte `HASH160(pubkey)` as a P2PKH address, prefixed with the 3-byte network version (`0x01 0xb9 0xbb` on mainnet -> `Base58Check(3-byte prefix || 20-byte pubKeyHash)`). Decoding produces the 26-byte script `OP_EXCHANGEADDR (0xe0) || P2PKH` described in [Transactions and scripts](transactions-and-scripts.md).

## BIP39 and BIP44 derivation paths

Firo uses standard BIP39 mnemonics and BIP32/BIP44 hierarchical derivation with SLIP-0044 coin type **`136'`** on mainnet (`1'` on testnet/devnet/regtest):

| Key purpose | Mainnet path | Notes |
|---|---|---|
| **Transparent external (receive)** | `m/44'/136'/0'/0/i` | Standard P2PKH addresses |
| **Transparent internal (change)** | `m/44'/136'/0'/1/i` | Transparent change outputs |
| **Spark root key** | `m/44'/136'/0'/6/<nCount>` | `DEFAULT_SPARK_NCOUNT = 1` (overrideable via `-sparkncount` in `firod`) |

Within a single Spark key branch (`m/44'/136'/0'/6/1`), multiple diversified Spark addresses are derived by varying the 64-bit integer diversifier index `i`:

- **Default receiving address diversifier:** `i = 0`
- **User receiving addresses:** `i = 1, 2, 3, ...`
- **Change address diversifier:** `SPARK_CHANGE_D = 9999` (`0x270F`)

## Spark key hierarchy and the `"s2_generation"` quirk

```mermaid
flowchart TD
    SEED["BIP39 Seed"] --> HD["BIP32 child key<br/>m/44'/136'/0'/6/1"]
    HD -->|"SHA256d('r_generation' || privkey32)"| R["Spend scalar r"]
    R -->|"SHA256d('s1_generation' || r32)"| S1["Scalar s1"]
    CONST["Literal string 's2_generation'<br/>(NO key material mixed in)"] -->|"SHA256d('s2_generation')"| S2["Scalar s2"]
    R -->|"D = r * G"| D["FullViewKey.D"]
    S2 -->|"P2 = s2 * F + D"| P2["FullViewKey.P2"]
    D --> P2
    S1 --> IVK["IncomingViewKey (s1, P2)"]
    P2 --> IVK
    IVK -->|"AES-256-CBC(key=H(s1), zero IV)"| DIV["Encrypted diversifier d (16 B)"]
    IVK -->|"Q1, Q2 for index i"| ADDR["84-byte d || Q1 || Q2<br/>-> F4Grumble -> Bech32m"]
    DIV --> ADDR
```

From the 32-byte private key at `m/44'/136'/0'/6/1` (`src/spark/sparkwallet.cpp` and `src/libspark/keys.cpp`):

1. **Root spend scalar `r`:** `r = memberFromSeed(SHA256d("r_generation" || hd_privkey_32B))`.
2. **View scalar `s1`:** `s1 = memberFromSeed(SHA256d("s1_generation" || r_32B))`.
3. **Scalar `s2`:** `s2 = memberFromSeed(SHA256d("s2_generation"))`.

!!! danger "Wallet-critical quirk: `s2` hashes ONLY `"s2_generation"`"
    In `SpendKey::SpendKey(const Params*, const Scalar& r_)` (`src/libspark/keys.cpp:34-41`), `s2` is derived strictly from `SHA256d("s2_generation")` with **zero bytes of `r` or `s1` hashed in**. Historical code cleared the buffer before writing, and every deployed wallet (Firo Core, Campfire, Campfire PWA, `libsparkmobile`) relies on this exact derivation. Mixing `r` or `s1` into `s2` produces completely different view keys and addresses that will fail to recover existing funds.

From `(r, s1, s2)` and the Spark generators `(G, F, H, U)`:

- **SpendKey:** `(r, s1, s2)` — required to spend coins and sign Spark address ownership proofs.
- **FullViewKey:** `(s1, s2, D, P2)` where `D = r * G` and `P2 = s2 * F + D` — can detect both incoming and outgoing spends (computes linking tags `T`) without spending capability.
- **IncomingViewKey:** `(s1, P2)` — can scan incoming coins and derive diversified addresses without seeing outgoing spends.

## Diversifier encryption (AES-256-CBC)

Each 64-bit little-endian diversifier index `i` is encrypted into a 16-byte ciphertext `d` (`src/libspark/util.cpp`, `SparkUtils::diversifier_encrypt`):

1. Serialize `i` as an 8-byte little-endian `uint64_t`.
2. Derive the 32-byte AES-256 key from `IncomingViewKey` (`s1`).
3. Encrypt with **AES-256-CBC**, **all-zero 16-byte IV**, and **PKCS#7 padding** (`AES256CBCEncrypt(key, zero_iv, true)`), padding the 8-byte input to a single 16-byte AES block `d`.

Decryption (`diversifier_decrypt`) reverses AES-256-CBC with the zero IV, validates padding, and recovers the 64-bit `i`.

## Spark address encoding: `d || Q1 || Q2`, `F4Grumble`, and Bech32m

A diversified Spark address for index `i` consists of three components concatenated into **84 raw bytes** (`src/libspark/keys.cpp`, `Address::encode`):

| Offset | Size | Component | Encoding |
|---:|---:|---|---|
| `0` | `16` | `d` | AES-256-CBC encrypted diversifier `i` |
| `16` | `34` | `Q1` | 34-byte `SparkPoint` (`Q1 = H_div(d) * G + ...`) |
| `50` | `34` | `Q2` | 34-byte `SparkPoint` |

Encoding pipeline:

1. **4-round Feistel scramble (`F4Grumble`):** Applies a 4-round unbalanced Feistel network (`src/libspark/f4grumble.cpp`) keyed by the 1-byte network identifier (`'m'` mainnet, `'t'` testnet, `'d'` devnet, `'r'` regtest) using BLAKE2b domain labels `SPARK_F4GRUMBLE_G` and `SPARK_F4GRUMBLE_H`. This hides structure and ensures single-bit edits diffuse across the entire payload.
2. **8-to-5-bit conversion:** Converts the 84 scrambled bytes (`672` bits) into `135` 5-bit groups (padded with zeros).
3. **Bech32m encoding (BIP-350):** Encodes with 2-character HRP `'s' || network` (`sm`, `st`, `sd`, `sr`) and a 6-character Bech32m checksum:
   - Total length: `2 (HRP) + 1 ('1') + 135 (data) + 6 (checksum) = 144` characters.

## Signed message format (`"Zcoin Signed Message:\n"`)

Firo retains its historical Zcoin signed-message prefix for **both** transparent ECDSA messages and Spark address ownership proofs:

```text
prefix = 0x16 || "Zcoin Signed Message:\n"   (23 bytes total)
digest = SHA256d(prefix || CompactSize(len(msg)) || msg)
```

- **Transparent ECDSA (`signmessage` / `verifymessage`):** Signs `digest` with compact recoverable secp256k1 ECDSA (`65` bytes, Base64-encoded), recovering the compressed/uncompressed public key and matching its P2PKH hash.
- **Spark ownership proofs (`signmessagewithsparkaddress` / `verifymessagewithsparkaddress`, and Spark Names `addressOwnershipProof`):** Uses a Chaum-style / Schnorr ownership transcript (`OWNERSHIP_V1`) binding the same `"Zcoin Signed Message:\n"` message domain to prove knowledge of the spend secret corresponding to a diversified Spark address `(d, Q1, Q2)` without revealing the spend key.

## Next steps

- [Read the full Spark V1 and V2 cryptographic specification](spark.md).
- [Review `OP_EXCHANGEADDR` and `OP_SPARK*` script rules](transactions-and-scripts.md).
- [Build wallet support using `libsparkmobile`](../libraries/libsparkmobile.md) or [`firo-rs`](../libraries/firo-rs.md).
- [Follow the multi-asset wallet integration guide](../integrate/wallet-support.md).

*[AES]: Advanced Encryption Standard
*[BIP]: Bitcoin Improvement Proposal
*[CBC]: Cipher Block Chaining
*[ECDSA]: Elliptic Curve Digital Signature Algorithm
*[HD]: hierarchical deterministic
*[HRP]: human-readable part
*[IV]: initialization vector
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[PKCS]: Public-Key Cryptography Standards
*[SLIP]: SatoshiLabs Improvement Proposal
*[WIF]: Wallet Import Format
