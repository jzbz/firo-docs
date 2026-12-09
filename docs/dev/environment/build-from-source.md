---
description: "How to compile Firo Core v0.14.18.2 from source using CMake >= 3.22, C++20, and the pinned depends/ system, including cross-compilation and ctest."
---

# Build Firo Core from source

Firo Core `v0.14.18.2` builds with **CMake (>= 3.22)**, a **C++20** compiler, and a **C11** compiler. The recommended and reproducible way to compile on Linux, macOS, and Windows cross-builds is to build the pinned `depends/` tree first and pass its generated `toolchain.cmake` file to CMake.

!!! info "Applies to"
    Firo Core `v0.14.18.2` (`firoorg/firo`, `CMakeLists.txt`, and `depends/packages/*.mk`). Checked December 2026.

!!! warning "Autotools was removed"
    Autotools (`./autogen.sh` and `./configure`) has been removed from `firoorg/firo`. Some legacy files in upstream `doc/build-*.md` still show stale `./autogen.sh` commands—ignore those and use the CMake commands on this page.

## Toolchain prerequisites

Install base build tools before building `depends/`:

- **Compiler:** GCC or Clang supporting **C++20** (`CMAKE_CXX_STANDARD 20`, `CMAKE_CXX_EXTENSIONS OFF`) and **C11** (`CMAKE_C_STANDARD 11`).
- **Build tools:** `cmake` >= 3.22, `make` (or `ninja`), `pkg-config`, `python3`, `autoconf`, `automake`, `libtool`, `bison`, `curl`, `patch`, `xz`, `bzip2`.
- **Optional GUI (`firo-qt`):** XCB/OpenGL development headers when building Qt 6.7.3 on Linux desktop systems, or omit them for headless builds with `NO_QT=true`.

On Debian/Ubuntu:

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake pkg-config python3 \
  autoconf automake libtool bison curl patch xz-utils bzip2 git
```

## Pinned dependency versions (`depends/`)

Building `depends/` compiles and pins exact library versions required by Firo Core (most notably OpenSSL `1.1.1m`, Berkeley DB `4.8.30`, `bls-dash` `1.1.0` with Relic, and embedded Tor `0.4.9.11`). System packages on modern distributions often ship OpenSSL 3 or newer BDB versions that are incompatible with Firo Core's wallet format or TLS/crypto code.

| Package | Pinned version in `depends/packages/` | Role |
|---|---|---|
| **Qt** | `6.7.3` | `firo-qt` desktop GUI (skipped when `NO_QT=true`) |
| **Boost** | `1.83.0` | Threading, signals, filesystem, program options, test framework |
| **OpenSSL** | `1.1.1m` | Legacy crypto routines and randomness |
| **Libevent** | `2.1.12-stable` | HTTP server for JSON-RPC and REST |
| **Berkeley DB** | `4.8.30` | `wallet.dat` persistence |
| **GMP** | `6.2.1` | Multi-precision arithmetic |
| **ZeroMQ** | `4.3.5` | `-zmqpub*` notification publisher |
| **Tor** | `0.4.9.11` | Embedded Tor Quickstart (`-torsetup=1`) |
| **bls-dash** | `1.1.0` (Relic `3a23142be0`) | BLS12-381 Legacy scheme (`LegacySchemeMPL`) for Evolution/LLMQs |

## Step 1: Clone and build `depends/`

```bash
git clone --branch v0.14.18.2 https://github.com/firoorg/firo.git
cd firo
```

### Headless server build (`firod`, `firo-cli`, `firo-tx` without Qt)

```bash
make -C depends NO_QT=true -j"$(nproc)"
```

### Full build including `firo-qt` GUI

```bash
make -C depends -j"$(nproc)"
```

When `make -C depends` finishes, it writes a CMake toolchain file at `depends/<host-triplet>/toolchain.cmake` (where `<host-triplet>` matches `./depends/config.guess`, for example `x86_64-pc-linux-gnu`).

### Cross-compilation (`HOST=` triplets)

Pass `HOST=` to build dependencies for another platform:

| Target | `HOST=` triplet |
|---|---|
| Linux x86_64 | `x86_64-pc-linux-gnu` |
| Linux ARM64 | `aarch64-linux-gnu` |
| Windows x86_64 (MinGW-w64) | `x86_64-w64-mingw32` |
| macOS ARM64 (Apple Silicon) | `aarch64-apple-darwin` |

Example Windows cross-dependency build:

```bash
make -C depends HOST=x86_64-w64-mingw32 -j"$(nproc)"
```

## Step 2: Configure and compile with CMake

Use `--toolchain` (or `-DCMAKE_TOOLCHAIN_FILE=...`) pointing at the `depends` toolchain file:

### Headless build

```bash
TRIPLET="$(./depends/config.guess)"
cmake -B build \
  --toolchain "$(pwd)/depends/${TRIPLET}/toolchain.cmake" \
  -DBUILD_DAEMON=ON \
  -DBUILD_GUI=OFF \
  -DBUILD_CLI=ON \
  -DBUILD_TX=ON \
  -DWITH_BDB=ON \
  -DWITH_ZMQ=ON
