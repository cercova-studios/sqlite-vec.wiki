# Evidence, experiments and limits

Measurements justify specific decisions under recorded workloads. They do not
establish production SLAs, universal algorithm rankings or release readiness.
Current completed archives retain written summaries and protocols. Historical
source links below preserve the recorded evidence at pinned revisions. Recover
harnesses/committed receipts in isolation and regenerate ignored inputs through
[the reproduction procedure](Reproducing-Experiments).

## Trace analytics comparisons

[A1](https://github.com/cercova-studios/sqlite-vec/issues/42) matched independent answers across 48 runs. DuckDB won broad summaries and indexed SQLite won selective lookups on these synthetic traces. [A2](https://github.com/cercova-studios/sqlite-vec/issues/43) found gains from native aggregation on two fixed summaries. The original append path exceeded the budget. Repeated [batched writes](https://github.com/cercova-studios/sqlite-vec/issues/44) met the append limit but exposed a correction delay under WAL. [A3](https://github.com/cercova-studios/sqlite-vec/issues/45) found selection-vector gains only in specific scattered cases. [Sustained writes](https://github.com/cercova-studios/sqlite-vec/issues/46) exceeded the WAL limit under pinned readers. [Batch grouping](https://github.com/cercova-studios/sqlite-vec/issues/47) and [adaptive routing](https://github.com/cercova-studios/sqlite-vec/issues/48) passed scoped in-memory gates. [Backpressure](https://github.com/cercova-studios/sqlite-vec/issues/49) missed request latency, [periodic ordering](https://github.com/cercova-studios/sqlite-vec/issues/50) exposed routing errors and [two workers](https://github.com/cercova-studios/sqlite-vec/issues/51) helped only the full scan.

[Independent arrivals](https://github.com/cercova-studios/sqlite-vec/issues/52) exposed queue delays. A [bounded probe](https://github.com/cercova-studios/sqlite-vec/issues/53) missed its tail limit. [Scoped reuse](https://github.com/cercova-studios/sqlite-vec/issues/54) preserved predictions but MiniLM missed the classification target. [A9 #55](https://github.com/cercova-studios/sqlite-vec/issues/55) matched scripted conclusions and source citations across three paths.

[Shorter readers](https://github.com/cercova-studios/sqlite-vec/issues/56) reduced queueing risk. [Parquet projection](https://github.com/cercova-studios/sqlite-vec/issues/57) beat conversion in the tested workload. [Blind investigators](https://github.com/cercova-studios/sqlite-vec/issues/58) matched the oracle. [Agent-labeled classification](https://github.com/cercova-studios/sqlite-vec/issues/59) still produced one wrong outcome. See the [trace analytics plan](Trace-Analytics) for limits and follow-up gates.

## Issue-based experiment tracking (2026-11-28)

All 23 committed experiment records have been migrated out of the repository tree into [GitHub Issues (`label:experiment`)](https://github.com/cercova-studios/sqlite-vec/issues?q=label%3Aexperiment) (`#6`–`#28`) with their full markdown reports, protocols, and receipts attached via `gh issue artifact`. See [Reproducing experiments](Reproducing-Experiments) for the full issue directory and CLI replay commands. Historical Git commit links below remain valid at their pinned SHAs.

## Current archive retention

Cleanup `70da036` retired completed artifacts while preserving 18 experiment
summaries and the result tables in 39 historical records. [All results and replay
instructions](Reproducing-Experiments) explain the pre-cleanup `4c5a5d1` snapshot,
ignored-data limits, active exception and checks. The project now also has an
[experiment-hygiene skill](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/.agents/skills/experiment-hygiene/SKILL.md); guidance does not authorize deletion.

The publication review reran 14 cheap tests and validated Cargo metadata and
retained links without reconstructing deleted experiment assets. Earlier tests
and performance figures below remain historical checks of their stated snapshots.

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

## BlitzRank: positive relevance, separate adoption decision

The full [150-query BlitzRank evaluation](BlitzRank-Evaluation) completed all
450 query/method requests across 1,622 hosted model calls. RRF + BlitzRank reached
0.798189 nDCG@10 versus dense alone at 0.708804: +0.089385, paired 95% interval
[+0.042886, +0.138554]. The unchanged relevance gate passed.

The 30-query pilot was inconclusive; expansion followed its observed outcome.
Both phases reuse previously examined SciFact training queries, so this is an
exploratory positive result rather than fresh blind confirmation. Added-query
p95 was about 19 seconds under three workers; sequential pilot latency is reported
separately. Estimated all-run API cost is $1.386508, with $1.677428 conservative
accounting under the original $5 cap. No ranking default or native dependency changed.

Independent integration review reproduced scores, bootstrap and accounting, then
replayed the recovery Git object without original assets, API credentials or model
calls. Ten tests and all 450 ranking/1,622-call checks passed. The linked page records
reproduction, attribution, limitations and the next workload/cost/latency gate.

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

## Fresh-agent onboarding follow-up

Two independent agents started without prior chat history or copied ignored
vendor/header/build inputs. Both completed native setup and identified the current
priorities; the repaired candidate recovered them from the local queue and receipts
without consulting the wiki. These are fresh project checkouts on a prepared macOS
arm64 host, not fresh operating systems or evidence for every agent/platform.

The baseline exposed cascading vendor errors, stale next-step wording and disabled
SIMD. Candidate 0af4072 repaired those issues; final c1fde29 adds evidence/provenance
clarifications without changing the tested executable or test bytes. Baseline and
candidate timing scopes differ, so the trials do not establish an onboarding speedup.

The independent integration review found no blocking issue. All ten boundary tests
passed on Python 3.9.6 and 3.15.2; the cold candidate agent also reported ten passes
on 3.14.5. A separate integration clone downloaded the actual pinned SQLite,
generated the missing header and passed native C unit, exact KNN and FTS5 checks.
Its build log and actual vec_debug output confirm NEON. Actual Make dry runs show
why command-line CFLAGS lost the platform additions and environment flags preserve
them. Shell syntax, final source-byte identity, changed-range whitespace and the
absence of CI-file changes were checked before publication.

The review used source inspection and executed checks. Full Python/Rust/Lance,
Linux/Windows, fresh-OS/tool installation and dependency-bundle builds were not
repeated for this follow-up. The public report retains the sanitized trial summary
and language rationale; workstation-specific raw reports were not published.
[Retained onboarding evidence](https://github.com/cercova-studios/sqlite-vec/blob/c1fde29d23c12efcdf7d66e8f315f8ca49f5ef02/benchmarks-ann/experiments/2026-11-11-agent-onboarding/README.md).

## Fresh-project dependency onboarding

One no-chat-context agent followed the dependency path from an isolated source
clone, downloaded the documented SQLite input and built the full default bundle
with a fresh Cargo target. The prepared macOS arm64 host had tools and a populated
Cargo source cache. The guide worked; no baseline installer defect blocked setup.

The agent created a standalone consumer and verified it after relocation/source
independence. We retained it as a packaged starter in candidate 60877e8. Final
4c5a5d1 adds the receipt without changing tested executable/test bytes. During
preservation, an apostrophe-containing project path exposed and drove a fix for
backup/restore command interpolation. The test journey now includes spaces and
apostrophes and checks that optimized Python refuses to disable assertions.

The integrator independently verified installed artifact/source hashes and reran
all five bundle checks with no skips, including CLI queries, rollback/restore,
MCP initialization/discovery, static-library and amalgamated C consumers, and
manifest failure controls. The copied app also passed on Python 3.9.6 from outside
its own project. Its four IDs and L2 distances are checked against math.dist;
this is a small exact fixture, not ANN quality or production-data validation.

The recorded 40.242-second candidate build is one observation with warm Cargo
source dependencies, not a cold-install promise. Independent acceptance reused
the hash-verified candidate bundle rather than claiming another fresh full build.
Linux/Windows, cold caches, IVF/Lance, every MCP method and production data remain
outside this trial. Workstation-specific raw reports were not published.
[Retained dependency evidence](https://github.com/cercova-studios/sqlite-vec/blob/4c5a5d1fcb3e97eaa5389761ca0df944c41cc2dd/benchmarks-ann/experiments/2026-11-11-dependency-onboarding/README.md).

## Pinned native Nix onboarding

The [Nix comparison and publication review](Nix-Onboarding) keep two kinds of
evidence distinct. The original single trial per route found acquisition plus
first entry at 40.523 seconds for ordinary tools versus 43.247 seconds for Nix;
native bootstrap took 53.881 versus 79.520 seconds with different compilers.
Three warm samples per route were roughly 0.2 seconds. This establishes no speedup.

Independent integration review passed ten bootstrap boundary tests, four-platform
flake evaluation, Linux arm64 C-unit/KNN/FTS5 bootstrap, an independent exact-distance
and FTS fixture, vendor/lock identities and intentional exit-code propagation.
The lock and runtime sources stayed unchanged; no fresh-agent timing comparison
was repeated. Review-owned container/image artifacts were removed, six original
images preserved and the initially stopped VM restored to stopped.

The decision is an optional pinned tool environment alongside existing host setup,
without a Nix dependency in the C core. Actual macOS/x86_64 Nix builds and broader
profile qualification remain open. Main, CI and ranking defaults are unchanged.

## Lance schema isolation and Make integration

The [Lance repair](Lance-Schema-Isolation) addresses the recorded attached-schema
collision through the common store used by both entrypoints. The original repair
failed five baseline configurations on missing attached metadata, then passed all
114 hybrid tests, including 26 namespace, transaction and lifecycle regressions.
The linked page separates those checks from subsequent combined-tree verification
with the published Make repair. Formatting and the seven known Clippy diagnostics
remain failures; this is a behavioral repair, not a clean lint gate.

The combined tree passed all 114 hybrid tests, four packaging tests, ten bootstrap
tests and the fresh/incremental native checks. Five published pre-fix namespace
configurations reproduced the missing-metadata failure; the integrated library
reopened their five main databases correctly. The shared dirty checkout remained
unchanged. Test/command details and exclusions are in the pinned integration report.

## Initial publication checks on 11 November 2026 (f2098a1)

Fresh checks before publication passed: 40 adapter Python tests, all 23
warning-strict late-interaction tests, seven bootstrap boundary tests, the read-only
bootstrap prerequisite check, the late-interaction receipt analyzer and the
filtered-FTS archive verifier. Commit ancestry and exact remote branch SHA
were checked. No models or experiments were retrained/rerun to improve a result.

The complete engine/Rust/Lance/platform matrix was not rerun for publication.
Prior recorded failures remain failures: the adapter's scheduling-dependent Rust
cancellation test, existing lint/format findings, legacy Rust input invalidation,
Lance collation behavior and binding lock reproducibility need
follow-up. The history-wide whitespace check also flags archived generated SVG
paths and a summary CSV; frozen evidence was preserved. CI was not added or
manually dispatched.

Use the [roadmap](Roadmap) to find the next acceptance gates rather than treating
publication as proof that every experimental surface is ready for important data.

## Native CLI build repair

The pre-fix regression observed two compiler/linker writes to `dist/sqlite3`.
The repair produces one fresh CLI build and none for unchanged inputs. An
integrated publication checkout passed all four packaging and ten bootstrap
boundary tests, the actual native C-unit/KNN/FTS bootstrap and an independent
3-4-5-distance/FTS oracle. Incremental verification recorded only a C-unit compiler
invocation, observed its execution marker and preserved CLI bytes/mtime.

The final direct recipe's flags remain unchanged. WebAssembly recipes/build paths
were preserved and dry-run checked; actual Linux/Windows/Nix/WebAssembly, full
Rust/Lance and complete bundles were not rerun. [Result and reproduction](https://github.com/cercova-studios/sqlite-vec/blob/e499938acab28496297ebad0cedbf94ba399c116/benchmarks-ann/experiments/2026-11-11-cli-build/README.md)
explain the macOS arm64 scope and temporary-output teardown.
