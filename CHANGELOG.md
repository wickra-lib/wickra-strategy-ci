# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.4] - 2026-12-27

Corrected documentation and refreshed dependencies; the library code is unchanged.

### Changed

- **Built on wickra-core 2.2.2.** Fifteen bounded oscillators, among them
  `Stochastic`, `WilliamsR`, `Cmo` and `Tsi`, stay inside their documented range at
  saturation; other values of these indicators move by at most a few units in the last
  place.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.3
  -> =0.2.4 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **A release is not measured by Codecov.** A version bump changes generated
  version strings, which counted as untested lines; the tests run as before.
- **macOS is tested once, after the merge.** `ci.yml` runs a pull request on
  Linux and Windows; the push to `main` adds one macOS job that runs the same steps
  for every binding, and a release publishes only once that run is green.
- **A draft pull request cannot be merged by accident.** The ci-ok gate
  now runs on a draft and fails there; skipped, it counted as passed and let
  auto-merge merge a draft the moment it was marked ready, before its CI ran.
- **A release no longer asks Maven Central for its own version.** The check
  whether a version is already on Maven Central read it with `mvn help:evaluate`,
  which first downloads maven-help-plugin from Central; under Central's
  throttling (429) that download failed a release's Maven job. The version is
  now read from `bindings/java/pom.xml` directly.
- **The READMEs say what this repository has.** The example READMEs named
  commands that do not exist and said CI runs examples it only compiles or
  parses; the npm WebAssembly package is wasm-pack's bundler build without `init()`; the
  Go quick start imports the module `go get` installs, `wickra-strategy-ci-go`.
- **Dependency updates from Dependabot (#121-#123):** `@napi-rs/cli` 3.11.1 in the
  Node.js lock file, `Microsoft.NET.Test.Sdk` 18.12.0 and thirteen GitHub Actions.

### Security

- **`Cargo.lock` takes `serde_json` 1.0.157, `serde` 1.0.230 and
  `pin-project-lite` 0.2.19:** `cargo deny check` failed on the advisories of
  `serde_json` 1.0.154 (RUSTSEC-2026-0649, -0650, -0659) and on the yanked
  `serde` 1.0.229.

### Fixed

- **The `@v0` major tag follows every release again.** The release workflow
  moved it with the job's own `GITHUB_TOKEN`, which GitHub refuses for any ref
  update onto a commit that changed a workflow file; v0.2.3 changed eight, so
  `@v0` stayed on v0.2.2 with a 403. The move now uses a token of the
  wickra-lib-tagger app, installed on this repository alone and scoped to
  `contents` and `workflows` write. v0.2.3 changed only the pipeline, so `@v0`
  ran the same action code meanwhile.
- **Moving `@v0` no longer starts a release.** The release workflow ran on
  every `v*` tag, the major tag included; it now runs on a full `vX.Y.Z` tag
  only, and its ref check asks for the same.

## [0.2.3] - 2026-11-27

A release of the build and release pipeline; the library code is unchanged.

### Changed

- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.2
  -> =0.2.3 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **The Maven sources jar no longer carries the native libraries.** The release
  workflow stages every platform's library into the resources before the
  deploy, and the sources jar packed them a second time. A release's size on
  Maven Central roughly halves (measured on wickra-impact 0.2.2: the sources jar
  drops from 3.6 MB to 7 KB, the jar is unchanged).
- **The GitHub Release no longer waits on Maven Central.** Central can refuse a
  release over its monthly publishing limits after every other registry has
  published it, and the release page then never appeared. It now does, and the
  jar is attested in a job of its own once Central has taken it.
  The jar is no longer attached to the page as well; it lives on Maven
  Central with its signatures.
- **PyPI uploads go through PyPA's publishing action** instead of
  `maturin upload`, which maturin has deprecated. maturin still builds every
  wheel; token, files and the skip of versions already on PyPI are unchanged.
- **CI retries Maven Central's throttling** (429 and 5xx, eight times with a
  back-off of up to five minutes), and the link check skips r-universe's pages,
  which answer every non-browser client with a Cloudflare challenge.
- **Draft pull requests start no CI.** Every job of the workflows that run
  on pull requests skips a draft, and marking it ready for review starts
  the full run.
- **CI caches the Maven repository with restore-keys.** setup-java's own
  cache keyed on the pom alone, so every version bump started empty and
  fetched every plugin from Maven Central again; in a release train that ran
  into Central's 429 throttling. A changed pom now restores the previous
  cache and downloads only what is new.

## [0.2.2] - 2026-11-26

A maintenance release: it follows wickra-core 2.2.0, builds on Rust 1.100 and
Go 1.27, and ships the refreshed dependency tree.

### Changed

- **Built on wickra-core 2.2.0** (from 2.1.0). The lock takes the indicator
  core's release; the caret requirement already admitted it. Saturated `Rsi` and
  `StochRsi` values are now exactly 100 (and 0), and `TtmSqueeze` detrends its
  momentum per bar, as the reference does, with a warmup of `2 * period - 1`;
  anything here that runs those indicators can report different values with it.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.1
  -> =0.2.2 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 62 crates at their
  latest releases within the declared ranges. The npm and Python dev locks are
  re-resolved the same way. The refresh itself changes no manifest.
- **Dependabot's monthly updates** (GitHub Actions, Cargo, Maven, npm, NuGet): 7
  pull requests, each checked against the versions the rest of the family holds.
- **CI and release workflow:** point osv-scanner at the Python lockfiles it was
  silently skipping; install the Node binding with npm ci now that the lock
  names every platform package; use setup-java's *-env-var inputs.

### Fixed

- **Builds on Rust 1.100.** Its `clippy::used_underscore_items` fires on the
  code `#[pymodule]` generates for an underscore-named module function. The
  function has a plain name now and `#[pyo3(name = "_...")]` keeps the extension
  module's import name unchanged.
