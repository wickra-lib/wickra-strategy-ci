# Fuzzing Wickra Strategy-CI

A test runner reads files that strangers put into pull requests. These four
[cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) targets attack what
it reads: the test file, a report, two reports to compare, and a price history.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01   # as in ci.yml
```

## Targets

| Target | What it exercises |
| --- | --- |
| `test_parse` | The parsing surface: arbitrary bytes are parsed as a `StrategyTest` (JSON). |
| `property_eval` | The property/flatten surface: arbitrary bytes are parsed as a report JSON value, flattened, and checked against the full property set. |
| `diff_reports` | The golden-diff surface: two arbitrary report JSON values are diffed under a tolerance map derived from the input. |
| `run_test` | The end-to-end runner: a fixed, valid SMA-crossover strategy is run over a candle series synthesized from the fuzz input. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu test_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu property_eval
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu diff_reports
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu run_test
```

Stop them with Ctrl-C, or give a limit as the `fuzz-smoke` job does:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu test_parse -- -max_total_time=30
```

A finding is a panic. A malformed `StrategyTest` has to be an `Err`, a property on
a missing field a failed check, and a diff of two unrelated JSON values simply a
long diff.
