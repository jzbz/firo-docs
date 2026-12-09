---
description: Protocol specification for ElectrumX-Firo v1.19.0 — TCP, SSL, and WSS transports, standard Electrum 1.4.2+ methods, all 11 spark.* light-wallet extensions, Evo/masternode calls, and sector-paginated Spark sync.
---

# ElectrumX-Firo protocol

**ElectrumX-Firo (`v1.19.0`)** (`firoorg/electrumx-firo`) is the indexing server powering Firo light wallets, including **Campfire** (native mobile/desktop), **Campfire PWA** (browser WebAssembly), and **Electrum-FIRO** (transparent desktop client). It implements the standard Electrum protocol (`1.4`–`1.6.0`) alongside Firo-specific Spark, Spark Name, and Evolution masternode extensions.

!!! info "Applies to"
    Verified against **ElectrumX-Firo `v1.19.0`** (`src/electrumx/server/session.py`, `src/electrumx/lib/coins.py`, `src/electrumx/server/env.py`) backed by **Firo Core `v0.14.18.2`**. Checked December 2026.

## Transports and standard ports

ElectrumX-Firo serves newline-delimited JSON-RPC (`\n`-framed on TCP/SSL, message-framed on WebSockets) via `aiorpcx`:

| Protocol | Default port | Transport | Primary clients |
| --- | --- | --- | --- |
| `tcp` | `50001` | Plaintext TCP (`PaddedRSTransport`) | Local/Tor connections, debugging |
| `ssl` | `50002` | TLS-encrypted TCP (`PaddedRSTransport`) | Campfire native apps, Electrum-FIRO |
| `wss` | `50004` | TLS-encrypted WebSocket (`serve_ws`) | Browser clients such as **Campfire PWA** (`wss://host:50004`) |
| `rpc` | `127.0.0.1:8000` | Local admin JSON-RPC (`LocalRPC`) | Operator management (`electrumx_rpc`) only |

### Session handshake and limits

Every client session should negotiate protocol version first with `server.version`:

```json
{"jsonrpc": "2.0", "id": 1, "method": "server.version", "params": ["my-firo-wallet 1.0", "1.4.2"]}
```

Reply:

```json
{"jsonrpc": "2.0", "id": 1, "result": ["ElectrumX 1.19.0", "1.4.2"]}
```

- `PROTOCOL_MIN = (1, 4)` and `PROTOCOL_MAX = (1, 6, 0)`. Negotiating `1.4.2` enables `blockchain.scripthash.unsubscribe`; negotiating `1.6` replaces `blockchain.relayfee` with `mempool.get_info` and adds `blockchain.transaction.broadcast_package`.
- `server.version` may be sent **only once** per connection.
- Idle connections are closed after `SESSION_TIMEOUT` (default 10 minutes); send `server.ping` periodically to keep subscriptions alive.
- Firo block headers are **variable-length** (`STATIC_BLOCK_HEADERS = False`): `80` bytes for Legacy blocks, `180` bytes for MTP blocks (`nVersion & 0x1000`), and `120` bytes for FiroPoW/ProgPoW blocks (`nTime >= PROGPOW_START_TIME`, `1635228000` on mainnet).

---

## Standard Electrum methods

All standard `ElectrumX` handlers are available on `FiroElectrumX`:

| Namespace | Methods |
| --- | --- |
| `server.*` | `server.version`, `server.banner`, `server.donation_address`, `server.features`, `server.peers.subscribe`, `server.add_peer`, `server.ping` |
| `blockchain.headers.*` | `blockchain.headers.subscribe` (returns `{hex, height}` and pushes notifications on new blocks) |
| `blockchain.block.*` | `blockchain.block.header(height, cp_height=0)`, `blockchain.block.headers(start_height, count, cp_height=0)`, `blockchain.block.txids(height)` |
| `blockchain.scripthash.*` | `get_balance`, `get_history`, `get_mempool`, `listunspent`, `subscribe`, `unsubscribe` (`>= 1.4.2`) |
| `blockchain.transaction.*` | `broadcast(raw_tx)`, `get(tx_hash, verbose=False)`, `get_merkle(tx_hash, height)`, `id_from_pos(height, tx_pos, merkle=False)`, `broadcast_package` (`>= 1.6`) |
| Fees & mempool | `blockchain.estimatefee(number, mode=None)`, `blockchain.relayfee` (`< 1.6`), `mempool.get_fee_histogram()`, `mempool.get_info()` (`>= 1.6`) |