- **The Go binding links on Windows with Go 1.27,** which rejects
  `-l:<name>.dll` in `#cgo LDFLAGS` as an invalid flag. It is `-l<name>` now;
  the MinGW linker resolves that to the same DLL.

### Security

- **rustix 1.1.6** in the lockfile, for RUSTSEC-2026-0486: xattr functions
  marked unwritten bytes as initialised when given a zero-length buffer.

## [0.2.1] - 2026-10-28

A maintenance release: the strategy checks and their verdicts are unchanged.

### Changed

- **Built on wickra-core 2.1.0.** The lock takes the indicator core's minor
  release, reached through the family crates; the `2.0` requirement already
  admitted it. It adds `RunningDrawdown` and updates `MaxDrawdown` in amortised
  O(1) with the same values; nothing here computes differently.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.2.0
  -> =0.2.1 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **uv 0.13.5** for the lockfile bootstrap in `scripts/update-lockfiles.sh`.

### Fixed

- **`central-publishing-maven-plugin` 0.12.0** for the Java binding. Since
  early October the GitHub runners carry Maven 3.10.0, which writes
  `maven-metadata-local.xml` and `_remote.repositories` into the staging
  directory; 0.11.0 bundles them, and Central rejects the deployment with
  "Bundle has content that does NOT have a .pom file".

## [0.2.0] - 2026-10-06

A follow-up release on the wickra 2.0 family.

### Changed

- **Built on wickra 2.0 and wickra-backtest 0.2.0.** `wickra-core` 2.0, the
  formula-audit release of the indicator core, arrives through wickra-backtest;
  the exact pin on `wickra-backtest-core` moves from =0.1.9 to =0.2.0 (root and
  `fuzz/`); every tracked lockfile follows. Indicators the audit corrected
  return the values of their published definitions; wickra's changelog lists
  them, with the warmup changes and the new defaults.

## [0.1.6] - 2026-09-27

A follow-up release: the regression harness and its bindings are unchanged. It
pins wickra-backtest 0.1.9, whose strategy-spec schema is now generated by
schemars 1.x -- the same schema, still draft 07 -- so schemars 0.8 leaves this
repository's dependency tree.

### Changed

- **Built on wickra-backtest 0.1.9.** The exact pin on `wickra-backtest-core`
  moves from =0.1.8 to =0.1.9, and every tracked lockfile follows. Besides the
  family crates the locks move `ref-cast` 1.0.27 (new), `ref-cast-impl` 1.0.27
  (new), `schemars` 0.8.22 -> 1.2.2, `schemars_derive` 0.8.22 -> 1.2.2,
  `serde_derive_internals` 0.29.1 -> 0.30.0.
- **The Node binding's build-tool tree matches the family.** The packages
  `bindings/node/package-lock.json` holds only for `@napi-rs/cli` 3.10.4 are
  resolved again, so every repository in the family builds with one identical
  tree; the CLI itself, which generates the committed loader, stays.
- **The READMEs show the organization's banner as vectors,** so its text stays
  sharp at any width and zoom.

### Fixed

- **A release finished by a re-run keeps its sources and javadoc jars.** When
  Maven Central already has the version, the Java job skips the deploy and
  builds the jars for the release page itself. That build ran without the
  release profile, which is what attaches the sources and javadoc jars, so such
  a page would have lacked the two that a normal release carries. It now builds
  with the profile; signing and upload lie past the package phase and do not
  run.
- **A release can be finished by a re-run once Maven Central has the bundle.**
  The Java job looks the version up on repo1.maven.org before deploying and
  skips the deploy when it is there, building the jar instead. Central can take
  longer to publish than the plugin polls for; the deploy then fails after the
  bundle was accepted, the jobs behind it -- build provenance and the GitHub
  Release -- are skipped, and a re-run used to fail on the duplicate.

## [0.1.5] - 2026-09-23

A maintenance release: the regression harness and its bindings are unchanged. It
publishes the refreshed dependency tree and toolchain pins.

### Changed

- **Built on wickra-core 1.0.6.** The lock takes the indicator core's latest
  release, reached through `wickra-backtest`; nothing here names it.
- **The family pins follow the owners' releases.** `wickra-backtest-core` =0.1.7
  -> =0.1.8 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 65 crates to their
  newest versions compatible with the Rust floor (the lock now resolves
  MSRV-aware, see below), run across the family in one pass so every repository
  resolves the same day's versions. The refresh itself changes no manifest.
- **The lockfile resolves for the Rust floor.** `.cargo/config.toml` sets
  `incompatible-rust-versions = "fallback"`, so `cargo update` takes the newest
  version the workspace's `rust-version` can build rather than the newest
  release -- the setting compile, copilot and shazam already carried, now
  family-wide. Without it, a routine refresh elsewhere in the family raised the
  icu crates to 2.3.0, which declares Rust 1.88, above a 1.86 floor. Re-resolved
  under it, the lock steps back to the newest versions the floor can build for
  `wasip2`, `wit-bindgen`.
- **`@napi-rs/cli` 3.10.4** for the Node binding, the family's line.
- **uv 0.12.18** for the lockfile bootstrap in `scripts/update-lockfiles.sh`,
  with all four platform checksums moved together.
- **The README's static badges are served by the organization** rather than
  hot-linked from shields.io, so they no longer break when shields is down.

### Fixed

- **The Go install line names the published module.** The badge and `go get`
  in `README.md` and `bindings/go/README.md` pointed at the in-repo path
  `github.com/wickra-lib/wickra-strategy-ci/bindings/go`, which the Go proxy never
  serves; they now name the mirror `github.com/wickra-lib/wickra-strategy-ci-go`, as the
  other bindings' READMEs do.

## [0.1.4] - 2026-09-18

### Changed

