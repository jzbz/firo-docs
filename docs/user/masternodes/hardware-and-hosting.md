---
description: "Keep Firo masternode collateral on a hardware or cold wallet using protx register_prepare, Campfire, or Firo Masternode Tool, and manage operator fee splits, registrar updates, and revocations."
---

# Hardware wallets and hosting

Because Firo's deterministic masternode protocol separates the **collateral key**, **owner key**, and **operator BLS key**, the 1,000 FIRO collateral never needs to touch the masternode server—and can even stay on a hardware wallet or air-gapped cold wallet. The same key separation lets an owner delegate server operations to a hosting provider while retaining sole custody of the collateral.

!!! info "Applies to"
    Verified against **Firo Core `v0.14.18.2`**, **Campfire `v2.7.5`**, and **Firo Masternode Tool `v1.0.7`** (Checked December 2026).

## Cold / hardware wallet registration (`register_prepare` → sign → `register_submit`)

When the 1,000 FIRO collateral UTXO is controlled by a hardware wallet (such as Trezor or Ledger via Electrum-FIRO) or an offline cold wallet, you cannot call `protx register` directly from a hot Firo Core wallet because that hot node does not have the collateral private key.

Instead, Firo Core provides a three-step offline-signing flow:

```mermaid
sequenceDiagram
    participant Hot as "Hot Firo Core Node (fee funds only)"
    participant Cold as "Hardware / Offline Wallet (1,000 FIRO collateral)"
    participant Net as "Firo Network"
    Hot->>Hot: "1. protx register_prepare -> {tx, collateralAddress, signMessage}"
    Hot->>Cold: "Copy signMessage string"
    Cold->>Cold: "2. Sign signMessage with collateralAddress key"
    Cold->>Hot: "Return base64 signature"
    Hot->>Net: "3. protx register_submit tx sig -> proTxHash"
```

### Step 1 — Prepare the unsigned `ProRegTx`

Send **exactly `1,000 FIRO`** to a transparent P2PKH address controlled by your hardware or cold wallet and wait for **`15` confirmations**. Note the `collateralHash` (`txid`) and `collateralIndex` (`vout`).

On a synced Firo Core node that holds a tiny transparent balance to pay the transaction fee (it does **not** need the collateral key), run:

```bash
firo-cli protx register_prepare \
  "<collateral_txid>" \
  0 \
  "203.0.113.10:8168" \
  "<ownerAddress>" \
  "<operatorPubKey>" \
  "<votingAddress>" \
  0 \
  "<payoutAddress>"
```

`protx register_prepare` returns a JSON object containing:

- `tx`: The serialized unsigned `ProRegTx` (already funded with a fee input from the hot node).
- `collateralAddress`: The address holding the 1,000 FIRO UTXO that must sign.
- `signMessage`: The exact challenge string (`payoutAddress|operatorReward|ownerKeyId|votingKeyId|payloadHash`) to sign.

### Step 2 — Sign `signMessage` with the collateral key

