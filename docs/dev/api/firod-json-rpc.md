---
description: Complete categorized JSON-RPC API reference for Firo Core (firod) v0.14.18.2, including transport limits, all command categories, Firo-specific Spark/Evo/Znode parameters, and InstantSend/ChainLock fields.
---

# `firod` JSON-RPC reference

This reference documents the complete JSON-RPC surface of **Firo Core `v0.14.18.2`** (`firod`), verified directly from the `CRPCCommand` tables across `src/rpc/` and `src/wallet/rpcwallet.cpp`.

!!! info "Applies to"
    Verified against **Firo Core `v0.14.18.2`** (`firoorg/firo`). Checked December 2026.

## Transport, authentication, and server limits

| Setting | Default | Notes |
| --- | --- | --- |
| Protocol | Plain HTTP `POST /` | Single root endpoint `"/"` (no multi-wallet URI). `-rpcssl` is unsupported and aborts startup. |
| Ports | `8888` (mainnet), `18888` (testnet), `38888` (devnet), `28888` (regtest) | Overridable with `-rpcport=<port>`. |
| Bind / ACL | `127.0.0.1` only | Controlled via `-rpcbind=<addr>` and `-rpcallowip=<ip/cidr>`. |
| Authentication | `.cookie` (`__cookie__:<64-hex>`) | Also supports `-rpcauth=<user>:<salt>$<hmac>` (multi-user) and legacy `-rpcuser`/`-rpcpassword`. |
| `-rpcthreads` | `4` (`DEFAULT_HTTP_THREADS`) | Worker threads servicing HTTP RPC and REST requests. |
| `-rpcworkqueue` | `16` (`DEFAULT_HTTP_WORKQUEUE`) | Maximum queued requests before `firod` rejects new calls with HTTP `503`. |
| `-rpcservertimeout` | `30` seconds (`DEFAULT_HTTP_SERVER_TIMEOUT`) | HTTP request timeout (`evhttp_set_timeout`). Increase for slow queries or large rescans. |
| `-rpcforceutf8` | `1` (enabled) | Sanitizes invalid UTF-8 sequences in JSON-RPC replies. |

---

## Complete command tables by category

Commands are grouped exactly as registered in `CRPCCommand` (`firo-cli help`).

### Addressindex

Requires `-addressindex=1` (and `-spentindex=1` for `getspentinfo`).

| Command | Summary |
| --- | --- |
| `getAddressNumWBalance` | Count of addresses holding a non-zero transparent balance. |
| `getCVE17144amount` | Total historical CVE-2018-17144 supply adjustment. |
| `getaddressbalance` | Confirmed balance and total received for one or more transparent addresses. |
| `getaddressdeltas` | All satoshi balance deltas for addresses across an optional block height range. |
| `getaddressmempool` | Unconfirmed mempool deltas for specified transparent addresses. |
| `getaddresstxids` | Transaction IDs touching specified transparent addresses. |
| `getaddressutxos` | Unspent outputs for specified transparent addresses. |
| `getspentinfo` | Spending transaction ID and input index for a spent outpoint (`-spentindex=1`). |
| `gettotalsupply` | Adjusted circulating FIRO supply (accounts for historical Zerocoin, CVE-2018-17144, and burn offsets). |
| `getzerocoinpoolbalance` | Historical Zerocoin pool balance summary. |

### BIP47 / RAP (Reusable Address Payment)

| Command | Summary |
| --- | --- |
| `createrapaddress` | Create or retrieve a BIP47 reusable payment code. |
| `listrapaddresses` | List known BIP47 payment codes and notification status. |
| `sendtorapaddress` | Send transparent FIRO to a BIP47 payment code (sending a notification tx if needed). |
| `setusednumber` | Override the highest used BIP47 derivation index for a payment code. |

### Blockchain

