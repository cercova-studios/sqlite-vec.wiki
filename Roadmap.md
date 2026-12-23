# Roadmap: from search lab to reusable local datastore

See the [shared integration roadmap and evidence contract](Integration-Roadmap) for current owners, handoffs and outcome verification.

Updated 16 December 2026. The [trace analytics roadmap](Trace-Analytics#evidence-primitives) adds five proposed studies on execution lineage, evidence coverage, cost accounting, regrading and selective inference. Start with model-free recovery analysis. The two inference-related studies remain conditional.
The [open queue](https://github.com/cercova-studios/sqlite-vec/issues/5) tracks current work.
The original November snapshot is preserved in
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
| [Agent trace analytics](Trace-Analytics) | A1–A11.4 pilots recorded. Automatic answers failed qualification in [A11.4](https://github.com/cercova-studios/sqlite-vec/issues/65). | Prioritize cross-session investigation, cited evidence and replayable offline reports. Keep indexed SQL, one worker and the SQLite-only native core. |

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

The [GraphIR architecture](GraphIR-Architecture) and [implementation roadmap](GraphIR-Roadmap) define the proposed compatibility profiles and twelve validation studies, including [adaptive graph traversal](https://github.com/cercova-studios/sqlite-vec/issues/181). These plans extend the research queue without changing current support.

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

---

## Detailed work queue (migrated from TODO.md)

> Migrated from `TODO.md` at commit `91a410e`. Tracked as [GitHub Issue #5](https://github.com/cercova-studios/sqlite-vec/issues/5) (with verbatim `TODO.md` attached via `gh issue artifact`). Historical handoff details live in [Development handoff archive](Development-Handoff-Archive).

# Local SQLite datastore roadmap

Current work queue, updated 2026-11-11. This supersedes the old ANN branch plan
and the separate extensionless TODO. [HANDOFF](HANDOFF.md) records completed
slices and verification; [ARCHITECTURE](ARCHITECTURE.md) describes shipped behavior.

Build one reusable SQLite platform for personal projects in `~/sandbox` and
`~/code`: ordinary application data, agent coordination, search/retrieval and
optional versioned state. New strategies belong here when they preserve SQLite's
transaction model and earn their runtime/maintenance cost through measurements.
A Beads-like application is a proving workload, not the datastore's domain model.

## Execution order

P1's local bundle is verified. The P4/V1 contract and capture investigation are
complete, and the isolated Rust writer prototype is verified. The full task-only
writer/history baseline and independent atomic source/FTS/vector synchronization
checks are also complete; see the [combined acceptance](benchmarks-ann/experiments/2026-11-08-writer-sync/ACCEPTANCE.md).
Next: resolve the correctness/reproducibility gaps below, measure indexed writes,
and qualify schema, recovery and managed-writer enrollment before exposing public
write tools. Develop P2/P3 retrieval interfaces on that foundation. Exercise P5
throughout. V2/V3 branch/merge work
follows a reviewed history/identity design; V4 remote sync is a later gate.
Existing read-only CLI/MCP behavior remains available while opt-in write tools
are designed and verified. Publication and CI actions require authorization for
the current task; historical permission statements are not standing instructions.

## Rust review follow-ups

[All-Rust review and counterexamples](benchmarks-ann/experiments/2026-11-07-write-history/rust-review.md).
These are existing defects/gaps, not changes made by the task writer prototype.

- [x] P1: retain Lance datasets across rolled-back/committed DROP, preserve
  active readers and reject DROP of pending writes without losing state.
  [Regression evidence](benchmarks-ann/experiments/2026-11-08-lance-drop/README.md).
- [x] P1: enforce lance0 rowid uniqueness and SQLite conflict policies; reject
  NULL TEXT/BLOB conversion buffers before constructing Rust slices on OOM.
  Preserve rollback when first enlisted inside nested savepoints.
  [Regression evidence](benchmarks-ann/experiments/2026-11-10-lance-identity/README.md).
- [x] P2: reject invalid UTF-8 TEXT without lossy replacement; preserve NULL and
  empty TEXT/BLOB values. Evidence is in the same Lance regression receipt.
- [ ] P2: qualify Lance metadata by SQLite schema; preserve collation semantics.
- [ ] P2: track all included C/header inputs in the legacy Rust harness/micro builds.
- [ ] P2: make the adapter cancellation test deterministic without weakening its
  asserted execution boundary. Its observed Rust suite result is 9/10, not a pass.
- [ ] Address existing lint/format gaps; qualify fresh Lance builds once protoc is
  available. Do not bulk-rewrite code.

## P1 — Reliable local consumption (verified on macOS arm64)

- [x] Commit a self-contained Cargo package for revision-pinned Git dependencies;
  verify bundled rusqlite, the Cargo archive and flat vec0 interchange with 0.1.9.
  [Rust setup and checks](bindings/rust/README.md). Catalog measurements remain open.
- [x] Stage a standalone amalgamation for the Rust binding and regenerate it
  when an included C feature changes. Verify a consumer outside this checkout.
- [x] Repair native static/CLI feature dependencies and ship the static header.
  Reproduce stale-build failures, then verify clean and incremental consumers.
  [Verification receipt](benchmarks-ann/experiments/2026-11-07-local-datastore/README.md).
- [x] Resolve the host-linked Rust registration failure with per-connection
  registration; verify Apple, Homebrew and bundled SQLite independently.
- [x] Provide one project-local bundle/install path for the Rust CLI/MCP binary,
  matching native library, C amalgamation/header and a build manifest. Record
  source revision/hashes, SQLite version, platform and feature flags. Keep build
  profiles separate so an IVF/default switch cannot silently reuse an old binary.
- [x] Verify a clean project can install, inspect capabilities, write/read its
  SQLite data, back up, restore and reopen without requiring this source tree.
  Pin this fork explicitly; upstream registry packages do not contain local work.
  [Build and use a local bundle](docs/local-bundle.md). Other-platform validation
  remains open; these checks do not establish release readiness.

## P2 — Plain-text semantic and hybrid search

- [ ] Accept natural-language queries through a host-configured embedding path;
  agents should not have to construct float arrays. Preserve explicit-vector
  and embedding-reference calls, JSON/JSONL envelopes and read-only controls.
- [ ] Record model/revision, dimensions, metric, normalization and chunking
  identity for ingestion and queries. Reject incompatible embedding spaces;
  changing models must not silently mix indexes.
- [ ] Keep model execution outside the SQLite-only C core. Start with one
  supported local path and verify missing-model, cancellation and retry behavior.
- [ ] Measure end-to-end relevance and latency against current lexical/dense/RRF
  baselines, including empty results, scope and provenance.

## P3 — Expose existing search strategies

- [ ] Support trusted exact/HNSW/IVF/rescore configurations through the adapter;
  it currently admits only canonical flat/L2 tables and performs exact scans.
- [ ] Replace fixture-scale admission limits only after target-workload tests
  establish suitable work, memory and latency limits. Do not simply remove caps.
- [ ] Preserve eligibility before candidate limits, score units, missing values,
  approximation/completeness declarations, bounded output and stable failures.
- [ ] Profile shared HNSW metadata eligibility before changing graph traversal;
  preserve the single rowid-IN boundary and rollback-aware caches.
- [ ] Benchmark candidate budgets, exact reranking and selectivity-aware search
  against held-out queries and multiple insertion orders before adopting defaults.

## P4 — Ingestion and safe agent writes

- [x] Design a reusable write boundary over ordinary relational tables, with
  validation, stable IDs, revision checks, idempotency keys and atomic batches.
  Keep schema-specific workflows in applications, not a mandatory generic JSON store.
  [P4/V1 contract](benchmarks-ann/experiments/2026-11-07-write-history/write-contract.md).
- [x] Implement the fresh-fixture Rust transaction prototype: per-request Session
  capture, explicit request/revision ledger, two-agent claim, retry and safe undo.
  Keep public write tools disabled until its acceptance checks pass.
  [Prototype and tested limits](examples/write-prototype/README.md). It is isolated
  on rusqlite 0.40.2 because 0.41's Session build dependency cannot currently resolve.
- [ ] Add explicit opt-in write access beside the existing read-only adapter;
  preserve read-only callers, JSON contracts and host-controlled project scope.
- [x] Prototype atomic source/embedding/FTS5/flat-vec0 synchronization for fresh
  indexed fixtures. Prepared vectors stay outside the write lock; Session captures
  only canonical ordinary data. Undo rebuilds projections from saved vectors.
  [Indexed contract](examples/write-prototype/README.md#indexed-source-fixtures).
- [x] Prove atomic claim/update and stale-revision rejection with concurrent
  agents; test failed statements, savepoints, full rollback, cancellation and
  retried requests. SQLite's per-database single-writer constraint still applies.
  Verified for fresh task-only/indexed fixtures; Lance/provider writes remain unverified.
- [ ] Define schema versions and test backup/restore and crash recovery before
  using these writes on important project data. Existing-data migrations require
  a concrete migration/rollback review; initial implementations use fresh fixtures.

## P5 — Reusable proving workloads

- [x] Evaluate bounded source windows in [A10](https://github.com/cercova-studios/sqlite-vec/issues/60) and retrieval through [A11.4](https://github.com/cercova-studios/sqlite-vec/issues/65). Keep autonomous verification deferred.
- [ ] Qualify the [cross-session investigation workflow](Trace-Analytics#product-priority) through CLI and MCP. Verify source citations and report replay under append and pagination. Keep retrieval optimization with [the search workstream](https://github.com/cercova-studios/sqlite-vec/issues/39).
- [ ] Test optional continuous collection against manual replay before changing the writer lifecycle. Do not expand read-only MCP permissions.

- [x] Run the [A1 trace baseline](https://github.com/cercova-studios/sqlite-vec/issues/42) independently of public writes. Record exact answer parity and costs per workload.
- [x] Test projected reads in [A2](https://github.com/cercova-studios/sqlite-vec/issues/43).
- [x] Measure batched commit contention and selection vectors on clustered and scattered numeric fixtures.
- [x] Measure sustained writes, [batch aggregation](https://github.com/cercova-studios/sqlite-vec/issues/47) and adaptive routing. Pinned readers exceeded the WAL limit. Both read experiments passed their synthetic gates.
- [x] Test [backpressure](https://github.com/cercova-studios/sqlite-vec/issues/49), skew, invalidation and bounded parallel scans. All three experiments missed a performance gate.
- [x] Measure [caller wait](https://github.com/cercova-studios/sqlite-vec/issues/52), [bounded probes](https://github.com/cercova-studios/sqlite-vec/issues/53) and [semantic reuse](https://github.com/cercova-studios/sqlite-vec/issues/54). Keep the defaults. Cache parity passed on synthetic data and classification quality failed.
- [x] Test [short snapshots](https://github.com/cercova-studios/sqlite-vec/issues/56), [local Parquet](https://github.com/cercova-studios/sqlite-vec/issues/57) and [independent agent labels](https://github.com/cercova-studios/sqlite-vec/issues/59). Preserve abstentions. Use the [A2–A9 gates](Trace-Analytics) to decide which follow-ups to open.
- [x] Reproduce [A9 #55](https://github.com/cercova-studios/sqlite-vec/issues/55) with a scripted caller from scoped synthetic import through offline HTML and byte-level citations.
- [x] Test [blind investigators](https://github.com/cercova-studios/sqlite-vec/issues/58) under equal output budgets. Keep the real-project task and dependency journey separate.

- [ ] Integrate one real project and a small Beads-like task/dependency workflow:
  create records, find ready work, race two claims, update, search and fetch evidence.
- [ ] Freeze corpus/query revisions and compare relevance, ANN recall, p50/p95
  latency, memory, build/update cost and agent task success. Distinguish exact
  reported distances from candidate recall and semantic relevance.
- [ ] Exercise warm/cold reads, skewed/correlated filters, insert/delete churn,
  concurrent readers/writers, interruption and rollback; preserve counterexamples.
- [ ] Compare strategies against one SQLite exact oracle. Other engines remain
  optional isolated benchmark references, not application runtime requirements.
- [ ] Retain executable experiments, outcomes and negative results in the
  development archive; keep user-facing docs about current supported behavior.

## Dolt-inspired versioning track

### V1 — History, attribution and selective undo

- [x] Write the versioned-table contract: opt-in ordinary tables with stable
  primary keys, revision identity, actor/request metadata and transaction boundaries.
- [x] Evaluate SQLite Session/changesets against an explicit change log using
  measured capture, undo and recovery cases. Session needs host-build support;
  it does not capture virtual tables and is not a complete version-control engine.
  [Experiment and limits](benchmarks-ann/experiments/2026-11-07-write-history/README.md).
- [ ] Verify the complete Session+ledger/history-index pipeline before selecting
  a shipped capture default. Raw inversion rewinds revisions; undo needs a new revision.
- [ ] Keep canonical versioned data in ordinary tables. Treat FTS/ANN structures
  as derived, tied to a data/model revision; never merge index shadow-table blobs.
- [ ] Qualify the prototype's selective undo for the supported managed-write
  interface. Preserve new-revision semantics and rejection of intervening-write
  conflicts rather than overwriting another agent's work.
- [ ] Verify attribution and history are atomic with application writes, including
  crash/retry boundaries and all managed writer connections.

### V2 — Isolated workspaces and historical reads

- [ ] Design commit ancestry, branch heads, schema-version identity and isolated
  working states while retaining SQLite as the storage engine.
- [ ] Start with correct snapshots/changesets and measure copying, replay and
  storage costs. Efficient structural sharing is a distinct optimization target,
  not something file copies provide for free.
- [ ] Ensure checkout/historical queries use matching derived indexes or an
  explicitly correct fallback. Stale indexes must never silently serve another revision.

### V3 — Three-way merge and explicit conflicts

- [ ] Compare base/ours/theirs by stable row/field identity. Specify updates,
  deletes, unique/FK constraints, schema changes and missing common ancestors.
- [ ] Return structured conflicts and apply resolutions transactionally. Validate
  application invariants such as exclusive task claims and acyclic dependencies;
  merging disjoint cells alone does not establish semantic correctness.
- [ ] Use independent merge oracles, convergence/idempotency cases, adversarial
  branch histories, interrupted merges and rollback/recovery checks.

### V4 — Optional cross-machine synchronization

- [ ] Define revision/changeset exchange, deduplication, compatibility and conflict
  rules only after local versioning works. Changeset capture alone is not sync.
- [ ] Review transport/authentication separately before enabling networking.
  No hidden daemon, remote service or new engine is required for local workflows.

## Research candidates — evaluate before implementation

- [ ] ACORN-style filtered traversal after shared metadata profiling identifies
  residual graph-search cost; evaluate correlated predicates at matched recall.
- [ ] Audit the existing experimental RaBitQ/int4/FP16/BF16 implementations;
  compare extended/multi-bit RaBitQ with reference implementations and exact reranking.
- [ ] Study packed SIMD scoring/Faiss FastScan where IVF scans dominate. PQ4 and
  scalar int4 are different formats; do not assume interchangeable kernels.
- [ ] Evaluate chunking, hybrid weighting/budgets, graph expansion and optional
  host-side query–passage reranking on real project tasks. TurboQuant remains a
  research comparison, not a promised speedup or a requirement for local use.
- [ ] Study incremental graph repair under insert/delete churn if quality decays;
  keep alpha=1.0 unless a separate recall/QPS decision changes it.

Primary references: [SQLite Session](https://www.sqlite.org/sessionintro.html),
[SQLite isolation](https://www.sqlite.org/isolation.html),
[Dolt commit graph](https://www.dolthub.com/docs/architecture/storage-engine/commit-graph/),
[Dolt Prolly Trees](https://www.dolthub.com/docs/architecture/storage-engine/prolly-tree/),
[Beads' Dolt rationale](https://github.com/gastownhall/beads/blob/main/docs/architecture/dolt.md),
[ACORN](https://arxiv.org/abs/2403.04871),
[extended RaBitQ](https://arxiv.org/abs/2409.09913),
[Faiss FastScan](https://github.com/facebookresearch/faiss/wiki/Fast-accumulation-of-PQ-and-AQ-codes-%28FastScan%29).
These are design leads; they do not establish capabilities of this fork.

## Untriaged low-level backlog

Preserve these candidates from the old `TODO` until current-code inspection
confirms whether each is still needed: partition updates/IN filters; NULL metadata;
BLOB/date/datetime support; UUID/ULID performance; NOT NULL constraints for
auxiliary/metadata/partition columns; dictionary encoding; vtab no-change handling;
auxiliary INSERT caching and batched auxiliary reads. They are not approved work
or production defects merely because the historical list mentioned them.

The [old ANN plan](https://github.com/cercova-studios/sqlite-vec/blob/4c5a5d1fcb3e97eaa5389761ca0df944c41cc2dd/benchmarks-ann/experiments/2026-11-07-local-datastore/legacy-ann-todo.md)
and [old core notes](https://github.com/cercova-studios/sqlite-vec/blob/4c5a5d1fcb3e97eaa5389761ca0df944c41cc2dd/benchmarks-ann/experiments/2026-11-07-local-datastore/legacy-core-todo.md)
are preserved as history, including unresolved historical checkboxes. They are
not instructions to publish, force-push, revive Annoy or change current defaults.
