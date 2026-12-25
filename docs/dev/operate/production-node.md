---
description: Running firod v0.14.18.2 in production with systemd hardening, secure RPC auth, database and index tuning, pruning, Tor, ZMQ, backups, and safe shutdown.
---

# Production `firod` node

!!! info "Applies to"
    Firo Core `v0.14.18.2` on Linux (Checked December 2026).

!!! abstract "In short"
    Run `firod` under a dedicated unprivileged `firo` user with `systemd` (`-daemon=0`, `LimitNOFILE=65536`), keep plain-HTTP RPC bound to loopback with `rpcauth` or `.cookie`, tune `dbcache` and optional indexes to match the workload, and always allow clean shutdown so Spark batch-verification state flushes safely.

## System user and directory layout

Isolate `firod` from login users and other services:

```bash
sudo useradd --system --home-dir /var/lib/firo --create-home --shell /usr/sbin/nologin firo
sudo mkdir -p /etc/firo /var/lib/firo
sudo chown -R firo:firo /var/lib/firo
sudo chmod 0750 /etc/firo /var/lib/firo
```

Keep configuration in `/etc/firo/firo.conf` (root-owned, group `firo`, mode `0640`) and blockchain/wallet state in `/var/lib/firo`.

## Hardened `systemd` unit

Create `/etc/systemd/system/firod.service` following the production pattern used by `node.firo.one`—running in the foreground (`-daemon=0 -printtoconsole`, `Type=exec`) so `systemd` tracks the real process directly and captures logs in `journald` without PID-file races:

```ini
[Unit]
Description=Firo Core daemon
After=network-online.target
Wants=network-online.target

[Service]
User=firo
Group=firo
Type=exec
ExecStart=/usr/local/bin/firod -daemon=0 -printtoconsole -conf=/etc/firo/firo.conf -datadir=/var/lib/firo -pid=/run/firod/firod.pid
ExecStop=/usr/local/bin/firo-cli -conf=/etc/firo/firo.conf -datadir=/var/lib/firo stop
RuntimeDirectory=firod
RuntimeDirectoryMode=0750

Restart=on-failure
RestartSec=10
TimeoutStartSec=120
TimeoutStopSec=600

# File descriptor headroom for LevelDB + >=125 P2P peers
LimitNOFILE=65536

# Kernel and filesystem hardening
PrivateTmp=true
ProtectSystem=full
NoNewPrivileges=true
PrivateDevices=true
MemoryDenyWriteExecute=true

[Install]
WantedBy=multi-user.target
```

!!! note "Generous `TimeoutStopSec`"
    Give `firod` at least `600` seconds (`TimeoutStopSec=600`) to shut down. During `Shutdown()`, `firod` finalizes and verifies any pending Spark batch proofs (`VerifyPendingSparkBatch`), flushes `chainstate`, `evodb`, and `wallet.dat`, and writes `mempool.dat`. Killing `firod` mid-flush can leave a Spark recovery marker that forces a full `-reindex` on the next boot.

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now firod
sudo journalctl -u firod -f
```

## Production `firo.conf`

A baseline `/etc/firo/firo.conf` for an exchange, ElectrumX backend, or merchant node:

```ini
# Network and RPC server
server=1
listen=1
port=8168
maxconnections=125

# Plain-HTTP RPC bound strictly to loopback
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
rpcport=8888
# Generate with share/rpcuser/rpcuser.py (preferred over plaintext rpcpassword)
rpcauth=svc_firo:<salt>$<hmac_sha256_hash>
rpcthreads=8
rpcworkqueue=64

# Database and mempool
dbcache=1024
maxmempool=300

# Indexes (txindex=1 is already the default in firod)
txindex=1