| Command | Summary |
| --- | --- |
| `clearmempool` | Remove all transactions from the local mempool. |
| `getbestblockhash` | Hash of the best (tip) block on the active chain. |
| `getblock` | Block data by hash (`verbosity`: `0` raw hex, `1` JSON with txids, `2` JSON with decoded txs). Includes `chainlock`. |
| `getblockchaininfo` | Chain name, block/header counts, difficulty, verification progress, softfork deployments. |
| `getblockcount` | Height of the active chain tip. |
| `getblockhash` | Block hash at a given `height`. |
| `getblockhashes` | Block hashes whose timestamps fall between `high` and `low` (`-timestampindex=1`). |
| `getblockheader` | Block header (`verbose=true` JSON or `false` hex). Includes `chainlock`. |
| `getchaintips` | All known tips in the block tree (active, valid-fork, headers-only, invalid). |
| `getdifficulty` | Current PoW difficulty as a multiple of minimum difficulty. |
| `getmempoolancestors` | In-mempool ancestors of `txid`. |
| `getmempooldescendants` | In-mempool descendants of `txid`. |
| `getmempoolentry` | Mempool metadata for `txid`, including `instantlock`. |
| `getmempoolinfo` | Mempool tx count, byte size, memory usage, and minimum fee. |
| `getrawmempool` | All mempool txids (`verbose=false`) or full entry objects (`verbose=true`). |
| `getsparknamedata` | Resolve a Spark Name to its Spark address, `validUntil` height, and `additionalInfo`. |
| `getsparknames` | List all active Spark Names (`onlyown` boolean optional). |
| `getsparknametxdetails` | Return Spark Name registration/renewal details recorded in a specific `txhash`. |
| `getspecialtxes` | List special transactions (`nVersion=3`) in `blockhash`, filtered by `type` (`-1` for all), `count`, `skip`, `verbosity` (`0`/`1`/`2`). |
| `gettxout` | Details of an unspent transparent output (`txid`, `n`, `include_mempool`). |
| `gettxoutproof` | Hex Merkle inclusion proof for `txids` in a block. |
| `gettxoutsetinfo` | Aggregate statistics over the UTXO set (slow; locks chainstate). |
| `preciousblock` | Treat a block as received earlier during equal-work tie-breaking. |
| `pruneblockchain` | Prune block files up to `height` (requires `-prune` and `-txindex=0`). |
| `verifychain` | Verify local blockchain database integrity (`checklevel`, `nblocks`). |
| `verifytxoutproof` | Verify a proof from `gettxoutproof` and return the proven txids. |

### Control

| Command | Summary |
| --- | --- |
| `getinfo` | Deprecated combined node/wallet/network summary. |
| `getmemoryinfo` | Locked memory manager statistics. |
| `help` | List all RPC commands or print detailed help for a single command. |
| `stop` | Gracefully shut down `firod`. |

### Evo and Quorums

| Command | Summary |
| --- | --- |
| `bls` | BLS12-381 operator key utility (`generate`, `fromsecret`). |
| `protx` | Deterministic masternode registration, update, revocation, listing, info, and list diffs. |
| `quorum` | LLMQ inspection, DKG status, membership lookup, and threshold signing queries. |
| `removeislock` | Remove a cached InstantSend lock by `txid` (testing/debugging). |
| `spork` | List active Evo sporks (`spork list`) or broadcast a spork tx (sunsetted on mainnet at block `1,028,515`). |

### Firo Znodes

`znode`/`znodelist` and `evoznode`/`evoznodelist` map to the same deterministic masternode handlers in `src/rpc/masternode.cpp`.

| Command | Summary |
| --- | --- |
| `evoznode` / `znode` | Masternode operations (`count`, `current`, `list`, `outputs`, `status`, `winner`, `winners`). |
| `evoznodelist` / `znodelist` | List deterministic masternodes in a chosen mode (`json`, `full`, `info`, `status`, `addr`, `payee`, `owneraddress`, `votingaddress`, `pubkeyoperator`, `lastpaidblock`, `lastpaidtime`). |
| `evoznsync` / `znsync` | Query or reset masternode/governance synchronization state (`status`, `next`, `reset`). |

### Generating

Primarily used on `regtest` (and `devnet`).

| Command | Summary |
| --- | --- |
| `generate` | Mine `nblocks` immediately to a wallet address (`nblocks`, optional `maxtries`). |
| `generatetoaddress` | Mine `nblocks` immediately to a specified transparent `address`. |
| `setgenerate` | Enable or disable internal CPU mining (`generate`, optional `genproclimit`). |

### Mining

