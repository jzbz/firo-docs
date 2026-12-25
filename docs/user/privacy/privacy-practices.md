---
description: "Practical operational privacy habits for Firo users: Tor Quickstart, Dandelion++, avoiding timing and amount correlation, address hygiene, and protecting view keys."
---

# Privacy practices

Spark hides senders, recipients, and amounts on the blockchain, and Dandelion++ obscures transaction broadcasts on the peer-to-peer network. Even strong cryptography, however, can be weakened by everyday operational habits—such as leaking an IP address to a third-party server, reusing transparent addresses, or unshielding matching amounts back-to-back.

!!! info "Applies to"
    Verified against **Firo Core `v0.14.18.2`** (embedded Tor `0.4.9.11` Quickstart) and **Campfire `v2.7.5`** (Checked December 2026).

## Keep funds in Spark by default

The simplest and highest-impact privacy habit on Firo is to hold everyday funds inside Spark rather than leaving them in transparent UTXOs:

- **Mint promptly after receiving transparent FIRO:** Exchanges, mining pools, and legacy services often pay transparent `a...` addresses. Minting those coins into Spark prevents future transactions from linking back to the withdrawal source.
- **Transact Spark-to-Spark whenever possible:** A payment that stays entirely inside Spark never reveals the amount or either party's address on-chain.
- **Do not unshield until needed:** Unshielding creates a public UTXO with a visible amount and timestamp. Keep coins shielded until an actual transparent payment (such as an exchange deposit, masternode collateral, or Rosen Bridge lock) is required.

## Protect network-level privacy (Tor and Dandelion++)

### How Dandelion++ helps—and where it stops

Firo Core enables **Dandelion++** (`-dandelion=1`) by default. Instead of flooding a newly signed transaction to every connected peer immediately, the node relays it along a single randomly chosen stem path (rotated roughly every 600 seconds) with a 10% fluff probability per hop and a `10s + Poisson(20s)` embargo timer on mainnet.

Dandelion++ defends effectively against passive spy nodes listening across the P2P network, but it has two limits:

- **Masternodes disable Dandelion++:** Running `znode=1` forces `-dandelion=0` so quorum messages and block propagation stay deterministic. Never use a masternode server as a personal privacy wallet.
- **Local ISP and ElectrumX visibility:** Dandelion++ does not hide from your ISP that you are running a Firo node, nor does it hide a light wallet's IP address from the ElectrumX server it queries.

### Use Tor in Firo Core (`-torsetup=1`)

Firo Core `v0.14.18.2` bundles **Tor `0.4.9.11`** directly inside the binary for one-flag setup (**Tor Quickstart**). No separate system Tor daemon is required.

Add the following to `firo.conf` (or pass `-torsetup=1` on the command line):

```ini
torsetup=1
```

In Firo Core Qt, Tor Quickstart can also be enabled in **Settings → Options → Network**. When enabled, Firo Core starts its embedded Tor client automatically and routes P2P traffic over Tor, concealing your home IP address from peers and hiding Firo P2P connections from your ISP.

### Use Tor in Campfire

Campfire (`v2.7.5`) includes built-in Tor support:

1. Open Campfire **Settings** and enable **Tor**.
2. Wait for the Tor connection indicator to turn active before syncing or broadcasting transactions.
3. For stronger privacy, pair Campfire's built-in Tor with your own [ElectrumX-Firo server](../../dev/operate/electrumx-server.md) so no third-party server sees your balance queries or transaction broadcasts.

!!! note "Campfire PWA runs inside a browser"
    Campfire PWA (`v0.1.22`) connects to ElectrumX over WebSockets (`wss://:50004`) using the browser's network stack. To hide your IP address when using the PWA, access it through Tor Browser or a trusted VPN, and point it to a personal ElectrumX server if available.

## Avoid timing and amount correlation

Most practical deanonymization of shielded pools happens at the transparent boundary—when coins enter or leave Spark—rather than by breaking zero-knowledge proofs.

