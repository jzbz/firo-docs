---
description: Accepting FIRO payments in BTCPay Server using btcpayserver-firo-plugin v1.0.0 with Spark addresses, direct firod JSON-RPC, InstantSend/ChainLock settlement, and daemon callbacks.
---

# Merchants and BTCPay Server

!!! info "Applies to"
    `btcpayserver-firo-plugin` `v1.0.0`, `BTCPayServer >= 2.1.0`, `.NET 10.0` SDK, and Firo Core `v0.14.18.2` (Checked December 2026).

!!! abstract "In short"
    `btcpayserver-firo-plugin` connects BTCPay Server directly to `firod` over JSON-RPC—with **no NBXplorer** for FIRO—generates a fresh Spark address (`sm1...`) per invoice, and settles payments immediately on InstantSend 0-conf or ChainLock 1-conf.

## Requirements

- **BTCPay Server**: `>= 2.1.0` (enforced in `FiroPlugin.cs`).
- **Firo Core (`firod`)**: `v0.14.18.2` (or newer) with wallet enabled (no `-disablewallet`), synced to the target network, and HTTP JSON-RPC enabled (`server=1`).
- **Build toolchain (if building from source)**: `.NET 10.0` SDK (`global.json` pins `10.0.100`, and `BTCPayServer.Plugins.Firo.csproj` targets `net10.0`).

!!! warning "Upstream README version discrepancy"
    The upstream `btcpayserver-firo-plugin` `README.md` still lists `.NET 8.0 SDK` under Requirements and mentions `getallsparkaddresses` / `estimatesmartfee`. The actual `v1.0.0` source code targets `.NET 10.0` (`net10.0` in `BTCPayServer.Plugins.Firo.csproj`) and calls `getsparkcoinaddr` and `estimatefee` instead. Follow the verified configuration and RPC list on this page.

## Architecture

Unlike Bitcoin and Litecoin in BTCPay Server, FIRO does **not** use NBXplorer. Because Spark outputs are encrypted and require the wallet's incoming viewing key to detect and resolve receiving addresses, the plugin follows the architecture of the Monero BTCPay plugin and talks directly to `firod`'s JSON-RPC server:

```mermaid
flowchart LR
    C["Customer wallet"] -->|"Spark mint or Spark spend (sm1...)"| F["firod (wallet + Spark)"]
    F -->|"blocknotify / walletnotify (HTTP GET)"| B["BTCPay Server + Firo Plugin"]
    B -->|"JSON-RPC (plain HTTP, loopback/private net)"| F
```

- **Per-invoice Spark addresses**: Every activated invoice calls `getnewsparkaddress` to reserve a unique Spark address (`sm1...` on mainnet, `st1...` on testnet). Customers can pay that address from either a Spark balance (Spark-to-Spark spend) or a transparent balance (transparent-to-Spark mint).
- **Partial and multi-tx tracking**: Each payment is keyed by `{txid}#{sparkAddress}`, allowing multiple transactions to fund a single invoice cleanly.
- **Payment URI & explorer links**: Checkout QR codes use the `firo:` URI scheme; transaction links point to `https://explorer.firo.org/tx/{0}` on mainnet and `https://testexplorer.firo.org/tx/{0}` on non-mainnet networks.
- **Default rate rule**: `FIRO_X = FIRO_BTC * BTC_X` with `FIRO_BTC = binance(FIRO_BTC)` (overridable in BTCPay Server store rate settings).

## Environment variables

Configure BTCPay Server with the Firo daemon connection variables read by `FiroPlugin.ConfigureFiroLikeConfiguration`:

| Variable | Required | Description |
| --- | --- | --- |
| `BTCPAY_FIRO_DAEMON_URI` | Yes | `firod` JSON-RPC URL, e.g. `http://127.0.0.1:8888` (or internal Docker service URL `http://firod:8888`). If unset, FIRO is disabled at startup. |
| `BTCPAY_FIRO_DAEMON_USERNAME` | Recommended | HTTP Basic Auth username matching `rpcuser` or `rpcauth` in `firo.conf`. |
| `BTCPAY_FIRO_DAEMON_PASSWORD` | Recommended | HTTP Basic Auth password matching `rpcpassword` or `rpcauth`. |

!!! danger "Keep `firod` RPC off the public internet"
    `firod` serves JSON-RPC over plain HTTP (`-rpcssl` is removed). Bind `firod` to `127.0.0.1` or an isolated private container/VPN network reachable only by BTCPay Server.

## `firo.conf` configuration and callbacks

Configure `firod` with RPC credentials and HTTP notification callbacks to `FiroLikeDaemonCallbackController`:

```ini
server=1
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
rpcport=8888
rpcauth=btcpay:<salt>$<hmac_sha256_hash>

# Real-time block and wallet callbacks into BTCPay Server
blocknotify=curl -fsS --connect-timeout 5 --max-time 15 "http://127.0.0.1:23000/FiroLikeDaemonCallback/block?hash=%s&cryptoCode=FIRO"
walletnotify=curl -fsS --connect-timeout 5 --max-time 15 "http://127.0.0.1:23000/FiroLikeDaemonCallback/tx?hash=%s&cryptoCode=FIRO"
```

