<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Strategy-CI — golden-pin your strategy's backtest report, catch regressions in CI, and property-test against fuzzed data, in ten languages plus a reusable GitHub Action" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/ci.svg)](https://github.com/wickra-lib/wickra-strategy-ci/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-strategy-ci)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/npm.svg)](https://www.npmjs.com/package/wickra-strategy-ci-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/license.svg)](https://github.com/wickra-lib/wickra-strategy-ci#license)

# Wickra Strategy-CI — WASM

---

**Jest for trading strategies — for WASM. `npm install wickra-strategy-ci-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

WebAssembly bindings for the Wickra Strategy-CI test runner, compiled from Rust
with [wasm-bindgen](https://wasm-bindgen.github.io/wasm-bindgen/). A `Session` drives
the deterministic core over a JSON boundary, so a browser front-end runs against
the exact same core as every other Wickra Strategy-CI binding.

## Install

```bash
npm install wickra-strategy-ci-wasm   # wasm-pack's bundler build: import it through Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # without a bundler; the page awaits init() first
wasm-pack build --target nodejs   # for node:test / Node.js
```

The output lands in `pkg/`.

## Quick start

```js
import { Session } from "wickra-strategy-ci-wasm";

const session = new Session();
const response = session.command(JSON.stringify({
  cmd: "run_test",
  test: {
    id: "momentum",
    strategy: { /* an opaque wickra-backtest StrategySpec */ },
    dataset_ref: "sym-01",
    property_checks: [{ kind: "no_nan" }],
  },
  data: { "sym-01": [ /* candles */ ] },
}));
const result = JSON.parse(response);
console.assert(result.passed);
```

### Surface

The `Session` class is the Node addon's: `command(json)` with `run_test`, `bless`,
`run_suite`, `list` or `version`, plus a module-level `version()`. A page that
lets visitors edit a strategy can call `run_test` on every keystroke; a half-typed
spec gives `{"ok": false, "error": ...}` to show, not an exception to catch.

### Determinism

The backtest engine runs sequentially in the browser sandbox (no rayon thread
pool), which is byte-identical to the native run — the exact cross-language
golden invariant. The response bytes match every other binding.

## Benchmark

The published figures are native and parallel, about 206 µs per test in a suite of
ten over 200 bars. A browser runs the tests one after another, so do not expect
them there; no WebAssembly figure has been measured. Source of the native ones:
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/BENCHMARKS.md).

## Documentation

- **WebAssembly API page:** <https://strategy-ci.wickra.org/api/wasm>
- **Example:** [`examples/wasm/run.mjs`](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/examples/wasm/run.mjs), run under Node
- **Strategies to paste into a page:** [STRATEGY_SPEC.md](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/STRATEGY_SPEC.md) of the engine

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-strategy-ci/blob/main/SECURITY.md>.

## Disclaimer

`wickra-strategy-ci` is research and engineering tooling, not financial advice. A
passing test attests only that a strategy's backtest report matches its pinned
expectation under the given data — it makes no claim about the quality,
profitability or future performance of any strategy. Trading carries risk; you
are responsible for your own decisions.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/LICENSE-MIT) at your option.
