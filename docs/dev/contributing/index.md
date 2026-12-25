---
description: "Contributing to Firo software and documentation: active repositories, build and test commands across C++, Rust, Flutter, Python, and JavaScript, security disclosure, and docs workflow."
---

# Contributing to Firo

!!! info "Applies to"
    Active `firoorg` repositories, `jzbz/firo-rs`, and `jzbz/firo-docs` (Checked December 2026).

Firo's ecosystem spans C++20 consensus code, mobile/desktop wallets, browser WebAssembly, Python indexers, GPU miners, and pure-Rust protocol libraries. All core repositories accept pull requests on GitHub under permissive open-source licenses (predominantly MIT).

## Repository map

| Repository | Language / Stack | Role |
| --- | --- | --- |
| [`firoorg/firo`](https://github.com/firoorg/firo) | C++20, CMake `>= 3.22`, Qt `6.7.3` | Firo Core (`firod`, `firo-qt`, `firo-cli`, `firo-tx`) — consensus, Spark, Evo/LLMQ, RPC. |
| [`firoorg/sparkmobile`](https://github.com/firoorg/sparkmobile) | C++17, CMake | `libsparkmobile` static library for Spark V1/V2 proving, verification, and Spark Names (FFI & WASM). |
| [`firoorg/campfire`](https://github.com/firoorg/campfire) | Flutter / Dart | Official mobile and desktop Spark wallet (uses `flutter_libsparkmobile`). |
| [`firoorg/campfire-firo-pwa`](https://github.com/firoorg/campfire-firo-pwa) | Vanilla ES modules, Node `>= 22`, WASM | Zero-bundler browser PWA wallet (`https://pwa.buyfiro.app`) with Spark & Rosen Bridge. |
| [`firoorg/electrumx-firo`](https://github.com/firoorg/electrumx-firo) | Python `>= 3.10`, asyncio, LevelDB | ElectrumX server with `spark.*` and Evo/ProTx protocol extensions. |
| [`firoorg/electrum-firo`](https://github.com/firoorg/electrum-firo) | Python, PyQt5 | Transparent-only thin wallet with Trezor/Ledger hardware wallet support. |
| [`firoorg/firominer`](https://github.com/firoorg/firominer) | C++17, CUDA / OpenCL, CMake, Qt 6 | Official FiroPoW GPU miner (`firominer`, optional `firominer-gui`). |
| [`firoorg/firodex`](https://github.com/firoorg/firodex) | Flutter / Dart, Komodo DeFi Framework | Multi-coin atomic swap wallet and DEX (transparent FIRO). |
| [`firoorg/btcpayserver-firo-plugin`](https://github.com/firoorg/btcpayserver-firo-plugin) | C# / `.NET 10.0` | BTCPay Server plugin for Spark merchant payments. |
| [`jzbz/firo-rs`](https://github.com/jzbz/firo-rs) | Rust (Edition 2024, MSRV `1.85`) | 10-crate pure-Rust Firo library suite (`#![forbid(unsafe_code)]`, `no_std + alloc` core crates). |
| [`jzbz/firo-docs`](https://github.com/jzbz/firo-docs) | Markdown, Zensical (`uv`) | Source for this documentation site (`docs.firo.one`). |
| [`jzbz/firo.one`](https://github.com/jzbz/firo.one) | HTML, CSS, JavaScript | Landing page and installation guide for running a Linux Firo node (`firo.one`). |
| [`jzbz/node.firo.one`](https://github.com/jzbz/node.firo.one) | Bash, systemd | Hardened one-command Firo full-node installer with embedded GPG verification (`node.firo.one`). |

## Build and test commands by stack

### C++20 / CMake (`firoorg/firo`)

Firo Core `v0.14.18.2` uses CMake `>= 3.22` (Autotools has been removed). See [Build from source](../environment/build-from-source.md) for platform prerequisites.

```bash
# Build dependencies and Firo Core
cd depends && make -j$(nproc) && cd ..
cmake -B build --toolchain "depends/$(depends/config.guess)/toolchain.cmake"
cmake --build build -j$(nproc)

# Run C++ unit tests
./build/bin/test_firo

# Run Python RPC functional tests (regtest)
python3 qa/pull-tester/rpc-tests.py
```

### Rust (`jzbz/firo-rs`)

Requires Rust `>= 1.85` (Edition 2024).

```bash
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all -- --check
```

### Flutter / Dart (`firoorg/campfire`, `firoorg/firodex`)

```bash
flutter pub get
flutter analyze
flutter test
# Build desktop or mobile target (e.g. Linux desktop)
flutter build linux
```

Campfire also bundles native `libsparkmobile` binaries via `flutter_libsparkmobile`; check the repository's `scripts/` directory for target-specific native build helpers before compiling from scratch.

### Python (`firoorg/electrumx-firo`, `firoorg/electrum-firo`)

```bash
# electrumx-firo (Python >= 3.10)
python3 -m venv .venv
.venv/bin/pip install -e ".[dev]" pytest
.venv/bin/pytest

# electrum-firo
python3 -m venv .venv
.venv/bin/pip install -r contrib/requirements/requirements.txt pytest
.venv/bin/pytest
```

### Vanilla JavaScript / WASM (`firoorg/campfire-firo-pwa`)

Requires Node.js `>= 22`. No bundler is used; builds assemble static ES modules and prebuilt/compiled Spark WASM assets.

```bash
npm ci
npm run build
npm test                 # Unit tests (node --test test/unit/*.test.mjs)
npm run serve            # Local dev server
```

### C# / `.NET 10.0` (`firoorg/btcpayserver-firo-plugin`)

```bash
git submodule update --init --recursive
dotnet build -c Release
```

## Pull request guidelines

Following `firoorg/firo/CONTRIBUTING.md`:

- **Keep PRs focused**: Submit one logical change per pull request (a bug fix, a feature, or a refactor—never mix unrelated changes).
- **Include regression tests**: Bug fixes should add unit tests (`test_firo`, `cargo test`, `pytest`, `node --test`) or regtest functional tests proving the bug and verifying the fix.
- **Avoid gratuitous refactoring**: Do not reformat untouched files or rename existing code outside the scope of the change.
- **Test across modes**: For `firod` consensus, Spark, or wallet changes, run both `test_firo` and relevant suites in `qa/pull-tester/rpc-tests.py`.

## Security vulnerability disclosure

!!! danger "Never report security vulnerabilities in public GitHub issues or chat"
    Consensus bugs, cryptographic flaws in Spark or BLS/LLMQ verification, remote DoS vectors, and wallet key-leak issues must be reported privately so fixes can be coordinated before public disclosure.

- **GitHub Private Vulnerability Reporting**: Use the **Security -> Report a vulnerability** workflow on the affected `firoorg` repository (or `jzbz/firo-rs` for Rust crate issues).
- **Encrypted contact**: Encrypt sensitive reports with the official project PGP key (`reuben@firo.org`, fingerprint `0186 454D 63E8 3D85 EF91 DE4E 1290 A1D0 FA7E E109`, published at `https://firo.org/reuben.asc`).
- Include reproduction steps, affected version(s) / commit hash, and impact assessment.

## Contributing to `firo-docs`

This documentation site is built with [Zensical](https://zensical.org/) and managed with [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/jzbz/firo-docs.git
cd firo-docs
uv sync --locked

# Preview locally at http://localhost:8000/ with live reload
uv run zensical serve

# Run the exact strict build check enforced by CI (fails on any broken link)
uv run --locked zensical build --strict
```

Documentation standards:

- **Verify every claim against source code**: Cite exact software versions, flags, RPC names, and activation heights from the tagged repositories rather than relying on outdated blog posts or wikis.
- **Include frontmatter**: Every Markdown page under `docs/` must include YAML frontmatter with a concise `description`.
- **Check links strictly**: Always run `uv run --locked zensical build --strict` before opening a pull request so zero broken internal links or missing nav entries reach CI.
- **No environment leaks**: Never include personal paths, private IP addresses, or credentials in examples.

## Community channels

- **GitHub organization**: [github.com/firoorg](https://github.com/firoorg)
- **Discord**: [discord.gg/TGZPRbRT3Y](https://discord.gg/TGZPRbRT3Y)
- **Telegram**: [t.me/firoorg](https://t.me/firoorg) and announcements at [t.me/fironews](https://t.me/fironews)
- **Reddit**: [r/firoproject](https://www.reddit.com/r/firoproject/)

## Next steps

- [Build Firo Core from source](../environment/build-from-source.md)
- [Local regtest development](../environment/regtest.md)
- [Software stack overview](../start/software-stack.md)
- [Verify downloads](../../user/security/verify-downloads.md)

*[BLS]: Boneh-Lynn-Shacham
*[CI]: Continuous Integration
*[DEX]: Decentralized Exchange
*[DoS]: denial-of-service
*[ES]: ECMAScript
*[FFI]: Foreign Function Interface
*[GPU]: Graphics Processing Unit
*[LLMQ]: Long-Living Masternode Quorum
*[MSRV]: Minimum Supported Rust Version
*[PGP]: Pretty Good Privacy
*[PR]: pull request
*[PWA]: Progressive Web App
*[RPC]: remote procedure call
*[WASM]: WebAssembly
*[YAML]: YAML Ain't Markup Language
