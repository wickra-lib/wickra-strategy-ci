<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Strategy-CI — golden-pin your strategy's backtest report, catch regressions in CI, and property-test against fuzzed data, in ten languages plus a reusable GitHub Action" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/ci.svg)](https://github.com/wickra-lib/wickra-strategy-ci/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-strategy-ci)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-strategy-ci-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/license.svg)](https://github.com/wickra-lib/wickra-strategy-ci#license)

# Wickra Strategy-CI — Go

---

**Jest for trading strategies — for Go. `go get github.com/wickra-lib/wickra-strategy-ci-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

Use it where your trading code already has `go test`: a `Session` runs a strategy
over candles you pass in and says whether its report still equals the pinned one.

## Install

```bash
go get github.com/wickra-lib/wickra-strategy-ci-go
# cgo: a C compiler is needed, the test runner itself comes compiled with the module.
# Windows: wickra_strategy_ci.dll has to lie beside the program or on PATH.
```

### Building from this repository (contributors)

Here `lib/` is empty; the released module is this directory with `lib/` filled.
For a local build, fill it from your own checkout:

```bash
cargo build -p wickra-strategy-ci-c --release
mkdir -p bindings/go/lib/linux_amd64                 # match your GOOS_GOARCH
cp target/release/libwickra_strategy_ci.so bindings/go/lib/linux_amd64/
```

`go test ./...` in `bindings/go` then replays the golden suite.

## Quick start

```go
package main

import (
	"fmt"

	wickra "github.com/wickra-lib/wickra-strategy-ci/bindings/go"
)

func main() {
	s := wickra.New()
	defer s.Close()

	resp, err := s.Command(`{"cmd":"run_test","test":{ /* ... */ },"data":{ /* ... */ }}`)
	if err != nil {
		panic(err)
	}
	fmt.Println(resp)
}
```

### Surface

```go
func New() *Session                                       // keeps no state between commands
func (s *Session) Command(cmdJSON string) (string, error) // run_test, bless, run_suite, list, version
func (s *Session) Close()
func Version() string
```

A test that fails is no Go `error`: look at `passed` in the answer. Neither is a
spec the engine refuses, which answers `{"ok": false, "error": ...}`. `error` is
left for a call that never reached the runner.

### Determinism

A golden blessed on a developer's Windows machine passes on a Linux runner, and
one blessed from Go passes from the CLI: the report is computed in one place, the
Rust core, whether the suite ran in parallel or not.

## Benchmark

Send the suite as one `run_suite` rather than looping over `run_test` in Go: the
core spreads it over the cores of the machine, 100 tests of 2 000 bars in 156 ms
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://strategy-ci.wickra.org/api/go>
- **Example:** [`examples/go/run.go`](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/examples/go/run.go)
- **Invariants to assert:** [PROPERTIES.md](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/docs/PROPERTIES.md); perturbed data: [FUZZING.md](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/docs/FUZZING.md)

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
