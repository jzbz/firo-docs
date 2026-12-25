---
description: "Step-by-step guide to minting transparent FIRO into Spark, spending shielded coins, sending 31-byte memos, exporting view keys, and signing messages."
---

# Use Spark

Spark transactions work in **Firo Core** (Qt desktop and `firo-cli`), **Campfire** (mobile and desktop), and **Campfire PWA**. Moving funds into Spark converts transparent UTXOs into shielded Spark coins that can then be spent privately to other Spark addresses or unshielded to transparent addresses.

!!! info "Applies to"
    Verified against **Firo Core `v0.14.18.2`**, **Campfire `v2.7.5`**, and **Campfire PWA `v0.1.22`** (Checked December 2026). Electrum-FIRO (`4.1.5.8`) is transparent-only and does not support Spark mints or spends.

## Spark V2: no migration required

**Spark V2** (`TRANSACTION_SPARK_V2`, transaction type `11`) activated on mainnet at block `1,371,000` (September 2026, Firo Core `v0.14.18.0`). Spark V2 restored multi-input spends (`1` to `100` inputs per transaction) after Spark V1 was temporarily restricted to single-input spends at block `1,355,970` (`v0.14.17.2`), and added per-input Chaum V2 proofs, bound cover-set hashes, canonical ordering, and duplicate mint rejection.

Existing Spark coins minted under Spark V1 remain directly spendable under Spark V2. No coin migration or address change is required—simply keep wallet software up to date (`Firo Core >= v0.14.18.0`, `Campfire >= v2.7.5`, or current Campfire PWA).

## Mint transparent FIRO into Spark

Before spending privately, transparent FIRO must be minted (anonymized) into Spark.

=== "Firo Core Qt"

    1. Open Firo Core Qt and ensure the node is fully synced.
    2. When transparent funds are available, Firo Core displays an anonymization prompt with a **Make Private** button (or open the **Overview** screen and trigger anonymization).
    3. Unlock the wallet if encrypted and confirm the **Make Private** dialog.
    4. Firo Core broadcasts one or more Spark mint transactions converting transparent UTXOs into Spark coins.
    5. To anonymize incoming transparent coins automatically in the background, enable auto-anonymization in **Settings → Options**.

=== "Campfire"

    1. Open the Firo wallet in Campfire.
    2. If the wallet holds a transparent balance, tap **Anonymize** (or **Make Private**) on the wallet balance screen.
    3. Review the fee and confirm. Campfire mints the transparent balance into Spark coins under the same wallet seed.

=== "firo-cli"

    To mint all unspent transparent funds in the wallet into Spark automatically:

    ```bash
    firo-cli automintspark
    ```

    `automintspark` returns a JSON array of mint transaction IDs.

    To mint a specific amount to a chosen Spark address (with an optional memo up to 31 bytes):

    ```bash
    # Generate a fresh Spark address in the local wallet
    firo-cli getnewsparkaddress

    # Mint 10 FIRO to that Spark address
    firo-cli mintspark '{"sm1...your_spark_address...":{"amount":10,"memo":"savings"}}'
    ```

    Check shielded and transparent balances at any time:

    ```bash
    firo-cli getsparkbalance
    ```

### Confirmation requirement

A minted Spark coin becomes spendable after **`1` confirmation** (`ZC_MINT_CONFIRMATIONS = 1`), provided its cover set contains at least `2` coins. On mainnet with a 2.5-minute target block spacing, 1 confirmation typically takes a couple of minutes.

!!! tip "Avoid spending immediately after minting"
    Although consensus allows spending after 1 confirmation, waiting for additional blocks and other users' mints before spending helps avoid timing correlation—especially if the next transaction unshields funds.

## Spend Spark coins

Spark coins can be spent to:

- Another Spark address (`sm1...` on mainnet, `st1...` on testnet) or a [Spark Name](spark-names.md) (`@alice`), keeping sender, recipient, and amount shielded.
- A regular transparent address (`a...` / `Z...` or `3...` / `4...`), revealing the destination address and unshielded amount while keeping the Spark input hidden.

A single Spark V2 spend transaction supports:

- **`1` to `100` Spark inputs**
- **Up to `16` shielded outputs** (`15` recipient outputs plus `1` Spark change output)
- **Transparent output limits:** At most **`50,000 FIRO` per transaction** and **`100,000 FIRO` per block** may be unshielded to transparent outputs (raised 5× from the original 10k/20k limits at block `1,205,100`).

!!! warning "Exchange addresses cannot receive Spark spends directly"
    Consensus rejects any Spark mint or spend transaction that pays an `EXX...` exchange address directly. To deposit to an exchange that uses an `EXX...` address, unshield to a personal transparent `a...` address first, then send from that transparent address to `EXX...`. See [Exchange addresses](exchange-addresses.md).