- **Family pins follow the owners' releases:** wickra-backtest-core =0.1.6 -> =0.1.7. No code of this repository changes; the engine it links is the one those releases ship.
- **wickra-backtest-core 0.1.6, pinned exactly, from crates.io everywhere.** The
  workspace's caret `0.1.4` that `cargo update` could have moved and nobody did
  now names the release the family is on with the `=` every sibling uses, and
  `fuzz/Cargo.toml` -- which took the same crate from the backtest repository's
  git HEAD, so the fuzz targets exercised an unreleased engine rather than the
  one the workspace pins -- names that release too. The lock follows.
- **The Python 3.9 CI row installs no pytest.** One `ci-dev.txt` compiled for
  3.9 served every matrix row, which held pytest at 8.4.2 (below the fix for
  GHSA-6w46-j5rx-g56g) for 3.13 as well and needed an OSV suppression to say
  so. The lock is split the way the family's is -- `ci-dev-py3.txt` with
  pytest 9.1.1 for 3.10 and up, `ci-dev-py39.txt` with maturin alone -- and the
  3.9 row runs the same four modules through
  `bindings/python/tests/run_without_pytest.py`: plain functions, plain asserts.
  The suppression is gone with the exposure.
- **The repository spells shared things the way the family does.** A cross-repo
  scan lined the 24 wickra-lib repositories up and this one also differed in:
  `Microsoft.NET.Test.Sdk` 18.7.0 and `xunit.runner.visualstudio` 3.1.5 where
  the family tests with 18.9.0 / 4.0.0, the Maven compiler and surefire plugins
  one line behind (3.16.0 / 3.6.0), `@napi-rs/cli` ^3.8.6 against ^3.9.0, the
  C example's `CMAKE_CXX_STANDARD` 14 where the family builds with 17, the
  example job running the newest Go and Java rather than the floors (`go 1.23`,
  `release 22`, `dotnet 8.0.x` now), the fuzz job on a rolling nightly rather
  than the family's pinned `nightly-2026-07-01`, and `examples/node` absent from
  Dependabot.

### Fixed

- **Dependabot never updated the C# test project.** `dependabot.yml` named
  `/bindings/csharp/Wickra.StrategyCi.Tests`; the directory is
  `WickraStrategyCi.Tests`, so the nuget entry matched nothing and was skipped
  without a word. It names the real path now.

### Fixed

- **The Java binding loads the library it ships.** The jar carries the native
  library under `native/<os>-<arch>/` -- the release pipeline stages every
  platform there -- but the loader only ever looked at `-Dnative.lib.dir` and
  the working directory, so a Maven Central consumer got a jar it could not
  load without pointing the JVM at a library it had to build itself. The loader
  now resolves in wickra's order: `-Dnative.lib.dir` when set, the bundled copy
  extracted to a temporary file, every `target/release` or `target/debug` up
  the tree from the working directory and the class's own location, then the
  bare name.

### Changed

- **Every README follows wickra's shape.** A cross-repo scan compared the
  heading skeleton of each README against wickra's and this repository's
  differed throughout. The root README opens as wickra's does (banner, badges,
  the one-liner, the live-demo and ecosystem lines, no separate H1), the
  License section carries wickra's wording and its `### Contribution` clause,
  and the shared sections run in wickra's order. Each binding README is
  `Install`, `Quick start`, `Benchmark`, `Documentation`, `Security`,
  `Disclaimer`, `License` with the product's own surface and protocol notes
  as subsections; the registry pages that render them now say how to report a
  vulnerability and under which licence the package ships.
  `examples/README.md` lists every language the way wickra's does, with the
  commands the CI examples job runs; the per-language example READMEs,
  `fuzz/README.md` and the `## Editing the docs` section of
  `docs/README.md` exist as they do in wickra.

### Changed

- **wickra-backtest-core 0.1.6, pinned exactly, from crates.io everywhere.** The
  workspace's caret `0.1.4` that `cargo update` could have moved and nobody did
  now names the release the family is on with the `=` every sibling uses, and
  `fuzz/Cargo.toml` -- which took the same crate from the backtest repository's
  git HEAD, so the fuzz targets exercised an unreleased engine rather than the
  one the workspace pins -- names that release too. The lock follows.
- **The Python 3.9 CI row installs no pytest.** One `ci-dev.txt` compiled for
  3.9 served every matrix row, which held pytest at 8.4.2 (below the fix for
  GHSA-6w46-j5rx-g56g) for 3.13 as well and needed an OSV suppression to say
  so. The lock is split the way the family's is -- `ci-dev-py3.txt` with
  pytest 9.1.1 for 3.10 and up, `ci-dev-py39.txt` with maturin alone -- and the
  3.9 row runs the same four modules through
  `bindings/python/tests/run_without_pytest.py`: plain functions, plain asserts.
  The suppression is gone with the exposure.
- **The repository spells shared things the way the family does.** A cross-repo
  scan lined the 24 wickra-lib repositories up and this one also differed in:
  `Microsoft.NET.Test.Sdk` 18.7.0 and `xunit.runner.visualstudio` 3.1.5 where
  the family tests with 18.9.0 / 4.0.0, the Maven compiler and surefire plugins
  one line behind (3.16.0 / 3.6.0), `@napi-rs/cli` ^3.8.6 against ^3.9.0, the
  C example's `CMAKE_CXX_STANDARD` 14 where the family builds with 17, the
  example job running the newest Go and Java rather than the floors (`go 1.23`,
  `release 22`, `dotnet 8.0.x` now), the fuzz job on a rolling nightly rather
  than the family's pinned `nightly-2026-07-01`, and `examples/node` absent from
  Dependabot.

### Fixed

- **Dependabot never updated the C# test project.** `dependabot.yml` named
  `/bindings/csharp/Wickra.StrategyCi.Tests`; the directory is
  `WickraStrategyCi.Tests`, so the nuget entry matched nothing and was skipped
  without a word. It names the real path now.

