# Alexila CLI

Alexila is a service of BearV Holding B.V., established in the Netherlands.

`attest` is the command line tool of Alexila. A software supplier runs it in
its own environment and hands a customer a signed statement about a product,
**without sharing source code**.

It reads the dependency manifests of a project (npm, pnpm, Cargo, Python and
Go), can look at the product's TLS endpoints, and writes one CycloneDX 1.6
bill of materials:

- **SBOM:** the packages the manifests list, with versions.
- **CBOM:** the algorithms that known cryptographic libraries can provide, and
  for each probed endpoint the TLS version, cipher suite, key exchange
  (including the post-quantum hybrid X25519MLKEM768) and certificates.
- **AI-BOM:** the AI SDKs and frameworks among the dependencies.

It evaluates the result against dated policy profiles (NIST IR 8547, an EU DORA
baseline and an EU AI Act GPAI profile) and signs BOM, verdict and the list of
what was *not* scanned with your Ed25519 key.

The attestation holds no source code. It does hold package names, versions and
what you declare yourself: read it before you hand it over.

## Install

Download [release v0.1.0](https://github.com/alexila-security/alexila-cli/releases/tag/v0.1.0) with one of the lines below. Each
downloads one archive, checks its SHA-256 and unpacks only when it matches. It
leaves `attest` in the current directory: put it on your PATH, or write
`./attest` below.

### Linux

Statically linked: no particular distribution or glibc version is needed.

x86_64:

```sh
F=attest-v0.1.0-x86_64-unknown-linux-musl.tar.gz; curl -fsSLO https://github.com/alexila-security/alexila-cli/releases/download/v0.1.0/$F && echo "61d8aa57100e0f3a97842bec9f80bf5b26e22d754f190b0f9c98f9d78731902e  $F" | sha256sum -c - && tar -xzf $F attest && ./attest --version
```

ARM64:

```sh
F=attest-v0.1.0-aarch64-unknown-linux-musl.tar.gz; curl -fsSLO https://github.com/alexila-security/alexila-cli/releases/download/v0.1.0/$F && echo "eb09b37e144577237da98cea9e50cf68eb61e1164afb90ac87eba4967d95b9ce  $F" | sha256sum -c - && tar -xzf $F attest && ./attest --version
```

### macOS

Apple silicon:

```sh
F=attest-v0.1.0-aarch64-apple-darwin.tar.gz; curl -fsSLO https://github.com/alexila-security/alexila-cli/releases/download/v0.1.0/$F && echo "8012e819a5bad0f1baeacdad6a773c9ef98082a5f0d6f8d629cdcab92d63cf2d  $F" | shasum -a 256 -c - && tar -xzf $F attest && ./attest --version
```

Intel:

```sh
F=attest-v0.1.0-x86_64-apple-darwin.tar.gz; curl -fsSLO https://github.com/alexila-security/alexila-cli/releases/download/v0.1.0/$F && echo "e99efde4e7a3ec7a77f59ca67e13cae5c3d1455848e275db265fb688812635ac  $F" | shasum -a 256 -c - && tar -xzf $F attest && ./attest --version
```

### Windows

x86_64, PowerShell:

```powershell
$f = "attest-v0.1.0-x86_64-pc-windows-msvc.zip"; Invoke-WebRequest -UseBasicParsing "https://github.com/alexila-security/alexila-cli/releases/download/v0.1.0/$f" -OutFile $f; if ((Get-FileHash $f -Algorithm SHA256).Hash -eq "bd3d9c9f737566dc3c786593cc7ab5be82e2e8f904ea0192682a7a8a01ad60f2") { Expand-Archive -Force $f .; .\attest.exe --version } else { Write-Error "checksum mismatch: do not use the download" }
```

The digests are also in `SHA256SUMS.txt` of the release. The release is
immutable, and with the GitHub CLI you can check GitHub's attestation of it:

```sh
gh release verify v0.1.0 -R alexila-security/alexila-cli
```

The binaries are not signed with an Apple or Microsoft certificate.

## Use

**1. Make your signing key, once.** `supplier.key` is private and stays with
you; it is not encrypted, so store it as you would any secret. `supplier.pub`
is the public key you hand out.

```sh
attest keygen --out supplier
```

**2. Scan, evaluate and sign, for each release.** Run this in your project.
Leave out `--endpoint` if there is no endpoint to probe.

```sh
attest bundle --repo . --endpoint https://api.example.com --profiles nist-ir-8547,dora-baseline,eu-ai-act-gpai --key supplier.key --out attestation.dsse.json
attest verify attestation.dsse.json --pubkey supplier.pub
```

`bundle` exits with status 1 when a profile has findings of severity error.
The attestation is written all the same and records that verdict.

**3. Prove the key is yours, when a customer invited you.** Use the invitation
link you received:

```sh
attest prove attestation.dsse.json --invitation "<your invitation link>" --key supplier.key
```

It prints one line and sends nothing. On the invitation page, hand in
`attestation.dsse.json`, `supplier.pub` and that line.

`attest --help` and `attest <command> --help` describe every option.

## What a result means

A verdict is a statement about the declared scope only. The scan does not show
which algorithms your code uses or how they are configured, and the probe
reports one handshake, not everything an endpoint accepts. The signature is
Ed25519, a classical algorithm. An attestation is not legal advice and does
not establish compliance with a law or standard.

## Licence

BearV Holding B.V. is the licensor. The licence in the v0.1.0 archives names
Alexila, which is that company's service; from the next release it names BearV
Holding B.V. itself. The general terms, in Dutch, are at
<https://alexila.com/voorwaarden>.

The CLI is not open source. It is free to run internally and in your CI/CD
pipelines to make and verify Alexila attestations. The terms are in
`LICENSE-CLI.txt`, and the licences of the open-source components in
`THIRD-PARTY-NOTICES.txt`; both are in every download archive.
