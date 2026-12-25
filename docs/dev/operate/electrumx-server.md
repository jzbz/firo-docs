---
description: "Operating electrumx-firo v1.19.0 for Campfire, Campfire PWA, and Electrum-FIRO: installation, environment variables, MTP proof stripping, DB tuning, and maintenance."
---

# ElectrumX-Firo server

!!! info "Applies to"
    `electrumx-firo` `v1.19.0` (`firoorg/electrumx-firo`), Python `>= 3.10`, and Firo Core `v0.14.18.2` (Checked December 2026).

!!! abstract "In short"
    Install `electrumx-firo` in a Python `>= 3.10` virtual environment backed by a non-pruned `firod` (`txindex=1`), configure `COIN=Firo`, `DB_DIRECTORY`, `DAEMON_URL`, and `SERVICES` (including `wss://:50004` for Campfire PWA), and manage the running server with `electrumx_rpc` and `electrumx_compact_history`.

## Prerequisites and `firod` configuration

`electrumx-firo` requires a local (or low-latency private-network) `firod` node with:

- **Non-pruned storage** (`prune=0`, the default).
- **Full transaction index** (`txindex=1`, enabled by default in Firo Core).
- **JSON-RPC enabled** (`server=1`, `rpcauth=...` or `rpcuser`/`rpcpassword`, `rpcthreads >= 8`, `rpcworkqueue >= 64`).
- **Wallet disabled** (`disablewallet=1` recommended on dedicated indexer nodes).

### How `FiroMtpDaemon` handles historical MTP blocks

Between mainnet blocks `117,564` and `419,263`, Firo used the MTP Proof-of-Work algorithm, which attached `198,864` bytes of MTP proof data to each block header. `electrumx-firo` uses a dedicated daemon adapter (`FiroMtpDaemon` in `src/electrumx/server/daemon.py`) that inspects every raw block returned by `getblock <hash> false` and automatically strips the `198,864`-byte MTP proof payload (or the `16`-byte zeroed root marker if already stripped) before deserializing transactions and indexing headers. No special `firod` flag is needed—just point `DAEMON_URL` at a standard unpruned `firod` node.

## Installation (Python >= 3.10)

Install system dependencies for LevelDB (`plyvel`) and build `electrumx-firo` in an isolated virtual environment:

```bash
# Debian / Ubuntu system packages for LevelDB and Python venv
sudo apt-get update
sudo apt-get install -y python3 python3-venv python3-dev build-essential libleveldb-dev

sudo useradd --system --home-dir /var/lib/electrumx --create-home --shell /usr/sbin/nologin electrumx
sudo mkdir -p /opt/electrumx-firo /var/lib/electrumx/db
sudo chown -R electrumx:electrumx /opt/electrumx-firo /var/lib/electrumx

# Clone and install as the electrumx user
sudo -u electrumx git clone --branch 1.19.0 https://github.com/firoorg/electrumx-firo.git /opt/electrumx-firo
sudo -u electrumx python3 -m venv /opt/electrumx-firo/.venv
sudo -u electrumx /opt/electrumx-firo/.venv/bin/pip install --upgrade pip
sudo -u electrumx /opt/electrumx-firo/.venv/bin/pip install /opt/electrumx-firo
```

This installs three console scripts into `/opt/electrumx-firo/.venv/bin/`:

- `electrumx_server` — main indexer and client server.
- `electrumx_rpc` — local admin RPC client.
- `electrumx_compact_history` — offline history DB compactor.

Optional extras in `pyproject.toml`:

- `pip install '/opt/electrumx-firo[uvloop]'` for faster asyncio event-loop throughput on Linux.
- `pip install '/opt/electrumx-firo[ujson]'` or `'[rapidjson]'` for faster JSON serialization.
- `pip install '/opt/electrumx-firo[rocksdb]'` if selecting `DB_ENGINE=rocksdb` (requires `librocksdb-dev` and `Cython<3.0`).

## Environment variables

`electrumx-firo` reads configuration exclusively from environment variables (parsed in `src/electrumx/server/env.py`).

### Required and core variables

