---
description: Complete firo.conf and command-line option reference for Firo Core v0.14.18.2, verified directly from src/init.cpp, src/validation.h, src/wallet/wallet.h, and src/httpserver.h.
---

# Firo Core configuration reference

!!! info "Applies to"
    Firo Core `v0.14.18.2` (`firod` and `firo-qt`), verified against `src/init.cpp`, `src/validation.h`, `src/wallet/wallet.h`, `src/httpserver.h`, `src/txdb.h`, `src/net.h`, and `src/policy/policy.h` (Checked December 2026).

Every command-line option (`-option=value`) can also be placed in `firo.conf` without the leading hyphen (`option=value`). Boolean options accept `1`/`0`, or `-no<option>` on the CLI. Command-line flags override `firo.conf`.

## Chain selection

| Option | Default | Description |
| --- | --- | --- |
| `-testnet` | `0` | Use the public test chain (`testnet3/`, P2P `18168`, RPC `18888`). |
| `-devnet` | `0` | Use the dev chain (`devnet/`, P2P `38168`, RPC `38888`). |
| `-regtest` | `0` | Enter local regression test mode (`regtest/`, P2P `18444`, RPC `28888`, instant block generation). |

## General, storage, and indexes

| Option | Default | Description |
| --- | --- | --- |
| `-conf=<file>` | `firo.conf` | Path to configuration file (relative to `-datadir`). |
| `-datadir=<dir>` | OS default | Specify data directory (`~/.firo` on Linux, fallback `~/.zcoin`). |
| `-daemon` | `0` | Run `firod` in the background (non-Windows). Set `-daemon=0` under `systemd`. |
| `-pid=<file>` | `firod.pid` | PID file path (non-Windows). |
| `-dbcache=<n>` | `450` | LevelDB & UTXO cache size in MiB (`4` to `16384` on 64-bit, `1024` max on 32-bit). |
| `-par=<n>` | `0` (auto) | Script verification threads (`-cores` to `16`; `0` = auto; `< 0` leaves cores free). |
| `-txindex` | **`1`** | Maintain full transaction index for `getrawtransaction`. **ON by default in Firo Core.** |
| `-addressindex` | `0` | Maintain address balance/UTXO/history index (explorer RPCs). |
| `-spentindex` | `0` | Maintain spent-outpoint index (`getspentinfo`). |
| `-timestampindex` | `0` | Maintain block timestamp index (`getblockhashes`). |
| `-reindex` | `0` | Rebuild block index, chainstate, and EvoDB from `blk*.dat` files on disk. |
| `-reindex-chainstate` | `0` | Rebuild chainstate and EvoDB from currently indexed blocks. |
| `-assumevalid=<hex>` | Chain default | Skip script verification for ancestors of this block hash (`0` verifies all scripts). |
| `-checkblocks=<n>` | `6` | Number of blocks verified at startup (`0` = all). |
| `-checklevel=<n>` | `3` | Thoroughness of startup block verification (`0`–`4`). |
| `-loadblock=<file>` | *(none)* | Import blocks from an external `blk*.dat` file on startup (repeatable). |
| `-blocknotify=<cmd>` | *(none)* | Execute shell command on best-block change (`%s` -> block hash). |
| `-alertnotify=<cmd>` | *(none)* | Execute shell command on alert or long fork (`%s` -> message). |
| `-debug=<cat>` | `0` | Enable debug log categories (`1`/`all`, `none`, `0`, or category name; repeatable). |
| `-debugexclude=<cat>` | *(none)* | Exclude specific debug categories (takes priority over `-debug`). |
| `-debuglogfile=<file>` | `debug.log` | Debug log filename (`-nodebuglogfile` disables file logging). |
| `-loglevel=<lvl>` | `info` | Global or `<category>:<level>` log verbosity. |
| `-logips` | `0` | Include peer IP addresses in `debug.log`. |
| `-logtimestamps` | `1` | Prepend timestamps to `debug.log` lines. |
| `-printtoconsole` | `0` | Write log output to stdout/console instead of `debug.log`. |
| `-shrinkdebugfile` | `1` (if no `-debug`) | Truncate `debug.log` on startup. |
| `-sysperms` | `0` | Use system default permissions instead of `umask 077` (only effective with `-disablewallet`). |

