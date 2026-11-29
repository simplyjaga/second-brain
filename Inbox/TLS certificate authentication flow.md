# TLS certificate authentication flow

Capture: how certificates prove identity during the TLS handshake. This should eventually be consolidated into the existing [[TLS]] note — it fills the open question about handshake internals.

## Mental model

A TLS certificate is not the encryption key for the whole session. It is more like a signed identity card:

- the certificate says **who** the server claims to be,
- a Certificate Authority (CA) signature says **which authority vouches for that identity**,
- the server proves it controls the certificate's private key by signing handshake data,
- ephemeral key exchange creates the actual session keys.

So certificate authentication and session encryption are connected, but they are not the same job.

## Normal server-authentication flow (TLS 1.3)

1. Client opens a TCP connection.
2. `ClientHello` — client sends supported TLS versions/ciphers, a random nonce, ephemeral key-share material, and usually the hostname it wants (SNI).
3. `ServerHello` — server chooses the connection parameters and sends its own ephemeral key-share material.
4. From those key shares, both sides derive the handshake encryption keys.
5. Server sends encrypted handshake messages containing its **certificate chain** (leaf first, then needed intermediates), `CertificateVerify`, and `Finished`.
6. `CertificateVerify` is a signature over the handshake transcript using the private key that belongs to the leaf certificate.
7. Client validates the certificate chain and `CertificateVerify`, then sends its own `Finished`.
8. As the handshake completes, both sides derive application traffic keys; the application protocol inside TLS starts — for example HTTP in HTTPS.

## What the client validates

The client does not trust the certificate just because the server sent it. It checks several independent facts:

| Check | Question answered |
|---|---|
| Hostname match | Is this certificate actually for `example.com` (normally in the Subject Alternative Name field)? |
| Validity period | Is the certificate currently within its `notBefore`/`notAfter` window? |
| Chain of trust | Do certificate signatures chain from the leaf through intermediates to a root CA already in the client's trust store? |
| Key usage / constraints | Is the certificate allowed to authenticate a server? Are intermediate CAs allowed to issue such certificates? |
| Revocation, when enforced | Has the certificate been revoked through CRL/OCSP-related mechanisms? |
| `CertificateVerify` | Does the server control the private key corresponding to the certificate's public key? |

## Chain of trust

A simplified chain looks like:

~~~text
trusted root CA certificate  (already in the client's trust store)
        └─ signs → intermediate CA certificate
                        └─ signs → leaf certificate (example.com)
~~~

The important detail: the trusted root is already installed in the browser/OS/application trust store. The server normally sends the leaf and intermediate certificates; the client does not need to download the root from the network. If the chain cannot reach a locally trusted root, authentication fails.

## Why copying a certificate is not enough

An attacker can copy a public certificate — certificates are not secret. But without the matching private key, the attacker cannot produce a valid `CertificateVerify` signature for the handshake. Also, because the signature covers the handshake transcript, changing handshake messages breaks verification.

The main trust weakness is therefore not “someone copied the certificate”; it is closer to:

- a CA incorrectly issuing a certificate for the domain,
- a trusted root/intermediate being compromised or improperly trusted,
- the client accepting an incomplete/wrong chain or ignoring validation errors.

## Server authentication vs mutual TLS

Normal HTTPS usually authenticates only the **server** at the TLS layer. The user/client is authenticated later inside the application using cookies, tokens, passwords, passkeys, etc.

In **mutual TLS (mTLS)**, the server also requests a client certificate. The client sends its certificate plus its own `CertificateVerify`, so both sides cryptographically prove identity during the TLS handshake.

## Questions / Things to explore

- Exact TLS 1.2 vs TLS 1.3 handshake differences — especially what changed in ordering, encryption of handshake messages, and key exchange.
- How revocation works in practice: CRLs, OCSP, OCSP stapling, soft-fail behavior.
- How browsers/OSes manage root trust stores and certificate transparency logs.
- Where certificate pinning fits, and why it is risky operationally.

## Sources

- [RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)
