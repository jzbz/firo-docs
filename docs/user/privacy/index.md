---
description: "How Firo protects transaction and network privacy with Spark zero-knowledge proofs, cover sets, and Dandelion++, plus the practical limits of on-chain privacy."
---

# Privacy and Spark

Firo is built around **Spark**, an opt-in zero-knowledge privacy protocol that hides the sender, recipient, and amount of shielded transactions without requiring a trusted setup. At the network layer, Firo pairs Spark with **Dandelion++** to obscure which IP address first broadcast a transaction.

!!! abstract "In short"
    Public blockchain transactions link addresses, amounts, and balances forever. Spark breaks that link by minting transparent coins into a cryptographic cover set of up to 32,000 coins and spending them with zero-knowledge proofs (Grootle, Bulletproofs+, and Chaum V2). Transparent addresses remain available for exchanges, masternode collateral, and interoperability.

<div class="grid cards" markdown>

-   **[Use Spark](use-spark.md)**

    ---

    Mint transparent FIRO into Spark, send private transactions with encrypted memos, export view keys, and sign messages with Spark addresses.

-   **[Spark Names](spark-names.md)**

    ---

    Register a human-readable `@name` alias for a 144-character Spark address, renew before expiry, or transfer ownership to another address.

-   **[Exchange addresses](exchange-addresses.md)**

    ---

    Understand why `EXX...` addresses reject direct Spark spends at consensus and how to deposit safely in two steps.

-   **[Privacy practices](privacy-practices.md)**

    ---

    Combine Spark with Tor, Dandelion++, address hygiene, and careful timing so operational habits do not undermine cryptographic privacy.

</div>

## What a public ledger reveals

Like Bitcoin, Firo's transparent layer uses a public UTXO ledger. Every transparent transaction publishes:

- The exact input UTXOs being spent and the addresses that controlled them.
- The exact output addresses receiving funds, including the change output returning to the sender.
- The exact amount moving to each output and the transaction fee.

Over time, common-input ownership heuristics, change-output detection, and exchange KYC records allow chain-analysis tools to cluster addresses into a single entity and reconstruct balances, payment history, and counterparties.

## How Spark hides transactions

Spark separates transparent coins from shielded coins using a mint-and-spend model. Coins enter Spark through a **mint** transaction (converting transparent FIRO into shielded Spark coins) and move privately through **spend** transactions (consuming existing Spark coins and creating new Spark outputs, transparent outputs, or both).

```mermaid
flowchart LR
    T1["Transparent UTXO (a... address)"] -->|"Mint (public amount)"| CS["Spark Cover Set (up to 32,000 coins)"]
    CS -->|"Spark Spend (ZK proof: Grootle + Bulletproofs+ + Chaum V2)"| S1["New Spark Coin (hidden recipient & amount)"]
    CS -->|"Optional unshield"| T2["Transparent Output (public amount)"]
```

Spark provides three layers of on-chain confidentiality:

- **Hidden sender (one-of-many membership):** A spend proves that each input coin exists inside a cover set without revealing which coin is being spent. Spark uses **Grootle** proofs (`n = 8`, `m = 5`, giving a mathematical proof capacity of 32,768 slots) paired with **Chaum V2** proofs (activated with Spark V2 at mainnet block `1,371,000`) to bind each input to a unique linking tag that prevents double-spending without pointing back to the original mint.
- **Hidden amount:** Output values are hidden inside Pedersen commitments. **Bulletproofs+** 64-bit range proofs prove that every output is non-negative and that total inputs equal total outputs plus the fee, preventing inflation without revealing amounts.
- **Hidden recipient and memo:** Spark addresses (`sm1...`, 144 characters on mainnet) carry encrypted payment metadata using ChaCha20-Poly1305 AEAD. Only the holder of the recipient's incoming view key can detect and decrypt incoming coins and their optional 31-byte private memo.
- **No trusted setup:** Every cryptographic primitive in Spark relies on standard discrete-logarithm assumptions over secp256k1. There is no ceremony and no "toxic waste" that could allow undetectable counterfeiting.

| Property | Transparent transaction | Spark-to-Spark transaction |
| --- | --- | --- |
| Sender address | Public | Hidden in cover set |
| Recipient address | Public | Hidden (encrypted payload) |
| Transaction amount | Public | Hidden (Bulletproofs+ range proof) |
| Transaction fee | Public | Public |
| Optional memo | None (or public `OP_RETURN`) | Encrypted 31-byte memo |
| InstantSend & ChainLocks | Supported | Supported (locks Spark linking tags) |

