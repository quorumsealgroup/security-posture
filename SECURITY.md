# Security Policy

Quorum Seal Group (QSG) welcomes responsible reports of security issues in QSG products, release packages, and the public Quorum Seal Group website.

The full policy, including testing authorization and safe harbor for good-faith research, is the [QSG Vulnerability Disclosure Policy](https://quorumsealgroup.com/security/vulnerability-disclosure/).

## How to report

Send your report to:

- **Email:** `hello@quorumsealgroup.com`
- **Also accepted:** security@quorumsealgroup.com (same inbox)
- **Machine-readable contact (RFC 9116):** https://quorumsealgroup.com/.well-known/security.txt

Please use the subject line `Security report`.

## What to include

- The product, release version, or page affected
- A plain description of the issue and its potential impact
- The steps needed to reproduce it, if you have them
- Any supporting details, such as logs or screenshots, with secrets removed

Please do **not** include private keys, seed phrases, passwords, wallet addresses, or customer data in your report. QSG never needs them.

## Our commitment

- We aim to acknowledge your report within 3 business days.
- We aim to send a triage status within 10 business days.
- We will coordinate disclosure with you, normally within 90 days of receiving your report, and credit you if you would like to be named.
- We will not pursue legal action against good-faith researchers who follow the [Vulnerability Disclosure Policy](https://quorumsealgroup.com/security/vulnerability-disclosure/).
- QSG has no bug bounty program and does not offer payment for reports.

## Scope

In scope:

- QSG products and releases
- quorumsealgroup.com
- qsgcyber.com, including the online QSG Weigh Station at [https://qsgcyber.com/check](https://qsgcyber.com/check)
- mcp.qsgcyber.com
- QSG's public GitHub repositories under [quorumsealgroup](https://github.com/quorumsealgroup)

Out of scope:

- Denial-of-service or load testing
- Social engineering
- Physical attacks
- Spam
- Testing other people's data or accounts
- Third-party services that QSG does not control, including GitHub, Cloudflare, and Stripe

The [full policy](https://quorumsealgroup.com/security/vulnerability-disclosure/) lists all in-scope and out-of-scope items.

## Verify what you received

Before installing a QSG Watchdog release, check it against the published checksum. See [`VERIFY.md`](VERIFY.md) and [`CHECKSUMS.txt`](CHECKSUMS.txt).

QSG software releases are signed offline with hybrid Ed25519 and ML-DSA-65 signatures. You can verify a fix against the signed release using [QSG's release verification page](https://quorumsealgroup.com/keys/).
