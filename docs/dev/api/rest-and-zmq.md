---
description: Complete reference for firod's read-only HTTP REST interface (-rest=1), ZeroMQ push topics, and shell notification hooks (-blocknotify, -walletnotify, -instantsendnotify).
---

# REST, ZeroMQ, and notification hooks

Polling `firod` over JSON-RPC wastes CPU and adds latency. Firo Core `v0.14.18.2` provides three complementary interfaces for high-throughput read access and real-time event delivery: an unauthenticated HTTP **REST** API (`-rest=1`), **ZeroMQ** publish sockets (`WITH_ZMQ=ON`), and local **shell notification hooks**.

!!! info "Applies to"
    Verified against **Firo Core `v0.14.18.2`** (`firoorg/firo`: `src/rest.cpp`, `src/zmq/`, `src/init.cpp`, `src/wallet/wallet.cpp`, `src/llmq/quorums_instantsend.cpp`). Checked December 2026.

---

## HTTP REST interface (`-rest=1`)

The REST interface shares the HTTP server and port with JSON-RPC (`8888` mainnet, `18888` testnet, `38888` devnet, `28888` regtest), is disabled by default, and requires **no authentication**. Enable it at startup or in `firo.conf`:

```ini
rest=1
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
```

!!! warning "Never expose `-rest=1` directly to untrusted networks"
    REST requests bypass HTTP Basic auth and share `firod`'s `-rpcthreads` (`4`) and `-rpcworkqueue` (`16`) pools. Requests such as `/rest/mempool/contents.json` or repeated `/rest/block/` fetches can starve JSON-RPC calls and consume significant RAM. Keep `rpcbind` on loopback or behind a rate-limited internal proxy.

### Supported formats and MIME types

Every REST endpoint requires an explicit format suffix (`.bin`, `.hex`, or `.json`). Unsupported formats return `404 Not Found`; calls during node warmup return `503 Service Unavailable`.

| Extension | `Content-Type` | Payload |
| --- | --- | --- |
| `.bin` | `application/octet-stream` | Raw Bitcoin/Firo network serialization (`SER_NETWORK`). |
| `.hex` | `text/plain` | Lowercase hex-encoded network serialization with trailing `\n`. |
| `.json` | `application/json` | JSON object or array matching the corresponding JSON-RPC output, with trailing `\n`. |

### Endpoint reference

All seven REST endpoint families registered in `src/rest.cpp`:

| Endpoint | Formats | Notes |
| --- | --- | --- |
| `GET /rest/tx/<txhash>.<ext>` | `.bin`, `.hex`, `.json` | Returns a transaction from mempool or blockchain (`-txindex=1` is on by default in `firod`). JSON matches `getrawtransaction <txhash> 1` (includes `instantlock` and `chainlock`). |
| `GET /rest/block/<blockhash>.<ext>` | `.bin`, `.hex`, `.json` | Full block. JSON matches `getblock <blockhash> 2` (decoded transactions + block-level `chainlock`). |
| `GET /rest/block/notxdetails/<blockhash>.<ext>` | `.bin`, `.hex`, `.json` | Same `.bin`/`.hex` as `/rest/block/`, but `.json` returns only an array of `tx` hashes (matching `getblock <blockhash> 1`). |
| `GET /rest/headers/<count>/<blockhash>.<ext>` | `.bin`, `.hex`, `.json` | Returns `count` consecutive active-chain headers starting at `blockhash`. `count` must be `1`–`2000`. Note: Firo headers vary in length by PoW era (`80` B Legacy, `180` B + proof MTP, `120` B ProgPoW). |
| `GET /rest/chaininfo.json` | `.json` only | Identical to `getblockchaininfo`. |
| `GET /rest/mempool/info.json` | `.json` only | Identical to `getmempoolinfo`. |
| `GET /rest/mempool/contents.json` | `.json` only | Identical to `getrawmempool true`. Can be large during heavy mempool load. |
| `GET` or `POST /rest/getutxos[/checkmempool]/<txid>-<n>/....<ext>` | `.bin`, `.hex`, `.json` | Checks UTXO existence for up to **`15` outpoints** (`MAX_GETUTXOS_OUTPOINTS = 15`). Add `checkmempool` to include unconfirmed outputs and exclude mempool-spent inputs. For `.bin` and `.hex`, inputs may alternatively be passed in the HTTP `POST` body (never both URI and body). |

