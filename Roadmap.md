# Roadmap: from search lab to reusable local datastore

Updated 11 November 2026 for development snapshot `af71877`. This is a delivery
sequence with acceptance gates, not a deadline or permission to implement every
research candidate. The detailed queue remains
[TODO.md](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/TODO.md); completed slices and limitations are in
[HANDOFF.md](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/HANDOFF.md).

## Where the roadmap came from

The 26 October discussion **Integrate the 12-week search roadmap** connected an
agentic-search learning curriculum to this fork. Its initial curriculum was
reconstructed from the available request because the earlier assistant answers
were inaccessible. It proposed one cumulative search lab:

| Original weeks | Learning and experimental focus |
|---|---|
| 1–2 | Relevance evaluation; FTS5, dense and hybrid baselines |
| 3–5 | SPLADE postings, sparse/lexical query understanding and wormhole traversal from dense neighborhoods to explanatory terms |
| 6–7 | Exact token-level MaxSim reference scoring, then multivector retrieval experiments |
| 8–10 | Judge calibration, BlitzRank and System One/decision-model reranking |
| 11–12 | Bounded agentic search, timestamped video RAG and end-to-end task evaluation |

The user then prioritized **A0, a thin CLI/MCP adapter before full GraphIR**.
Later graph design added explicit node/binding/path/ranking semantics and staged
G0–G6 milestones. These remain a research lineage, not a claim that every item was
implemented or that twelve weeks establishes Ladybug/Cypher parity.

The subsequent local-datastore direction broadened the target to ordinary
application state, agent coordination, retrieval and optional versioning. A small
task/dependency application is a proving workload, not the database's domain
model. Dolt inspired a separate history/undo/branch/merge track; SQLite remains
the storage engine.

## Current priorities

| Priority | Established slice | Remaining acceptance gate |
|---|---|---|
| P1: Reliable local consumption | C/Rust staging, per-connection registration, isolated macOS arm64 local bundles, portable onboarding/bootstrap guidance, an optional pinned native Nix shell and a checked standalone consumer; Lance DROP, identity/conversion and schema-isolation repairs | Fix collation, legacy build-input tracking, binding lock and lint/format gaps; make cancellation testing deterministic; qualify other hosts. |
| P2: Plain-text semantic/hybrid queries | Explicit-vector/reference read-only adapter and relevance baselines | Add one explicit host-configured local embedding path; pin model/preprocessing identity and verify missing-model/cancel/retry cases. |
| P3: Expose existing strategies | Exact flat/L2 adapter; scoped ranking contracts; filtered-search profiling | Admit trusted HNSW/IVF/rescore only after resource/quality checks; profile shared HNSW metadata eligibility and test held-out selectivity/insertion orders. |
| P4: Ingestion and safe writes | Isolated fresh-fixture writer, full task-only measurements, independent atomic source/FTS5/vec0 acceptance | Measure indexed writes; resolve integration dependencies; test schema/recovery/enrollment before explicitly opted-in public write tools. Read-only defaults stay intact. |
| P5: Real proving workloads | Controlled/public retrieval evaluations and transactional fixtures | Integrate one real project and a task/dependency journey; measure relevance, recall, p50/p95, memory, update cost and agent outcomes under churn/concurrency. |

The [Lance schema-isolation repair](Lance-Schema-Isolation) closes the attached
metadata namespace finding. Collation, legacy build tracking, deterministic
cancellation and binding/lint reproducibility remain follow-ups. Indexed-write
performance and public-write qualification are still separate gates.

**Immediate order:** resolve the remaining correctness/reproducibility gaps and
qualify the indexed writer path before exposing writes to important project data.
P2/P3 work builds on explicit model/source identity. P5 checks run throughout.
Retain negative controls, rollback cases and independent oracles.

The task-only complete-path baseline and atomic synchronization are complete.
The onboarding follow-up reconciles the local queue with those receipts; qualifying
selective undo means testing/promoting the existing prototype rather than rebuilding
it. Indexed performance, transport integration and existing-data migration remain
open.

