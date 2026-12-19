# tg: the TruGrant admin CLI

Signed release binaries of `tg`, TruGrant's admin command-line tool. This repository holds
releases only; the source is built and signed by TruGrant's release workflow. Each release
has one binary per platform, `SHA256SUMS`, and `SHA256SUMS.sig`: an ECDSA P-256 signature
over `SHA256SUMS` made with TruGrant's release key, which lives in AWS KMS and signs nothing
but releases.

The public key is [`tg-release.pub`](tg-release.pub) here and
https://trugrant.com/downloads/tg-release.pub on our website. Its SHA-256 fingerprint
(of the DER form) is
`3ba2768fecf40d455f77eae363fdaef2f3f92d7d9e8496216959d328d218c286`:

```sh
openssl pkey -pubin -in tg-release.pub -outform DER | sha256sum
```

| Platform | File |
|---|---|
| Linux x86-64 (static) | `tg-x86_64-unknown-linux-musl` |
| Linux arm64 (static) | `tg-aarch64-unknown-linux-musl` |
| macOS Intel | `tg-x86_64-apple-darwin` |
| macOS Apple silicon | `tg-aarch64-apple-darwin` |
| Windows x86-64 | `tg-x86_64-pc-windows-msvc.exe` |

## Install on Linux or macOS

Set `t` to your platform's name from the table. The check needs only `openssl` and `curl`.

```sh
t=x86_64-unknown-linux-musl
base=https://github.com/trugrant-ai/tg-cli/releases/latest/download
curl -fsSL --remote-name-all "$base/tg-$t" "$base/SHA256SUMS" "$base/SHA256SUMS.sig" \
  https://trugrant.com/downloads/tg-release.pub
openssl dgst -sha256 -verify tg-release.pub -signature <(base64 -d SHA256SUMS.sig) SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS     # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
chmod +x "tg-$t"
sudo mv "tg-$t" /usr/local/bin/tg
```

`openssl` prints `Verified OK` and `sha256sum` prints `tg-<platform>: OK`. Stop if either
does not. The signature check is the one command:

```sh
openssl dgst -sha256 -verify tg-release.pub -signature <(base64 -d SHA256SUMS.sig) SHA256SUMS
```

(`<( )` needs bash or zsh. In another shell: `base64 -d SHA256SUMS.sig > SHA256SUMS.der` and
pass `-signature SHA256SUMS.der`.) With cosign instead of openssl:
`cosign verify-blob --key tg-release.pub --signature SHA256SUMS.sig --insecure-ignore-tlog SHA256SUMS`
(the signature is not in a transparency log; the key is what you trust).

For a fixed version, replace `latest/download` with `download/<tag>`, for example
`https://github.com/trugrant-ai/tg-cli/releases/download/v0.1.0`.

## Install on Windows (PowerShell)

```powershell
$base = "https://github.com/trugrant-ai/tg-cli/releases/latest/download"
$f = "tg-x86_64-pc-windows-msvc.exe"
foreach ($n in $f, "SHA256SUMS", "SHA256SUMS.sig") { Invoke-WebRequest "$base/$n" -OutFile $n }
Invoke-WebRequest https://trugrant.com/downloads/tg-release.pub -OutFile tg-release.pub
[IO.File]::WriteAllBytes("$PWD\SHA256SUMS.der", [Convert]::FromBase64String((Get-Content SHA256SUMS.sig -Raw).Trim()))
openssl dgst -sha256 -verify tg-release.pub -signature SHA256SUMS.der SHA256SUMS
$want = ((Select-String -Path SHA256SUMS -SimpleMatch $f).Line -split '\s+')[0]
$got = (Get-FileHash $f -Algorithm SHA256).Hash.ToLower()
if ($got -ne $want) { throw "SHA-256 mismatch: do not run $f" } else { "OK $f" }
Rename-Item $f tg.exe
```

`openssl` comes with Git for Windows (`C:\Program Files\Git\usr\bin\openssl.exe`).

## Use

```sh
tg help
```

`tg agent-key new` needs no account. Every other command talks to your tenant's admin API:
set `TG_URL` (https://app.trugrant.com) and `TG_TOKEN` (a CLI token made in the console).
Documentation: https://trugrant.com/docs/cli

## Security

Report a vulnerability to security@trugrant.com.
