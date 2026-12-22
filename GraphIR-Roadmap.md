# Implementing GraphIR and testing Ladybug compatibility

**Proposed sequence · 22 December 2026.** Start with [the application inventory](https://github.com/cercova-studios/sqlite-vec/issues/155) and [the graph semantics oracle](https://github.com/cercova-studios/sqlite-vec/issues/156). All eleven studies were unrun at publication. Check the issues for current status. Read the [architecture](GraphIR-Architecture) for the proposed contracts.

The existing G0 fixtures, G1 reach and G2 witness describe implementation history. The two-digit study IDs below identify experiments. Their numbers do not prescribe execution order. Owner names describe component responsibilities. Claim an issue before starting work.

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

G05 and G06 can start after G02 on isolated fixtures. Coordinate timing slots with [#140](https://github.com/cercova-studios/sqlite-vec/issues/140) and [#148](https://github.com/cercova-studios/sqlite-vec/issues/148). Reuse their writer-progress and restore controls where compatible. Do not import a pass across different revisions or workloads.

Prefer the indexed SQL baseline when optional indexes fail their cost gates. Keep approximate plans explicit. Re-run G02, G11 and both affected delivery suites on the integrated build before enabling a new default. A measured kernel win does not establish a faster investigation.

**Extension check.** Adding weighted paths should touch the path contract, eligibility rules, kernel and oracle while preserving existing reach results. Adding another SDK should reuse plan binding and transaction execution and change only driver conversion, packaging and conformance fixtures. Revisit the boundary if either change duplicates semantics across frontends.

### 5. Release, observe and withdraw

Publish the exact build, profile, supported matrix, conversion manifest format, limits, known divergences and rollback procedure. Run first on disposable copies. Compare scope, result identity, latency, bytes, memory, busy rates and cancellation outcomes against the frozen baseline. Fail closed on stale data, invalid evidence or scope divergence. Disable optional operators independently. Require explicit authorization for real migrations and reconcile post-cutover writes before switching back.

## Evidence and decisions

The thresholds in each attached protocol are proposed research gates, not measured results or service guarantees. Freeze the study manifest before scoring. Amend protocols with a new version and rationale before a new run. A failed control, missing comparison or unavailable holdout blocks the corresponding claim.

Attach redacted commands, manifests, receipts, counterexamples and reports to the issue. Map outcomes to the [integration evidence contract](Integration-Roadmap). Update [Reproducing experiments](Reproducing-Experiments) with the exact revision and result. Preserve negative results alongside successful ones. Reuse [#38](https://github.com/cercova-studios/sqlite-vec/issues/38) for typed planning rationale and [#12](https://github.com/cercova-studios/sqlite-vec/issues/12) for historical witness measurements.
