---
description: End-to-end guide for integrating FIRO into a cryptocurrency exchange or custodial platform, covering Exchange addresses, ChainLocks, withdrawals, consolidation, and upgrades.
---

# Exchange and custodial integration

!!! info "Applies to"
    Firo Core `v0.14.18.2` (Checked December 2026).

!!! abstract "In short"
    Issue `EXX...` deposit addresses via `getnewexchangeaddress`, monitor deposits using `chainlock: true` for 1-confirmation finality with a PoW fallback when ChainLocks are inactive, support transparent and optionally Spark (`sm1...`) withdrawals by checking both `isvalid` and `isvalidSpark`, and consolidate fragmented UTXOs with `consolidateaddress`.

## Deposit addresses (`EXX...`)

Exchanges and regulated custodians should issue **Exchange addresses** (`EXX...` on mainnet) for customer deposits rather than standard `a...` P2PKH addresses.

```bash
# Generate a fresh Exchange deposit address from the wallet keypool
firo-cli getnewexchangeaddress

# Or convert an existing wallet P2PKH address to its Exchange address form
firo-cli getnewexchangeaddress "aYourExistingTransparentAddr..."
```

An Exchange address encodes the same 20-byte `Hash160(pubkey)` as a P2PKH address with a 3-byte Base58Check prefix (`0x01 0xb9 0xbb` on mainnet, `0x01 0xb9 0xb1` testnet, `0x01 0xb9 0x8e` devnet, `0x01 0xb9 0xac` regtest). On-chain, outputs paying an Exchange address use a 26-byte script:

```text
OP_EXCHANGEADDR (0xe0) OP_DUP OP_HASH160 <20-byte pubkey hash> OP_EQUALVERIFY OP_CHECKSIG
```

### Why consensus blocks direct Spark-to-`EXX` deposits

Since mainnet block `819,300`, Firo consensus enforces two rules on `OP_EXCHANGEADDR` outputs:

1. **No direct Spark transactions**: Any Spark transaction (`TRANSACTION_SPARK = 9` or `TRANSACTION_SPARK_V2 = 11`—both mints and spends) with an `OP_EXCHANGEADDR` output is invalid at consensus and rejected by mempools and blocks.
2. **No coinbase payouts**: Coinbase transactions cannot pay an `OP_EXCHANGEADDR` output directly (miners cannot point block rewards straight to an exchange deposit address).

Spending an `OP_EXCHANGEADDR` output back out of the exchange's hot wallet uses a normal P2PKH `scriptSig` (`<sig> <pubkey>`)—`OP_EXCHANGEADDR` behaves as a no-op during script evaluation, so custody sweep and withdrawal tooling requires no custom signing logic.

```mermaid
flowchart LR
    S["User Spark balance (sm1...)"] -->|"Blocked by consensus"| EX["Exchange deposit (EXX...)"]
    S -->|"1. Unshield to transparent"| T["User transparent address (a...)"]
    T -->|"2. Transparent send"| EX
```

### User-facing deposit notice

Because every direct Spark spend to an `EXX...` address is rejected by the network (and by compliant wallets), display a clear deposit notice next to the user's `EXX...` address:

- State that deposits must come from a **transparent** address (`a...`), not directly from a Spark balance and not directly from mining coinbase payouts.
- Explain that users holding Spark funds must first send them to their own transparent address (`a...`) and then send from that transparent address to the `EXX...` deposit address.

See [Exchange addresses](../../user/privacy/exchange-addresses.md) for the user-facing explanation.

## Deposit monitoring and confirmation policy

### Detecting incoming deposits

Combine push notifications with state polling so missed callbacks cannot cause missed deposits:

1. **Real-time trigger**: Subscribe to [ZMQ `hashblock`](../api/rest-and-zmq.md) (`-zmqpubhashblock=tcp://127.0.0.1:28332`) or configure `-blocknotify` / `-walletnotify` in `firo.conf`.
2. **State reconciliation**: On each new block (and on service restart), call `listsinceblock <last_processed_blockhash>` to retrieve all wallet transactions since the last cursor. For individual transaction verification, call `gettransaction <txid>` (or `listtransactions`).
3. **Performance flag**: For high-volume exchange wallets that do not run masternodes on the same wallet, set `skipmnpayoutcheck=1` in `firo.conf` to skip per-transaction masternode payout checks in `listtransactions`, `listsinceblock`, and `gettransaction`.