| Variable | Example / Default | Description |
| --- | --- | --- |
| `COIN` | `Firo` *(required)* | Selects `class Firo` (or `FiroTestnet` / `FiroRegtest` combined with `NET`). |
| `NET` | `mainnet` *(default)* | Network name: `mainnet`, `testnet`, or `regtest`. |
| `DB_DIRECTORY` | `/var/lib/electrumx/db` *(required)* | Path to store the LevelDB/RocksDB index. |
| `DAEMON_URL` | `http://user:pass@127.0.0.1:8888/` *(required)* | `firod` JSON-RPC URL (comma-separated URLs enable automatic failover). |
| `SERVICES` | `tcp://:50001,ssl://:50002,wss://:50004,rpc://127.0.0.1:8000` | Comma-separated listener specs (`tcp`, `ssl`, `ws`, `wss`, `rpc`). |
| `SSL_CERTFILE` | `/etc/letsencrypt/live/electrum.example.org/fullchain.pem` | Required whenever `ssl://` or `wss://` is present in `SERVICES`. |
| `SSL_KEYFILE` | `/etc/letsencrypt/live/electrum.example.org/privkey.pem` | Private key matching `SSL_CERTFILE`. |
| `REPORT_SERVICES` | `ssl://electrum.example.org:50002,wss://electrum.example.org:50004` | Public endpoints advertised to Electrum peers. Rejects `rpc://`, `localhost`, and private IPs when `PEER_ANNOUNCE=1`. |

