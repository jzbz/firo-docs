---
description: "How Firo wallets work: transparent and Spark balances in one wallet, BIP39 mnemonics and BIP44 derivation paths, Full/Incoming/Spend keys, full node vs. ElectrumX light clients, and why concurrent Spark seed reuse breaks wallet state."
---

# How Firo wallets work

!!! info "Applies to"
    **Firo Core `0.14.18.2`**, **Campfire `2.7.5`**, **Campfire PWA `0.1.22`**, and **Electrum-FIRO `4.1.5.8`** (Checked December 2026).

!!! abstract "In short"
    A Spark-enabled Firo wallet manages two distinct balances—**Transparent** and **Private (Spark)**—derived deterministically from a single BIP39 recovery phrase. Transparent keys follow standard BIP44 derivation (`m/44'/136'/0'/0|1`), while Spark derives its own key hierarchy under `m/44'/136'/0'/6/1`, separating spend authority from read-only view keys. Because Spark wallets track private coin states locally, **never run the same Spark seed in two wallets simultaneously**.

## Two balances inside one wallet

When you open Firo Core or Campfire, you see two separate balance buckets:

1. **Transparent balance**: Standard Bitcoin-style UTXOs held at `a...` (P2PKH) or `3...`/`4...` (P2SH) addresses. Anyone looking at a block explorer can see the balance and full transaction history of transparent addresses.
2. **Private (Spark) balance**: Shielded Spark coins created either by minting your own transparent coins or by receiving funds at a `sm1...` Spark address (or `@sparkname`). On-chain observers cannot see the owner, value, or linkage of Spark coins.

Coins do not mix automatically between the two balances without a transaction:

- Moving coins **Transparent → Spark** creates a **mint** transaction (public input amount enters the Spark anonymity set).
- Moving coins **Spark → Spark** creates a shielded **spend** transaction (inputs, outputs, and amounts are hidden).
- Moving coins **Spark → Transparent** unshields the exact output amount to a transparent address (the exit amount and recipient address are public, while the Spark input remains hidden).

## Seeds and HD derivation paths

Firo Core and Campfire use standard **BIP39** mnemonic phrases (typically 24 words; Campfire also accepts 12-word seeds) to deterministically derive both transparent and Spark keys using BIP44 coin type **`136'`** (`0x88`) on mainnet (`1'` on testnet/devnet/regtest):

| Key purpose | Mainnet HD derivation path | Notes |
| --- | --- | --- |
| Transparent external (receive) | `m/44'/136'/0'/0/i` | Standard P2PKH receiving addresses (`a...`) |
| Transparent internal (change) | `m/44'/136'/0'/1/i` | Automatic change outputs for transparent spends |
| Spark master branch | `m/44'/136'/0'/6/1` | Default Spark account index (`DEFAULT_SPARK_NCOUNT = 1`) |
| Spark default receiving address | Diversifier `0` | Primary receiving address |
| Spark internal change address | Diversifier `9999` (`0x270F`) | Reserved for private change outputs from Spark spends |

Because both trees stem from the same BIP39 seed, backing up your 24 words (plus any optional BIP39 passphrase) backs up both your transparent and Spark coins.

!!! note "Wallet interoperability note"
    Spark's `s2` key component is derived using the literal label `"s2_generation"` in Firo Core and `libsparkmobile` (used by Campfire and Campfire PWA). Official Firo wallets implement this identically, so a 24-word seed created in Firo Core restores the same Spark addresses in Campfire and vice versa. Generic multi-coin wallets that only implement BIP44 transparent paths (`m/44'/136'/0'/0|1`) will **not** see your Spark balance.

## Spark key roles: Spend Key vs. Full View Key vs. Incoming View Key

Spark separates the ability to **spend** funds from the ability to **detect** transactions:

```mermaid
flowchart TD
    Seed["BIP39 Seed (24 words)"] --> SpendKey["Spend Key (controls spending)"]
    SpendKey --> FVK["Full View Key (detects incoming & outgoing spends)"]
    FVK --> IVK["Incoming View Key (detects incoming coins & memos)"]
    IVK --> Addrs["Diversified Spark Addresses (sm1...)"]