## Pruning

| Option | Default | Description |
| --- | --- | --- |
| `-prune=<n>` | `0` | `0` = disabled; `1` = manual pruning via `pruneblockchain`; `>= 550` = auto-prune block/undo files to `<n>` MiB. **Requires `-txindex=0`.** Incompatible with `-rescan`, `-znode=1`, and `electrumx-firo`. |

## Networking and P2P

| Option | Default | Description |
| --- | --- | --- |
| `-listen` | `1` (unless `-proxy`/`-connect`) | Accept inbound P2P connections. |
| `-port=<port>` | `8168` (mainnet) | P2P listening port (`18168` testnet, `38168` devnet, `18444` regtest). |
| `-bind=<addr>` | All interfaces | Bind P2P listener to address (`[ipv6]:port`); repeatable. Implies `-listen=1`. |
| `-whitebind=<addr>` | *(none)* | Bind P2P listener and whitelist all peers connecting to it (port required). |
| `-whitelist=<ip/cidr>` | *(none)* | Whitelist peers from IP/CIDR (exempt from DoS bans; repeatable). |
| `-whitelistrelay` | `1` | Accept relayed transactions from whitelisted peers even in `-blocksonly`. |
| `-whitelistforcerelay` | `1` | Force-relay transactions from whitelisted peers even if violating local policy. |
| `-externalip=<ip>` | *(none)* | Advertise explicit public IP/hostname (disables `-discover`). |
| `-discover` | `1` (if listening) | Discover own external IP addresses automatically. |
| `-addnode=<ip>` | *(none)* | Maintain persistent connection to specified peer (repeatable). |
| `-connect=<ip>` | *(none)* | Connect **only** to specified peer(s); `-connect=0` disables automatic connections. |
| `-seednode=<ip>` | *(none)* | Connect once to fetch peer addresses, then disconnect. |
| `-dns` | `1` | Allow DNS lookups for `-addnode`, `-seednode`, and `-connect`. |
| `-dnsseed` | `1` (unless `-connect`) | Query DNS seeds when low on peer addresses. |
| `-forcednsseed` | `0` | Always query DNS seeds on startup. |
| `-maxconnections=<n>` | `125` | Maximum total P2P peer connections (clamped to OS FD limit). |
| `-onlynet=<net>` | *(all)* | Restrict automatic outbound connections to `ipv4`, `ipv6`, or `onion` (repeatable). |
| `-banscore=<n>` | `100` | Misbehavior threshold before banning a peer. |
| `-bantime=<n>` | `86400` (24 h) | Default ban duration in seconds. |
| `-timeout=<n>` | `5000` | Peer socket connect timeout in milliseconds (min `1`). |
| `-maxreceivebuffer=<n>` | `5000` | Per-peer receive buffer (`<n> * 1000` bytes). |
| `-maxsendbuffer=<n>` | `1000` | Per-peer send buffer (`<n> * 1000` bytes). |
| `-maxuploadtarget=<n>` | `0` (unlimited) | Target outbound bandwidth cap in MiB per 24 hours. |
| `-maxtimeadjustment=<n>` | `4200` (70 min) | Maximum peer median time offset adjustment in seconds. |
| `-maxtipage=<n>` | `43200` (12 h) | Maximum chain tip age in seconds before node is treated as in IBD. |
| `-peerbloomfilters` | `1` | Serve BIP37 bloom filters (`NODE_BLOOM`). |
| `-upnp` | Build-dependent (`0` or `1`) | Map P2P port via UPnP (disabled when `-proxy` or `-listen=0`). |
| `-uacomment=<cmt>` | *(none)* | Append BIP14 comment to the node user-agent string. |
| `-litemode` | `0` | Disable Dash/Evo background maintenance tasks (incompatible with `-znode=1`). |