| Command | Summary |
| --- | --- |
| `getblocktemplate` | Construct a candidate block template for pools or miners (includes Evo coinbase payload and masternode/dev/community outputs). |
| `getmininginfo` | Current block height, difficulty, network hashrate, and pooled transactions. |
| `getnetworkhashps` | Estimated network hashes per second over `nblocks` ending at `height`. |
| `pprpcsb` | Submit a FiroPoW (`ProgPoW`) solution (`header_hash`, `mix_hash`, `nonce`) from a GPU miner (`getwork://`). |
| `prioritisetransaction` | Adjust a mempool transaction's priority or virtual fee delta locally. |
| `submitblock` | Submit a full serialized candidate block (`hexdata`). |

### Mobile (Light-Wallet Indexer RPCs)

These RPCs back ElectrumX-Firo and mobile Spark clients. Sector and tag-txhash endpoints require starting `firod` with **`-mobile=1`** (without it, `getsparkanonymitysetmeta`, `getsparkanonymitysetsector`, and `getusedcoinstagstxhashes` throw `Please rerun Firo with -mobile`).

| Command | Status / Notes |
| --- | --- |
| `checkifmncollateral` | Returns `true` if `(txHash, index)` is a registered deterministic masternode collateral output. |
| `getfeerate` | Returns `{"rate": <minRelayTxFee sat/kB>}`. |
| `getmempoolsparktxids` | Array of Base64-encoded txids for all Spark transactions currently in the mempool. |
| `getmempoolsparktxs` | Returns `{lTags, serial_context, coins}` for requested mempool Spark txids. |
| `getsparkanonymityset` | Full or incremental (`startBlockHash`) cover set for `coinGroupId`: `{blockHash, setHash, mints}`. |
| `getsparkanonymitysetmeta` | Cover-set summary `{blockHash, setHash, size}` for `coinGroupId` (requires `-mobile=1`). |
| `getsparkanonymitysetsector` | Paginated slice `[startIndex, endIndex)` of a cover set pinned to Base64 `latestBlock` (requires `-mobile=1`). |
| `getsparklatestcoinid` | Integer ID of the latest active Spark anonymity-set group. |
| `getsparkmintmetadata` | Returns `(nHeight, coinGroupId)` for a list of Spark coin hashes. |
| `getusedcoinstags` | Array of spent Spark linking tags (`GroupElement`s) starting after `startNumber`. |
| `getusedcoinstagstxhashes` | Spent Spark linking tags paired with spending txids (requires `-mobile=1`). |
| `getanonymityset`, `getlatestcoinid`, `getmintmetadata`, `getusedcoinserials` | **Disabled Lelantus stubs** — Lelantus was removed in `v0.14.16.1`; calling any of these throws an error directing callers to the `spark` equivalents. |

### Network

| Command | Summary |
| --- | --- |
| `addnode` | Add, remove, or one-shot connect (`"add"`, `"remove"`, `"onetry"`) to a peer. |
| `clearbanned` | Clear all banned peer IPs/subnets. |
| `disconnectnode` | Immediately disconnect a connected peer by address. |
| `getaddednodeinfo` | Connection status of nodes added via `addnode` or `-addnode`. |
| `getconnectioncount` | Number of active P2P connections. |
| `getnettotals` | Cumulative bytes sent/received and upload target stats. |
| `getnetworkinfo` | Daemon version, `protocolversion` (`90031`), relay fee, local addresses, and warnings. |
| `getpeerinfo` | Per-peer diagnostics (version, latency, banscore, height, traffic). |
| `listbanned` | All currently banned IPs/subnets and expiry timestamps. |
| `ping` | Queue a P2P `ping` to every connected peer. |
| `setban` | Add or remove a peer IP/subnet ban. |
| `setnetworkactive` | Enable or pause all P2P networking (`true`/`false`). |

### Rawtransactions

| Command | Summary |
| --- | --- |
| `createrawtransaction` | Construct an unsigned raw transparent transaction from inputs and outputs. |
| `decoderawtransaction` | Decode a serialized hex transaction into JSON (including `type` and `extraPayload` for `nVersion=3` special txs). |
| `decodescript` | Decode a hex script into ASM, type, and address(es). |
| `fundrawtransaction` | Select wallet UTXOs and add change output to fund an unsigned raw transaction. |
| `getrawtransaction` | Fetch raw hex (`verbose=0`) or decoded JSON (`verbose=1`) for any indexed tx (`-txindex=1` is on by default). Includes `instantlock` and `chainlock`. |
| `sendrawtransaction` | Validate and broadcast a signed raw transaction (`hexstring`, optional `allowhighfees`). |
| `signrawtransaction` | Sign inputs of a raw transparent transaction using wallet or supplied private keys. |

