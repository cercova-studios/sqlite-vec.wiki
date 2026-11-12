# Lance metadata stays with its SQLite database

Both Lance entrypoints now resolve version metadata in the SQLite database that
owns their virtual table. Same-named tables in `main`, attached databases and
`temp` keep separate metadata. Provider default locations, rename and reconnect
use the correct dataset URI; reattaching under a different alias preserves the
recorded version.

## Defect and rationale

The old store kept only the shadow-table name. Unqualified SQL could find a
same-named main/temp table instead of the attached table's metadata. The attached
virtual table could therefore exist without its own version record or dataset,
and reads, commit, rename or DROP could address another database's metadata.

The shared `LanceStore` now retains the database name already supplied by SQLite.
It quotes the database and table identifiers separately for metadata creation,
URI/version lookup, commit updates, provider rename and DROP. Both `lance0` and
`vec0 storage=lance` use this implementation; no second transaction mechanism or
SQLite-core change is needed.

The persisted metadata keys/values, storage ABI, pending/undo state, savepoint
callbacks, dataset format and ranking settings remain unchanged. SQLite still
owns transaction rollback; Lance files remain retained across DROP so rollback
and existing readers can use recorded versions.

## Verification and integration

The original repair `7da74c0` reproduced the absent-attached-metadata assertion in
all five selected baseline configurations: flat/HNSW/lance0 and default-location
flat/HNSW. Its fixed hybrid suite passed 114 tests, including 26 new cases.

The publication candidate integrates that repair onto the published Make fix
`e499938`, preserving its Makefile, packaging tests and onboarding guide byte for
byte. The Lance Rust files and hybrid tests match the original repair exactly.
Fresh combined-tree checks passed four packaging tests, ten bootstrap boundary
tests, the full native bootstrap and all **114 hybrid tests** with no skips.

Incremental Make still executed C-unit assertions while preserving CLI bytes and
modification time. The independent native SQL oracle matched distances 0, 5 and
10 and the expected FTS matches. A rebuilt published pre-fix tree failed all five
namespace configurations as expected; the integrated library reopened its five
main databases with row/BLOB parity and successful integrity checks.

The hybrid was rebuilt through `make hybrid` with a task-local verified compiler
and private Cargo target directory. The installed library hash and exact commands
are in the report. Original lint/format comparisons were not rerun for integration;
the Rust source bytes are unchanged and those failures remain open. Broader
platform, sanitizer, Rust-adapter and complete bundle suites were not repeated.

The regression tests compare complete rows/BLOBs with ordinary SQLite tables and
calculate L2 distances independently from stored coordinates. They cover quoted
schema names, default provider locations, a new attachment alias, temporary tables,
own writes, independent version updates, nested/full/savepoint rollback, failed
commits, maintenance, provider rename/reopen and retained-dataset DROP.

## Reproduce and inspect

[Repair, integration results and commands](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/benchmarks-ann/experiments/2026-11-11-lance-schema/README.md) ·
[Shared store](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/lance/src/store.rs) ·
[Regression tests](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/tests/test-hybrid.py) ·
[Current architecture](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/ARCHITECTURE.md#storage-providers)

Use an isolated checkout and fresh output/test directories. The report distinguishes
the C-only library needed by pytest collection from the hybrid library under test.
Supply the documented SQLite vendor inputs, trusted `protoc`, cached locked Cargo
dependencies and Python test packages explicitly. Other hosts may need dependency
acquisition before an offline build.

## Remaining boundaries

This repair does not migrate metadata misplaced by older builds: those records
do not reliably identify their intended owner. Existing affected databases need
a separate recovery review. Dataset deletion and collation semantics are separate
work; no automatic cleanup or broader write interface is introduced.

The original baseline and candidate both failed formatting and the same seven
strict Clippy diagnostics. Those results remain failures, not a clean lint gate.
Other-platform runtime, allocator/sanitizer and power-loss qualification remain
outside this repair. Main, CI and ranking defaults are unchanged.