## Dandelion++

| Option | Default | Description |
| --- | --- | --- |
| `-dandelion` | `1` | Enable Dandelion++ transaction propagation privacy (2 stem peers shuffled ~every 600 s, 10% fluff probability, `10s + Poisson(20s)` embargo). **Automatically forced to `0` when `-znode=1`.** |

## Tor Quickstart and external Tor

| Option | Default | Description |
| --- | --- | --- |
| `-torsetup` | `0` | Start Firo Core's embedded Tor (`0.4.9.11`) on SOCKS `127.0.0.1:9050` with an automatic onion hidden service under `<datadir>/tor/onion/`. |
| `-proxy=<ip:port>` | *(none)* | Route all outbound connections (IPv4, IPv6, onion, DNS) through SOCKS5 proxy. |
| `-onion=<ip:port>` | `-proxy` | Dedicated SOCKS5 proxy for `.onion` peers (`-onion=0` disables `.onion`). |
| `-proxyrandomize` | `1` | Randomize SOCKS5 credentials per connection for Tor stream isolation. |
| `-listenonion` | `1` (if `-listen=1`) | Automatically create an onion hidden service via external Tor control port. |
| `-torcontrol=<ip:port>` | `127.0.0.1:9051` | External Tor control port used when `-listenonion=1`. |
| `-torpassword=<pass>` | *(empty)* | Password for external Tor control port (omit for cookie auth). |

## JSON-RPC and REST server

| Option | Default | Description |
| --- | --- | --- |
| `-server` | `1` (`firod`) / `0` (`firo-qt`) | Enable JSON-RPC server (`firod` sets `SoftSetBoolArg("-server", true)` at startup). |
| `-rest` | `0` | Enable unauthenticated read-only REST endpoints (`/rest/*`) on the RPC port. |
| `-rpcport=<port>` | `8888` (mainnet) | JSON-RPC/REST HTTP port (`18888` testnet, `38888` devnet, `28888` regtest). |
| `-rpcbind=<addr>` | All interfaces (when `-rpcallowip` set; loopback otherwise) | Bind RPC HTTP listener (`127.0.0.1` recommended; repeatable). |
| `-rpcallowip=<ip/cidr>` | `127.0.0.1` / `::1` | Allow RPC clients from IP, `ip/netmask`, or `ip/cidr` (repeatable). |
| `-rpcauth=<user:salt$hash>` | *(none)* | Hashed RPC credentials generated by `share/rpcuser/rpcuser.py` (repeatable; preferred over plaintext `rpcpassword`). |
| `-rpcuser=<user>` | *(cookie auth)* | Plaintext RPC username. |
| `-rpcpassword=<pw>` | *(cookie auth)* | Plaintext RPC password. |
| `-rpccookiefile=<path>` | `<netdir>/.cookie` | Custom path for auto-generated RPC `.cookie` file. |
| `-rpcthreads=<n>` | `4` | Worker threads handling RPC requests (`DEFAULT_HTTP_THREADS`). |
| `-rpcworkqueue=<n>` | `16` | Maximum queued RPC requests (`DEFAULT_HTTP_WORKQUEUE`). |
| `-rpcservertimeout=<n>` | `30` | HTTP RPC request timeout in seconds (`DEFAULT_HTTP_SERVER_TIMEOUT`). |
| `-rpcserialversion=<0\|1>` | `1` | Raw transaction/block serialization version (`0` non-segwit, `1` segwit). |
| `-rpcforceutf8` | `1` | Replace invalid UTF-8 bytes with `?` in RPC responses. |
| `-skipmnpayoutcheck` | `0` | Skip masternode payout checks in `listtransactions`, `listsinceblock`, and `gettransaction` to speed up exchange wallets. |

