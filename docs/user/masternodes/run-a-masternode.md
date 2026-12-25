---
description: "Complete walkthrough for setting up a self-hosted Firo masternode on Linux: server requirements, firo.conf flags, BLS key generation, ProRegTx registration, verification, and PoSe revival."
---

# Run a masternode

This guide walks through deploying a self-hosted Firo masternode on a Linux server while keeping the **1,000 FIRO** collateral in a separate controller wallet.

!!! info "Applies to"
    Verified against **Firo Core `v0.14.18.2`** on Linux x86-64 (Checked December 2026).

## Before starting: architecture and requirements

A safe masternode setup splits responsibilities across two machines:

1. **Masternode server (hot VPS or dedicated Linux host):** Runs `firod` 24/7 with `znode=1` and the **operator BLS secret key** only. It holds **zero FIRO** and does not need a wallet with funds.
2. **Controller wallet (local Firo Core, hardware wallet, or Campfire):** Holds the **1,000 FIRO** collateral UTXO and the **owner** key, and submits the `ProRegTx` registration transaction.

### Server requirements

| Requirement | Specification |
| --- | --- |
| **Network address** | Routable **static IPv4** address (mainnet masternodes require public IPv4) |
| **Open firewall port** | TCP **`8168`** open inbound and outbound (`18168` on testnet) |
| **Indexing** | `txindex=1` required (enabled by default in `firod`; **never** enable `-prune`) |
| **Connections** | `listen=1` and `maxconnections >= 125` (enforced automatically when `znode=1`) |
| **Storage & RAM** | SSD storage for the full blockchain + `txindex`, at least 4 GB RAM (8 GB recommended for smooth LLMQ operation), 2+ vCPUs |
| **Time sync** | NTP enabled (`systemd-timesyncd` or `chrony`) so block and quorum timestamps stay accurate |

!!! note "Dandelion++ is disabled on masternodes"
    Setting `znode=1` automatically forces `dandelion=0`, `listen=1`, and at least `125` peer connections. Do not use a masternode server to originate private personal Spark transactions; see [Privacy practices](../privacy/privacy-practices.md).

## Step 1 — Install and verify `firod` on the server