### `curl` examples

```bash
# 1. Chain summary
curl -s http://127.0.0.1:28888/rest/chaininfo.json

# 2. Fetch 5 headers starting at genesis (JSON)
GENESIS=$(firo-cli -regtest getblockhash 0)
curl -s "http://127.0.0.1:28888/rest/headers/5/${GENESIS}.json"

# 3. Fetch the chain-tip block without expanded transaction JSON
TIP=$(curl -s http://127.0.0.1:28888/rest/chaininfo.json | python3 -c 'import sys,json; print(json.load(sys.stdin)["bestblockhash"])')
curl -s "http://127.0.0.1:28888/rest/block/notxdetails/${TIP}.json"

# 4. Fetch a raw transaction as hex
curl -s "http://127.0.0.1:28888/rest/tx/<64-hex-txid>.hex"

# 5. Check mempool summary
curl -s http://127.0.0.1:28888/rest/mempool/info.json

# 6. Check two UTXOs including mempool state
curl -s "http://127.0.0.1:28888/rest/getutxos/checkmempool/<txid1>-0/<txid2>-1.json"
```

`/rest/getutxos/` JSON responses return `chainHeight`, `chaintipHash`, a `"1"`/`"0"` `bitmap` string (one bit per queried outpoint in order), and a `utxos` array (`height`, `value`, `scriptPubKey`) for each hit.

---

## ZeroMQ push notifications (`WITH_ZMQ=ON`)

ZeroMQ support is compiled into `firod` when CMake finds `libzmq` (`WITH_ZMQ=ON`, enabled by default in official release binaries). `firod` binds ZMQ `PUB` sockets and pushes events to any number of `SUB` subscribers without blocking validation.

### Available topics

`firod` `v0.14.18.2` registers **exactly four** ZMQ publish options (`src/zmq/zmqnotificationinterface.cpp`):

| Config flag | Topic frame (ASCII) | Body frame | Trigger |
| --- | --- | --- | --- |
| `-zmqpubhashblock=<addr>` | `hashblock` | 32-byte block hash in **big-endian** display order (same byte order as RPC hex). | Active chain tip changes (`UpdatedBlockTip`, skipped during initial block download). |
| `-zmqpubhashtx=<addr>` | `hashtx` | 32-byte txid in **big-endian** display order. | Every transaction synced into mempool or connected in a block (`SyncTransaction`). |
| `-zmqpubrawblock=<addr>` | `rawblock` | Full network-serialized `CBlock`. | Active chain tip changes (skipped during initial block download). |
| `-zmqpubrawtx=<addr>` | `rawtx` | Full network-serialized `CTransaction` (including `nVersion=3` special/Spark payloads). | Every transaction synced into mempool or connected in a block. |

!!! note "No Dash-style `rawtxlock` or `hashchainlock` ZMQ topics in `v0.14.18.2`"
    Unlike Dash Core, Firo Core `v0.14.18.2` does **not** expose `hashtxlock`, `rawtxlock`, `hashchainlock`, or `rawchainlock` ZMQ topics. To receive immediate InstantSend lock callbacks, use `-instantsendnotify=<cmd>` below, or query `instantlock` / `chainlock` over JSON-RPC when `hashblock` / `hashtx` arrives.

Multiple topics can share a single TCP or IPC endpoint (`firod` reuses the underlying `ZMQ_PUB` socket when addresses match):

```ini
zmqpubhashblock=tcp://127.0.0.1:28332
zmqpubhashtx=tcp://127.0.0.1:28332
zmqpubrawblock=tcp://127.0.0.1:28332
zmqpubrawtx=tcp://127.0.0.1:28332
```

### Multipart frame format

Every ZMQ message sent by `firod` consists of **three frames** (`CZMQAbstractPublishNotifier::SendMessage` in `src/zmq/zmqpublishnotifier.cpp`):