```

- **Spend Key**: Required to sign and authorize Spark spends. Never leaves your wallet (and stays encrypted on disk when your wallet is locked).
- **Full View Key (FVK)**: Allows inspecting incoming Spark coins, decrypted memos, and outgoing spend tags (so an auditor or watch-only setup can reconstruct the Spark balance and history) **without** being able to spend any funds. Exportable in Firo Core via **File > Export View Key...** or `firo-cli dumpsparkviewkey`.
- **Incoming View Key (IVK)**: Derives all diversified `sm1...` Spark addresses and detects incoming payments and encrypted 31-byte memos, but cannot detect when coins are subsequently spent.

!!! warning "Treat your Full View Key as privacy-sensitive"
    Sharing your Full View Key does not let anyone steal your FIRO, but it permanently reveals your wallet's Spark transaction history and balances to whoever holds it. Share it only when needed for auditing or accounting.

## Full node vs. ElectrumX light client

Firo wallets synchronize with the blockchain in one of two ways:

| Aspect | Full node (Firo Core / `firod`) | Light client (Campfire / Campfire PWA / Electrum-FIRO) |
| --- | --- | --- |
| Verification | Downloads and verifies every block, proof-of-work, Spark proof, and ChainLock locally | Trusts an ElectrumX server for block headers, UTXOs, and Spark coin-set data |
| Sync time | Hours for initial sync | Seconds to minutes |
| Disk & RAM | Tens of GB disk; moderate RAM | Hundreds of MB |
| Network privacy | Highest—scans all blocks locally; optional embedded Tor (`-torsetup=1`) | ElectrumX server sees which transparent script hashes you query (use built-in Tor or run your own ElectrumX server to avoid IP/query exposure) |
| Spark scanning | Scans every Spark mint and tag locally | Downloads Spark coin-set summaries and anonymity sets from ElectrumX and decrypts/proves locally using `libsparkmobile` |

Even in light clients like Campfire and Campfire PWA, **your private keys never leave your device** and all Spark zero-knowledge proofs are generated locally on your phone, desktop, or browser (via `libsparkmobile` / WebAssembly).

## Never run the same Spark seed in two wallets at once

!!! danger "Do not use one Spark seed concurrently in two wallets"
    Running the exact same BIP39 seed simultaneously in two active wallets (for example, Firo Core on a desktop **and** Campfire on a phone at the same time) leads to **Spark state desynchronization**.

Why this happens:

- Each wallet maintains a local index of Spark diversifiers, pending spends, linking tags, and coin-set checkpoints.
- If Wallet A spends a Spark coin or generates change while Wallet B is also open, Wallet B may display stale balances, attempt to spend already-spent Spark coins, or miss newly used diversifiers until its Spark cache is wiped and rescanned.
- If you want FIRO on both your desktop and your phone, **create a separate seed for each device** and send FIRO between them.
- If you are migrating from one wallet app to another, **close and stop using the old wallet** before restoring the seed in the new wallet. If you accidentally used both and see wrong balances, follow [Troubleshooting](troubleshooting.md#wrong-or-stuck-balance-after-using-one-seed-in-two-wallets).

## Next steps

- [Back up and restore your wallet](back-up-and-restore.md): safeguard your BIP39 seed and `wallet.dat` properly.
- [Send and receive](send-and-receive.md): see how transparent and Spark addresses behave in practice.
- [Keys and addresses (Developer)](../../dev/protocol/keys-and-addresses.md): exact byte encodings, Bech32m formats, and derivation formulas.
- [Run your own ElectrumX server (Developer)](../../dev/operate/electrumx-server.md): pair Campfire with your own `firod` full node for zero third-party trust.

*[BIP39]: Bitcoin Improvement Proposal 39
*[BIP44]: Bitcoin Improvement Proposal 44
*[FVK]: Full View Key
*[HD]: hierarchical deterministic
*[IP]: Internet Protocol
*[IVK]: Incoming View Key
*[P2PKH]: Pay-to-Public-Key-Hash
*[P2SH]: Pay-to-Script-Hash
*[PWA]: progressive web app
*[RAM]: random-access memory
*[UTXO]: unspent transaction output
*[UTXOs]: unspent transaction outputs
