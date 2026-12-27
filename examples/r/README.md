# Wickra Strategy-CI examples — R

`run.R` needs only base R and the `wickrastrategyci` package: it pastes the test
and twelve candles together as JSON strings. Take the package from r-universe, or
install the [binding](../../bindings/r) of this checkout:

```bash
cargo build -p wickra-strategy-ci-c --release
export WKSTRATEGYCI_INC="$PWD/bindings/c/include" WKSTRATEGYCI_LIB="$PWD/target/release"
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/run.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `run.R` | Pins the EMA cross and re-runs it. CI parses the file; the package's own tests cover the calls. |