### Using `chainlock` and `instantlock`

Every transaction object returned by `gettransaction`, `listtransactions`, and `listsinceblock` includes two Firo-specific boolean fields alongside `confirmations`:

```json
{
  "txid": "a1b2c3...",
  "confirmations": 1,
  "instantlock": true,
  "chainlock": true,
  "blockhash": "000000...",
  "blockheight": 1412345,
  "details": [
    {
      "address": "EXX...",
      "category": "receive",
      "amount": 25.00000000
    }
  ]
}
```

Recommended deposit state machine:

| Observed state | Recommended exchange action |
| --- | --- |
| `confirmations == 0` and `instantlock == false` | Display as **Pending (unconfirmed)**. Do not credit. |
| `confirmations == 0` and `instantlock == true` | Display as **Pending (InstantSend locked)**. Safe for UI reassurance; wait for block inclusion before trading/withdrawal credit. |
| `confirmations >= 1` and `chainlock == true` | **Credit as final.** The block is finalized by the `llmq_400_60` masternode quorum; deeper reorganizations are rejected by consensus. |
| `confirmations >= 1` and `chainlock == false` | **Fallback mode.** Do not credit at 1 confirmation. Wait until either `chainlock` flips to `true` or `confirmations >= 6` (or `>= 12` for high-value deposits, ~15–30 minutes at 2.5-minute block spacing). |

!!! warning "Never credit on `confirmations >= 1` without checking `chainlock`"
    ChainLocks can pause temporarily if a masternode quorum fails to form or during network disruption. Checking `chainlock == true` ensures 1-confirmation crediting only happens when finality is cryptographically verified, while automatically falling back to PoW depth if ChainLocks are inactive.

### Reorg and double-spend handling

- Store the `blockhash` alongside each credited deposit and check `listsinceblock` using a cursor a few blocks behind the tip (or track `confirmations < 0` on `gettransaction`) to catch orphaned un-ChainLocked blocks.
- Ignore transactions with `confirmations < 0` (conflicted/orphaned) and verify `category == "receive"` and `amount > 0` for each entry in `details`.
- For non-Exchange deposits (if supporting legacy `a...` addresses), remember that coinbase outputs require `100` confirmations (`COINBASE_MATURITY = 100`) before they are spendable.

## Withdrawals

### Address validation

Validate every user-supplied withdrawal destination against the active network before queuing a withdrawal.

If validating via `firod`'s `validateaddress` RPC, check **both** keys because `firod` returns different fields for transparent versus Spark addresses:

```python
resp = rpc.call("validateaddress", [dest_address])
is_transparent = resp.get("isvalid", False)
is_spark = resp.get("isvalidSpark", False)

if not (is_transparent or is_spark):
    raise ValueError("Invalid Firo address for active network")
```

If validating offline in application code:

- **Base58Check** (P2PKH, P2SH, Exchange): verify the double-SHA-256 4-byte checksum and enforce the network version byte(s):
  - Mainnet P2PKH: `0x52` (21-byte payload -> `a...` or `Z...`)
  - Mainnet P2SH: `0x07` (21-byte payload -> `3...` or `4...`)
  - Mainnet Exchange: `0x01 0xb9 0xbb` (23-byte payload -> `EXX...`)
- **Spark Bech32m**: verify Bech32m checksum (`const = 0x2bc830a3`), HRP matching the network (`sm` mainnet, `st` testnet, `sd` devnet, `sr` regtest), and 144-character total length (84-byte payload).

!!! tip "Transparent vs Spark withdrawals"
    - **Transparent withdrawals** (`a...`, `3...`, `EXX...`): send directly from the transparent hot wallet using `sendtoaddress` or `sendmany`. These are standard transparent transactions and work to all transparent address types, including other exchanges' `EXX...` addresses.
    - **Spark withdrawals** (`sm1...`): if an exchange supports withdrawing directly to user Spark addresses, `mintspark` mints transparent hot-wallet UTXOs into Spark outputs (`mintspark '{"sm1...": {"amount": 10.5}}'`), or `spendspark` spends from a Spark hot-wallet balance. Note that Spark transparent-output unshielding is capped at `50,000 FIRO` per transaction and `100,000 FIRO` per block, whereas transparent-to-Spark minting has no unshielding cap.