1. Download the official Linux x86-64 release archive of **Firo Core `v0.14.18.2`** and its `SHA256SUMS` + GPG signature from [firoorg/firo releases](https://github.com/firoorg/firo/releases).
2. Verify the download checksum and GPG signature against `reuben@firo.org` (`0186 454D 63E8 3D85 EF91  DE4E 1290 A1D0 FA7E E109`). See [Verify downloads](../security/verify-downloads.md) for the exact verification commands.
3. Extract `firod` and `firo-cli` onto the server (for example under `/usr/local/bin/`) and run `firod` under a dedicated non-root system user.
4. Open port `8168/tcp` in the server firewall (for example `ufw allow 8168/tcp`) and any cloud provider security group. Do **not** expose RPC port `8888` to the public internet.

!!! tip "Alternative automated installer"
    Operators who prefer a guided Linux installer can review the open-source one-command node installer at [firo.one](https://firo.one/). Always inspect installer scripts before running them on a server.

## Step 2 — Generate a BLS operator key pair

On either the controller machine or the server (once `firod` is running briefly, or locally with Firo Core), generate a fresh BLS12-381 operator key pair:

```bash
firo-cli bls generate
```

Example output:

```json
{
  "secret": "3a9f...64_hex_chars_operator_secret...",
  "public": "9374...96_hex_chars_operator_public..."
}
```

- **`secret`** (32 bytes / 64 hex chars): Goes into the masternode server's `firo.conf` as `znodeblsprivkey`. Also keep a secure backup in case you later need `protx update_service` or `protx revoke`.
- **`public`** (48 bytes / 96 hex chars): Passed into `protx register` as `operatorPubKey`.

## Step 3 — Configure `firo.conf` on the masternode server

Create `~/.firo/firo.conf` on the server (using the dedicated service user's home directory, or pass `-datadir=/path/to/data`):

```ini
server=1
daemon=1
txindex=1
listen=1
externalip=203.0.113.10
znode=1
znodeblsprivkey=3a9f...64_hex_chars_operator_secret...
```

Replace `203.0.113.10` with the server's real static public IPv4 address and paste the exact BLS `secret` from Step 2.

!!! warning "Use `znode=1` and `znodeblsprivkey`, not Dash flag names"
    Firo Core uses **`znode=1`** and **`znodeblsprivkey=<hex>`**. Flags from other Evo/Dash guides such as `masternode=1` or `masternodeblsprivkey` are not valid in Firo Core.

Start the daemon and wait for it to finish syncing the blockchain completely:

```bash
firod
firo-cli getblockchaininfo
```

Wait until `blocks` matches `headers` and `verificationprogress` is near `1` before proceeding to registration.

## Step 4 — Prepare collateral and addresses on the controller wallet

On your **controller wallet** (a synced Firo Core node holding at least `1,001 FIRO` in transparent funds so there is enough for the `1,000 FIRO` collateral plus registration fees):

Generate separate transparent addresses for each role:

```bash
COLLATERAL_ADDR=$(firo-cli getnewaddress "mn1-collateral")
OWNER_ADDR=$(firo-cli getnewaddress "mn1-owner")
VOTING_ADDR=$(firo-cli getnewaddress "mn1-voting")
PAYOUT_ADDR=$(firo-cli getnewaddress "mn1-payout")
```

You can register in one of two ways:

- **Option A (`protx register_fund`):** Creates the exact `1,000 FIRO` collateral output and registers the masternode in a single transaction—no need to wait 15 confirmations first.
- **Option B (`protx register`):** Uses an existing `1,000 FIRO` UTXO that already has at least **`15` confirmations**.

!!! note "Keeping collateral on a hardware wallet?"
    If the 1,000 FIRO collateral sits on a Trezor, Ledger, or offline wallet, do not use `protx register` or `protx register_fund` directly. Use the offline-signing `protx register_prepare` / `protx register_submit` flow in [Hardware wallets and hosting](hardware-and-hosting.md).

## Step 5 — Register the masternode on-chain

### Option A — Fund and register in one step (`protx register_fund`)

```bash
firo-cli protx register_fund \
  "$COLLATERAL_ADDR" \
  "203.0.113.10:8168" \
  "$OWNER_ADDR" \
  "9374...96_hex_chars_operator_public..." \
  "$VOTING_ADDR" \
  0 \
  "$PAYOUT_ADDR"
```

### Option B — Register an existing 1,000 FIRO UTXO (`protx register`)

First send **exactly `1000` FIRO** to `$COLLATERAL_ADDR`, wait for **`15` confirmations**, and inspect the transaction ID and output index (`vout`):

```bash
firo-cli sendtoaddress "$COLLATERAL_ADDR" 1000
# After 15 confirmations, locate the 1000 FIRO UTXO:
firo-cli listunspent 15 9999999 "[\"$COLLATERAL_ADDR\"]"
```

Then submit `protx register` with the exact `txid` (`collateralHash`) and `vout` (`collateralIndex`):

```bash
firo-cli protx register \
  "<collateral_txid>" \
  0 \
  "203.0.113.10:8168" \
  "$OWNER_ADDR" \
  "9374...96_hex_chars_operator_public..." \
  "$VOTING_ADDR" \
  0 \
  "$PAYOUT_ADDR"
```

Argument breakdown:

| Argument | Description |
| --- | --- |
| `collateralAddress` / `collateralHash` + `collateralIndex` | Where the 1,000 FIRO collateral UTXO lives |
| `ipAndPort` | Server public IPv4 and P2P port (`203.0.113.10:8168`) |
| `ownerAddress` | Owner ECDSA address (must differ from collateral and payout) |
| `operatorPubKey` | 96-hex-char BLS public key from `bls generate` |
| `votingAddress` | Voting ECDSA address (may match `ownerAddress`, must differ from collateral and payout) |
| `operatorReward` | Percentage `0`–`100` (e.g. `0` for self-hosted, `10` for 10% operator fee) |
| `payoutAddress` | Transparent address receiving masternode block rewards |

The command returns a **`proTxHash`** (the transaction ID of the registration). Save this hash—you will need it for status checks and maintenance.

## Step 6 — Verify the masternode is active

Wait 1–2 blocks for the `ProRegTx` to confirm, then check status on the **masternode server**:

```bash
firo-cli evoznode status
```

Look for:

- `"state": "READY"`
- `"status": "Ready"`
- `"proTxHash"` matching your registration transaction
- `"dmnState.PoSePenalty": 0` and `"dmnState.PoSeBanHeight": -1`

You can also inspect the deterministic registration from any synced node (controller or server):

```bash
firo-cli protx info "<proTxHash>"
```

Check that `state.service` shows `203.0.113.10:8168`, `state.PoSeBanHeight` is `-1`, and `confirmations` is advancing.

## Revive a PoSe-banned masternode

If your server went offline, lost sync, or had port `8168` blocked long enough to miss LLMQ DKG sessions, `evoznode status` and `protx info` will report a positive `PoSeBanHeight` instead of `-1`.

To revive the masternode:

1. **Fix the server first:** Verify `firod` is running, fully synced (`getblockchaininfo`), listening publicly on port `8168`, and configured with the matching `znodeblsprivkey`.
2. **Submit `protx update_service`:** From a synced wallet holding a small transparent balance for the transaction fee (the controller wallet or any fee-funding wallet—collateral does **not** need to be in that wallet), pass the BLS operator secret via `-stdin` so it stays out of shell history and process listings:

```bash
firo-cli -stdin protx update_service "<proTxHash>" "203.0.113.10:8168"
```

Type `<operatorBlsSecret>` on stdin, press Enter, then press `Ctrl+D`.

To also set the optional fourth and fifth arguments—`operatorPayoutAddress` (when `operatorReward > 0`) and a specific `feeSourceAddress`—enter each on its own stdin line after the operator secret before pressing `Ctrl+D`:

```text
3a9f...64_hex_chars_operator_secret...
a...operator_payout_address...
a...fee_source_address...
```

Once the `ProUpServTx` confirms on-chain, `PoSeBanHeight` resets to `-1`, `PoSePenalty` resets to `0`, and `evoznode status` returns to `READY`.

## Next steps

- [Hardware wallets and hosting](hardware-and-hosting.md) — register cold/hardware collateral, split operator fees, rotate keys, or revoke an operator.
- [Production node operations](../../dev/operate/production-node.md) — systemd unit hardening, monitoring, backups, and firewall best practices.
- [Node upgrades](../run/upgrades.md) — keep masternodes updated ahead of network hard forks so they do not get PoSe-banned.
- [`firod` configuration reference](../../dev/reference/firod-config.md) — complete list of `firo.conf` options.

*[BLS]: Boneh–Lynn–Shacham
*[DKG]: distributed key generation
*[ECDSA]: Elliptic Curve Digital Signature Algorithm
*[GPG]: GNU Privacy Guard
*[IPv4]: Internet Protocol version 4
*[LLMQ]: Long-Living Masternode Quorum
*[NTP]: Network Time Protocol
*[PoSe]: Proof of Service
*[RPC]: remote procedure call
*[SSD]: solid-state drive
*[TCP]: Transmission Control Protocol
*[UTXO]: unspent transaction output
*[VPS]: virtual private server
