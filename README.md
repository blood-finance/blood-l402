<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-l402 — Lightning L402 / LSAT macaroons, BOLT-11 payment_hash binding & HTTP 402 paywall" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Lightning L402 / LSAT macaroons, BOLT-11 payment_hash binding &amp; HTTP 402 paywall.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-95.56%25-238636?style=flat-square" alt="Mutation kill rate 95.56%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="#quick-example">Demo</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, `macos-arm64`) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production host `needs {}` · service-injected `L402Transport` / `LightningPayer` · zero floats |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint · 11/11 VM & `-O3` native · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (717 cases, 26 corpus, **1,416 edges** observed) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **95.56%** (280/293 viable killed, 13 survived, **0 unviable**, 0 timeouts) |
| **Native `-O3` Speed** | `bench_verify_l402_token`: **935.1 ns/iter** (full auth + V2 macaroon + 4 caveats + preimage) · `bench_parse_bolt11_and_headers`: **748.3 ns/iter** (4 BOLT-11s + both L402 headers) |

## Features (`v0.1.0`)

- **Compact Deterministic V2-Style Macaroons (`macaroon.blood`):**
  - `mint_macaroon(root_key, location, identifier)` derives the domain-separated root key via `HMAC-SHA256("macaroons-key-generator", root_key)` and signs `identifier`.
  - `add_first_party_caveat(mut mac, caveat)` chains `sig = HMAC-SHA256(sig, caveat)` up to `MAX_CAVEATS = 32`.
  - `verify_macaroon(mac, root_key, ctx)` verifies the full HMAC-SHA256 chain using constant-time equality (`std.crypto.ct_eq`) before evaluating every first-party caveat **strictly fail-closed** (`expires_at=<u64>`, `service=<name>`, `path_prefix=<prefix>`, `max_sats=<u64>` — unknown or malformed caveats always fail with `Error.UnsatisfiedCaveat`).
  - Deterministic V2-style binary framing & strict RFC 4648 padded Base64 codecs (`encode_macaroon_bytes`, `decode_macaroon_bytes`, `encode_macaroon_base64`, `decode_macaroon_base64`) bounded by `MAX_MACAROON_BYTES = 8192` and `MAX_CAVEATS = 32`.
- **Strict BOLT-11 Prefix/Amount/Payment-Hash Parser & Preimage Binding (`bolt11.blood`):**
  - `parse_bolt11_prefix(invoice)` parses all 4 Lightning networks (`Mainnet` `lnbc`, `Testnet` `lntb`, `Regtest` `lnbcrt`, `Signet` `lntbs`), optional integer amounts with multipliers (`m`, `u`, `n`, `p`, or bare BTC) into exact `amount_msats: Option<u64>`, rejecting `u64` overflow, leading zeros, sub-millisatoshi `p` fractions, mixed case, invalid Bech32 data characters, and lengths below `MIN_BOLT11_DATA_LEN = 117`.
  - `extract_bolt11_payment_hash(invoice)` decodes the BOLT-11 `p` tagged field (52 5-bit Bech32 words) into the 32-byte `payment_hash`, rejecting missing, duplicate, wrong-length, truncated, or non-zero-padded `p` fields.
  - `msats_to_sats_ceil(msats)` computes overflow-proof `ceil(msats / 1000)` for hard satoshi spend caps.
  - `verify_preimage(preimage32, expected_payment_hash32)` verifies `SHA-256(preimage32) == expected_payment_hash32` in constant time.
- **L402 / LSAT Codecs, Paywall Middleware, and Spend-Capped Client (`protocol.blood`):**
  - `format_www_authenticate` / `parse_www_authenticate` (`L402 macaroon="...", invoice="..."`, plus legacy `LSAT` prefix; strict duplicate-parameter, unknown-parameter, and injection rejection).
  - `format_authorization` / `parse_authorization` (`L402 <macaroon_b64>:<64_hex_preimage>`, exact 32-byte hex decoding).
  - Canonical 66-byte L402 v0 macaroon identifier helpers (`encode_l402_identifier`, `decode_l402_identifier`, `extract_l402_payment_hash`).
  - `verify_l402_request` and `serve_l402_paywall` verifying header syntax, V2 macaroon HMAC chain, fail-closed caveats, and `SHA-256(preimage) == payment_hash` bound into the macaroon identifier; reserves `402 Payment Required` strictly for missing credentials and returns `401 Unauthorized` when presented credentials fail verification.
  - Pure Blood services `LightningPayer` and `L402Transport`, plus `fetch_with_l402(url, max_sats, expected_network)` / `fetch_request_with_l402` enforcing `https://` transport (`Error.InsecureTransport`), canonical v0 macaroon-to-invoice `payment_hash` equality (`Error.PaymentHashMismatch`), network pinning, amount requirement, and hard `max_sats` spend ceiling **strictly before** calling `LightningPayer.pay_invoice`, plus post-payment `SHA-256(preimage)` verification.

## Install

```sh
blood pkg add github:blood-finance/blood-l402@v0.1.0 --name blood_l402
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_l402"
        source: .Git {
            url: "https://github.com/blood-finance/blood-l402"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_l402
```

## Quick Example

```blood
namespace demo

pub fn call_paid_api() -> str needs { blood_l402.L402Transport, blood_l402.LightningPayer } fails { blood_l402.Error } {
    // Enforces https:// transport, macaroon-to-invoice payment_hash binding, Lightning Mainnet
    // pinning, and a hard 500 sat spend ceiling strictly before LightningPayer is ever invoked.
    let outcome: blood_l402.L402FetchOutcome = blood_l402.fetch_with_l402(
        "https://api.example.com/v1/quote",
        500,
        blood_l402.LightningNetwork.Mainnet,
    )?
    outcome.response.body
}
```

> Star `blood-l402` to keep fail-closed V2 macaroons, BOLT-11 payment-hash binding, and satoshi-capped L402 clients handy.

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

| Benchmark | Sampled Median (`-O3`) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_l402.bench_verify_l402_token` | **935.1 ns/iter** | 945.4 ns/iter | 1.8 MiB | Full `Authorization` parse + Base64 V2 macaroon decode + 4-caveat HMAC-SHA256 chain + `SHA-256(preimage)` check |
| `blood_l402.bench_parse_bolt11_and_headers` | **748.3 ns/iter** | 755.3 ns/iter | 1.8 MiB | 4 BOLT-11 invoices (`lnbc`/`lntb`/`lnbcrt`/`lntbs`) + `WWW-Authenticate` + `Authorization` parse |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
