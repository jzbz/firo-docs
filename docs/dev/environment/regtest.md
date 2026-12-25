---
description: "Local Firo regtest guide: starting firod -regtest, mining blocks, activation heights, override flags, Spark V2 mint/spend, and Spark Names."
---

# Local regtest development

Regtest (`-regtest`) runs a completely private local Firo blockchain with zero external peers, instant block mining on demand, and deterministic activation heights. Use it to develop RPC integrations, test Spark V2 transactions and Spark Names, and reproduce edge cases without waiting for 2.5-minute blocks.

!!! info "Applies to"
    Firo Core `v0.14.18.2` (`firod`, `firo-cli`). Checked December 2026.

## Starting a regtest node

Create an isolated data directory so regtest state never touches your mainnet wallet or config:

```bash
mkdir -p /tmp/firo-regtest

firod -regtest \
  -datadir=/tmp/firo-regtest \
  -server=1 \
  -daemon
```

Defaults for `-regtest`:

- **JSON-RPC port:** `28888`
- **P2P port:** `18444`
- **Data subdirectory:** `<datadir>/regtest/`
- **Cookie auth file:** `<datadir>/regtest/.cookie` (automatically read by `firo-cli -regtest -datadir=/tmp/firo-regtest`)
- **Address formats:** Transparent `T...`, Exchange `EXR...`, Spark `sr1...` (144 characters)

Define a shell alias for convenience:

```bash
alias fcli='firo-cli -regtest -datadir=/tmp/firo-regtest'
fcli getblockchaininfo
```

## Mining blocks: `generate` vs `generatetoaddress`

Firo Core supports both mining RPCs on regtest:

- **`generate <nblocks> [maxtries]`** — Mines `<nblocks>` blocks paying coinbase rewards directly to fresh transparent addresses from the built-in wallet. Requires an active wallet.
- **`generatetoaddress <nblocks> <address> [maxtries]`** — Mines `<nblocks>` blocks paying coinbase rewards to an explicit transparent address `<address>`. Works even when `-disablewallet` is enabled or when directing funds to a specific address under test.

Coinbase rewards require **`100` confirmations (`COINBASE_MATURITY`)** before they become spendable.

```bash
# Mine 101 blocks so the first coinbase UTXO is mature and spendable
fcli generate 101

# Or mine to a specific transparent address
ADDR="$(fcli getnewaddress)"
fcli generatetoaddress 101 "$ADDR"
```

## Regtest activation heights

All heights below are hardcoded in `CRegTestParams` (`src/chainparams.cpp`):

| Height | Feature activated on regtest |
|---:|---|
| `100` | **Spark V1** (`nSparkStartBlock`) |
| `500` | **DIP0003 deterministic masternodes** (`DIP0003Height`), **InstantSend block filtering**, and **Spark V1 single-input restriction** (`nSparkSingleInputStartBlock`) |
| `550` | **DIP0003 enforcement**, **ChainLocks (`DIP0008Height`)**, and **Evo Spork start** (`nEvoSporkStartBlock`; stops at `950`) |
| `700` | **Spark V2 / Chaum V2 (`TRANSACTION_SPARK_V2 = 11`)** (`nSparkChaumV2StartBlock`) |
| `1,000` | **Exchange addresses (`EXR...`, `OP_EXCHANGEADDR`)** (`nExchangeAddressStartBlock`) |
| `1,500` | **Spark transparent output Limit V2** (`nSparkLimitV2StartBlock`, 3× multiplier on regtest) and first halving (`nSubsidyHalvingFirst`) |
| `2,000` | **Spark Names V1** (`nSparkNamesStartBlock`) |
| `2,500` | **Spark Names V2 (transfers)** (`nSparkNamesV2StartBlock`), Stage 4 tokenomics, and second halving (`nSubsidyHalvingSecond`) |
| `2,700` | **Spark Names V2.1** (`nSparkNamesV21StartBlock` — 15-year max validity, renewal carryover, `OP_SPARKNAMEID` fee outputs, zero-value `OP_SPARKSMINT` rule) |

!!! warning "Coinbase behavior past DIP0003 (`500`) and Stage 4 (`2,500`)"
    On regtest, mining past height `500` activates DIP0003 `CbTx` coinbase payloads automatically inside `generate` / `generatetoaddress`. Mining to `2,700`+ blocks takes only a few seconds on a modern CPU because regtest uses Legacy 80-byte headers (`nMTPSwitchTime = INT_MAX`, `nPPSwitchTime = INT_MAX`) with `fPowNoRetargeting = true`.

## Regtest override flags

`firod` provides regtest-only startup flags (`src/init.cpp`) to test hard-fork transitions or PoW eras without mining thousands of blocks:

