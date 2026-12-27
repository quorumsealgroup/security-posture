# Quorum Seal Group Security Posture & Release Verification

This repository is the public security posture and release verification hub for **Quorum Seal Group (QSG)**.

**This repository contains public verification artifacts and security posture documentation only. It does not contain proprietary source code.**

## What QSG Watchdog does

QSG Watchdog is an offline background service for Windows and Linux. At a capability level, it:

- **Runs fully offline** on Windows and Linux as a local background service.
- **Enforces OS-level containment**, holding watched jobs inside hard limits set by the operating system itself.
- **Provides an instant emergency stop** that halts the service and its child processes immediately.
- **Keeps tamper-evident offline logs**, so any later change to the record can be detected and checked without the cloud.
- **Is non-custodial.** It never reads, stores, imports, transmits, or requests private keys, seed phrases, or signing credentials.
- **Has zero telemetry and zero phone-home.** No cloud account, no analytics, and no usage reporting.

Product details, editions, and pricing are on the QSG Watchdog page linked below.

## Official links

| Resource | Link |
| --- | --- |
| Quorum Seal Group | https://quorumsealgroup.com/ |
| QSG Watchdog | https://quorumsealgroup.com/watchdog/ |
| Threat & Custody Briefings | https://quorumsealgroup.com/briefings/ |
| Free Offline SHA-256 Verifier | https://quorumsealgroup.com/tools/ |
| QSG Watchdog Evaluation Brief (PDF) | https://quorumsealgroup.com/watchdog/QSG-Watchdog-Evaluation-Brief.pdf |

## Published release checksum

| Release file | SHA-256 | SHA-512 |
| --- | --- | --- |
| `QSG-Watchdog-v1.0.3.zip` | `d43f26970b3af915b008614a58d16e87982c8c753a006279652addaf3dbffd48` | `c88953419531fed88c6951177a81687b9bcd2953a517146721d61a35bbc2046544e2ec8a98129e9d4671e61f3e703206a9b1d52e77fbcf81a9f4676f4f018e2a` |
| `QSG-SealSign-v1.0.0.zip` | `96950c4c9c4a387785eae4a88c029509cf267617d2fd37ca52a0085946e54924` | `d84dc3a670202fd47b351b83fd614007871a764b34a9a88916df935f742a12877f2f4bb14208ad912b72cd7535d41606fc4bc49c82660e8f35480457d6290c6b` |

The same SHA-256 checksums are published in [`CHECKSUMS.txt`](CHECKSUMS.txt) in standard `sha256sum` format, and the SHA-512 checksums are published in [`CHECKSUMS-SHA512.txt`](CHECKSUMS-SHA512.txt) in standard `sha512sum` format.

Always take the expected checksum from an official Quorum Seal Group source, such as this repository or https://quorumsealgroup.com/tools/, and not only from the same place you downloaded the file.

## Verify a release

Follow the step-by-step offline guide in [`VERIFY.md`](VERIFY.md). It covers:

- Linux: `sha256sum`
- macOS: `shasum -a 256`
- Windows PowerShell: `Get-FileHash`
- Browser: the free, zero-upload verifier at https://quorumsealgroup.com/tools/

If the checksum does not match, do not install the file. Contact `hello@quorumsealgroup.com`.

## Report a security issue

See [`SECURITY.md`](SECURITY.md) for our coordinated vulnerability disclosure policy.

- Email: `hello@quorumsealgroup.com`
- Machine-readable contact: https://quorumsealgroup.com/.well-known/security.txt

## Repository contents

| File | Purpose |
| --- | --- |
| [`README.md`](README.md) | This overview |
| [`CHECKSUMS.txt`](CHECKSUMS.txt) | Published SHA-256 checksums for the QSG Watchdog v1.0.3 and QSG SealSign v1.0.0 releases |
| [`CHECKSUMS-SHA512.txt`](CHECKSUMS-SHA512.txt) | Published SHA-512 checksums for the same releases |
| [`VERIFY.md`](VERIFY.md) | Offline release verification guide |
| [`SECURITY.md`](SECURITY.md) | Coordinated vulnerability disclosure policy |

---

Quorum Seal Group (QSG) is a non-custodial security practice. QSG never takes custody of client keys and never asks for seed phrases.
