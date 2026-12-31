# `blood-l402` — Agent & Contributor Guide

Lightning L402/LSAT macaroon verifier, BOLT-11 `payment_hash` binding, HTTPS gate, and `401`/`402` paywall (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_l402.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `macaroon.blood` — HMAC-SHA256 chained macaroon minting, caveat attenuation, and constant-time verification
- `bolt11.blood` — BOLT-11 Bech32 invoice parser extracting and binding `payment_hash`
- `protocol.blood` — L402 challenge/authorization header codec, preimage SHA-256 verification, and HTTPS gate
- `l402_tests.blood / bench_tests.blood` — Security, caveat-chain, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` (pure verification core) and constant-time MAC comparisons (`ct_eq`).
- Always bind preimage SHA-256 to both macaroon identifier and BOLT-11 `payment_hash`.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