!!! tip "Scripthash encoding"
    Standard Electrum scripthashes are the **byte-reversed** `SHA-256` digest of the output `scriptPubKey` (hex-encoded). This works identically for Firo transparent P2PKH, P2SH, and 26-byte Exchange (`OP_EXCHANGEADDR + P2PKH`) scripts. Spark outputs (`OP_SPARKMINT` / `OP_SPARKSMINT`) are not indexed by scripthash — light wallets sync them via the `spark.*` methods below.

---

## Spark extensions (11 methods)

`FiroElectrumX` exposes **11** `spark.*` JSON-RPC methods that proxy directly to the backing `firod` node (which must be started with `-mobile=1` and `-txindex=1`).

| Method | Parameters | Returns | Purpose |
| --- | --- | --- | --- |
| `spark.getsparklatestcoinid` | *(none)* | `int` | Highest active Spark anonymity-set group ID (`coinGroupId`). |
| `spark.getsparkanonymityset` | `[coinGroupId, startBlockHash]` | `{"blockHash": str, "setHash": str, "mints": [[coin_b64, txhash_b64], ...]}` | Full cover set (if `startBlockHash == ""`) or incremental mints added after `startBlockHash`. |
| `spark.getsparkanonymitysetmeta` | `[coinGroupId]` | `{"blockHash": str, "setHash": str, "size": int}` | Metadata snapshot for `coinGroupId` (latest block hash, 32-byte set hash, and total coin count) used to plan paginated sector fetches. Requires `firod -mobile=1`. |
| `spark.getsparkanonymitysetsector` | `[coinGroupId, latestBlock, startIndex, endIndex]` | `{"mints": [[coin_b64, txhash_b64], ...]}` | Fetches a bounded slice `[startIndex, endIndex)` of a cover set pinned to `latestBlock` (**Base64-encoded** hash from `getsparkanonymitysetmeta`). Prevents oversized responses on large sets (up to 32,000 coins). Requires `firod -mobile=1`. |
| `spark.getsparkmintmetadata` | `[{"coinHashes": ["<hex>", ...]}]` | `{"metadata": [...]}` | Returns `(nHeight, coinGroupId)` for each requested Spark coin hash. |
| `spark.getusedcoinstags` | `[startNumber]` | `{"tags": ["<b64-34B-point>", ...]}` | Incremental list of spent Spark linking tags (`GroupElement`s) starting after index `startNumber`. |
| `spark.getusedcoinstagstxhashes` | `[startNumber]` | `{"tags": [[tag_b64, txid_b64], ...]}` | Same as `getusedcoinstags`, paired with the spending transaction hash for each tag. Requires `firod -mobile=1`. |
| `spark.getmempoolsparktxids` | *(none)* | `["<b64-txid>", ...]` | Base64-encoded txids of all unconfirmed Spark mint/spend transactions currently in the daemon's mempool. |
| `spark.getmempoolsparktxs` | `[{"txids": ["<hex-or-b64>", ...]}]` | `{txid: {"lTags": ... , "serial_context": ..., "coins": [...]}}` | Unconfirmed Spark metadata per txid (`lTags` is an array of linking tags or `"MintTX"` for mints, plus `serial_context` and serialized output `coins`). |
| `spark.getsparknames` | *(none)* | `[{"name": str, "address": str, ...}, ...]` | All currently active on-chain Spark Names. |
| `spark.getsparknamedata` | `[sparkname]` | `{"address": str, "validUntil": int, "additionalInfo": str}` | Resolves a single Spark Name to its Spark address, expiry height, and metadata. |

!!! warning "Parameter stringification quirk on `firod` mobile RPCs"
    Inside `firod` (`src/rpc/misc.cpp`), several mobile handlers parse integer arguments with `std::stol(request.params[i].get_str())` — expecting **stringified integers** (such as `"1"`, `"0"`, `"1000"`) rather than JSON numbers — and `getsparkanonymitysetsector` expects `latestBlock` in **Base64** (matching the `blockHash` format returned by `getsparkanonymitysetmeta`). Always pass `coinGroupId`, `startIndex`, `endIndex`, and `startNumber` as strings to avoid type-conversion errors.

!!! note "Legacy `lelantus.*` methods are disabled"
    `FiroElectrumX` still lists four legacy routes (`lelantus.getanonymityset`, `lelantus.getmintmetadata`, `lelantus.getusedcoinserials`, `lelantus.getlatestcoinid`), but `firod` `v0.14.18.2` removed Lelantus and returns a permanent RPC error for all four. New clients should use only `spark.*`.

---

## Evolution, masternode, and Firo chain extensions

`FiroElectrumX` inherits from `DashElectrumX` and adds three Firo-specific chain helpers:

### Firo chain helpers

