---
description: Compare Firo's five programmatic interfaces — firod JSON-RPC, REST, ZeroMQ, shell notification hooks, and ElectrumX-Firo — and choose the right API for your integration.
---

# Choosing a Firo API

Firo exposes five distinct interfaces depending on whether an application runs alongside a full node (`firod`) or connects as a light client over the network. Choosing the right interface upfront avoids unnecessary polling, excessive bandwidth, or accidental exposure of wallet controls.

!!! info "Applies to"
    Verified against **Firo Core `v0.14.18.2`** (`firoorg/firo`) and **ElectrumX-Firo `v1.19.0`** (`firoorg/electrumx-firo`). Checked December 2026.

!!! abstract "In short"
    - Use **`firod` JSON-RPC** for full node control, wallet management, Spark minting/spending, Evo/masternode commands, and exchange or merchant backends.
    - Add **`firod` ZMQ** or **shell hooks** (`-blocknotify`, `-walletnotify`, `-instantsendnotify`) when you need push notifications instead of polling.
    - Use **`firod` REST** (`-rest=1`) for high-throughput, read-only, unauthenticated access to raw blocks, headers, transactions, mempool state, and UTXOs.
    - Use **ElectrumX-Firo** (`tcp`, `ssl`, or `wss`) for mobile, desktop, and browser light wallets that query scripthashes and Spark anonymity sets without running a full node.

<div class="grid cards" markdown>

-   **[Your first RPC call](first-rpc-call.md)**

    ---

    Hands-on regtest walkthrough making `firod` JSON-RPC calls with `curl`, Python, and Node.js.

-   **[firod JSON-RPC reference](firod-json-rpc.md)**

    ---

    Complete categorized command reference for `firod` `v0.14.18.2`, including Spark, Spark Names, Exchange addresses, Evo, and quorums.

-   **[REST, ZeroMQ, and hooks](rest-and-zmq.md)**

    ---

    Read-only `/rest/` endpoints, the four ZMQ publish topics, and `-blocknotify` / `-walletnotify` / `-instantsendnotify` callbacks.

-   **[ElectrumX-Firo protocol](electrumx-protocol.md)**

    ---

    Electrum 1.4.2+ JSON-RPC over TCP, SSL, and WSS, including all 11 `spark.*` light-wallet extensions and Evo methods.

</div>

## Interface comparison

| Interface | Transport & default ports | Auth | Read / Write | Wallet & Spark ops | Best suited for |
| --- | --- | --- | --- | --- | --- |
| **`firod` JSON-RPC** | Plain HTTP (`POST /`) — `8888` mainnet, `18888` testnet, `38888` devnet, `28888` regtest | HTTP Basic (`.cookie`, `-rpcauth`, or `-rpcuser`/`-rpcpassword`) | Read & Write | Full wallet, Spark mint/spend, Spark Names, Exchange addresses, Evo/LLMQ, mining | Exchanges, merchant gateways (such as BTCPay Server), mining pools, backend services, CLI automation |
| **`firod` REST** (`-rest=1`) | Plain HTTP (`GET` / `POST /rest/...`) on the RPC port | None (unauthenticated) | Read-only | None (chain, blocks, headers, txs, mempool, UTXOs only) | Block explorers, indexers, read-only caches, binary block/header streaming |
| **`firod` ZeroMQ** (`WITH_ZMQ=ON`) | ZMQ `PUB`/`SUB` (`tcp://` or `ipc://`, user-configured ports) | None (network-isolated) | Push-only | None (4 topics: `hashblock`, `hashtx`, `rawblock`, `rawtx`) | Event-driven indexers, real-time mempool/block pipelines |
| **Shell hooks** | Subprocess command (`-blocknotify`, `-walletnotify`, `-instantsendnotify`) | Local OS user | Push-only | `-walletnotify` distinguishes `spark` vs `regular`; `-instantsendnotify` fires on InstantSend locks | Lightweight payment processors, webhook triggers, BTCPay Server notifications |
| **ElectrumX-Firo** | JSON-RPC over TCP (`50001`), SSL (`50002`), or WSS (`50004`) | None (public or private server) | Read + raw tx broadcast | Client-side signing; 11 `spark.*` cover-set, tag, mempool, and Spark Name methods | Mobile, desktop, and browser light wallets (Campfire, Campfire PWA, Electrum-FIRO) |

