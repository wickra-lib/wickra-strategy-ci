# Security Policy

`wickra-strategy-ci` is test tooling: it replays recorded market data through the
`wickra-backtest` engine and compares the resulting report to a pinned one. It
places no orders, holds no credentials, and opens no network connections. The
attack surface is therefore narrow — principally the parsing of untrusted test
JSON, `StrategySpec` sub-JSON and OHLCV data as it crosses the C ABI and WASM
boundary, and the fact that the tool is typically run inside CI on
attacker-influenced pull-request content. See
[THREAT_MODEL.md](THREAT_MODEL.md) for the asset inventory and trust
boundaries.

## Supported versions

Security fixes target the `main` branch and the most recent published version.

| Version | Supported |
|---------|-----------|
| `main` | ✅ |
| `0.2.4` | ✅ |

## Reporting a vulnerability

**Please do not open a public issue, pull request or discussion for security
problems.** Report privately through either channel:

- GitHub → the repository's **Security** tab → **Report a vulnerability**
  (private advisory), or
- email **support@wickra.org**.

Include a description, affected version/commit, reproduction steps and impact.

We acknowledge a report within 5 working days, agree a disclosure timeline, and credit
reporters who wish to be named once a fix ships.

## Scope

In scope: memory-safety or panic-across-FFI flaws in the C ABI hub and its
buffer protocol, denial-of-service through a hostile `StrategyTest`, dataset or
`StrategySpec` (for example unbounded allocation while parsing), and any input
that makes a binding return a corrupted or non-deterministic report. Out of
scope: incorrect backtest mathematics (a functional bug in the engine, not a
vulnerability here) and advisories in third-party crates that are already tracked
and triaged.

## Verifying what you install

The release workflow attests the crates, the wheels and sdist, the NuGet package, the
jar and the C ABI archives, though not the CLI archive the GitHub Action downloads:

```bash
gh attestation verify <file> --repo wickra-lib/wickra-strategy-ci
```

See [Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain)
for reading the answer, for the npm packages and the signed tag, and for how
dependencies are chosen and audited.

## Vulnerability disclosure (VEX)

This repository ships a machine-readable VEX record in
[`osv-scanner.toml`](osv-scanner.toml), kept in lock-step with the cargo-deny
advisory ignore list in [`deny.toml`](deny.toml). Any advisory assessed as not
affecting `wickra-strategy-ci` is documented there with a reason, so downstream
scanners see an explicit, auditable justification rather than an unexplained
suppression.
