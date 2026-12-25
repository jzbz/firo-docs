---
description: Complete developer lookup reference for Firo ports, data directories, key files, network magic bytes, address and key prefixes, and BIP44 derivation paths.
---

# Developer reference

!!! info "Applies to"
    Firo Core `v0.14.18.2`, Campfire `v2.7.5`, Campfire PWA `v0.1.22`, Electrum-FIRO `4.1.5.8`, ElectrumX-Firo `v1.19.0`, and Firominer `v1.6.0` (Checked December 2026).

Quick-reference tables for ports, network parameters, address/key prefixes, BIP44 paths, and filesystem layouts across all Firo software. For every `firo.conf` and CLI option, see [Firo Core configuration reference](firod-config.md).

## Network parameters (all 4 chains)

| Parameter | Mainnet | Testnet (`-testnet`) | Devnet (`-devnet`) | Regtest (`-regtest`) |
| --- | --- | --- | --- | --- |
| P2P port | `8168` | `18168` | `38168` | `18444` |
| JSON-RPC / REST port | `8888` | `18888` | `38888` | `28888` |
| Network magic (`pchMessageStart`) | `0xe3 0xd9 0xfe 0xf1` | `0xcf 0xfc 0xbe 0xea` | `0xcf 0xfc 0xbe 0xeb` | `0xfa 0xbf 0xb5 0xda` |
| Data directory subfolder | *(root)* | `testnet3` | `devnet` | `regtest` |
| Protocol version | `90031` | `90031` | `90031` | `90031` |
| Min peer protocol version | `90030` | `90030` | `90030` | `90030` |
| Min client version | `141000` (`0.14.10.0`) | `141000` | `141000` | `141000` |
| Genesis hash | `4381deb85b1b2c98...1eaf0def0830695233` | `aa22adcc12becaf4...e5dc52cf53f64fca` | *(devnet genesis)* | `a42b98f04cc2916e...f33180b636ee885b` |
| Default LLMQ (InstantSend) | `llmq_50_60` | `llmq_10_70` | `llmq_5_60` | `llmq_5_60` |
| Default LLMQ (ChainLocks) | `llmq_400_60` | `llmq_10_70` | `llmq_5_60` | `llmq_5_60` |

Mainnet DNS seeds (`*.firo.org`): `amsterdam`, `australia`, `chicago`, `london`, `frankfurt`, `newjersey`, `sanfrancisco`, `tokyo`, `singapore`.

## Address, key, and message-signing prefixes

| Parameter | Mainnet | Testnet | Devnet | Regtest |
| --- | --- | --- | --- | --- |
| Base58 P2PKH version | `82` (`0x52`, `a` / `Z`) | `65` (`0x41`, `T`) | `66` (`0x42`, `T`) | `65` (`0x41`, `T`) |
| Base58 P2SH version | `7` (`0x07`, `3` / `4`) | `178` (`0xb2`, `2`) | `179` (`0xb3`, `2`) | `178` (`0xb2`, `2`) |
| Base58 Exchange version (3 bytes) | `0x01 0xb9 0xbb` (`EXX...`) | `0x01 0xb9 0xb1` (`EXT...`) | `0x01 0xb9 0x8e` (`EXD...`) | `0x01 0xb9 0xac` (`EXR...`) |
| WIF private key prefix | `210` (`0xd2`, `Y` / `8`) | `185` (`0xb9`, `U` / `7`) | `186` (`0xba`, `U` / `7`) | `239` (`0xef`, `c` / `9`) |
| BIP32 `xpub` / `xprv` | `0x0488B21E` / `0x0488ADE4` | `0x043587CF` / `0x04358394` | `0x043587D0` / `0x04358395` | `0x043587CF` / `0x04358394` |
| Spark Bech32m HRP (144 chars) | `sm` (`sm1...`) | `st` (`st1...`) | `sd` (`sd1...`) | `sr` (`sr1...`) |
| Signed message magic | `"Zcoin Signed Message:\n"` | `"Zcoin Signed Message:\n"` | `"Zcoin Signed Message:\n"` | `"Zcoin Signed Message:\n"` |

## BIP44 and Spark derivation paths

