# CLAUDE.md

## Project Overview

This is the **Helium, Inc. Hotspot Denylist** — a community-validated, cryptographically signed list of suspicious Hotspots on the Helium blockchain network. It was created per an [on-chain community vote](https://heliumvote.com/14iwaexUYUe5taFgb5hx2BZw74z3TSyonRLYyZU1RbddV4bJest) and implements [HIP-40](https://github.com/helium/HIP/blob/master/0040-validator-denylist.md).

**This is a data-driven repository, not a software project.** There is no application code — only a CSV of hotspot addresses, cryptographic manifests, and CI automation.

## Repository Structure

```
denylist.csv          # Main data: hotspot public keys in base58, one per line (~4,600 entries)
manifest.json         # Signed manifest: serial number, hash, and multisig signatures
public_key.json       # Multisig config: 6 public keys, 3-of-6 threshold required
.github/workflows/ci.yml           # CI: manifest verification, filter generation, releases
.github/ISSUE_TEMPLATE/             # Issue templates for addition/removal requests
```

## Key Files

| File | Purpose |
|---|---|
| `denylist.csv` | One base58 hotspot address per line, comma-terminated |
| `manifest.json` | Contains `serial` (YYYYMMDDHH format), `hash` (base64), and `signatures` array |
| `public_key.json` | Lists authorized signer public keys and required signature threshold (currently 3) |
| `filter.bin` | Generated binary XOR filter (gitignored, built by CI) |

## How It Works

1. A PR modifies `denylist.csv` to add/remove hotspot addresses
2. A new `manifest.json` is generated with an incremented serial number
3. Multisig members independently verify additions and provide cryptographic signatures
4. Once enough signatures (3 of 6) are collected, the PR is merged
5. CI validates the manifest and generates `filter.bin`
6. Tagging a commit triggers a GitHub release with the signed `filter.bin`

## Build & Verification

There is no traditional build system. The project uses [`xorf-generator`](https://github.com/helium/xorf-generator) for cryptographic operations:

```shell
# Verify manifest signatures
xorf-generator manifest verify -i denylist.csv

# Generate binary XOR filter
xorf-generator filter generate -i denylist.csv

# Generate a new manifest (incrementing serial)
xorf-generator manifest generate --input denylist.csv --serial <YYYYMMDDHH>
```

Signing requires [`helium-wallet-rs`](https://github.com/helium/helium-wallet-rs):

```shell
# Sign the data.bin produced by manifest verify
helium-wallet -f signing.key sign file data.bin
```

## CI/CD Pipeline

Defined in `.github/workflows/ci.yml`. Runs on:
- **Push to `main`** and **pull requests to `main`**: validates manifest, generates filter
- **Tags matching `[0-9]+`**: additionally creates a GitHub release with `filter.bin`

## Conventions

- **CSV format**: One base58 hotspot address per line, each line ends with a comma
- **Serial numbers**: Use `YYYYMMDDHH` format, always increment from previous
- **Signatures**: JSON array of `{address, signature}` pairs in `manifest.json`
- **Gitignored files**: `*.key` (private keys) and `*.bin` (generated filters) — never commit these
- **Contribution flow**: Use GitHub issue templates for addition/removal requests; see `CONTRIBUTING.md`

## Important Notes for AI Assistants

- **Do not modify `denylist.csv` without explicit instructions** — changes affect which Helium Hotspots can participate in Proof-of-Coverage
- **Do not modify `manifest.json` signatures** — they are cryptographically generated and cannot be fabricated
- **Do not commit `*.key` or `*.bin` files** — these are gitignored for security reasons
- **The `serial` field in `manifest.json` must always be incremented**, never reused or decremented
- **This repo has no tests, linters, or package managers** — validation is done entirely through `xorf-generator` in CI
- **The primary branch is `main`** (not `master`, though `master` exists as a legacy branch)