### Util

| Command | Summary |
| --- | --- |
| `createmultisig` | Construct an `M-of-N` P2SH multisig address and redeem script. |
| `estimatefee` | Estimated fee per kB for confirmation within `nblocks`. |
| `estimatepriority` | Legacy priority estimation. |
| `estimatesmartfee` | Fee-per-kB estimate with actual target block count used. |
| `estimatesmartpriority` | Legacy smart priority estimation. |
| `signmessagewithprivkey` | Sign a message with a WIF transparent private key (`"Zcoin Signed Message:\n"` prefix). |
| `validateaddress` | Validate a transparent or Exchange address and inspect script/ownership metadata. |
| `verifymessage` | Verify a transparent message signature. |
| `verifymessagewithsparkaddress` | Verify a Spark ownership-proof signature produced by `signmessagewithsparkaddress`. |

### Wallet — Transparent, Spark, and Spark Names

#### Transparent wallet commands

| Command | Summary |
| --- | --- |
| `abandontransaction` | Mark an unconfirmed, non-mempool wallet transaction as abandoned. |
| `addmultisigaddress` | Add an `M-of-N` multisig address to the wallet. |
| `addwitnessaddress` | Create a witness-encoded address for an existing script. |
| `backupwallet` | Safely copy `wallet.dat` to `destination`. |
| `bumpfee` | Replace an opt-in RBF unconfirmed transaction with a higher-fee version. |
| `consolidateaddress` | Preview (`dryrun=true`) or execute UTXO consolidation for a single transparent address. |
| `dumpprivkey` | Export the WIF private key for a wallet transparent address. |
| `dumpwallet` | Export all wallet keys to a text file. |
| `encryptwallet` | Encrypt the wallet with a passphrase (restarts daemon). |
| `getaccount`, `getaccountaddress`, `getaddressesbyaccount`, `setaccount`, `listaccounts`, `move`, `sendfrom` | Legacy account-based transparent commands (deprecated in favor of default `""` account). |
| `getbalance` | Confirmed transparent balance (optional `minconf`, `include_watchonly`, `addlocked`). |
| `getnewaddress` | Generate a new transparent P2PKH receiving address (`a...` mainnet). |
| `getprivatebalance` | Available Spark balance formatted as a **decimal FIRO** float. |
| `getrawchangeaddress` | Generate a new transparent change address. |
| `getreceivedbyaccount`, `getreceivedbyaddress`, `listreceivedbyaccount`, `listreceivedbyaddress` | Transparent received totals (support `addlocked` to include InstantSend-locked txs). |
| `gettotalbalance` | Combined transparent + Spark balance summary. |
| `gettransaction` | Detailed wallet view of a transaction, including `instantlock` and `chainlock`. |
| `getunconfirmedbalance` | Total unconfirmed transparent balance. |
| `getwalletinfo` | Wallet version, balance, unconfirmed/immature totals, tx count, keypool size, lock state. |
| `importaddress`, `importmulti`, `importprivkey`, `importprunedfunds`, `importpubkey`, `importwallet` | Import external keys, scripts, addresses, or pruned tx proofs. |
| `keypoolrefill` | Refill the pre-generated transparent keypool (`newsize`). |
| `listaddressbalances` | Transparent addresses holding at least `minamount`. |
| `listaddressgroupings` | Address clusters linked by common-input ownership. |
| `listlockunspent`, `lockunspent` | Lock or unlock specific transparent UTXOs (for example, to protect masternode collateral). |
| `listsinceblock`, `listtransactions` | Paginated wallet transaction history (each entry includes `instantlock` and `chainlock`). |
| `listunspent` | Unspent transparent UTXOs (`minconf`, `maxconf`, `addresses`, `include_unsafe`). |
| `removeprunedfunds`, `removetxmempool`, `removetxwallet` | Remove pruned, mempool, or stuck wallet transactions. |
| `sendmany`, `sendtoaddress`, `sendtransparent` | Send transparent FIRO (`sendtransparent` explicitly spends only transparent UTXOs). |
| `setmininput` | Set minimum transparent input threshold for coin selection. |
| `settxfee` | Override transaction fee rate (`FIRO/kB`). |
| `signmessage` | Sign a message with a wallet transparent address. |
| `walletlock`, `walletpassphrase`, `walletpassphrasechange` | Lock, temporarily unlock, or change the wallet passphrase. |

