---
description: Step-by-step instructions to verify GPG signatures and SHA-256 checksums for Firo Core, Campfire, Electrum-FIRO, Firominer, and Campfire PWA.
---

# Verify downloads

!!! abstract "In short"
    Before running any downloaded Firo binary, verify that the release's `SHA256SUMS` file carries a valid GPG signature from Firo's release signing key (`reuben@firo.org`), then verify that your downloaded archive matches the SHA-256 hash inside `SHA256SUMS`.

!!! info "Applies to"
    Firo Core `v0.14.18.2`, Campfire `v2.7.5`, Campfire PWA `v0.1.22`, Electrum-FIRO `4.1.5.8`, and Firominer `v1.6.0` (Checked December 2026).

## How release verification works

Verifying a download is a two-step chain of trust:

```mermaid
flowchart LR
    Key["Firo GPG Key (reuben.asc)"] -->|verifies signature on| Sums["SHA256SUMS / .asc"]
    Sums -->|lists expected hash for| Bin["Downloaded Binary / Archive"]
    Local["Local SHA-256 Hash"] -->|must match exactly| Sums
```

1. **Authenticity (GPG signature):** Confirms the checksum list was signed by Firo's official release key and has not been tampered with.
2. **Integrity (SHA-256 checksum):** Confirms the binary file you downloaded matches the exact byte sequence covered by that signed checksum list.

Checking only a SHA-256 hash copied from the same web page without checking its GPG signature does not protect against a compromised website or mirror—an attacker who replaces the binary can replace an unsigned hash on the page at the same time.

## Step 1: Import and verify Firo's GPG signing key

Firo publishes its release signing key (`reuben.asc`) at both `https://firo.org/reuben.asc` and the root of the Firo Core repository (`https://raw.githubusercontent.com/firoorg/firo/master/reuben.asc`). Download the key and verify its exact fingerprint before trusting it.

- **Key type:** `ed25519` (created `2020-11-18`)
- **User ID:** `reuben@firo.org <reuben@firo.org>`
- **Exact fingerprint:** `0186 454D 63E8 3D85 EF91  DE4E 1290 A1D0 FA7E E109`

=== "Linux / macOS"

    ```bash
    curl -fLO https://firo.org/reuben.asc
    gpg --import reuben.asc
    gpg --fingerprint reuben@firo.org
    ```

=== "Windows (PowerShell with Gpg4win)"

    ```powershell
    Invoke-WebRequest -Uri "https://firo.org/reuben.asc" -OutFile "reuben.asc"
    gpg --import reuben.asc
    gpg --fingerprint reuben@firo.org
    ```

Confirm the printed fingerprint matches character for character:

```text
pub   ed25519 2020-11-18 [SC]
      0186 454D 63E8 3D85 EF91  DE4E 1290 A1D0 FA7E E109
uid           [ unknown] reuben@firo.org <reuben@firo.org>
sub   cv25519 2020-11-18 [E]
```

!!! tip "Cross-check the fingerprint from multiple sources"
    Compare the fingerprint shown by `gpg --fingerprint` against `https://firo.org/reuben.asc`, the `reuben.asc` file in the `firoorg/firo` GitHub repository, and independent community announcements. If even one character differs, stop and do not use the key.

## Step 2: Download the release files and checksums

Download both the installer/archive for your platform and the release's checksum and signature files from the official GitHub Releases page:

| Software | Latest verified version | Official releases URL |
|---|---|---|
| **Firo Core** | `v0.14.18.2` | `https://github.com/firoorg/firo/releases` |
| **Campfire** | `v2.7.5` | `https://github.com/firoorg/campfire/releases` |
| **Electrum-FIRO** | `4.1.5.8` | `https://github.com/firoorg/electrum-firo/releases` |
| **Firominer** | `v1.6.0` | `https://github.com/firoorg/firominer/releases` |

Depending on the release, checksums are published either as a clearsigned `SHA256SUMS.asc` (or `SHA256SUMS` containing an embedded PGP signature) or as a pair consisting of `SHA256SUMS` and a detached signature file (`SHA256SUMS.asc` / `SHA256SUMS.sig`). Some Electrum-FIRO builds also provide per-file detached `.asc` signatures (such as `electrum-firo-4.1.5.8.AppImage.asc`).

## Step 3: Verify the GPG signature

Place the downloaded release archive and checksum/signature files in the same directory, then run GPG verification.

=== "Clearsigned checksum file (`SHA256SUMS` or `SHA256SUMS.asc`)"

    ```bash
    gpg --verify SHA256SUMS.asc
    ```

=== "Detached signature (`SHA256SUMS.asc` + `SHA256SUMS`)"

    ```bash
    gpg --verify SHA256SUMS.asc SHA256SUMS
    ```

=== "Per-binary detached signature (e.g., Electrum-FIRO)"

    ```bash
    gpg --verify electrum-firo-4.1.5.8-x86_64.AppImage.asc electrum-firo-4.1.5.8-x86_64.AppImage
    ```

Check **both** of the following lines in the output:

```text
gpg: Good signature from "reuben@firo.org <reuben@firo.org>" [unknown]
Primary key fingerprint: 0186 454D 63E8 3D85 EF91  DE4E 1290 A1D0 FA7E E109
```

