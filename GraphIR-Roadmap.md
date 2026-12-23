# Implementing GraphIR and testing Ladybug compatibility

**Ten studies completed · 23 December 2026.** [G09 and G12](#compatibility-and-traversal-results) narrow the next implementation step. Connect the Cypher and typed frontends to one binder. Keep fixed traversal plans. Before G08, integrate reference and budget checks and qualify the matched Cypher comparator. See the [architecture](GraphIR-Architecture) and [reproduction notes](Reproducing-Experiments#graphir-and-ladybug-compatibility).

## What the first two studies established

| Study | Observed result | What remains open |
| --- | --- | --- |
| [G01 report](https://github.com/cercova-studios/sqlite-vec/issues/155/artifacts/6) · [receipts](https://github.com/cercova-studios/sqlite-vec/issues/155/artifacts/7) | All 10 selected tests in three applications passed directly and through the corrected recorder. Each arm observed 368 execute calls and 34 shapes summed within apps. | Both arms ran Ladybug. G10 still needs unchanged applications on converted SQLite data. Keep Chapter Writer under independent evaluation. |
| [G02 report](https://github.com/cercova-studios/sqlite-vec/issues/156/artifacts/4) · [receipts](https://github.com/cercova-studios/sqlite-vec/issues/156/artifacts/5) | 9,970 checks on 111 graphs met the frozen expectations. Both deliberately incorrect plans were detected. | A test-only Python plan drove SQL and existing native kernels. Requalify the integrated binder, authorization and transaction behavior. |

**G03 and G09 requirements.** Preserve typed keys, parallel edge IDs, list parameters, scoped cosine ordering with an ID tie break, checkpoint and reopen behavior. Include multi-statement definitions, CSV COPY, catalog calls, updates, deletes, DataFrame output and positional iteration. Map required extension behavior in trusted application code. Preserve the agent read boundary. The separate driver probe covers prepared calls, rollback, errors, Arrow and async. Keep those observations separate from app demand.

**G02 counterexamples.** A shortcut reduced minimum distance to one while a two-edge binding still existed. Traversing before filtering crossed a denied intermediary. The native helper emitted a missing anchor at depth zero while catalog matching found no node. These three cases belong in the first public integration test. For costs above signed 64-bit range both raw engines exposed a rounded floating result. The prototype rejected overflow. Advertise that exclusion until a dialect-specific policy is verified.

The existing G0 fixtures, G1 reach and G2 witness describe implementation history. The two-digit study IDs below identify experiments. Their numbers do not prescribe execution order. Owner names describe component responsibilities. Claim an issue before starting work.

## Conversion, evidence and adjacency

These are isolated experiments against the adcc69c native build on one Apple M5 Pro host. They do not qualify an integrated product.

### G03 · Preserve the explicit mapping

A synthetic Ladybug 0.22.1 source with 100,000 nodes and 500,000 edges matched a reopened SQLite target. Transfer and rebuild took 1.902 seconds, or 3.943 seconds including validation and reopen in this run. The separate mixed fixture preserved colliding keys across types, anonymous edge multiplicity, blobs, Unicode, timestamps, lists, NULLs and float32 bytes. All seven injected exceptions left the prior target intact and allowed a fresh retry. Duplicate, orphan and unsupported schema probes were refused. See the [report](https://github.com/cercova-studios/sqlite-vec/issues/157/artifacts/4) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/157/artifacts/5).

Use the converter as a control for G09. Keep an explicit admission table and verify staged data before replacement. These were four-dimensional L2 fixtures and same-process reopen checks. General mapping, the G01 cosine workload, restart after abrupt termination and concurrent cutover are unverified.

### G04 · Require coverage before claiming absence

Host-checked BFS and a typed edge-witness prototype each matched an independent simple-path judge in 192 cases. Each returned 24 false, 10 true, 52 unknown and 4 not applicable. The remaining 102 were explicit denials, budget errors or interrupts. Every counterexample validated against the original edges and byte spans. Both methods used the same host policy. See the [report](https://github.com/cercova-studios/sqlite-vec/issues/158/artifacts/4) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/158/artifacts/5).

The reduced graph 1→2→9 hides the lost direct edge 1→9. Only the supplied ingestion gap prevented a false assurance that every path crosses 2. A verified bypass still refuted the claim under incomplete coverage. Keep the coverage signal independent of traversal, revalidate proof references in G07 and test interruption boundaries in G11. This comparison measures neither agent quality nor production access control.

### G05 · Reject the packed adjacency candidate

The candidate kept two directions of packed 32-bit neighbors in SQLite and rewrote both affected groups per edge mutation. Its read p95 had to beat the fastest correct alternative by at least 20% on both million-edge profiles. Writer p95 could exceed indexed SQL by at most 10%. It missed both gates on each profile. See the [report](https://github.com/cercova-studios/sqlite-vec/issues/159/artifacts/4) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/159/artifacts/5).

| Million-edge workload | Best baseline read p95 | Packed read p95 | Indexed SQL write p95 | Packed write p95 |
| --- | ---: | ---: | ---: | ---: |
| Alternating 100-leaf hubs | 49.375 µs indexed SQL | 70.000 µs | 22.583 µs | 66.333 µs |
| Chain | 9.875 µs streaming | 9.417 µs | 18.500 µs | 34.083 µs |

Across all 32 profiles, 5,472 mixed reads matched the independent map. The study recorded 3,520 timed commits and eight interrupted candidate rebuilds. No stale answers, lost writes or busy errors were observed. CSR had the lowest read p95 in all four 10,000-edge profiles. At one million edges none of the four graphs fit the 16 MiB retained cache, so even short walks rebuilt adjacency. These two sizes do not establish a switching threshold.

Each read percentile pools 135 warm requests from the 0% and 1% write mixes. Each writer percentile uses 100 separate commits. The 20% mix is separate. These bounded neighborhoods span depths 1, 3 and 8, both directions and existence or full reach. They do not represent a single million-neighbor hub. Use indexed SQL and streaming as baselines for selective queries. Measure retained adjacency before assuming CSR reuse. Keep other storage designs unqualified.

## Ranking, references and resource limits

G06 and G11 used the G02 native extension. G07 tested an isolated SQLite policy. These studies ran on the same Apple M5 Pro host with synthetic data. Timing windows for G06 and G11 were separate.

### G06 · Ranking within an eligible graph

**Reject the tested dispatch rule.** All 7,200 strict calls returned the expected ordered IDs across uniform and clustered inputs. The fixed global top 100 followed by filtering produced a complete answer in only 878 of 1,600 held-out calls. It missed all four eligible IDs in both adversarial controls. Shortlist truncation alone caused approximation even though the underlying vector search was exhaustive. See the [report](https://github.com/cercova-studios/sqlite-vec/issues/160/artifacts/4) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/160/artifacts/5).

| Eligibility among 50,000 vectors | Observed held-out behavior | Decision |
| --- | --- | --- |
| 0.1% or 1% | Adaptive and graph-first used the same scalar SQL. At 0.1%, mean top-ten recall from the shortlist was 1.6% uniform and 6.0% clustered. | Keep eligibility ahead of the ranking cutoff. Do not infer a speedup from repeated timings of the same SQL. |
| 10% | Filtered flat p95 was 40.8%–45.6% slower than graph-first. | Retain graph-first as reference. |
| 100% | Skipping membership checks for the immutable full partition cut p95 by 86.3%–89.9%. | Requalify separately with a trusted guarantee of complete eligibility. A cardinality estimate is insufficient. |

Four of 16 groups improved by at least 15%, while six exceeded the allowed 10% regression. Each group used 50 held-out queries replayed on opposite generations. Repeated measurements on one host cannot define a universal threshold. The 128-dimensional vectors had bounded integer-valued float32 components. Recheck arbitrary near-ties and live writer visibility separately.

### G07 · Restart the investigation when its generation changes

Twenty investigations crossed thirteen events at two boundaries, after page one and before fetch. Each strategy ran 520 cases. A held transaction preserved the original data, but left a passive checkpoint backlog in 200 cases. Without checking the generation, the reader accepted all 280 changes, duplicated 20 IDs and skipped 40. A stale acceptance counts even if the returned bytes happen to match. See the [report](https://github.com/cercova-studios/sqlite-vec/issues/161/artifacts/4) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/161/artifacts/5).

The checked strategy accepted 80 unchanged or rolled-back continuations, discarded 240 stale answers and reconstructed each from the root on one retry. It refused 40 continuations without restore authority. The remaining 160 were denied, expired or replayed. No mixed-generation result escaped. Maximum WAL growth was 12,392 bytes for all three arms. The difference was checkpoint progress, not a measured reduction in file size.

The restore fixture switched files while reusing both the schema version and sequence. A host ledger supplied the distinguishing signal. If that ledger can roll back silently with the database, do not promise continuity. Keep single-snapshot composition available. The fixture used one-use server-side references and controlled alternating writes. It does not qualify arbitrary writers, crash recovery or client-supplied credentials.

### G11 · Keep each limit explicit

All 50 graphs completed the budget sweeps. The first unordered BFS LIMIT 1 still scanned every source edge, 5,481 in total. All 100 oversized 4 KiB and 64 KiB transfer trials returned complete error frames. The 400 synchronous cancellation injections met the 250 ms threshold for the measured interval. The largest phase p99 was 23.208 µs. This interval excludes time waiting for a cancellation poll, server scheduling and remote delivery. See the [report](https://github.com/cercova-studios/sqlite-vec/issues/166/artifacts/5) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/166/artifacts/6).

A 4,097-byte request transiently allocated 5,120 bytes. The native helper freed the allocation and rejected it. All 100 neighboring raw probes exceeded their allowance before rejection. The experimental power-of-two policy avoided this behavior here but sacrifices capacity and depends on allocator size classes. Keep physical memory bounds unavailable. Explicitly distinguish accepted payload, peak allocation, retained cache, VM work, temporary encoding and bytes sent.

## Compatibility and traversal results

### G09 · Keep the supported Cypher list explicit

The [compatibility replay](https://github.com/cercova-studios/sqlite-vec/issues/164/artifacts/6) matched all seven Graphify-Max templates and nine of twelve Local Context templates on synthetic inputs. Local Context can return the expected cosine ranking yet still fail during setup. The candidate rejected extension loading, vector index creation and full-text index creation before effects. Keep those operations outside the supported profile until their behavior is implemented and tested.

All 200 generated cases met expectations, including ten explicit exclusions. The G03 import preserved both parallel edges and a repeated self-loop. CLI and MCP each rejected three write-shaped requests without changing the database. See the [receipts](https://github.com/cercova-studios/sqlite-vec/issues/164/artifacts/7).

Only walks reused G02 Bind. Two exact-template catalogs can test expected behavior, but they leave shared compilation unproven. Before G08, run a matched Cypher comparator through the same binder as typed requests. Before G10, qualify the application SDK, procedures and transaction behavior on converted data. Keep the evaluation application sealed.

### G12 · Keep fixed traversal plans

The [held-out replay](https://github.com/cercova-studios/sqlite-vec/issues/181/artifacts/8) rejected the adaptive selector. All five arms matched the oracle across 1,620 paired requests. Streaming breadth-first search won the development comparison. On held-out graphs the adaptive rule took 85.35% longer than streaming. The paired 95% bootstrap interval ranged from 54.40% to 126.82% longer.

| Gate | Fixed comparison | Adaptive | Decision |
| --- | --- | --- | --- |
| Total read and scheduled insert time | 95.82 ms streaming | 177.59 ms | Missed 15% savings |
| First-touch read p95 | 0.538 ms streaming | 2.178 ms | Exceeded 10% allowance |
| Writer pair p95 | 0.207 ms indexed SQL | 0.330 ms | Exceeded 10% allowance |
| Process peak | 24.78 MiB streaming | 25.39 MiB | Within 10% |

The other five read regimes improved at p95. Dispatch and metadata checks cost 40.80 ms across the adaptive replay. First reads on chains accounted for 75.95 ms of the 81.78 ms total gap in this run. On the chain, the native cache retained 500,000 edges but declined 460,000. A single edge-count cutoff would miss that reversal. In a separate [allocation probe](https://github.com/cercova-studios/sqlite-vec/issues/181/artifacts/22), one million edges added 38.60–70.85 MB to peak SQLite allocation even though the cache retained zero bytes.

Keep fixed plans and the streaming comparison for this workload. Reproduce the first-touch outliers separately before attributing them to the selector. Longer reuse could change the outcome. These [measurements](https://github.com/cercova-studios/sqlite-vec/issues/181/artifacts/9) concern exact reach and existence on synthetic SQLite views. G06 addresses ranking separately. G11’s hard allocation limit remains open.

## Experiment register

| Study | Decision | Protocol |
| --- | --- | --- |
| [G01 · #155](https://github.com/cercova-studios/sqlite-vec/issues/155) | Define the Ladybug application compatibility target | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/155/artifacts/1) |
| [G02 · #156](https://github.com/cercova-studios/sqlite-vec/issues/156) | Check typed graph bindings against Ladybug and independent oracles | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/156/artifacts/1) |
| [G03 · #157](https://github.com/cercova-studios/sqlite-vec/issues/157) | Round-trip Ladybug data into canonical SQLite tables | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/157/artifacts/1) |
| [G04 · #158](https://github.com/cercova-studios/sqlite-vec/issues/158) | Test counterexamples and evidence under incomplete graph coverage | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/158/artifacts/1) |
| [G05 · #159](https://github.com/cercova-studios/sqlite-vec/issues/159) | Compare adjacency strategies under transactional graph churn | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/159/artifacts/1) |
| [G06 · #160](https://github.com/cercova-studios/sqlite-vec/issues/160) | Validate graph-constrained vector ranking and plan selection | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/160/artifacts/1) |
| [G07 · #161](https://github.com/cercova-studios/sqlite-vec/issues/161) | Test revision-bound evidence and continuation recovery | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/161/artifacts/1) |
| [G08 · #162](https://github.com/cercova-studios/sqlite-vec/issues/162) | Measure agent accuracy and cost with typed graph evidence | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/162/artifacts/1) |
| [G09 · #164](https://github.com/cercova-studios/sqlite-vec/issues/164) | Differentially test Cypher compilation and transactional writes | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/164/artifacts/1) |
| [G10 · #165](https://github.com/cercova-studios/sqlite-vec/issues/165) | Replay unchanged Ladybug applications after database conversion | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/165/artifacts/1) |
| [G11 · #166](https://github.com/cercova-studios/sqlite-vec/issues/166) | Enforce work, memory and output limits across composed plans | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/166/artifacts/1) |
| [G12 · #181](https://github.com/cercova-studios/sqlite-vec/issues/181) | Select indexed SQL, streaming or cached CSR for bounded traversal | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/181/artifacts/1) |

## Delivery sequence

### 1. Freeze the compatibility target and build the oracle

The SDK owner records calls, query shapes and failure behavior on original applications. Publish a release-specific feature matrix and reserve the independent application for final evaluation. Keep unavailable features in the denominator. If Python is a poor fit, revisit the first binding before implementing it.

In parallel, the semantics owner extends the existing graph fixtures. Capture inputs once and compare results as typed records. Use ordered rows only where order is promised. Compare bags elsewhere and validate tied paths against the set of legal answers. Resolve disagreements between the reference database and the independent oracle before optimizing.

**Exit with** a frozen application profile, required procedures, public development cases, hidden evaluation custody and an executable oracle that rejects deliberately wrong rewrites. G01 and G02 must identify the exact dialect under test.

### 2. Deliver one typed query through SQLite

Start inside the existing Rust engine under the [#127 consolidation plan](https://github.com/cercova-studios/sqlite-vec/issues/127). The following are proposed module responsibilities. Keep them together until independent consumers need a split.

| Responsibility | Proposed interface | Failure behavior |
| --- | --- | --- |
| Catalog | resolve(scope, schema, key) → typed identity | Reject invalid domains or stale mappings before execution |
| Binder | bind(request, catalog) → checked read plan | Reject ambiguity, unsupported semantics and untrusted identifiers |
| Planner | lower(plan, capabilities, budgets) → physical steps | Record why a faster path was ineligible |
| Runtime | execute(steps, transaction, meter) → typed row stream | Propagate interruption, busy and budget errors atomically |
| Evidence | project(rows, policy, view) → bounded response | Preserve a verified reference or report unavailable evidence |

First exercise a two-hop relationship query with an optional property, a direct shortcut and two parallel edges. Send a typed request through the engine, execute parameterized SQL and compare rows with G02. Add the equivalent Cypher query through the same binder when G09 starts. Inspect both the row bag and a separate distinct reach request. Use current native helpers only for plans meeting their precise preconditions.

**Exit with** the first public read journey, scope rejection tests, evidence for transaction visibility and G11 limit tests. Preserve existing CLI and MCP contracts. A failed bound disables the affected capability.

### 3. Qualify two independent delivery tracks

**Application track — G03 → G09 → G10**

1. Build an offline converter with a read-only source, fresh target, type ledger and independently checked manifest. Reject unsupported value domains before cutover.
2. Implement only the frozen profile first. Lower fixed bindings, optional patterns, projections and aggregates before recursive paths. Add schema and mutation support on application connections with explicit transaction tests. Qualify required vector and lexical procedures separately.
3. Implement package loading, prepared parameters, row conversion, error mapping, lifecycle and the integrations exercised by G01. Run original suites on clean installations. Publish an exclusions list and retain the original database.
4. After the first profile, repeat inventory and replay for each additional SDK, procedure family and release. Keep full dialect, direct file opening and ABI claims unverified until dedicated suites exist.

**Agent track — G04 + G07 + G11 → G08**

1. Add bounded discovery, identity resolution, relationship expansion and evidence fetch. Reuse citation validation from [#127](https://github.com/cercova-studios/sqlite-vec/issues/127). Preserve the byte and call accounting in [#152](https://github.com/cercova-studios/sqlite-vec/issues/152).
2. Implement one finite verification property with a counterexample and an explicit empty-domain check. Add revision-bound continuation and test stale, denied, unavailable and interrupted requests.
3. Join multiple operations in one transaction before adding cross-call state. If continuity fails G07, keep single-call evidence and report the limitation. Do not present the reduced surface as a passing full study.
4. Once G09 supplies the matched Cypher comparator, run the blinded G08 comparison. Separate backend effects, typed interface effects and compact view effects. Preserve both successful and unsupported conclusions.

**Exit independently.** G10 controls application compatibility claims. G08 controls the agent interface recommendation. Neither authorizes search-lab retirement or substitutes for [#143 outcome verification](https://github.com/cercova-studios/sqlite-vec/issues/143).

### 4. Optimize only equivalent plans

G05 rejected the tested packed index. Use G06 to constrain ranking. Keep G12’s streaming baseline for further traversal comparisons. Rerun both studies on integrated plans before changing defaults. Coordinate timing slots with [#140](https://github.com/cercova-studios/sqlite-vec/issues/140) and [#148](https://github.com/cercova-studios/sqlite-vec/issues/148). Reuse their writer-progress and restore controls where compatible. Do not import a pass across different revisions or workloads.

Prefer the indexed SQL baseline when optional indexes fail their cost gates. Keep approximate plans explicit. Re-run G02, G11 and both affected delivery suites on the integrated build before enabling a new default. A measured kernel win does not establish a faster investigation.

**Extension check.** Adding weighted paths should touch the path contract, eligibility rules, kernel and oracle while preserving existing reach results. Adding another SDK should reuse plan binding and transaction execution and change only driver conversion, packaging and conformance fixtures. Revisit the boundary if either change duplicates semantics across frontends.

### 5. Release, observe and withdraw

Publish the exact build, profile, supported matrix, conversion manifest format, limits, known divergences and rollback procedure. Run first on disposable copies. Compare scope, result identity, latency, bytes, memory, busy rates and cancellation outcomes against the frozen baseline. Fail closed on stale data, invalid evidence or scope divergence. Disable optional operators independently. Require explicit authorization for real migrations and reconcile post-cutover writes before switching back.

## Evidence and decisions

The thresholds in each attached protocol are proposed research gates, not measured results or service guarantees. Freeze the study manifest before scoring. Amend protocols with a new version and rationale before a new run. A failed control, missing comparison or unavailable holdout blocks the corresponding claim.

Attach redacted commands, manifests, receipts, counterexamples and reports to the issue. Map outcomes to the [integration evidence contract](Integration-Roadmap). Update [Reproducing experiments](Reproducing-Experiments) with the exact revision and result. Preserve negative results alongside successful ones. Reuse [#38](https://github.com/cercova-studios/sqlite-vec/issues/38) for typed planning rationale and [#12](https://github.com/cercova-studios/sqlite-vec/issues/12) for historical witness measurements.
