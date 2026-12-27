# Wickra Strategy-CI — C / C++ examples

The same golden test twice. `run.c` sizes the answer buffer with one call, fills it
with a second and frees it by hand; `run.cpp` leaves that to
[`wickra_strategy_ci.hpp`](../../bindings/c/include/wickra_strategy_ci.hpp), whose
`command` returns a `std::string`.

## Build the library

From the workspace root:

```sh
cargo build -p wickra-strategy-ci-c --release
```

`target/release/` is where the CMake project and the commands below look for it.

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/run.c -I bindings/c/include -L target/release -lwickra_strategy_ci -lm -o run
LD_LIBRARY_PATH=target/release ./run        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/run.c -I bindings/c/include target/release/wickra_strategy_ci.dll -lm -o run.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `run.c` | A runnable C example against the wickra-strategy-ci C ABI: run a golden test |
| `run.cpp` | A runnable C++ example against the wickra-strategy-ci C ABI: bless a test and confirm the golden is pinned. |

## Usage shape

One session, any number of commands: `bless` returns the test with its report
pinned, and that string goes back in as the `test` of `run_test`. `ctest` also
runs `golden_test.c`, which does it for the repository's own corpus. The return
codes are in [`bindings/c/README.md`](../../bindings/c/README.md).
