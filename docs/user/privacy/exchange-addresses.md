---
description: "Why Firo Exchange addresses (EXX...) exist, how OP_EXCHANGEADDR enforces single-hop transparent provenance at consensus, and the safe two-step deposit workflow."
---

# Exchange addresses

Firo provides a dedicated **Exchange address** format—starting with `EXX` on mainnet (`EXT` on testnet)—that lets centralized exchanges and regulated platforms accept transparent FIRO deposits while enforcing at consensus that no shielded Spark transaction or mining coinbase can pay the deposit address directly.

!!! info "Applies to"
    Verified against **Firo Core `v0.14.18.2`**, **Campfire `v2.7.5`**, and **Electrum-FIRO `4.1.5.8`** (Checked December 2026). Exchange addresses activated on mainnet at block `819,300` alongside Spark V1.

## Why Exchange addresses exist

Some jurisdictions and exchange compliance policies require deposit addresses to receive funds only from transparent transactions rather than directly from a privacy pool. Without protocol enforcement, an exchange could ask users not to send from Spark, yet still receive direct Spark unshield transactions by mistake—leading to frozen deposits, manual support tickets, or delistings.

Exchange addresses solve this at the consensus layer:

- Regular Firo wallets remain fully private with Spark.
- Exchanges that need transparent deposit provenance issue `EXX...` addresses.
- The network rejects invalid direct Spark-to-`EXX...` transactions before they can enter a block, so users cannot accidentally violate an exchange's deposit rule and lose access to funds during manual review.

## How `OP_EXCHANGEADDR` works at consensus

An Exchange address encodes a 26-byte script consisting of the opcode `OP_EXCHANGEADDR` (`0xe0`) prepended to a standard P2PKH script:

```text
OP_EXCHANGEADDR OP_DUP OP_HASH160 <20-byte-pubkey-hash> OP_EQUALVERIFY OP_CHECKSIG
```

Base58Check prefixes distinguish Exchange addresses across networks:

| Network | Address prefix | Version bytes |
| --- | --- | --- |
| Mainnet | `EXX...` | `0x01 0xb9 0xbb` |
| Testnet | `EXT...` | `0x01 0xb9 0xb1` |
| Devnet | `EXD...` | `0x01 0xb9 0x8e` |
| Regtest | `EXR...` | `0x01 0xb9 0xac` |

Consensus enforces two strict rules on any output paying an `OP_EXCHANGEADDR` script:

1. **No Spark transactions:** Neither a Spark mint nor a Spark spend (`TRANSACTION_SPARK` or `TRANSACTION_SPARK_V2`) may contain an `OP_EXCHANGEADDR` output.
2. **No coinbase transactions:** Mining rewards (block coinbase outputs) cannot pay an `OP_EXCHANGEADDR` address directly.

Only standard transparent transactions can pay an `EXX...` address. This establishes **single-hop transparent provenance**: the direct funding transaction is guaranteed to be transparent, while the wallet sending that transparent transaction remains free to hold Spark coins separately.

```mermaid
flowchart LR
    S["Spark Coins (shielded)"] -.->|"REJECTED by consensus"| EX1["Exchange Address (EXX...)"]
    CB["Mining Coinbase"] -.->|"REJECTED by consensus"| EX1
    S2["Spark Coins (shielded)"] -->|"Step 1: Unshield (Spark Spend)"| T["Personal Transparent Address (a...)"]
    T -->|"Step 2: Transparent Send"| EX2["Exchange Address (EXX...)"]
```

## Safe two-step deposit workflow

When an exchange provides an `EXX...` deposit address and your funds are currently in Spark:

1. **Step 1 — Unshield to a personal transparent address:**
   - Generate a fresh transparent `a...` address in your own wallet (Firo Core, Campfire, or Electrum-FIRO).
   - Send the intended deposit amount (plus enough extra to cover the small transparent transaction fee) from your Spark balance to that `a...` address.
   - Wait for at least 1 confirmation (or for the wallet to show the transparent balance as spendable).
2. **Step 2 — Send from transparent to `EXX...`:**
   - From your transparent balance, send the deposit to the exchange's `EXX...` address.
   - Do not use an `EXX...` address as a mining pool or solo-mining payout address (coinbase payments to `EXX...` are invalid, and pools generally reject them).

=== "Firo Core Qt"

    1. Open **Receive**, generate a fresh **Transparent** (`a...`) address, and copy it.
    2. In **Send**, spend from **Spark** to that personal `a...` address.
    3. Once confirmed, switch the **Send** tab to **Transparent** funds and send to the exchange's `EXX...` address.

    !!! tip "Pause auto-anonymize before depositing"
        If automatic Spark anonymization is enabled in Firo Core Qt, disable it temporarily before unshielding to your transparent address—otherwise the wallet may re-mint the transparent UTXO back into Spark before you complete Step 2.

=== "Campfire"

    1. Open the Firo wallet in Campfire and copy a **Transparent** (`a...`) receive address.
    2. Send from your **Spark** balance to your own transparent address.
    3. Once the transparent balance is available, send from **Transparent** to the exchange's `EXX...` address.

=== "firo-cli"

    ```bash
    # Step 1: Generate a fresh personal transparent address
    ADDR=$(firo-cli getnewaddress)

    # Unshield from Spark to that transparent address
    firo-cli spendspark "{\"$ADDR\":{\"amount\":100.01,\"subtractFee\":false}}"

    # Wait for confirmation, then Step 2: send transparent FIRO to the EXX... address
    firo-cli sendtoaddress "EXX...exchange_deposit_address..." 100
    ```

## Privacy implications of exchange deposits

Unshielding FIRO to deposit on a KYC exchange crosses from the private Spark pool into the public transparent ledger and links that specific deposit to an exchange account:

- **Use a fresh transparent address every time:** Never reuse the same intermediate `a...` address across multiple deposits. Reusing it allows the exchange (and any chain observer) to link separate deposits together.
- **Avoid carrying transparent change:** If you unshield `100.01 FIRO` and send `100 FIRO` to `EXX...`, a small transparent change output may remain linked to that deposit. Either spend the full unshielded UTXO using `subtractFee` (subtract fee from amount) or leave no lingering transparent UTXO that later gets combined with unrelated funds.
- **Watch timing and round-trip amounts:** Withdrawing `250 FIRO` from an exchange, minting it into Spark, and unshielding `249.9 FIRO` to another exchange minutes later reveals the link through timing and amount correlation rather than cryptography.
- **Withdrawals back to Spark:** Exchanges that send from an `EXX...` hot wallet can pay your personal transparent `a...` address; once received, mint those coins into Spark to restore privacy. (Some exchanges allow withdrawals directly to transparent addresses only, while others may support Spark withdrawals depending on their integration.)

## Next steps

- [Use Spark](use-spark.md) — learn how to mint and unshield Spark coins cleanly.
- [Privacy practices](privacy-practices.md) — reduce timing, amount, and network metadata leaks.
- [Trading and bridges](../trading/index.md) — non-custodial alternatives such as FiroDEX and Rosen Bridge (`rsFIRO`).
- [Exchange integration guide](../../dev/integrate/exchange.md) — technical reference for exchanges implementing `EXX...` addresses.

*[KYC]: know your customer
*[P2PKH]: pay-to-public-key-hash
*[UTXO]: unspent transaction output