# Logging hygiene
shrinkdebugfile=1
logtimestamps=1
```

### RPC authentication: `rpcauth` vs `.cookie`

- **Same-host CLI and local daemons**: Whenever `rpcpassword` is not set (even when `rpcauth` lines are configured), `firod` automatically creates a random `.cookie` file (`__cookie__:<64-hex>`) in the network data directory with mode `0600` (deleted on clean exit). Local `firo-cli` (including `ExecStop` above) reads it automatically.
- **External services (ElectrumX, BTCPay, exchange worker)**: Use `rpcauth=<user>:<salt>$<hash>` (generated with `share/rpcuser/rpcuser.py` from the Firo source tree) so the plaintext password never sits in `firo.conf`. Multiple `rpcauth=` lines are supported for per-service credentials.
- **Transport security**: `firod` serves JSON-RPC over **plain HTTP only** (`-rpcssl` fails at startup with `"SSL mode for RPC (-rpcssl) is no longer supported."`). Never bind `rpcbind` to a public interface; for remote clients, tunnel over WireGuard, Tailscale, or SSH local port forwarding (`ssh -L 8888:127.0.0.1:8888 ...`).

## Database cache, indexes, and pruning

### `dbcache`

Default `dbcache` is `450` MiB (`nMinDbCache = 4`, `nMaxDbCache = 16384` on 64-bit hosts). During initial block download (IBD) or `-reindex`, raising `dbcache=2048` or `dbcache=4096` (on hosts with >= 8–16 GB RAM) significantly reduces LevelDB write amplification. Return it to `512`–`1024` MiB after sync if RAM is shared with other services.

### Optional blockchain indexes

| Flag | Default | Use case |
| --- | --- | --- |
| `txindex=1` | **`1` (ON)** | Required for `getrawtransaction` on arbitrary txids, masternodes (`znode=1`), and `electrumx-firo`. |
| `addressindex=1` | `0` | Enables `getaddressbalance`, `getaddressdeltas`, `getaddressmempool`, `getaddresstxids`, `getaddressutxos` (block explorers). |
| `spentindex=1` | `0` | Enables `getspentinfo` to look up the spending txid/input of any outpoint (block explorers). |
| `timestampindex=1` | `0` | Enables `getblockhashes` by Unix timestamp range (block explorers). |
| `mobile=1` | `0` | Keeps additional Spark metadata in the block index for mobile RPC queries (`getsparkanonymityset*`). |

Enabling any index on an already-synced node requires a restart with `-reindex` (or `-reindex-chainstate` when toggling `-txindex`).

### Pruning (`prune=`)

Because `txindex=1` is enabled by default in Firo Core, **enabling `-prune` fails at startup unless `txindex=0` is set explicitly**:

```ini
txindex=0
prune=550
```

- Minimum automatic prune target is `550` MiB (`MIN_DISK_SPACE_FOR_BLOCK_FILES`).
- `prune=1` enables manual pruning via `pruneblockchain <height>`.
- Pruning is incompatible with `-txindex`, `-rescan`, masternode mode (`-znode=1`), and `electrumx-firo`. Reverting from pruned to unpruned requires `-reindex` and re-downloading the full chain.

## Tor Quickstart vs external Tor control

`firod` `v0.14.18.2` supports two Tor modes:

### Embedded Tor Quickstart (`torsetup=1`)

Firo Core links Tor `0.4.9.11` in-process. Setting `torsetup=1`:

- Starts an embedded Tor thread inside `firod`, stores state under `<datadir>/tor/` (including the hidden service under `<datadir>/tor/onion/`), listens on SOCKS port `127.0.0.1:9050`, and binds a dedicated local ephemeral port for inbound onion peers so they are classified as `NET_ONION` rather than `127.0.0.1`.
- Routes IPv4, IPv6, and onion outbound connections through the embedded Tor proxy.
- **Operational caveat**: As noted in `src/init.cpp`, embedded Tor does not configure a Tor control port and runs a blocking `tor_main()` loop until process exit. It is convenient for desktop/personal nodes, but production servers generally prefer an external system `tor` daemon.

### External Tor daemon (recommended for servers)

Run the OS `tor` package separately with `ControlPort 9051` and `CookieAuthentication 1`, add the `firo` user to the Tor control group (`debian-tor` or `tor`), and configure `firo.conf`:

```ini
# Route onion peers (or all peers via proxy=) through external Tor
onion=127.0.0.1:9050
listenonion=1
torcontrol=127.0.0.1:9051

# Optional: Tor-only node (no clearnet outbound connections)
# proxy=127.0.0.1:9050
# onlynet=onion
```

Never combine `torsetup=1` with a system `tor` daemon also bound to port `9050`—they will collide on `127.0.0.1:9050`.

## ZMQ and notify callbacks

For event-driven indexers, wallets, or payment processors, enable ZeroMQ publishers in `firo.conf` (bind to loopback only):

```ini
zmqpubhashblock=tcp://127.0.0.1:28332
zmqpubhashtx=tcp://127.0.0.1:28332
```

All four ZMQ topics (`zmqpubhashblock`, `zmqpubhashtx`, `zmqpubrawblock`, `zmqpubrawtx`) are supported; see [REST and ZMQ](../api/rest-and-zmq.md). Alternatively, use `-blocknotify=<cmd>` and `-walletnotify=<cmd>` (where `%s` expands to the block hash or txid, and `%t` in `-walletnotify` expands to `'spark'` or `'regular'`).

## Wallet disabling and backups

- **Wallet-free nodes** (masternodes, public ElectrumX backends, block explorers): set `disablewallet=1` so no `wallet.dat` is created or loaded.
- **Hot-wallet nodes** (exchanges, BTCPay Server):
  - Never copy `wallet.dat` with `cp` while `firod` is running; Berkeley DB writes are not atomic across raw file copies. Use the online RPC `backupwallet "/secure/backup/wallet-$(date +%F).dat"` instead.
  - Record and store the BIP39 recovery phrase offline in addition to encrypted `wallet.dat` backups (remember `wallet.dat` also holds labels, Spark mint metadata, and imported keys).
  - Verify `getwalletinfo` shows `hdchainid` / expected keypool size after backup restores.

## Clean shutdown and Spark reindex recovery (`v0.14.18.2`)

During initial sync or `-reindex`, `firod` uses `-batching=1` (on by default) to batch-verify historical Spark proofs faster. In `v0.14.18.2`:

- If a node crashes or is hard-killed (`SIGKILL`) while a Spark proof batch is still unverified, a recovery marker remains on disk.
- On the next start, `firod` detects the marker (`BatchProofContainer::HasRecoveryMarker()`), logs the recovery notice, automatically forces `-batching=0` and `-reindex=1`, and re-verifies Spark proofs block by block to guarantee chainstate integrity.
- Clean shutdown via `firo-cli stop` or `SIGTERM` (from `systemctl stop firod`) verifies the pending Spark batch before flushing `chainstate`, allowing an interrupted `-reindex` to resume cleanly without corruption.

## Next steps

- [Firo Core configuration reference](../reference/firod-config.md)
- [ElectrumX-Firo server](electrumx-server.md)
- [Exchange and custodial integration](../integrate/exchange.md)
- [REST and ZMQ](../api/rest-and-zmq.md)

*[BIP]: Bitcoin Improvement Proposal
*[HTTP]: Hypertext Transfer Protocol
*[IBD]: initial block download
*[P2P]: peer-to-peer
*[PID]: process identifier
*[RPC]: remote procedure call
*[SOCKS]: Socket Secure
*[SSH]: Secure Shell
*[ZMQ]: ZeroMQ