=== "Firo Core Qt"

    1. Open the **Send** tab.
    2. Paste a recipient Spark address (`sm1...`), a Spark Name (`@name`), or a transparent address (`a...`).
    3. Enter the amount and, for Spark recipients, an optional private memo (up to 31 bytes).
    4. Confirm that **Spark** (private) funds are selected as the payment source.
    5. Click **Send**, unlock the wallet if prompted, and review the fee summary before confirming.

=== "Campfire"

    1. Open the Firo wallet and select **Send**.
    2. Enter a Spark address (`sm1...`), a Spark Name (`@name`), or a transparent address.
    3. Enter the amount and optional memo (for Spark destinations).
    4. Select **Spark** as the spending balance, review the transaction fee, and confirm.

=== "firo-cli"

    Use `spendspark` with a JSON object mapping recipient addresses to `{amount, memo, subtractFee}` objects:

    ```bash
    # Private Spark-to-Spark payment with a 31-byte-max encrypted memo
    firo-cli spendspark '{"sm1...recipient_spark_address...":{"amount":25.5,"memo":"Invoice 402","subtractFee":false}}'

    # Unshielding to a personal transparent address (subtracting fee from output)
    firo-cli spendspark '{"a...personal_transparent_address...":{"amount":50,"subtractFee":true}}'
    ```

    Multiple recipients (mixing Spark and transparent outputs) can be passed in the same JSON object:

    ```bash
    firo-cli spendspark '{
      "sm1...recipient_a...":{"amount":12,"memo":"part 1","subtractFee":false},
      "a...transparent_b...":{"amount":5,"subtractFee":false}
    }'
    ```

## Private encrypted memos

Every shielded Spark output carries a fixed-size **31-byte padded memo field**, encrypted with ChaCha20-Poly1305 alongside the coin's amount and recipient metadata.

- Because every Spark output pads the memo to the same fixed size, an observer on the blockchain cannot tell whether a memo was included or how long it is.
- UTF-8 characters outside basic ASCII take multiple bytes, so keep memos concise (31 bytes maximum, not 31 characters).
- Memos are visible to the recipient (and anyone holding the recipient's view key) and are stored in the sender's local wallet history. Transparent outputs do not support Spark memos.

## Export and share a Spark view key

A Spark **Full View Key** allows an auditor, accounting tool, or watch-only setup to decrypt and view incoming Spark coins and memos—and detect when they are spent via linking tags—without gaining the ability to spend them.

=== "Firo Core Qt"

    1. Select **File → Export View Key...** from the top menu bar.
    2. Unlock the wallet with the wallet passphrase if encrypted.
    3. Copy or save the exported view key to a secure location.

=== "firo-cli"

    Unlock the wallet if encrypted, then run:

    ```bash
    firo-cli dumpsparkviewkey
    ```

!!! danger "Treat view keys as sensitive financial data"
    A Full View Key cannot spend funds, but anyone who obtains it can permanently monitor every incoming Spark payment, read every encrypted memo sent to that wallet, and see when those coins are spent via their linking tags. Share view keys only with parties authorized to audit your full Spark transaction history, and never paste them into untrusted websites.

## Sign and verify messages with a Spark address

Firo supports cryptographic ownership proofs for Spark addresses using the same `"Zcoin Signed Message:\n"` prefix used for transparent message signing. This proves control of a Spark address without making an on-chain transaction or exposing the wallet's balance.

- **Firo Core CLI:** Sign with `signmessagewithsparkaddress` and verify with `verifymessagewithsparkaddress`:

```bash
# Sign a message with a Spark address belonging to the wallet
firo-cli signmessagewithsparkaddress "sm1...your_spark_address..." "Ownership proof 2026-12-09"

# Verify a signature from any node (no wallet required)
firo-cli verifymessagewithsparkaddress "sm1...spark_address..." "<base64_signature>" "Ownership proof 2026-12-09"
```

- **Campfire (`v2.7.5`):** Supports generating and verifying Spark address ownership proofs directly in the wallet interface.

## Next steps

- [Spark Names](spark-names.md) — register a short `@name` alias instead of sharing a 144-character `sm1...` string.
- [Exchange addresses](exchange-addresses.md) — safely move funds from Spark to exchanges using `EXX...` addresses.
- [Privacy practices](privacy-practices.md) — protect your IP address and avoid timing or amount leaks.
- [Firo Core wallet guide](../wallets/firo-core.md) — full node setup, backups, and settings.
- [Command-line wallet guide](../wallets/command-line.md) — additional `firo-cli` commands and wallet encryption tips.

*[ASCII]: American Standard Code for Information Interchange
*[CLI]: command-line interface
*[JSON]: JavaScript Object Notation
*[PWA]: Progressive Web App
*[UTF-8]: Unicode Transformation Format – 8-bit
*[UTXO]: unspent transaction output