### Fee estimation

Use `estimatefee <nblocks>` (for example `estimatefee 2` or `estimatefee 6`). Because Firo blocks are rarely full, `estimatefee` may return `-1` when the node lacks sufficient mempool fee samples; always apply a safe floor such as `0.00001` FIRO/kB (`DEFAULT_MIN_RELAY_TX_FEE`) or `0.0002` FIRO/kB (`DEFAULT_FALLBACK_FEE`). Set `-maxtxfee` appropriately on high-fanout batch withdrawal nodes so large `sendmany` payouts are not aborted by the default `10 FIRO` cap (`DEFAULT_TRANSACTION_MAXFEE`).

## UTXO consolidation (`consolidateaddress`)

Hot wallets that receive many small customer deposits accumulate fragmented UTXOs, increasing withdrawal sizes and CPU load during coin selection. Firo Core `v0.14.18.2` provides the built-in `consolidateaddress` RPC to merge confirmed, spendable, unlocked UTXOs on a single transparent address back to that same address in size-bounded batches:

```bash
# 1. Preview a consolidation batch (dryrun defaults to true)
firo-cli consolidateaddress "EXXYourHotWalletAddress..." true

# 2. Execute one consolidation batch (wallet must be unlocked)
firo-cli consolidateaddress "EXXYourHotWalletAddress..." false
```

Key properties verified from `src/wallet/rpcwallet.cpp`:

- **Safe by default**: `dryrun` defaults to `true`, returning `eligible_outputs`, `inputs`, `amount`, `fee`, `size`, and `size_limited` without signing or broadcasting.
- **No cross-address mixing**: Only confirmed, spendable, unlocked outputs on that exact address are used; the fee is deducted from the consolidated output.
- **Collateral protection**: Known masternode `1,000 FIRO` collateral outputs are automatically excluded even if unlocked.
- **Iterative batching**: When `size_limited` is `true`, repeat the call (checking `remaining_outputs`) until all UTXOs are consolidated.

For sweeping multiple customer deposit addresses into a central hot/cold address, build batched raw transactions (`createrawtransaction` -> `signrawtransaction` -> `sendrawtransaction`) or use `sendmany` with `subtractfeefromamount` during low-traffic windows.

## Mandatory hard-fork operational checklist

Firo upgrades consensus rules via height-activated hard forks. Exchanges should maintain an operational runbook for every release marked **mandatory**:

1. **Track release feeds**: Monitor [firoorg/firo Releases](https://github.com/firoorg/firo/releases) and [`@fironews`](https://t.me/fironews) for activation heights and minimum protocol versions.
2. **Verify binaries**: Check `SHA256SUMS` against the official release signing key (`0186 454D 63E8 3D85 EF91 DE4E 1290 A1D0 FA7E E109`). See [Verify downloads](../../user/security/verify-downloads.md).
3. **Stage on testnet**: Test deposit detection, `validateaddress`, `gettransaction`, withdrawals, and any custom tx parsers against testnet before the mainnet height.
4. **Pause deposits/withdrawals around activation if needed**: Upgrade `firod` well before the activation block height; verify `getnetworkinfo` `subversion` and `getblockchaininfo` `blocks`/`headers` after restart.
5. **Confirm post-fork health**: After the activation height passes, verify `chainlock: true` on new blocks and confirm `znsync status` reports `IsSynced: true` before reopening automated withdrawals.

## Next steps

- [Production node operations](../operate/production-node.md)
- [JSON-RPC API reference](../api/firod-json-rpc.md)
- [REST and ZMQ](../api/rest-and-zmq.md)
- [Network and address reference](../reference/index.md)
- [Upgrades and hard forks](../../user/run/upgrades.md)

*[BIP]: Bitcoin Improvement Proposal
*[CLSIG]: ChainLock signature
*[HRP]: human-readable part
*[LLMQ]: Long-Living Masternode Quorum
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[PoW]: Proof-of-Work
*[RPC]: remote procedure call
*[UTXO]: unspent transaction output
*[ZMQ]: ZeroMQ
