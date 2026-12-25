# Security Policy

Quorum Seal Group (QSG) welcomes responsible reports of security issues in QSG products, release packages, and the public Quorum Seal Group website.

## How to report

Send your report to:

- **Email:** `hello@quorumsealgroup.com`
- **Machine-readable contact (RFC 9116):** https://quorumsealgroup.com/.well-known/security.txt

Please use the subject line `Security report`.

## What to include

- The product, release version, or page affected
- A plain description of the issue and its potential impact
- The steps needed to reproduce it, if you have them
- Any supporting details, such as logs or screenshots, with secrets removed

Please do **not** include private keys, seed phrases, passwords, wallet addresses, or customer data in your report. QSG never needs them.

## Our commitment

- We will acknowledge your report by email.
- We will review it, confirm the issue where we can, and keep you informed of progress.
- We will coordinate disclosure timing with you and credit you if you would like to be named.
- We will not pursue action against researchers who report in good faith, avoid accessing or changing data that is not theirs, and give us a reasonable opportunity to address the issue before publishing details.

## Scope

In scope:

- QSG Watchdog release packages and their published checksums
- The public website at https://quorumsealgroup.com/

Out of scope:

- Denial-of-service or load testing
- Social engineering of QSG staff or customers
- Issues in third-party services that QSG does not operate

## Verify what you received

Before installing a QSG Watchdog release, check it against the published checksum. See [`VERIFY.md`](VERIFY.md) and [`CHECKSUMS.txt`](CHECKSUMS.txt).
