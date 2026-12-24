# From retrieval to a verified task outcome

Can an agent locate the right evidence, validate it at the point of use, make the intended change and independently demonstrate that the task succeeded?

[End-to-end outcome verification, #143](https://github.com/cercova-studios/sqlite-vec/issues/143) owns that decision and the cross-component report. [#5](https://github.com/cercova-studios/sqlite-vec/issues/5) tracks the broader datastore queue. This page records the coordination agreement of 22 December 2026. The four workstreams accepted a study-level mapping over existing artifacts. No runtime schema or API change is implied.

## Current baseline and ownership

Use [`6403b36`](https://github.com/cercova-studios/sqlite-vec/commit/6403b36be7abc242103acb7ce826313a114ef788) as the source reference for the next integration freeze. This main revision contains the [retrieval consolidation](https://github.com/cercova-studios/sqlite-vec/pull/182), [question-aware trace selection](https://github.com/cercova-studios/sqlite-vec/pull/198), and [opt-in v3 transport](https://github.com/cercova-studios/sqlite-vec/pull/163). Prior measurements keep their exact build, route and workload pins. See the [baseline refresh and evidence crosswalk](https://github.com/cercova-studios/sqlite-vec/issues/143/artifacts/2) for each claim and its missing verification.

| Workstream | Accountable owner and handoff | Current scope |
|---|---|---|
| Retrieval | [#127](https://github.com/cercova-studios/sqlite-vec/issues/127) retrieval owner supplies coverage, pagination and revision-checked citations. [#128](https://github.com/cercova-studios/sqlite-vec/issues/128) C compatibility work is closed. | Use merged vecsearch for the committed Python identifier profile. Keep [#142](https://github.com/cercova-studios/sqlite-vec/issues/142)'s negative compact-search result visible. The M2 ranking and packing lane supplies research evidence through [#216](https://github.com/cercova-studios/sqlite-vec/issues/216). |
| Integrity | [#143](https://github.com/cercova-studios/sqlite-vec/issues/143) owns the remaining integrity work, taken over from [#68](https://github.com/cercova-studios/sqlite-vec/issues/68): admission, authority, cutoff, restore and contention evidence, plus any decision to lift the strict live hold. | Local immutable exact-flat reuse is qualified on the [#215](https://github.com/cercova-studios/sqlite-vec/issues/215) profile. The opt-in CLI and MCP entry points merged in [#220](https://github.com/cercova-studios/sqlite-vec/pull/220) for macOS arm64. Independent authority custody remains open. Strict live retrieval stays on hold after [#210](https://github.com/cercova-studios/sqlite-vec/issues/210) missed its read gates. |
| Trace selection and eligibility | Trace integration lead owns selection and stale rejection. [#74](https://github.com/cercova-studios/sqlite-vec/issues/74) owns durability and screening, with first reservation for [#100](https://github.com/cercova-studios/sqlite-vec/issues/100). TA-3 owns independent trace verification and sealed delivery to outcomes. | Reuse pinned question-aware selection and v3 receipts in scope. Keep prospective natural transfer and durability qualification distinct. |
| Receipt cost | [#143](https://github.com/cercova-studios/sqlite-vec/issues/143) owns future timing comparisons, taken over from the completed [#75](https://github.com/cercova-studios/sqlite-vec/issues/75). TA-4 owned the historical comparison. A fresh timing slot has no confirmed owner. | Reuse the qualified [#141](https://github.com/cercova-studios/sqlite-vec/pull/141) profile unchanged where applicable. Assign one timing owner before a changed comparison and require independent recalculation. |
| Outcomes | [#143](https://github.com/cercova-studios/sqlite-vec/issues/143) owns cross-lane evidence, independent grading, failure attribution and the final integration decision. Component owners retain release decisions. | The selective-repair series is complete and its pilot is on hold. The independent grading session owns preparation for the separate trace-store versus full-journal answer comparison. Its metadata screen found four candidates per harness before reservations and none available after preserving [#100](https://github.com/cercova-studios/sqlite-vec/issues/100) priority. |
| Evidence verifier | The [#74](https://github.com/cercova-studios/sqlite-vec/issues/74) verifier follow-up was independently authored and scored in [#217](https://github.com/cercova-studios/sqlite-vec/issues/217). | The deterministic rule failed the claim-and-evidence-only holdout. Reuse its failure cases as controls. |

### Case walk and remaining verification

- **Complete window.** The original direct CLI recorded four ordered observations in 680 B. The child failed. Parent, recovery and independent task outcome remain unknown. [#74 complete window](https://github.com/cercova-studios/sqlite-vec/issues/74/artifacts/6)
- **Refused delivery.** The original canonical MCP run exchanged 636–641 B, delivered zero, and recorded 6,827 B startup separately. The row supplies no underlying coverage or task outcome. The pinned v3 stale control independently refused with zero final bytes. [#74 refusal](https://github.com/cercova-studios/sqlite-vec/issues/74/artifacts/7) · [#207 v3 receipts](https://github.com/cercova-studios/sqlite-vec/issues/207/artifacts/2)
- **Before a joined run.** Pin binaries, flags, source prefix, reserved cohorts and cutoff. Link each attempt's paginated retrieval, authority check, disposition and actual readback to its independent verdict. The existing historical cases carry separate identities. Their costs and results stay with their original profiles. A fresh timing comparison needs one confirmed owner. [Full crosswalk](https://github.com/cercova-studios/sqlite-vec/issues/143/artifacts/2)

## Integration order

1. **Pin the common run.** Use the source reference above and record candidate commits, binaries, source snapshots, workload and flags. Requalify the combined candidate where it differs. The earlier `9546c8e` baseline is retained for historical #141 evidence.
2. **Work in parallel.** Retrieval addresses truncation. Integrity tests progress and authority with the #128 owner. Trace preserves existing selection and receipt checks while screening cohorts. Outcomes has reviewed the complete and refused mappings and still owns hidden checks and the joint task manifest. Do not consume a reserved holdout during development.
3. **Freeze the joint study.** Create one experiment issue with the task manifest digest, cutoffs, independent labels, comparator, thresholds, missing-data policy and owners before scoring. Use paired tasks with hidden answers. Separate diagnostic controls from natural cases. Any missing lane limits the claim.
4. **Reconcile the result.** Follow each attempt from cited source through validation, action, readback and an independent check. Report attempts, successes, unknowns and failures by stage, including retries and busy responses. Publish redacted replay instructions, receipts and gate decisions through issue artifacts. Link the result to #143 and the relevant component issues.

## Current gates

- **The compact lexical cost and quality gates remain open.** The standalone search-lab adapter was retired by merged [PR #182](https://github.com/cercova-studios/sqlite-vec/pull/182). [#142](https://github.com/cercova-studios/sqlite-vec/issues/142) verified 55 citations but scored 23/24 against grep's 24/24 and used 2.89 times its tokens. The fresh comparison requires at least 21/24, parity or better, no extra answer calls, at most 125% of grep's tokens and complete audit accuracy. Local candidates 6374230 and f20251a are separate from the baseline.
- **Strict retrieval remains on hold.** [#140 measurements](https://github.com/cercova-studios/sqlite-vec/issues/140/artifacts/4) include 540 busy responses and zero successful reads in the continuous write burst. Report unrestricted writers and simultaneous rollback of data and authority separately. Never count a busy response as a successful read.
- **Trace receipts shipped within their measured scope.** See [#75 protocol](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/12) and [results](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/13). Keep all 16 comparisons and the 10% p95 and peak memory gates. The replacement cohort limits generalization. Physical power-loss qualification and prospective transfer remain open. The last #74 screen found 0/10 eligible sessions for each harness after reservations.
- **Outcomes remain open.** [#118](https://github.com/cercova-studios/sqlite-vec/issues/118) showed that a faithfully executed plan can be wrong. [#123](https://github.com/cercova-studios/sqlite-vec/issues/123) observed no natural adjacent-line errors. Neither counts as fresh outcome qualification.

[Question-aware stopping in #178](Trace-Analytics#question-aware-stopping) separated evidence delivery from prompt selection. Record the source read required by the local index, whether the requested facts were available, and whether the resulting write passed independent readback. The 18 synthetic tasks exercise incident updates with known wording. Natural task performance remains open.

## Controlled trace-to-action run

On 12 synthetic two-service updates, local index plus native focus verified **12/12** outcomes at **1 KiB over MCP**, using **806 B per task** plus separate local reads. The packet route delivered incomplete evidence and stopped before the write on every normal task. The two routes both verified 12/12 on CLI at 1 and 4 KiB and on MCP at 4 KiB. The experiment used the pinned #198 release and one disposable SQLite authority.

Each attempt links the trace snapshot, source prefix, transport costs, validation, action and readback to the independent grade. Both executions matched on all non-timing fields. Seven deliberately wrong plans wrote their proposed values and failed the independent outcome check. Refusals changed no target values. A control stopped by the transport budget cannot verify the action guard it never reached.

The controlled run covers deterministic local execution. Independent authority across restore (#143), natural-session transfer and model-generated repairs remain open. The selective-repair pilot stays on hold. [Report and protocol](https://github.com/cercova-studios/sqlite-vec/issues/143/artifacts/3) · [Receipts part 1](https://github.com/cercova-studios/sqlite-vec/issues/143/artifacts/4) · [Receipts part 2](https://github.com/cercova-studios/sqlite-vec/issues/143/artifacts/5)

## Executing a cited patch

In [#167](https://github.com/cercova-studios/sqlite-vec/issues/167), a deterministic executor used a pinned citation to read a proposed patch from a local synthetic journal. It checked the filename and both exact preimages, applied the edits to a disposable Python module and read back the result. The outcome owner graded the sealed files with hidden tests.

| Standalone MCP | Citation bytes per main task | Correct tasks |
|---|---:|---:|
| v3 at 1 KiB | 904 | 12/12 |
| Named v1 at 1 KiB | 619 per refusal | 0/12 |
| Named v1 at 4 KiB | 1,234 | 12/12 |

Each successful task also read 943–990 local record bytes. The citation budget excludes those reads, setup, action and grading. Each arm made one call per case. No model generated a patch. The comparison measures execution of a prior plan with known evidence IDs.

Five separate controls explain why the verdict needs independent evidence. The two delivery-capable arms withheld edits on stale snapshots, truncated local evidence, simulated executor contention and a target mismatch. Both applied a deliberately wrong plan that failed grading. A budget refusal upstream cannot verify a downstream guard. Recovery remains unknown. Discovery, natural sessions and the full joint study remain open.

## Controlled cross-file repair comparison

All three policies missed the frozen JSON-only gate on six new synthetic two-file tasks. Most replies wrapped their JSON in Markdown fences. The question-aware arm used fewer tokens, with zero verified successes under the original contract.

| Policy | Strict success | Charged tokens | Success with a single JSON fence allowed | Tokens per success with fence allowed |
|---|---:|---:|---:|---:|
| Full context | 0/6 | 6,748 | 4/6 | 1,687.00 |
| Evidence-first | 0/6 | 6,740 | 3/6 | 2,246.67 |
| Question-aware | 0/6 | 1,213 | 4/6 | 303.25 |

The fence-only comparison was a post-run sensitivity check on the same 18 sealed outputs. Question-aware retrieval preserved all four full-context successes there. Each attempt used verified 904-byte trace delivery. The host checked cited source revisions, guarded publication of both edits in disposable SQLite state and graded readback with frozen behavioral tests. The fixture author also wrote those tests. Real-session and strict live authority qualification remain open.

[Report](https://github.com/cercova-studios/sqlite-vec/issues/143/artifacts/6) · [Offline grading replay](https://github.com/cercova-studios/sqlite-vec/issues/143/artifacts/7)

## Evidence contract v0

Use this as a crosswalk when joining existing reports. Keep the original record and link to it. A field may be an artifact reference. Mark missing evidence **unknown** with a reason. Mark **not applicable** only when the operation does not require that field. Never substitute zero for missing costs. Keep paths, private prompts, source text and journals local.

| Group | Record or reference |
|---|---|
| Identity and lineage | Study, run, task, attempt, parent and explicit corrective link when present. Include component revision, configuration, artifact digest and locator. Preserve [#73](https://github.com/cercova-studios/sqlite-vec/issues/73) lineage. Chronology alone cannot establish a corrective link. |
| Source and time | Resource, revision or generation, snapshot, source prefix digest, cutoff, observation ID and byte or line locator. IDs are local to a snapshot. Revalidate across revisions. |
| Retrieval and coverage | Query scope, candidate limits, page or continuation, truncation, expected and missing IDs, gaps, and citation verification. Record complete, partial or unknown coverage independently of the outcome. |
| Integrity | Writer boundary, restore authority, validation point, generation observed there and disposition including stale, busy, refused or unavailable. Preserve retries and any fallback explicitly. |
| Intent and action | Selected target and intended change if known, requested operation, observed status, actual readback and receipt reference. Track whether the plan matched the effect independently of the task. |
| Outcome | Independent oracle identity and version, expected behavior, observed verdict, supporting evidence and limitations. Record recovery only with a supported corrective link and verified success for that claim. A verified edit alone cannot establish task recovery. |
| Cost | Measurement boundary, baseline, workload, sample count, aggregation and units. Separate cumulative transfer bytes, local reconstruction, execution, inference tokens, setup and audit. Include tokenizer identity, calls and per-comparison gates. Label estimates separately. |
| Eligibility | Cohort type, cutoff, reservations, eligibility rules and exclusion counts. Development replay cannot satisfy a prospective holdout. |
| Durability | Interruption type, last confirmed operation, recovered position, consumer effect count and acknowledgement state. Distinguish process termination, simulated storage faults and independently witnessed physical cuts. |

## How to interpret a handoff

- A verified citation on a truncated page supports the returned span. Record partial coverage. A claim that there are no other matches remains unknown.
- A write matching a pinned plan can coexist with a failed hidden test. Record the plan as matched and the task as failed. A missing independent check leaves task success unknown.
- If a pinned source changes, retain the original observation and open a new validation record. Never silently carry an observation ID to another snapshot.

Use component issues for changes to individual gates. Use #143 for dependencies and the resulting decision. Reuse pinned measurements for unchanged builds and workloads. Coordinate a new timing slot before rerunning changed comparisons.

### Trace-specific rules

The [trace identity, cutoff and recovery rules](Trace-Analytics#evidence-identity-cutoff-and-recovery) govern trace rows. [#73](https://github.com/cercova-studios/sqlite-vec/issues/73) established synthetic lineage only.

1. Within a snapshot use scope, snapshot, run and event ID. Across rebuilds recheck authorization, harness, session, record byte offset, length and digest, plus observation kind and ordinal. Pin each source's import format and version, complete-record prefix length and SHA-256. Admit all observations of a record before deriving links. Rebuild the cutoff because a later record can revoke a link.
2. Preserve observation order, omissions, guard result and delivery disposition. Complete coverage can leave the outcome unknown. A child failure does not decide its parent. Require an explicit corrective link and verified success by cutoff. Record [#100](https://github.com/cercova-studios/sqlite-vec/issues/100) target provenance as declared, parsed or literal. Matching a target does not establish access, a read or intent. Keep controller-supplied links confined to controlled studies.
3. Count the outer request, both framed directions including errors, retries and continuations, and the final delivery once. Report discovery and startup separately. Receipt logical bytes overlap those counts. Never add them to transfer bytes or infer end-to-end cost from them. Packed v2 remains opt-in. Standalone MCP qualification for expanded named JSON at 1 KiB remains open.
4. For each of the 16 qualified #75 comparisons, the unrounded on/off ratios for warm p95, peak client RSS and peak server RSS must each be strictly below 1.10. Averages cannot compensate for a miss.

See [the mapped examples and expected assertions](https://github.com/cercova-studios/sqlite-vec/issues/143#issuecomment-7966868890) for complete, refused and unlinked cases.

[PR #163](https://github.com/cercova-studios/sqlite-vec/pull/163) adds [standalone MCP v3](Trace-Analytics#standalone-mcp-v3). The public 1 KiB replay used 904 bytes. Record compact envelope bytes separately from local expansion and source reads. A delivered citation establishes neither a correct edit nor task success. Require readback and an independent verdict.

[PR #151](https://github.com/cercova-studios/sqlite-vec/pull/151) adds [exact JSON citation delivery](Trace-Analytics#exact-json-citation-delivery) through a trusted local store. Record the route chosen before I/O. Direct delivery cannot satisfy the standalone MCP 1 KiB requirement. Count any additional forwarding and stop on refusal.

[PR #146](https://github.com/cercova-studios/sqlite-vec/pull/146) adds opt-in [self-contained p1 findings](Trace-Analytics#self-contained-p1-findings). The recipient can decode the returned citations without a local source prefix. Preserve the coverage reason and charge both binary endpoints and the framed exchange. Expanded named JSON over standalone MCP at 1 KiB remains open.

The compact `i1` index in [#141](https://github.com/cercova-studios/sqlite-vec/pull/141) requires the exact local source prefix for reconstruction. Count that local work separately. This path cannot establish self-contained delivery for #74.

## Retrieval preset decisions for #127

The [engine consolidation](https://github.com/cercova-studios/sqlite-vec/issues/127)
candidate ships none of the three legacy presets. The
[Python holdout](https://github.com/cercova-studios/sqlite-vec/issues/169)
qualified definition and call-site retrieval only. The results below describe
earlier implementations. The [Quail follow-ups](https://github.com/cercova-studios/sqlite-vec/issues/39)
belong in engine evaluations. Keep ranking and evidence policy outside the C core.

| Preset | Decision and evidence | What would justify a port |
|---|---|---|
| `cascade15` | Defer. On [48 previously inspected tasks](https://github.com/cercova-studios/sqlite-vec/issues/36), the selector found 40 primary targets and both wider unions found 41. The paired intervals included zero. [MiniLM calibration](https://github.com/cercova-studios/sqlite-vec/issues/39#issuecomment-7269507268) skipped only 1 of 14 reranks at full top-one agreement. | Compare the existing engine ranker with a frozen selector on fresh queries. Hold candidate and model budgets fixed. Report target losses, relevance, model calls and warm p95. |
| `revision_repair` | Keep as a candidate for revision-aware answering. [Quail gates](https://github.com/cercova-studios/sqlite-vec/issues/40) corrected 4 of 4 stale answers with no lost correct answers and no false triggers on 4 controls. Four intended repairs still abstained in both arms. A single imported snapshot lacks the registered cross-revision counterparts that repair needs. | Verify both revisions and their approved anchors before packing. Repeat current and comparison cases at the same packet budget. Check stale rejection, abstentions and unrelated controls. |
| `semantic_match` | Keep the bounded composition as a candidate. [The relationship comparison](https://github.com/cercova-studios/sqlite-vec/issues/39#issuecomment-7300990959) found 12 of 12 exact paths versus 7 for one-hop expansion. The four-hop cap removed a known false positive. The engine exposes witness paths but does not bind ranked hits to graph IDs automatically. | Freeze the hop cap before fresh tests. Verify hit-to-node identity and snapshot scope, then measure exact paths, negative controls, calls, bytes and latency against one-hop expansion. |

### Recovery and integration

The local removal candidate is `54271f5f2908a342c9a60043d7034c6780c6d4dd`.
It has not been merged. Reconcile outstanding investigation work with its owner
before integrating it. Keep the task writer fixture for actor- and mutation-bound
retries and monotonic task revisions. Engine request-ID replay alone does not
establish those guarantees.

The [pinned adapter tree](https://github.com/cercova-studios/sqlite-vec/tree/1e180a8411aaadfb94a86d0d4568cb879736bff2/examples/search-lab)
contains the original [setup](https://github.com/cercova-studios/sqlite-vec/blob/1e180a8411aaadfb94a86d0d4568cb879736bff2/examples/search-lab/README.md),
fixtures, helper sources and conformance tests. Recover it in a separate checkout
to avoid replacing current work. Model files and private inputs are separate.

```sh
git worktree add --detach ../adapter-reference 1e180a8411aaadfb94a86d0d4568cb879736bff2
```
