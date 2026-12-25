---
description: Step-by-step tutorial from starting a local regtest firod node to making authenticated JSON-RPC calls in curl, Python, and Node.js, including Spark and Evo commands.
---

# Your first JSON-RPC call

This guide walks from a fresh `firod` binary to working JSON-RPC calls on a private local **regtest** network (RPC port `28888`), covering authentication, HTTP status semantics, batching, named arguments, mining blocks, wallet encryption/unlocking, Spark transactions, and Evolution masternode queries.

!!! info "Applies to"
    Verified against **Firo Core `v0.14.18.2`** (`firoorg/firo`). Checked December 2026.

## 1. Start a local regtest node

Create a clean temporary data directory and start `firod` in regtest mode with the RPC server enabled (`-server=1`, which `firod` enables automatically, though specifying it explicitly also works with `firo-qt`):

```bash
mkdir -p /tmp/firo-regtest
firod -regtest -datadir=/tmp/firo-regtest -server=1 -daemon
```

Confirm the daemon is ready and inspect the cookie file it generated inside the `regtest/` subdirectory:

```bash
firo-cli -regtest -datadir=/tmp/firo-regtest getblockchaininfo
ls -la /tmp/firo-regtest/regtest/.cookie
```

!!! warning "Plain HTTP only (`-rpcssl` is rejected)"
    `firod` serves JSON-RPC over **plain HTTP** on a single root path `"/"`. Passing `-rpcssl=1` fails immediately at startup with `SSL mode for RPC (-rpcssl) is no longer supported.` There is no multi-wallet `/wallet/<name>` URL path in Firo Core `v0.14.18.2` — every JSON-RPC request is an HTTP `POST` to `http://127.0.0.1:<port>/`.

## 2. Understand RPC authentication

`firod` supports three mutually compatible HTTP Basic authentication mechanisms (see `src/httprpc.cpp` and `src/rpc/protocol.cpp`):

| Method | How it works | When to use |
| --- | --- | --- |
| **Cookie file (`.cookie`)** | Default whenever `-rpcpassword` is unset. On every startup, `firod` generates 32 random bytes and writes `__cookie__:<64-hex-chars>` to `<datadir>/<net>/.cookie` with `077` umask (owner-read-only), removing it on clean shutdown. | Best default for local processes running as the same OS user (including `firo-cli`). |
| **`-rpcauth=<user>:<salt>$<hmac>`** | Multi-user salted HMAC-SHA256 credential lines in `firo.conf`. Multiple `-rpcauth` entries are allowed, and `firod` compares both username and digest with `TimingResistantEqual`. | Recommended for service accounts and cross-user or tunneled RPC clients. |
| **`-rpcuser` + `-rpcpassword`** | Legacy single-user plaintext credentials in `firo.conf` or CLI flags. Disables `.cookie` generation and logs a deprecation notice. | Simple disposable regtest scripts only. |