| Purpose | Mainnet path | Testnet / Devnet / Regtest path | Notes |
| --- | --- | --- | --- |
| SLIP-0044 coin type | `136'` (`0x88`) | `1'` | Used across Firo Core, Campfire, Electrum-FIRO, and `firo-rs`. |
| Transparent receive | `m/44'/136'/0'/0/i` | `m/44'/1'/0'/0/i` | P2PKH and Exchange (`EXX...`) addresses share keys here. |
| Transparent change | `m/44'/136'/0'/1/i` | `m/44'/1'/0'/1/i` | Internal transparent change outputs. |
| Spark master key | `m/44'/136'/0'/6/1` | `m/44'/1'/0'/6/1` | `6` = Spark chain, `1` = `DEFAULT_SPARK_NCOUNT`. `s2` derived with tag `"s2_generation"`. |
| Spark default address | Diversifier `0` | Diversifier `0` | First receiving Spark address. |
| Spark internal change | Diversifier `9999` (`0x270F`) | Diversifier `9999` (`0x270F`) | Must be scanned during wallet recovery. |

## Ports by program

| Program | Protocol / Purpose | Default port(s) | Exposure |
| --- | --- | --- | --- |
| `firod` / `firo-qt` | P2P mainnet / testnet / devnet / regtest | `8168` / `18168` / `38168` / `18444` | Public (if listening) |
| `firod` / `firo-qt` | JSON-RPC & REST mainnet / testnet / devnet / regtest | `8888` / `18888` / `38888` / `28888` | Loopback / private only |
| `firod` (`-torsetup=1`) | Embedded Tor SOCKS5 proxy | `127.0.0.1:9050` | Loopback only |
| `firod` (`-listenonion=1`) | External Tor control port | `127.0.0.1:9051` | Loopback only |
| `electrumx-firo` | Electrum TCP / SSL / WSS | `50001` / `50002` / `50004` | Public (for wallet clients) |
| `electrumx-firo` | Admin RPC (`electrumx_rpc`) | `127.0.0.1:8000` | Loopback only |
| `firominer` | Local HTTP status & TCP JSON-RPC API (if `--api-bind` / `--api-port` set) | Disabled by default | Loopback only (`--api-bind 127.0.0.1:...` recommended) |

## Data directories and key files by program

### Firo Core (`firod`, `firo-qt`, `firo-cli`)

| OS | Default data directory | Legacy fallback (`GetDefaultDataDir`) |
| --- | --- | --- |
| Linux | `~/.firo` | `~/.zcoin` (used automatically if `~/.firo` does not exist and `~/.zcoin` does) |
| macOS | `~/Library/Application Support/firo` | `~/Library/Application Support/zcoin` |
| Windows | `%APPDATA%\firo` | `%APPDATA%\zcoin` |

Network subdirectories live inside the root data directory (`testnet3/`, `devnet/`, `regtest/`; mainnet uses the root directory directly), while `firo.conf` lives in the root data directory.

| File / directory | Location | Contents |
| --- | --- | --- |
| `firo.conf` | `<datadir>/firo.conf` | Configuration file (falls back to `zcoin.conf` only inside a legacy `zcoin`/`.zcoin` datadir). |
| `wallet.dat` | `<netdir>/wallet.dat` | Berkeley DB wallet (keys, BIP39 seed, Spark mints, labels, tx history). |
| `.cookie` | `<netdir>/.cookie` | Ephemeral RPC credentials (`__cookie__:<64-hex>`) created when `rpcuser`/`rpcauth` are unset. |
| `firod.pid` | `<netdir>/firod.pid` | Daemon PID file (non-Windows). |
| `debug.log` | `<netdir>/debug.log` | Daemon log file (`-debuglogfile` overrides). |
| `blocks/` | `<netdir>/blocks/` | Raw block files (`blk*.dat`), undo data (`rev*.dat`), and block index LevelDB (`blocks/index/`). |
| `chainstate/` | `<netdir>/chainstate/` | UTXO set LevelDB. |
| `evodb/` | `<netdir>/evodb/` | Deterministic masternode list and LLMQ state LevelDB. |
| `llmq/` | `<netdir>/llmq/` | Quorum DKG, InstantSend, and ChainLock databases. |
| `mempool.dat` | `<netdir>/mempool.dat` | Persisted mempool dumped on clean shutdown. |
| `fee_estimates.dat` | `<netdir>/fee_estimates.dat` | Persisted fee estimation statistics. |
| `peers.dat` / `banlist.dat` | `<netdir>/` | Known P2P peer addresses and manually/DoS-banned peers. |
| `tor/` | `<netdir>/tor/` | Embedded Tor state (`tor.log`, `torrc`, `onion/`) when `-torsetup=1` is enabled. |

