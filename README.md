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

| Release file | SHA-256 |
| --- | --- |
| `QSG-Watchdog-v1.0.1.zip` | `763e7ceb8b167af0b733132867a86fa98f959e770d14220912cef76930484a6a` |

The same checksum is published in [`CHECKSUMS.txt`](CHECKSUMS.txt) in standard `sha256sum` format.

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
| [`CHECKSUMS.txt`](CHECKSUMS.txt) | Published SHA-256 checksum for the QSG Watchdog v1.0.1 release |
| [`VERIFY.md`](VERIFY.md) | Offline release verification guide |
| [`SECURITY.md`](SECURITY.md) | Coordinated vulnerability disclosure policy |

---

Quorum Seal Group (QSG) is a non-custodial security practice. QSG never takes custody of client keys and never asks for seed phrases.
