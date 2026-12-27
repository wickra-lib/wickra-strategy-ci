# Wickra Strategy-CI WASM examples

`run.mjs` blesses a strategy and tests it with the
[WebAssembly build](../../bindings/wasm), under Node. The report it pins is the one
the native examples pin, although the engine runs on a single thread here.

## Build

```bash
wasm-pack build bindings/wasm --target nodejs
```

## Run

```bash
node examples/wasm/run.mjs
```

For a page of your own build with `--target web` and await the module's default
export once before `new Session()`; the rest of the script stays.

## See also

- [`examples/node/run.js`](../node/run.js) — the same test through the native addon.
- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — the npm package and its class.
