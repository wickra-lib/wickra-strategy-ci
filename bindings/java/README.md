<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Strategy-CI — golden-pin your strategy's backtest report, catch regressions in CI, and property-test against fuzzed data, in ten languages plus a reusable GitHub Action" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/ci.svg)](https://github.com/wickra-lib/wickra-strategy-ci/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-strategy-ci)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-strategy-ci)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-strategy-ci/license.svg)](https://github.com/wickra-lib/wickra-strategy-ci#license)

# Wickra Strategy-CI — Java

---

**Jest for trading strategies — for Java. `org.wickra:wickra-strategy-ci` — prebuilt native library inside the jar, no JNI, no system dependencies.**

JVM bindings for the Wickra Strategy-CI test runner over its C ABI hub, using the
Foreign Function & Memory API (FFM / Project Panama). A `Session` drives the
deterministic core over a JSON boundary, so the result is byte-identical to every
other Wickra Strategy-CI binding.

## Requirements

- JDK 22 or newer; in Surefire set `<argLine>--enable-native-access=ALL-UNNAMED</argLine>`.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-strategy-ci</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-strategy-ci:0.2.3")
```

### Building from this repository (contributors)

```bash
cargo build -p wickra-strategy-ci-c          # stages target/debug/<lib>
mvn -q test -Dnative.lib.dir=target/debug    # or the default from the pom
```

The native library location is read from the `native.lib.dir` system property;
the pom defaults it to the workspace `target/debug` directory.

## Quick start

```java
import org.wickra.strategyci.Session;

try (Session session = new Session()) {
    String response = session.command("""
        {"cmd":"run_test","test":{ },"data":{ }}
        """);
    System.out.println(response);
}
```

### Surface

`Session` is `AutoCloseable` and has one method that matters, `command(String)`.
What it does stands in the `cmd` field of the JSON:

| `cmd` | Answers |
|-------|---------|
| `run_test` | one test against one data map: `passed`, the diff, each property |
| `bless` | the same test with the current report as its `expected` |
| `run_suite` | many tests, summed up |
| `list`, `version` | the test ids; the crate version |

A failed test and a bad spec are both answers, the latter `{"ok": false, "error":
...}`; a JUnit assertion on the parsed JSON decides what fails your build.

### Determinism

JVM, vendor and platform have no part in the numbers: the backtest runs in the
native library, and `Session` hands its JSON through unread.

## Benchmark

Time grows with the bars, hardly with the number of tests: about 1.24 ms per test
over 2 000 bars in a suite of a thousand. A `fuzz` axis multiplies that by its
`runs`, so keep it at 8 to 16 in a build that gates pull requests
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://strategy-ci.wickra.org/api/java>
- **Example:** [`examples/java/Run.java`](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/examples/java/Run.java), a single file with its commands in the header
- **How a report is compared:** [TOLERANCES.md](https://github.com/wickra-lib/wickra-strategy-ci/blob/main/docs/TOLERANCES.md)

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
