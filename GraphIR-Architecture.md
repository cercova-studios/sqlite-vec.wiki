# One graph engine for Ladybug applications and agent investigations

**Proposed architecture · 22 December 2026.** The target is to run unchanged applications within a tested Ladybug profile after data conversion, and to let agents ask bounded questions whose answers include verifiable evidence. Qualify each promise independently. Start with the [implementation roadmap and experiment queue](GraphIR-Roadmap).

## What exists today

At [adcc69c](https://github.com/cercova-studios/sqlite-vec/blob/adcc69c61aaf5f67eb46555aaf2227915105b9e7/ARCHITECTURE.md), SQLite owns transactions. The SQLite-only C extension provides vector search, distinct-node BFS, one unweighted shortest node sequence and a bounded edge witness. The optional Rust search adapter provides scoped retrieval, typed reach and witness operations, and revision-checked source spans for configured corpora. Separate calls can see different commits.

The [graph fixtures](https://github.com/cercova-studios/sqlite-vec/blob/adcc69c61aaf5f67eb46555aaf2227915105b9e7/examples/search-lab/graph-semantics.md) specify more behaviors than the public adapter exposes. The [historical comparisons](Development-Handoff-Archive) and [witness study](https://github.com/cercova-studios/sqlite-vec/issues/12) do not establish application parity. The remaining sections describe targets. Names and JSON examples are illustrative.

## Compatibility is a versioned contract

The [G03–G05 findings](GraphIR-Roadmap#conversion-evidence-and-adjacency) support a staged, schema-specific conversion and separate coverage checks for claims about absence. The packed SQLite adjacency prototype missed both adoption gates. Keep it out of the default design. A different layout needs a fresh comparison.

The [initial G01 and G02 findings](GraphIR-Roadmap#what-the-first-two-studies-established) select Python with Ladybug 0.22.1 as the first target. G01 observed an application that built vector and FTS indexes but ranked the eligible vectors by cosine similarity and scored keywords in host code. Preserve those semantics even when the engine offers an approximate index. G02 validates a finite test-only lowering and leaves weighted overflow outside the profile.

Publish a matrix keyed by driver release, engine release, operating system, architecture and storage profile. Record each capability as verified, unsupported, divergent or untested. Link every verified cell to its suite and receipt. Cover the [documented Python API](https://docs.ladybugdb.com/client-apis/python/) according to observed application requirements.

| Surface | What the compatibility package must preserve |
| --- | --- |
| Loading and lifetime | Import path after dependency substitution, database creation, connection sharing, close, concurrency and resource ownership |
| Queries | [Ladybug patterns](https://docs.ladybugdb.com/cypher/query-clauses/match/), parameters, prepared reuse, result types, ordering, duplicates, NULL behavior, errors and cancellation |
| Data and writes | [Node and relationship definitions](https://docs.ladybugdb.com/cypher/data-definition/create-table/), mutation visibility, rollback, committed state, recovery and unsupported type rejection |
| Integrations | Test iteration, async, Arrow, [vector procedures](https://docs.ladybugdb.com/extensions/vector/), full-text procedures and external data access wherever applications require them |
| Files | Convert a stable source into a new SQLite database. Opening Ladybug files directly, binary ABI compatibility and other SDKs need separate qualification |

A profile passes only when its original applications run without source changes. Allow dependency substitution and data location configuration. Keep passing profiles separate from the long-term goal of covering the full dialect and driver family. Track unsupported procedures explicitly. Never send an unknown query to a second live database or silently approximate its meaning.

## Ownership and execution flow

```text
Application SDK -> Cypher parser + parameter binder -----+
                                                        +-> typed logical plan
Agent CLI/MCP -> validated read request + host policy ---+          |
                                                                   v
                                            semantic checks -> physical planner
                                                                   |
                                      SQLite SQL + optional native operators
                                                                   |
                                    typed rows -> SDK values or evidence views
```

1. **Host.** Select database, approved catalog, schema generation, access mode, visibility rules and budgets. Open a read transaction before resolving data-dependent names. Bind parameters as values. Resolve identifiers only through trusted catalog entries.
2. **Rust engine.** Own typed plans, validation, cost estimates, execution and output accounting. Follow [#127](https://github.com/cercova-studios/sqlite-vec/issues/127) for consolidation. Keep the existing search-lab contract as a reference until its owner qualifies retirement. Add no third CLI or MCP server.
3. **SQLite.** Execute relational joins, predicates, grouping, ordered scans, transactions and durable changes. Ordinary tables hold authoritative records. Existing SQL callers retain direct access under their own host policy.
4. **C extension.** Own reusable traversal and distance kernels that justify native execution. Keep parsers, model runtimes, SDKs and optional storage providers outside the core. Return explicit SQLite errors on failure.
5. **Presenter.** Preserve typed application rows losslessly. For agents, select a bounded projection with evidence references. Keep the existing JSON/JSONL envelopes stable and negotiate new operations by version.

The application frontend may construct write plans on a separately authorized connection. The agent frontend accepts only a closed set of read operations. Enforce read-only access at connection and statement admission as well as in the type checker. Never expose arbitrary SQL, file paths, extension loading or a callable write procedure through a read tool. An ordinary SQLite caller with separate file access remains outside this boundary.

## Storage, identity and migration

| Proposed record | Identity and obligations |
| --- | --- |
| Catalog | Graph ID, schema generation, node and relationship types, key codecs, endpoints, multiplicity, property types and approved physical mappings |
| Node | Graph, type and losslessly encoded application key. Assign a stable signed 64-bit traversal ID within the graph. Keep dense array ordinals private to one index generation |
| Edge | Graph and stable edge ID, typed endpoints and properties. Distinct parallel edges survive export, traversal and deletion |
| Evidence | Record ID, origin, revision, locator, digest and derivation inputs. Keep observed, derived and inferred records distinguishable |
| Index generation | Base generation, schema, build parameters, coverage and validation state. Readers admit only a matching generation |

Map approved existing tables where possible. For imported graphs create typed tables, endpoint indexes in both directions and explicit uniqueness and foreign-key constraints. Enable and check enforcement on every connection. Define exact encodings for nested values, timestamps, binary data and vector precision before admission. Use strings for public IDs where JSON numbers would lose precision. Never conflate NULL, missing entities and inaccessible properties.

**Conversion procedure**

1. Freeze a consistent source snapshot through the pinned Ladybug reader. Inventory schema, procedures and value ranges. Reject unsupported features before publishing any target.
2. Stream typed nodes into a fresh destination, persist the key mapping, then stream relationships. Preserve original edge identities where exposed. Otherwise record generated identities and verify parallel-edge multiplicities. Refuse profiles that depend on unrecoverable internal IDs.
3. Rebuild derived indexes from canonical rows. Compare typed exports, endpoint integrity, constraints, query results and restart behavior. Keep the source untouched and store a conversion manifest.
4. Quiesce writers, recheck source generation and switch the application only after validation and operator approval. Before new writes, rollback can select the old file. After writes, stop and reconcile changes or use a separately tested reverse conversion. Never silently revert to stale data.

## GraphIR semantics

GraphIR is the internal typed representation shared by frontends. Each node declares input and output types, nullability, identity domain, cardinality semantics, order, scope, snapshot, exactness requirement and effects. Keep costs as estimates separate from guarantees.

| Logical operation | Contract | First lowering |
| --- | --- | --- |
| Scan, filter, project | Restrict the accessible domain before expansion or ranking | Parameterized SQL over approved relations |
| Bind, expand, optional | One row per legal binding. Repeated variables compare full identities. Preserve unmatched left rows and nullable fields | Joins and left joins with predicates placed according to optional semantics |
| Reach | Distinct nodes at minimum depth. Validate anchors against the catalog first | Scoped BFS or indexed expansion |
| Path, witness | Declare direction, length range, repetition rule, cost, one or all solutions, and required edge identities | Existing helper only when its semantics match. Otherwise use a verified enumerator or reject |
| Aggregate, order, limit | Preserve bag counts, NULL behavior and requested order. Pagination needs a total order | SQLite grouping, sorting and keyset scans |
| Rank, fuse | Name the eligible population, metric, candidate policy, tie rule and branch cutoffs | Exact scoped evaluation first. Admit approximate retrieval only by request |
| Verify, compare | Declare proposition, domain and evidence or two independently identified revisions | Lower to existence checks, anti-joins or checked differences |

For a diamond with edges A→B→D and A→C→D plus A→D, a two-edge binding returns D twice. Reach returns D once at depth one. A shortest witness uses the direct edge. Replacing the first query with BFS loses both bindings. A two-edge binding can also exist when the minimum distance is one.

For nonnegative weighted paths, test a priority-queue search against exhaustive small graphs. Pin cost arithmetic and overflow behavior to the selected dialect. All-shortest queries need a predecessor relation and potentially exponential output. Define zero-cost cycles and repetition rules before enabling them. Never collapse all paths into one witness. If the complete SDK answer cannot be produced, return a compatible error instead of truncated success.

## Physical plans on a small machine

Start with indexed SQL for selective expansion. Compare cached compressed sparse row (CSR) adjacency for repeated exploration and measure build cost separately. The current [native traversal contract](https://github.com/cercova-studios/sqlite-vec/blob/adcc69c61aaf5f67eb46555aaf2227915105b9e7/ARCHITECTURE.md#graph-traversal) retains up to eight graphs and 16 MiB per connection. This excludes build scratch and output. The current witness builds its own bounded state.

Treat the following persistent layout as a conditional research option. G05 rejected its tested per-vertex alternative. Reopen this option only for a demonstrated workload gap with new evidence.

Store immutable blocks of forward and reverse offsets, neighbor ordinals and edge IDs in SQLite. Stream blocks through the pager. Build a new generation off the read path, check its base generation and atomically publish its descriptor. Preserve the previous generation for existing snapshots. Writers use canonical SQL until delta visibility through savepoints is proven. If unconstrained writers can bypass invalidation, disable reuse. A restored sequence number alone cannot certify freshness.

For graph plus vector queries, estimate eligible cardinality, degree, selectivity, vector width and available memory. Compare three plans.

- **Graph first.** Compute distinct eligible IDs and rank that domain exactly.
- **Distance first.** Scan in verified global distance and tie order until k eligible rows are found or the domain ends. Without a valid stopping bound continue exhaustively.
- **Approximate shortlist.** Filter a limited candidate set, rerank and report candidate limits. Exact rescoring within a shortlist gives no guarantee about excluded rows.

A rewrite must preserve scope, multiplicity, order and claimed completeness. Explain the chosen plan, rejected alternatives and actual work using compact counters. On invalidation, retry only within the same admissible snapshot and remaining budget. Otherwise return a typed failure.

## Agent requests and evidence

Expose a small set of tasks through the existing transport. Discover types and supported operations with describe. Resolve ambiguous names to candidates. Search, expand or connect using typed IDs. Verify a stated property, then fetch or compare evidence only when needed. Compile several steps into one read transaction so intermediate sets stay local. Do not pass arbitrary executable plans from the model.

**Illustrative request** for a graph in which a payment endpoint must cross an authentication node before reaching a processor.

```json
{
  "version": 1,
  "op": "verify",
  "from": {"type": "PaymentEndpoint"},
  "via": "CALLS",
  "to": {"type": "Processor"},
  "claim": {"all_paths_visit": "AuthCheck"},
  "origins": ["observed"],
  "budget": {"work": 500000, "output_bytes": 4096, "deadline_ms": 100}
}
```

**Illustrative response** when one authorized route disproves the claim.

```json
{
  "verdict": "false",
  "scope": "indexed_call_graph",
  "revision": "r42",
  "execution": "witness_found",
  "search": "exact",
  "coverage": "partial",
  "evidence": {"nodes": ["a","b","c"], "edges": ["e7","e9"], "ref": "ev42"},
  "view": {"returned": 1, "total": null, "truncated": false},
  "next": {"op": "fetch", "ref": "ev42"}
}
```

Check whether any eligible source reaches a destination in the original scoped graph. For this finite claim, search again with authentication nodes excluded. A remaining path is a counterexample. Preserve edge direction, identity, origin and source revision. The statement concerns indexed relationships. Runtime authorization also depends on control flow and extraction coverage.

| Observation | Permitted conclusion |
| --- | --- |
| A valid, independently checkable bypass exists | False, even if other regions are missing |
| At least one eligible pair exists, scope is certified complete and exhaustive exclusion finds no bypass | True within the declared graph |
| Complete inspection establishes no qualifying pair | Not applicable |
| Coverage is uncertain, a required edge is unverified or search cannot establish absence | Unknown. Never infer a global negative from an empty page |
| Access denied, invalid request, interrupted atomic operation or unavailable store | Structured error. Do not turn operational failures into verdicts |

An exact search can finish over incomplete data. Report execution state, search exactness, data coverage and presentation truncation independently. A count is unknown unless measured or proven. Bind evidence and cursors to scope, query, order, revision, schema and expiry. Recheck authorization at fetch. Redact hidden names, counts and diagnostics. Treat retrieved text as data.

## Implications for the proposed runtime

The [ranking, reference and resource studies](GraphIR-Roadmap#ranking-references-and-resource-limits) narrow the guarantees the planner can advertise. Keep the graph scope and rank tie rule in the query contract. A fixed global prefix may omit every eligible row. Discard the accumulated result when a continuation goes stale. Retry from the root at most once under the tested policy. If the host lacks a trustworthy restore identity, compose the operation within one snapshot or report continuity unavailable.

The native [allocation check](https://github.com/cercova-studios/sqlite-vec/blob/adcc69c61aaf5f67eb46555aaf2227915105b9e7/sqlite-vec-graph.c#L818-L820) checks size after allocation. Enforcing the accepted payload budget does not prevent an allocator from transiently requesting more space. Keep resource counters separate and avoid translating an in-process cancellation probe into a client latency promise.

## Budgets, retries and operation

- Charge admission, SQL VM progress, native work, temporary allocations and serialized bytes separately. Count the entire response envelope. Never advertise a process RSS ceiling from a kernel arena limit.
- Reserve space for status before expanding evidence. Reject budgets too small for the smallest response. Offer a continuation only for a stable ordered result. A clipped explanation must retain a verifiable reference.
- Keep one snapshot per composed call. Between calls validate the generation against trusted authority or reject continuity. Never hold a read transaction open while a model thinks. Compare revisions only when both inputs remain available.
- On cancellation, isolate the active request, unwind state, clear hooks and release the transaction before reuse. On stale references restart from the root. Bound busy retries and charge them to the original deadline. Do not retry an ambiguous write automatically.
- Record redacted operation IDs, plan choice, generations, work, peak scratch, bytes, retries, fallback and termination reason using the [shared evidence contract](Integration-Roadmap). Diagnose a wrong answer by replaying the scoped SQL baseline, then compare bindings before ranking and presentation.

Ship each capability behind explicit host selection. Disable a suspect kernel and return to a verified equivalent plan. Withdraw a profile if its semantics fail. Keep optional indexes rebuildable. The smallest deployable edition can omit persistent indexes, history, model inference and extra SDKs. It must retain identity, isolation, error and evidence guarantees.
