---
description: Run a Firo full node (firod) using the automated firo.one Linux installer or manual setup, configure port 8168, Tor Quickstart, and pruning.
---

# Run a Firo full node

!!! abstract "In short"
    A Firo full node (`firod`) independently verifies every block, transaction, Spark proof, and ChainLock without trusting third-party servers. You can set one up automatically on Linux with `https://firo.one/` or install verified binaries manually on Linux, macOS, or Windows.

!!! info "Applies to"
    Firo Core `v0.14.18.2` (Checked December 2026).

<div class="grid cards" markdown>

-   **[Upgrades and hard forks](upgrades.md)**

    ---

    Upgrade standalone nodes, masternodes, and wallets safely ahead of scheduled block-height activations.

-   **[Firo Core wallet](../wallets/firo-core.md)**

    ---

    Use the desktop GUI (`firo-qt`) backed by your own full node with full Spark and Spark Name support.

-   **[Command-line wallet](../wallets/command-line.md)**

    ---

    Control `firod` and manage transparent and Spark balances with `firo-cli`.

-   **[Production node operations](../../dev/operate/production-node.md)**

    ---

    Systemd hardening, monitoring, RPC isolation, and infrastructure deployment for operators and integrators.

</div>

## Why run `firod`

- **Independent consensus verification:** Your node validates every block header, FiroPoW work proof, Spark zero-knowledge proof, and LLMQ ChainLock locally instead of relying on an ElectrumX server or block explorer.
- **Stronger wallet privacy:** Light wallets reveal your IP address and address/script queries to remote servers. Backing your own wallet or personal [ElectrumX-Firo](../../dev/operate/electrumx-server.md) server with your own `firod` removes that third-party exposure.
- **Network resilience:** Full nodes with inbound port `8168` open relay blocks, transactions, and ChainLock signatures to peers and help new nodes complete Initial Block Download (IBD).
- **Required foundation for services:** Masternodes (`-znode=1`), solo mining (`getwork://`), BTCPay Server Firo Plugin, and ElectrumX-Firo all require a locally synced `firod`.

## Hardware, bandwidth, and storage requirements

| Resource | Minimum (pruned) | Recommended (full archival) |
|---|---|---|
| **CPU** | 2 modern x86_64 or ARM64 cores | 4+ cores (faster IBD and Spark proof verification) |
| **RAM** | 4 GB | 8 GB or more |
| **Storage** | 15–20 GB SSD (with `prune=550` and `txindex=0`) | 100 GB+ SSD (full chain, default `txindex=1`, room for growth) |
| **Network** | Broadband connection | Unmetered broadband (`200+ GB/month` upload if serving inbound peers) |
| **OS** | 64-bit Linux, macOS, or Windows | 64-bit Linux server (Debian/Ubuntu) for 24/7 operation |

!!! tip "Use an SSD for Initial Block Download"
    IBD writes heavily to LevelDB (`chainstate/`, `blocks/index/`, and Spark/Evo databases). An SSD cuts initial sync time dramatically compared to a spinning hard drive.

## Option 1: One-command automated Linux setup (`firo.one`)

