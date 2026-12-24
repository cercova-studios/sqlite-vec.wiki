# One graph engine for Ladybug applications and agent investigations

**Architecture and tested candidates.** See the [integrated application and evaluation candidate](#integrated-application-and-evaluation-candidate). The target is to run unchanged applications within a tested Ladybug profile after data conversion, and to let agents ask bounded questions whose answers include verifiable evidence. Qualify each promise independently. Start with the [integrated design](#integrated-implementation) and [implementation queue](GraphIR-Roadmap#implementation-queue).

## What exists today

At [adcc69c](https://github.com/cercova-studios/sqlite-vec/blob/adcc69c61aaf5f67eb46555aaf2227915105b9e7/ARCHITECTURE.md), SQLite owns transactions. The SQLite-only C extension provides vector search, distinct-node BFS, one unweighted shortest node sequence and a bounded edge witness. The optional Rust search adapter provides scoped retrieval, typed reach and witness operations, and revision-checked source spans for configured corpora. Separate calls can see different commits.

The [graph fixtures](https://github.com/cercova-studios/sqlite-vec/blob/adcc69c61aaf5f67eb46555aaf2227915105b9e7/examples/search-lab/graph-semantics.md) specify more behaviors than the public adapter exposes. The [historical comparisons](Development-Handoff-Archive) and [witness study](https://github.com/cercova-studios/sqlite-vec/issues/12) do not establish application parity. The remaining sections describe targets. Names and JSON examples are illustrative.

### Scoped two-hop library read

[Issue #185](https://github.com/cercova-studios/sqlite-vec/issues/185) has a tested candidate on top of PR #182 at `4e2e659`. The candidate commit is `58aef30` on the local feature branch. It has not merged. [Patch](https://github.com/cercova-studios/sqlite-vec/issues/185/artifacts/1) · [Reproduction and findings](https://github.com/cercova-studios/sqlite-vec/issues/185/artifacts/2).

The new `vecsearch_core::graph::read::GraphRead` has two constructors. The table constructor borrows an active transaction exclusively and leaves commit or rollback to its owner. The document constructor reads one graph and its version together and builds a private SQLite copy. Both use the same fixed strict tables. The host supplies graph name, generation, node and relationship types and key kind. It sets table visibility or prefilters the document. A version is meaningful only within its index lifetime.

Admission checks actual column layout, table kind, scope, keys, duplicate edge IDs and endpoints before a read. The indexed two-hop join streams intermediate and destination keys, both edge IDs and a nullable destination property. Separate bounded recursive SQL collects minimum depths through two hops. A shorter path cannot erase a longer binding. Both queries require visible nodes and edges throughout.

This library slice accepts one node type and one relationship type per graph. Table keys can be integers or text. Documents retain their integer keys. Admission scans the graph. Binding callbacks can stop iteration, but neither method enforces agent budgets. The existing graph tools keep their original envelopes and native operators. The [integration handoff](GraphIR-Roadmap#scoped-read-handoff) records the next checks.

### Integrated read candidate

[Compiler #186](https://github.com/cercova-studios/sqlite-vec/issues/186) and [runtime #187](https://github.com/cercova-studios/sqlite-vec/issues/187) run together in local candidate `442793f` on #185. The candidate awaits integration. [Compiler replay](https://github.com/cercova-studios/sqlite-vec/issues/186/artifacts/5) · [Runtime and wire checks](https://github.com/cercova-studios/sqlite-vec/issues/187/artifacts/3).

**Patterns.** A typed Rust `Read` and the bounded Cypher parser share `GraphRead::bind`. The binder resolves names to physical slots and keeps output aliases outside plan equality. Parameters remain values. A checked cursor emits typed rows. Fixed joins preserve parallel edges and repeated walks through four hops. An optional predicate stays inside the nullable side of its join. Hosts can explicitly declare extra node and edge properties for trusted tables, including vectors for exact cosine ranking. This does not expose property tables or file names on the transport.

**Investigations.** Direct and grouped requests resolve to six operations over that same snapshot. Indexed breadth-first probes retain one discovery edge per caller for upstream impact and reconstruct one shortest route for path requests. Verification searches for a route that avoids the proposed intermediary. A visible bypass proves false. Without a coverage record the other outcome is unknown. Returned IDs cite visible records only within the named graph and generation. A fetch rechecks the node. Claim-bound references, historical reads and proof of complete ingestion remain outside this candidate.

**Transport.** Use the explicit `graph_read` command or opt into `mcp --graph-read` on a prefiltered data directory. Both accept a graph document, expected generation and types, and either a pattern or a typed operation. The MCP mode excludes writes. The request meter reserves an error response and counts private SQLite progress, probe work and the full encoded frame. Cancellation cleanup removes interrupt hooks before a final rollback. Input decoding and document loading precede record charging. Progress ticks exclude work inside native functions. These limits provide neither a physical memory cap nor a deadline.

See the [read integration handoff](GraphIR-Roadmap#read-integration-handoff) for the tested limits and next owners.

### Evidence and application candidate

**Local candidate `56e920f` builds on `442793f`.** The two interfaces share read semantics. The application holds a writable connection. The agent sees a prefiltered graph document. Neither interface automatically publishes an application commit into the other. See the [handoff](GraphIR-Roadmap#evidence-and-application-handoff) for patches and exclusions. [Evidence checks](https://github.com/cercova-studios/sqlite-vec/issues/188/artifacts/7) · [Application checks](https://github.com/cercova-studios/sqlite-vec/issues/190/artifacts/8).

**How an agent checks a claim.** Discover types and limits, then use an exact ID or choose from at most five visible candidates distinguished by name and zone. A checked bypass disproves necessity even on incomplete data. A path through a node establishes existence alone. A positive necessity claim requires reachability, complete coverage, no known gaps and no bypass. Complete disconnection gives `not_applicable`. Insufficient evidence gives `unknown`. An execution error has no verdict.

The importer filters records and declares coverage. It supplies source revision, UTF-8 offsets, digest and canonical edge bytes. A missing or invalid record creates a gap. Compact and expanded views preserve the same evidence and freshness. Optional context can be clipped. Time remains unknown. A citation locates a claim. Fetch recomputes it on a fresh snapshot and checks the claim and document digest. The digest conveys no access rights.

**How a host continues work.** Keep pending pages or fetch data inside a Rust reference. Recheck visibility, scope, normalized query including page key or source IDs, order, schema, generation, independent restore identity and expiry. Only a current reference releases data once. Stale data is discarded before the host restarts from root once under the same meter. Without restore authority, stay in one snapshot. CLI and MCP do not accept continuation state.

**How an application writes.** Open a dedicated Rust session on a new or session-owned SQLite store. The host registers CSV bytes under a name. Catalog, nodes, edges and properties live in ordinary tables. Temporary views let the read compiler see uncommitted changes on the same connection. Results are buffered. Reads accept one node label per pattern. Cross-label relationships can be stored. Raw vector projections remain outside the profile.

Parse the full batch and check effects before dispatch. A syntax error prevents execution. A later binding or mutation error preserves earlier autocommits but aborts an explicit transaction. A nested BEGIN aborts the active transaction. Prepare one statement at a time. Use host methods for savepoints. On an uncertain commit, reopen and check durable state before retrying.

### Integrated application and evaluation candidate

The bounded routing variant makes the difference between path existence and node necessity explicit in the query schema. It gives a targeted notice when a path call includes via. The evaluation harness permits one repair notice, stops wholly repeated read turns within the fixed fixture and caps cumulative input and output at 16,000 tokens. [Routing and token-cost report](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/31).

The opt-in Local Context integration uses the application publisher and records driver provenance in each rebuilt generation. The tested source can be reconstructed from the pinned upstream revision and the verified patch. [Verified patch](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/24) · [Recovery instructions](Reproducing-Experiments#recover-the-tested-local-context-checkout).

The public recovery arm discards incidental prose only on validated read turns. An invalid route rejects the entire batch before dispatch. The controller can issue two bounded notices with invalid call positions and remaining call capacity. Rejected calls consume the budget and create no evidence ordinals. Terminal answers use strict decoding and checked citations. [Tool recovery report](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/27).

The pinned Local Context application patch verifies driver provenance before opening a generation. It validates the active manifest and prepared data under the application writer lock before publication through the existing app publisher. The new generation records the actual driver identity. Reads verify the database and prepared hashes without materializing prepared data. The rebuild accepts the current Ladybug generation as its source and refuses to replace a later GraphIR generation. [Local Context and DISTINCT report](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/23).

The current development candidate `bb1bba3` includes the merged #201 fixes. A trusted Python host can grant a dedicated CSV directory and a directory for pinned extension files. COPY still uses registered bytes. LOAD activates approved built-ins in connection-local state, including on read-only stores. Local Context requires the application to admit the driver profile and publish a checksum-valid generation. The offline converter and the application's publisher own different manifests. [Application compatibility report](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/15).

The public agent harness validates a whole native turn and can execute up to four ordered reads. It gives each admitted call a result and charges it once. A terminal answer uses a separate turn. The grader records whether checked evidence supports the claim and whether the caller used the requested operation. A current, in-scope bypass with verified spans can disprove necessity. [Batch and evidence comparison](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/23).

Local `1736be5` includes the application rehearsal in `28c2d3a`. These harnesses test product source `b4d01e8`. [SDK qualification](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/9) · [Qwen4 comparison](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/19). [Conversion report](https://github.com/cercova-studios/sqlite-vec/issues/192/artifacts/7) · [Agent comparison](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/15). [Integration results](GraphIR-Roadmap#integrated-development-results) · [Agent rehearsal](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/12) · [Index replay](https://github.com/cercova-studios/sqlite-vec/issues/191/artifacts/7) · [Installed wheel](https://github.com/cercova-studios/sqlite-vec/issues/193/artifacts/4).

**Application data.** The trusted host maps exact LOAD aliases to vector and FTS features on each session. The engine opens no library from query text. A successful index build records its label, field and type, validates existing values and creates membership entries. SQLite triggers maintain members and FTS5 postings in the same transaction as canonical properties. Other writers maintain existing indexes even when they cannot invoke the procedures. Rebuilding uses the same validation. Exact cosine evaluates eligible IDs against canonical vectors. FTS5 supplies phrase candidates to the host. The public profile makes no HNSW speed or full-text ranking claim.

**Python lifetime.** The separate sqlite-vec-ladybug wheel provides the ladybug import. Each Python connection holds one Rust session. The Rust compiler sends a typed header even for empty results. Execution finishes before Python iteration begins. The resettable result spills above 256 KiB per statement so another query can run without invalidating iteration. A large individual row or export can still use more memory. Database close invalidates dependent connections and results. Async calls use pooled sessions. A multi-call transaction needs one synchronous connection.

**Offline conversion.** The original 0.22.1 reader sends the catalog and typed rows from a closed, disposable copy. The wheel loads nodes, then relationships and indexes into a fresh SQLite store. A second reader compares declared fields, physical ownership, key values and duplicate counts. Anonymous relationship IDs are local to that generation. Require an explicit ID if callers depend on identity.

Only a verified generation can replace `current.json`. Keep writers offline when reconciling. Select the original only if both hashes still match and there are no pending writes. A committed change can live entirely in a WAL. A missing or invalid manifest leaves the outcome unknown. This local pointer never switches a running application.

**Evaluation boundary.** The five scripted arms share a scoped graph and revision policy. The native development comparison uses the same read handlers. One format cites an ordinal in final JSON. The other supplies a typed answer function with a result-bound citation ID. The ID binds an attempt, call position and result. It grants no read permission. The grader checks the claim, scope, current generation and exact evidence. A valid path alone cannot establish a universal claim. Both the terminal function and injected calls cost budget.

**Application boundary.** A trusted host can register CSV bytes and extension aliases, but unchanged Graphify-Max supplies paths. Keep arbitrary filesystem access disabled. Local Context checks the driver release and owns a generation manifest that covers file bytes. The wheel cannot promise a different release identity. Publishing a verified SQLite generation alone cannot update an application's checksum policy. Qualify these integration points explicitly before making replacement claims.

**Answer contract.** The Qwen4 runner pairs JSON and a general typed terminal function with ordinal and result-bound citations. The same answer schema accepts a numeric key or verdict for every task. The strict parser admits one call per turn. Multiple calls require a defined ordering, error and charging policy before accepting them. The development protocol checks the exact requested operation and evidence. Keep the production surface unchanged.

**Next for #189.** Test an explicit single-call contract with a runtime that enforces it. Separately grade whether evidence proves a claim and whether the model followed the required operation. A checked bypass disproves necessity. A path through the node cannot establish necessity. Keep the historical strict scores, require a fresh public test and retain the independent blind rehearsal gate before #162.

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

## Integrated implementation

**Proposed decision.** Embed one binder and executor in the Rust engine. The Python package and the existing vecsearch server call that library in process. They share checked reads and typed results. Only a separately opened application session can submit effects. The [implementation queue](GraphIR-Roadmap#implementation-queue) tracks the work. Neither study is ready to score.

### Where to integrate

At [main fb05901](https://github.com/cercova-studios/sqlite-vec/tree/fb05901632a4a93beb32a2e6045c1da16f11a9f1/engine/crates), the Rust workspace separates native execution, portable queries and server transports. [PR #182](https://github.com/cercova-studios/sqlite-vec/pull/182) merged into [main at 439b955](https://github.com/cercova-studios/sqlite-vec/commit/439b955ce3af5f353e9bc436d7cbbec59632e004). Its [graph_query](https://github.com/cercova-studios/sqlite-vec/blob/4e2e659f953deba62b1798caab969dde0e5ad92a/engine/crates/vecsearch-core/src/graph.rs) reads one versioned graph document into a private in-memory connection per call. That preserves one eligible node and edge set, but cannot expose an application's uncommitted writes. Keep that route compatible. Coordinate with [#127](https://github.com/cercova-studios/sqlite-vec/issues/127) before splitting its Plan or Control. Recheck the landed revision. Preserve the retrieval comparator even if search-lab retires.

| Proposed owner | Inputs and outputs | Boundary |
| --- | --- | --- |
| vecsearch-core graph module | Typed request or parsed Cypher → unresolved expressions → checked read → typed row cursor | Own catalog resolution, semantics, fixed SQL lowering, connection lifetime and cancellation. Start with sibling modules under graph as responsibilities grow. |
| vecsearch-server | Existing CLI/MCP → validated read request → evidence and complete frame | Reuse [citation handling](https://github.com/cercova-studios/sqlite-vec/blob/4e2e659f953deba62b1798caab969dde0e5ad92a/engine/crates/vecsearch-server/src/evidence.rs) and [framing](https://github.com/cercova-studios/sqlite-vec/blob/4e2e659f953deba62b1798caab969dde0e5ad92a/engine/crates/vecsearch-server/src/frames.rs) where their contracts match. Keep the evaluation Cypher reader outside normal tool discovery. |
| Optional Python binding | Database → connection → prepared query or batch → SDK results | A thin native wheel owns Rust handles and Python value conversion. Keep Python and Ladybug dependencies out of the server and SQLite extension. |
| Offline converter | Pinned Ladybug reader → typed batches → verified SQLite target | A separate process reads originals. The candidate wheel must operate without the original driver. |

### One read from both frontends

The following signatures describe internal responsibilities. The types are illustrative. They are neither a public wire format nor a second query language.

```text
parse_cypher(text, profile)       -> UnboundBatch
decode_read(operation, arguments) -> UnboundRead
bind_read(session, expr, values)  -> CheckedRead
lower(read, capabilities)         -> PhysicalRead
execute(session, read, meter)     -> RowCursor<Schema, TypedRow>
apply(app_session, checked_batch) -> StatementResults
```

1. Decode bounded input and reject duplicate fields, trailing effects and invalid parameters. Resolve the host-selected graph and policy inside one snapshot. The document route pins its version before materialization. The table route borrows the current SQLite transaction, including a writer's own changes. A standalone read owns and releases its transaction.
2. Bind identifiers through the catalog. Key prepared shapes by profile, schema generation and scope. Revalidate on reuse. Bind values afresh. Keep variable names and output aliases separate from operator identity. Carry element type, NULL, edge identity, multiplicity, required order, exactness and effects through lowering.
3. Compare the normalized operator tree for equivalent reads before presentation. For example, use `MATCH (a:V {k:$k})-[x:E]->(b:V)-[y:E]->(d:V) RETURN d.k,x.eid,y.eid` and a typed two-step expansion projecting the destination and both edge IDs. With A→B edges 11 and 12, B→D edge 13 and A→D edge 14, both return the bag (D,11,13), (D,12,13). A separate reach request returns D once at depth one. Denying B removes both bindings. Retain a row for a missing optional property. See [G02](GraphIR-Roadmap#what-the-first-two-studies-established) and [G09](GraphIR-Roadmap#compatibility-and-traversal-results).
4. Execute indexed joins for bindings and fixed streaming expansion for distinct reach. Filter the authorized population before exact vector ranking. Respect the requested tie order. [G06](GraphIR-Roadmap#ranking-references-and-resource-limits) and [G12](GraphIR-Roadmap#compatibility-and-traversal-results) rule out the tested dispatch heuristics. No learned selector, packed adjacency or global prefix is needed for either evaluation.
5. Preserve the typed stream for SDK consumers. The agent presenter consumes checked records and proof inputs before closing the snapshot. On failure, release statements and request-specific interrupt hooks. Roll back only the transaction owned by this operation. Surface the pinned driver's transaction state on application errors. Never replay an uncertain commit.

### G08 read boundary

[Shared reads and budgets](GraphIR-Roadmap#implementation-queue) feed [the evidence interface](https://github.com/cercova-studios/sqlite-vec/issues/188) and [the five-arm harness](https://github.com/cercova-studios/sqlite-vec/issues/189). See the [G08 entry criteria](GraphIR-Roadmap#ready-to-run-g08).

Use a host-selected read session with SQLite enforcement, statement admission and a read-only plan type. A caller flag cannot elevate it. The Ladybug baseline receives a physically scoped disposable graph and a read-only query subset. The compatible Cypher arm uses that same subset. Keep result access, disclosure policy and graph changes equivalent across arms. Freeze differences in expressiveness explicitly.

When the target is clear, accept a direct question. Offer discovery and resolution on demand. Include useful evidence without requiring a separate fetch. Compose steps within one snapshot where possible. A compact result can omit properties but must retain the conclusion, limitations and retrievable proof. Expanded output derives from the same result. A host coverage record must identify the relevant node, edge, origin and revision domain before the engine can certify absence. Never derive ingestion completeness from a successful traversal.

Use the [G07](GraphIR-Roadmap#ranking-references-and-resource-limits) one-use reference policy for the first version. An opaque handle resolves to a bounded host record with scope, query, order, schema, data generation, trusted restore identity, expiry and source digest. Revalidate before returning content. Consume atomically and evict on expiry. A changed generation discards the accumulated answer. Restart once within the original budget. Missing restore authority disables cross-call continuity. Denial, expiry and replay reveal no hidden identifiers. A response that cannot fit even the minimum error must fail at admission.

### Agent decisions and recovery

See [the G13 results](GraphIR-Roadmap#g13-agent-interface-pilot) before selecting a public schema.

**Design for the next decision.** Keep one internal set of read operations. A tool name, an operation selector and a presentation view are independent interface choices. Bind them to the same checked plan before scoring any difference. Expose only the host-approved surface for a session. Preserve existing JSONL, CLI and MCP contracts. Do not register every experimental spelling as a new public tool.

For the next development comparison, try `query` for bounded typed operations and `fetch` for evidence detail. A typed query accepts neither arbitrary SQL nor a plan supplied by the model. Provide executable examples beside the schema. In the G13 fixture, the request `{"tool":"query","op":"verify","id":5,"to":7,"via":6}` asks whether every path from 5 to 7 passes through 6. The correct verdict is `unknown` because the graph is incomplete. A path through 6 proves existence only. Bind the reference to the claim, its quantifier and the inspected scope. A later path lookup cannot upgrade that verdict. Retain the four- and six-tool alternatives for replication on the real transport.

| Agent needs to | Default observation | When a follow-up is justified |
| --- | --- | --- |
| Identify an entity | Stable scoped ID, useful label, distinguishing location or domain, source reference | Several matches remain. Offer bounded candidates and an explicit discriminator. Never silently choose. |
| Understand a connection | Requested neighbors, route or upstream impact with direction and edge evidence | Additional context would change the decision. Include a small neighborhood only if it fits and its disclosure is allowed. |
| Check a proposition | Verdict, scope, coverage, reason and the smallest sufficient witness or limitation | The caller needs to inspect the source, supply missing constraints or refine the claim. |
| Inspect evidence | Revalidated records and precise source locators | A known omission remains and a valid continuation is available. |

A compact view should include enough evidence to cite the answer in one call when possible. An expanded view can add properties and explanations. Preserve identity, verdict, scope, time, omissions and citation validity in either view. Charge metadata, recovery hints and continuation bytes before emitting the frame. A tool that cannot return a complete record must indicate what was omitted. Separate a page cursor from a source citation. Fetching detail must never advance a result page implicitly.

| Condition | Safe response and permitted action |
| --- | --- |
| Ambiguous name | Return authorized candidates with discriminators. Accept the returned ID or a narrower lookup. |
| No matches | Report zero within the named scope. If ingestion is incomplete, withhold a definitive global negative. |
| Invalid request | Identify the invalid field and an allowed form when safe. Never silently repair effects, infer a different operation or execute supplied text. |
| Stale proof | Discard the old chain. If authorized, give one bounded restart action rooted in the original request. |
| Limit reached | Indicate the binding limit and a valid narrower request or cursor. Preserve the original cumulative allowance. |
| Denied or unavailable | Report a safe error. Omit hidden candidates, paths, counts and references. |

Keep **valid time** (when a fact held), **observation time** (when a source recorded it) and **snapshot revision** distinct. Preserve available source provenance on fetch. Unknown time stays unknown. The initial profile makes no historical query guarantee. Require a separate workload before adding temporal storage or an as-of API.

### Precedents and limits

- [GitNexus response filtering](https://github.com/abhigyanpatwari/GitNexus/blob/main/docs/mcp-reference.md) motivates distinguishing omitted sections from absent relations. Its [budget discussion](https://github.com/abhigyanpatwari/GitNexus/issues/2459) covers the cost of the complete response.
- [Graphiti’s fact and episode tools](https://github.com/getzep/graphiti/blob/main/mcp_server/README.md) illustrate time-aware facts and provenance. [Neo4j MCP](https://github.com/neo4j/mcp/blob/main/README.md) illustrates the separation of schema, read and write operations. Keep our stronger host and statement checks.
- [GitHub MCP #1680](https://github.com/github/github-mcp-server/issues/1680) highlights tool-definition costs. [Anthropic’s evaluation guidance](https://www.anthropic.com/engineering/writing-tools-for-agents) motivates testing workflow consolidation and compact output. [MCP discussion #799](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/799) proposes opaque pagination. Treat these as design precedents. They do not qualify this engine or guarantee a protocol feature.

### G10 application boundary

[Application transactions](https://github.com/cercova-studios/sqlite-vec/issues/190) support [procedures](https://github.com/cercova-studios/sqlite-vec/issues/191), [conversion](https://github.com/cercova-studios/sqlite-vec/issues/192) and [Python packaging](https://github.com/cercova-studios/sqlite-vec/issues/193). The [qualification run](https://github.com/cercova-studios/sqlite-vec/issues/194) checks the [G10 entry criteria](GraphIR-Roadmap#ready-to-run-g10).

Create an application connection against the converted or newly created canonical store. Keep the pinned file lifecycle and the driver's transaction boundaries. A prepared read and a preceding write share one connection. Validate the entire batch's syntax and allowed effects before dispatch. Resolve schema changes in statement order. Keep index updates, catalog changes and generation publication consistent with commit and savepoint rollback. A derived generation that cannot be certified stays unavailable. Direct writers without a trustworthy invalidation mechanism disable reuse.

[G09](https://github.com/cercova-studios/sqlite-vec/issues/164/artifacts/6) answered the cosine query even though setup failed. The application profile therefore needs observable behavior for LOAD, CREATE_VECTOR_INDEX and CREATE_FTS_INDEX. Map pinned, host-approved features to local implementations. Verify catalog visibility, build failures, duplicate definitions, maintenance and reopen. Reject arbitrary paths and unsupported options before effects. Preserve exact eligible cosine and application-side keyword scoring. A successful no-op would hide a compatibility failure.

Stream positional rows and metadata into the Python result object. Materialize a DataFrame or Arrow result only when requested. Pin close, iterator invalidation, prepared reuse, cancellation, async behavior and errors through driver controls. Keep the original file read-only. The converter and a newly created database must produce the same catalog and key encodings. [G03](https://github.com/cercova-studios/sqlite-vec/issues/157/artifacts/4) supplies a staging control. Qualify fresh-process recovery and the application schemas separately.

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

1. Quiesce writers before taking the snapshot. Use the pinned Ladybug reader on a checkpointed copy. Check the supported schema and extension options before publication.
2. Stream typed nodes, retaining their original keys, then load relationships. Preserve declared integer edge IDs. Record which labels use generated IDs and verify parallel multiplicity. Reject missing required identity.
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
