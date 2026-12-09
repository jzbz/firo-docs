---
description: "Operating Firo infrastructure in production: hardware profiles, firewall boundaries, monitoring commands, and mandatory hard-fork upgrades."
---

# Run infrastructure

Operating Firo Core, ElectrumX indexers, masternodes, and mining pools requires sizing hardware for Firo's indexes and Spark verification, isolating plain-HTTP RPC endpoints, monitoring Evo/LLMQ health alongside block height, and staying ahead of height-activated hard forks.

<div class="grid cards" markdown>

-   **[Production `firod` node](production-node.md)**

    ---

    Systemd hardening, `firo.conf` for production, RPC authentication, `dbcache` and index tuning, pruning, Tor Quickstart vs external Tor, ZMQ, backups, and clean shutdown.

-   **[ElectrumX-Firo server](electrumx-server.md)**

    ---

    Running `electrumx-firo` `v1.19.0` for Campfire, Campfire PWA, and Electrum-FIRO: Python >= 3.10 setup, environment variables, MTP proof stripping, DB tuning, and compaction.

-   **[Mining and pool infrastructure](mining-and-pools.md)**

    ---

    Solo mining with `firominer` `v1.6.0` (`getwork://`, `getblocktemplate`, `pprpcsb`, `coinbase_message`) and pool architecture for Stage 4 payouts, `IsTxSafeForMining`, and FiroPoW epoch clamping.

</div>

## Hardware and sizing profiles

| Profile | CPU | RAM | Storage (NVMe/SSD) | Notes |
| --- | --- | --- | --- | --- |
| **Pruned full node** (`txindex=0`, `prune=550`) | 2 vCPU | 4 GB | 25 GB+ | Suitable for lightweight validation or personal wallet; cannot serve ElectrumX or masternode roles. |
| **Production full node / exchange backend** (`txindex=1`) | 4 vCPU | 8 GB | 120 GB+ SSD | Default `txindex=1`, `dbcache=1024–2048`. Add extra disk space if enabling `addressindex`/`spentindex`/`timestampindex`. |
| **Masternode** (`znode=1`, `txindex=1`) | 2–4 vCPU | 4–8 GB | 120 GB+ SSD | Static routable IPv4 on port `8168`, `-maxconnections >= 125`, `-dandelion=0` (forced automatically). See [Hardware and hosting](../../user/masternodes/hardware-and-hosting.md). |
| **ElectrumX indexer** (`firod` + `electrumx-firo`) | 4+ vCPU | 16 GB | 250 GB+ NVMe | Unpruned `firod` (`txindex=1`) plus LevelDB/RocksDB index and `CACHE_MB=2000–4000`. |
| **Solo / pool mining node** | 4+ vCPU | 8–16 GB | 120 GB+ SSD | Low-latency peering, local `firod` RPC for `getblocktemplate` / `pprpcsb` / `submitblock`, plus 8 GB+ VRAM GPUs on mining rigs. |

## Network and firewall exposure

Keep the public attack surface minimal:

| Service | Default mainnet port | Public exposure | Rule |
| --- | --- | --- | --- |
| `firod` P2P | `8168/tcp` | Optional (required for masternodes) | Open `8168/tcp` only when running an inbound full node or masternode. |
| `firod` JSON-RPC / REST | `8888/tcp` | **Never** | Plain HTTP only (`-rpcssl` is removed). Bind to `127.0.0.1` or reach exclusively over WireGuard/Tailscale or an SSH tunnel. |
| `firod` ZMQ publishers | Operator-chosen (e.g. `28332/tcp`) | **Never** | Unauthenticated TCP pub/sub; bind to `127.0.0.1` or a private subnet. |
| `electrumx-firo` TCP / SSL / WSS | `50001`, `50002`, `50004` | Public (if serving wallets) | Prefer `ssl://:50002` and `wss://:50004` with valid TLS certificates (`wss://:50004` is required for Campfire PWA). |
| `electrumx-firo` admin RPC | `8000/tcp` | **Never** | Unauthenticated admin interface; bind strictly to `127.0.0.1:8000`. |

## Health monitoring

Poll these RPCs from monitoring probes (Prometheus exporter, Nagios/Icinga, or cron scripts):

```bash
# 1. Chain height, headers lag, and verification progress
firo-cli getblockchaininfo

# 2. Peer count and local version
firo-cli getnetworkinfo

# 3. Masternode list and LLMQ sync state (must report IsSynced: true)
firo-cli znsync status

# 4. Masternode operator status (on znode=1 hosts only)
firo-cli evoznode status

# 5. ChainLock lag check: compare best block vs latest ChainLocked block
TIP=$(firo-cli getbestblockhash)
firo-cli getblock "$TIP" | jq '{height, chainlock}'
```

Alert on:

- `blocks < headers - 2` sustained for more than 5 minutes.
- `znsync status` reporting `IsSynced: false` after initial sync completes.
- `chainlock: false` persisting for more than 3–5 consecutive blocks (~7.5–12.5 minutes), which indicates quorum degradation or local P2P isolation.
- On masternodes: `evoznode status` leaving `READY` or PoSe penalty rising above `0` (two missed LLMQ DKGs trigger a PoSe ban).

## Mandatory hard-fork upgrade procedure

Firo deploys consensus changes at fixed mainnet block heights. Follow a standard zero-surprise rollout for every mandatory release:

1. **Verify release provenance**: Download binaries from [firoorg/firo Releases](https://github.com/firoorg/firo/releases) (or build from the signed release tag) and verify `SHA256SUMS` against the official PGP key (`0186 454D 63E8 3D85 EF91 DE4E 1290 A1D0 FA7E E109`). See [Verify downloads](../../user/security/verify-downloads.md).
2. **Read release notes for reindex/config requirements**: Check whether the release requires `-reindex`, updates `firo.conf` options, or changes wallet/RPC fields.
3. **Stage on testnet first**: Upgrade testnet nodes and dependent services (`electrumx-firo`, BTCPay plugin, exchange daemons, pool stratum) ahead of mainnet activation.
4. **Perform a clean restart**: Stop `firod` gracefully (`systemctl stop firod` or `firo-cli stop`), swap binaries, start the service, and confirm `getnetworkinfo` `subversion` matches the new version.
5. **Verify post-activation finality**: After the activation height passes, confirm new blocks validate cleanly and receive `chainlock: true`.

## Next steps

- [Production `firod` node](production-node.md)
- [ElectrumX-Firo server](electrumx-server.md)
- [Mining and pool infrastructure](mining-and-pools.md)
- [Firo Core configuration reference](../reference/firod-config.md)
- [Upgrades and hard forks](../../user/run/upgrades.md)

*[DKG]: Distributed Key Generation
*[HTTP]: Hypertext Transfer Protocol
*[LLMQ]: Long-Living Masternode Quorum
*[NVMe]: Non-Volatile Memory Express
*[P2P]: peer-to-peer
*[PGP]: Pretty Good Privacy
*[PoSe]: Proof-of-Service
*[PWA]: Progressive Web App
*[RPC]: remote procedure call
*[SSD]: Solid-State Drive
*[TLS]: Transport Layer Security
*[ZMQ]: ZeroMQ