## ZeroMQ (ZMQ)

| Option | Default | Description |
| --- | --- | --- |
| `-zmqpubhashblock=<addr>` | *(disabled)* | Publish 32-byte block hashes (`hashblock`) on ZMQ endpoint (e.g. `tcp://127.0.0.1:28332`). |
| `-zmqpubhashtx=<addr>` | *(disabled)* | Publish 32-byte transaction hashes (`hashtx`). |
| `-zmqpubrawblock=<addr>` | *(disabled)* | Publish full serialized blocks (`rawblock`). |
| `-zmqpubrawtx=<addr>` | *(disabled)* | Publish full serialized transactions (`rawtx`). |

## Mempool and relay policy

| Option | Default | Description |
| --- | --- | --- |
| `-maxmempool=<n>` | `300` | Maximum mempool RAM in MB. |
| `-mempoolexpiry=<n>` | `72` | Expire mempool transactions after `<n>` hours. |
| `-maxorphantx=<n>` | `100` | Maximum unconnectable orphan transactions held in memory. |
| `-minrelaytxfee=<amt>` | `0.00001` FIRO/kB | Minimum fee rate for relaying/mining/creation. |
| `-incrementalrelayfee=<amt>` | `0.00001` FIRO/kB | Minimum fee-rate step for mempool limiting and RBF. |
| `-dustrelayfee=<amt>` | `0.00001` FIRO/kB | Fee rate used to calculate dust threshold. |
| `-maxtxfee=<amt>` | `10.0` FIRO | Maximum total fee per single transaction (`1000 * CENT`). |
| `-mempoolreplacement` | `1` | Enable BIP125 fee replacement in mempool. |
| `-blocksonly` | `0` | Relay only blocks, not unconfirmed transactions. |
| `-feefilter` | `1` | Send BIP133 `feefilter` messages to peers. |
| `-datacarrier` | `1` | Relay and mine `OP_RETURN` data-carrier transactions. |
| `-datacarriersize=<n>` | `16384` | Maximum `OP_RETURN` payload size in bytes (`MAX_OP_RETURN_RELAY`). |
| `-permitbaremultisig` | `1` | Relay non-P2SH bare multisig outputs. |
| `-bytespersigop=<n>` | `20` | Virtual bytes per sigop for relay and mining. |
| `-rebroadcastislockinterval=<n>` | `7200` (2 h) | Interval in seconds to rebroadcast InstantSend-locked mempool txs (`0` disables). |
| `-blockreconstructionextratxn=<n>` | `100` | Extra transactions kept for compact block reconstruction. |

## Mining and block creation

| Option | Default | Description |
| --- | --- | --- |
| `-blockmaxsize=<n>` | `2000000` | Maximum generated block size in bytes (`2 MB`). |
| `-blockmaxweight=<n>` | `3000000` | Maximum BIP141 block weight (`MAX_BLOCK_WEIGHT` consensus cap is `2,000,000`). |
| `-blockprioritysize=<n>` | `50000` | Bytes reserved for high-priority/low-fee transactions (`50 KB`). |
| `-blockmintxfee=<amt>` | `0.00001` FIRO/kB | Minimum fee rate for transactions included in block templates. |
| `-gen` | `0` | Enable legacy built-in CPU mining (regtest/testing only; ineffective on mainnet FiroPoW). |
| `-genproclimit=<n>` | `1` | CPU threads for `-gen`. |

## Masternode / Znode options

| Option | Default | Description |
| --- | --- | --- |
| `-znode` | `0` | Enable deterministic masternode (Evo Znode) mode. Requires `-txindex=1` and `-znodeblsprivkey`. |
| `-znodeblsprivkey=<hex>` | *(empty)* | 32-byte hex BLS12-381 Legacy operator secret key (`bls generate`). Forces `-listen=1` and `-maxconnections >= 125`. |

## Wallet and BIP39 / HD options

