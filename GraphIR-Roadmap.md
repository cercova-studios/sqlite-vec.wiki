# Implementing GraphIR and testing Ladybug compatibility

**Eleven studies completed.** The [joint candidate](#integrated-development-results) includes the five-arm harness, index procedures and an installed Python wheel. The unchanged applications failed #194. The fresh Qwen4 rehearsal leaves #189 open. G08 and G10 remain sealed. See the [architecture](GraphIR-Architecture) and [reproduction notes](Reproducing-Experiments#graphir-and-ladybug-compatibility).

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

## G13 agent interface pilot

[**G13**](https://github.com/cercova-studios/sqlite-vec/issues/195/artifacts/12) favors testing two tools first on fresh tasks. Keep the public interface provisional. Compact signatures produced zero supported answers in 98 attempts. With JSON examples, query plus fetch scored 9/18 against 7/18 for four and 7/18 for six tools. Include evidence inline and validate that it supports the specific claim. Neither recovery comparison reached its intended error.

| Local Qwen3.5-4B with examples | Correct first operation | Supported answers | Tokens per supported answer |
| --- | --- | --- | --- |
| query, fetch | 14/18 | 9/18 | 2,603 |
| find, explore, verify, fetch | 15/18 | 7/18 | 3,407 |
| find, neighbors, path, impact, verify, fetch | 10/18 | 7/18 | 3,327 |

All mappings described six operations. This small textual JSON pilot changed argument syntax as well as grouping. The two-tool mapping met the provisional cost and success rule on reused tasks. Four tools made fewer invalid calls. Expanded four-tool results matched the two-tool success count at higher cost. Replacing inline evidence with handles dropped four-tool success from 7 to 1. Do not force a fetch for routine evidence. Test enrichment only when it supports the requested decision.

**Regression for #188 and #189.** In partial1 the verifier returned unknown on incomplete coverage. A later path [5,6,7] led to an incorrect universal claim citing that valid path. Bind evidence to the proposition it actually proves. Test that an individual path cannot establish necessity. Distinguish unfetched handles, wrong claims, fabricated IDs and missing final answers. Inject ambiguous and stale responses directly during replication. See [the full comparison and traces](https://github.com/cercova-studios/sqlite-vec/issues/195/artifacts/13).

**Implementation order.** The implementation starts with [#185](https://github.com/cercova-studios/sqlite-vec/issues/185) on the shared engine. [#186](https://github.com/cercova-studios/sqlite-vec/issues/186) normalizes equivalent operations and [#187](https://github.com/cercova-studios/sqlite-vec/issues/187) owns recoverable errors. [#188](https://github.com/cercova-studios/sqlite-vec/issues/188) implements [evidence and recovery](GraphIR-Architecture#agent-decisions-and-recovery) with one internal operation set. [#189](https://github.com/cercova-studios/sqlite-vec/issues/189) replicates tool selection on fresh public cases before committing a single typed interface to G08. Keep G10 independent.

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
| [G13 · #195](https://github.com/cercova-studios/sqlite-vec/issues/195) | Compare tool grouping, context, evidence and recovery on development tasks | [Plan](https://github.com/cercova-studios/sqlite-vec/issues/195/artifacts/1) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/195/artifacts/12) |

## Implementation queue

Start with [the integrated architecture](GraphIR-Architecture#integrated-implementation). These are implementation tickets. The two evaluation issues retain the frozen protocols and own the decisions. Closing a ticket means its public controls passed. It says nothing about performance on unseen tasks or applications.

### Scoped read handoff

**#185 is implemented on an isolated branch and awaits integration.** [Patch](https://github.com/cercova-studios/sqlite-vec/issues/185/artifacts/1) · [Reproduction and findings](https://github.com/cercova-studios/sqlite-vec/issues/185/artifacts/2). The downloaded patch reproduced the exact Git tree of candidate `58aef30` on [PR #182](https://github.com/cercova-studios/sqlite-vec/pull/182) head `4e2e659`. The [joint candidate](#integrated-development-results) now uses the merged #182 base.

The core and server baseline passed 39 tests. The candidate passed 46, including six new integration tests and a runnable example. Direct enumeration matched both operations on 512 directed three-node graphs × three anchors. Separate tests preserved parallel edges, rejected hidden intermediaries and confirmed read-your-writes, WAL reader isolation, savepoint rollback and fresh reads after commit. A renamed property escaped the initial generation check. The candidate now validates the table layout independently.

### Read integration handoff

**#186 and #187 passed local integration on #185.** Apply all three patches together on `58aef30`. [Compiler](https://github.com/cercova-studios/sqlite-vec/issues/186/artifacts/1) · [Shared operations and contracts](https://github.com/cercova-studios/sqlite-vec/issues/186/artifacts/2) · [Runtime and transports](https://github.com/cercova-studios/sqlite-vec/issues/187/artifacts/1). Downloaded artifacts reconstructed the exact Git tree of `442793f`. The [architecture](GraphIR-Architecture#integrated-read-candidate) explains the two execution paths. The candidate has not merged. [Compiler replay](https://github.com/cercova-studios/sqlite-vec/issues/186/artifacts/5) · [Runtime and wire checks](https://github.com/cercova-studios/sqlite-vec/issues/187/artifacts/3).

| Check | Result and boundary |
| --- | --- |
| Core and server | 61 passed, up from 46. The integration commit also passed the workspace hook. |
| G02 | 1,221 binding bags and 2,568 shortest distances matched independent checks on 111 graphs. Costs and multi-label identity remain outside this profile. |
| G09 | 110 reads matched Ladybug 0.22.1. The mixed walk and six application projections matched frozen expectations. DISTINCT score now works. This replay excludes driver lifecycle and application writes. |
| CLI and MCP | Both emitted exact 4 KiB and 64 KiB frames and returned a limit error one byte below. The graph and all three files were unchanged. Recovery used the original per-request allowances. |
| Cancellation | An active hook interrupted rollback during development. Removing hooks before the final rollback check fixed the failure. Queued, active and late cancellation tests passed. |

### Evidence and application handoff

**#188 and #190 passed local integration together.** Apply the following four patches on `442793f`. Downloaded copies reproduced the exact Git tree of `56e920f`. Both issues remain open for review. [Architecture](GraphIR-Architecture#evidence-and-application-candidate) · [Evidence checks](https://github.com/cercova-studios/sqlite-vec/issues/188/artifacts/7) · [Application checks](https://github.com/cercova-studios/sqlite-vec/issues/190/artifacts/8).

[Evidence](https://github.com/cercova-studios/sqlite-vec/issues/188/artifacts/1) · [Shared contracts](https://github.com/cercova-studios/sqlite-vec/issues/188/artifacts/2) · [Application session](https://github.com/cercova-studios/sqlite-vec/issues/190/artifacts/1) · [Application tests](https://github.com/cercova-studios/sqlite-vec/issues/190/artifacts/2)

| Check | Result and boundary |
| --- | --- |
| Read regressions | 76 core and server tests passed. All 3,906 read comparisons still matched. Both transports enforced the 4 KiB and 64 KiB frame boundaries. |
| #188 evidence | Across 48 G04 combinations, both transports matched 12 false, five true, 26 unknown, two not applicable and three unavailable targets. A valid route alone could not prove necessity in partial1. |
| #188 continuity | 520 G07 host checks matched. The guard discarded 240 stale batches, released 80 current batches and refused 200 others. The host supplied restore identity, paging and restart execution. |
| #190 application | 130 G09 cases and a combined application sequence passed against Ladybug 0.22.1. Six independent exports checked 22 persisted rows. Cancellation used a different long query. A veto exercised uncertain commit handling. |
| #190 isolation | Each read transport rejected 25 effect requests. Logical state and file hashes stayed unchanged. |

### Integrated development results

**Path routing and cost follow-up at `2ee20c4`.** Paired public Qwen4 attempts reduced path calls with via from 42 to 2 and token use from 634,493 to 383,667. Supported answers scored 11/90 for current recovery and 16/90 for bounded routing. There were 11 wins, six losses and 73 ties. Malformed endings grew from 14 to 27, and unsupported negative claims grew from seven to 13. Keep the variant provisional and #162 sealed. All 180 transcripts replayed. [Routing and token-cost report](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/31).

**Local Context integration.** Applying the verified patch to `77c42fe` reconstructs the tested source tree. It passed all 13 library tests on each driver. A disposable rebuild passed the five preservation and rejection controls and reopened equal results. The public G09 v2 gate passed 200/200. Keep #165 sealed pending adoption. [Verified patch](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/24) · [Recovery instructions](Reproducing-Experiments#recover-the-tested-local-context-checkout) · [Verification receipt](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/25).

**Recovery follow-up at `90622e3`.** Bounded recovery raised supported answers from 6/90 to 16/90 in paired public Qwen4 runs with the same four-read cap. Token use rose 2.45× and truncations rose from three to 15. Neither arm repaired ambiguity or stale evidence. All 180 transcripts replayed. The paired comparison bundles mixed-prose tolerance and invalid-route repair. Of 48 invalid calls, 34 supplied a via argument to path, which the current schema expects on verify. Keep #162 sealed. [Tool recovery report](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/27).

**SDK follow-up at `90622e3`.** Graphify-Max passed both unchanged tests with the trusted CSV grant. Local Context passed its selected test and reopened the same search and link results with the pinned application integration. Its unchanged test still refused the version, and replacing the file alone still failed the checksum. The integration rejected tampered input, preserved post-rebuild writes against a second rebuild, and rejected an intentionally reselected source generation. `g09-v2` passed 200/200 including exact names. The ten DISTINCT projections now require correct typed results. Historical `g09-v1` remains 190/200. Keep #165 sealed pending application adoption. [Local Context and DISTINCT report](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/23).

**Compatibility follow-up at `bb1bba3`.** Graphify-Max passed 2/2 unchanged tests with a trusted CSV directory grant. Local Context's unchanged test still rejects the driver version. Its reader rejects a converted file under an original checksum. A scratch application integration admitted the explicit driver profile, rebuilt from verified prepared data and published a generation with accurate provenance. Its selected test and reopened reads passed. The clean install matched 19 query shapes. All 200 generated cases matched Ladybug outcomes and names, including the interrupt cases. The historical refusal score remains 190/200 because both drivers support the ten DISTINCT cases. Keep #165 sealed pending application-owner integration and a versioned qualification policy. [Application compatibility report](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/15).

**Agent contract follow-up at `bb1bba3`.** One-call and four-call limits scored 6/90 and 8/90 semantic support on paired public Qwen4 attempts. Required-operation support was 3/90 and 4/90. Batch execution used 9.7% more tokens and dispatched 12 multi-read turns. Both arms had 40 malformed responses and 14 invalid routes. Both failed all 15 ambiguity recoveries. All 180 transcripts replayed on the integrated binary. The next public test should evaluate handling of prose with calls and invalid-route recovery. #162 remains sealed. [Batch and evidence comparison](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/23).

**Revision scope.** [PR #201](https://github.com/cercova-studios/sqlite-vec/pull/201) landed at `89ffac9` during this work. The frozen candidate shares base `40a0e82` and excludes `631249e` changes to application sessions, binding and evidence. Reconcile those changes and rerun the public checks before attributing these results to main.

**Latest local harness `1736be5` tests product source `b4d01e8`.** [SDK qualification](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/9) · [Qwen4 comparison](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/19).

The earlier product candidate includes converter `a893048`. [Conversion report](https://github.com/cercova-studios/sqlite-vec/issues/192/artifacts/7) · [Agent comparison](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/15). [PR #182](https://github.com/cercova-studios/sqlite-vec/pull/182) landed on main at `439b955`. Local merge `40a0e82` reconciled the earlier work with the landed citation and MCP changes. The initial three patches reproduce `54b1af0`. Two conversion patches and the public agent harness reproduce the earlier product tree. [Architecture](GraphIR-Architecture#integrated-application-and-evaluation-candidate) · [Agent rehearsal](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/12) · [Index replay](https://github.com/cercova-studios/sqlite-vec/issues/191/artifacts/7) · [Installed wheel](https://github.com/cercova-studios/sqlite-vec/issues/193/artifacts/4).

[Evaluation patch](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/1) · [Shared Rust and procedure patch](https://github.com/cercova-studios/sqlite-vec/issues/191/artifacts/1) · [Python patch](https://github.com/cercova-studios/sqlite-vec/issues/193/artifacts/1)

The following table records the earlier `54b1af0` baseline. The two follow-ups below supersede its agent and conversion decisions.

| Workstream | What passed | Remaining decision |
| --- | --- | --- |
| Integration | 83 core and server tests, 148 overlapping workspace hook tests and 3,906 existing read comparisons | Review the graph and compiler dependency cycle before merging. No hosted CI result yet. |
| #189 scripted checks | Five prompts × five arms × three orders gave 75/75 supported answers. The grader rejected 11 injected failures. Across 21 paired reads expanded output added 702 bytes. | Scripted JSON medians were 1,351 tokens for each Cypher arm, 1,335 for document retrieval, 1,481 compact and 1,535 expanded. The small synthetic graph cannot establish an agent advantage. |
| #189 native tools | Two compact tools used 11,731 tokens across six attempts, four used 18,605, six used 19,744 and two expanded used 11,839. | Each configuration produced 2/6 supported answers. None of eight triggered recovery attempts produced a valid final answer. No default selected. |
| #191 procedures | All 19 shapes, 32 calls and 22 reopened rows matched. In both 50,000-row controls the global top 100 missed every eligible row. Scoped cosine returned all four in tie order. | #192 subsequently verified the rebuilt indexes on the development fixtures. General extension procedures remain outside this profile. |
| #193 wheel | 12 candidate checks passed on macOS arm64 CPython 3.14.6. The separate original driver passed five shared checks. All 35 result sets matched names, types and values after correcting COPY summaries and numeric metadata. | Host registration supplied trusted CSV data and LOAD aliases. #194 must measure remaining application changes on unchanged development suites. |

**#192 conversion.** Four disposable sources passed 23 paired query checks and five direct SQLite comparisons. The latter cover raw vectors and cross-label HAS_CHUNK. Six CLI tests passed. The first verifier missed orphan properties, unknown labels and undeclared scores. All three now block publication. Process death left a complete generation selected. A committed target WAL blocked stale fallback even when the database file hash had not changed.

**#189 refinement.** On six new public questions in three shuffled orders, compact two-tool reads reached the right evidence on the first model call in all 18 attempts per format. A typed answer function with a result-bound citation produced 12/18 supported answers against 3/18 with ordinal JSON. It used 39,792 tokens against 111,405 and avoided 21 extra fetches. It repaired stale evidence 3/3, ambiguity 0/3. The six failures included prose before the answer call. Expanded two-tool reads scored 12/18 against 6/18. The same change reduced support for four tools from 9 to 6 and six tools from 6 to 3, each out of 18.

A separate 36-attempt follow-up asked both compact two-tool formats to omit prose. Typed answers scored 9/18 and ordinal JSON scored 9/18. Neither format recovered ambiguity. The typed variant gained lookup and stale recovery but lost the no-route and incomplete-coverage questions relative to ordinal JSON. This was an exploratory prompt change on the same questions.

**#194 failed the unchanged application gate.** Ladybug passed three selected tests. The candidate failed all three with no added skips. Graphify-Max failed path-based COPY. Its converted read preserved 1,000 node and 2,000 edge records, but changed unordered row sequences and left SQLite sidecars. Local Context refused the driver version at setup and rejected the converted file checksum on reopen.

With host registration, all 19 query shapes matched. Of 200 generated cases, 190 matched normalized outcomes, 170 also matched column names and 180 met the separate frozen G09 expectations. Ten interruption queries failed to parse. Twenty walk headers differed. Ten DISTINCT queries now succeed despite a required refusal. Skip and parallel-edge mutations were detected. Returning to the original worked before writes and was blocked after divergence.

**#189 fresh comparison.** The installed Qwen4-35B-A3B 4-bit model produced **7/90 strictly supported answers** across six fresh public questions, five configurations and three shuffled orders. Compact typed answers with result-bound citations scored 4/18. Expanded typed answers with those citations scored 3/18. JSON with either citation format and typed answers with ordinal citations each scored 0/18. These repeated questions do not establish a general advantage or replicate the earlier Qwen3.5 result.

A separate instruction to issue one function at a time produced 9/90. Multiple-call rejections rose from 31 to 34. Neither run repaired ambiguity. The primary scorer also rejected six valid bypass paths because it required a verify result. Preserve those failures and distinguish protocol compliance from the logical force of a counterexample.

**Earlier #189 proposal.** Test an explicit single-call contract with a runtime that enforces it. Separately grade whether evidence proves a claim and whether the model followed the required operation. A checked bypass disproves necessity. A path through the node cannot establish necessity. Keep the historical strict scores, require a fresh public test and retain the independent blind rehearsal gate before #162.

### Dependency map

| Issue and responsible team | Requires | Evidence needed to merge |
| --- | --- | --- |
| [#185](https://github.com/cercova-studios/sqlite-vec/issues/185) · Engine and catalog | Agreed #182 base | One scoped snapshot and two edge-distinct bindings on both sources |
| [#186](https://github.com/cercova-studios/sqlite-vec/issues/186) · Compiler | #185 | Equivalent Cypher and typed plans with matching rows and errors |
| [#187](https://github.com/cercova-studios/sqlite-vec/issues/187) · Runtime and transport | #185 | No mutation through reads, complete frames and clean cancellation |
| [#188](https://github.com/cercova-studios/sqlite-vec/issues/188) · Agent interface | #186, #187 | Citable counterexamples, unknown outcomes, ambiguity and stale recovery across both transports |
| [#189](https://github.com/cercova-studios/sqlite-vec/issues/189) · Agent evaluation | #188 | Fresh schema comparison, five-arm rehearsal, independent grading controls and cumulative budget receipts |
| [#190](https://github.com/cercova-studios/sqlite-vec/issues/190) · Application compiler | #186, #187 | Application-only schema, COPY, writes and transaction replay |
| [#191](https://github.com/cercova-studios/sqlite-vec/issues/191) · Application procedures | #190 | Observable LOAD, vector and FTS behavior with scoped exact ranking |
| [#192](https://github.com/cercova-studios/sqlite-vec/issues/192) · Storage and migration | #190, #191 | Verified conversion, interrupted publication and rollback rehearsal |
| [#193](https://github.com/cercova-studios/sqlite-vec/issues/193) · Python SDK and packaging | #190 | Installable Python profile over the same engine and driver controls |
| [#194](https://github.com/cercova-studios/sqlite-vec/issues/194) · SDK verification | #191, #192, #193 | Two unchanged development applications and a sealed evaluation handoff |

Before retrying #194, resolve trusted CSV access, driver version checks, application-owned checksums, walk column names and interruption coverage. Record a separate decision on DISTINCT without changing historical expectations. Preserve the failed application tests.

### Shared qualification

1. **Exercise a public read.** Compare scoped table and graph-document answers on the common domain. Preserve the original traversal and witness contracts. Include a shortcut, parallel edges, a denied intermediary, an absent anchor and an isolated anchor. A deliberately substituted BFS must fail the binding check.
2. **Prove both frontends use the same semantics.** Compare normalized plans, typed bags and ordered pages against pinned Ladybug and independent fixtures. Vary spelling, names and bound values beyond G09 templates. Compare failures and effects as well as rows. Require a failing control for ignored scope, duplicate loss and an invalid reference.
3. **Protect the boundary.** Test complete CLI and MCP frames at adjacent limits, stale generations, cancellation and reuse. Collect work, temporary and retained bytes separately. Reject an unachievable budget explicitly. Preserve G11's restriction on physical allocation promises.
4. **Pin each candidate.** Record base and candidate commits, dependency locks, binaries, fixtures, supported capabilities, flags and exclusions. Requalify affected checks after merges. Record the first failing request and the recovery result. Use the [integration evidence contract](Integration-Roadmap) and reserve performance timing with [#143](https://github.com/cercova-studios/sqlite-vec/issues/143).

### Ready to run G08

[Agent evaluation #162](https://github.com/cercova-studios/sqlite-vec/issues/162) starts after #189 demonstrates a complete unscored dry run. The evaluation owner must independently freeze 60 fresh tasks, 12 each for lookup, multi-hop, counterexample, missing data and stale evidence. Exclude [#143](https://github.com/cercova-studios/sqlite-vec/issues/143) reserves. Keep task authorship and blind grading separate from implementation.

| Comparison | What it checks |
| --- | --- |
| Ladybug Cypher vs compatible Cypher | Backend behavior on the shared grammar and eligible graph |
| Compatible Cypher vs expanded typed reads | Effect of typed operations on the same engine |
| Expanded vs compact typed reads | Presentation cost with the same checked result |
| Frozen retrieval tools vs typed reads | Value over the current workflow on comparable tasks |

Freeze the capability matrix, model authorization, local build, tokenizer, prompts, tool descriptions, decoding and order. Five arms × 60 tasks × three paired seeds gives 900 scheduled attempts. Record applicability before scoring. Count every failure, page, retry, schema token and citation check. Enforce 12 calls, 32k model tokens, 65,536 bytes per response and 180 seconds per attempt. Apply the protocol's separate case and resource limits.

Promote only with no unsupported definitive negatives on incomplete tasks, no citation or scope violations, supported success at least as high as every applicable baseline, and at least 20% lower median tokens than compatible Cypher. The task-clustered 95% paired interval must exclude zero savings. Keep views opt-in on failure. Report time to first evidence, total time, abstentions and error counts. G08 does not decide search-lab retirement.

### Ready to run G10?

**No.** The unchanged application and generated-case gates failed in [the public rehearsal](#integrated-development-results). Keep the third application sealed.

[Application evaluation #165](https://github.com/cercova-studios/sqlite-vec/issues/165) starts after #194 supplies one pinned wheel, converter, profile and independently checked exports. Use the two development applications for implementation. Preserve independent custody of the third application until the candidate and pass criteria are frozen. Keep missing capabilities and failed trials visible.

1. **Rehearse on copies.** Verify all 19 development shapes, including the three setup gaps, and the 200 generated expectations through public APIs. The generated exclusions must still fail explicitly. Compare new and converted databases, persisted records, index behavior, error classes, restart and recovery. Verify the original remains usable before accepting writes. After divergence require reconciliation or verified reverse migration.
2. **Freeze before opening the holdout.** Record platform, source and package hashes, startup flags, original assertions, expected exports, declared async and Arrow coverage, filesystem behavior and recovery steps. Use separate environments. Permit only dependency substitution and data location configuration.
3. **Run independently.** Compare all three unchanged suites across three clean installs per supported platform. Capture skips, unsupported calls, cold start, peak memory, p95, file growth and final typed state. Use at least 100 measurements per reported p95 stratum. Require zero source edits, no extra skips, every required test passing and equivalent durable effects. A failed holdout blocks broad replacement. Publish per-application exclusions.

If either study is blocked, preserve the other track's independent results. Keep the candidate opt-in. No evaluation authorizes migrations of real data or post-write fallback to a stale file.

## Optimize only equivalent plans

G05 rejected the tested packed index. Use G06 to constrain ranking. Keep G12’s streaming baseline for further traversal comparisons. Rerun both studies on integrated plans before changing defaults. Coordinate timing slots with [#140](https://github.com/cercova-studios/sqlite-vec/issues/140) and [#148](https://github.com/cercova-studios/sqlite-vec/issues/148). Reuse their writer-progress and restore controls where compatible. Do not import a pass across different revisions or workloads.

Prefer the indexed SQL baseline when optional indexes fail their cost gates. Keep approximate plans explicit. Re-run G02, G11 and both affected delivery suites on the integrated build before enabling a new default. A measured kernel win does not establish a faster investigation.

**Extension check.** Adding weighted paths should touch the path contract, eligibility rules, kernel and oracle while preserving existing reach results. Adding another SDK should reuse plan binding and transaction execution and change only driver conversion, packaging and conformance fixtures. Revisit the boundary if either change duplicates semantics across frontends.

## Release, observe and withdraw

Publish the exact build, profile, supported matrix, conversion manifest format, limits, known divergences and rollback procedure. Run first on disposable copies. Compare scope, result identity, latency, bytes, memory, busy rates and cancellation outcomes against the frozen baseline. Fail closed on stale data, invalid evidence or scope divergence. Disable optional operators independently. Require explicit authorization for real migrations and reconcile post-cutover writes before switching back.

## Evidence and decisions

The thresholds in each attached protocol are proposed research gates, not measured results or service guarantees. Freeze the study manifest before scoring. Amend protocols with a new version and rationale before a new run. A failed control, missing comparison or unavailable holdout blocks the corresponding claim.

Attach redacted commands, manifests, receipts, counterexamples and reports to the issue. Map outcomes to the [integration evidence contract](Integration-Roadmap). Update [Reproducing experiments](Reproducing-Experiments) with the exact revision and result. Preserve negative results alongside successful ones. Reuse [#38](https://github.com/cercova-studios/sqlite-vec/issues/38) for typed planning rationale and [#12](https://github.com/cercova-studios/sqlite-vec/issues/12) for historical witness measurements.