### Fixed

- **The pinned `uv` bootstrap could not verify its download.**
  `scripts/update-lockfiles.sh` named uv 0.12.13 but kept the release
  checksums of 0.12.10, so `WICKRA_BOOTSTRAP_UV=1` fetched the
  archive and then refused it. The pin and all four checksums now name
  0.12.15, taken from the release's `.sha256` files.

## [0.1.3] - 2026-09-13

### Fixed

- **The R package builds for WebAssembly on r-universe.** `configure`
  refused the wasm target outright, so the `wasm-release` job was red on every
  build. The r-universe wasm image ships cargo and emscripten, so `configure`
  now builds the C ABI staticlib from the release tag's source for
  `wasm32-unknown-emscripten` right there and links it into the package
  object, the way wickra and wickra-verify already did.
- **The exported R functions are documented.** `wkstrategyci_new`, `wkstrategyci_command`
  and `wkstrategyci_version` carried roxygen comments but no generated `man/` pages,
  which `R CMD check` reported as a WARNING on every platform.

## [0.1.2] - 2026-09-09

### Fixed

- **The `v0.1.1` release never published its moving major tag.** The
  `major-tag` job asked whether `refs/tags/v0` existed with
  `GET /git/refs/tags/v0` -- the plural endpoint, which is a prefix search.
  With `v0.1.0` and `v0.1.1` published it answers `200` and a two-element
  list, so the job read that as "the tag is there", took the move branch, and
  `PATCH`ed a ref that had never been created: `422 Reference does not
  exist`. Every other job in that run succeeded, so the release published in
  full and only the tag was missing. The probe is now the singular
  `GET /git/ref/tags/v0`, which matches exactly and answers `404` when the tag
  is absent, so the first release of a major line creates the tag instead of
  failing on it.

- **The release notes advertised a tag that cannot exist.** The published
  `v0.1.1` notes told readers to use `wickra-lib/wickra-strategy-ci@v1`. No
  `v1` exists before 1.0, and the moving major tag for a `0.x` release is
  `v0`, which `README.md`, `docs/GITHUB_ACTION.md` and `docs/Cookbook.md` all
  tell readers not to use until 1.0 has shipped. The template now renders
  `@${TAG}`, the exact release being published -- the pin the documentation
  recommends, and one that stays correct after 1.0.

- **The two R jobs on Linux could be taken down by a CDN they never used.**
  `r-lib/actions/setup-r` runs `apt-get update` before installing R, and apt
  exits non-zero when *any* configured source fails -- not only the ones being
  read. The runner image carries a source for Google's Chrome CDN; when its
  index went stale there, apt reported `Hash Sum mismatch` and the R install
  died with `sudo` exit code 100, failing both `Examples build` and `R on
  ubuntu-latest` while the other 63 checks passed. Both jobs now drop that
  source before calling `setup-r`. It is matched by content rather than by
  filename, so it is found whether the image writes `google-chrome.list` or a
  deb822 `google-chrome.sources`, and the step is a no-op on an image that
  carries neither. Guarded on Linux: the macOS and Windows legs of the R
  matrix never invoke apt.

- **A commit that ran CI twice could never be released.** The publish gate
  reads the check runs on the tagged commit and refuses to publish if any
  reports `failure`, `timed_out` or `cancelled`. But `ci.yml` carries
  `concurrency: cancel-in-progress`, so a commit that receives two push
  events -- a re-push, a duplicate delivery, a manual re-run -- has its first
  run cancelled by its second, and those cancelled check runs stay attached to
  the commit permanently. The gate could not tell "superseded by a newer run
  of the same workflow" from "genuinely failed", so the commit was blocked for
  good however green the surviving run was. This release hit it: 51 superseded
  check runs against a CI run whose 52 jobs all passed. The gate now resolves
  each check name to its newest run before judging it. Nothing is hidden -- a
  check whose only run was cancelled still reports cancelled.

## [0.1.1] - 2026-09-07

### Changed

- **The two published crates are renamed to the names the rest of the org
  uses.** `strategy-ci-core` becomes `wickra-strategy-ci-core`, and the CLI
  package `wickra-strategy-ci` becomes `wickra-strategy-ci-cli`.

  Every other product repository publishes `wickra-<product>-core` and
  `wickra-<product>-cli` -- wickra-benchmark ships exactly those two and no bare
  `wickra-benchmark` at all -- and `.github`'s `repos.mjs` already pointed this
  repository's crates.io badge at `wickra-strategy-ci-cli`, a crate that did not
  exist. `strategy-ci-core` was the only core crate in the organisation without
  the `wickra-` prefix.

  **Nothing a user types changes.** The binary keeps the bare name
  `wickra-strategy-ci`, the same way `wickra-benchmark-cli` ships a binary
  called `wickra-benchmark`, so the CLI, the GitHub Action and every documented
  command are untouched. The Rust library is now `cargo add
  wickra-strategy-ci-core`. The PyPI, npm, NuGet, Maven and R package names are
  unaffected -- they never carried the crate name.

  The crate directories move with the packages, so `crates/` and the manifests
  agree again.

### Fixed

- **Documented action pins now move with the release.** `docs/GITHUB_ACTION.md`
  told readers to pin `@v0.1.0` in two snippets while README had moved on,
  because the version tooling treated `README.md` as a place a version lives and
  `docs/` as not one. A stale pin in the documentation is worse than a stale one
  in a manifest: a reader copies it.

## [0.1.0] - 2026-09-07

### Fixed

- **The crate could not be published at all.** `strategy-ci-core` declared
  `proof-core` as an optional dependency taken from git. `cargo publish`
  resolves *every* dependency against the registry, optional ones included, so
  the very first step of the release — `cargo publish -p strategy-ci-core` —
  failed with `no matching package named proof-core found`, and with it every
  job gated behind it, up to and including the GitHub release. Nothing in CI
  could see this: CI builds from git, and the publish path only ever runs on a
  tag.

