<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Strategy-CI — golden-pin your strategy's backtest report, catch regressions in CI, and property-test against fuzzed data, in ten languages plus a reusable GitHub Action" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/ci.svg)](https://github.com/wickra-lib/wickra-strategy-ci/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-strategy-ci)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/pypi.svg)](https://pypi.org/project/wickra-strategy-ci/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/license.svg)](https://github.com/wickra-lib/wickra-strategy-ci#license)

# Wickra Strategy-CI — Python

---

**Jest for trading strategies — for Python. `pip install wickra-strategy-ci` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

Call it from pytest: `Session` backtests a strategy over the candles of your
fixture, compares the report with the one pinned in the test file, and checks the
properties you ask for.

## Install

```bash
pip install wickra-strategy-ci     # CPython 3.9 or newer; no other package comes along
```

### Building from this repository (contributors)

```bash
maturin develop --release
pytest -q
```

## Quick start

```python
import json
from wickra_strategy_ci import Session

session = Session()
response = session.command(json.dumps({
    "cmd": "run_test",
    "test": {
        "id": "momentum",
        "strategy": { ... },        # an opaque wickra-backtest StrategySpec
        "dataset_ref": "sym-01",
        "property_checks": [{"kind": "no_nan"}],
    },
    "data": {"sym-01": [ ... ]},    # candles per symbol
}))
result = json.loads(response)
assert result["passed"]
```

### Surface

- **`Session().command(cmd_json)`** takes `json.dumps(...)` and returns a string for
  `json.loads`. `run_test` checks one test, `run_suite` a list of them, `bless`
  returns the test with its report pinned, `list` names the ids.
- **`__version__`**, `Session().version()` and the `version` command agree.

The `test`/`tests` carry an opaque `StrategySpec` sub-JSON forwarded verbatim to
the backtest engine; internal errors come back as an `{"ok": false, "error": ...}`
response, not as an exception.

### Determinism

Neither the Python version nor NumPy touches a number: the report is computed in
Rust. A golden blessed in a notebook therefore holds for the CLI in CI.

## Benchmark

A hundred tests over 200 bars run in 13.4 ms when they go in as one `run_suite`,
less than pytest needs to collect them. Per-test costs and the longer histories
are in [BENCHMARKS.md](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/BENCHMARKS.md).

## Documentation

- **Python API page:** <https://strategy-ci.wickra.org/api/python>
- **Example:** [`examples/python/run.py`](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/examples/python/run.py)
- **Writing the test dict:** [TESTS.md](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/docs/TESTS.md); its `strategy` key follows [wickra-backtest](https://github.com/wickra-lib/wickra-backtest/blob/main/docs/STRATEGY_SPEC.md)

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