## Cover sets and anonymity

Rather than scanning every Spark coin ever created on every spend, Firo groups minted Spark coins into **cover sets** (also called coin groups):

- **Maximum cover set size:** `32,000` coins per group (within Grootle's `32,768` proof capacity).
- **Group overlap:** When a cover set fills up and a new group opens, the latest `8,000` coins from the previous group are carried over into the new group. Because of this overlap, the very first coins minted into a fresh group still benefit from thousands of existing decoys.
- **Spendability:** A newly minted Spark coin requires `1` confirmation (`ZC_MINT_CONFIRMATIONS = 1`) and at least `2` coins in its cover set before it can be spent. Spending immediately after 1 confirmation is valid at consensus, though waiting for additional activity improves practical anonymity.

## Network-level privacy with Dandelion++

On-chain cryptography hides transaction contents, but broadcasting a transaction over a standard peer-to-peer gossip network can expose the originating IP address to well-connected observer nodes.

Firo enables **Dandelion++** by default (`-dandelion=1`) on non-masternode nodes:

1. **Stem phase:** A newly created transaction is relayed privately to a single outbound peer chosen from two periodically rotated stem routes (reshuffled roughly every 600 seconds).
2. **Fluff phase:** At each hop, the receiving node flips a weighted coin (10% chance to fluff, 90% chance to continue the stem). Once fluffed—or if the mainnet embargo timer (`10s + Poisson(20s)`) expires—the transaction is broadcast normally to the wider network.

Because the wider network first sees the transaction from the fluff node rather than the sender's node, passive observers cannot reliably tie the transaction to the sender's IP address. For stronger network anonymity against ISP-level or active observers, pair Dandelion++ with Tor as described in [Privacy practices](privacy-practices.md).

## Honest limits of on-chain privacy

Spark provides strong cryptographic privacy within the shielded pool, but it does not solve every privacy threat:

- **Mint and unshield boundaries are public:** Moving FIRO from a transparent address into Spark publishes the minted amount and transparent source. Unshielding Spark back to a transparent address publishes the unshielded amount and transparent destination.
- **Timing and amount correlation:** Minting a distinctive amount (such as `137.48291 FIRO`) and unshielding almost the exact same amount minutes later makes correlation straightforward even without breaking zero-knowledge proofs.
- **Small cover sets early in a group:** Although the 8,000-coin overlap eliminates empty groups, privacy still depends on active coin volume and diverse spending behavior.
- **Light wallet metadata:** Light wallets such as Campfire query an ElectrumX server for chain data and broadcast transactions through it. Running a personal ElectrumX server or routing traffic over Tor reduces what third-party servers observe.
- **Transaction fees and timing remain visible:** The fee paid to miners and the block timestamp are always public on-chain.

## Retired legacy privacy protocols

Firo previously used three earlier privacy protocols—**Zerocoin**, **Sigma**, and **Lelantus**—before transitioning to Spark. All three are retired, disabled at consensus, and stripped from Firo Core:

| Legacy protocol | Consensus retirement | Status in Firo Core `v0.14.18.2` |
| --- | --- | --- |
| Zerocoin | Disabled at block `157,000` | Removed; unspendable |
| Sigma | Closed at block `1,104,500` | Code stripped in `v0.14.15.0`; unspendable |
| Lelantus | Disabled at block `1,223,500` | Code stripped in `v0.14.16.1`; unspendable |

Only **Spark** (V1 and V2) is active for private transactions. For historical details, see [What's changed](../reference/whats-changed.md).

## Next steps

- [Use Spark](use-spark.md) — step-by-step instructions for minting, spending, memos, view keys, and Spark message signing.
- [Spark Names](spark-names.md) — register a short `@name` alias for a Spark address.
- [Exchange addresses](exchange-addresses.md) — learn how `EXX...` addresses work when depositing to exchanges.
- [Privacy practices](privacy-practices.md) — practical habits for Tor, timing, and address management.
- [Spark protocol specification](../../dev/protocol/spark.md) — cryptographic and consensus details for developers.

*[AEAD]: authenticated encryption with associated data
*[IP]: Internet Protocol
*[ISP]: internet service provider
*[KYC]: know your customer
*[UTXO]: unspent transaction output
*[ZK]: zero-knowledge