- **The engine under test was 130 commits stale.** `wickra-backtest-core` was
  consumed as a git dependency, whose lockfile rev sat at 26 July — five
  releases (0.1.0 → 0.1.4) behind the engine a user of this crate resolves,
  because the manifest declared `version = "0.1"` alongside the git source. So
  the goldens were blessed against one engine and shipped against another. A git
  rev never goes red; it only gets older. Every Wickra dependency now comes from
  crates.io at an exact patch (`0.1.4`), and the goldens are re-verified against
  it byte-for-byte. `deny.toml` no longer exempts the org from
  `unknown-git = "deny"`, so a git source coming back fails the build instead of
  ageing quietly.

### Removed

- **The optional `proof` feature**, and with it the `report_hash` field and its
  per-request flag. It hashed a report through `wickra-proof`'s `proof-core`,
  which has no crates.io release — that is what made this crate unpublishable.
  The feature was always a ROADMAP *Next* item rather than a 0.1 promise, and it
  is restored the moment wickra-proof ships. Removing it changes no bytes on the
  wire: the field was `skip_serializing_if = "Option::is_none"` and the default
  build never populated it, so every golden is unchanged. The guard test that
  the JSON boundary carries no build-dependent field stays, because the rule it
  protects outlives the field that broke it.

- **A build flag changed the wire format.** With the `proof` feature compiled in,
  every response carried a `report_hash`, so a library built with
  `--all-features` failed every binding's golden comparison against a corpus
  pinned without it. The C# and Java suites hit exactly that, twice, and the Rust
  golden test had been quietly stripping the field for the same reason.
  That contradicts the claim this boundary exists to make: the same command
  produces the same bytes in ten languages. The hash is now opt-in **per request**
  (`"report_hash": true`) rather than per build, so the default response is
  identical whatever the library was compiled with. Two tests pin it, and both
  pass with the feature on and off.

- **One broken test took the whole suite down.** `run_suite` collected its
  results with `?`, so a single test whose `dataset_ref` did not resolve — or
  whose spec the engine rejected — made the call return `Err`. The CLI printed
  one error line and exited, and you learned nothing about the other tests in the
  run. For a test runner that is the wrong shape of failure: a typo in one file
  hid the verdict on every other file. A test that cannot be run is now a
  **failing test** that carries the reason, and the suite still reports on
  everything else.
  `TestResult` gains an `error` field, skipped when absent, so a result for a
  test that ran serialises exactly as before and every committed golden is
  unchanged.
- **The release workflow kept its token in the runner's git config.** The
  `major-tag` job was the one checkout in the repository with
  `persist-credentials: true`, and it kept them for the whole job to run a single
  `git push`. Moving a ref needs no working tree and no git credentials — the
  API does it directly — so the checkout is gone with them. The API call also
  handles the first release of a major version, where there is no tag to move
  yet.

### Added

- **Every binding now checks that the batch path equals the per-test path.**
  `run_suite` fans the corpus out across rayon and sorts the results by id;
  `run_test` walks one test at a time. Those are two different engines reached
  through the same boundary, and only the Rust core
  (`tests/suite_eq_seq.rs`) ever tested that they agree — through eight
  different FFI surfaces, the parallel path is a separate claim each time. A
  regression would have shown up as a suite that passes while an individual run
  of the same test does not.
  The WASM case covers the other half: that build is compiled with
  `--no-default-features`, so its `run_suite` walks the tests sequentially where
  every native binding parallelises them. Its test also submits the tests out of
  order, since a suite that returned them in submission order would pass a
  same-order comparison.

### Fixed

- **The WASM npm package would have published without its licence texts.**
  `wickra-strategy-ci-wasm` declares `MIT OR Apache-2.0` and its generated
  manifest listed only the three build outputs; the release staged no copies for
  it. The other seven npm packages were fixed by naming the texts in a manifest
  under review, which is not possible here because wasm-pack generates this one —
  so the release now stages the copies, adds them to the generated `files`, and
  proves with `npm pack --dry-run` that they are in the tarball before
  publishing. wasm-pack had been saying so on every build: "License key is set in
  Cargo.toml but no LICENSE file(s) were found".
- **`.gitignore` and `.Rbuildignore` disagreed about the R build artefacts.**
  `configure`/`configure.win` stage a downloaded header and generate an import
  library, a `.def` and `Makevars`; `.Rbuildignore` lists them all so they stay
  out of the package tarball, but `.gitignore` covered only `*.o`, `*.so` and
  `*.dll` — and `*.dll` does not match `*.dll.a`. A `git add -A` after an R build
  would have committed a downloaded header and a generated import library.

- **`Cargo.lock` did not match the manifests, so `cargo build --locked` failed.**
  When the benchmark crate moved to `codspeed-criterion-compat`, the lockfile was
  not regenerated with it: `codspeed`, `codspeed-criterion-compat` and their
  transitive dependencies were absent entirely. Every `--locked` build would have
  refused to start, and the CodSpeed job could not have built its benchmarks. The
  lockfile is regenerated and `cargo build --locked --workspace --all-features`
  now succeeds.

- The `semver` and `examples-smoke` jobs pinned `Swatinem/rust-cache` with a bare
  `# v2` comment, too coarse for Dependabot to act on; both now name v2.9.2, the
  version the rest of the organisation pins.
- `scripts/update-lockfiles.sh` pinned uv 0.12.7; it now pins 0.12.10, with the
  checksums taken from the release's own `.sha256` files and confirmed by
  downloading and hashing the archive rather than copied on trust.
- The one checkout that keeps its credentials -- `major-tag`, which pushes a tag
  and cannot work without them -- now says so where a reader meets it.
- The README's Requirements table gained R's lower bound, which `DESCRIPTION`
  declares but the table did not repeat.