Sign `signMessage` using the exact `collateralAddress` key (using Firo's `"Zcoin Signed Message:\n"` message signing format):

- **Trezor / Ledger via Electrum-FIRO (`4.1.5.8`):** Open **Tools → Sign/Verify Message**, paste `signMessage` into the message box, enter `collateralAddress`, and confirm the signature on the hardware device.
- **Offline Firo Core wallet:** Run `firo-cli signmessage "<collateralAddress>" "<signMessage>"`.

Copy the resulting Base64 signature string.

### Step 3 — Submit the signed `ProRegTx`

Back on the hot Firo Core node that ran `protx register_prepare`, pass the `tx` hex and the Base64 `sig`:

```bash
firo-cli protx register_submit "<tx_hex>" "<base64_signature>"
```

`protx register_submit` attaches the collateral signature, signs the fee input from the local wallet, broadcasts the transaction, and returns the `proTxHash`.

!!! tip "Owner key security"
    Keep the `ownerAddress` key under your own control (not on the hot VPS). The owner key is only needed when changing the operator BLS key, voting address, or payout address via `protx update_registrar`.

## Wallet and management tools

### Campfire (`v2.7.5`)

**Campfire `v2.7.5`** includes built-in Firo masternode management directly in the desktop and mobile application. Users can track masternode collateral, manage deterministic masternode registrations, and monitor status without manually crafting `protx` CLI calls. See [Campfire wallet guide](../wallets/campfire.md).

### Firo Masternode Tool (`v1.0.7`)

**Firo Masternode Tool** (`firoorg/firo-masternode-tool`) is a standalone Python utility designed to register and update Firo masternodes with **Trezor**, **Ledger**, and **KeepKey** hardware wallets.

!!! warning "Maintenance status of Firo Masternode Tool"
    Firo Masternode Tool (`v1.0.7`) was last updated in **2024**. While its hardware-wallet signing flow for standard `ProRegTx` and `ProUpRegTx` transactions remains compatible with Firo Core's deterministic masternode format, verify compatibility with current hardware firmware and Python dependencies before relying on it—or use the direct `protx register_prepare` + Electrum-FIRO signing workflow above, which requires no third-party tool.

## Delegated hosting and splitting operator fees

Firo supports trustless **operator fee splitting** at the protocol level. An owner who does not want to maintain a Linux VPS can contract a hosting provider (or a trusted operator) to run `firod` while the owner keeps full custody of the 1,000 FIRO collateral:

1. **Set `operatorReward` at registration:** When running `protx register`, `protx register_fund`, or `protx register_prepare`, set `operatorReward` to a percentage between **`0`** and **`100`** (up to two decimal places, e.g. `10` for a 10% operator fee).
2. **Share only the BLS public key:** The hosting operator generates the BLS key pair (`bls generate`), keeps `secret` on their server, and sends only `public` (`operatorPubKey`) and the server `ipAndPort` to the owner.
3. **Operator sets their own payout address:** After registration confirms, the operator runs `protx update_service` with `-stdin` so the BLS secret stays out of shell history and process listings:

```bash
firo-cli -stdin protx update_service "<proTxHash>" "203.0.113.10:8168"
```

Enter `<operatorBlsSecret>` on the first line and `<operatorPayoutAddress>` on the second line, then press `Ctrl+D`.

Every time the masternode wins a block reward, consensus automatically splits the 70% masternode reward between the owner's `payoutAddress` and the operator's `operatorPayoutAddress` according to `operatorReward`.

!!! warning "`operatorReward` is fixed for the life of a `ProRegTx`"
    The `operatorReward` percentage cannot be changed via `protx update_registrar`. To change the fee split later, move the 1,000 FIRO collateral to a new UTXO (which automatically deregisters the old masternode) and create a new `ProRegTx`.

## Update registrar details (`protx update_registrar`)

If you switch hosting providers, rotate a compromised operator BLS key, or change your voting or payout address, the **owner** updates the masternode on-chain with `protx update_registrar` (`ProUpRegTx`) without moving the 1,000 FIRO collateral:

```bash
firo-cli protx update_registrar \
  "<proTxHash>" \
  "<newOperatorPubKey>" \
  "<newVotingAddress>" \
  "<newPayoutAddress>"
```

- Pass `""` (empty string) for any field you want to keep unchanged.
- The wallet running `protx update_registrar` must hold the **`ownerAddress`** private key (and a small amount of transparent FIRO for the transaction fee).
- If you change `operatorPubKey`, the new operator must subsequently call `protx update_service` with the new server's `ipAndPort` and new BLS secret key so the masternode exits the unconfigured/PoSe-banned state and resumes earning rewards.

## Revoke an operator key (`protx revoke`)

If an operator's server is compromised or an operator stops hosting a masternode, the **operator** can immediately disable the compromised BLS key on-chain using `protx revoke` (`ProUpRevTx`), passing the BLS secret and reason code via `-stdin`:

```bash
firo-cli -stdin protx revoke "<proTxHash>"
```

Enter `<operatorBlsSecret>` on the first line and the reason code (for example, `1`) on the second line, then press `Ctrl+D`.

Standard revocation `reason` codes:

| Code | Meaning |
| --- | --- |
| `0` | Not specified |
| `1` | Termination of service |
| `2` | Compromised keys |
| `3` | Change of keys |

`protx revoke` clears the operator key and service IP/port and places the masternode into a **PoSe-banned** state so the old server can no longer sign quorum messages. The 1,000 FIRO collateral remains untouched. To bring the masternode back online, the owner assigns a fresh BLS public key via `protx update_registrar`, and the new operator activates the server via `protx update_service`.

## Next steps

- [Masternodes overview](index.md) — reward math, LLMQ duties, and PoSe scoring rules.
- [Run a masternode](run-a-masternode.md) — server setup, `firo.conf`, and `evoznode status` checks.
- [Cold storage and security](../security/cold-storage.md) — hardware wallet practices and seed backups.
- [Electrum-FIRO guide](../wallets/electrum-firo.md) — using Trezor and Ledger with transparent FIRO addresses.

*[BLS]: Boneh–Lynn–Shacham
*[CLI]: command-line interface
*[JSON]: JavaScript Object Notation
*[LLMQ]: Long-Living Masternode Quorum
*[P2PKH]: pay-to-public-key-hash
*[PoSe]: Proof of Service
*[UTXO]: unspent transaction output
*[VPS]: virtual private server
