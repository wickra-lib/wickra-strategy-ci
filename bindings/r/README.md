<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Strategy-CI — golden-pin your strategy's backtest report, catch regressions in CI, and property-test against fuzzed data, in ten languages plus a reusable GitHub Action" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/ci.svg)](https://github.com/wickra-lib/wickra-strategy-ci/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-strategy-ci)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/license.svg)](https://github.com/wickra-lib/wickra-strategy-ci#license)

# Wickra Strategy-CI — R

---

**Jest for trading strategies — for R. `install.packages("wickrastrategyci", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

Snapshot tests for trading strategies, next to your testthat files: hand over a
strategy and its candles as JSON and learn whether the backtest report moved.

## Install

```r
# R 4.1 or later with a C compiler (Rtools on Windows). configure fetches the
# compiled test runner from the matching wickra-strategy-ci release.
install.packages("wickrastrategyci", repos = "https://wickra-lib.r-universe.dev")
```

### Building from this repository (contributors)

```bash
# Use a runner you built instead of the released one:
cargo build -p wickra-strategy-ci-c --release
export WKSTRATEGYCI_INC="$PWD/bindings/c/include"
export WKSTRATEGYCI_LIB="$PWD/target/release"       # also on LD_LIBRARY_PATH, DYLD_LIBRARY_PATH or PATH
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R
```

## Quick start

```r
library(wickrastrategyci)

session <- wkstrategyci_new()
response <- wkstrategyci_command(session, '{"cmd":"run_test","test":{ },"data":{ }}')
cat(response)
```

### Surface

Three functions. `wkstrategyci_new()` gives a session that R frees by itself;
`wkstrategyci_command(session, cmd_json)` runs `run_test`, `run_suite`, `bless` or
`list` on it; `wkstrategyci_version()` names the release.

Under testthat, assert on the parsed answer, for instance
`expect_true(jsonlite::fromJSON(ans)$passed)`: a drifted report or an unusable
spec is an answer (`"ok": false` in the second case), never an R condition.

### Determinism

No R arithmetic is involved, so a golden made on Windows stands on Linux as well,
and the other languages accept it unchanged.

## Benchmark

One `.Call` carries the whole suite. In the core, ten tests over 2 000 bars take
21 ms and a hundred take 156 ms, because they run in parallel there
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://strategy-ci.wickra.org/api/r>
- **Example:** [`examples/r/run.R`](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/examples/r/run.R)
- **Test files and tolerances:** [TESTS.md](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/docs/TESTS.md), [TOLERANCES.md](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/docs/TOLERANCES.md)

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
