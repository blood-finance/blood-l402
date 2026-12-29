# Contributing to `blood-l402`

`blood-l402` is a pure, deterministic, zero-capability (`caps: []`) L402 / LSAT Lightning HTTP 402 protocol library written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions. HTTP transport and Lightning invoice payment remain injected via pure Blood services (`L402Transport`, `LightningPayer`).
- **Zero floating-point math:** All BOLT-11 millisatoshi conversions, ceiling satoshi bounds, varints, and caveat limits use exact integer arithmetic with explicit overflow checks.
- **Fail-closed caveats & pre-payment spend enforcement:** Unknown or malformed macaroon caveats MUST fail with `Error.UnsatisfiedCaveat`; `fetch_with_l402` / `fetch_request_with_l402` MUST verify macaroon encoding, pin `expected_network`, reject amountless invoices, and enforce `msats_to_sats_ceil(msats) <= max_sats` strictly **before** calling `LightningPayer.pay_invoice`.
- **Constant-time cryptographic comparisons:** Always compare HMAC-SHA256 macaroon signatures and `SHA-256(preimage)` payment hashes with `std.crypto.ct_eq`.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --diff origin/main --fail-under 85
```

*(Pass `--allow-empty` to `blood-mutants` on docs-only/test-only PRs.)* Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers resolve cleanly. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
