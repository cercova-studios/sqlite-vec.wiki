# Technical decisions and rationales

Status is relative to development snapshot `af71877`, 11 November 2026.
**Implemented** means present in this development branch; **prototype** means
isolated experimental scope; **deferred** means it is not an enabled capability.

## 1. Composition and interfaces

| Decision | Rationale and consequence | Status / evidence |
|---|---|---|
| Keep the native C core independent of Rust, Lance and model runtimes | Applications can retain a small embedded build. Optional hosts/providers carry their own dependency and deployment costs. | Implemented: [architecture](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/ARCHITECTURE.md) |
| Implement A0 before a general GraphIR compiler | A runnable describe → search → traverse → fetch journey establishes contracts and direct-SQL parity before adding a language. | Implemented: [adapter](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/examples/search-lab/README.md) |
| Share handlers across CLI JSON/JSONL and stdio MCP | Two transports should not duplicate ranking, scope, validation or error policy. Persistent connections preserve connection-local state. | Implemented: [host implementation](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/examples/search-lab/src/lib.rs) |
| Keep agent access read-only by default | Read-only open flags, query_only and an authorizer enforce the boundary; trusted host configuration fixes database and extension paths. Writes need a separate explicit protocol. | Implemented; public write tools deferred |
| Keep graph ambitions incremental | Typed reachability and one bounded shortest witness solve concrete needs without promising general Cypher semantics or replacing SQLite's SQL planner. | G0/G1/G2 slices implemented; [graph contract](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/examples/search-lab/graph-semantics.md) |

The original design memo rejected speculative Cypher/WCOJ work. The later GraphIR
roadmap reopened a typed graph design target, with A0 first and measured kernels
later. A specialized motif/join algorithm in a virtual-table scan is a design
possibility; it is not an implemented general WCOJ optimizer or proof that SQLite
must be forked. Full Cypher compatibility remains a separate, uncommitted goal.

### Bootstrap language and setup contract

Keep Python 3.9+ with its standard library for the optional agent-facing wrapper.
It supplies structured JSON, argument validation, argv-based subprocesses, retained
logs and bounded waits without new packages. Make remains the native build authority
and the direct path when Python is unavailable. A compiled Rust/Go/C bootstrap helper
would add a helper build or platform-binary distribution step before setup; no
observed requirement justifies that cost. This is a maintenance decision, not a
measured language-performance ranking.

A two-agent cold-project trial justified concrete repairs. Vendor setup now stages
download/extraction in a temporary directory and stops on the first failure before
copying into vendor/. The wrapper supplies CFLAGS through the environment so Make
can append host SIMD flags. The local queue now agrees with completed writer receipts.
The trials used installed host tools, not freshly provisioned operating systems.

