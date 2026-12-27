# Verify a QSG Watchdog Release Offline

Use this guide to confirm that your copy of `QSG-Watchdog-v1.0.3.zip` is exactly the file Quorum Seal Group published. Every method below runs on your own machine. None of them uploads your file.

## Published checksum

```text
Release file: QSG-Watchdog-v1.0.3.zip
SHA-256:      0bc831e6ce95309460f8adab06c949e1e96a8feb2d8935bdba98ebc2fc27fa0b
SHA-512:      62b8c188330f3c5e21ed94d41eaaef61c483425ffe48bedacc6fc45f4ad0582466655d38f410af4969b24f62cab847b0d15733f94e8df76f4349cc8b3fc7c319
```

The same value is listed in [`CHECKSUMS.txt`](CHECKSUMS.txt).

## Before you start

1. Download `QSG-Watchdog-v1.0.3.zip` through the delivery channel provided with your purchase.
2. Save it in a folder you can open from a terminal or from PowerShell.
3. Do not unzip or install the file until the checksum matches.

## Linux (`sha256sum`)

Open a terminal in the folder that contains the zip file and run:

```bash
sha256sum QSG-Watchdog-v1.0.3.zip
sha512sum QSG-Watchdog-v1.0.3.zip
```

To check the file against `CHECKSUMS.txt` automatically, place both files in the same folder and run:

```bash
sha256sum -c CHECKSUMS.txt
```

A match prints:

```text
QSG-Watchdog-v1.0.3.zip: OK
```

## macOS (`shasum -a 256`)

Open Terminal in the folder that contains the zip file and run:

```bash
shasum -a 256 QSG-Watchdog-v1.0.3.zip
```

To check the file against `CHECKSUMS.txt` automatically, place both files in the same folder and run:

```bash
shasum -a 256 -c CHECKSUMS.txt
```

A match prints:

```text
QSG-Watchdog-v1.0.3.zip: OK
```

## Windows PowerShell (`Get-FileHash`)

Open PowerShell in the folder that contains the zip file and run:

```powershell
Get-FileHash .\QSG-Watchdog-v1.0.3.zip -Algorithm SHA256
```

PowerShell prints the hash in uppercase. That is expected. SHA-256 comparison is not case-sensitive.

## Browser (free, zero-upload verifier)

1. Open https://quorumsealgroup.com/tools/.
2. Select **Load Watchdog v1.0.3 expected hash**, or paste the published SHA-256 into the expected checksum field.
3. Drop `QSG-Watchdog-v1.0.3.zip` onto the verifier, or choose it with the file picker.
4. Read the result.

The file is hashed inside your browser and is never uploaded. Once the page has loaded, the check works offline.

## Read the result

- **Match:** the computed SHA-256 is identical to `0bc831e6ce95309460f8adab06c949e1e96a8feb2d8935bdba98ebc2fc27fa0b`. The browser verifier shows **VERIFIED**. You can continue with installation.
- **No match:** the computed SHA-256 differs, even by one character. The browser verifier shows **MISMATCH**, and the `-c` checks report a failure. Do not install the file. Download it again from your official delivery channel. If it still does not match, contact `hello@quorumsealgroup.com`.

Compare the full 64-character digest, not just the beginning or the end.

## Contact

Questions about release verification: `hello@quorumsealgroup.com`
