# Agent trace analytics

See the [integration roadmap](Integration-Roadmap) for cross-component handoffs and independent task verification.

## Product priority

Help an agent investigate a failure across Codex and Claude Code sessions, show the source events behind its conclusion and regenerate a local report. Keep indexed SQL, one worker, explicit imports and read-only metadata access. The host agent interprets the evidence. Keep automatic answers, inferred retry links and durable preference updates off the default path.

The Rust implementation [merged in #87](https://github.com/cercova-studios/sqlite-vec/commit/2079a3bf2ad4e163d1f8948a5f0ea23bdd03950b) exposes four editable SQL examples through discovery. They cover tool health, confirmed errors, command exits and calls without results. Query export produces a bounded offline HTML page with the snapshot and replay arguments. SQL, bindings and selected values can be sensitive. A page is not a population estimate. Preserve explicit pagination, distinct unknowns and byte citations.

### End-to-end investigation

[A9.2](https://github.com/cercova-studios/sqlite-vec/issues/66) extended [A9.1](https://github.com/cercova-studios/sqlite-vec/issues/58) with an independently labeled synthetic task. All four investigators matched the key and replayed their second page. Guided discovery and HTML export preserved baseline correctness but used more response bytes. Keep export optional. One task and one investigator per arm cannot establish generalization or a speed advantage.

For further qualification, repeat the comparison on independent tasks and freeze the build, source bytes, tools, budgets and answer key before execution.

1. Import mixed-harness journals twice. Include duplicate IDs across runs, missing results, nonzero command exits and later appends. Require identical replay counts and no partial imports.
2. Ask agents to identify affected tools and sessions, explain denominators and distinguish command exits from tool errors. Verify each cited event against independent source offsets and SHA-256. Count unknown outcomes separately.
3. Export and regenerate a filtered, paginated report from saved arguments. Require identical ordered rows at a fixed snapshot. Reject changed snapshots and unauthorized reads. Test oversized pages, hostile values and cancellation.
4. Measure completed investigations, wrong conclusions, missed failures, unsupported claims, calls, bytes, elapsed time and memory. Require no lost baseline successes, no unsupported claims, no scope leaks and exact citations. Evaluate approved real-project tasks separately before recommending deployment.

Next, prioritize incremental collection reliability and session-level usage comparisons. Keep Codex cumulative snapshots separate from per-message Claude usage. Qualify optional continuous collection against manual import before enabling it. Use [the retrieval workstream](https://github.com/cercova-studios/sqlite-vec/issues/39) for ranking and inference budgets. Preserve scope, original order, stable IDs and source references through reranking. Test any integration on trace tasks separately. Isolate GPU workloads for latency claims.

## Evidence primitives

Start with one investigation. Which failed calls did an agent repeat unchanged without gathering new diagnostic evidence? Of those, how many recovered, and what token usage can we account for?

Count each original failed call once. Require explicit retry links and matching requests for the unchanged-retry cohort. Report unlinked calls, incomplete histories and unknown usage separately. A missing diagnostic event in a partial record cannot establish that the agent gathered no evidence. Use a census or a weighted sample of whole sessions for rates. Ranked examples illustrate findings.

| Order | Experiment | What would justify the primitive? |
|---|---|---|
| 1 | [A9.3 #73](https://github.com/cercova-studios/sqlite-vec/issues/73) · Execution lineage | Reconstruct explicit links and the configuration in force at each event without crossing branches, sessions or sibling trajectories. Compare indexed SQL with a derived edge view and DuckDB. |
| 2 | [A9.4 #74](https://github.com/cercova-studios/sqlite-vec/issues/74) · Evidence windows | Preserve ordered citations and identify coverage gaps under byte limits. Verify ranges independently, including a later repair outside the first window. |
| 3 | [A9.5 #75](https://github.com/cercova-studios/sqlite-vec/issues/75) · Execution receipts | Reconcile estimated and actual work, recovery denominators and usage against an independent reader. Measure profiling overhead and distinguish incomplete totals. |
| 4 | [A12.1 #76](https://github.com/cercova-studios/sqlite-vec/issues/76) · Judgment reuse | Match clean recomputation after appends, corrections and policy changes. Retain earlier scores when a new verifier regrades the same evidence. |
| 5 | [A12.2 #77](https://github.com/cercova-studios/sqlite-vec/issues/77) · Selective predicates | Compare rules, full inference and guarded batches against blind labels. Measure cache savings separately. Test SQL null handling and exact candidate identity before evaluating model quality. |

[Datastore work #5](https://github.com/cercova-studios/sqlite-vec/issues/5) owns the first three model-free studies alongside incremental import and usage checks. [Quail work #39](https://github.com/cercova-studios/sqlite-vec/issues/39) owns the last two. Keep A12 deferred until a real workflow demonstrates a gap in rules and independent labels exist. A12.1 uses recorded judgments. A12.2 requires a separate inference budget and approval. Keep automatic answers and durable memory outside this decision.

### Adaptive stopping and task correctness

**Adaptive stopping saved tokens but lost answers when a question needed standalone failures.** In the [independently graded synthetic study](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/5), each of six journals contained a linked failure and three standalone failures. Each journal had one linked, one standalone and one mixed question.

At 4 KiB on both CLI and MCP, stopping after linked evidence reduced logical inference from 2,038 to 1,472 tokens across 18 questions. Correct answers fell from 17 to 6. The shorter prompt gained one linked answer but lost all 12 standalone and mixed answers. Tokens per correct answer rose from 120 to 245. The model returned the requested empty object in only 2 of 12 cases with insufficient evidence.

At 1 KiB on MCP, packet and chains both scored 6/18 and used 1,472 tokens. Neither retained the standalone evidence. The selector’s `satisfied` status describes linked evidence only. It cannot establish that the user’s question is answered.

### Question-aware stopping

**Stop presenting records when the verified evidence covers every service named in the question.** The [#178 rerun](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/10) tested this rule on the original 18 synthetic questions. The host checked each returned citation before building the model prompt. A second variant also removed unrelated services from the prompt.

| 1 KiB MCP policy | Verified actions | Total tokens | Tokens per success |
|---|---:|---:|---:|
| Original packet or linked stop | 6/18 | 1,472 | 245.33 |
| Original packet with question-aware stopping | 6/18 | 1,472 | 245.33 |
| Local index with all records | 17/18 | 2,037 | 119.82 |
| Local index with question-aware stopping | 18/18 | 1,800 | 100.00 |
| Local index with stopping and filtering | 18/18 | 1,582 | 87.89 |

At 1 KiB MCP, the local index restored missing evidence. It used 806 transfer bytes per task and required a separate full read of the pinned journal. Stopping alone could not recover missing records. At 4 and 16 KiB on both transports, and at 1 KiB on CLI, the original packet already held enough evidence. Stopping and filtering that packet achieved the same 18/18 at 87.89 tokens per success.

The [paired results](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/14) count all attempts, including failures. Independent grading agreed with disposable SQLite readback across 864 attempts. Repeated settings reuse the same questions. This study assumes a single failure per service, known question forms and one local model. Keep defaults unchanged until fresh tasks test unfamiliar wording, repeated service identities and partial coverage.

### Investigation costs

The [independent replication](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/5) used the [frozen plan](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/4). All three arms returned identical answers across 732 synthetic investigations. Indexed SQLite, SQLite with in-memory receipts and DuckDB measured 3.729, 3.612 and 4.160 ms warm p95 respectively. Peak process memory was 24.58, 24.70 and 69.44 MiB.

The receipt host passed both 10% overhead limits. Warm p95 fell 3.14% and peak RSS rose 0.51%. The median rose 1.01%, so the p95 result alone does not show a speedup. The census verified recovery for 360 of 480 failures under the synthetic protocol. Missing deltas leave full token usage unknown.

Keep indexed SQLite as the baseline for this workload. The experiment measured the Python host over frozen outputs. Native receipt overhead, transport and durable writes require separate measurements.

#### Native Rust receipts

**Native Rust window receipts are on by default in [main at 9546c8e](https://github.com/cercova-studios/sqlite-vec/commit/9546c8e81f872b4df8e854ec7ec57cc53be10f01).** [PR #141](https://github.com/cercova-studios/sqlite-vec/pull/141) merged the same tree tested at `76740d3`. Call `trace_store::window_receipt::encode` for an answer and an in-memory receipt, or `encode_without_receipt` for the same answer without accounting. Both paths require verified evidence. The receipt stays on the client.

All 16 comparisons passed the [final R1 protocol](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/12). The [independent verification](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/13) found maximum increases of 7.55% for warm p95, 2.75% for client peak RSS and 0.45% for server peak RSS. All 78 real-trace cases and 1,002 generated cases matched. The coordinated shared host met the quiet-start criterion. Dedicated-host performance and generalization beyond R1 remain unverified.

##### Earlier native results

The opt-in candidate passed all 16 comparisons. The [worker protocol](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/10) tested `8b667d1` on `9240c4e`. The worker reuses the prepared manifest query and rereads the values on every lookup. The [independently checked results](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/11) show worst increases of 8.85% for warm p95, 3.17% for peak client RSS and 0.67% for peak server RSS. Answers, receipts and wire counts matched the controls.

RPC wait p95 fell in all four pooled comparisons. Some launches still regressed. The shared host met the quiet-start threshold, then dipped to 57.96% idle.

In the [real-trace follow-up](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/7), 10 of 16 comparisons met the isolated warm p95 gate. All 16 met both peak RSS gates. The largest increases were 54.72% for p95, 2.44% for client RSS and 1.12% for server RSS. Answer and receipt checks passed.

The [protocol](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/6) covers a local Rust candidate based on `2079a3b`. Five verified prefixes supported 48 of 78 cases. One missing Claude Code prefix accounts for the other 30. Receipt-off controls varied by up to 30.99%, and other local I/O may have overlapped the first series. The measured differences do not isolate the cost of accounting. Keep the earlier synthetic result separate.

The [registered replacement cohort](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/8) restored the case count using a distinct Claude Code session. The original prefix remains unavailable. In the [repeat measurements](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/9), the five-prefix control passed 10/16 comparisons and the replacement passed 15/16. All 32 client and server memory comparisons passed. Claude Code compact p95 rose from 111.125 to 136.167 µs (+22.53%) in the replacement's only miss. One launch contributed 172 of 173 slow receipt-on calls.

A separate probe found that server work already exceeded the limit in all three diagnostic misses. Other project tests paused, but background activity persisted. These measurements used the original binaries. The earlier result kept receipts opt-in pending further qualification.

### Recovery and diagnostic novelty

The [multi-session discovery study](https://github.com/cercova-studios/sqlite-vec/issues/95) found 60 failed Codex commands and 14 Claude Code tool errors across five real sessions. Two follow-ups reused those failures. Both reached the same decision about automation. Keep the evidence visible and abstain when a required link is missing.

| Question | Observation | Supported conclusion |
|---|---|---|
| [Did the operation recover?](https://github.com/cercova-studios/sqlite-vec/issues/97/artifacts/2) | Every failure had a later success. One known Claude Code operation had a verified prerequisite read, a changed write request and a confirmed result on the same target. | One operation-level correction, 73 unknown. No explicit retry recovery established. All 15 earlier cutoffs and 11 mutations withheld confirmation. |
| [Did the agent gather new diagnostics?](https://github.com/cercova-studios/sqlite-vec/issues/98/artifacts/2) | Eight Codex command matches and one Claude Code tool match. Seven intervals had completed activity. The reader could not establish a diagnostic target for any of the nine. | All nine unknown. The 65 unmatched failures have no comparison interval. The changed write above falls outside this cohort. |

The same-target read in the changed-request case was the first observed in the visible lineage. It cannot establish prior ignorance or whole-task success. The case informed the rule, so it provides no held-out accuracy estimate.

### Controlled CLI holdout

[Study #100](https://github.com/cercova-studios/sqlite-vec/issues/100/artifacts/2) ran eight independently prelabelled designs through each CLI. Both CLIs made real file reads in fresh workspaces under a scripted local controller. The scoring session sealed its predictions before opening the labels. All 16 sessions matched the expected repeat index, ordered related reads, supported correction and interval coverage.

| Evidence | Per harness | Scope |
|---|---|---|
| Corrective links | Five supported corrections among six declared links | The external ledger supplied intent. One linked attempt failed. One successful repeat lacked a link. |
| Target identity | Five related reads in four intervals | The Rust reader matched fixture paths and excluded unrelated reads with identical content. Explicit Codex target markers were outside this test. |
| Coverage | Seven complete intervals and one unknown | An external inventory verified the expected calls and results. Three complete intervals contained no related read. |

The earlier natural-session findings stand. All available top-level sessions were already in development. **Natural-session validation remains open.** Hold out whole new sessions from both harnesses before inspection. Independently label intent, targets, missing observations and outcomes. Require supported positive and negative cases in both harnesses. Keep #76 and #77 deferred pending that evidence and a concrete semantic need.

### Guarded evidence windows

[A9.4 #74](https://github.com/cercova-studios/sqlite-vec/issues/74) qualifies the checked reader for indexed and legacy v4 stores and direct citation delivery for requests that fit. The [synthetic results and replay](https://github.com/cercova-studios/sqlite-vec/issues/74/artifacts/6) describe local release builds. Qualification does not imply release.

Use a checked window to inspect coverage, omitted ranges and outcomes. Use `trace-store cite` when the client needs complete ordered citations. It validates the window in Rust before returning the citation document. Missing or truncated evidence blocks direct delivery. The synthetic child failure left parent status and recovery unknown.

| Synthetic journey at 1 KiB | Bytes counted | Decision |
|---|---:|---|
| Direct JSONL | 48 argv + 145 input + 488 output = **681** | Qualified for requests that fit, including both newlines. Longer paths count. |
| Compact MCP with client projection | 144 outer request + 738 exchange + 487 final = **1,369** | **Open.** The full journey exceeds the budget by 345 bytes. |

The reader rechecks evidence on every request. Legacy stores need no migration. A cold read builds an in-memory index of record positions. Writes and eviction can repeat that cost. Bounding the index by memory fixed repeated eviction across nine synthetic sessions. Warm MCP p95 fell from 1.373 / 1.347 ms to 0.117 / 0.121 ms across two runs. Peak MCP memory grew at most 6.4% over fetch in the 5,000-pair controls.

#### Standalone MCP v3

**Standalone MCP fits 1 KiB with opt-in v3 JSON envelopes.** [PR #163](https://github.com/cercova-studios/sqlite-vec/pull/163) merged at [fb05901](https://github.com/cercova-studios/sqlite-vec/commit/fb05901632a4a93beb32a2e6045c1da16f11a9f1). The [public replay](https://github.com/cercova-studios/sqlite-vec/issues/74/artifacts/10) used **904 bytes** for four observations. That includes 71 bytes for the outer request, 352 and 258 for the two frames including newlines, and 223 for delivery. The 4 and 16 KiB runs each used 907 bytes.

Use `encode_envelope`, `Client.cite_envelope` and `decode_envelope` with a trusted modern stdio server. One `trace_cite` call returns the citations without a fallback or retry. Both endpoints carry compact `{"v3":"…"}` JSON. The client restores the exact named request and citation document locally. Metadata affects fit. Stop on refusal and charge extra forwarding separately. Startup, discovery and source reads are separate. Recovery remains unknown.

**Still open** — sending expanded named JSON at both boundaries within 1 KiB. The default client stays unchanged.

#### Exact JSON citation delivery

**Exact JSON citations are available through a trusted local store.** [PR #151](https://github.com/cercova-studios/sqlite-vec/pull/151) merged into [main at adcc69c](https://github.com/cercova-studios/sqlite-vec/commit/adcc69c61aaf5f67eb46555aaf2227915105b9e7). Use `trace-store cite --exact-ids` to require every observation ID in source order. The opt-in [reference client](https://github.com/cercova-studios/sqlite-vec/blob/adcc69c61aaf5f67eb46555aaf2227915105b9e7/examples/traces/citation_wire.py) selects one route before I/O with `Client.cite_or_direct`. Configure the executable, database and scope in trusted host code. The direct path requires authorized access to the same pinned store. Errors end the attempt.

**The named v1 route still exceeds 1 KiB.** In the [public fixture and replay](https://github.com/cercova-studios/sqlite-vec/issues/74/artifacts/9), direct delivery used **685 bytes** including argv, input and the final JSON with its newline. It sent no MCP request. Standalone modern MCP used 619 bytes to refuse the 1 KiB request and delivered no citations. At 4 KiB it delivered the same JSON in 1,234 bytes. Count any additional forwarding separately.

Use `Client.cite` when the request must travel over MCP. The direct route keeps the checked window local. It requires the same evidence checks and leaves unsupported recovery unknown. The [client guide](https://github.com/cercova-studios/sqlite-vec/blob/adcc69c61aaf5f67eb46555aaf2227915105b9e7/docs/trace-store.md#keep-the-exact-json-with-a-local-store) describes the transfer budget and error allowance.

#### Self-contained p1 findings

**Self-contained failure findings are available on [main at 23cae1a](https://github.com/cercova-studios/sqlite-vec/commit/23cae1a2ad50b13c780d75081214e727a09f448a).** [PR #146](https://github.com/cercova-studios/sqlite-vec/pull/146) added opt-in `--selection packet` to `trace-store investigate` and `"selection":"packet"` to MCP `trace_investigate`. Existing defaults are unchanged.

On the [public demo at 1 KiB](https://github.com/cercova-studios/sqlite-vec/issues/74/artifacts/8) with the snapshot pinned, CLI delivered both findings in 918 bytes. MCP delivered one whole finding in 979 bytes and reported `coverage: budget`. The recipient can decode `p1` without a journal or database and trusts the server for source verification. Partial or empty pages cannot establish absence. Recovery remains unknown.

**Keep [#74](https://github.com/cercova-studios/sqlite-vec/issues/74) open for the 1 KiB expanded named JSON journey on modern MCP.** The packet path charges a binary plan, the full exchange and one binary delivery. The canonical citation test requires expanded named JSON at both endpoints.

Call `PacketRequest::admit` before sending. Reserve a trusted bound for the error response and any error delivery. Check the response envelope and request ID, then call `finish` before forwarding the binary packet. Count errors and stop on refusal. Longer arguments, whitespace or request IDs can reduce coverage. See the [trace store guide](https://github.com/cercova-studios/sqlite-vec/blob/23cae1a2ad50b13c780d75081214e727a09f448a/docs/trace-store.md) for client requirements.

#### Opt-in packed MCP

[PR #92](https://github.com/cercova-studios/sqlite-vec/pull/92) merged into [#87](https://github.com/cercova-studios/sqlite-vec/pull/87). It adds opt-in `trace_cite` v2. The default window stays unchanged. On trusted dedicated stdio, v2 counts the packed investigation, every framed exchange including metadata and newlines, and the packed delivery. The client restores exact JSON locally. Use the checked window for partial coverage or journal metadata.

| Modern MCP at 1 KiB | Investigations | Packed total | Warm p95 in µs, two runs | Projected total with JSON endpoints |
|---|---:|---:|---:|---:|
| Codex | 2 | 874–904 B | 151.9 / 166.4 | 1,441–1,566 B |
| Claude Code | 24 | 730–770 B | 128.8 / 123.8 | 1,105–1,149 B |

Across six pinned prefixes and 1, 4 and 16 KiB caps, all 78 requests and 6,240 warm packed deliveries matched exactly. The largest p95 increase over compact was 3.09%. Peak server RSS increased at most 1.13%. These repeats cover 26 distinct investigations. [Artifact 7](https://github.com/cercova-studios/sqlite-vec/issues/74/artifacts/7) records both runs and the guard checks.

**Keep #74 open for 1 KiB expanded named JSON on modern MCP.** Both canonical clients refused every case at 1 KiB. The projected column replaces the packed endpoints with JSON while keeping the same RPC frames. To close, replay with actual canonical endpoints and mandatory validation. Count all framing, retries, errors, continuations and final delivery. Record refusals, startup and discovery separately.

### Evidence identity, cutoff and recovery

Use these rules for [A9.3 lineage](https://github.com/cercova-studios/sqlite-vec/issues/73) and [A9.4 windows](https://github.com/cercova-studios/sqlite-vec/issues/74).

1. **Identify observations.** Within one snapshot use `(scope, snapshot, run, event ID)`. Across snapshots or rebuilds, recheck authorized scope, harness, session, source byte offset, length and digest, then identify the specific observation within the record by kind and position. Local IDs may change or repeat. A shared byte range alone cannot identify an observation.
2. **Freeze the cutoff.** For each source, record its harness, session, import format/version, byte length through the last eligible complete record and SHA-256 of that prefix. Use availability order. Retain the authorized bytes for replay. Reject mismatched prefixes and boundaries inside records. Admit all observations from a record together before deriving links. Use the existing importer on verified prefixes as the reference. Filtering the latest links by ID or timestamp cannot restore a revoked link.
3. **Separate coverage from outcome.** A complete packet can leave status `unknown`. Keep `ok`, `error` and `unknown` separate from coverage. A failed child establishes only the child failure. Require independent evidence for the parent outcome. Missing or truncated required evidence blocks a negative claim.
4. **Verify recovery.** Require an explicit link from a corrective attempt to the original failure and verified success of that attempt by the cutoff. Otherwise abstain. A later success, similar arguments or parent success alone cannot establish recovery. For the unchanged-retry cohort also require matching requests and count each original failure once.

**Example.** A parent dispatches a command that fails. The parent output and the command receipt share one line. Preserve four event IDs and count three distinct source ranges. Measure serialized packet bytes separately. An unrelated success leaves recovery unknown. A duplicate completion can invalidate the link at a later cutoff. Rebuild the earlier prefix to recover the earlier association.

### Evidence boundaries

Borrow [Harbor’s trajectory identities](https://github.com/harbor-framework/harbor/blob/main/src/harbor/models/trajectories/trajectory.py) and [independent verification](https://docs.harborframework.com/tasks/separate-verifier). A single trial may contain several trajectories and simulation episodes. Preserve their distinct IDs and explicit links. Keep the experimental outcome, investigator score and [AutoFA-style behavioral verdict](https://github.com/NVIDIA/AutoFA/blob/main/docs/modular-detectors.md) separate. A failed experiment can support a correct diagnosis. A behavioral association alone cannot establish a cause.

Use scoped, ordered evidence from a pinned snapshot. Keep the original bytes or an approved immutable fixture for replay. A digest can detect changes but cannot prove completeness. Coordinate with [artifact identity #69](https://github.com/cercova-studios/sqlite-vec/issues/69), [missing observations #71](https://github.com/cercova-studios/sqlite-vec/issues/71) and [temporal drift #72](https://github.com/cercova-studios/sqlite-vec/issues/72). Keep all new execution in optional host experiments. No new SQL syntax, native dependency or MCP payload access is assumed.

### Opaque Codex target declarations

For a compound Codex command without a parsed target, the experimental `trace-store boundary --target ABS` helper emits the call marker and a declaration tied to that invocation. The reader can then cite intervening reads of that target before the same command repeats. The declaration records the producer's claim. It cannot authenticate filesystem access or prove recovery.

The [first controlled holdout](https://github.com/cercova-studios/sqlite-vec/issues/100/artifacts/4) exposed a working-directory mismatch. Codex recorded a local file URI. The reader expected a POSIX path and missed all three relative reads. The fix first tested at `1ac20af` resolves local file URIs before matching simple relative paths.

| Codex comparison | Before | After |
|---|---:|---:|
| Original cases, regression replay | 5/8 exact | 8/8 exact |
| Fresh independently labeled cases | 4/8 exact | 8/8 exact |
| Relevant reads in fresh cases | 4/11 | 11/11 |

The [fresh holdout](https://github.com/cercova-studios/sqlite-vec/issues/100/artifacts/6) covered seven relative and four absolute relevant reads. Four working directories contained spaces. The paired Claude Code controls matched 8/8 before and after. Both readers excluded unrelated reads. A session counted as exact only when the repeat, ordered citations and status all matched.

[PR #106](https://github.com/cercova-studios/sqlite-vec/pull/106) merged into [#87](https://github.com/cercova-studios/sqlite-vec/pull/87) at [`bdfda43`](https://github.com/cercova-studios/sqlite-vec/commit/bdfda4356f5dd6686c580aefc877ebb3d43e0566). The optional Codex target declaration and local file URI fix are now on main. The [promotion replay](https://github.com/cercova-studios/sqlite-vec/issues/100/artifacts/7) records the original candidate. The merged build reproduced all 32 controlled reports and independent labels. None of 46 altered URI cases produced a false match. No natural sessions were scored.

**Natural-session validation remains open on [#100](https://github.com/cercova-studios/sqlite-vec/issues/100).** Evaluate unseen sessions from both harnesses independently, without controller-supplied corrective links.

## From traces to agent memory

**Decision after [A11.4](https://github.com/cercova-studios/sqlite-vec/issues/65)** Keep source evidence available for review. Ranking quality alone cannot establish that the requested property is present. Defer A11.5 until a product task shows that autonomous verification is necessary.

[Brad Morris’s article](https://x.com/bradwmorris/status/2132646780089299033) and [Covey](https://github.com/bradwmorris/covey-for-quail) motivate testing whether agents can choose relevant evidence at question time. [Quail](https://fsdatalab.github.io/blog/introducing-quail/) is an optional semantic execution comparator. None is a runtime requirement. The hypothesis can fail if early summaries are cheaper at equal accuracy or the original evidence cannot be accessed safely.

### Current boundary

The local Rust prototype imports Codex and Claude Code journals into a separate multi-session SQLite store. Its four read-only MCP tools expose metadata, citations, SQL and reports. Prompts, tool arguments and result bodies stay out of the database. A session is a run. Command exits, tool outcomes and retry relationships have different meanings. Missing evidence stays unknown. This is work in progress outside the published baseline. Pin a recoverable build before collecting new results.

### Evidence decisions and deferred work

| Stage | Synthetic evidence | Decision |
|---|---|---|
| [A10](https://github.com/cercova-studios/sqlite-vec/issues/60) | 48 exact pairs and 48 expected refusals | The bounded source reader passed its synthetic gate. Keep ordinary MCP metadata-only. |
| [A11](https://github.com/cercova-studios/sqlite-vec/issues/61) and [A11.1](https://github.com/cercova-studios/sqlite-vec/issues/62) | Dense top five retained 72/72 supports on each panel. The calibrated MiniLM rule kept 15/72 in A11.1. | No automatic answer policy qualified. |
| [A11.2](https://github.com/cercova-studios/sqlite-vec/issues/63) | Qwen picked 71/72 versus 68/72 for MiniLM on the same packets. Only 12 Qwen answers survived refusal. | Preserve candidate identity. A rank is not proof of support. |
| [A11.3](https://github.com/cercova-studios/sqlite-vec/issues/64) and [A11.4](https://github.com/cercova-studios/sqlite-vec/issues/65) | On the fresh A11.3 panel the calibrated support check kept 7/72. On its replay the three A11.4 checks kept 0, 0 and 1. | Preserve the negative results. A11.4 reused A11.3 data. Treat overlapping GPU timings as provisional. |

A12 semantic execution remains conditional on a demonstrated need and independent labels. Compare deterministic rules, full inference and selective batching on identical eligible rows. A13 reviewed memory remains deferred. Evaluate corrections and superseded decisions at a fixed cutoff before testing persistence. No automatic preference promotion.

### Evidence and execution rules

1. Keep journals under the owner's retention policy. Bind explicit sources to a scope. Verify the imported prefix, exact byte range and line digest before exposing redacted context. Keep the ordinary MCP path metadata-only. No arbitrary paths, automatic file discovery or implicit access to model endpoints.
2. Record harness, session, turn, role, source order, timestamp, message or block identity and links where available. Distinguish authored text, quotations, tool output and injected instructions. Never obey journal content. Preserve unknown authorship and missing coverage.
3. Exercise manual incremental import first. Qualify optional continuous collection separately under partial writes, rotation, restart, duplicate delivery, disk pressure and concurrent readers. Compare with a clean rebuild and measure freshness, WAL size, CPU and caller p95. Keep short read snapshots and one worker as controls.
4. Treat indexes, summaries and labels as rebuildable. Scope cache keys by source revision and content, redaction policy, window, model, prompt and decoding. Test invalidation on edits, deletion, permission changes and corrections. Deny stale access even on a cache hit.
5. Keep model work outside SQLite. Preview eligible rows, selected fields, estimated tokens, destination and cost before execution. Bound time, rows, bytes and spend. Test cancellation and partial failure. Keep observations, model judgments and human corrections separate.
6. For prevalence use a census or seeded whole-session probability sample with recorded inclusion weights and uncertainty. Ranked examples support discovery only. Regenerate offline reports from pinned queries, parameters, versions, membership and independently checked citations.

Track storage and evidence in [#5](https://github.com/cercova-studios/sqlite-vec/issues/5) and semantic quality in [#39](https://github.com/cercova-studios/sqlite-vec/issues/39). Keep SQLite as the native dependency boundary. DuckDB, Quail, external inference and OTLP collection remain optional and separately gated.

## Historical findings

[A2](https://github.com/cercova-studios/sqlite-vec/issues/43) accelerated two fixed summaries through native grouping. Returning individual rows to SQLite was slower than tuned SQL. Keep indexed SQL as the default. See the [datastore roadmap](Roadmap) and [#5](https://github.com/cercova-studios/sqlite-vec/issues/5) for integration gates.

[Repeated writes #44](https://github.com/cercova-studios/sqlite-vec/issues/44) met the append budget. The default 1M ordered WAL run missed the 10 ms correction p95 limit at 12 ms. A separately measured passive checkpoint after the reader released its snapshot moved that work earlier. [Sustained writes #46](https://github.com/cercova-studios/sqlite-vec/issues/46) kept the WAL at 12.45 MiB with scheduled checkpoints between short readers. Pinned or overlapping readers reached 147.51 MiB under both policies. All latency gates passed. The 128 MiB storage gate failed. [Backpressure #49](https://github.com/cercova-studios/sqlite-vec/issues/49) held the WAL to 112.17 MiB with long readers. Request p95 reached 258.03 ms including retry and verification, above 250 ms.

[Independent arrivals #52](https://github.com/cercova-studios/sqlite-vec/issues/52) confirmed the queueing cost at 40 batches per second. With late or overlapping readers, guarded caller p95 reached 662 ms. Scheduled checkpoints alone exceeded 128 MiB. Both policies met the limits with a 900 ms reader. [Short snapshots #56](https://github.com/cercova-studios/sqlite-vec/issues/56) passed at 25 and 40 batches/s. With overlapping readers only 25 passed. These are bounded 96-batch tests.

[A3 #45](https://github.com/cercova-studios/sqlite-vec/issues/45) found that gathering selected row positions met both speed gates in four of 16 nonempty 1M configurations. All four involved scattered timestamps at nominal 10% or 50% selectivity. Keep the scalar path. This in-memory aggregate did not measure disk I/O savings.

[A4 #47](https://github.com/cercova-studios/sqlite-vec/issues/47) measured 1.35–1.38 ms for batch grouping at 1M rows versus 34.65–35.10 ms with group-first SQL. Native row callbacks won at 0.1%. These prebuilt integer blocks change both layout and callback frequency.

[A5 #48](https://github.com/cercova-studios/sqlite-vec/issues/48) chose among native rows, scalar batches and compact batches from 512 sampled timestamp pairs. Across 20 synthetic cases, the geometric mean of median latency ratios was 1.054 against each case’s best fixed plan. Shuffled 2.5% queries exposed a loss of up to 1.784× at p95. [Skew and drift #50](https://github.com/cercova-studios/sqlite-vec/issues/50) exposed a larger loss. With periodic insertion order, the revised selector took 8.16 times the fastest fixed p95. [A5.1 #53](https://github.com/cercova-studios/sqlite-vec/issues/53) changed no plans in 32 new cases. In targeted tests a bounded index probe helped the original periodic case, but p95 rose to 4.41 times the best fixed path just above the cutoff. Require exact SQL fallback for unsupported or stale inputs.

[A6 #51](https://github.com/cercova-studios/sqlite-vec/issues/51) measured a 1.34× full-scan speedup with two workers. At 33% selectivity they nearly doubled CPU time without reducing latency. Keep one worker. Cancellation, a concurrent commit and a separate SQLite scratch quota passed their checks. Automatic spill remains untested.

[A7 #54](https://github.com/cercova-studios/sqlite-vec/issues/54) preserved every MiniLM label while reducing cold inference by two-thirds on triplicated synthetic inputs. The reranker classified only 8 of 24 distinct cases correctly. Rules got 18 right and abstained on six. [A7.1 #59](https://github.com/cercova-studios/sqlite-vec/issues/59) used three independent sessions from one agent family. A hybrid got 21 right, one wrong and abstained twice on 24 authored cases. Require external validation before using inferred outcomes. Keep observations, corrections and cached inferences separate.

[A9 #55](https://github.com/cercova-studios/sqlite-vec/issues/55) reproduced a scripted retry investigation across plain SQLite, DuckDB and a scoped sqlite-vec host. All 976 initial failures and 26 displayed citations matched the source checks. In 1,200 synthetic runs, 461 of 742 unchanged retries recovered. The host reduced combined request and response size by 8% in MiniLM WordPieces. DuckDB had the lowest warm median. The graph witness fit its 4 KiB budget after limiting the graph to the cited run. [A9.1 #58](https://github.com/cercova-studios/sqlite-vec/issues/58) tested one blind agent per arm. All three returned the five counts and both citations within budget. A prepared view reduced request size. This small pilot cannot rank agent success.

[A8 #57](https://github.com/cercova-studios/sqlite-vec/issues/57) found direct projection through an optional DuckDB reader faster than conversion for 20 queries on both tested Parquet files. Keep this dependency external. The initial product target was an explicitly scoped SQLite retry report using verified evidence and observed outcomes.

## What parity means

Target the same correct answers for named agent investigations. Measure latency, resource consumption and agent success separately. Report each workload as equivalent, different, unsupported or untested. Record data types, ordering, NULL behavior and exact versus approximate results. A fast query with different semantics fails.

[DuckDB](https://github.com/duckdb/duckdb) is the external benchmark reference. Full SQL dialect, nested types, wire and client APIs, storage formats, connectors and extension compatibility are outside this track. Record missing capabilities when they block a real investigation.

Keep the default native dependency budget at SQLite plus this extension. SQLite owns SQL semantics, canonical records, transactions and recovery. Keep external engines, columnar libraries, object storage, model runtimes and optional file readers outside the native core. Prefer existing SQL, indexes, views and host-side composition before adding native code. No SQLite fork is planned.

## Experiment sequence

A1 is complete at 100K and 1M events. The scratch limit excluded 10M and 100M. A2 remains experimental. Open a separate experiment record when a follow-up is justified. Freeze its input, oracle, resource budget, failure cases and rejection criterion before running it. Preserve negative results. Later numbers identify research questions.

| ID | Question | Decision gate |
|---|---|---|
| [A1](https://github.com/cercova-studios/sqlite-vec/issues/42) | Where does indexed SQLite lose on trace scans, retries, joins, point reads and updates? | Verify results independently. Apply the protocol's scan threshold or keep tuned SQLite. |
| [A2](https://github.com/cercova-studios/sqlite-vec/issues/43) | Can a derived native columnar virtual table reduce work? | Compare projected reads, chunk skipping, compression, rebuild, disk and write costs. Verify scope, rollback, savepoints and read-your-writes against ordinary tables. |
| [A3](https://github.com/cercova-studios/sqlite-vec/issues/45) | Can selection vectors and late payload reads reduce CPU? | Compare scalar and batch filters on dense and sparse selections, NULLs and partial chunks. Keep a portable scalar path. |
| [A4](https://github.com/cercova-studios/sqlite-vec/issues/47) | Is SQLite row handoff or grouping the bottleneck? | Test explicit batch aggregation. Check overflow, NULLs, grouping and collation. Do not assume a virtual table can replace an arbitrary aggregate or join plan. |
| [A5](https://github.com/cercova-studios/sqlite-vec/issues/48) | When should the host choose a row or column path? | Compare fixed paths and a simple rule on held-out selectivity and insertion orders. Explain the choice and retain exact fallback. |
| [A6](https://github.com/cercova-studios/sqlite-vec/issues/51) | Would bounded parallel scans or spilling help? | Test only measured CPU or memory limits. Compare single-thread execution and exercise cancellation, disk pressure, concurrent writes and cleanup. |
| [A7](https://github.com/cercova-studios/sqlite-vec/issues/54) | Which model judgments can be reused safely? | Follow [#39](https://github.com/cercova-studios/sqlite-vec/issues/39). Compare deterministic rules, retrieval and batched classification on held-out labels. Reject stale evidence or cross-scope reuse. |
| [A8](https://github.com/cercova-studios/sqlite-vec/issues/57) | Which Parquet operations justify an optional reader? | Compare external conversion with projected local scans. Test type fidelity, damaged files, memory and binary size. Declare unsupported encodings. Defer remote access. |
| [A9 #55](https://github.com/cercova-studios/sqlite-vec/issues/55) | Can an agent reproduce an investigation? | Compare the same task with plain SQLite, DuckDB and the proposed tools. Score correct conclusions, citation accuracy, tool calls, tokens, time, memory and cost. Retain counterexamples. |

Keep ordinary SQLite as the baseline for follow-ups to A7 and A9. Preserve the read-only retrieval CLI and MCP boundary. A separately authorized importer owns writes. An analytical tool must enforce scope before access and bound work, output and cancellation. Treat trace contents as untrusted data.

## Agent workflow to test

1. Import synthetic JSONL first. For approved real inputs, start with a redacted journal. Map runs, ordered events, parent and retry links, tool calls, usage, outcomes and artifacts. Preserve stable source IDs, snapshot hashes and byte offsets. Retrying ingestion must leave counts unchanged. Surface gaps and conflicts.
2. Ask which failed calls were repeated unchanged, which recovered and how many tokens elapsed before recovery. Define recovery and the observation window before counting. Keep abandoned, interrupted and unknown outcomes distinct. Use deterministic SQL first.
3. Inspect examples with lexical, vector and graph retrieval. Compare complete counts with a seeded sample of runs. Ranked neighbors support examples only. Show the population, denominator, uncertainty and missing data for frequency estimates.
4. Where interpretation is necessary, deduplicate eligible evidence and estimate cost before inference. Cache judgments by scope, input revision and content, model, prompt, preprocessing and decoding settings. Preserve human corrections and label model judgments separately from facts.
5. Produce a disposable offline HTML report from bounded, escaped, redacted results. Keep the query, snapshot ID, parameters, versions, sample membership and evidence references so another agent can regenerate the findings without the HTML.

## DuckDB ideas worth testing for agents

Evaluate these as small host experiments alongside A1 and A9. Prefer explicit SQLite queries and structured tool outputs over new SQL syntax.

| Upstream idea | Adaptation | How to falsify its value |
|---|---|---|
| [DESCRIBE and SUMMARIZE](https://duckdb.org/docs/sql/dialect/friendly_sql) | Return row meaning, keys, join cardinality, units, missingness and bounded examples. Label estimates. | Compare wrong joins, double counting and discovery tokens against schema alone. |
| [File sniffing](https://duckdb.org/docs/stable/guides/performance/file_formats) and union by name | Preview a pinned import mapping and show changed types, missing fields and rejected rows before combining harness versions. | Inject renamed fields, mixed units and malformed lines. Fail on silent coercion or loss. |
| [Query profiling](https://duckdb.org/docs/current/dev/profiling) | Separate a preflight estimate from a measured receipt with row counts, bytes, elapsed time, model work and truncation. Mark unavailable counters unknown. | Check predicted and actual work separately. Test a runaway join and cancellation. |
| [As-of joins](https://duckdb.org/docs/stable/sql/query_syntax/from) | Resolve the last known configuration at an event within the same run and branch. Return the matched event ID and age. | Test tied clocks, branch changes, late records and absent predecessors. Reject future leakage. |
| [Repeatable sampling](https://duckdb.org/docs/stable/sql/samples) | Sample whole runs with a seed, stratify by harness and retain exact inclusion IDs and weights. | Replay after row reordering and compare estimates to a known population with unequal run lengths. |

Reuse the [query execution work in #38](https://github.com/cercova-studios/sqlite-vec/issues/38) as background. This track grants no permission to inspect private sessions, publish trace content, install dependencies or change the default build.