For contributor provenance, record Git HEAD and working-tree status. The native
vec_debug Commit label follows the last VERSION change and can precede checkout
HEAD; bundle manifests separately identify their compiled input revision/hashes.
[Trial, fixes and alternatives](https://github.com/cercova-studios/sqlite-vec/blob/c1fde29d23c12efcdf7d66e8f315f8ca49f5ef02/benchmarks-ann/experiments/2026-11-11-agent-onboarding/README.md) ·
[Current onboarding guide](https://github.com/cercova-studios/sqlite-vec/blob/e499938acab28496297ebad0cedbf94ba399c116/docs/agent-onboarding.md).

### Nix pins optional native tools; Make still builds the project

Keep one native contributor flake and lockfile, alongside the ordinary host-tool
route. The shell supplies tools without changing the engine, bootstrap interface
or dependency-consumer requirements. It does not fetch SQLite vendor inputs on
entry, install optional Rust/model tooling, or isolate dirty working-tree sources.

The fresh-agent comparison passed both routes but established no speed advantage.
Nix is retained for pinned tool identity and explicit, repeatable commands. A stable
26.05 pin evaluates Intel macOS as well as the other declared systems; actual native
runtime checks cover Linux arm64. Maintainers must review platform support and native
checks when changing the lock. [Measured evidence and setup](Nix-Onboarding).

### One CLI output target; required checks remain explicit

Use a file target for the native SQLite CLI, preserving the old final direct C
recipe. The redundant archive-based build and overwrite added work without
changing the final artifact. Unchanged source/header inputs reuse the CLI;
`test-unit` remains an explicit compile-and-execute check. Changed compiler flags
or profiles require a fresh output directory. Keep the WebAssembly build helper
that has a live consumer. [Verification and limits](Native-CLI-Build).

### Dependency onboarding: reuse the bundle and retain a checked consumer

A fresh agent completed the existing dependency guide without an installer defect.
We kept that builder and retained the working consumer as an optional starter,
installed at examples/app.py. Copy it beside the bundle and run it against fresh
project-local fixtures. Python 3.9+ is needed for this example; the installed
native CLI/MCP binaries still run without Python or the source checkout.

The starter checks independent L2 results, reopening, own writes, full/savepoint
rollback and backup/restore. It refuses -O so assertions cannot disappear. Running
the native CLI from the database directory with constant relative backup names
avoids interpolating apostrophe-containing paths into SQLite dot commands.

The starter, guide and builder are copied from the invoking checkout and artifact-
hashed separately from the bundle's compiled source revision. This adds a runnable
teaching/verification fixture, not another installer, a model service or a generic
ingestion API. [Guide and commands](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/docs/local-bundle.md#run-a-checked-example-project) ·
[Fresh-project evidence](https://github.com/cercova-studios/sqlite-vec/blob/4c5a5d1fcb3e97eaa5389761ca0df944c41cc2dd/benchmarks-ann/experiments/2026-11-11-dependency-onboarding/README.md).

### Completed-experiment retention

Keep written protocols/results in completed directories; recover historical code,
locks and committed receipts from the pinned pre-cleanup Git snapshot. Regenerate
ignored downloads and outputs through the recorded recipe. This avoids keeping
large, stale environments/builds beside current work while preserving decisions,
negative outcomes and a recovery route. It does not promise recovery of ignored
unique data or identical future timings.

Active owners must receive and validate needed inputs before old copies are
removed. Shared caches and current source/tools remain protected. The text-only
[project hygiene skill](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/.agents/skills/experiment-hygiene/SKILL.md) requires explicit targets, authorization,
copy/hash/reader checks, concurrent-state checks and scoped verification. It adds
no daemon or automatic deletion. [All summaries and replay](Reproducing-Experiments).

## 2. Retrieval semantics and optimization

| Decision | Why it was chosen | Cost or limit |
|---|---|---|
| Filter eligibility inside both candidate branches before limits | Late global filtering can discard every shortlisted result even when valid records exist farther down the lists. | Caller/host must supply trusted scope; eligibility alone is not authorization. |
| Use correlated EXISTS for keyword membership; retain IN in the vector branch | Profiling found repeated FTS setup per eligible rowid. EXISTS makes the measured keyword plan scan matches once; vector IN remains the KNN prefilter boundary. | Tiny scopes can favor rowid probes; [profile and tradeoff](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-01-filtered-fts/REPORT.md) and [adapter validation](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-02-adapter-fts/README.md). |
| Keep alpha=1.0, equal RRF weights/constant 60 and existing candidate defaults | Real-data measurements did not justify a general HNSW alpha change or a new ranking default. | Dataset-specific gains remain experiments, not universal tuning. |
| Preserve score meaning and result domains | Accurate L2 distances do not prove ANN recall; bounded candidate fusion is not exhaustive corpus relevance. Stable ranks, ties and source IDs make results inspectable. | The adapter currently admits exact flat/L2 configurations only. |
| Keep inference outside SQLite's C core | Embedding/model dependencies, preparation cost and model identity should remain explicit. | Natural-language query embedding is roadmap work; the adapter accepts vectors or stored embedding references today. |
| Keep BlitzRank experimental despite its positive relevance gate | The fixed SciFact run improved relevance, but reused examined training queries and took roughly 19 seconds per reranked request. | [Measured result and next gate](BlitzRank-Evaluation); fresh workload and explicit cost/latency requirements precede any opt-in host integration. Defaults stay unchanged. |

[Scoped recipe](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/site/guides/hybrid-search.md) ·
[HNSW alpha decision](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-10-26-hnsw-alpha/REPORT.md) ·
[Labelled hybrid evaluation](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-10-26-scifact-hybrid/REPORT.md).

## 3. Storage and maintenance

| Decision | Rationale | Boundaries |
|---|---|---|
| Batch index writes at transaction-safe points | Repeated neighbor/cell/vector writes can be coalesced while cache/buffer state preserves own reads. | HNSW dirty neighbors, IVF up to 64 cells / 8 MiB, flat vectors up to 64 KiB per column; rollback and flush failures remain visible. |
| Persist conservative numeric/Boolean zone maps | Bounds can prove that chunks cannot match without changing predicate results. | Missing/invalid stats use normal filtering; TEXT compression/pruning is separate. Older writers that do not maintain stats need the compatibility procedure in the architecture. |
| Use adaptive sparse flat reads | Read surviving contiguous vector ranges when that is cheaper than whole chunks. | Dense fallback remains; measurements include small regressions and copied-byte costs, not a universal speedup. |
| Make Lance vector indexing opt-in through optimize | Storage maintenance should not silently change exact candidate selection into approximate search during ordinary writes. | lance0 builds IVF_HNSW_SQ at 16,384 rows; original-vector reranking preserves distance units, not exact neighbor recall. |
| Retain external files/versions until cleanup is proven safe | SQLite rollback cannot restore deleted filesystem data; active readers may still need an older version. | Storage retention is deliberate; safe garbage collection remains separate work. |

The DiskANN insert stall was a correctness defect: its fixed visited set could
fill silently. Growth and error propagation replaced that behavior in `bc9f22e`.
Allocation failure is reported rather than becoming an endless search loop.
[Maintenance contracts](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/ARCHITECTURE.md) ·
[Sparse-read evidence](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-03-sparse-flat/README.md).

Metadata compression remains optional and unimplemented. The assessment found
compressible metadata but exposed point-read/update costs, format negotiation and
older-reader hazards. A codec dependency or silent optimize-time conversion is
not justified by synthetic payload savings alone.
[Assessment](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-10-26-metadata-compression/REPORT.md).

### Qualify Lance metadata at its shared store boundary

Keep the SQLite database name alongside the shadow-table name in `LanceStore`.
Both entrypoints already receive this name from SQLite; discarding it allowed
unqualified metadata SQL to address another database's table. One shared fix
covers create/open, version publication, provider rename and DROP without new
transaction machinery or a storage-format change. Tests use same-named tables
and independently check rows, distances and rollback. [Evidence and limits](Lance-Schema-Isolation).

Existing misplaced metadata is not automatically relocated because ownership is
ambiguous. Collation and dataset cleanup remain separate decisions.

## 4. History and managed writes

| Decision | Rationale | Status / limitation |
|---|---|---|
| Prototype SQLite Session plus an explicit request/revision ledger | Session supplies typed net changes; the ledger supplies attribution, retries and monotonic identity. Neither alone is a complete history engine. | Fresh-fixture Rust prototype; [capture comparison](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-07-write-history/README.md). |
| Treat undo as a new validated write | Raw inversion can rewind revision metadata and permit stale identities to look current again. | New revision, tombstones and strict intervening-write conflicts; [contract](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-07-write-history/write-contract.md). |
| Commit canonical source, FTS5 and vec0 projections together | Search must not observe text from one source epoch and a vector from another. Undo reconstructs projections from saved canonical vectors. | Implemented in the isolated indexed prototype, not public writer transports or Lance integration. |
| Compute prepared embeddings before acquiring the write lock | Model execution must not occupy SQLite's single writer slot. Source/model identity is revalidated when publishing. | Model execution remains an explicit host responsibility. |
| Keep the prototype's dependency split visible | Its Session dependency could resolve on rusqlite 0.40.2 while the adapter's 0.41 Session build dependency could not. | Temporary isolation, with integration blocker and removal condition documented; not a compatibility layer to hide. |

[Prototype API and limits](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/examples/write-prototype/README.md) ·
[Atomic synchronization checks](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-07-write-history/rust-sync.md).

## 5. What we borrowed, and what we did not adopt

The original search curriculum emphasized relevance baselines, sparse/lexical
query understanding, multivector scoring, rerankers and agent evaluation. Luxir
inspired parent-aware ranking, candidate-domain diagnostics and adaptive filtered
search as mechanisms to evaluate. Ladybug/Cypher informed explicit graph semantics
and measured adjacency kernels. Toolbox informed named configured tools and shared
handlers. These are sources of ideas, not dependencies or evidence of parity.

The 7 November Omnigraph review reinforced five methods: one authoritative
publication boundary; execution-path/work assertions with deliberately unsafe
prefilter controls; explicit bounded-versus-exhaustive ranking; focused dependency
contract tests; and operation-pair/dry-run matrices for future merges. SQLite's
transaction is our publication boundary; we did not import a second manifest
protocol, Omnigraph's runtime or its version-specific workarounds. Different
candidate domains do not imply equivalent rankings.

The selected sources were inspected, not runtime-benchmarked. Upstream default-
branch links are mutable and identify the ideas, not a pinned compatibility claim:
[publication invariants](https://github.com/modernrelay/omnigraph/blob/main/docs/dev/invariants.md),
[prefilter controls](https://github.com/modernrelay/omnigraph/blob/main/crates/omnigraph/tests/integration/rrf_prefilter_gate.rs),
[dependency guards](https://github.com/modernrelay/omnigraph/blob/main/docs/dev/lance.md),
[merge matrices](https://github.com/modernrelay/omnigraph/blob/main/crates/omnigraph/tests/integration/merge_truth_table.rs).

Late interaction earned a bounded reference experiment before any native MaxSim
kernel. Its frozen configuration reduced relevance and failed the quality gates,
so native scoring and production integration were stopped for that configuration.
That result does not reject every late-interaction model.
[Experiment and gates](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments/2026-11-08-late-interaction/REPORT.md).