#### Spark and Spark Name wallet commands

| Command | Summary |
| --- | --- |
| `automintspark` | Mint all spendable transparent wallet UTXOs into Spark coins. |
| `dumpsparkviewkey` | Export the wallet's serialized Spark Full View Key. |
| `getallsparkaddresses` | List all generated wallet Spark addresses with their integer `diversifier`. |
| `getnewsparkaddress` | Derive and return a new Spark receiving address (`sm1...` mainnet) as a 1-element JSON array (`["sm1..."]`). |
| `getsparkaddressbalance` | Return Spark balance for a specific Spark address (note: keys in `v0.14.18.2` contain trailing `": "`, e.g. `"availableBalance: "`). |
| `getsparkbalance` | Return `{availableBalance, unconfirmedBalance, fullBalance}` in **integer satoshis**. |
| `getsparkcoinaddr` | Look up the wallet Spark address associated with a coin. |
| `getsparkdefaultaddress` | Return the wallet's default Spark address (diversifier `0`). |
| `identifysparkcoins` | Scan a specific `txHash` for Spark coins belonging to this wallet and import them. |
| `listsparkmints` | List all wallet Spark coins (`txid`, `nHeight`, `nId`, `isUsed`, `lTagHash`, `memo`, `scriptPubKey`, `amount`). |
| `listsparkspends` | List wallet Spark spend entries (`txid`, `lTagHash`, `lTag`, `amount`). |
| `listunspentsparkmints` | List unspent wallet Spark coins (`txid`, `nHeight`, `memo`, `scriptPubKey`, `amount`). |
| `mintspark` | Convert transparent UTXOs into one or more private Spark coins. |
| `registersparkname` | Register, renew, or complete the transfer of a Spark Name. |
| `requestsparknametransfer` | Compute the `requestHash` needed for an existing Spark Name owner to authorize a transfer. |
| `resetsparkmints` | **Testing only** — reset all Spark mint statuses to unused/unconfirmed (requires rescan/reindex). |
| `sendspark` | Alias of `spendspark`. |
| `sendsparkmany` | Send from Spark balance to multiple transparent, Spark, or `@sparkname` recipients using `sendmany`-style parameters. |
| `setsparkmintstatus` | **Testing only** — manually toggle `isUsed` for a coin by `lTagHash`. |
| `signmessagewithsparkaddress` | Create a Spark ownership-proof signature bound to a message. |
| `spendspark` | Spend private Spark coins to transparent addresses, Spark addresses, or `@sparkname` aliases. |
| `spendsparksplit` | Compatibility helper that splits a Spark payment into multiple single-input transactions if required. |
| `transfersparkname` | Generate a hex `transferproof` from the current Spark Name owner's wallet. |

### Hidden commands

Not shown in `firo-cli help` summary output, but callable directly over RPC and `firo-cli`.

| Command | Summary |
| --- | --- |
| `echo`, `echojson` | Echo arguments back for RPC testing. |
| `getinfoex` | Extended internal node info summary. |
| `getnewexchangeaddress` | Generate a new **Exchange address** (`EXX...` mainnet) or convert an existing P2PKH address into Exchange format. |
| `invalidateblock`, `reconsiderblock` | Mark a block invalid or reconsider it (chain testing). |
| `resendwallettransactions` | Immediately rebroadcast unconfirmed wallet transactions. |
| `setmocktime` | Override node clock on regtest/testnet. |
| `waitforblock`, `waitforblockheight`, `waitfornewblock` | Long-poll until a specific block hash, height, or any new tip arrives (with optional `timeout` in ms). |

---

## Detailed reference for Firo-specific RPCs

### Spark minting and spending

#### `mintspark`

Converts transparent wallet UTXOs into private Spark coins (`OP_SPARKMINT` outputs). Requires an unlocked wallet.

```text
mintspark {"<sparkAddress>": {"amount": <n>, "memo": "<text>"}, ...} ( subtractFeeFromAmount ["<fromAddress>", ...] )
```