| Method | Parameters | Returns | Purpose |
| --- | --- | --- | --- |
| `blockchain.block.height` | `[block_hash]` | `int` | Returns the main-chain height for a 64-hex `block_hash`; raises `BAD_REQUEST` if the block is orphaned (`confirmations == -1`). |
| `blockchain.getfeerate` | *(none)* | `{"rate": int}` | Returns `firod`'s `minRelayTxFee` in satoshis per kB. |
| `blockchain.checkifmncollateral` | `[txid, index]` | `bool` | Returns `true` if `(txid, index)` is a registered deterministic masternode collateral output (used by wallets like Campfire to avoid accidentally spending collateral). |

### Evolution & masternode methods

| Method | Parameters | Returns | Purpose |
| --- | --- | --- | --- |
| `protx.diff` | `[base_height, height]` | `protx diff` JSON | Deterministic masternode list diff and Merkle proof between `1 <= base_height <= height <= db_height`. |
| `protx.info` | `[protx_hash]` | `protx info` JSON | Detailed state for a single deterministic masternode (server strips the local `wallet` key before returning). |
| `masternode.list` | `[payees]` | `list[dict]` | Cached masternode list with payment queue position (`paymentposition`, `inselection`, `balance`); pass `[]` for all or a list of payout addresses to filter. |
| `masternode.subscribe` | `[collateral]` | status string or `null` | Subscribe to status updates for a masternode collateral outpoint. |
| `masternode.announce.broadcast` | `[signmnb]` | daemon relay result | Legacy masternode broadcast passthrough. |

---

## Sector-paginated light-wallet Spark sync

Cover sets hold up to `32,000` coins (with `8,000`-coin rollover overlap between groups). Fetching an entire group in one `spark.getsparkanonymityset` call can exceed response limits or time out on mobile networks. Modern light wallets (such as Campfire and Campfire PWA) use sector pagination pinned to a consistent `blockHash`:

```mermaid
sequenceDiagram
    participant W as "Light Wallet (libsparkmobile)"
    participant E as "ElectrumX-Firo (SSL / WSS)"
    participant F as "firod (-mobile=1)"

    W->>E: "server.version(client, 1.4.2)"
    E-->>W: "[ElectrumX 1.19.0, 1.4.2]"
    W->>E: "spark.getsparklatestcoinid()"
    E->>F: "getsparklatestcoinid"
    F-->>W: "latestGroupId (e.g. 5)"

    loop "For each coinGroupId 1..latestGroupId"
        W->>E: "spark.getsparkanonymitysetmeta(groupId)"
        E->>F: "getsparkanonymitysetmeta"
        F-->>W: "{blockHash, setHash, size}"

        loop "Paginate startIndex..size in sectors (e.g. 500-1000)"
            W->>E: "spark.getsparkanonymitysetsector(groupId, blockHash, start, end)"
            E->>F: "getsparkanonymitysetsector"
            F-->>W: "{mints: [[coin, txhash], ...]}"
            W->>W: "identifyCoin(coin, incomingViewKey)"
        end
    end

    W->>E: "spark.getusedcoinstagstxhashes(lastTagIndex)"
    E->>F: "getusedcoinstagstxhashes"
    F-->>W: "{tags: [[lTag, spendTxid], ...]}"
    W->>W: "Match GetLTagHash(lTag) against owned coins"

    W->>E: "spark.getmempoolsparktxids() + getmempoolsparktxs()"
    E-->>W: "Pending incoming coins & spent tags"
```

### Handling reorgs and group growth

- **Consistent sector pinning**: Passing the `blockHash` returned by `spark.getsparkanonymitysetmeta` to every `spark.getsparkanonymitysetsector` call ensures sector boundaries do not shift mid-sync if new blocks arrive.
- **Incremental catch-up**: Once a group is synced up to `lastBlockHash`, future polls can either call `spark.getsparkanonymityset(groupId, lastBlockHash)` for small deltas or compare `meta.size` against the local count and fetch only the trailing sector `[localCount, meta.size)`.
- **Spend construction**: Store the latest `setHash` and `blockHash` per `coinGroupId` alongside the ordered `spark::Coin` vector — `libsparkmobile`'s `createSparkSpendTransaction` and `firo-rs`'s wallet require them to build valid Spark V2 cover-set proofs.

## Next steps

- Run your own server with the [ElectrumX-Firo operator guide](../operate/electrumx-server.md).
- Pair ElectrumX-Firo with [`libsparkmobile`](../libraries/libsparkmobile.md) or [`firo-rs`](../libraries/firo-rs.md) to build a light wallet.
- Follow the end-to-end [Wallet integration guide](../integrate/wallet-support.md).

*[RPC]: remote procedure call
*[TLS]: Transport Layer Security
*[WSS]: WebSocket Secure
*[PWA]: progressive web app
*[MTP]: Merkle Tree Proof
*[UTXO]: unspent transaction output