### Other Firo programs

| Program | Storage / Data directory | Config / notes |
| --- | --- | --- |
| **Electrum-FIRO** (`4.1.5.8`) | Linux/macOS: `~/.electrum-firo`<br>Windows: `%APPDATA%\Electrum-FIRO` | `config`, `wallets/`, `blockchain_headers`, `certs/`. Testnet uses `testnet/` subfolder. |
| **ElectrumX-Firo** (`v1.19.0`) | Operator-defined via `DB_DIRECTORY` env var | No config file; configured entirely via environment variables (`COIN`, `NET`, `DAEMON_URL`, `SERVICES`, etc.). |
| **Campfire** (`v2.7.5`) | Platform app-support storage (Flutter `path_provider` + encrypted Isar/Hive vault; Flatpak sandbox on Linux Flatpak) | Encrypted wallet data and Spark cache stored locally; connects to ElectrumX over SSL (`50002`) or Tor. |
| **Campfire PWA** (`v0.1.22`) | Browser Origin Storage (`IndexedDB` / `localStorage`), encrypted with AES-256-GCM + scrypt or WebAuthn PRF | Zero-install browser app (`https://pwa.buyfiro.app`); connects to ElectrumX over `wss://:50004`. |
| **Firominer** (`v1.6.0`) | Stateless CLI / optional Qt 6 GUI (`firominer-gui`); no persistent chain datadir | Configured via CLI flags (`-P`, `-r`, `--firopow-network`, `--coinbase-message`). |

## Special transaction types (`nVersion = 3`)

| `nType` | Constant | Status (Dec 2026) |
| --- | --- | --- |
| `0` | `TRANSACTION_NORMAL` | Standard transparent transactions |
| `1` | `TRANSACTION_PROVIDER_REGISTER` (`ProRegTx`) | Active — masternode registration |
| `2` | `TRANSACTION_PROVIDER_UPDATE_SERVICE` (`ProUpServTx`) | Active — update IP/port, operator payout, revive PoSe ban |
| `3` | `TRANSACTION_PROVIDER_UPDATE_REGISTRAR` (`ProUpRegTx`) | Active — update operator BLS key, voting key, payout script |
| `4` | `TRANSACTION_PROVIDER_UPDATE_REVOKE` (`ProUpRevTx`) | Active — operator self-revocation |
| `5` | `TRANSACTION_COINBASE` (`CbTx`) | Active — every block's coinbase tx |
| `6` | `TRANSACTION_QUORUM_COMMITMENT` (`QcTx`) | Active — LLMQ DKG final commitment |
| `7` | `TRANSACTION_SPORK` (`SporkTx`) | Sunsetted on mainnet at block `1,028,515` |
| `8` | `TRANSACTION_LELANTUS` | Disabled (`1,223,500`) and wallet stripped (`v0.14.16.1`) |
| `9` | `TRANSACTION_SPARK` (Spark V1) | Restricted to single-input (`1,355,970`); superseded by type `11` |
| `10` | `TRANSACTION_ALIAS` | Unused / rejected at consensus (Spark Names use `9`/`11`) |
| `11` | `TRANSACTION_SPARK_V2` (Spark V2 / Chaum V2) | Active since mainnet block `1,371,000` (`1–100` inputs) |

## Next steps

- [Firo Core configuration reference](firod-config.md)
- [Keys and addresses](../protocol/keys-and-addresses.md)
- [Transactions and scripts](../protocol/transactions-and-scripts.md)
- [Key numbers (user reference)](../../user/reference/key-numbers.md)

*[AEAD]: Authenticated Encryption with Associated Data
*[AES]: Advanced Encryption Standard
*[BIP]: Bitcoin Improvement Proposal
*[BLS]: Boneh-Lynn-Shacham
*[CLI]: command-line interface
*[DKG]: Distributed Key Generation
*[DNS]: Domain Name System
*[HRP]: human-readable part
*[LLMQ]: Long-Living Masternode Quorum
*[P2P]: peer-to-peer
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[PID]: process identifier
*[PoSe]: Proof-of-Service
*[PWA]: Progressive Web App
*[RPC]: remote procedure call
*[SLIP]: SatoshiLabs Improvement Proposal
*[SOCKS]: Socket Secure
*[UTXO]: unspent transaction output
*[WIF]: Wallet Import Format
*[WSS]: WebSocket Secure
