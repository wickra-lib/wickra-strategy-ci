# Wickra Strategy-CI examples — Java

`Run.java` is one class without a build file. It needs the compiled
[Java binding](../../bindings/java) on the class path and the runner's library in
a directory you name:

```bash
cargo build -p wickra-strategy-ci-c
mvn -f bindings/java compile
```

## Run

```bash
javac -cp bindings/java/target/classes examples/java/Run.java -d examples/java/out
java --enable-native-access=ALL-UNNAMED \
     -Dnative.lib.dir=target/debug \
     -cp "bindings/java/target/classes:examples/java/out" Run     # ; instead of : on Windows
```

CI checks that the file compiles.

## The examples

| Example | What it does |
|---------|--------------|
| `Run.java` | `bless`, then `run_test` on the blessed test, both through `Session.command`. |