- **Parameters**:
    1. `recipients` *(object, required)*: Maps each destination Spark address to `{"amount": <FIRO>, "memo": "<optional, <=31 bytes>"}`.
    2. `subtractFeeFromAmount` *(boolean, optional, default `false`)*: Deducts the network fee from the minted amounts.
    3. `fromAddresses` *(array of strings, optional)*: Restricts transparent inputs to UTXOs controlled by these transparent addresses.
- **Returns**: JSON array of txid strings (`["<txid>", ...]`).

```json
{
  "method": "mintspark",
  "params": [
    {
      "sm1...": { "amount": 10.5, "memo": "treasury" }
    },
    false
  ]
}
```

#### `automintspark`

Takes no parameters. Automatically mints all unspent spendable transparent wallet UTXOs into Spark coins and returns the created transaction ID(s). Requires an unlocked wallet.

#### `spendspark` (and alias `sendspark`)

Creates a single Spark spend transaction (`TRANSACTION_SPARK_V2`, type `11`, after mainnet height `1,371,000`) to any mix of transparent addresses, Spark addresses, and `@sparkname` aliases (prefix the name with `@`). Requires an unlocked wallet.

```text
spendspark {"<address-or-@name>": {"amount": <n>, "memo": "<text>", "subtractFee": <bool>}, ...}
```

- **Parameters**:
    1. `recipients` *(object or JSON string, required)*: Each key is a transparent P2PKH/P2SH address (never an Exchange `EXX...` address — consensus rejects direct Spark-to-Exchange outputs), a Spark address, or `@<sparkname>`.
        - `amount` *(numeric or string, required)*: Amount in FIRO.
        - `subtractFee` *(boolean, **required**)*: Must be present on every entry (camelCase `"subtractFee"`). Omitting it returns `RPC_INVALID_PARAMETER` (`-8`).
        - `memo` *(string, optional, Spark recipients only)*: UTF-8 string up to `31` bytes.
- **Returns**: Single transaction ID string (`"<txid>"`).

#### `spendsparksplit`

Uses the exact same `recipients` schema as `spendspark`, but splits the payment across multiple single-input Spark transactions when no single Spark coin covers the amount (introduced during the temporary single-input restriction prior to Spark V2). Always returns a JSON array of txid strings `["<txid>", ...]`, even when only one transaction is created.

#### `sendsparkmany`

Provides a `sendmany`-compatible signature for spending from the Spark balance to transparent addresses, Spark addresses, or Spark Names:

```text
sendsparkmany "fromaccount" {"<address>": <amount>, ...} ( "comment" ["<subtractFeeFromAddress>", ...] )
```

- `fromaccount` *(string, required)*: Deprecated; pass `""`.
- `amounts` *(object, required)*: Maps addresses (transparent, Spark, or Spark Name) to FIRO amounts.
- `comment` *(string, optional)*: Local wallet comment.
- `subtractfeefrom` *(array of strings, optional)*: Recipient addresses from which the fee is split and deducted.
- **Returns**: Transaction ID string.

#### `dumpsparkviewkey`

Takes no parameters. Returns the wallet's serialized **Spark Full View Key** as a string. Anyone holding this key can decrypt incoming Spark coins and detect when they are spent (via linking tags), but cannot spend funds.

#### `signmessagewithsparkaddress` & `verifymessagewithsparkaddress`

Creates and verifies zero-knowledge ownership proofs binding an arbitrary message (prefixed with `"Zcoin Signed Message:\n"`) to a Spark address without revealing the spend key:

```text
signmessagewithsparkaddress "<sparkaddress>" "<message>"
# -> "<hex-ownership-proof>"

verifymessagewithsparkaddress "<sparkaddress>" "<hex-ownership-proof>" "<message>"
# -> true | false
```

### Spark Names

Spark Names are registered, renewed, and transferred inside `TRANSACTION_SPARK` / `TRANSACTION_SPARK_V2` extra payloads (not `TRANSACTION_ALIAS`, which is rejected). Names are 1–20 characters (`0-9`, `A-Z`, `a-z`, `-`, `.`), case-insensitive, valid for 1–15 years (`210,240` blocks/year), with up to `1024` bytes of `additionalInfo`.

#### `getsparknamedata`

```text
getsparknamedata "<sparkname>"
```

Returns:

```json
{
  "address": "sm1...",
  "validUntil": 1650000,
  "additionalInfo": "optional metadata"
}
```

#### `registersparkname`

Registers a new Spark Name, renews an existing one owned by the wallet, or completes a transfer from another owner:

