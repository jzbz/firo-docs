---
description: Guide for adding FIRO support to multi-coin and Firo-native wallets, covering BIP44 derivation, Exchange-address guardrails, Spark V1/V2, Spark Names, and transparent-only sync.
---

# Wallet support

!!! info "Applies to"
    Firo Core `v0.14.18.2`, `libsparkmobile` (`firoorg/sparkmobile`), `electrumx-firo` `v1.19.0`, `electrum-firo` `4.1.5.8`, and `firo-rs` `v0.1.0` (Checked December 2026).

!!! abstract "In short"
    Derive transparent keys on `m/44'/136'/0'/0|1/i` (mainnet), enforce the Exchange-address guardrail whenever building Spark spends, add Spark V1/V2 via `libsparkmobile` or `firo-rs` on `m/44'/136'/0'/6/1`, and ensure even transparent-only wallets parse `nVersion = 3` special transactions (`TxType` `9` and `11`) cleanly.

## Transparent BIP39/BIP44 parameters

Firo transparent accounts follow BIP39 (12- or 24-word mnemonic) and BIP44 with SLIP-0044 coin type `136'` (`0x88`) on mainnet and `1'` on test networks:

| Parameter | Mainnet | Testnet / Devnet / Regtest |
| --- | --- | --- |
| Receive path | `m/44'/136'/0'/0/i` | `m/44'/1'/0'/0/i` |
| Change path | `m/44'/136'/0'/1/i` | `m/44'/1'/0'/1/i` |
| P2PKH prefix | `0x52` (`82`, `a` / `Z`) | `0x41` (`65`, `T`; devnet `0x42`) |
| P2SH prefix | `0x07` (`7`, `3` / `4`) | `0xb2` (`178`, `2`; devnet `0xb3`) |
| Exchange prefix | `0x01 0xb9 0xbb` (`EXX...`) | `EXT...` / `EXD...` / `EXR...` |
| WIF prefix | `0xd2` (`210`, `Y` / `8`) | `0xb9` testnet, `0xba` devnet, `0xef` regtest |
| BIP32 `xpub` / `xprv` | `0x0488B21E` / `0x0488ADE4` | `0x043587CF` / `0x04358394` (devnet `0x043587D0` / `0x04358395`) |
| Signed message magic | `"Zcoin Signed Message:\n"` | `"Zcoin Signed Message:\n"` |

!!! warning "Message signing retains the legacy prefix"
    Firo retains `"Zcoin Signed Message:\n"` for both transparent ECDSA message signing (`signmessage` / `verifymessage`) and Spark ownership proofs (`signmessagewithsparkaddress`). Do not substitute `"Firo Signed Message:\n"`.

### Exchange address decoding and sending

Any wallet sending from transparent UTXOs should accept `EXX...` (and network-appropriate `EXT...` / `EXD...` / `EXR...`) addresses as valid transparent recipients. Strip the 3-byte prefix and 4-byte checksum to obtain the 20-byte public key hash, then build the 26-byte output script:

```text
0xe0 0x76 0xa9 0x14 <20-byte-hash160> 0x88 0xac
```

## Mandatory Exchange address guardrail

Every wallet that supports Spark **must** enforce a pre-flight guardrail before constructing a Spark mint or Spark spend transaction:

- Inspect every transparent destination in the spend request.
- If any destination decodes to `OP_EXCHANGEADDR` (`EXX...`, `EXT...`, `EXD...`, `EXR...`), **refuse to construct the Spark transaction**.
- Present an actionable message explaining that Firo consensus forbids direct Spark transfers to Exchange addresses, and offer a two-step workflow (unshield to the wallet's own transparent address first, then send transparently to the `EXX...` address—as Campfire does).

Omitting this check causes users to waste CPU time generating zero-knowledge proofs for transactions that every node and ElectrumX server will immediately reject.

## Adding Spark V1/V2 support

Wallets can integrate Spark using either the official C++17 static library **[`libsparkmobile`](../libraries/libsparkmobile.md)** (`firoorg/sparkmobile`, used by Campfire via FFI and Campfire PWA via WebAssembly) or the pure-Rust crate suite **[`firo-rs`](../libraries/firo-rs.md)** (`jzbz/firo-rs`, note: not independently audited).

### Key derivation and critical quirks

Spark derives a single root key from the same BIP39 seed:

- **Derivation path**: `m/44'/136'/0'/6/1` on mainnet (`m/44'/1'/0'/6/1` on testnet/devnet/regtest), where `6` is the Spark chain index and `1` is `DEFAULT_SPARK_NCOUNT`.
- **`"s2_generation"` quirk**: When deriving the spending scalar `s2` from the root key, Firo Core and `libsparkmobile` hash the literal domain tag `"s2_generation"` (not `"s2"` or another label). Any custom implementation must match this exact string or it will derive incompatible addresses and fail to recover funds from existing seeds.
- **Diversifiers**:
  - Default receiving address: diversifier `0` (index `0`).
  - Internal change address: diversifier `9999` (`0x270F`). Always scan diversifier `9999` during wallet recovery and coin discovery alongside external diversifiers `0, 1, 2, ...`.
- **Address encoding**: 84-byte F4Grumble-encoded payload (`34`-byte `SparkPoint` components) serialized as 144-character Bech32m with HRP `sm` (mainnet), `st` (testnet), `sd` (devnet), or `sr` (regtest).

### Transaction types and Spark V2 rules

Since mainnet block `1,371,000` (September 2026), Spark V2 (`TRANSACTION_SPARK_V2 = 11`) is active:

- **Build new spends as type `11`**: Multi-input spends (`1`–`100` inputs) require `TRANSACTION_SPARK_V2 = 11` with per-input Chaum V2 proofs, bound cover-set hashes, canonical input ordering, and `extension_commitment`. Legacy `TRANSACTION_SPARK = 9` spends were restricted to single-input only at block `1,355,970` and are superseded by V2.
- **No coin migration**: Coins minted under Spark V1 remain spendable directly inside Spark V2 transactions.
- **Output and memo constraints**:
  - Up to `16` shielded outputs per transaction (`15` user recipients + `1` change output).
  - Fixed `31`-byte padded memo per shielded output.
  - Spendable after `1` confirmation once the anonymity set contains at least `2` coins.
  - Transparent unshielding outputs are capped at `50,000 FIRO` per transaction (`100,000 FIRO` per block).

### Light-wallet sync over ElectrumX

Light wallets do not download full blocks; instead they synchronize Spark state against `electrumx-firo` (`v1.19.0`) using the `spark.*` JSON-RPC extensions documented in [ElectrumX protocol](../api/electrumx-protocol.md):

```mermaid
sequenceDiagram
    participant W as "Light wallet"
    participant E as "ElectrumX-Firo"
    W->>E: "spark.getsparklatestcoinid()"
    E-->>W: "latest groupId"
    W->>E: "spark.getsparkanonymitysetmeta(groupId)"
    E-->>W: "coin count, set hash, sector bounds"
    W->>E: "spark.getsparkanonymitysetsector(groupId, latestBlock, start, end)"
    E-->>W: "serialized Spark coins + block heights"
    W->>W: "Trial-decrypt coins with incoming view key (incl. diversifier 9999)"
    W->>E: "spark.getusedcoinstags(startHeight)"
    E-->>W: "spent linking tags (lTags)"
    W->>E: "spark.getmempoolsparktxs()"
    E-->>W: "pending mempool Spark spends and mints"
```

Key sync details:

1. **Sectorized cover-set sync**: Cover sets hold up to `32,000` coins with an `8,000`-coin overlap between consecutive groups. Fetch coins incrementally with `spark.getsparkanonymitysetsector` and verify the set hash via `spark.getsparkanonymitysetmeta`—Spark V2 binds the cover-set hash directly into the proof.
2. **Spend detection**: Compare each owned coin's deterministic linking tag (`lTag`) against `spark.getusedcoinstags` (or `spark.getusedcoinstagstxhashes` to map spent tags back to spending txids).
3. **Unconfirmed awareness**: Poll or subscribe to mempool updates via `spark.getmempoolsparktxids` and `spark.getmempoolsparktxs`.

## Spark Names support

Wallets can resolve, register, renew, and transfer human-readable [Spark Names](../../user/privacy/spark-names.md):

- **Resolution**: Query `spark.getsparknamedata(name)` or `spark.getsparknames()` on ElectrumX (or `getsparknamedata` / `getsparknames` on `firod`). Matching is case-insensitive (`1`–`20` characters from `0-9`, `A-Z`, `a-z`, `-`, `.`). Always display the resolved `sm1...` address and expiration height before confirming a payment.
- **Registration & transfer**: Spark Name operations are carried inside `TRANSACTION_SPARK` / `TRANSACTION_SPARK_V2` extra payloads—**never** `TRANSACTION_ALIAS = 10`, which consensus rejects. Since V2.1 (block `1,329,000`), registrations allow up to 15 years (`210,240` blocks/year) with renewal carryover, and the fee output to the Community Fund (`aFA2TbqG9cnhhzX5Yny2pBJRK5EaEqLCH7`) must carry the `OP_SPARKNAMEID` (`0xe1`) tag:
  - `1` char: `1,000 FIRO/year`
  - `2` chars: `100 FIRO/year`
  - `3`–`5` chars: `10 FIRO/year`
  - `6`–`20` chars: `1 FIRO/year`

## Supporting transparent-only wallets safely

Wallets that intentionally ship without Spark (for example hardware-wallet companions like `electrum-firo` `4.1.5.8` or atomic-swap wallets like `firodex` `v0.9.7+0`) still encounter Spark transactions on-chain whenever a user receives unshielded funds from a Spark spend or sends transparent funds to a Spark mint.

To keep transparent-only sync reliable:

1. **Parse `nVersion = 3` special transactions**: Read the 32-bit version as `nVersion = version & 0xffff` and `nType = version >> 16`. When `nVersion == 3` and `nType != 0` (including `9 = TRANSACTION_SPARK` and `11 = TRANSACTION_SPARK_V2`), read the trailing varint-length `vExtraPayload` bytes after `nLockTime` so transaction hashing (`txid = doubleSHA256(serialized_tx)`) matches consensus.
2. **Handle Spark spend inputs**: A Spark spend transaction contains a single dummy transparent input referencing a null outpoint (`0000...0000:0xffffffff`) whose `scriptSig` begins with `OP_SPARKSPEND`. Transparent UTXO indexers must recognize this as a shielded spend input rather than failing on a missing parent UTXO.
3. **Preserve `OP_EXCHANGEADDR` (`0xe0`) parsing**: Recognize 26-byte `OP_EXCHANGEADDR + P2PKH` scripts so users can send to exchanges and, if supported, receive on `EXX...` addresses.
4. **Ignore unknown `OP_SPARKMINT` outputs safely**: When scanning a block or transaction that contains both a transparent change output and a Spark mint output, extract the transparent outputs normally without aborting on Spark script opcodes.

## Next steps

- [`libsparkmobile` library guide](../libraries/libsparkmobile.md)
- [`firo-rs` Rust crate suite](../libraries/firo-rs.md)
- [Spark protocol specification](../protocol/spark.md)
- [ElectrumX protocol and `spark.*` methods](../api/electrumx-protocol.md)
- [Keys and addresses](../protocol/keys-and-addresses.md)

*[BIP]: Bitcoin Improvement Proposal
*[ECDSA]: Elliptic Curve Digital Signature Algorithm
*[FFI]: Foreign Function Interface
*[HRP]: human-readable part
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[PWA]: Progressive Web App
*[RPC]: remote procedure call
*[SLIP]: SatoshiLabs Improvement Proposal
*[UTXO]: unspent transaction output
*[WIF]: Wallet Import Format