cmake --build build -j"$(nproc)"
```

### Full build with `firo-qt` and unit tests

```bash
TRIPLET="$(./depends/config.guess)"
cmake -B build \
  --toolchain "$(pwd)/depends/${TRIPLET}/toolchain.cmake" \
  -DBUILD_DAEMON=ON \
  -DBUILD_GUI=ON \
  -DBUILD_CLI=ON \
  -DBUILD_TX=ON \
  -DWITH_BDB=ON \
  -DWITH_ZMQ=ON \
  -DBUILD_TESTS=ON
cmake --build build -j"$(nproc)"
```

!!! tip "Inspecting `WITH_BDB` when using `depends/`"
    In `CMakeLists.txt`, `WITH_BDB` defaults to `OFF` for bare system builds, while `depends/` sets `WITH_BDB=ON` in `toolchain.cmake` whenever wallet support is enabled. Passing `-DWITH_BDB=ON` explicitly makes the requirement visible in CI logs.

## Key CMake options

All options below are declared in the root `CMakeLists.txt`:

| Option | Default | Effect |
|---|---|---|
| `BUILD_DAEMON` | `ON` | Build `firod` |
| `BUILD_GUI` | `ON` | Build `firo-qt` (requires Qt 6.7.3) |
| `BUILD_CLI` | `ON` | Build `firo-cli` |
| `BUILD_TX` | `${BUILD_CLI}` (`ON`) | Build `firo-tx` |
| `ENABLE_WALLET` | `ON` | Compile wallet subsystem into `firod`/`firo-qt` |
| `WITH_BDB` | `OFF` (overridden `ON` by `depends`) | Enable Berkeley DB 4.8.30 wallet backend |
| `WITH_ZMQ` | `ON` | Enable ZeroMQ notifications (`-zmqpub*`) |
| `BUILD_TESTS` | `OFF` | Build unit tests (`test_firo`, and `test_firo-qt` if `BUILD_GUI=ON`; requires `ENABLE_WALLET=ON`) |
| `BUILD_BENCH` | `OFF` | Build `bench_firo` microbenchmarks |
| `WITH_CCACHE` | `ON` | Automatically wrap compiler invocations with `ccache` when available |
| `ENABLE_HARDENING` | `ON` | Enable PIE, stack protector, RELRO, and `_FORTIFY_SOURCE` |
| `WERROR` | `OFF` | Treat compiler warnings as errors |

Built binaries appear in `build/bin/` (or `build/src/` depending on CMake generator layout): `firod`, `firo-cli`, `firo-tx`, and (if enabled) `firo-qt` and `test_firo`.

## Step 3: Run unit tests (`ctest`)

When configured with `-DBUILD_TESTS=ON`, `CMakeLists.txt` registers every Boost test suite in `src/test/CMakeLists.txt` as an individual CTest target:

```bash
# Run the full C++ unit test suite in parallel
ctest --test-dir build --output-on-failure -j"$(nproc)"

# Run a single test suite by regex (for example Spark or Evo tests)
ctest --test-dir build --output-on-failure -R "spark|evo"

# Or invoke test_firo directly for fine-grained Boost test filtering
./build/bin/test_firo --run_test=spark_tests
```

## Next steps

- [Start a local regtest node](regtest.md) with your freshly built `firod` and `firo-cli`.
- [Compare all 4 networks and activation heights](index.md).
- [Make your first JSON-RPC call](../api/first-rpc-call.md).
- [Harden a production `firod` node](../operate/production-node.md).

*[BDB]: Berkeley DB
*[CI]: continuous integration
*[CLI]: command-line interface
*[GMP]: GNU Multiple Precision Arithmetic Library
*[GUI]: graphical user interface
*[LLMQ]: Long-Living Masternode Quorum
*[PIE]: position-independent executable
*[RELRO]: Relocation Read-Only
*[RPC]: remote procedure call
*[TLS]: Transport Layer Security
*[ZMQ]: ZeroMQ
