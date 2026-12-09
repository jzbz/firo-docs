---
description: Integration guides and universal protocol rules for exchanges, wallets, and merchants building on Firo.
---

# Integration guides

Integrating Firo into an exchange, wallet, or merchant checkout follows Bitcoin-style workflows on the surface, but several Firo consensus rules and RPC behaviors differ materially from Bitcoin Core. Review the universal rules below before implementing any specific guide.

<div class="grid cards" markdown>

-   **[Exchange and custodial integration](exchange.md)**

    ---

    Exchange deposit addresses (`EXX...`), ChainLocks and InstantSend confirmation logic, transparent and Spark withdrawals, UTXO consolidation, and upgrade readiness.

-   **[Wallet support](wallet-support.md)**

    ---

    BIP39/BIP44 derivation, Exchange-address spend guardrails, Spark V1/V2 via `libsparkmobile` or `firo-rs`, Spark Names, and transparent-only wallet compatibility.

-   **[Merchants and BTCPay Server](merchants-btcpay.md)**

    ---

    Accepting FIRO over Spark with `btcpayserver-firo-plugin` v1.0.0, direct `firod` JSON-RPC integration without NBXplorer, settlement rules, and daemon callbacks.

</div>

## Universal Firo integration rules

Every service interacting with Firo mainnet should account for six behaviors that diverge from upstream Bitcoin Core:

### 1. Confirmations: use `chainlock` and `instantlock`, not depth alone

Firo combines Proof-of-Work mining with deterministic masternode quorums ([LLMQs](../protocol/evo-and-llmq.md)):

- **ChainLocks (`chainlock: true`)**: Once a block receives a quorum ChainLock signature (`CLSIG`), consensus rejects any competing chain that does not include that block. A transaction with `confirmations >= 1` and `chainlock: true` has 1-block finality.
- **InstantSend (`instantlock: true`)**: Masternode quorums lock both transparent inputs and Spark linking tags within seconds of broadcast. Unconfirmed transactions with `instantlock: true` are protected against double-spends while awaiting block inclusion.
- **Fallback threshold**: If `chainlock` is `false` (for example during a quorum outage or test network without active masternodes), fall back to a PoW confirmation threshold rather than crediting on 1 unlocked confirmation.

### 2. Exchange addresses (`EXX...`) and Spark spend rejection

Firo provides a dedicated transparent address type for custodial deposits—`EXX...` on mainnet (`EXT...` testnet, `EXD...` devnet, `EXR...` regtest)—backed by the 26-byte script `OP_EXCHANGEADDR (0xe0) + P2PKH`. Consensus forbids both coinbase transactions and any Spark transaction (mint or spend) from paying an `OP_EXCHANGEADDR` output directly.

- **Exchanges** should issue `EXX...` deposit addresses via `getnewexchangeaddress` and instruct users to unshield Spark funds to a standard transparent address (`a...`) first.
- **Wallets** that build Spark spends MUST reject `EXX...` destinations before proving and guide the user to send via an intermediate transparent hop.

### 3. Address validation across Base58Check and Bech32m

Firo has four address formats per network:

| Format | Mainnet prefix | Encoding | Script / destination |
| --- | --- | --- | --- |
| P2PKH | `a` / `Z` (`0x52`) | Base58Check (1-byte version) | Standard transparent address |
| P2SH | `3` / `4` (`0x07`) | Base58Check (1-byte version) | Script hash (multisig, etc.) |
| Exchange | `EXX...` (`0x01 0xb9 0xbb`) | Base58Check (3-byte version) | `OP_EXCHANGEADDR` + P2PKH |
| Spark | `sm1...` (144 chars) | Bech32m (`sm` HRP) | Shielded F4Grumble payload |

!!! warning "`validateaddress` returns different keys for Spark vs transparent"
    In Firo Core `v0.14.18.2`, `validateaddress` returns `{"isvalid": true, ...}` for transparent addresses (P2PKH, P2SH, and `EXX...`) and `{"isvalidSpark": true, "address": ...}`—**without** an `isvalid` field—for valid Spark addresses. Validation wrappers that inspect only `isvalid` will reject every Spark withdrawal address.

### 4. Special transactions (`nVersion = 3`) and `vExtraPayload`

Firo uses Dash-style special transactions (`nVersion = 3`, with `nType` packed into the upper 16 bits of the 32-bit version word) carrying a varint-prefixed `vExtraPayload` up to `230,000` bytes. Parsers that assume Bitcoin legacy serialization will fail on coinbase transactions (`CbTx`, type `5`), quorum commitments (`QcTx`, type `6`), Spark V1 (`TRANSACTION_SPARK = 9`), and Spark V2 (`TRANSACTION_SPARK_V2 = 11`, active since mainnet block `1,371,000`). See [Transactions and scripts](../protocol/transactions-and-scripts.md).

### 5. `txindex=1` is enabled by default

Unlike Bitcoin Core, `firod` enables `-txindex=1` by default (`DEFAULT_TXINDEX = true`). `getrawtransaction` works for all confirmed transactions out of the box, and masternodes and `electrumx-firo` require it. Enabling `-prune` requires explicitly passing `-txindex=0`.

### 6. Mandatory hard-fork tracking

Firo activates protocol upgrades via height-based hard forks rather than soft-fork signaling. Outdated nodes stall or split off the active chain at activation height—as occurred with Stage 4 tokenomics (`958,655`), Stage 4.1 / DAG clamping (`1,205,100`), Spark V1 single-input restriction (`1,355,970`), and Spark V2 (`1,371,000`). Subscribe to release announcements on [GitHub (`firoorg/firo`)](https://github.com/firoorg/firo/releases) and [Telegram (`@fironews`)](https://t.me/fironews), and test upgrades on testnet before mainnet activation.

## Next steps

- [Exchange and custodial integration](exchange.md)
- [Wallet support](wallet-support.md)
- [Merchants and BTCPay Server](merchants-btcpay.md)
- [Firo for Bitcoin developers](../start/firo-for-bitcoin-developers.md)
- [Network and address reference](../reference/index.md)

*[BIP]: Bitcoin Improvement Proposal
*[CLSIG]: ChainLock signature
*[HRP]: human-readable part
*[LLMQ]: Long-Living Masternode Quorum
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[PoW]: Proof-of-Work
*[RPC]: remote procedure call
*[UTXO]: unspent transaction output