```text
Frame 0: topic     (ASCII bytes: "hashblock" | "hashtx" | "rawblock" | "rawtx")
Frame 1: body      (32-byte hash or serialized block/tx bytes)
Frame 2: sequence  (4-byte unsigned little-endian uint32, per-topic, resets on daemon restart)
```

Checking gaps in `sequence` lets subscribers detect dropped messages (for example, if a consumer fell behind ZMQ's high-water mark) and fall back to JSON-RPC catch-up.

### Python `pyzmq` consumer example

```python
import struct
import zmq

ENDPOINT = "tcp://127.0.0.1:28332"

ctx = zmq.Context()
sock = ctx.socket(zmq.SUB)
# Keep a bounded receive queue so a stalled consumer cannot grow without limit;
# dropped frames are detected below via seq gaps and recovered via JSON-RPC.
sock.setsockopt(zmq.RCVHWM, 1000)
sock.connect(ENDPOINT)

for topic in (b"hashblock", b"hashtx", b"rawblock", b"rawtx"):
    sock.setsockopt(zmq.SUBSCRIBE, topic)

last_seq: dict[bytes, int] = {}

print(f"Subscribed to {ENDPOINT}")
while True:
    topic, body, seq_bytes = sock.recv_multipart()
    (seq,) = struct.unpack("<I", seq_bytes)

    prev = last_seq.get(topic)
    if prev is not None and seq != (prev + 1) & 0xFFFFFFFF:
        print(f"WARNING: missed {topic.decode()} message(s) between {prev} and {seq}")
    last_seq[topic] = seq

    if topic in (b"hashblock", b"hashtx"):
        # Already reversed to big-endian display order by firod
        print(f"[{topic.decode()} #{seq}] {body.hex()}")
    else:
        print(f"[{topic.decode()} #{seq}] {len(body)} raw bytes")
```

---

## Shell notification hooks

For lightweight integrations (including the BTCPay Server Firo plugin), `firod` can spawn a local shell command in a detached thread whenever chain, wallet, or InstantSend events occur.

| Flag | Trigger | Placeholders replaced |
| --- | --- | --- |
| `-blocknotify=<cmd>` | Best block tip changes (skipped during initial block download). | `%s` → 64-char hex block hash |
| `-walletnotify=<cmd>` | A transaction affecting the node wallet enters the mempool, updates, or confirms in a block. | `%s` → 64-char hex txid<br>`%t` → `"spark"` if `tx->IsSparkTransaction()`, otherwise `"regular"` |
| `-instantsendnotify=<cmd>` | A wallet transaction receives an LLMQ InstantSend lock (`CInstantSendManager::UpdateWalletTransaction`). | `%s` → 64-char hex txid |

### Example `firo.conf` configuration

```ini
blocknotify=/usr/local/bin/firo-hook block %s
walletnotify=/usr/local/bin/firo-hook wallet %s %t
instantsendnotify=/usr/local/bin/firo-hook instantsend %s
```

!!! tip "Make hook handlers fast, idempotent, and queue-backed"
    - `firod` runs each command via `/bin/sh -c` in a fire-and-forget thread with no retry and no ordering guarantee.
    - `-walletnotify` fires **multiple times** for the same transaction (first on mempool receipt, again on InstantSend or block confirmation). Always deduplicate by txid and re-read authoritative state (`confirmations`, `instantlock`, `chainlock`) over JSON-RPC.
    - Keep the hook script minimal (for example, `curl` to a local localhost webhook or push to Redis/PostgreSQL) so bursts of wallet transactions do not spawn hundreds of slow processes.

## Next steps

- Query full transaction, Spark, and finality details over [`firod` JSON-RPC](firod-json-rpc.md).
- See how BTCPay Server wires `-blocknotify`, `-walletnotify`, and `-instantsendnotify` in [Merchant integration](../integrate/merchants-btcpay.md).
- Configure production node indexes and flags in [Run a production node](../operate/production-node.md) and [`firod` configuration](../reference/firod-config.md).

*[REST]: representational state transfer
*[ZMQ]: ZeroMQ
*[UTXO]: unspent transaction output
*[LLMQ]: long-living masternode quorum
*[IPC]: inter-process communication
*[RPC]: remote procedure call
