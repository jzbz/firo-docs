---
description: "Install and run Firominer v1.6.0 on NVIDIA CUDA or AMD OpenCL GPUs: package selection, firominer-gui, Stratum pool mining, solo mining against firod, benchmarking, thermal limits, and monitoring API."
---

# Mine with Firominer

**Firominer** (`firoorg/firominer`) is the official open-source GPU miner for FiroPoW. It supports NVIDIA CUDA and cross-vendor OpenCL backends, Stratum pool mining with automatic failover, solo mining directly against a local `firod` node, hardware thermal protection, and an optional native Qt 6 desktop GUI.

!!! info "Applies to"
    Verified against **Firominer `v1.6.0`** and **Firo Core `v0.14.18.2`** on Linux x86-64 and Windows x64 (Checked December 2026).

## Step 1 — Choose the right package

Download the latest `v1.6.0` archive for Linux x86-64 or Windows x64 from [firoorg/firominer releases](https://github.com/firoorg/firominer/releases). Every release comes in two package variants:

| Package variant | Target GPUs | Minimum driver requirement | Included binaries |
| --- | --- | --- | --- |
| **`cuda12.9-opencl`** | NVIDIA GPUs (Maxwell or newer) | NVIDIA **`575.57.08+`** (Linux) or **`576.57+`** (Windows) | `firominer`, `firominer-gui`, CUDA 12.9 Update 2 runtime/compiler libs, OpenCL, CPU diagnostics |
| **`opencl`** | AMD and non-NVIDIA OpenCL GPUs | Vendor OpenCL GPU driver | `firominer`, `firominer-gui`, OpenCL, CPU diagnostics |

!!! warning "Legacy NVIDIA GPU driver branch limit"
    The `cuda12.9-opencl` package compiles FiroPoW kernels to PTX at runtime and requires the CUDA 12.9 driver floor (`575.57.08+` Linux / `576.57+` Windows), even if you later pass `-G` for OpenCL. Older **Maxwell, Pascal, and Volta** NVIDIA GPUs require an **R575 or R580** driver branch because newer NVIDIA branches drop support for those architectures.

Extract the archive and keep the directory structure intact—the executables inside `bin/` rely on the bundled Qt and runtime libraries shipped alongside them. Verify package checksums against the release checksum file before running; see [Verify downloads](../security/verify-downloads.md).

## Optional desktop GUI (`firominer-gui`)

Both Linux and Windows packages include an optional native Qt 6 dashboard alongside the command-line miner:

- **Linux:** `./bin/firominer-gui` (targets Ubuntu 22.04+ or compatible desktops with X11/XWayland)
- **Windows:** Double-click `bin\firominer-gui.exe`

The GUI launches `firominer` in the background with hardware monitoring enabled (`--HWMON 2`) and provides live hashrate, temperature, share counts, and pool configuration without needing to edit shell commands. For headless rigs, SSH management, or custom scripts, use the CLI binary `./bin/firominer` (`.\bin\firominer.exe` on Windows).

## Step 2 — List and select GPUs

By default, `firominer` uses all detected GPUs and prefers CUDA when a device is exposed through both CUDA and OpenCL. Pass **`-U`** for CUDA-only mode or **`-G`** for OpenCL-only mode.

List detected devices using the same backend flag you intend to mine with:

```bash
# NVIDIA CUDA devices
./bin/firominer -U --list-devices

# AMD / OpenCL devices
./bin/firominer -G --list-devices
```

To mine on a specific subset of GPUs (for example, devices `0` and `1` while leaving device `2` idle for desktop display):

```bash
# CUDA device selection
./bin/firominer -U --cu-devices 0 1 ...

# OpenCL device selection
./bin/firominer -G --cl-devices 0 1 ...
```

## Step 3 — Pool mining over Stratum

Replace `WALLET` with your **transparent** Firo address (`a...` — never an `EXX...` exchange address or a Spark `sm1...` address), `WORKER` with a rig label, and `PASSWORD` with whatever the pool expects (often `x`).

=== "Linux"

    ```bash
    ./bin/firominer -U \
      -P "stratum+tcp://aYourTransparentAddress.rig01:x@pool.example.org:4064"
    ```

=== "Windows PowerShell"

    ```powershell
    .\bin\firominer.exe -U `
      -P "stratum+tcp://aYourTransparentAddress.rig01:x@pool.example.org:4064"
    ```

Windows packages also ship a template `bin\mine_firo.bat` script that you can edit with your wallet, worker, and pool URL.

### Failover pools

Repeat `-P` in priority order to configure automatic failover if the primary pool drops offline. Append `-P exit` if you want the miner to quit after exhausting all configured endpoints instead of looping:

```bash
./bin/firominer -U \
  -P "stratum+tcp://aYourTransparentAddress.rig01:x@primary-pool.example.org:4064" \
  -P "stratum+tcp://aYourTransparentAddress.rig01:x@backup-pool.example.org:4064"
```

- URL-encode any reserved characters (`@`, `:`, `/`, `#`) inside pool usernames or passwords.
- Height-bearing EthereumStratum/1.0.0 (`stratum2+tcp://...`) endpoints are also supported.
- `--work-timeout` (default `600` seconds, valid range `180`–`1000000`) reconnects a Stratum session if no new job arrives within the timeout.

## Step 4 — Solo mining against a local `firod` node

Solo mining connects `firominer` directly to a synchronized local `firod` node over HTTP using `getwork://` (which calls `getblocktemplate` under the hood).

1. Ensure `firod` is synced and has RPC enabled in `firo.conf` (bound strictly to localhost):

    ```ini
    server=1
    rpcbind=127.0.0.1
    rpcallowip=127.0.0.1
    rpcuser=mineruser
    rpcpassword=change_this_long_random_password
    ```

2. Launch `firominer` pointing at `getwork://` with **`-r <transparent_payout_address>`**:

    ```bash
    ./bin/firominer -U \
      -P "getwork://mineruser:change_this_long_random_password@127.0.0.1:8888" \
      -r aYourTransparentPayoutAddress
    ```

3. For non-mainnet testing, select the matching epoch schedule with **`--firopow-network`**:

    ```bash
    # Valid values: mainnet (default), testnet, devnet, regtest
    ./bin/firominer -U --firopow-network testnet \
      -P "getwork://mineruser:rpcpass@127.0.0.1:18888" \
      -r TYourTestnetTransparentAddress
    ```

Firominer rejects `getblocktemplate` responses whose advertised epoch disagrees with `--firopow-network`.

!!! note "Optional solo coinbase tag"
    `--coinbase-message "<text>"` (up to 80 UTF-8 bytes) embeds a custom tag in solo-mined blocks and works natively with stock `firod` `v0.14.18.2`. The companion patch bundled in `share/firominer/patches/` is only needed when solo-mining against older pre-`0.14.18.2` daemons.

!!! note "Credentials on the command line"
    Firominer accepts RPC credentials in `-P` and the API secret in `--api-password` only as command-line arguments, which are visible in shell history and local process listings (`ps`). Use dedicated low-privilege RPC credentials and restrict local host access on shared machines.

## Benchmark and local simulation (`-M` / `-Z`)

Test GPU stability, DAG allocation, and hashrate locally without connecting to any pool or daemon using **`-M <block_height>`** (`--benchmark`) or **`-Z <block_height>`** (`--simulation`):

```bash
# Test at block 1,205,100+ to exercise the full clamped ~6.58 GiB mainnet DAG
./bin/firominer -U -M 1205100 --diff 0.01 --HWMON 1
```

- Passing `-M 0` only builds the small `1.5 GiB` epoch-0 DAG and will **not** catch out-of-VRAM issues on 8 GB cards. Always benchmark at height `1205100` (or the current mainnet height) to test the real `6,736 MiB` clamped DAG.
- Allow on-GPU DAG generation and kernel compilation to finish, watch several reported intervals, and press ++ctrl+c++ to stop.

## Thermal protection and hardware monitoring

Firominer can read GPU temperature, fan speed, and power draw and pause overheating cards automatically:

| Flag | Values | Behavior |
| --- | --- | --- |
| `--HWMON` | `0`, `1`, `2` (default `0`) | `0`: disabled; `1`: temperature & fan speed; `2`: adds power consumption metrics |
| `--tstop` | `30` – `100` (°C) | Pauses a GPU if its core temperature rises above this threshold (automatically enables `--HWMON 1`) |
| `--tstart` | `30` – `100` (°C) | Resumes a paused GPU once its temperature cools below this threshold (must be strictly lower than `--tstop`) |

Example with a 78 °C stop ceiling and 65 °C resume threshold:

```bash
./bin/firominer -U --HWMON 2 --tstop 78 --tstart 65 \
  -P "stratum+tcp://aYourTransparentAddress.rig01:x@pool.example.org:4064"
```

!!! note "Hardware monitoring on alternate OpenCL runtimes"
    Generic OpenCL runtimes such as Mesa Rusticl or devices on nonzero PCI domains do not expose hardware telemetry, so `--HWMON`, `--tstop`, and `--tstart` are unavailable on those setups.

## Local monitoring API (`--api-bind`)

The monitoring and control API is **disabled by default**. Enable it on localhost with `--api-bind`:

```bash
# Read-only local monitoring (recommended when you only want metrics)
./bin/firominer -U --HWMON 2 --api-bind 127.0.0.1:-3333 \
  -P "stratum+tcp://aYourTransparentAddress.rig01:x@pool.example.org:4064"

# Read-write local API (allows remote pause/resume/pool switching via TCP JSON-RPC)
./bin/firominer -U --HWMON 2 --api-bind 127.0.0.1:3333 \
  -P "stratum+tcp://aYourTransparentAddress.rig01:x@pool.example.org:4064"
```

- A negative port (`-3333`) starts the API in **read-only mode**.
- Both an HTTP status page (`/`, `/getstat1`, with pool URI passwords redacted) and a TCP JSON-RPC control interface share the bound port.
- If you pass `--api-password <secret>`, HTTP endpoints return `401` (HTTP has no password auth) and all access must authenticate over TCP JSON-RPC using `api_authorize`.
- Keep `--api-bind` bound to `127.0.0.1` unless protected behind a firewall or private VPN.

## Next steps

- [Mining overview](index.md) — FiroPoW parameters, DAG clamping, reward splits, and difficulty retargeting.
- [Verify downloads](../security/verify-downloads.md) — check release checksums before running binaries.
- [Run your own node](../run/index.md) — sync a local `firod` node for solo mining.
- [Use Spark](../privacy/use-spark.md) — mint transparent mining payouts into Spark once received.

*[CLI]: command-line interface
*[CUDA]: Compute Unified Device Architecture
*[DAG]: directed acyclic graph
*[GPU]: graphics processing unit
*[GUI]: graphical user interface
*[HTTP]: Hypertext Transfer Protocol
*[JSON-RPC]: JavaScript Object Notation Remote Procedure Call
*[PCI]: Peripheral Component Interconnect
*[PTX]: Parallel Thread Execution
*[RPC]: remote procedure call
*[SSH]: Secure Shell
*[TCP]: Transmission Control Protocol
*[URI]: Uniform Resource Identifier
*[UTF-8]: Unicode Transformation Format – 8-bit
*[VPN]: virtual private network
*[VRAM]: video random-access memory