!!! warning "Understand the `[unknown]` trust warning"
    GPG prints `WARNING: This key is not certified with a trusted signature!` whenever you have not manually assigned local trust (`gpg --edit-key`) or built a web of trust to that key. That warning is normal on a fresh GPG keyring. What matters is seeing **`Good signature`** paired with the exact primary key fingerprint `0186 454D 63E8 3D85 EF91  DE4E 1290 A1D0 FA7E E109`.

!!! danger "Do not ignore a `BAD signature` or mismatched fingerprint"
    If GPG reports `BAD signature`, `Can't check signature: No public key`, or any fingerprint other than `0186 454D 63E8 3D85 EF91  DE4E 1290 A1D0 FA7E E109`, delete the downloaded files and do not run them.

## Step 4: Verify the SHA-256 file hash

Once the signature on `SHA256SUMS` (or `SHA256SUMS.asc`) is valid, verify that the binary you downloaded matches the exact SHA-256 digest listed inside that signed file.

=== "Linux (`sha256sum`)"

    Check the downloaded file directly against the signed list:

    ```bash
    sha256sum --ignore-missing --check SHA256SUMS
    ```

    Look for `<filename>: OK`. If you verified a clearsigned `SHA256SUMS.asc`, you can pass `SHA256SUMS.asc` to `sha256sum --ignore-missing --check` or compute the hash explicitly and compare it line-by-line:

    ```bash
    sha256sum firo-0.14.18.2-x86_64-linux-gnu.tar.gz
    ```

=== "macOS (`shasum -a 256`)"

    ```bash
    shasum -a 256 --ignore-missing -c SHA256SUMS
    ```

    Or print the single file's digest and compare it against the matching entry in `SHA256SUMS`:

    ```bash
    shasum -a 256 firo-0.14.18.2-osx.dmg
    ```

=== "Windows (PowerShell `Get-FileHash`)"

    Compute the SHA-256 hash of the downloaded file (case-insensitive):

    ```powershell
    (Get-FileHash .\firo-0.14.18.2-win64-setup.exe -Algorithm SHA256).Hash.ToLower()
    ```

    Compare the output against the corresponding line in the verified `SHA256SUMS` file:

    ```powershell
    Select-String -Pattern "firo-0.14.18.2-win64-setup.exe" .\SHA256SUMS
    ```

The 64-character hex strings must match completely.

### Software-specific notes

- **Firo Core (`v0.14.18.2`):** Linux users installing via Flathub (`org.firo.firo-qt`) rely on Flathub's signed build pipeline; if you require direct signature verification against `reuben.asc`, use the release tarballs from `https://github.com/firoorg/firo/releases`.
- **Campfire (`v2.7.5`):** Desktop installers (Linux AppImage, macOS, Windows) and Android APKs are published on `https://github.com/firoorg/campfire/releases` with checksums. Mobile store builds (Google Play, Apple App Store) are signed by store distribution keys rather than `reuben.asc`.
- **Electrum-FIRO (`4.1.5.8`):** Remember that Electrum-FIRO is transparent-only (no Spark support). Verify the release assets on `https://github.com/firoorg/electrum-firo/releases` using the same `reuben.asc` key.
- **Firominer (`v1.6.0`):** Choose the matching variant (`cuda12.9-opencl` for NVIDIA GPUs with Linux driver `>= 575.57.08` or Windows driver `>= 576.57`, or `opencl` for AMD/non-NVIDIA GPUs) from `https://github.com/firoorg/firominer/releases` and check its hash against the release checksum file before running on a mining rig.

## Verifying Campfire PWA signed service-worker releases

Campfire PWA (`v0.1.22`, hosted at `https://pwa.buyfiro.app`) runs in a web browser without a traditional desktop installer, so it uses a different verification mechanism built around signed service-worker bundles:

1. **In-app verification of every release:** Each Campfire PWA release manifest is cryptographically signed using the project's release public key (`keys/release_public.jwk` in `firoorg/campfire-firo-pwa`), and lists the hash of every application file. The service worker verifies the release signature and every file hash before activating a new version, and only installs updates when you explicitly tap **Check for updates**.
2. **Independent deployment verification:** You can verify what a live Campfire PWA origin is serving from the command line using the repository's verification script and pinned public key:

    ```bash
    git clone https://github.com/firoorg/campfire-firo-pwa
    cd campfire-firo-pwa
    node tools/check_deploy.mjs https://pwa.buyfiro.app/ --public keys/release_public.jwk
    ```

3. **Loader trust boundary:** Because browsers periodically re-fetch the small service-worker loader from the hosted origin in the background (roughly once a day) before application code executes, using a hosted instance trusts both the release signing key and the host operator. While the app is open it detects an unsigned loader and halts, but it cannot prevent a browser from fetching a modified loader while closed. Users who want zero third-party update trust can generate their own signing key (`node tools/keygen.mjs`), build with `--mirrors none`, and self-host on a dedicated HTTPS origin.

## Next steps

- [Keep your FIRO safe](index.md) — review the full self-custody security model.
- [Cold storage](cold-storage.md) — move long-term holdings onto hardware wallets or offline setups.
- [Run a Firo full node](../run/index.md) — install and configure verified `firod` binaries.
- [Upgrades and hard forks](../run/upgrades.md) — follow safe upgrade procedures when new releases ship.

*[APK]: Android Package Kit
*[GPG]: GNU Privacy Guard
*[PGP]: Pretty Good Privacy
*[PWA]: Progressive Web App
*[SHA-256]: Secure Hash Algorithm 256-bit