<<<<<<< HEAD
<<<<<<< HEAD
- **JSON float parsing was not bit-exact, in a project whose claim is
  byte-identical results.** `serde_json`'s default float parser is fast but can
  land one ULP from the value the text names, so `parse(serialize(x)) != x` for
  some inputs. The `test_parse` fuzz target found it on its first run after the
  new workflows landed: `1888888888888288888888855` parsed to
  `1.8888888888882886e24`, serialized, and came back as `1.888888888888289e24`.
  A golden is text that is re-parsed on every run, so an inexact parser
  undermines both reproducibility between runs and identity across the ten
  bindings. The workspace and the fuzz crate now enable `serde_json`'s
  `float_roundtrip` feature, with a unit test pinning the property, since nothing
  else in the build would notice the feature being dropped.
- **`js-yaml` 4.3.0 carried a high-severity advisory** (GHSA-5p4m-2wfm-xmqj,
  CVSS 7.5), reachable as a transitive development dependency of
  `@napi-rs/cli`. Found by the osv-scanner job the moment it was wired up;
  `bindings/node/package-lock.json` now resolves 4.3.2.
=======
>>>>>>> 1113e5e (fix: complete the binding inventory and stop the R test reaching outside its package)
=======
- **Every packaged binding README linked its licence relatively.** `../../LICENSE-MIT`
  resolves on GitHub and nowhere else: on PyPI, npm and pkg.go.dev the link is
  simply dead, and nothing said so because the file it points at does exist in
  the repository. Found by the new `check_readme_links.py`, which now guards it.

### Added

- **Five verification scripts, and the CI job that runs them.** Each covers a
  failure that is invisible from a build:
  - `check_binding_surface.py` — reads the C ABI header as the source of truth
    and holds all eight bindings to it. Nothing compared the bindings *to each
    other*, so a method going missing in one of them failed nowhere: its own
    tests simply stopped exercising it.
  - `check_version_sync.py` — the version lives in twelve declarations across
    six package managers; a bump that misses one ships a package pinning a
    native binary that was never published, which surfaces on a user's machine
    after the tag.
  - `check_license_copies.py` — cargo packages from git, so a licence copy that
    is untracked is missing from the `.crate` without a word.
  - `check_readme_links.py` — see above.
  - `check_r_abi_skew.py` — R is the one binding whose native half comes from a
    published release rather than this tree, so the pairing r-universe compiles
    is one our own R job never sees.
- **`examples-smoke`** — `examples/` carried nine runnable programs and CI ran
  none of them. An example that stopped compiling would have been found by a
  reader, which is the worst place to find out.
- **`semver`** — nothing checked that a patch release keeps the public API,
  across a surface ten bindings sit on top of.
- **`python-wheel-container-smoke`** — the Linux wheels are built inside
  manylinux and musllinux containers while the ordinary job builds on the
  runner, so a dependency needing a system library the container lacks would
  have failed during the release, after the tag.
- **`links`** in CI, non-blocking, alongside the authoritative weekly run: it
  catches a link the pull request itself broke, while that is still cheap.
- **A golden test for the C binding** (`examples/c/golden_test.c`). Every other
  binding ran the golden corpus through its own client; C did not, leaving the
  hub that the C++, C#, Go, Java and R bindings all call through exercised only
  from Rust. It compiles against the shipped header with a real C compiler and
  asserts the suite byte for byte.
- `scripts/update-lockfiles.sh` — the lockfiles had no regeneration script. uv is
  fetched only on request (`WKSTRATEGYCI_BOOTSTRAP_UV=1`) and its release is
  checksum-verified, rather than piping an installer into a shell.

>>>>>>> 1570892 (ci: add the five verification scripts and the jobs that run them)
- **The shipped R test reached outside the package.** `tests/run_tests.R` walked
  up to ten directories looking for `golden/`. `R CMD check` runs the shipped
  tests inside an unpacked tarball, where no repository lies above the package,
  so the cross-language comparison either skipped silently on every real check
  run or bound to an unrelated directory that happened to carry that name. It is
  now split: `run_tests.R` is self-contained, and the golden comparison lives in
  `tests/golden_cross_language.R`, which is `.Rbuildignore`d and run from CI
  against the checkout.
- **The npm platform packages would have published without their licence
  texts.** All seven manifests name `MIT OR Apache-2.0`, but an SPDX expression
  is a reference to two documents, not the documents. The `files` field now lists
  them, and a release step stages the copies and proves with `npm pack
  --dry-run` that they are in each tarball before anything is published.
- **The main npm package shipped the platform stubs inside itself.** Its `files`
  listed `npm` and `*.node`; the native binaries reach a consumer through the
  per-platform packages in `optionalDependencies`, so the tarball is now the JS
  loader, the types and the licences.
- **The Linux npm stubs did not declare `libc`.** Without it npm installs the
  gnu package on a musl system, where the binary cannot load. Both gnu stubs now
  declare `glibc`.
- `bindings/r/DESCRIPTION` declared no lower bound on R.

<<<<<<< HEAD
- **`wickra-data` was declared and used by nothing.** It sat in
  `[workspace.dependencies]` pinned at `0.9` while the published crate is at
  `1.0.4`, so it was simultaneously dead weight and stale. No crate imported it:
  the CLI reads its own CSV and `Candle` is re-exported from the engine. Adding
  it back would mean two crates defining the same row, so it is removed rather
  than bumped.
- Neither published crate declared `[package.metadata.docs.rs] all-features`, so
  docs.rs would have rendered the default feature set only, leaving the optional
  `proof` API and the rayon-backed `parallel` path invisible to a reader.
- Neither published crate carried the licence texts it names. `cargo` decides
  what to package from git, so an untracked copy makes `cargo publish` refuse the
  tree and a gitignored one is dropped from the tarball; the copies are committed
  beside each manifest.

