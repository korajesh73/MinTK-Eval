# Installation and Verification

## Current status

No MinTK Evaluation artifact has been published in this repository yet. There
is therefore nothing to download or install from GitHub at this time.

Do not substitute a binary from a fork, file-sharing link, or email attachment.
A legitimate evaluation release will be attached to the repository's
[Releases](../../releases) page and will identify its exact version, supported
platform, SHA-256 checksum, and licence terms.

## Verification procedure for a future release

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