For Linux servers (`x86_64` or `arm64`) running systemd, the automated installer documented on [firo.one](https://firo.one/) is served at `https://node.firo.one` (source: [jzbz/node.firo.one](https://github.com/jzbz/node.firo.one)).

Inspect the script before executing it so you know exactly what will run on your host:

```bash
curl -fsSL https://node.firo.one -o firo-install.sh
less firo-install.sh
```

Once reviewed, run the installer with root privileges (or pipe directly with `curl -fsSL https://node.firo.one | sudo bash`):

```bash
sudo bash firo-install.sh
```

The installer verifies the clearsigned `SHA256SUMS` manifest against the embedded `reuben@firo.org` GPG key (`0186 454D 63E8 3D85 EF91  DE4E 1290 A1D0 FA7E E109`) and validates the tarball's SHA-256 hash before extracting or swapping binaries.

### What the `node.firo.one` installer sets up

| Component | Path / Name | Purpose |
|---|---|---|
| **Service user** | `firo` | Dedicated unprivileged system account (`/usr/sbin/nologin`) that runs `firod` |
| **Data directory** | `/var/lib/firo` (`0700`) | Stores `firo.conf` (`0600`), blockchain data, chainstate, and `.cookie` |
| **Binaries** | `/usr/local/bin/firod`, `firo-cli`, `firo-tx` | Installed atomically after GPG and SHA-256 verification |
| **Systemd unit** | `firod.service` | Hardened `Type=exec` unit running `firod -daemon=0 -printtoconsole` on boot |
| **Log monitor** | `/usr/local/bin/firo.sh` | Convenience command to follow live `journalctl -u firod -f` logs |

After installation, check service status, monitor logs, and verify synchronization progress:

```bash
sudo systemctl status firod
firo.sh
sudo -u firo firo-cli -datadir=/var/lib/firo getblockchaininfo
```

Supported environment overrides include `FIRO_VERSION=v0.14.18.2` (pin a release), `FIRO_SKIP_REINSTALL=1` (skip re-downloading when already on the target version), `FIRO_SKIP_SPACE_CHECK=1` (skip the 40 GB disk preflight), and `GITHUB_TOKEN=...` (avoid GitHub API rate limits).

## Option 2: Docker (`firoorg/firod`)

Firo publishes official `amd64` Docker images at [`firoorg/firod`](https://hub.docker.com/r/firoorg/firod) (built from `Dockerfile` in `firoorg/firo`, running as non-root `firod` with `ENTRYPOINT ["/usr/bin/firod", "-printtoconsole"]` and volume `/home/firod/.firo`).

Save a `docker-compose.yaml` (also downloadable from [firo.one/#docker](https://firo.one/#docker)):

```yaml
services:
  firod:
    image: firoorg/firod:latest
    container_name: firod
    restart: unless-stopped
    read_only: true
    stop_grace_period: 120s
    command: ["-listen=1", "-server=1"]
    ports:
      - "8168:8168"   # mainnet peer-to-peer
      # - "127.0.0.1:8888:8888" # mainnet JSON-RPC (loopback only; plain HTTP)
    volumes:
      - firo-data:/home/firod/.firo

volumes:
  firo-data:
```

Start the container and query it with `firo-cli`:

```bash
docker compose up -d
docker exec firod firo-cli getblockchaininfo
```

## Option 3: Manual setup (Linux, macOS, and Windows)

1. Download the `v0.14.18.2` release archive for your operating system from `https://github.com/firoorg/firo/releases` and [verify its GPG signature and SHA-256 checksum](../security/verify-downloads.md).
2. Extract or install the binaries (`firod`, `firo-cli`, `firo-tx`, and optionally `firo-qt`). Linux desktop users can also install the GUI from Flathub (`org.firo.firo-qt`).
3. Create the default data directory if it does not yet exist:

| Operating system | Default data directory |
|---|---|
| **Linux** | `~/.firo` (falls back to `~/.zcoin` if present from legacy installs) |
| **macOS** | `~/Library/Application Support/firo` |
| **Windows** | `%APPDATA%\firo` |

4. Create `firo.conf` inside the data directory with a minimal configuration:

```ini
# Run as a background daemon (Linux/macOS; omit if using systemd Type=simple)
daemon=1

# Accept incoming P2P connections on mainnet port 8168
listen=1

# Enable JSON-RPC locally only (uses automatic .cookie authentication)
server=1
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
```

5. Start the node and verify it is syncing:

```bash
firod
firo-cli getblockchaininfo
```

### Running with Docker

Official headless images are published on Docker Hub (`firoorg/firod`):

```bash
mkdir -p "${HOME}/.firo"
docker pull firoorg/firod
docker run -d --name firod \
  -p 8168:8168 \
  -v "${HOME}/.firo:/home/firod/.firo" \
  firoorg/firod
```

Interact with the containerized node using `docker exec firod firo-cli getblockchaininfo`.

## Networking: open P2P port `8168`, never RPC port `8888`

Firo mainnet uses two distinct default TCP ports:

| Port | Protocol | Should you expose it to the internet? |
|---|---|---|
| **`8168`** | P2P (peer-to-peer) | **Yes** (optional for regular nodes, required for masternodes) to allow inbound peers |
| **`8888`** | JSON-RPC | **Never.** Bind strictly to `127.0.0.1` |

To accept inbound P2P peers behind a home router or VPS firewall, forward or allow **TCP port `8168`** only (for example, `sudo ufw allow 8168/tcp`).

!!! danger "Never expose RPC port `8888` to the public internet"
    `firod` serves JSON-RPC over **plain HTTP only** (`-rpcssl` has been removed and causes startup to fail). Exposing port `8888` sends credentials in the clear and opens wallet and node control to remote attackers. If you need remote RPC access, tunnel over SSH or a private WireGuard/VPN network.

## Built-in Tor Quickstart (`-torsetup=1`)

Firo Core (`v0.14.18.2`) links Tor (`0.4.9.11`) directly in-process, allowing your node to route P2P traffic over Tor and create an onion service without installing or configuring a separate system `tor` daemon.

Enable Tor Quickstart in `firo.conf`:

```ini
torsetup=1
```

Or pass it on the command line:

```bash
firod -torsetup=1
```

To restrict **all** outbound connections strictly to Tor onion peers (no clearnet IPv4/IPv6 peers):

```ini
torsetup=1
onlynet=onion
```

Check your onion address and active Tor peers with:

```bash
firo-cli getnetworkinfo
```

!!! warning "Do not use `-onlynet=onion` on a masternode"
    Mainnet masternodes (`-znode=1`) are required by consensus to advertise a routable IPv4 address on port `8168`. Tor Quickstart is intended for privacy-focused user nodes and wallets, not masternode servers.

## Pruning to save disk space

If you want full consensus validation without storing the entire historical blockchain on disk, you can enable block pruning (`prune=<MiB>`, minimum `550` MiB).

!!! warning "`prune` requires `txindex=0` in Firo Core"
    Unlike Bitcoin Core, **Firo Core enables `txindex=1` by default**. Starting `firod` with `prune=550` alone fails immediately with `Prune mode is incompatible with -txindex.` You **must** explicitly set `txindex=0` alongside `prune`:

    ```ini
    txindex=0
    prune=550
    ```

Keep the following trade-offs in mind when pruning:

- **Not compatible with masternodes or ElectrumX:** Masternodes (`-znode=1`) and ElectrumX-Firo require `txindex=1` and a full unpruned chain.
- **Not compatible with `-rescan`:** Importing old private keys or restoring a seed with historical transactions requires re-downloading pruned blocks or syncing an unpruned node.
- **Reverting requires a full re-download:** Turning pruning off later forces `firod` to download the blockchain from genesis again.

## Next steps

- [Upgrades and hard forks](upgrades.md) — keep your node synced cleanly across Firo Core updates and mandatory forks.
- [Command-line wallet](../wallets/command-line.md) — query balances, send Spark transactions, and inspect blocks with `firo-cli`.
- [firod configuration reference](../../dev/reference/firod-config.md) — full reference of `firo.conf` options, indexes, REST, and ZMQ flags.
- [Production node operations](../../dev/operate/production-node.md) — harden a 24/7 node for exchanges, services, or ElectrumX.
- [Run a masternode](../masternodes/run-a-masternode.md) — upgrade a dedicated unpruned Linux node into a deterministic masternode.

*[IBD]: Initial Block Download
*[LLMQ]: Long-Living Masternode Quorum
*[P2P]: peer-to-peer
*[RPC]: remote procedure call
*[SSD]: solid-state drive
*[VPS]: virtual private server