```text
# New registration or renewal
registersparkname "<name>" "<sparkaddress>" <years> ( "<additionalData>" )

# Transfer completion (submitted by the buyer/new owner)
registersparkname "<name>" "<newsparkaddress>" <years> "<oldsparkaddress>" "<transferproof>" ( "<additionalData>" )
```

Returns the Spark spend txid that pays the annual fee (`1,000` / `100` / `10` / `1` FIRO/yr by length) to the Community Fund.

#### `requestsparknametransfer` & `transfersparkname`

Two-party ownership transfer handshake:

1. **New owner** runs `requestsparknametransfer "<name>" "<newsparkaddress>" <years> "<oldsparkaddress>" ( "<additionalData>" )` → returns a 32-byte hex `requestHash`.
2. **Current owner** verifies the parameters and runs `transfersparkname "<oldsparkaddress>" "<requestHash>"` (wallet unlocked) → returns a serialized hex `transferproof` (`spark::OwnershipProof`).
3. **New owner** submits `registersparkname "<name>" "<newsparkaddress>" <years> "<oldsparkaddress>" "<transferproof>" ( "<additionalData>" )` to finalize the transfer on-chain.

### Exchange addresses and UTXO maintenance

#### `getnewexchangeaddress` *(hidden category)*

```text
getnewexchangeaddress ( "<existing-p2pkh-address>" )
```

- With **no arguments**: pulls a new key from the keypool and returns its Exchange-encoded address (`EXX...` mainnet, `EXT...` testnet, `EXD...` devnet, `EXR...` regtest; script `OP_EXCHANGEADDR (0xe0) + P2PKH`).
- With **one argument**: validates an existing transparent P2PKH address and returns the Exchange-encoded representation of the same `CKeyID` (rejects P2SH and already-Exchange addresses).

Consensus forbids coinbase transactions and all Spark mint/spend transactions from paying `OP_EXCHANGEADDR` outputs directly.

#### `consolidateaddress`

Safely consolidates confirmed, spendable, unlocked UTXOs belonging to a single transparent address back into that same address while automatically excluding known masternode collateral outpoints:

```text
consolidateaddress "<address>" ( dryrun )
```

- `dryrun` defaults to `true` (safe preview without unlocking the wallet or broadcasting). Set `false` to sign and submit one batch.
- Returns `{address, dryrun, eligible_outputs, inputs, amount, fee, size, size_limited}` plus `txid` and `remaining_outputs` when `dryrun=false`.

### Evolution, LLMQs, Znodes, Sporks, and FiroPoW mining

#### `bls`

Operates on Firo's **BLS12-381 Legacy** scheme (`32`-byte secret key, `48`-byte public key):

- `bls generate` → `{"secret": "<hex>", "public": "<hex>"}` (use `secret` in `-znodeblsprivkey=<hex>`).
- `bls fromsecret "<hex>"` → derives the matching `public` key from an existing BLS secret key.

#### `protx`

Manages DIP0003 deterministic masternodes (`1,000 FIRO` collateral):

| Subcommand | Purpose |
| --- | --- |
| `protx register` | Build, sign, and broadcast a `ProRegTx` referencing an existing 1,000 FIRO collateral UTXO. |
| `protx register_fund` | Create the 1,000 FIRO collateral UTXO and `ProRegTx` in one transaction. |
| `protx register_prepare` | Build an unsigned `ProRegTx` + `signMessage` for external/hardware-wallet signing. |
| `protx register_submit` | Attach an external collateral signature to a prepared `ProRegTx` and broadcast. |
| `protx list (type detailed height)` | List `registered`, `valid`, or `wallet` masternodes (`detailed=true` returns full JSON objects). |
| `protx info "<proTxHash>"` | Full state (`service`, `registeredHeight`, `PoSePenalty`, `PoSeBanHeight`, keys, payout) for one masternode. |
| `protx update_service` | Broadcast `ProUpServTx` to update `ipAndPort`, operator payout address, or revive a PoSe-banned masternode. |
| `protx update_registrar` | Broadcast `ProUpRegTx` (signed by owner key) to change operator BLS key, voting key, or payout address. |
| `protx revoke` | Broadcast `ProUpRevTx` (signed by operator BLS key) to revoke operator service. |
| `protx diff <baseBlock> <block>` | Return a deterministic masternode list diff and Merkle proof between two heights. |