!!! tip "Quote the callback URL"
    `firod` runs `blocknotify` and `walletnotify` through the system shell (`/bin/sh -c`). Always wrap the URL in double quotes so `&cryptoCode=FIRO` is not interpreted as a shell background operator.

Replace `http://127.0.0.1:23000` with the internal base URL where BTCPay Server listens (for example `http://btcpayserver:49392` inside a Docker Compose network). Both endpoints accept HTTP `GET`:

- `GET /FiroLikeDaemonCallback/block?hash=<blockhash>&cryptoCode=FIRO`
- `GET /FiroLikeDaemonCallback/tx?hash=<txid>&cryptoCode=FIRO`

Both publish a `FiroEvent` that triggers `FiroListener` to refresh all monitored FIRO invoices. `FiroLikeSummaryUpdaterHostedService` also polls daemon health every 60 seconds while available (every 10 seconds while syncing or unreachable).

## Settlement rules (`FiroListener.cs`)

`FiroListener.IsSettled` and `ConfirmationsRequired` evaluate Firo's lock state before falling back to BTCPay Server's confirmation threshold:

| Transaction state | Required confirmations | Payment status | Lock status label |
| --- | --- | --- | --- |
| `instantlock == true` and `confirmations == 0` | `0` | **Settled** immediately | `InstantSend Locked` |
| `chainlock == true` and `confirmations >= 1` | `1` | **Settled** | `ChainLocked` |
| Unlocked, store custom `InvoiceSettledConfirmationThreshold` set | Custom value (`v`) | Settled when `confirmations >= v` | `Confirmed` / `Unconfirmed` |
| Unlocked, `SpeedPolicy.HighSpeed` | `0` | Settled at `0` confs | `Unconfirmed` |
| Unlocked, `SpeedPolicy.MediumSpeed` | `1` | Settled at `1` conf | `Confirmed` |
| Unlocked, `SpeedPolicy.LowMediumSpeed` | `2` | Settled at `2` confs | `Confirmed` |
| Unlocked, `SpeedPolicy.LowSpeed` (or default) | `6` | Settled at `6` confs | `Confirmed` |

!!! note "Daemon availability gate"
    `firod` does not expose Bitcoin Core's `initialblockdownload` boolean. `FiroRpcProvider` marks FIRO available only when `getblockchaininfo` reports `verificationprogress > 0.999` AND `blocks >= headers - 1`, and `getwalletinfo` succeeds.

## Exact `firod` JSON-RPC methods used

Verified directly from `FiroLikePaymentMethodHandler.cs`, `FiroListener.cs`, and `FiroRpcProvider.cs`:

| RPC method | Arguments | Where called | Purpose |
| --- | --- | --- | --- |
| `getnewsparkaddress` | *(none)* | `FiroLikePaymentMethodHandler` | Reserves a fresh Spark address for each invoice (parses the 1-element JSON array returned by `firod`). |
| `estimatefee` | `[2]` | `FiroLikePaymentMethodHandler` | Fetches the 2-block fee rate per kB for checkout display (falls back to `0.00001` FIRO/kB if `<= 0`). |
| `listsparkmints` | `[true]` | `FiroListener` | Lists all Spark mints in the wallet (including spent mints) to discover candidate txids. |
| `getsparkcoinaddr` | `[txid]` | `FiroListener` | Resolves receiving Spark address(es) and amount(s) for each mint txid so outputs match tracked invoice destinations. |
| `gettransaction` | `[txid]` | `FiroListener` | Retrieves `confirmations`, `instantlock`, `chainlock`, and `blockheight` for each matched transaction. |
| `getblockchaininfo` | *(none)* | `FiroRpcProvider` | Checks `blocks`, `headers`, and `verificationprogress` for sync status. |
| `getnetworkinfo` | *(none)* | `FiroRpcProvider` | Reads daemon `subversion` string for the BTCPay sync summary dashboard. |
| `getwalletinfo` | *(none)* | `FiroRpcProvider` | Confirms the `firod` wallet is loaded and accessible. |

## Building from source

```bash
git clone https://github.com/firoorg/btcpayserver-firo-plugin.git
cd btcpayserver-firo-plugin
git submodule update --init --recursive
dotnet build -c Release
```

Ensure `.NET 10.0` SDK (`dotnet --version` >= `10.0.100`) is installed.

## Next steps

- [Production node operations](../operate/production-node.md)
- [JSON-RPC API reference](../api/firod-json-rpc.md)
- [Firo Core configuration reference](../reference/firod-config.md)
- [How Spark privacy works](../../user/privacy/index.md)

*[HTTP]: Hypertext Transfer Protocol
*[QR]: Quick Response
*[RPC]: remote procedure call
*[SDK]: Software Development Kit
*[URI]: Uniform Resource Identifier
*[VPN]: Virtual Private Network
