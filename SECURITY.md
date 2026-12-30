# Security Policy (`blood-l402`)

> **Pre-Alpha / Unaudited:** `blood-l402` is experimental, built on pre-alpha `anomalyco/blood` (`v0.0.26`), and relies on Blood's unaudited `std.crypto` primitives (`sha256`, `hmac_sha256`, `ct_eq`). It implements a BOLT-11 header/amount/charset parser (not full Bech32 checksum or secp256k1 invoice signature recovery) and first-party V2-style macaroons (third-party discharge macaroons are rejected fail-closed). Do **not** deploy with real mainnet Lightning funds without an independent security audit and hardened LND/CLN/Phoenixd payer integration.

## Security Scope

High-priority issues for `blood-l402` include:
- Any bypass of macaroon HMAC-SHA256 verification, caveat attenuation chaining, or fail-closed caveat evaluation (`expires_at`, `service`, `path_prefix`, `max_sats`, unknown/malformed caveats)
- Any `SHA-256(preimage)` payment-hash binding bypass in `verify_preimage` or `verify_l402_request`
- Any path where `fetch_with_l402` / `fetch_request_with_l402` sends requests or bearer credentials over non-`https://` transport, or invokes `LightningPayer.pay_invoice` when the invoice exceeds `max_sats` (including sub-sat millisatoshi rounding), targets the wrong `LightningNetwork`, omits an amount, fails `payment_hash` equality with the macaroon v0 identifier, or pairs with an invalid macaroon
- BOLT-11 integer overflow, sub-millisatoshi truncation, mixed-case acceptance, or header-injection (`WWW-Authenticate` / `Authorization`) bypasses
- Any accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