- **The fuzz axis fed the engine candles no market could print.** `jitter`
  scaled `open`, `high`, `low` and `close` by four independent draws, so
  whenever the jitter exceeded a bar's own range the high landed below the low;
  on a bar with a 0.1% range and a 5% jitter that happened in 84 of 200 runs.
  `gap_shock` moved `close` without regard to the range it had to sit inside,
  putting it outside `[low, high]`. `wickra-backtest` does not validate its
  input, so those bars were accepted silently and any property that failed on
  them said nothing about the strategy — the axis was reporting artefacts of its
  own generator. Perturbed candles are now repaired to satisfy the OHLC ordering
  (and non-negative volume) before they reach the engine. The repair keeps every
  price the PRNG drew and only re-assigns which is the high and which the low,
  so determinism is unchanged and it is a no-op on a bar that was already valid;
  the committed goldens are unaffected. `docs/FUZZING.md` had already promised
  "perturbed but well-formed data".

- **The release pipeline could not have published the CLI.** Five steps referred
  to a crate `wickra-strategy-ci-cli`; the package is named `wickra-strategy-ci`
  (only its directory is `crates/strategy-ci-cli`). `cargo publish -p
  wickra-strategy-ci-cli` answers "package ID specification did not match any
  packages", so both the `cli-binaries` build and the crates.io publish would
  have failed on the first tag. The SBOM step also copied from a directory that
  does not exist, and the README's crates.io badge pointed at a crate that will
  never exist.
- **A `workflow_dispatch` from any branch would have published.** `release.yml`
  accepts a manual start so a failed publish can be retried without moving the
  tag, and the `release` environment carries no branch policy, so nothing stopped
  a dispatch from `main` publishing whatever main contained — and tagging the Go
  mirror `vmain`. The gate now requires `refs/tags/v*`, testing the ref rather
  than the ref name, since a branch called `v1` would pass a name check.
- **A failed build stopped one registry, not the release.** Each publish job
  depended only on the artefacts it consumed, so a broken wheel build stopped
  PyPI while crates.io, npm and NuGet published anyway — and a version burned on
  four registries out of seven cannot be rolled back. Every publish now sits
  behind a gate that opens only once all builds succeed.
- **The gate reads a still-running CI as an undecided one, not a failed one.**
  `ci.yml` does not fire on a tag push, so the run that matters is the one from
  when the commit was on `main`; waiting for a decision keeps a correct tag from
  being refused for a run that had simply not finished.
- **`github-release` did not wait for three of its producers.** `csharp-publish`,
  `java-publish` and `go-mirror` could fail while the release went out reporting
  success.
- **The Go mirror was pushed and tagged without ever being built.** A Go tag is
  immutable on the module proxy, so a mirror that does not compile is permanent.
  It is now built and vetted exactly as a consumer would, from the module
  directory with no repository above it. Its `*_test.go` files are also no longer
  shipped: they read the `golden/` corpus from above the module, so `go test
  ./...` failed for anyone depending on the mirror.