!!! tip "Include `wss://:50004` for Campfire PWA"
    Browser-based wallets like [Campfire PWA](../../user/wallets/campfire.md) connect exclusively over TLS WebSockets (`wss://:50004`) using a publicly trusted certificate (such as Let's Encrypt). Desktop and mobile Campfire and Electrum-FIRO use `ssl://:50002` (or `tcp://:50001` on private networks).

### Obsolete variables rejected at startup

`Env.__init__` explicitly calls `self.obsolete(...)` and **exits with an error** if any of these legacy ElectrumX environment variables are set:

`HOST`, `TCP_PORT`, `SSL_PORT`, `RPC_HOST`, `RPC_PORT`, `REPORT_HOST`, `REPORT_TCP_PORT`, `REPORT_SSL_PORT`, `REPORT_HOST_TOR`, `REPORT_TCP_PORT_TOR`, `REPORT_SSL_PORT_TOR`, `MAX_SUBSCRIPTIONS`, `MAX_SUBS`, `MAX_SESSION_SUBS`, `BANDWIDTH_LIMIT`.

Replace all legacy host/port settings with `SERVICES` and `REPORT_SERVICES`, and replace bandwidth/subscription caps with the `COST_*` variables below.

### Database engine and DoS/performance tuning

| Variable | Default | Notes |
| --- | --- | --- |
| `DB_ENGINE` | `leveldb` | `leveldb` (`plyvel`, installed by default) or `rocksdb` (`python-rocksdb`). LevelDB is simpler to maintain; RocksDB can give lower read latency on large NVMe servers. |
| `CACHE_MB` | `1200` | In-memory write buffer in MiB. Raise to `2000`–`4000` during initial sync to dramatically cut flush counts and sync time, then lower if RAM is tight. |
| `MAX_SESSIONS` | `1000` | Maximum concurrent client connections. Automatically clamped to `RLIMIT_NOFILE - 350` if the OS file-descriptor limit is lower. |
| `COST_SOFT_LIMIT` | `1000` | Per-session cost budget before ElectrumX begins throttling requests (`REQUEST_SLEEP` default `2500` ms). |
| `COST_HARD_LIMIT` | `10000` | Per-session cost ceiling at which abusive clients are disconnected. Must be `>= COST_SOFT_LIMIT` (automatically bumped by `1` if equal and `> 0`). |
| `BANDWIDTH_UNIT_COST` | `5000` | Bytes per unit of bandwidth cost. |
| `MAX_SEND` / `MAX_RECV` | Coin defaults | Maximum single JSON-RPC message size sent/received. |
| `DAEMON_POLL_INTERVAL_BLOCKS` | `5000` | Milliseconds between `firod` tip polls. |
| `DAEMON_POLL_INTERVAL_MEMPOOL` | `5000` | Milliseconds between `firod` mempool polls. |
| `PEER_DISCOVERY` | `on` | `on`, `self`, or `off`. Set `off` and `PEER_ANNOUNCE=0` on private internal servers. |

## Running under `systemd`

Store environment variables in `/etc/electrumx-firo.env` (mode `0640`, group `electrumx`):

```ini
COIN=Firo
NET=mainnet
DB_DIRECTORY=/var/lib/electrumx/db
DAEMON_URL=http://svc_firo:your_rpc_password@127.0.0.1:8888/
SERVICES=tcp://:50001,ssl://:50002,wss://:50004,rpc://127.0.0.1:8000
SSL_CERTFILE=/etc/letsencrypt/live/electrum.example.org/fullchain.pem
SSL_KEYFILE=/etc/letsencrypt/live/electrum.example.org/privkey.pem
REPORT_SERVICES=tcp://electrum.example.org:50001,ssl://electrum.example.org:50002,wss://electrum.example.org:50004
CACHE_MB=2000
MAX_SESSIONS=1000
COST_SOFT_LIMIT=1000
COST_HARD_LIMIT=10000
```

Create `/etc/systemd/system/electrumx-firo.service`:

```ini
[Unit]
Description=ElectrumX-Firo server
After=network-online.target firod.service
Wants=firod.service

[Service]
User=electrumx
Group=electrumx
Type=simple
EnvironmentFile=/etc/electrumx-firo.env
ExecStart=/opt/electrumx-firo/.venv/bin/electrumx_server
ExecStop=/opt/electrumx-firo/.venv/bin/electrumx_rpc stop
Restart=on-failure
RestartSec=10
TimeoutStopSec=120
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

## Operations and maintenance

### Local admin RPC (`electrumx_rpc`)

`electrumx_rpc` connects to `localhost:8000` (or `-p <port>`):

```bash
# Server height, flush count, session counts, and DB stats
/opt/electrumx-firo/.venv/bin/electrumx_rpc getinfo

# List active client sessions and peer servers
/opt/electrumx-firo/.venv/bin/electrumx_rpc sessions
/opt/electrumx-firo/.venv/bin/electrumx_rpc peers

# Switch to a backup firod daemon reachable via loopback or an encrypted tunnel
# (Note: electrumx_rpc takes daemon_url on argv, so avoid shared shells and clear history)
/opt/electrumx-firo/.venv/bin/electrumx_rpc daemon_url "http://user:pass@127.0.0.1:8889/"

# Graceful shutdown
/opt/electrumx-firo/.venv/bin/electrumx_rpc stop
```

### History compaction (`electrumx_compact_history`)

ElectrumX tracks database flushes with a 16-bit counter (overflows at `65,536` flushes). Monitor `db_flush_count` in `electrumx_rpc getinfo` and run offline compaction well before approaching the limit (or periodically to reclaim disk space):

```bash
sudo systemctl stop electrumx-firo
sudo -u electrumx env COIN=Firo NET=mainnet DB_DIRECTORY=/var/lib/electrumx/db \
    /opt/electrumx-firo/.venv/bin/electrumx_compact_history
sudo systemctl start electrumx-firo
```

Compaction requires exclusive access to `DB_DIRECTORY` (never run it while `electrumx_server` is running) and can be safely interrupted and resumed if needed.

## Next steps

- [ElectrumX protocol and `spark.*` methods](../api/electrumx-protocol.md)
- [Production `firod` node](production-node.md)
- [Wallet support](../integrate/wallet-support.md)
- [Network and port reference](../reference/index.md)

*[DB]: database
*[DoS]: denial-of-service
*[MTP]: Merkle Tree Proof
*[NVMe]: Non-Volatile Memory Express
*[PWA]: Progressive Web App
*[RPC]: remote procedure call
*[TLS]: Transport Layer Security
*[WSS]: WebSocket Secure
