# INCIDENT LOG

## 2026-12-15 — TX_001 commitment validation

A preliminary TX_001 commitment hash (b2688b1f...c1f05e) was declared invalid before publication because it was not backed by a conserved 32-byte sequence whose generation could be verified. It was never published and will never be used.

A second candidate commitment (d362124d...d00864) was also declared invalid because its underlying sequence could not be independently verified or confirmed as conserved.

TX_001 remains pending its first verifiable generation using a cryptographically secure random number generator, with the original bytes conserved privately.

TX_002 and the canonical rules v1.0 remain unchanged.

Transparency and verifiability take precedence over narrative convenience.