#### `quorum`

Inspects Long-Living Masternode Quorums (`llmq_50_60` InstantSend, `llmq_400_60` ChainLocks, `llmq_400_85` on mainnet):

| Subcommand | Purpose |
| --- | --- |
| `quorum list (count)` | Active quorum hashes grouped by LLMQ type. |
| `quorum info <llmqType> "<quorumHash>" (includeSkShare)` | Quorum height, members, valid bitset, `quorumPublicKey`, and commitment hash. |
| `quorum dkgstatus (detail_level)` | Local DKG session progress on a masternode (`0`–`2`). |
| `quorum memberof "<proTxHash>" (scanQuorumsCount)` | Quorums in which a masternode participates. |
| `quorum sign`, `hasrecsig`, `getrecsig`, `isconflicting` | Threshold signature inspection and testing. |
| `quorum dkgsimerror <type> <rate>` | Simulate DKG faults on test networks. |

#### `spork`

- `spork list` returns `{"blockchain": [...], "mempool": [...]}` listing active feature-disabling or limiting sporks.
- Evo sporks were **sunsetted on mainnet at block `1,028,515`**; new spork broadcasts are only relevant on test/dev networks.

#### `znode` / `evoznode` and `znodelist` / `evoznodelist`

- `znode status`: When running with `-znode=1`, returns the local masternode's `outpoint`, `service`, `proTxHash`, collateral details, and deterministic state.
- `znode count`: Total and enabled masternode counts.
- `znode outputs`: Lists wallet UTXOs of exactly `1,000 FIRO` eligible as masternode collateral.
- `znode current` / `znode winner` / `znode winners (count filter)`: Inspects deterministic masternode payment schedules.
- `znodelist (mode filter)`: Lists all registered masternodes in `json`, `full`, `info`, `status`, `addr`, `payee`, `owneraddress`, `votingaddress`, `pubkeyoperator`, `lastpaidblock`, or `lastpaidtime` format.

#### `pprpcsb`

Submits a FiroPoW (`ProgPoW 0.9.4`) solution found by a GPU miner (such as Firominer in `getwork://` solo mode):

```text
pprpcsb "<header_hash>" "<mix_hash>" "<nonce>"
```

All three arguments are hex strings matching the candidate work issued by `firod`.

---

## `instantlock` and `chainlock` fields on standard RPCs

Firo adds LLMQ finality booleans directly to standard block, mempool, and transaction responses so exchanges and merchants can accept 0-conf InstantSend or 1-conf ChainLock finality without querying quorums manually:

| RPC method | Added fields | Notes |
| --- | --- | --- |
| `getblock` (`verbosity >= 1`) | `chainlock` (block level); `instantlock` on each tx when `verbosity = 2` | `chainlock` is reported once at block level, not repeated on nested transactions. |
| `getblockheader` (`verbose = true`) | `chainlock` | `true` once a valid `CLSIG` covers `(height, blockhash)`. |
| `getmempoolentry` / `getrawmempool` (`verbose = true`) | `instantlock` | `true` if the mempool transaction has a verified InstantSend lock (works for both transparent and Spark spends). |
| `getrawtransaction` (`verbose = true` / `1`) | `instantlock`, `chainlock` | `chainlock` reflects the containing block's ChainLock state (`false` if unconfirmed). |
| `gettransaction`, `listtransactions`, `listsinceblock` | `instantlock`, `chainlock` | Available for wallet `send` and `receive` entries. |

## Next steps

- Try these commands live in [Your first JSON-RPC call](first-rpc-call.md).
- Pair JSON-RPC with push notifications in [REST, ZeroMQ, and hooks](rest-and-zmq.md).
- Review Spark wire formats and Evo consensus rules in [Spark protocol](../protocol/spark.md) and [Evolution and LLMQs](../protocol/evo-and-llmq.md).
- Configure `firod` flags in the [`firod` configuration reference](../reference/firod-config.md).

*[RPC]: remote procedure call
*[UTXO]: unspent transaction output
*[LLMQ]: long-living masternode quorum
*[DKG]: distributed key generation
*[PoSe]: Proof of Service
*[BLS]: Boneh-Lynn-Shacham
*[WIF]: Wallet Import Format
*[RBF]: replace-by-fee
*[ACL]: access control list