| Option | Default | Description |
| --- | --- | --- |
| `-disablewallet` | `0` | Do not load wallet and disable all wallet RPCs. |
| `-wallet=<file>` | `wallet.dat` | Wallet database filename inside network data directory. |
| `-keypool=<n>` | `100` | Number of pre-generated keys in the wallet keypool. |
| `-usehd` | `1` | Create HD (BIP32) wallet on first start. |
| `-usemnemonic` | `1` | Generate BIP39 mnemonic seed on first start (requires `-usehd=1`). |
| `-mnemonic=<text>` | *(random)* | Restore wallet from explicit BIP39 mnemonic on first start. |
| `-mnemonicpassphrase=<text>` | *(empty)* | Optional BIP39 passphrase on first start. |
| `-hdseed=<hex>` | *(random)* | Explicit hex HD seed on first start. |
| `-paytxfee=<amt>` | `0` (auto) | Fixed fee rate in FIRO/kB for outgoing wallet transactions. |
| `-mintxfee=<amt>` | `0.00001` FIRO/kB | Minimum wallet transaction fee rate. |
| `-fallbackfee=<amt>` | `0.0002` FIRO/kB | Fallback fee rate when fee estimation lacks data. |
| `-txconfirmtarget=<n>` | `6` | Target confirmation blocks for dynamic wallet fee estimation. |
| `-spendzeroconfchange` | `1` | Allow spending unconfirmed wallet change outputs. |

!!! warning "Do not pass seeds or secrets as command-line arguments"
    Passing `-mnemonic`, `-mnemonicpassphrase`, `-hdseed`, `-rpcpassword`, or `-znodeblsprivkey` on the command line exposes them to shell history and local process listings (`ps` / `/proc/<pid>/cmdline`). Prefer restoring seeds interactively in `firo-qt` or using a temporary `0600` `firo.conf` entry removed immediately after wallet creation, and use `rpcauth` or `.cookie` instead of `-rpcpassword`.
| `-walletrbf` | `0` | Opt outgoing wallet transactions into BIP125 RBF. |
| `-walletbroadcast` | `1` | Broadcast created wallet transactions to the P2P network. |
| `-walletnotify=<cmd>` | *(none)* | Execute command on wallet tx change (`%s` -> txid, `%t` -> `'spark'` or `'regular'`). |
| `-rescan` | `0` | Rescan blockchain for missing wallet transactions on startup (incompatible with `-prune`). |
| `-zapwallettxes=<1\|2>` | `0` | Drop wallet transactions and rescan (`1` keeps metadata, `2` drops metadata). |
| `-salvagewallet` | `0` | Attempt private-key recovery from a corrupted `wallet.dat` (implies `-rescan`). |
| `-upgradewallet` | `0` | Upgrade `wallet.dat` to latest format on startup. |

## Spark and mobile API options

| Option | Default | Description |
| --- | --- | --- |
| `-batching` | `1` | Batch-verify historical Spark proofs during sync/reindex (`> 24 h` old blocks). Automatically forced to `0` if a Spark recovery marker is detected after an unclean crash. |
| `-mobile` | `0` | Store extra Spark cover-set metadata in the block index required by mobile Spark RPCs (`getsparkanonymityset*`, `getsparkmintmetadata`, etc.). |
| `-sparkncount=<n>` | `1` | Spark key derivation account index (`m/44'/136'/0'/6/<n>`). Leave at default `1` for cross-wallet seed compatibility. |
| `-zapwalletmints` | `0` | Wipe cached Spark mint state from `wallet.dat` and force `-reindex=1` and `-zapwallettxes=1` to rebuild cleanly from disk. |

## Regtest-only overrides

These flags fail with an initialization error on mainnet, testnet, or devnet:

