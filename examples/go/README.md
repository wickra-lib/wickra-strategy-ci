# Wickra Strategy-CI examples — Go

`run.go` builds a `StrategyTest` as a Go map, blesses it, and feeds the blessed
JSON back into `run_test`. It is a module of its own that uses
[`bindings/go`](../../bindings/go) from this checkout, whose `lib/` you fill first
(Linux x86-64 shown):

```bash
cargo build -p wickra-strategy-ci-c --release
mkdir -p bindings/go/lib/linux_amd64
cp target/release/libwickra_strategy_ci.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `run.go` | Panics unless the freshly blessed test passes; otherwise prints how many property checks ran. |