| Risky pattern | Why it leaks information | Better practice |
| --- | --- | --- |
| Minting `73.4182 FIRO` and unshielding `73.40 FIRO` 5 minutes later | Unique amount + short time gap strongly links the mint and the spend | Keep a standing Spark balance, wait across multiple blocks/hours, and unshield only the portion needed |
| Withdrawing from Exchange A → Mint → Unshield full amount → Deposit to Exchange B | Both exchanges see nearly identical amounts within a tight window | Split unshields across time and non-identical amounts, or avoid round-tripping through transparent addresses |
| Minting a single coin and spending it in the very next block | Minimal new cover-set activity between mint and spend | Allow time for additional blocks and cover-set activity before unshielding |
| Paying an exact invoice directly via unshield immediately after minting | Links transparent funding source directly to the merchant's invoice amount | Hold funds in Spark ahead of time before making payments |

## Address hygiene: Spark diversifiers vs. transparent reuse

Spark addresses and transparent addresses behave very differently when reused:

- **Transparent addresses (`a...` / `Z...`) — never reuse:** Every payment to the same transparent address is publicly clustered together on the blockchain. Always generate a fresh transparent address for each withdrawal, mining payout change, or two-step exchange deposit.
- **Spark addresses (`sm1...`) — on-chain unlinkable, off-chain linkable:** Because Spark encrypts every output uniquely, two on-chain payments sent to the same `sm1...` address cannot be linked together by blockchain observers. However, giving the exact same `sm1...` string (or `@name`) to two different people allows *those people* to compare notes off-chain and realize they paid the same recipient.
- **Generate distinct Spark addresses per context:** Firo wallets derive unlimited Spark addresses from the same seed via diversifiers (`getnewsparkaddress` in Firo Core). Use separate Spark addresses for unrelated counterparties, public donations, and [Spark Names](spark-names.md).

## Protect view keys and wallet backups

- **View keys expose full Spark history permanently:** `dumpsparkviewkey` (and **File → Export View Key...**) exports the wallet's Spark **Full View Key**. It cannot spend funds, but it decrypts every past and future incoming Spark coin and memo *and* reveals when those coins are spent via linking tags. Share it only when genuinely required for auditing or accounting.
- **Encrypt wallet files and backups:** Encrypt `wallet.dat` in Firo Core with a strong passphrase, and store mnemonic seed phrases offline rather than in cloud notes, screenshots, or chat messages. See [Back up and restore](../wallets/back-up-and-restore.md).
- **Keep private memos minimal:** Spark memos are encrypted to the recipient, so the public chain cannot read them—but they remain stored in both the sender's and recipient's wallet databases and are readable by anyone with the recipient's view key. Do not put unnecessary personally identifying information in memos.

## Quick operational checklist

- [ ] Hold everyday balances in Spark rather than transparent addresses.
- [ ] Enable Tor Quickstart (`torsetup=1`) in Firo Core or built-in Tor in Campfire.
- [ ] Generate a fresh transparent `a...` address for every exchange deposit or withdrawal.
- [ ] Wait between minting and unshielding, and avoid matching unique amounts across the shielded boundary.
- [ ] Keep masternode collateral and hot masternode servers separate from personal privacy wallets.
- [ ] Restrict access to exported Spark view keys.

## Next steps

- [Privacy and Spark](index.md) — understand cover sets, Grootle, Bulletproofs+, Chaum V2, and Dandelion++.
- [Use Spark](use-spark.md) — practical guide to minting, spending, and exporting view keys.
- [Exchange addresses](exchange-addresses.md) — two-step workflow for `EXX...` deposits.
- [Cold storage and security](../security/cold-storage.md) — protect long-term holdings and seed phrases.
- [Run an ElectrumX server](../../dev/operate/electrumx-server.md) — back Campfire with your own private server.

*[IP]: Internet Protocol
*[ISP]: internet service provider
*[P2P]: peer-to-peer
*[PWA]: Progressive Web App
*[UTXO]: unspent transaction output
*[VPN]: virtual private network
