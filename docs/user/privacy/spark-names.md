---
description: "How Spark Names work on Firo: naming rules, annual fees, 15-year maximum validity with V2.1 renewal carryover, registration in Firo Core and Campfire, and CLI ownership transfers."
---

# Spark Names

A standard mainnet Spark address (`sm1...`) is 144 characters long. **Spark Names** let users register a short, human-readable alias (displayed with an `@` prefix, such as `@alice`) that resolves on-chain to a Spark address.

!!! info "Applies to"
    Verified against **Firo Core `v0.14.18.2`**, **Campfire `v2.7.5`**, and **Campfire PWA `v0.1.22`** (Checked December 2026). Covers Spark Names V1 (block `1,104,500`), V2 transfers (block `1,205,100`), and V2.1 renewal carryover and tagged fee outputs (block `1,329,000`).

## How Spark Names work

Spark Name registrations, renewals, and transfers are stored in the extra payload of standard Spark spend transactions (`TRANSACTION_SPARK` or `TRANSACTION_SPARK_V2`). Because they are recorded on the blockchain, any synced Firo Core node or ElectrumX-backed wallet (such as Campfire or Campfire PWA) resolves `@name` locally without relying on a centralized directory.

- **One-to-one binding:** Each active Spark Name maps to exactly one Spark address, and a single Spark address can hold at most one active Spark Name at a time. To register a second name in the same wallet, generate a new Spark address first.
- **Public mapping:** Spark Names are public on-chain records. Anyone can look up the Spark address and optional metadata attached to `@name`, although incoming payments sent to that Spark address remain shielded on-chain.
- **No squatting forever:** Names expire automatically if not renewed before their expiry block height.

### Protocol evolution (V1, V2, V2.1)

| Version | Mainnet activation | Key changes |
| --- | --- | --- |
| **V1** | Block `1,104,500` | Initial Spark Name registration and resolution |
| **V2** | Block `1,205,100` | Ownership transfers between Spark addresses; Spark Name fees routed to the Community Fund (`aFA2TbqG9cnhhzX5Yny2pBJRK5EaEqLCH7`) |
| **V2.1** | Block `1,329,000` | Maximum 15-year validity with **renewal carryover** (extending before expiry adds years to the remaining balance up to the 15-year cap) and `OP_SPARKNAMEID` (`0xe1`) tagged fee outputs |

## Naming rules and metadata

| Rule | Requirement |
| --- | --- |
| Length | `1` to `20` characters |
| Allowed characters | ASCII digits `0–9`, uppercase `A–Z`, lowercase `a–z`, hyphen `-`, and period `.` |
| Case sensitivity | **Case-insensitive** for uniqueness (`Alice` and `alice` refer to the same name) |
| Prefix | Displayed as `@name` in wallets; omit the `@` symbol when passing the name to CLI commands |
| Additional info | Optional `additionalInfo` field up to **`1,024` bytes** (public on-chain metadata such as a website or contact note) |
| Maximum validity | **`15` years** (`1` year = `210,240` blocks at 2.5-minute spacing) |

## Annual fee schedule

Registration and renewal fees scale by name length. Since block `1,205,100`, 100% of Spark Name registration fees are sent to the Firo **Community Fund** (`aFA2TbqG9cnhhzX5Yny2pBJRK5EaEqLCH7`). Fees are paid from the wallet's Spark balance.

| Name length | Fee per year (`210,240` blocks) | 15-year maximum cost |
| --- | --- | --- |
| `1` character | `1,000 FIRO` | `15,000 FIRO` |
| `2` characters | `100 FIRO` | `1,500 FIRO` |
| `3–5` characters | `10 FIRO` | `150 FIRO` |
| `6–20` characters | `1 FIRO` | `15 FIRO` |

!!! note "Renewal carryover (V2.1)"
    Renewing an existing Spark Name before it expires carries over the remaining validity blocks rather than discarding them. The combined remaining time plus added years cannot exceed the 15-year (`15 × 210,240` blocks) ceiling from the current chain height.

## Register or extend a Spark Name

Make sure the wallet holds enough confirmed **Spark** balance to cover the registration fee plus the transaction fee.

=== "Firo Core Qt"

    1. Open the **Spark Names** page from the sidebar.
    2. To register a new name, choose **Create** (or **Register**), enter the desired name, select an unused Spark address from the wallet, choose the duration (`1` to `15` years), and optionally fill in **Additional Info** (up to 1,024 bytes).
    3. To extend an existing name, locate it in the **Spark Names** list and select the option to extend it.
    4. Review the fee and confirm the Spark transaction. Once confirmed on-chain, `@name` resolves across all Spark-capable wallets.

