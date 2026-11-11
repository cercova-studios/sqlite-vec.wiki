# Evidence, experiments and limits

Measurements justify specific decisions under recorded workloads. They do not
establish production SLAs, universal algorithm rankings or release readiness.
Each linked archive retains its inputs/provenance, executable checks and limits.

## Results that changed or constrained our decisions

| Investigation | Observed result | Decision |
|---|---|---|
| [HNSW alpha on GloVe/SIFT](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-10-26-hnsw-alpha/REPORT.md) | The synthetic alpha=1.1 throughput claim did not reproduce generally; paired timing and recall differed by dataset and search effort. | Keep alpha=1.0. |
| [Public labelled SciFact hybrid](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-10-26-scifact-hybrid/REPORT.md) | Full-corpus nDCG@10: vector 0.7127, FTS 0.6695, hybrid 0.7130; hybrid-minus-vector interval crosses zero. | Preserve ranking defaults; no demonstrated hybrid advantage over dense on this setup. |
| [Filtered FTS profile](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-01-filtered-fts/REPORT.md) | Full/scoped keyword p50 1,255.75/752.21 ms → 4.00/2.78 ms; all 1,200 keyword/hybrid quality points match the frozen results. | Change membership SQL, preserving ranks, filters and limits. Tiny scopes cost up to about 0.5 ms more in two controls. |
| [Adaptive sparse vector reads](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-03-sparse-flat/README.md) | Held-out random 0.1% median: SIFT 2.478 → 1.700 ms; SciFact 0.514 → 0.390 ms. Some other cases regress slightly. | Retain a conservative whole-chunk fallback. API bytes copied are not physical disk I/O. |
| [Task writer complete path](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-08-writer-sync/README.md) | Fifteen task-only cases pass the independent oracle; one-row create p50 0.095 ms. History reads grow with retained history. | Measure ledger/capture/undo costs; do not treat this as indexed-write performance. |

## Late interaction: a useful negative result

The frozen experiment uses 5,183 SciFact documents, a disjoint TRAIN-query split
with 50 tuning and 150 evaluation queries, real embeddings and preregistered
gates. It is separate from the earlier 300-test-query evaluation.

| Measure | Recorded outcome |
|---|---|
| Primary nDCG@10 comparison | Selected dense baseline 0.708804; RRF + late interaction 0.634724 |
| Paired difference | -0.074080; 95% interval [-0.126369, -0.022455] |
| RRF + late live p95 | 140.564 ms, including query encoding |
| Peak resident memory | 98.219 MiB scoring child; 1,487.234 MiB live child with encoders |
| SQLite storage | 32.402 MiB baseline → 440.219 MiB combined |

Both relevance gates failed. Resource gates passed the experiment's declared
thresholds, but the combined database exceeds the current adapter's 64 MiB
admission limit. Neither result authorizes raising production caps. The choice is
to retain the reference scorer and evidence, not ship native MaxSim for this
configuration. Substantial token truncation, one checkpoint and one dataset limit
generalization.
[Report](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-08-late-interaction/REPORT.md) ·
[Protocol](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-08-late-interaction/SPEC.md).

## Correctness comes before speed claims

Transactional counterexamples drove repairs for HNSW flush retry, IVF/flat
buffer rollback, DiskANN visited-set exhaustion, Lance DROP, row identity,
TEXT/BLOB conversion failure and nested savepoint enlistment. The
[Lance repair receipt](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-10-lance-identity/README.md)
distinguishes prior failures, final regression checks and the remaining gaps.

The writer synchronization acceptance compares canonical state, FTS and vector
results through an independent consumer, including deliberate corruption and
failure controls. Process-exit recovery is not a power-loss durability test.
[Independent acceptance](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-08-writer-sync/ACCEPTANCE.md).

## Publication checks on 11 November 2026

Fresh checks before publication passed: 40 adapter Python tests, all 23
warning-strict late-interaction tests, seven bootstrap boundary tests, the read-only
bootstrap prerequisite check, the late-interaction receipt analyzer and the
filtered-FTS archive verifier. Commit ancestry and exact remote branch SHA
were checked. No models or experiments were retrained/rerun to improve a result.

The complete engine/Rust/Lance/platform matrix was not rerun for publication.
Prior recorded failures remain failures: the adapter's scheduling-dependent Rust
cancellation test, existing lint/format findings, legacy Rust input invalidation,
Lance attached-schema/collation behavior and binding lock reproducibility need
follow-up. The history-wide whitespace check also flags archived generated SVG
paths and a summary CSV; frozen evidence was preserved. CI was not added or
manually dispatched.

Use the [roadmap](Roadmap) to find the next acceptance gates rather than treating
publication as proof that every experimental surface is ready for important data.
