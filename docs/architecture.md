# PKI Architecture

The lab uses a two-tier Public Key Infrastructure (PKI).

## Certificate hierarchy

- **Root CA:** Acts as the trust anchor and signs the Issuing CA certificate.
- **Issuing CA:** Issues end-entity certificates and maintains a Certificate Revocation List (CRL).
- **TLS server:** Uses a server certificate issued by the Issuing CA.

## Key protection

The Root CA and Issuing CA RSA private keys are generated and stored in separate SoftHSM2 tokens. OpenSSL accesses them through the PKCS#11 provider.

The CA private keys are configured as sensitive and non-extractable.

The TLS server uses a separate 2048-bit RSA private key stored as a protected local PEM file.

## Certificate validation

The server certificate is validated through the Issuing CA to the Root CA trust anchor. TLS hostname and IP address validation are tested independently.

## Revocation

The Issuing CA generates and signs a CRL. The lab revokes the server certificate and verifies that certificate validation fails when CRL checking is enabled.

## Disaster recovery

Both SoftHSM token stores are backed up and restored into a separate test environment. The restored keys are checked for their non-extractable attributes, and a signing test confirms that the restored Issuing CA key remains usable.