## Choosing the right combination

Most production integrations combine two interfaces rather than relying on one:

- **Exchanges and custodians**: Run a dedicated `firod` node with **JSON-RPC** for deposit detection (`listtransactions` / `listsinceblock`, `getnewexchangeaddress`) and withdrawals, paired with **ZMQ** (`hashblock`, `hashtx`) or **`-blocknotify`/`-walletnotify`** to trigger immediate reconciliation instead of tight polling loops. See [Integrate an exchange](../integrate/exchange.md).
- **Merchant checkout and payment gateways**: Follow the architecture used by the BTCPay Server Firo plugin — call `firod` **JSON-RPC** directly (`getnewsparkaddress`, `gettransaction`, `getrawtransaction` checking `instantlock` and `chainlock`) and wire **`-blocknotify`**, **`-walletnotify`**, and **`-instantsendnotify`** to wake the invoice watcher. See [Merchant integration with BTCPay Server](../integrate/merchants-btcpay.md).
- **Light wallets (mobile, desktop, browser)**: Connect to **ElectrumX-Firo** over `ssl://:50002` (native apps) or `wss://:50004` (browser PWAs) for scripthash history and `spark.*` anonymity-set sectors, and run [`libsparkmobile`](../libraries/libsparkmobile.md) or [`firo-rs`](../libraries/firo-rs.md) locally to identify coins and construct proofs. See [Wallet integration guide](../integrate/wallet-support.md).
- **Block explorers and chain analytics**: Enable `-txindex=1` (on by default), `-addressindex=1`, `-spentindex=1`, and `-rest=1` on `firod`, stream new blocks via **ZMQ** `rawblock`/`hashblock`, and fetch historical data over **REST** or **JSON-RPC**.

## Security rules for `firod` HTTP and ZMQ

!!! danger "Plain HTTP only — never expose `firod` RPC, REST, or ZMQ to the public internet"
    `firod` `v0.14.18.2` serves JSON-RPC and REST strictly over **plain HTTP**. TLS on the RPC port (`-rpcssl`) was removed and causes `firod` to exit with an error at startup. HTTP Basic credentials, wallet passphrases (`walletpassphrase`), private keys (`dumpprivkey`), and Spark view keys (`dumpsparkviewkey`) travel in cleartext if sent across an untrusted network.

    Follow these rules on every deployment:

    1. **Bind to loopback only** (`rpcbind=127.0.0.1` and `rpcallowip=127.0.0.1`). Both are the safe defaults when `-rpcallowip` is omitted.
    2. **Tunnel remote administration** over SSH port forwarding (`ssh -L 8888:127.0.0.1:8888 user@node`) or a private authenticated VPN (such as WireGuard).
    3. **Never combine `-rest=1` with a publicly reachable `rpcbind`**. REST endpoints require no authentication and can be abused to exhaust CPU and memory (especially `/rest/mempool/contents.json` and `/rest/block/`).
    4. **Bind ZMQ sockets to `127.0.0.1` or `ipc://`**. ZeroMQ `PUB` sockets in `firod` do not use CurveZMQ authentication or encryption.

## Next steps

- Follow [Your first RPC call](first-rpc-call.md) to boot a local regtest node and run your first Spark and Evo calls.
- Browse the complete [`firod` JSON-RPC reference](firod-json-rpc.md).
- Set up push events with [REST, ZeroMQ, and notification hooks](rest-and-zmq.md).
- Build a light client against the [ElectrumX-Firo protocol](electrumx-protocol.md).

*[RPC]: remote procedure call
*[REST]: representational state transfer
*[ZMQ]: ZeroMQ
*[UTXO]: unspent transaction output
*[WSS]: WebSocket Secure
*[PWA]: progressive web app
*[LLMQ]: long-living masternode quorum
*[VPN]: virtual private network