- **Maven Central would have rejected the deployment.** The POM declared no
  `<scm>` ("SCM URL is not defined") and no `<developers>` ("Developers
  information is missing"), and named a single licence `MIT OR Apache-2.0` with
  no URL. `mvn -Prelease` matched no profile at all, so Maven only warned and
  deployed bare: no sources JAR, no javadoc JAR, no signatures, and no publishing
  plugin to send them with. The profile now exists, with
  `waitUntil=published` so a green job means published rather than accepted.
- **Provenance covered the crates and wheels only** — not the NuGet package, the
  Maven JAR or the six C ABI libraries, which are precisely the artefacts that
  are native binaries rather than source. The Maven JAR also never reached the
  GitHub Release at all.

=======
>>>>>>> 1113e5e (fix: complete the binding inventory and stop the R test reaching outside its package)
### Added

- **`bindings/r/configure` and `configure.win`.** The R binding had neither, so
  it could only ever build against a C ABI already present in the environment —
  which is what CI provides and what a user installing from r-universe does not
  have. Both now download the `wickra-strategy-ci-c-<triple>.tar.gz` asset
  matching `DESCRIPTION: Version`, stage it into `src/`, and bake an rpath
  ($ORIGIN / @loader_path) so the bundled library is found after install.
  `src/Makevars.in` and `src/install.libs.R` come with them; `src/Makevars` is
  now generated rather than committed.
- **`bindings/c/include/wickra_strategy_ci.hpp`** — the C++ hull. The C ABI hands
  out a handle that must be freed exactly once and a two-call buffer protocol for
  `command`, and every C++ caller re-implemented both by hand. `Session` is a
  move-only RAII owner and `command` returns a `std::string`. `examples/c/run.cpp`
  now uses it, which is what keeps it compiling.
- `bindings/csharp/README.md` — the binding-level landing page. The one beside
  the `.csproj` is packaged into the `.nupkg` and is a different document.
- `examples/wasm/run.mjs` — WASM was the only binding without a runnable example.

<<<<<<< HEAD
### Changed

- The release notes move to `.github/release-notes.md`, rendered with `envsubst`
  and passed as `body_path`. Inlined in the workflow, their `uses:` usage example
  was indistinguishable from a real unpinned step to anything auditing for them.

=======
>>>>>>> 1113e5e (fix: complete the binding inventory and stop the R test reaching outside its package)

- **Governance and community docs described a different product.** `SECURITY.md`,
  `SUPPORT.md`, `GOVERNANCE.md`, `CONTRIBUTING.md`, the bug-report issue template
  and the pull-request template referred to a `ScanSpec`, a sample "universe" and
  an optional `live` feature — none of which exist in this repository. They now
  describe the `StrategyTest` model, recorded datasets, and the actual `parallel`
  and `proof` features.
- **`deny.toml` carried a dead licence exception.** The `CDLA-Permissive-2.0`
  allowance for `webpki-roots` was justified by a TLS stack that this crate never
  pulls in; `webpki-roots` is not in `Cargo.lock`. The exception list is now
  empty.
- `README.md` and `ARCHITECTURE.md` advertised four tolerance kinds ("exact,
  absolute, relative, or ULP"). The runner implements `abs` and `rel`, falling
  back to exact equality when a field names no tolerance; there is no ULP mode.
- `README.md` listed invariant properties that do not exist (`equity never
  negative`); it now names the seven that do.
- `CHANGELOG.md` credited the composite action with a `@v1` moving major tag; no
  tag has been published yet.
- `SECURITY.md` stated that security fixes target "the most recent published
  version" as though one existed.
- The feature-request issue template asked for "a new comparator, a cross-section
  or breadth metric" and described "the screen you can't express today" — text
  carried over from `wickra-screener`. It now asks about tolerances, properties
  and perturbations.

- `LICENSES/MIT.txt` and `LICENSES/Apache-2.0.txt` — the SPDX licence texts at
  their conventional paths, alongside the existing `LICENSE-MIT` /
  `LICENSE-APACHE`.
- `docs/README.md` — an index of the documentation kept beside the code, and a
  signpost to what deliberately lives elsewhere (`docs.wickra.org`, and the
  `StrategySpec` schema in `wickra-backtest`).
- `README.md` gained the sections the repository blueprint requires:
  `Benchmarks`, `Requirements`, `Project layout`, `Building everything from
  source`, `Testing` and `Ecosystem`, plus a runnable quickstart directly under
  the badges and a worked `StrategyTest` example.
- `README.md` and `ARCHITECTURE.md` now state that the golden diff compares
  numeric leaves only — strings, booleans and nulls are not pinned.
- Five issue templates the blueprint requires: `bug_report_detailed`,
  `feature_request_detailed`, `performance_regression`, `documentation` and
  `question`. The detailed bug template asks whether a defect reproduces in a
  second binding and on the sequential path, because a cross-language or
  parallel-only disagreement is the class of bug this project most needs
  reported precisely.
- `.github/PULL_REQUEST_TEMPLATE/detailed.md` — the long-form template, covering
  wire-format impact, binding parity across all ten languages, and determinism.
  GitHub offers no picker for it, so `PULL_REQUEST_TEMPLATE.md` now says how to
  reach it (`?template=detailed.md`).
- `.github/codeql/codeql-config.yml`, referenced from the CodeQL workflow, so the
  napi-derive glue in `bindings/node/src/lib.rs` stops producing an
  `access-invalid-pointer` finding per exported class while the rule stays active
  over `bindings/c/src`, where the real raw-pointer code lives.
- CodeQL now analyses **C# and Java**, the two bindings that reach the core
  across the C ABI. Both build with `build-mode: manual`; without a build no
  dependency resolves and GitHub reports the analysis as low quality.
- Dependabot now covers `fuzz/` (a detached workspace the root cargo entry cannot
  reach) and `examples/go` (its own module). Both would otherwise never see a
  dependency update.

- **`strategy-ci-core`** — the data-driven test runner: a serde `StrategyTest`
  model carrying an opaque `wickra-backtest` `StrategySpec`, golden-diff with
  per-field `abs`/`rel` tolerances, invariant property checks (`no_nan`,
  `monotone_equity`, `max_drawdown_le`, `min_trades_ge`, `sharpe_ge`, `pnl_ge`,
  `field_in_range`) with `metrics.<name>` path resolution, and a seeded
  `rand_pcg` fuzz axis (`jitter`/`dropout`/`gap_shock`). Optional `proof` feature
  surfaces a BLAKE3 report hash.
- **`wickra-strategy-ci` CLI** — `run` (non-zero exit on any failure — the CI
  gate), `bless`, `list`, `version`, text and JSON output.
- **Ten-language bindings** over one `Session`/`command_json` boundary: Rust,
  Python (PyO3), Node.js (napi-rs) and WASM (wasm-bindgen) natively, plus C, C++,
  C#, Go, Java and R over a C ABI hub — byte-identical results across all.
- **Composite GitHub Action** (`action.yml`) that installs the released CLI and
  runs a strategy-test directory, failing the workflow on any failing test, with
  a dogfooding self-test. It builds the CLI from git until the first release
  ships a binary asset.
- **Golden corpus** (`golden/`) run by every binding for cross-language
  byte-identity, four integration test suites, four cargo-fuzz targets, and a
  criterion benchmark.
- Full CI across all ten languages, CodeQL, OpenSSF Scorecard, zizmor, a nightly
  benchmark, a weekly link check, metadata-drift audit, and a tag-gated release
  pipeline to crates.io, PyPI, npm, NuGet, Maven Central, r-universe and Go.
- Project scaffolding: the workspace manifest, dual `MIT OR Apache-2.0` license,
  supply-chain and link config (`deny.toml`, `lychee.toml`, `osv-scanner.toml`,
  `repo-metadata.toml`), and the governance and community docs.

[Unreleased]: https://github.com/wickra-lib/wickra-strategy-ci/compare/v0.2.4...HEAD
[0.2.4]: https://github.com/wickra-lib/wickra-strategy-ci/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/wickra-lib/wickra-strategy-ci/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/wickra-lib/wickra-strategy-ci/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/wickra-lib/wickra-strategy-ci/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/wickra-lib/wickra-strategy-ci/compare/v0.1.6...v0.2.0
[0.1.6]: https://github.com/wickra-lib/wickra-strategy-ci/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/wickra-lib/wickra-strategy-ci/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/wickra-lib/wickra-strategy-ci/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/wickra-lib/wickra-strategy-ci/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/wickra-lib/wickra-strategy-ci/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/wickra-lib/wickra-strategy-ci/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wickra-lib/wickra-strategy-ci/releases/tag/v0.1.0
