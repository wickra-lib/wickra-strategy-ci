# Wickra Strategy-CI examples — C#

`Run/Program.cs` pins the report of a small EMA cross with `bless` and tests the
strategy against it right away, using the [C# binding](../../bindings/csharp) of
this checkout:

```bash
cargo build -p wickra-strategy-ci-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Run
```

CI compiles this project; it does not run it.

## The examples

| Example | What it does |
|---------|--------------|
| `Run/Program.cs` | Prints the library version and `blessed test: PASS`, or throws. |