| Option | Description |
| --- | --- |
| `-sparksingleinputheight=<n>` | Override Spark V1 single-input restriction height on regtest. |
| `-sparkchaumv2height=<n>` | Override Spark V2 (Chaum V2) activation height on regtest (must be `>= -sparksingleinputheight`). |
| `-bip9params=dep:start:end` | Override BIP9 deployment start/timeout timestamps on regtest. |
| `-ppswitchtime=<ts>` / `-ppswitchtimefromnow=<sec>` | Override FiroPoW activation timestamp on regtest. |
| `-mtpswitchtime=<ts>` / `-mtpswitchtimefromnow=<sec>` | Override MTP activation timestamp on regtest. |
| `-stage3switchtime=<ts>` / `-stage3switchtimefromnow=<sec>` | Override Stage 3 activation timestamp on regtest. |
| `-acceptnonstdtxn` | Allow non-standard transactions (testnet/regtest only; rejected on mainnet). |
| `-mocktime=<ts>` | Override node system clock with Unix timestamp `<ts>`. |

## Critical option interactions and removed / non-existent flags

| Option / Combination | Actual behavior in `v0.14.18.2` |
| --- | --- |
| `-rpcssl` | **Removed — fatal startup error.** `firod` exits with `"SSL mode for RPC (-rpcssl) is no longer supported."` Use loopback binding, VPN, or SSH tunneling instead. |
| `-prune=<n>` without `-txindex=0` | **Fatal startup error.** Because `txindex=1` is Firo's default, `-prune` fails with `"Prune mode is incompatible with -txindex."` unless `txindex=0` is also set. |
| `-znode=1` | **Forces `-dandelion=0`**, requires `-txindex=1`, requires `-znodeblsprivkey=<hex>`, and refuses `-litemode=1`. Setting `-znodeblsprivkey` also forces `-listen=1` and `-maxconnections >= 125`. |
| `-socks` or `-tor` | **Removed — fatal startup error.** Use `-proxy` / `-onion` (SOCKS5 only). |
| `-masternodeblsprivkey` | **Does not exist in Firo Core.** Firo uses Dash-derived `-znode=1` and `-znodeblsprivkey=<hex>`, not `-masternodeblsprivkey`. |
| `-usespark` / `-sparkautomint` | **Do not exist in Firo Core.** Spark is active by consensus on HD wallets; there is no `-usespark` toggle or `-sparkautomint` flag (auto-minting is controlled via the `automintspark` RPC or GUI). |
| `-zapwalletmints=1` | Automatically forces `-reindex=1` and `-zapwallettxes=1` (and `-zapwallettxes` implies `-rescan=1`). |
| `-onlynet=onion` without proxy | **Fatal startup error** unless at least one of `-proxy`, `-onion`, `-torsetup=1`, or `-listenonion=1` (with usable `-torcontrol`) is active. |

## Next steps

- [Production `firod` node](../operate/production-node.md)
- [Developer reference (ports, prefixes, files)](index.md)
- [JSON-RPC API reference](../api/firod-json-rpc.md)
- [Local regtest development](../environment/regtest.md)

*[BIP]: Bitcoin Improvement Proposal
*[BLS]: Boneh-Lynn-Shacham
*[CIDR]: Classless Inter-Domain Routing
*[CLI]: command-line interface
*[DNS]: Domain Name System
*[DoS]: denial-of-service
*[FD]: file descriptor
*[HD]: Hierarchical Deterministic
*[HTTP]: Hypertext Transfer Protocol
*[IBD]: initial block download
*[MTP]: Merkle Tree Proof
*[P2P]: peer-to-peer
*[P2SH]: Pay-to-Script-Hash
*[PID]: process identifier
*[RBF]: Replace-By-Fee
*[RPC]: remote procedure call
*[SOCKS]: Socket Secure
*[SSH]: Secure Shell
*[SSL]: Secure Sockets Layer
*[UPnP]: Universal Plug and Play
*[UTXO]: unspent transaction output
*[VPN]: Virtual Private Network
*[ZMQ]: ZeroMQ
