# End-to-End Encryption

## What is it?

Encryption where a message stays protected from sender to recipient — only the two ends can read it, nobody in between (including the server relaying it). Built on **public-key (asymmetric) cryptography**: every person has a public key (shared with everyone) and a private key (kept secret).

## Why is it needed?

Two separate guarantees, solved by using the keys in opposite directions:

| Goal | Who encrypts/signs | Who decrypts/verifies | Guarantees |
|---|---|---|---|
| Confidentiality | A encrypts with **B's public key** | Only B's **private key** opens it | Only B can read |
| Authenticity | A signs with **A's private key** | Anyone verifies with A's **public key** | Message really came from A, unaltered |

## How does it work?

A sends a message to B:

1. **Encrypt** the message with B's *public* key → only B's private key can decrypt. A can be sure nobody else reads it.
2. **Sign** the message (or its hash) with A's *private* key → B verifies the signature with A's public key. B can be sure it came from A and wasn't tampered with.

The two directions are duals: private-key operation is only possible for the owner; public-key operation is open to everyone.

## E2E vs TLS — related but different layers

- [[TLS]] encrypts the **channel between client and server** — the server itself still sees plaintext. It protects "in transit over the network."
- E2E encrypts between the **end users** — even the server/relay can't read the message. It protects "end to end."
- They compose: WhatsApp messages are E2E-encrypted AND travel over TLS. Different trust boundaries.

## Important details

- Private key = identity. Whoever holds it *is* you — losing it loses the identity; leaking it lets anyone impersonate you.
- Real systems use asymmetric crypto mainly to exchange a fast **symmetric session key** — encrypting bulk data with public keys is too slow.
- "Sign" vs "encrypt" direction is the classic confusion point: sign = *your* private key (prove you're you), encrypt = *their* public key (only they can read).

## Related concepts

- [[TLS]]
- [[Protocol]]

## Projects / Journeys

## Sources

- [End-to-end Message Encryption](https://youtu.be/m_7xSIhxZL8)

## Questions / Things to revisit

- How do messengers verify a public key really belongs to the person (key fingerprints, safety numbers)?
- Key exchange / forward secrecy — how session keys get rotated (Signal's double ratchet).
