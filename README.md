# Two-Tier PKI Lab — OpenSSL and SoftHSM2

A hands-on Public Key Infrastructure project built using OpenSSL 3, SoftHSM2 and PKCS#11 on macOS.

## What I built

- Root Certificate Authority (RSA 4096)
- Issuing Certificate Authority (RSA 4096)
- Separate SoftHSM2 tokens for CA private keys
- TLS server certificate issuance and validation
- Certificate Revocation List generation and revocation testing
- Token backup, restoration and signing verification

## Architecture

See [Architecture](docs/architecture.md) and [Architecture Diagram](diagrams/architecture.mmd).

## Technology

- macOS / Apple Silicon
- OpenSSL 3
- SoftHSM2
- PKCS#11 / libp11
- RSA and SHA-256
- TLS 1.3

## Verification

| Test | Result |
|---|---|
| Root CA verification | Passed |
| Certificate chain validation | Passed |
| CA key non-extractability | Verified |
| TLS hostname and IP verification | Passed |
| CRL signature verification | Passed |
| Revoked certificate rejection | Passed |
| Token backup and restoration | Passed |
| Restored-key signing test | Passed |

## Installation

```bash
brew install softhsm opensc openssl@3 libp11
```

## Security notes

This is a learning lab, not a production PKI deployment. SoftHSM2 provides software-based token storage, not the physical tamper resistance of a dedicated hardware security module.

The CA private keys were stored in SoftHSM2 and configured as non-extractable. The TLS server key was stored separately as a protected PEM file.

Never publish token storage, private keys, PINs, backups or live CA databases.

## Documentation

- [Architecture](docs/architecture.md)
- [Architecture diagram](diagrams/architecture.mmd)

## Author

Cybersecurity and Computer Networks project.