Generate an `rpcauth` line with Python (identical to Firo Core's `share/rpcuser/rpcuser.py`):

```bash
python3 -c '
import hashlib, hmac, secrets
user = "firodev"
salt = secrets.token_hex(16)
password = secrets.token_urlsafe(32)
digest = hmac.new(salt.encode(), password.encode(), hashlib.sha256).hexdigest()
print(f"rpcauth={user}:{salt}${digest}")
print(f"password={password}")
'
```

Incorrect credentials incur a `250 ms` server-side sleep (`MilliSleep(250)`) before `firod` returns `401 Unauthorized` with `WWW-Authenticate: Basic realm="jsonrpc"`.

## 3. Make your first raw JSON-RPC call

`firod` accepts JSON-RPC 1.0 and 2.0 request objects (`{"jsonrpc":"1.0","id":...,"method":"...","params":[...]}`) via HTTP `POST` to `"/"` with `Content-Type: application/json` (or `text/plain`).

=== "curl"

    ```bash
    COOKIE=$(cat /tmp/firo-regtest/regtest/.cookie)

    curl -s --user "$COOKIE" \
      -H 'content-type: application/json' \
      -d '{"jsonrpc":"1.0","id":"1","method":"getblockchaininfo","params":[]}' \
      http://127.0.0.1:28888/
    ```

=== "Python (`requests`)"

    ```python
    from pathlib import Path
    import requests

    cookie = Path("/tmp/firo-regtest/regtest/.cookie").read_text().strip()
    user, password = cookie.split(":", 1)

    resp = requests.post(
        "http://127.0.0.1:28888/",
        auth=(user, password),
        json={
            "jsonrpc": "1.0",
            "id": "py-1",
            "method": "getblockchaininfo",
            "params": [],
        },
        timeout=30,
    )
    resp.raise_for_status()
    data = resp.json()
    print("chain:", data["result"]["chain"], "blocks:", data["result"]["blocks"])
    ```

=== "Node.js (`fetch`)"

    ```javascript
    import { readFileSync } from "node:fs";

    const cookie = readFileSync("/tmp/firo-regtest/regtest/.cookie", "utf8").trim();
    const auth = "Basic " + Buffer.from(cookie).toString("base64");

    const res = await fetch("http://127.0.0.1:28888/", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Authorization: auth,
      },
      body: JSON.stringify({
        jsonrpc: "1.0",
        id: "node-1",
        method: "getblockchaininfo",
        params: [],
      }),
    });

    const data = await res.json();
    if (data.error) throw new Error(`${data.error.code}: ${data.error.message}`);
    console.log("chain:", data.result.chain, "blocks:", data.result.blocks);
    ```

A successful reply always has `result`, `error: null`, and the echoed `id`:

```json
{
  "result": {
    "chain": "regtest",
    "blocks": 0,
    "headers": 0,
    "bestblockhash": "a42b98f04cc2916e8adfb5d9db8a2227c4629bc205748ed2f33180b636ee885b"
  },
  "error": null,
  "id": "1"
}
```

### HTTP status codes and JSON-RPC errors

Notice how `firod` (`src/httprpc.cpp`) maps JSON-RPC error codes to HTTP status codes. Many HTTP clients raise exceptions on non-`2xx` responses before reading the JSON body, so always inspect the response body on `400`, `404`, and `500`:

| HTTP status | Meaning in `firod` |
| --- | --- |
| `200 OK` | Single request succeeded, **or** a batch array was processed (individual entries inside a batch can still carry non-null `error` objects). |
| `400 Bad Request` | `RPC_INVALID_REQUEST` (`-32600`) — malformed request structure. |
| `401 Unauthorized` | Missing or invalid HTTP Basic credentials. |
| `404 Not Found` | `RPC_METHOD_NOT_FOUND` (`-32601`) — unknown RPC method name. |
| `405 Method Not Allowed` | Request used `GET` or another verb instead of `POST`. |
| `500 Internal Server Error` | Every other JSON-RPC error: parse errors (`-32700`), invalid parameters (`-8`), wallet locked (`-13`), insufficient funds (`-6`), verification failures (`-25`/`-26`), warmup (`-28`), etc. |
| `503 Service Unavailable` | HTTP work queue depth exceeded (`-rpcworkqueue`, default `16`). |

## 4. Batching and named arguments

### Batch requests

Send a JSON array of request objects to execute multiple RPC calls in a single HTTP round trip. `firod` executes them sequentially and returns a JSON array of replies:

```bash
curl -s --user "$COOKIE" \
  -H 'content-type: application/json' \
  -d '[
    {"jsonrpc":"1.0","id":"a","method":"getblockcount","params":[]},
    {"jsonrpc":"1.0","id":"b","method":"getdifficulty","params":[]}
  ]' \
  http://127.0.0.1:28888/
```

### Named parameters

For commands that declare parameter names in `CRPCCommand` (see `src/rpc/`), `params` can be a JSON object instead of a positional array. With `firo-cli`, pass `-named`:

```bash
# Using firo-cli -named
firo-cli -regtest -datadir=/tmp/firo-regtest -named getblockhash height=0

# Equivalent HTTP JSON-RPC call
curl -s --user "$COOKIE" \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"1.0","id":"named","method":"getblockhash","params":{"height":0}}' \
  http://127.0.0.1:28888/
```

!!! note "Not all Firo-specific commands declare named parameter tables"
    Many Firo-specific RPCs (including `mintspark`, `spendspark`, `protx`, `quorum`, and `znode`) register empty `argNames` in `CRPCCommand` and accept **positional arrays only**. Check the [`firod` JSON-RPC reference](firod-json-rpc.md) or `firo-cli help <command>` when in doubt.

## 5. Mine 101 blocks on regtest

Coinbase outputs require `COINBASE_MATURITY = 100` confirmations before they can be spent, and Spark activates on regtest at block `100`. Mining `101` blocks gives the wallet both mature spendable coins and active Spark consensus rules:

```bash
firo-cli -regtest -datadir=/tmp/firo-regtest generate 101
firo-cli -regtest -datadir=/tmp/firo-regtest getbalance
```

To mine to a specific address instead of the node wallet, use `generatetoaddress 101 "<regtest-address>"`.

## 6. Encrypt and unlock the wallet (optional)

On a real node, private wallet operations (`mintspark`, `spendspark`, `sendtoaddress`, `signmessagewithsparkaddress`, `protx register`) require an unlocked wallet when encryption is enabled. On mainnet, pass the passphrase over stdin (`firo-cli -stdin encryptwallet` / `firo-cli -stdin walletpassphrase`) rather than as a command-line argument so it stays out of shell history and process listings.

1. Encrypt the wallet (this stops `firod`; restart it afterward):

    ```bash
    firo-cli -regtest -datadir=/tmp/firo-regtest encryptwallet "test-passphrase"
    firod -regtest -datadir=/tmp/firo-regtest -server=1 -daemon
    ```

2. Unlock the wallet for `120` seconds before sending or minting:

    ```bash
    firo-cli -regtest -datadir=/tmp/firo-regtest walletpassphrase "test-passphrase" 120
    ```

3. Lock early when finished:

    ```bash
    firo-cli -regtest -datadir=/tmp/firo-regtest walletlock
    ```

## 7. Run Spark and Evo RPC calls

With 101 blocks mined and a positive transparent balance, exercise Firo's Spark privacy and Evolution layers directly over JSON-RPC.

### Generate a Spark address, mint coins, and check balance

=== "curl"

    ```bash
    COOKIE=$(cat /tmp/firo-regtest/regtest/.cookie)
    RPC="http://127.0.0.1:28888/"

    # 1. Create a regtest Spark address (sr1...; firod returns a 1-element JSON array)
    SPARK_ADDR=$(curl -s --user "$COOKIE" -H 'content-type: application/json' \
      -d '{"jsonrpc":"1.0","id":"1","method":"getnewsparkaddress","params":[]}' \
      "$RPC" | python3 -c 'import sys,json; print(json.load(sys.stdin)["result"][0])')
    echo "Spark address: $SPARK_ADDR"

    # 2. Mint 5 FIRO into the Spark address with a memo
    curl -s --user "$COOKIE" -H 'content-type: application/json' \
      -d "{\"jsonrpc\":\"1.0\",\"id\":\"2\",\"method\":\"mintspark\",\"params\":[{\"$SPARK_ADDR\":{\"amount\":5,\"memo\":\"regtest demo\"}}]}" \
      "$RPC"

    # 3. Mine 1 block to confirm the mint
    curl -s --user "$COOKIE" -H 'content-type: application/json' \
      -d '{"jsonrpc":"1.0","id":"3","method":"generate","params":[1]}' \
      "$RPC" >/dev/null

    # 4. Inspect Spark balance (values are integer satoshis!)
    curl -s --user "$COOKIE" -H 'content-type: application/json' \
      -d '{"jsonrpc":"1.0","id":"4","method":"getsparkbalance","params":[]}' \
      "$RPC"
    ```

=== "Python (`requests`)"

    ```python
    from pathlib import Path
    import requests

    cookie = Path("/tmp/firo-regtest/regtest/.cookie").read_text().strip()
    auth = tuple(cookie.split(":", 1))
    URL = "http://127.0.0.1:28888/"

    def rpc(method, params=None):
        r = requests.post(
            URL,
            auth=auth,
            json={"jsonrpc": "1.0", "id": method, "method": method, "params": params or []},
            timeout=30,
        )
        body = r.json()
        if body["error"] is not None:
            raise RuntimeError(f"{method} failed: {body['error']}")
        return body["result"]

    spark_addr = rpc("getnewsparkaddress")[0]
    mint_txids = rpc("mintspark", [{spark_addr: {"amount": 5, "memo": "regtest demo"}}])
    rpc("generate", [1])
    balance = rpc("getsparkbalance")

    print("spark_addr:", spark_addr)
    print("mint_txids:", mint_txids)
    print("spark balance (satoshis):", balance)
    print("available FIRO:", balance["availableBalance"] / 1e8)
    ```

=== "Node.js (`fetch`)"

    ```javascript
    import { readFileSync } from "node:fs";

    const cookie = readFileSync("/tmp/firo-regtest/regtest/.cookie", "utf8").trim();
    const auth = "Basic " + Buffer.from(cookie).toString("base64");
    const URL = "http://127.0.0.1:28888/";

    async function rpc(method, params = []) {
      const res = await fetch(URL, {
        method: "POST",
        headers: { "Content-Type": "application/json", Authorization: auth },
        body: JSON.stringify({ jsonrpc: "1.0", id: method, method, params }),
      });
      const body = await res.json();
      if (body.error) throw new Error(`${method}: ${JSON.stringify(body.error)}`);
      return body.result;
    }

    const [sparkAddr] = await rpc("getnewsparkaddress");
    const mintTxids = await rpc("mintspark", [
      { [sparkAddr]: { amount: 5, memo: "regtest demo" } },
    ]);
    await rpc("generate", [1]);
    const balance = await rpc("getsparkbalance");

    console.log({ sparkAddr, mintTxids, balance });
    ```

!!! warning "`getsparkbalance` returns integer satoshis, not decimal FIRO"
    Unlike `getbalance` and `getprivatebalance` (which return decimal FIRO floats), `getsparkbalance` returns raw `CAmount` integers in satoshis (`1 FIRO = 100,000,000`). A 5 FIRO mint appears as `{"availableBalance": 500000000, "unconfirmedBalance": 0, "fullBalance": 500000000}`.

### Query Evolution deterministic masternodes (`protx list`)

`protx` uses its first positional argument as the subcommand name:

```bash
# List registered deterministic masternodes (empty array [] on a fresh regtest chain)
curl -s --user "$COOKIE" \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"1.0","id":"evo-1","method":"protx","params":["list","registered",true]}' \
  http://127.0.0.1:28888/
```

When finished experimenting, stop the regtest daemon cleanly so it removes `.cookie` and flushes wallet state:

```bash
firo-cli -regtest -datadir=/tmp/firo-regtest stop
```

## Next steps

- Look up every command and Firo-specific parameter in the [`firod` JSON-RPC reference](firod-json-rpc.md).
- Set up local multi-node scenarios in the [Regtest guide](../environment/regtest.md).
- Subscribe to real-time block and transaction events with [REST, ZeroMQ, and hooks](rest-and-zmq.md).
- Use typed Rust RPC bindings via [`firo-rs`](../libraries/firo-rs.md).

*[RPC]: remote procedure call
*[CLI]: command-line interface
*[HMAC]: hash-based message authentication code
*[TLS]: Transport Layer Security