=== "Campfire"

    1. Open the Firo wallet in Campfire (`v2.7.5`) or Campfire PWA (`v0.1.22`).
    2. Navigate to **Spark Names** in the wallet menu.
    3. Enter the desired name to check availability, pick the registration duration (`1–15` years), and add optional metadata if needed.
    4. Confirm the transaction from your Spark balance. Existing names registered to the wallet can also be renewed from the same screen.

=== "firo-cli"

    First generate a fresh Spark address (if the wallet's default Spark address already has a name), then register:

    ```bash
    # Generate a new Spark address
    firo-cli getnewsparkaddress

    # Register "alice" for 3 years with optional additional info
    firo-cli registersparkname "alice" "sm1...spark_address..." 3 "https://example.org"
    ```

    To extend an existing Spark Name owned by the same wallet, call `registersparkname` again with the same name and Spark address and the number of years to add.

    Inspect registered names at any time:

    ```bash
    # Look up a specific Spark Name
    firo-cli getsparknamedata "alice"

    # List Spark Names registered to the local wallet
    firo-cli getsparknames true
    ```

## Transfer a Spark Name (CLI)

Spark Names V2 introduced cryptographic ownership transfers so a name can move from an `oldSparkAddress` to a `newSparkAddress`—either between two of your own wallets or between a seller and a buyer—without waiting for the name to expire.

The transfer protocol has three steps across the buyer (or receiving wallet) and the current owner:

```mermaid
sequenceDiagram
    participant New as "Receiving Wallet (newSparkAddress)"
    participant Old as "Current Owner (oldSparkAddress)"
    participant Chain as "Firo Blockchain"
    New->>New: "1. requestsparknametransfer -> requestHash"
    New->>Old: "Send requestHash"
    Old->>Old: "2. transfersparkname -> transferProof"
    Old->>New: "Return transferProof"
    New->>Chain: "3. registersparkname (with transferProof) -> txid"
```

### Step 1 — Create the transfer request (receiving wallet)

On the node or wallet receiving the name (or any synced node), generate the transfer request hash. The `years` parameter (`1` to `15`) is the registration duration that will be paid when the transfer executes:

```bash
firo-cli requestsparknametransfer "alice" "sm1...new_spark_address..." 1 "sm1...old_spark_address..." "optional info"
```

This returns a hex `requestHash`. Share `requestHash` with the current owner.

### Step 2 — Sign the transfer authorization (current owner)

On the wallet that currently controls `oldSparkAddress` (unlocked if encrypted), sign the `requestHash`:

```bash
firo-cli transfersparkname "sm1...old_spark_address..." "<requestHash>"
```

This command verifies that `oldSparkAddress` belongs to the wallet and outputs a cryptographic `transferProof`. The current owner sends `transferProof` back to the receiving party.

### Step 3 — Broadcast the transfer transaction (receiving wallet)

On the receiving wallet (which pays the annual Spark Name fee for the chosen `years` from its Spark balance), broadcast the transfer using `registersparkname` with the 5- or 6-argument transfer form:

```bash
firo-cli registersparkname "alice" "sm1...new_spark_address..." 1 "sm1...old_spark_address..." "<transferProof>" "optional info"
```

!!! warning "Match every parameter exactly"
    The `name`, `newSparkAddress`, `years`, `oldSparkAddress`, and `additionalData` passed to `registersparkname` in Step 3 must match the exact values used in `requestsparknametransfer` in Step 1. Changing any field invalidates `transferProof`.

Once the transaction confirms, `getsparknamedata "alice"` reflects the new Spark address and updated expiry height.

## Privacy note on Spark Names

Binding a Spark Name to a Spark address does not expose payments received at that address—amounts and senders remain hidden by Spark's zero-knowledge proofs. However:

- Because `@name` publicly links a human identity or handle to a specific `sm1...` address (and any text in `additionalInfo`), anyone who knows the name knows which `sm1...` address to pay.
- If a wallet uses the same Spark address for both a public `@name` and private counterparties who should not know that handle, generate a separate Spark address (`getnewsparkaddress`) for unlinked payments.

## Next steps

- [Use Spark](use-spark.md) — mint, spend, and manage Spark coins and view keys.
- [Privacy practices](privacy-practices.md) — address separation and operational habits for stronger privacy.
- [Campfire wallet guide](../wallets/campfire.md) — manage Spark Names on mobile, desktop, or browser PWA.
- [Spark protocol specification](../../dev/protocol/spark.md) — payload format and consensus rules for Spark Names.

*[ASCII]: American Standard Code for Information Interchange
*[CLI]: command-line interface
*[PWA]: Progressive Web App