| Flag / RPC | Effect |
|---|---|
| `-sparksingleinputheight=<n>` | Overrides `nSparkSingleInputStartBlock` (default `500`). Regtest-only. |
| `-sparkchaumv2height=<n>` | Overrides `nSparkChaumV2StartBlock` (default `700`). Must be `>= -sparksingleinputheight`. Regtest-only. |
| `-mtpswitchtime=<unix_ts>` / `-mtpswitchtimefromnow=<sec>` | Overrides `nMTPSwitchTime` (default `INT_MAX`) to test MTP block headers locally. |
| `-ppswitchtime=<unix_ts>` / `-ppswitchtimefromnow=<sec>` | Overrides `nPPSwitchTime` (default `INT_MAX`) to test FiroPoW headers locally. |
| `-mocktime=<unix_ts>` | Starts `firod` with simulated wall-clock time `<unix_ts>` seconds since Unix epoch. |
| `setmocktime <unix_ts>` (RPC) | Updates simulated node time dynamically at runtime (useful for testing timestamp-gated rules, Dandelion++ embargoes, or ChainLocks 600-second safe-tx windows). Pass `0` to restore real time. |

Example starting regtest with Spark V2 active right after Spark V1 (`100`):

```bash
firod -regtest \
  -datadir=/tmp/firo-regtest-v2 \
  -sparksingleinputheight=105 \
  -sparkchaumv2height=110 \
  -daemon
```

## Walkthrough: Spark V2 mint, spend, and Spark Name registration

The sequence below brings a fresh regtest chain past height `2,700` (so Spark V2 and Spark Names V2.1 are both active), mints two Spark coins, spends them in a multi-input **Spark V2 (`txType = 11`)** transaction, and registers a Spark Name.

### 1. Advance the chain past Spark Names V2.1 (`2,700`)

```bash
# Mine 2,710 blocks so Spark V2 (700) and Spark Names V2.1 (2,700) are active
# and early coinbases have well over 100 confirmations
fcli generate 2710
fcli getblockcount
```

### 2. Generate two Spark addresses and mint coins into Spark

Remember that Spark requires at least **2 coins** in the anonymity set and **1 confirmation** before a coin can be spent:

```bash
# getnewsparkaddress returns a 1-element JSON array (["sr1..."])
SPARK_A="$(fcli getnewsparkaddress | python3 -c 'import sys,json; print(json.load(sys.stdin)[0])')"
SPARK_B="$(fcli getnewsparkaddress | python3 -c 'import sys,json; print(json.load(sys.stdin)[0])')"
echo "SPARK_A=$SPARK_A"
echo "SPARK_B=$SPARK_B"

# Mint two separate Spark coins (creates OP_SPARKMINT outputs)
fcli mintspark "{\"${SPARK_A}\":{\"amount\":10,\"memo\":\"mint-1\"}}"
fcli mintspark "{\"${SPARK_A}\":{\"amount\":15,\"memo\":\"mint-2\"}}"

# Confirm the mints in a block
fcli generate 1
fcli getsparkbalance
```

### 3. Spend both coins in a multi-input Spark V2 transaction

Sending `20 FIRO` forces the wallet to consume both the `10 FIRO` and `15 FIRO` Spark coins in a single `TRANSACTION_SPARK_V2` (`type: 11`) spend:

```bash
SPEND_TXID="$(fcli spendspark "{\"${SPARK_B}\":{\"amount\":20,\"memo\":\"v2-multi-input\",\"subtractFee\":false}}")"
echo "SPEND_TXID=$SPEND_TXID"

# Confirm the spend
fcli generate 1

# Verify version = 3 and type = 11 (TRANSACTION_SPARK_V2)
fcli getrawtransaction "$SPEND_TXID" true | grep -E '"version"|"type"'
```

### 4. Register a Spark Name (V2.1)

A 6–20 character name costs `1 FIRO` per year (`210,240` blocks), paid from your Spark balance with an `OP_SPARKNAMEID`-tagged fee output to the Community Fund:

```bash
# Register "alice-dev" for 1 year pointing to SPARK_B
NAME_TXID="$(fcli registersparkname "alice-dev" "$SPARK_B" 1 "Regtest developer profile")"
echo "NAME_TXID=$NAME_TXID"

# Confirm and query the registered name
fcli generate 1
fcli getsparknamedata "alice-dev"
```

### 5. Clean shutdown

```bash
fcli stop
rm -rf /tmp/firo-regtest
```

## Next steps

- [Make your first JSON-RPC call](../api/first-rpc-call.md) using `curl` and cookie authentication.
- [Inspect the full `firod` JSON-RPC reference](../api/firod-json-rpc.md).
- [Study Spark V1/V2 cryptography and cover-set rules](../protocol/spark.md).
- [Review transaction types and `OP_SPARKNAMEID` scripts](../protocol/transactions-and-scripts.md).

*[CLI]: command-line interface
*[DIP]: Dash Improvement Proposal
*[MTP]: Merkle Tree Proof
*[P2P]: peer-to-peer
*[PoW]: proof of work
*[RPC]: remote procedure call
*[UTXO]: unspent transaction output