The [fresh-agent onboarding follow-up](https://github.com/cercova-studios/sqlite-vec/blob/c1fde29d23c12efcdf7d66e8f315f8ca49f5ef02/benchmarks-ann/experiments/2026-11-11-agent-onboarding/README.md) is complete: cold-project setup
and priority discovery passed, with failure handling, SIMD flags, queue wording and
source-provenance guidance repaired. Keep Python as an optional standard-library
wrapper over Make; other platforms and complete profile-specific suites remain
separate validation work.

The [dependency-path trial](https://github.com/cercova-studios/sqlite-vec/blob/4c5a5d1fcb3e97eaa5389761ca0df944c41cc2dd/benchmarks-ann/experiments/2026-11-11-dependency-onboarding/README.md) is also complete. The existing guide enabled
a real new-project consumer; the bundle now carries the checked starter and its
installed copy/run instructions. Relocation and source independence are verified
on the prepared macOS host. This completes that onboarding slice, while wider
platform/cold-cache qualification and the remaining datastore features stay open.

The [optional Nix route](Nix-Onboarding) is now integrated and independently
verified on Linux arm64, with all four platform declarations evaluated. Keep the
ordinary host-tool route and make no startup-speed claim. Native macOS/x86_64
Nix builds and repeated/cold-platform qualification remain open; this setup slice
does not complete the other P1 correctness or public-write gates.

## Versioning: four distinct stages

1. **V1 — history, attribution, retries and selective undo.** The fresh-fixture
   prototype exists, including monotonic revisions and tombstones. Promotion
   requires complete-path accounting, all managed writers, schema identity,
   atomic history/index publication and recovery qualification. Session changesets
   alone are not a revision ledger or complete history service.
2. **V2 — isolated workspaces and historical reads.** Design ancestry, branch
   heads and schema versions. Start from correct snapshots/changesets and measure
   copy/replay/storage costs. Historical reads need matching indexes or a correct
   fallback; file copies are not automatic structural sharing.
3. **V3 — three-way merge with explicit conflicts.** Define base/ours/theirs,
   updates/deletes, constraints, schema changes and missing ancestors. Validate
   application invariants; disjoint cell edits do not prove a safe merge.
4. **V4 — optional cross-machine synchronization.** Define exchange,
   deduplication and compatibility after local versioning works. Transport and
   authentication need a separate design; a hidden daemon is not required for
   ordinary local use.

[Write/history contract](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-07-write-history/write-contract.md) ·
[SQLite Session](https://www.sqlite.org/sessionintro.html).

## GraphIR and research remain gated

G0 semantics/oracles, G1 typed reachability and a G2 bounded-witness slice are
present. General fixed/optional/path patterns, graph-constrained ranked plans,
cost-based native kernels and Cypher interoperability are later design work.
Keep node reachability distinct from path enumeration, and exact result domains
distinct from approximate candidate recall. A general graph language is not a
prerequisite for using the existing functions.

The search curriculum's remaining candidates include learned sparse retrieval,
parent-aware/video evidence, calibrated judges, query understanding and bounded
agent workflows. ACORN-style filtered traversal, extended RaBitQ, SIMD/FastScan
ideas, incremental graph repair and optional metadata compression require separate
workload evidence. Do not enable them from a paper title or synthetic gain.
Keep alpha=1.0. The failed frozen late-interaction configuration does not advance
to native MaxSim; a new model/protocol would be a separately reviewed experiment.

The [full BlitzRank experiment](BlitzRank-Evaluation) is complete and passed its
fixed relevance gate. It remains experimental: evaluation expanded after an
observed pilot, uses previously examined training queries, and takes roughly
19 seconds per reranked request. A separately authorized fresh labelled workload
with explicit cost/latency requirements is the next gate before any opt-in host
integration. Ranking defaults stay unchanged.

## Experiment lifecycle

The completed archive is text-only; [the original 18 summaries, BlitzRank, Nix and reproduction instructions](Reproducing-Experiments)
remain available. New research should follow the [project hygiene skill](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/.agents/skills/experiment-hygiene/SKILL.md),
keep active inputs isolated, and retire outputs only with authorization and verified
recovery. BlitzRank was excluded while active. Its final summaries now point to
an independently replayed recovery commit; large ignored inputs remain protected
separately pending an authorized disposal decision.

## Promotion rules

The [portable onboarding guide](https://github.com/cercova-studios/sqlite-vec/blob/c8b8e2edcfe486ed008364c1ab435aa7aa9bc846/docs/agent-onboarding.md) now provides dependency, contribution,
research and wiki-handoff routes for any agent host. The bootstrap automates the
native starting checks; it does not implement the remaining P1–P5 features or
replace their regression gates.

Every new slice must preserve SQLite transaction semantics, declared ranking and
eligibility, read-only callers, visible failure and a reversible rollout. Models
stay explicit; migrations and external-file cleanup need concrete recovery plans.
Benchmark against a fixed baseline, retain counterexamples, and update architecture
when a real boundary changes. Development-branch publication and this wiki are
authorized; release promotion and CI changes remain deferred.
