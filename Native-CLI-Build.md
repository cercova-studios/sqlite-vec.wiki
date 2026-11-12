# Native CLI builds and required checks

`make cli` now builds the SQLite CLI once through its output file target. A repeat
with unchanged source/header inputs reuses that binary. C-unit checks still
compile and execute when requested; the contributor bootstrap still checks exact
KNN and FTS5 behavior.

[Maintained Make recipe](https://github.com/cercova-studios/sqlite-vec/blob/e499938acab28496297ebad0cedbf94ba399c116/Makefile) ·
[Regression checks](https://github.com/cercova-studios/sqlite-vec/blob/e499938acab28496297ebad0cedbf94ba399c116/tests/packaging.py) ·
[Onboarding guide](https://github.com/cercova-studios/sqlite-vec/blob/e499938acab28496297ebad0cedbf94ba399c116/docs/agent-onboarding.md) ·
[Full text receipt and reproduction](https://github.com/cercova-studios/sqlite-vec/blob/e499938acab28496297ebad0cedbf94ba399c116/benchmarks-ann/experiments/2026-11-11-cli-build/README.md)

## Why the build changed

The old alias first built an archive-based CLI, then overwrote it with a second
direct C build. The fix preserves that final direct recipe's compiler/linker
arguments and removes the unused CLI archive chain. Included feature sources,
vendor C/headers, the generated header and connection initializer are explicit
file dependencies. The output directory is order-only, so unrelated directory
timestamps do not rebuild the CLI. The shared WebAssembly build directory remains.

Make does not compare compiler/flag/profile changes with existing outputs. Use
a new output directory when those inputs change; do not infer that cached
binaries acquired new flags.

## Verify in an isolated checkout

Populate the documented SQLite vendor inputs explicitly, then choose an absent
output path:

```sh
make sqlite-vec.h
PYTHONDONTWRITEBYTECODE=1 python3 tests/packaging.py -v
PYTHONDONTWRITEBYTECODE=1 python3 tests/test-bootstrap.py -v
python3 scripts/bootstrap.py dev --output /tmp/sqlite-vec-cli-check
CFLAGS=-DSQLITE_ENABLE_FTS5 make prefix=/tmp/sqlite-vec-cli-check loadable cli test-unit
```

The bootstrap JSON must include `test-unit`, `vector-knn` and `fts5`. The
incremental command must still print `All unit tests passed.` The packaging
regression records real compiler arguments, verifies one initial CLI build and
zero repeat builds, compares binary bytes/mtime and checks source/header
invalidation. Linux compiler discovery probes are not counted as compilation.

## Verified scope

The integrated development candidate passed all four packaging and ten bootstrap
boundary tests on macOS arm64, plus the full native bootstrap and independent
KNN/FTS oracle. Compiler recording confirmed one CLI build during fresh setup,
then only the C-unit compiler on incremental checks. The unit execution marker
and unchanged CLI bytes/mtime were verified. The baseline failed specifically
because it wrote the CLI output twice.

The WebAssembly build plan and unchanged recipes were checked without compilation.
Linux/Windows/Nix runtime, full Rust/Lance suites and complete bundle construction
were not rerun. The earlier [Nix timings](Nix-Onboarding) remain measurements of
the pre-fix recipes, not current incremental-build latency.

Review clones, compiler recorders, raw logs/receipts, vendor copies and generated
outputs are disposable; the linked text receipt retains results and reproduction.
Main, CI configuration and ranking behavior remain unchanged.

The later [Lance schema integration](Lance-Schema-Isolation) reran the four packaging
and ten bootstrap tests, native bootstrap/incremental oracle and all 114 hybrid
tests on the combined tree. That adds current Lance integration evidence without
changing the historical Make or Nix measurements above; it does not qualify other
platforms, Nix execution or the complete Rust/bundle matrix.
