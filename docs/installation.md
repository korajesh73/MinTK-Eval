# Installation and Verification

## Current status

**MinTK 1.1.14 Preview** is available for testing from this repository's
[Releases page](https://github.com/korajesh73/MinTK-Eval/releases/tag/v1.1.14-preview.1):
Desktop edition only, for macOS, Windows and Linux. MinTK Enterprise is not
distributed here.

These preview builds are not yet signed or notarised, so your system will warn
you on first launch. A licence key is required; get a free Personal licence at
https://mintk.io.

Download MinTK only from this repository's Releases page or from mintk.io. Do
not substitute a binary from a fork, file-sharing link, or email attachment.

## Verification procedure

Before installing a published artifact:

1. Download the artifact and its release checksum from the same MinTK-Eval
   release.
2. Compute SHA-256 locally.
3. Continue only if it exactly matches the release checksum.
4. Read the release notes for supported operating systems, known limitations,
   and the evaluation licence.

Examples of local checksum commands:

```text
macOS:   shasum -a 256 <artifact>
Linux:   sha256sum <artifact>
Windows: Get-FileHash <artifact> -Algorithm SHA256
```

## First-run safety checks

After a future installation, confirm the build version, make sure the local
gateway is reachable only as intended, and test with a non-sensitive request.
Do not put provider credentials into shell history, source control, or GitHub
Issues.
