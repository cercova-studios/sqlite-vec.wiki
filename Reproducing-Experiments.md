# Reproducing experiments

## Adaptive trace selection

### Controlled trace-to-action receipts under #143

The [report and frozen protocol](https://github.com/cercova-studios/sqlite-vec/issues/143/artifacts/3) identify the #198 release and the controlled fixture scope. [Receipt part 1](https://github.com/cercova-studios/sqlite-vec/issues/143/artifacts/4) and [part 2](https://github.com/cercova-studios/sqlite-vec/issues/143/artifacts/5) contain the 152 paired attempt records, independent outcome fields, and original checksums. Reconcile both exports by task, transport and delivery arm. This checks the archived outcomes without running a model or accessing a private trace library. See the [integration decision](Integration-Roadmap#controlled-trace-to-action-run).


For [#178](https://github.com/cercova-studios/sqlite-vec/issues/178), read the [protocol](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/3) and [results](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/5). Download the [grading bundle](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/6) and [paired observations](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/7) as task-replay.json and rows.json. Use the commands in the report to reproduce the [cost and correctness table](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/8) without a GPU. The expected grades SHA-256 is `2de083a421fca6f0a0acdb653f3e67986a2b788971160c5abf11ec9e0223d757`.

For [question-aware stopping](Trace-Analytics#question-aware-stopping), follow the [report and replay commands](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/10). Use the original [packet rows](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/7), [policy and grader](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/11), [frozen predictions](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/12), [local index rows](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/13) and [comparison CSV](https://github.com/cercova-studios/sqlite-vec/issues/178/artifacts/14). This reproduces prompt selection, grading and SQLite readback offline. The CSV SHA-256 is `f1ec0e986b9014c4bbb00c053f16a4d2e90ed6ea199a0daf62640251aed16686`.

## GraphIR and Ladybug compatibility

For the routing trial, apply #189 artifact 28 on `90622e3` to reconstruct tree `8d7ddb7400f6d7fc78aa844f678364b7355a1497`. Decode #189 artifacts 29 and 30 for the frozen 180 attempts, exact grading and tool replay. The comparison reuses six public questions. The report records the matched budget and token accounting. [Routing and token-cost report](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/31).

Use the [Local Context recovery procedure](#recover-the-tested-local-context-checkout) to reconstruct the tested application checkout from the patch attached to #194.

The `90622e3` recovery experiment archives 180 paired Qwen4 attempts in #189 artifacts 25 and 26. The grader and paired comparison can run offline. The schedule freezes six public questions. The first eight pairs ran sequentially and the rest used two workers with ordered ledger append. Follow the archive README for grades, tool replay and optional model-guarded inference. [Tool recovery report](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/27).

Reconstruct the `90622e3` follow-up from `bb1bba3` using #194 artifact 16, #189 artifact 24 and #194 artifact 21 in order. The expected tree is `77fbb1e0f38a93f5d432d9567c4f41ad918e890a`. From the public ledger the default G09 policy exits 1 and `--policy g09-v2` exits 0. The unchanged Local Context arm exits 1. The pinned application integration exits 0. [Local Context and DISTINCT report](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/23).

For the `bb1bba3` follow-up start at the local merged baseline `da3e27a`. Apply #194 artifact 10, #189 artifact 20 and #194 artifact 11 in order. The expected Git tree is `c7a93ee3dbccd4575eb411870e10b95e96b79daa`. The unchanged Local Context test still fails. The declared application integration passes the same test. The generated-case ledger and agent transcripts can be graded offline. [Application compatibility report](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/15) · [Batch and evidence comparison](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/23).

[SDK qualification](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/9) · [Qwen4 comparison](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/19). From `b4d01e8` apply [#194 artifact 1](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/1) and then [#189 artifact 16](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/16) to reproduce `1736be5`. The application and G09 comparisons should both exit 1 for this candidate. The [G09 archive](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/6) and Qwen4 transcripts ([part 1](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/17), [part 2](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/18)) support offline grading. Qwen4 used an installed LM Studio model and a fresh graph. Keep the historical Qwen3.5 runs separate.

[Conversion report](https://github.com/cercova-studios/sqlite-vec/issues/192/artifacts/7) · [Agent comparison](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/15). Reconstruct `54b1af0` first, then apply #192 artifacts 1 and 2 to get `a893048`. Apply the #189 refinement patch to reach `b4d01e8` (tree `22c117706347322c9d88bbdf2504b339724c185b`). Use the frozen scripts for the measured comparisons. The public traces can be regraded without inference. Keep both drivers isolated and use disposable copies only.

For the [integrated development candidate](GraphIR-Roadmap#integrated-development-results) start at main `439b955`. Each report includes the patch order, expected trees and commands. [Agent rehearsal](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/12) · [Index replay](https://github.com/cercova-studios/sqlite-vec/issues/191/artifacts/7) · [Installed wheel](https://github.com/cercova-studios/sqlite-vec/issues/193/artifacts/4). The [blind packets](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/2) and [native traces](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/11) can be regraded without weights. Use the [native grader](https://github.com/cercova-studios/sqlite-vec/issues/189/artifacts/8) for the latter. The original and candidate Python drivers must run in separate environments. These replays leave G08 and G10 sealed.

The [experiment register](GraphIR-Roadmap#experiment-register) tracks thirteen protocols. G01 and G02 used `ladybug==0.22.1` on macOS arm64 with SQLite 3.53.1. Read [the decisions and exclusions](GraphIR-Roadmap#what-the-first-two-studies-established) before reusing evidence.

1. **[G01](https://github.com/cercova-studios/sqlite-vec/issues/155)** — use [the pinned inputs and initial scripts](https://github.com/cercova-studios/sqlite-vec/issues/155/artifacts/2) with CPython 3.14.6. Artifact 3 records the sandbox monitor repair. Use [v3 for applications](https://github.com/cercova-studios/sqlite-vec/issues/155/artifacts/4) and [v4 for the async probe](https://github.com/cercova-studios/sqlite-vec/issues/155/artifacts/5). Earlier observers misclassified decorated calls or coroutine resumes. Preserve independent custody for the indexing workload. The [report](https://github.com/cercova-studios/sqlite-vec/issues/155/artifacts/6) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/155/artifacts/7) separate tests from driver observations.
2. **[G02](https://github.com/cercova-studios/sqlite-vec/issues/156)** — use [the build manifest](https://github.com/cercova-studios/sqlite-vec/issues/156/artifacts/2) and [study.py](https://github.com/cercova-studios/sqlite-vec/issues/156/artifacts/3) on a clean adcc69c checkout with CPython 3.12.13. Regenerate inputs and compare their digest before scoring. The [report](https://github.com/cercova-studios/sqlite-vec/issues/156/artifacts/4) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/156/artifacts/5) include both negative controls and the weight exclusions. Retrieve the harness with `gh issue artifact view 156 3 -R cercova-studios/sqlite-vec --json body | jq -j .body` and follow the manifest for exact bytes.
3. **[G03](https://github.com/cercova-studios/sqlite-vec/issues/157)** — [manifest](https://github.com/cercova-studios/sqlite-vec/issues/157/artifacts/2), [convert.py](https://github.com/cercova-studios/sqlite-vec/issues/157/artifacts/3), [report](https://github.com/cercova-studios/sqlite-vec/issues/157/artifacts/4) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/157/artifacts/5). Run generate then score in fresh scratch. The converter replaces its own published.sqlite. Verify only the declared catalog and mixed-fixture fault cuts.
4. **[G04](https://github.com/cercova-studios/sqlite-vec/issues/158)** — [manifest](https://github.com/cercova-studios/sqlite-vec/issues/158/artifacts/2), [study04.py](https://github.com/cercova-studios/sqlite-vec/issues/158/artifacts/3), [report](https://github.com/cercova-studios/sqlite-vec/issues/158/artifacts/4) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/158/artifacts/5). Run inputs then score, using the pinned extension at ./vec0.dylib. Check all 192 paired outcomes against the oracle.
5. **[G05](https://github.com/cercova-studios/sqlite-vec/issues/159)** — [manifest](https://github.com/cercova-studios/sqlite-vec/issues/159/artifacts/2), [study.py](https://github.com/cercova-studios/sqlite-vec/issues/159/artifacts/3), [report](https://github.com/cercova-studios/sqlite-vec/issues/159/artifacts/4) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/159/artifacts/5). Run inputs into inputs.json then score in fresh scratch with G05_EXTENSION set. Use the [10k](https://github.com/cercova-studios/sqlite-vec/issues/159/artifacts/6) and [1M](https://github.com/cercova-studios/sqlite-vec/issues/159/artifacts/7) samples to check warm reads, writer commits and churn separately.
6. **[G06](https://github.com/cercova-studios/sqlite-vec/issues/160)** — [manifest](https://github.com/cercova-studios/sqlite-vec/issues/160/artifacts/2), [rank.py](https://github.com/cercova-studios/sqlite-vec/issues/160/artifacts/3), [report](https://github.com/cercova-studios/sqlite-vec/issues/160/artifacts/4) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/160/artifacts/5). Use CPython 3.14.6 with NumPy 2.5.5. Run the pinned G02 extension with the manifest commands. The [clustered](https://github.com/cercova-studios/sqlite-vec/issues/160/artifacts/6) and [uniform](https://github.com/cercova-studios/sqlite-vec/issues/160/artifacts/9) development files precede their paired evaluation files (7–8 and 10–11). Use repetitions 1 and 2 for the p95 gates. Each repetition has 400 rows per distribution.
7. **[G07](https://github.com/cercova-studios/sqlite-vec/issues/161)** — [manifest](https://github.com/cercova-studios/sqlite-vec/issues/161/artifacts/2), [study07.py](https://github.com/cercova-studios/sqlite-vec/issues/161/artifacts/3), [report](https://github.com/cercova-studios/sqlite-vec/issues/161/artifacts/4) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/161/artifacts/5). Run `python3 study07.py inputs` then `python3 study07.py score` using CPython 3.12.13 in fresh scratch. Reconcile the [snapshot](https://github.com/cercova-studios/sqlite-vec/issues/161/artifacts/6), [unchecked](https://github.com/cercova-studios/sqlite-vec/issues/161/artifacts/7) and [checked](https://github.com/cercova-studios/sqlite-vec/issues/161/artifacts/8) samples by case, event and boundary. The monitor reports peak sampled active files, excluding the output stream.
8. **[G11](https://github.com/cercova-studios/sqlite-vec/issues/166)** — [manifest](https://github.com/cercova-studios/sqlite-vec/issues/166/artifacts/2), [g11.py](https://github.com/cercova-studios/sqlite-vec/issues/166/artifacts/3), [meter.c](https://github.com/cercova-studios/sqlite-vec/issues/166/artifacts/4), [report](https://github.com/cercova-studios/sqlite-vec/issues/166/artifacts/5) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/166/artifacts/6). Follow the manifest to build the allocator interposer against G02 headers and the original dylib on macOS. Report the raw adjacent-byte failures separately from the discrete prototype.
9. **[G09](https://github.com/cercova-studios/sqlite-vec/issues/164)** — use the [manifest](https://github.com/cercova-studios/sqlite-vec/issues/164/artifacts/2), [generated cases](https://github.com/cercova-studios/sqlite-vec/issues/164/artifacts/3), [application replay](https://github.com/cercova-studios/sqlite-vec/issues/164/artifacts/4) and [transport checks](https://github.com/cercova-studios/sqlite-vec/issues/164/artifacts/5). Reuse G01 extensions, G02 study.py and G03 convert.py. Check the [report](https://github.com/cercova-studios/sqlite-vec/issues/164/artifacts/6) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/164/artifacts/7) for explicit exclusions, reopened records and elapsed time differences.
10. **[G12](https://github.com/cercova-studios/sqlite-vec/issues/181)** — use the [development manifest](https://github.com/cercova-studios/sqlite-vec/issues/181/artifacts/2), [runner](https://github.com/cercova-studios/sqlite-vec/issues/181/artifacts/3) and [development inputs](https://github.com/cercova-studios/sqlite-vec/issues/181/artifacts/4). Preserve the published streaming baseline before replaying the held-out graphs. The [report](https://github.com/cercova-studios/sqlite-vec/issues/181/artifacts/8) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/181/artifacts/9) separate admission probes from timed requests. To check the arithmetic offline, download artifacts 3, 4, 6, 7, 9 and the nine paired CSVs (12–20) with their original names and final LF. Run [verify.py](https://github.com/cercova-studios/sqlite-vec/issues/181/artifacts/11) under CPython 3.12.
11. **[G13](https://github.com/cercova-studios/sqlite-vec/issues/195)** — use the [freeze](https://github.com/cercova-studios/sqlite-vec/issues/195/artifacts/2) for compact signatures and [amendment](https://github.com/cercova-studios/sqlite-vec/issues/195/artifacts/9) for explicit examples. The [report](https://github.com/cercova-studios/sqlite-vec/issues/195/artifacts/12) and [receipts](https://github.com/cercova-studios/sqlite-vec/issues/195/artifacts/13) retain both 98-attempt runs. For offline grading, concatenate artifacts 17–19 for v1 or 20–22 for v2 as trials.jsonl with one LF per record. Use [cases.json](https://github.com/cercova-studios/sqlite-vec/issues/195/artifacts/4), [grade.py](https://github.com/cercova-studios/sqlite-vec/issues/195/artifacts/6) and the corresponding g13.py from artifact 3 or 10. Run the grader then [audit.py](https://github.com/cercova-studios/sqlite-vec/issues/195/artifacts/14) in separate directories. Compare scores with artifacts 15 and 16. No model is needed for this check.

For G03–G05 use the G02 native build with CPython 3.12.13 and SQLite 3.53.1. Only G03 also needs Ladybug 0.22.1. Retrieve artifact 3 using the G02 command with the corresponding issue number and write it to the named script. Verify the script and input digests against artifact 2 before scoring.

### Recover the tested Local Context checkout

The GitHub fork was retired after recovery was verified. The patch from #194 applied to upstream commit `77c42fe4cf69e81b03456400d06d7db3c5aaf139` recreates Git tree `6cfef24a016ff31e50d93c4f04d7f29ca4db3d0f`. This is the file tree of tested commit `d818d6a66ed45deb0c587a1c1949c960dde19e9f`. [Verified patch](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/24) · [Test receipt](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/25).

Use Git, `shasum`, and an authenticated GitHub CLI with `gh issue artifact download` support. The commands print the path to the recovered checkout after both the patch checksum and the Git tree match.

```sh
(
  set -eu
  recovery_dir=$(mktemp -d)
  cd "$recovery_dir"
  gh issue artifact download https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/24 --output local-context.patch
  printf '%s  %s\n' ae8e1443ecdf2973435d03af4eb8d5445a64e04bd3e8f6e483c9c8280ef810aa local-context.patch | shasum -a 256 -c -
  git clone --no-checkout https://github.com/mkhomutskyi/local-context-ladybugdb.git checkout
  git -C checkout -c core.autocrlf=false switch --detach 77c42fe4cf69e81b03456400d06d7db3c5aaf139
  git -C checkout -c core.autocrlf=false apply --index "$recovery_dir/local-context.patch"
  test "$(git -C checkout write-tree)" = 6cfef24a016ff31e50d93c4f04d7f29ca4db3d0f
  printf '%s\n' "$recovery_dir/checkout"
)
```

If you have the local recovery archive, run `shasum -a 256 -c SHA256SUMS` from the archive directory. Run `git clone --mirror fork.bundle restored.git` to restore the original commit and refs offline. Run `git -C restored.git fsck --full` to check the restored Git objects. The archive includes `fork-refs.txt` for ref verification.

To rerun the application tests, use separate Ladybug and GraphIR environments with the pinned extension directory and offline tokenizer cache. Run `python -m pytest -q tests/test_library.py` in each environment. The receipt identifies the wheel by checksum and records the rebuild and reopen results. [Test receipt](https://github.com/cercova-studios/sqlite-vec/issues/194/artifacts/25).

## Trace experiments

Read the [validation sequence](Trace-Analytics#evidence-primitives). Each issue has a protocol in artifact 1. For example, run `gh issue artifact view 73 1 -R cercova-studios/sqlite-vec`.

### Check the controlled CLI holdout

[Study #100](https://github.com/cercova-studios/sqlite-vec/issues/100) tested eight paired designs on fresh Codex and Claude Code CLI sessions. See the [frozen protocol](https://github.com/cercova-studios/sqlite-vec/issues/100/artifacts/1) and [controlled cases, sealed predictions and score check](https://github.com/cercova-studios/sqlite-vec/issues/100/artifacts/2). The public script recomputes the scores. The native journals and binaries remain local. See [scope and open natural-session validation](Trace-Analytics#controlled-cli-holdout).

### Check opaque Codex target declarations

For [#100's declaration follow-up](Trace-Analytics#opaque-codex-target-declarations), keep two cohorts separate. [Protocol A](https://github.com/cercova-studios/sqlite-vec/issues/100/artifacts/3) and the [original failure](https://github.com/cercova-studios/sqlite-vec/issues/100/artifacts/4) explain why relative reads were lost. Replaying those inputs after the fix is a regression check. [Protocol B](https://github.com/cercova-studios/sqlite-vec/issues/100/artifacts/5) and the [fresh results and score script](https://github.com/cercova-studios/sqlite-vec/issues/100/artifacts/6) cover eight new paired designs. Use the case indices to compare the entire ordered evidence list. The public script checks recorded predictions. The CLI journals and binaries remain local.

[PR #106](https://github.com/cercova-studios/sqlite-vec/pull/106) merged into #87 at `bdfda43`. Use [artifact 7](https://github.com/cercova-studios/sqlite-vec/issues/100/artifacts/7) for the build hashes, controls and replay results. Use `a896b8a` for the original candidate or `bdfda43` for the integrated replay. Run `cargo test --release --frozen -p trace-store -p trace-mcp` from `engine/`. With access to the pinned inputs, compare the complete reports and ordered citations against each cohort separately. This replay counts no new natural sessions.

### Verify recovery and diagnostic novelty

The [P0 decision](Trace-Analytics#recovery-and-diagnostic-novelty) uses the same five private prefixes as #95. Use the [recovery protocol](https://github.com/cercova-studios/sqlite-vec/issues/97/artifacts/1) and [results](https://github.com/cercova-studios/sqlite-vec/issues/97/artifacts/2) to distinguish explicit retries from operation corrections. Use the [novelty protocol](https://github.com/cercova-studios/sqlite-vec/issues/98/artifacts/1) and [results](https://github.com/cercova-studios/sqlite-vec/issues/98/artifacts/2) to distinguish activity from relevant new evidence. Python, indexed SQLite and DuckDB agreed on temporal controls at six cutoffs. The reports include aggregate counts and the SQL control. Exact replay requires the retained private inputs.

### Find failures across real sessions

[Issue 95](https://github.com/cercova-studios/sqlite-vec/issues/95) compares a targeted JSONL scan with trace-store when failure locations are unknown. The [protocol](https://github.com/cercova-studios/sqlite-vec/issues/95/artifacts/1) and [aggregate results](https://github.com/cercova-studios/sqlite-vec/issues/95/artifacts/2) cover five real sessions. Both found 74 failures. The common source verifier supported one operation-level recovery on the development cohort. The private inputs are excluded from the public record.

### Investigate a known tool call

[Issue 94](https://github.com/cercova-studios/sqlite-vec/issues/94) compares trace-store, CASS view, Sessionlog with a source read, and a direct journal read on 24 synthetic Codex and Claude Code cases. The [protocol and harness](https://github.com/cercova-studios/sqlite-vec/issues/94/artifacts/1) start from a known call. The [results and samples](https://github.com/cercova-studios/sqlite-vec/issues/94/artifacts/2) cover cited answers, context, calls, latency and peak memory. All four workflows answered every case correctly. Trace-store returned the fewest tokens. The direct read was fastest. The comparison excludes discovery and positive recovery cases.

### A9.4 guarded windows

The [qualification decision](Trace-Analytics#guarded-evidence-windows) covers the mandatory reader and direct citation delivery. Use [artifact 6](https://github.com/cercova-studios/sqlite-vec/issues/74/artifacts/6) for the synthetic fixture, build hashes, direct replay commands and raw paired samples. Artifact 5 covers the earlier pilot.

For [standalone MCP v3](Trace-Analytics#standalone-mcp-v3), use [artifact 10](https://github.com/cercova-studios/sqlite-vec/issues/74/artifacts/10) at `fb05901`. Verify SHA-256 `76860f63d328d7c4ea85b820bf8d383fe46da8d53b529f73d60afbc3c88722a4`. The replay checks the compact envelopes, framed bytes and exact local expansion.

For [exact JSON citation delivery](Trace-Analytics#exact-json-citation-delivery), [artifact 9](https://github.com/cercova-studios/sqlite-vec/issues/74/artifacts/9) includes a public replay on [#151](https://github.com/cercova-studios/sqlite-vec/pull/151). It measures direct delivery and standalone modern MCP separately. The direct route requires a trusted local store.

For [self-contained p1 findings](Trace-Analytics#self-contained-p1-findings), [artifact 8](https://github.com/cercova-studios/sqlite-vec/issues/74/artifacts/8) includes a runnable public demo and byte counts for both transports. Use the merge revision from [#146](https://github.com/cercova-studios/sqlite-vec/pull/146). Check coverage as well as the byte total.

For [opt-in packed MCP](Trace-Analytics#opt-in-packed-mcp), use [artifact 7](https://github.com/cercova-studios/sqlite-vec/issues/74/artifacts/7) and [PR #92](https://github.com/cercova-studios/sqlite-vec/pull/92) at `d18ed70`. The public fixture checks framing and guards. The real-trace results are aggregates from private inputs. [Issue #74](https://github.com/cercova-studios/sqlite-vec/issues/74) remains open for the cumulative 1 KiB canonical JSON budget on modern MCP.

```sh
gh issue artifact download 74 6 -R cercova-studios/sqlite-vec -O windows.md
shasum -a 256 windows.md
```

Expect SHA-256 `0917cbd34928a4cf8c4c4def51e32bb00834e2db0fb560048b90236782123f65`. The direct replay should return the same 487-byte citation document. Include actual argument lengths and framing when comparing total bytes.

### Related experiments

For #73 and #74, read the [identity, cutoff and recovery rules](Trace-Analytics#evidence-identity-cutoff-and-recovery) before freezing the oracle. Record the artifact version and hash with the input manifest. Replay each verified source prefix before comparing links or packets.

- Model-free investigation — [A9.3 #73](https://github.com/cercova-studios/sqlite-vec/issues/73) lineage and [A9.4 #74](https://github.com/cercova-studios/sqlite-vec/issues/74) evidence windows.
- Conditional on a demonstrated need and independent labels — [A12.1 #76](https://github.com/cercova-studios/sqlite-vec/issues/76) regrading and [A12.2 #77](https://github.com/cercova-studios/sqlite-vec/issues/77) selective predicates.

## Completed experiments

| Experiment | Result | Reproduction |
| --- | --- | --- |
| [M1 · Conditional semantic retrieval #168](https://github.com/cercova-studios/sqlite-vec/issues/168) at `fb059016` | Unique metadata plus an FTS leader match skipped 662 of 743 controlled code embeddings without judged losses. A score gap alone lost SciFact evidence. | [Report](https://github.com/cercova-studios/sqlite-vec/issues/168/artifacts/17) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/168/artifacts/16) |
| [M1.1 · Agent task success #171](https://github.com/cercova-studios/sqlite-vec/issues/171) | Both arms completed 3/58 citation tasks. In a separate file selection test, M1 completed 48/48 checked edits versus 46/48 for hybrid. | [Report](https://github.com/cercova-studios/sqlite-vec/issues/171/artifacts/14) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/171/artifacts/13) |
| [M1.2 · Verified repairs #174](https://github.com/cercova-studios/sqlite-vec/issues/174) | Qwen4 restored 4/12 primary tasks with M1 and 5/12 with hybrid. Both retrieved every required file. Only two primary prompts changed. | [Report](https://github.com/cercova-studios/sqlite-vec/issues/174/artifacts/19) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/174/artifacts/20) |
| [M1.3 · Controlled cross-file misses #175](https://github.com/cercova-studios/sqlite-vec/issues/175) | M1 skipped 7/9 embeddings but recovered both files on 1/9 synthetic alias tasks versus 3/9 for hybrid. Neither consistently repaired a task. | [Report](https://github.com/cercova-studios/sqlite-vec/issues/175/artifacts/23) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/175/artifacts/15) · [Paired control](https://github.com/cercova-studios/sqlite-vec/issues/175/artifacts/18) |
| [M1.4 · Alias-aware caller discovery #200](https://github.com/cercova-studios/sqlite-vec/issues/200) | Dependency expansion recovered both files in 9/9 constructed tasks versus 3/9 for saved hybrid rankings. The revised prototype missed five positive control lines. | [Report](https://github.com/cercova-studios/sqlite-vec/issues/200/artifacts/23) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/200/artifacts/22) |
| [M1.4a · Natural Python callers #204](https://github.com/cercova-studios/sqlite-vec/issues/204) | Expansion recovered two additional caller files across 1,009 observations. Three negative controls produced false links. | [Report](https://github.com/cercova-studios/sqlite-vec/issues/204/artifacts/28) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/204/artifacts/27) |
| [M1.4b · Decorators and mutable bindings #209](https://github.com/cercova-studios/sqlite-vec/issues/209) | Decorator expansion recovered 103 missing observations without losses. The combined resolver still made one false link on the primary controls. | [Report](https://github.com/cercova-studios/sqlite-vec/issues/209/artifacts/19) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/209/artifacts/18) |
| [M1.4c · Module escape abstention #211](https://github.com/cercova-studios/sqlite-vec/issues/211) | Module-wide abstention removed the tested false links and preserved coverage on the saved corpus. It missed two additional valid control sites. | [Report](https://github.com/cercova-studios/sqlite-vec/issues/211/artifacts/13) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/211/artifacts/12) |
| [M1.5 · Held-out verified repairs #213](https://github.com/cercova-studios/sqlite-vec/issues/213) | Expansion provided both required files on 7/7 versus 5/7 tasks. Verified attempts rose from 1/21 to 2/21 with higher cost and no stable successes. | [Report](https://github.com/cercova-studios/sqlite-vec/issues/213/artifacts/19) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/213/artifacts/18) |
| [M2.1 · Progressive ranking #216](https://github.com/cercova-studios/sqlite-vec/issues/216) | Both top-15 shortlists scored 60.6% fewer pairs. Full union delivered 9/62 complete packets versus 8/62 for both shortlists. | [Report](https://github.com/cercova-studios/sqlite-vec/issues/216/artifacts/23) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/216/artifacts/11) |
| [M2.2 · Compact source windows #219](https://github.com/cercova-studios/sqlite-vec/issues/219) | Compact RRF top-15 packets improved from 8/62 to 22/62 at the same cap, with one paired loss and higher packing time. | [Report](https://github.com/cercova-studios/sqlite-vec/issues/219/artifacts/14) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/219/artifacts/6) |
| [M2.3 · Syntax anchors and cached packing #221](https://github.com/cercova-studios/sqlite-vec/issues/221) | Syntax raised both top-15 rankings from 22 to 26 complete packets with no complete losses. Cached counting preserved every exact-count packet. | [Report](https://github.com/cercova-studios/sqlite-vec/issues/221/artifacts/18) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/221/artifacts/8) |

The following search experiments used [9de54f4](https://github.com/cercova-studios/sqlite-vec/tree/9de54f401c8d223aeb258c181b2b136d0add7393). They left the runtime defaults unchanged.

| Experiment | Result | Reproduction |
| --- | --- | --- |
| [E1 · Shared hybrid eligibility #83](https://github.com/cercova-studios/sqlite-vec/issues/83) | Sharing eligible IDs reduced the geometric mean of cell p95s by 7.52% on synthetic data, below the 10% target. | [Harness](https://github.com/cercova-studios/sqlite-vec/issues/83/artifacts/3) · [Repeat measurements](https://github.com/cercova-studios/sqlite-vec/issues/83/artifacts/5) |
| [E2 · Exact search by eligible row count #84](https://github.com/cercova-studios/sqlite-vec/issues/84) | Fixed flat `MATCH` with scalar fallback on cutoff ties beat the adaptive policy overall. The policy also exceeded the per-cell regression limit. | [Harness](https://github.com/cercova-studios/sqlite-vec/issues/84/artifacts/3) · [Repeat measurements](https://github.com/cercova-studios/sqlite-vec/issues/84/artifacts/5) |
| [E2.1 · Rust adapter qualification #86](https://github.com/cercova-studios/sqlite-vec/issues/86) | Guarded `MATCH` reduced warm p95 by 36.85% across cells. All three methods agreed, but two queries failed the independent float64 ordering check. See [strict retrieval #68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay and offline analysis](https://github.com/cercova-studios/sqlite-vec/issues/86/artifacts/7) · [Counterexamples](https://github.com/cercova-studios/sqlite-vec/issues/86/artifacts/6) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/86/artifacts/8) |
| [E2.2 · Numerical precision #90](https://github.com/cercova-studios/sqlite-vec/issues/90) | Integer keys matched all 148 orderings per build. Both float64 methods matched all 46 fixture and control queries but missed 37 adversarial orderings. | [Source](https://github.com/cercova-studios/sqlite-vec/issues/90/artifacts/2) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/90/artifacts/5) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/90/artifacts/6) |
| [E2.3 · Strict flat `MATCH` #91](https://github.com/cercova-studios/sqlite-vec/issues/91) | Integer ranking corrected both E2.1 counterexamples. The geometric mean of warm p95 latencies rose 26.00% on NEON and 22.82% on the generic build. Keep this implementation as an offline reference for [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Patch and harness](https://github.com/cercova-studios/sqlite-vec/issues/91/artifacts/2) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/91/artifacts/5) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/91/artifacts/6) |
| [E2.4 · Adaptive precision #104](https://github.com/cercova-studios/sqlite-vec/issues/104) | Exact selection matched the integer reference. Warm p95 fell 31.65% on NEON and 32.36% on the generic build versus stock on one arm64 host. SQL tie order remains open for [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Error bound](https://github.com/cercova-studios/sqlite-vec/issues/104/artifacts/6) · [Replay](https://github.com/cercova-studios/sqlite-vec/issues/104/artifacts/7) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/104/artifacts/8) |
| [E2.5 · Exact SQL order #109](https://github.com/cercova-studios/sqlite-vec/issues/109) | Explicit exact_rank with SQLite sorting fixed all 20 join ordering failures per build. Warm p95 fell 29.80% on NEON and 35.01% on generic macOS arm64 versus stock. This variant advanced to #110. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/109/artifacts/5) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/109/artifacts/6) |
| [E2.6 · Local portability #110](https://github.com/cercova-studios/sqlite-vec/issues/110) | The #109 winner with guarded portable arithmetic cut warm p95 by 30.67% on NEON and 34.31% on generic macOS arm64. Integer fallback preserved order at higher cost. Linux and Wasm selector probes passed. Native Intel, Windows and full cross-platform qualification remain open. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/110/artifacts/5) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/110/artifacts/6) |
| [E3.1 · IVF recall and probe counts #112](https://github.com/cercova-studios/sqlite-vec/issues/112) | At k=10, probing half the lists recovered 99.28% of SciFact and 96.39% of WANDS neighbors. All probes still failed every ordered collision control at k=10. The frozen indexes supplied #113. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/112/artifacts/7) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/112/artifacts/8) |
| [E3.3 · Certified IVF pruning #113](https://github.com/cercova-studios/sqlite-vec/issues/113) | Bounded and exhaustive IVF matched exact flat on 1,932 comparisons each. Bounded warm p95 regressed 16.83% on SciFact, 14.36% on WANDS and 43.75% on VEC16. Keep exact flat for strict retrieval. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/113/artifacts/7) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/113/artifacts/8) |
| [E3.2 · Adaptive IVF probing and reranking #116](https://github.com/cercova-studios/sqlite-vec/issues/116) | No policy passed both gates. Progressive probing reached 99.874% recall at 2.24× flat warm p95. Exact reranking recovered none of the 21 missed primary neighbors. All were in unvisited clusters. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/116/artifacts/9) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/116/artifacts/10) |
| [E4.1 · Explicit exact flat selection #119](https://github.com/cercova-studios/sqlite-vec/issues/119) | Both builds passed 736 SQL checks and 832 paired CLI/MCP requests combined. The adaptive implementation advanced to #120. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/119/artifacts/5) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/119/artifacts/6) |
| [E4.2 · Local exact flat qualification #120](https://github.com/cercova-studios/sqlite-vec/issues/120) | Warm p95 fell 33.6% by geometric mean across 14 workloads. Hold release. The generated C file failed to compile without extra headers in both modes. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/120/artifacts/4) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/120/artifacts/5) |
| [E4.3 · Exact flat packaging #124](https://github.com/cercova-studios/sqlite-vec/issues/124) | Single-file C, static and loadable builds, Rust, Python and the relocated experimental bundle passed locally. Warm p95 fell 33.5% by geometric mean. The frozen package advanced to #125. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/124/artifacts/5) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/124/artifacts/6) |
| [E4.4 · Local packaged exact qualification #125](https://github.com/cercova-studios/sqlite-vec/issues/125) | macOS ARM64 passed the repeat with 34.0% lower geometric mean warm p95. SQLite version checks and iOS simulator smoke passed. Linux and Wasm have selector evidence only. Wider release remains open. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/125/artifacts/4) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/125/artifacts/5) |
| [E5.1 · Strict identity #130](https://github.com/cercova-studios/sqlite-vec/issues/130) | Adaptive exact flat matched 2,564 cases and 28 answer digests. All 41 rejection checks passed. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/130/artifacts/5) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/130/artifacts/7) |
| [E5.2 · Dedicated observer #131](https://github.com/cercova-studios/sqlite-vec/issues/131) | Reusing a private connection reduced local median warm p95 from 204.2 to 66.4 µs. Both arms passed concurrent invalidation and crash checks. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/131/artifacts/3) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/131/artifacts/6) |
| [E5.3 · Engine publication #132](https://github.com/cercova-studios/sqlite-vec/issues/132) | A separate engine write changed the nearest result without advancing the authority. Use the observer for pinned generations. Live freshness requires coordinated writers. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/132/artifacts/5) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/132/artifacts/8) |
| [E6.1 · Transactional generation coverage #133](https://github.com/cercova-studios/sqlite-vec/issues/133) | A separate retrieval epoch covered tier optimization and preserved public write revisions. Extending sequence changed the next revision after a rebuild. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/133/artifacts/4) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/133/artifacts/8) |
| [E6.2 · Strict live retrieval #134](https://github.com/cercova-studios/sqlite-vec/issues/134) | All 2,564 cases matched. Warm p95 reached 1.235× baseline by geometric mean and exceeded both latency gates. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/134/artifacts/4) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/134/artifacts/6) |
| [E6.3 · Writer coordination #135](https://github.com/cercova-studios/sqlite-vec/issues/135) | A stock writer bypassed the epoch. Two restored branches shared a token with different contents. Hold live integration. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/135/artifacts/3) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/135/artifacts/8) |
| [E7.1 · Writer enforcement #137](https://github.com/cercova-studios/sqlite-vec/issues/137) | Restricted children could not commit seven tested mutations. Unrestricted writers still bypassed checks. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/137/artifacts/2) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/137/artifacts/7) |
| [E7.2 · Restore identity #138](https://github.com/cercova-studios/sqlite-vec/issues/138) | Content verification distinguished divergent copies. Rolling both stores back revived old approval. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/138/artifacts/2) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/138/artifacts/4) |
| [E7.3 · Native freshness #139](https://github.com/cercova-studios/sqlite-vec/issues/139) | Local owner guard passed initial uncontended p95 gates for reads and writes. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/139/artifacts/3) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/139/artifacts/7) |
| [E7.4 · Integrated qualification #140](https://github.com/cercova-studios/sqlite-vec/issues/140) | All 2,564 Q requests matched. No reads completed during continuous write bursts in either run. Hold live integration. See [#68](https://github.com/cercova-studios/sqlite-vec/issues/68). | [Replay](https://github.com/cercova-studios/sqlite-vec/issues/140/artifacts/2) · [Results](https://github.com/cercova-studios/sqlite-vec/issues/140/artifacts/5) |

- [A9.5 execution receipts #75](https://github.com/cercova-studios/sqlite-vec/issues/75) passed both 10% overhead limits for the experimental SQLite host on frozen lineage and static packets. Use the [replay bundle](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/2) and [measurements and audit](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/3). The timing excludes window selection, guard checks and durable writes. The [replication plan](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/4) and [raw measurements](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/5) reproduce the comparison. See [investigation costs](Trace-Analytics#investigation-costs) for its limits. The separate [native protocol](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/6) and [aggregate results](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/7) cover five retained private prefixes. Six p95 comparisons missed the gate. Use the published JSON to check each ratio independently. The [replacement registration](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/8) and [launch-level measurements](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/9) preserve two separate cohorts and the failed latency gate. The later [worker protocol](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/10) and [R1 results](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/11) cover 16 passing comparisons on a shared host. The [final protocol](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/12) and [independent verification](https://github.com/cercova-studios/sqlite-vec/issues/75/artifacts/13) cover the default Rust encoder merged in [#141](https://github.com/cercova-studios/sqlite-vec/pull/141). All 16 comparisons passed on R1.

- [A9.2 independent trace investigations #66](https://github.com/cercova-studios/sqlite-vec/issues/66) compared CLI and MCP with and without guided discovery on one synthetic task. Artifact 1 records hashes, 2 contains synthetic replay files and 3 gives the decision and audit commands. The offline audit needs no product binary. A live replay requires matching local builds.

- [A11.4 matched verification](https://github.com/cercova-studios/sqlite-vec/issues/65) uses the frozen [A11.3](https://github.com/cercova-studios/sqlite-vec/issues/64) packets. Artifact 3 gives the decision and restoration commands for both studies. Artifact 1 lists digests and 2 contains the replay.
- [A11.2 matched ranking](https://github.com/cercova-studios/sqlite-vec/issues/63) and [A11.3 explicit support verification](https://github.com/cercova-studios/sqlite-vec/issues/64) each have hashes in artifact 1, replay parts 2–8 and the decision in 9. GPU timing overlapped another workload. Recheck latency in isolation.
- [A11.1 selection and abstention](https://github.com/cercova-studios/sqlite-vec/issues/62), [A11 retrieval](https://github.com/cercova-studios/sqlite-vec/issues/61) and [A10 source evidence](https://github.com/cercova-studios/sqlite-vec/issues/60) each have protocol 1 and pre-run freeze 6. Read decisions 14, 13 and 10 respectively. These are synthetic experiments. For example, run `gh issue artifact view 60 10 -R cercova-studios/sqlite-vec`.

- [A7.1 labels #59](https://github.com/cercova-studios/sqlite-vec/issues/59), [A9.1 blind investigation #58](https://github.com/cercova-studios/sqlite-vec/issues/58), [A8 local Parquet #57](https://github.com/cercova-studios/sqlite-vec/issues/57) and [WAL rates #56](https://github.com/cercova-studios/sqlite-vec/issues/56) share protocol 1, replay 2, decision 3 and summary 4. Remaining artifacts contain inputs, samples or participant answers. For #58 restore the three query logs and regenerate the fixture before scoring. New agent sessions can produce different answers.

- [A9 #55](https://github.com/cercova-studios/sqlite-vec/issues/55) covers a scripted retry investigation. Read decision 13 and download report 12. Restore the source from 6 and findings and timings from 7–8. Run `python3 verify.py` to regenerate the synthetic input and check citations with standard Python and SQLite. Run `python3 render.py` to rebuild the HTML. Protocol 1 and corrections 2–5 explain the SQL alias and graph budget failures. The accepted measurements are 9–11.

- [A7 scoped reuse #54](https://github.com/cercova-studios/sqlite-vec/issues/54) and [independent arrivals #52](https://github.com/cercova-studios/sqlite-vec/issues/52) each have protocol 1, replay 2, table 3, raw measurements 4 and decision 5.
- [A5.1 probes #53](https://github.com/cercova-studios/sqlite-vec/issues/53) has protocols 1–2, setup correction 3 and incomplete sample 4. Use replay 5, tables and corresponding samples 6–9 and decision 10. Keep the targeted diagnostic separate from the initial matrix.

- [A6 bounded scans #51](https://github.com/cercova-studios/sqlite-vec/issues/51) includes the setup correction in artifact 2. Read protocol 1, replay 3, table 4, samples 5 and decision 6.
- [A5 skew and drift #50](https://github.com/cercova-studios/sqlite-vec/issues/50) and [WAL backpressure #49](https://github.com/cercova-studios/sqlite-vec/issues/49) each include protocol 1, replay 2, table 3, samples 4 and decision 5.

- [A5 adaptive execution #48](https://github.com/cercova-studios/sqlite-vec/issues/48), [A4 batch grouping #47](https://github.com/cercova-studios/sqlite-vec/issues/47) and [sustained WAL #46](https://github.com/cercova-studios/sqlite-vec/issues/46) share an artifact order. Read decisions 8, 6 and 5 respectively. In each issue, artifact 1 freezes the protocol, 2 supplies replay source, 3 summarizes timings and 4 through the penultimate artifact contain raw records.

- [A3 selection vectors #45](https://github.com/cercova-studios/sqlite-vec/issues/45). Read artifact 9 for the scoped result. Artifacts 1–2 contain the protocol and replay, 3–4 the matrix and decisions, and 5–8 the raw samples.
- [A2 repeated commits #44](https://github.com/cercova-studios/sqlite-vec/issues/44). Read artifact 13 for the original correction failure and checkpoint follow-up. Artifacts 1–4 contain the protocols, monitor correction and replay. Artifacts 5–12 contain summary tables and raw trials.

[A2 projected scans #43](https://github.com/cercova-studios/sqlite-vec/issues/43) accelerated two fixed summaries. The original append path failed its budget. See #44 for the subsequent repeated trials. Read the decision with `gh issue artifact view 43 17 -R cercova-studios/sqlite-vec`. Artifacts 1–5 contain protocols and corrections, 6 contains replay source, and 7–16 hold the matrix and raw timings.

[A1 trace baseline #42](https://github.com/cercova-studios/sqlite-vec/issues/42) qualified an isolated A2 trial at 100K and 1M synthetic events. Read the report with `gh issue artifact view 42 15 -R cercova-studios/sqlite-vec`. Artifacts 1–3 provide the protocol, manifest and replay source. Artifacts 4–14 contain timing, plans and profiling controls. The scratch budget excluded 10M and 100M.

The development tree retains **written instructions, protocols and results only**
for the original 18 completed experiments, the later BlitzRank evaluation and
the Nix onboarding comparison, native CLI build verification and Lance schema repair.
The original cleanup retained 39 historical Markdown records plus the
[experiment index](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/README.md). Executable harnesses, lockfiles, raw receipts,
figures, traces, downloads, databases, environments and compiled outputs were
retired from that working tree. Current application examples, tests and reusable
benchmark tools remain. This is artifact hygiene, not a change to SQLite behavior.

## Experiment Issues and Artifacts (`gh issue artifact`)

GitHub Issues hold the experiment reports, protocols, and receipts. The index
includes the earlier `ann-hnsw` archive from `91a410e` and newer experiment records.

```sh
# List all recorded experiments
gh issue list -R cercova-studios/sqlite-vec --label experiment --state all

# Inspect or download artifacts attached to an experiment issue
gh issue artifact list 23 -R cercova-studios/sqlite-vec
gh issue artifact view 23 REPORT.md -R cercova-studios/sqlite-vec
gh issue artifact download 23 -R cercova-studios/sqlite-vec
```

Related tracking issues:
- **Fuzzing UBSAN findings** (from `tests/fuzz/TODO.md`): [#4](https://github.com/cercova-studios/sqlite-vec/issues/4)
- **Open roadmap tracker** (from `TODO.md`): [#5](https://github.com/cercova-studios/sqlite-vec/issues/5)

| Experiment | Issue | Attached Artifacts (`gh issue artifact`) |
| --- | --- | --- |
| `2026-10-26-hnsw-alpha` | [#6](https://github.com/cercova-studios/sqlite-vec/issues/6) | `README.md`, `REPORT.md`, `recorded-REPORT-original.md` |
| `2026-10-26-metadata-compression` | [#7](https://github.com/cercova-studios/sqlite-vec/issues/7) | `README.md`, `REPORT.md`, `recorded-REPORT-original.md` |
| `2026-10-26-scifact-hybrid` | [#8](https://github.com/cercova-studios/sqlite-vec/issues/8) | `README.md`, `REPORT.md`, `recorded-guide.md` |
| `2026-10-26-scoped-hybrid` | [#9](https://github.com/cercova-studios/sqlite-vec/issues/9) | `README.md`, `REPORT.md`, `recorded-guide.md` |
| `2026-11-01-filtered-fts` | [#10](https://github.com/cercova-studios/sqlite-vec/issues/10) | `README.md`, `REPORT.md`, `recorded-baseline-guide.md`, `recorded-candidate-guide.md` |
| `2026-11-02-adapter-fts` | [#11](https://github.com/cercova-studios/sqlite-vec/issues/11) | `README.md`, `REPORT.md` |
| `2026-11-03-bounded-witness` | [#12](https://github.com/cercova-studios/sqlite-vec/issues/12) | `README.md` |
| `2026-11-03-comparison-followup` | [#13](https://github.com/cercova-studios/sqlite-vec/issues/13) | `README.md`, `REPORT.md` |
| `2026-11-03-engine-comparison` | [#14](https://github.com/cercova-studios/sqlite-vec/issues/14) | `README.md`, `REPORT.md` |
| `2026-11-03-sparse-flat` | [#15](https://github.com/cercova-studios/sqlite-vec/issues/15) | `README.md` |
| `2026-11-07-local-datastore` | [#16](https://github.com/cercova-studios/sqlite-vec/issues/16) | `README.md` |
| `2026-11-07-write-history` | [#17](https://github.com/cercova-studios/sqlite-vec/issues/17) | `README.md`, `rust-prototype.md`, `rust-review.md`, `rust-sync.md`, `write-contract.md` |
| `2026-11-08-lance-drop` | [#18](https://github.com/cercova-studios/sqlite-vec/issues/18) | `README.md` |
| `2026-11-08-late-interaction` | [#19](https://github.com/cercova-studios/sqlite-vec/issues/19) | `README.md`, `REPORT.md`, `SPEC.md` |
| `2026-11-08-writer-sync` | [#20](https://github.com/cercova-studios/sqlite-vec/issues/20) | `ACCEPTANCE.md`, `README.md` |
| `2026-11-10-lance-identity` | [#21](https://github.com/cercova-studios/sqlite-vec/issues/21) | `README.md` |
| `2026-11-11-agent-onboarding` | [#22](https://github.com/cercova-studios/sqlite-vec/issues/22) | `README.md` |
| `2026-11-11-blitzrank` | [#23](https://github.com/cercova-studios/sqlite-vec/issues/23) | `DATA-PROVENANCE.md`, `PROTOCOL.md`, `README.md`, `RECOVERY.md`, `REPORT.md` |
| `2026-11-11-cli-build` | [#24](https://github.com/cercova-studios/sqlite-vec/issues/24) | `README.md` |
| `2026-11-11-dependency-onboarding` | [#25](https://github.com/cercova-studios/sqlite-vec/issues/25) | `README.md` |
| `2026-11-11-nix-onboarding` | [#26](https://github.com/cercova-studios/sqlite-vec/issues/26) | `README.md` |
| `2026-11-26-cross-file` | [#27](https://github.com/cercova-studios/sqlite-vec/issues/27) | `EXPANSION-PROTOCOL.md`, `EXPANSION.md`, `PACKING-CONTROLS-PROTOCOL.md`, `PACKING-CONTROLS.md`, `README.md`, `REPLAY.md`, `REPORT.md`, `TARGETED-PROTOCOL.md`, `TARGETED.md` |
| `search-lab-2026-10-27-rust-port` | [#28](https://github.com/cercova-studios/sqlite-vec/issues/28) | `VALIDATION.md`, `measurements.json` |
| `2026-11-18-wands` | [#33](https://github.com/cercova-studios/sqlite-vec/issues/33) | `CASCADE-DEPTHS.md`, `CASCADE.md`, `CONCURRENT-LOAD.md`, `DEPTH-SWEEP.md`, `FEATURE-RANKERS.md`, `LIVE-DEPTHS.md`, `README.md`, `REPORT.md`, [Replay ZIP artifact](https://github.com/cercova-studios/sqlite-vec/issues/33/artifacts/9) |
| `2026-11-21-bookmarkdrop-cascade` | [#34](https://github.com/cercova-studios/sqlite-vec/issues/34) | `PUBLIC-ADAPTER.md`, `README.md`, [Replay ZIP artifact](https://github.com/cercova-studios/sqlite-vec/issues/34/artifacts/3) |
| `2026-11-21-two-hop` | [#35](https://github.com/cercova-studios/sqlite-vec/issues/35) | `ANSWER-PROTOCOL.md`, `ANSWERS.md`, `CONTROL-PROTOCOL.md`, `CONTROLS.md`, `PACKING-PROTOCOL.md`, `PACKING.md`, `QUESTIONS.md`, `README.md`, `REPORT.md`, [Replay ZIP artifact](https://github.com/cercova-studios/sqlite-vec/issues/35/artifacts/10) |
| `2026-11-22-bookmarkdrop-wide` | [#36](https://github.com/cercova-studios/sqlite-vec/issues/36) | `README.md`, `REPORT.md`, `UNION-PROTOCOL.md`, `UNION-RESULTS.md`, [Replay ZIP artifact](https://github.com/cercova-studios/sqlite-vec/issues/36/artifacts/5) |
| `2026-11-27-cold-search` | [#37](https://github.com/cercova-studios/sqlite-vec/issues/37) | `cold-switch.md`, `cold-topk.md`, `scifact-cold-selector.md`, `scifact-continue-gap.md`, `scifact-cutoff.md`, `scifact-decode-profile.md`, `scifact-late-gap.md`, `scifact-mixed-integration.md`, [Replay ZIP artifact](https://github.com/cercova-studios/sqlite-vec/issues/37/artifacts/9) |

### Shared `ann-hnsw` replay ZIP

The [verified replay ZIP](https://github.com/user-attachments/files/35562566/sqlite-vec-ann-hnsw-experiment-replay.zip)
contains the reports and replay harnesses for issues #33–#37. Extract it in a
fresh directory and run `shasum -a 256 -c SHA256SUMS`. Follow the included
`README.md` and each report's pinned revision and input requirements. Exact
BookmarkDrop replay requires the original private catalog projection and judgments.

ZIP SHA-256 `cc74e90f64f0f7c06cea3539ab76d6e256d123a5d5b559a96a89689acec65717`.

---

## Reproduce safely in isolation

The last complete pre-cleanup source snapshot is
`4c5a5d1fcb3e97eaa5389761ca0df944c41cc2dd`. Git history is preserved; cleanup did not rewrite history or purge objects.

1. Create a separate checkout of that snapshot:

   ```sh
   git clone --no-checkout https://github.com/cercova-studios/sqlite-vec.git /tmp/sqlite-vec-experiment-replay
   git -C /tmp/sqlite-vec-experiment-replay checkout --detach 4c5a5d1fcb3e97eaa5389761ca0df944c41cc2dd
   cd /tmp/sqlite-vec-experiment-replay
   ```

2. Open the selected experiment's README/report in that checkout. Use its
   original baseline/candidate revisions, input hashes, seeds, feature profile
   and toolchain instructions. This snapshot restores the historical harness;
   it does not mean every measurement used its version of the engine.
3. Obtain the documented vendor inputs and regenerate ignored prerequisites in
   the report's required order. Use isolated environments and fresh output/database
   paths. Run its independent oracle, failure controls and hash checks before
   interpreting new measurements.

Tracked scripts and committed receipts can be recovered from Git. Ignored models,
arrays, databases, environments and uncommitted outputs cannot: regenerate them
from the documented sources. Upstream assets/toolchains may become unavailable;
new timings and other nondeterministic results may differ. The table below records
historical results, not fresh experiment passes. Do not recreate old artifacts in
the shared current checkout merely to inspect an archived result.

## Historical results for 22 experiments

| Experiment | Recorded result and interpretation | Reproduction/details |
| --- | --- | --- |
| HNSW alpha pruning | The synthetic alpha=1.1 throughput claim did not generalize across GloVe/SIFT and paired timing. Keep alpha=1.0. | [2026-10-26-hnsw-alpha](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-10-26-hnsw-alpha/README.md), [report](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-10-26-hnsw-alpha/REPORT.md) |
| Metadata compression | Real stored-blob/codec probes round-tripped, but showed no SQL/query or production-size benefit. Defer general compression; narrow packing remains a hypothesis. | [2026-10-26-metadata-compression](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-10-26-metadata-compression/README.md), [report](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-10-26-metadata-compression/REPORT.md) |
| SciFact hybrid retrieval | Full-corpus nDCG@10 was vector 0.7127, FTS 0.6695, hybrid 0.7130. Hybrid-minus-vector uncertainty included zero; defaults stayed unchanged. | [2026-10-26-scifact-hybrid](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-10-26-scifact-hybrid/README.md), [report](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-10-26-scifact-hybrid/REPORT.md) |
| Scoped hybrid retrieval | Eligibility/lifecycle checks passed on controlled coordinates. Larger fusion budgets could reduce relevance; this did not establish real-model quality or a universal hybrid gain. | [2026-10-26-scoped-hybrid](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-10-26-scoped-hybrid/README.md), [report](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-10-26-scoped-hybrid/REPORT.md) |
| Filtered FTS | Correlated EXISTS preserved all measured tuples/metrics while reducing full/scoped keyword p50 from 1255.75/752.21 ms to 4.00/2.78 ms. Tiny-scope costs remained. | [2026-11-01-filtered-fts](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-01-filtered-fts/README.md), [report](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-01-filtered-fts/REPORT.md) |
| Adapter keyword SQL | Bundled-SQLite IN/EXISTS comparisons matched all 600 ordered results/BM25 doubles. Full/scoped p50 became 3.74/2.62 ms; EXISTS was adopted with small-scope tradeoffs. | [2026-11-02-adapter-fts](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-02-adapter-fts/README.md), [report](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-02-adapter-fts/REPORT.md) |
| Bounded witness indexing | Hash/list indexes and linear path output improved tested synthetic witness medians by 17.0–102.3 times while preserving path checks and budgets; index scratch increased some byte requirements. | [2026-11-03-bounded-witness](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-03-bounded-witness/README.md) |
| Comparison follow-up | SQL IN materialization dominated a measured filtered case; sparse flat reads amplified copied bytes. Graph and engine controls motivated bounded-witness and sparse-read work, not a database migration. | [2026-11-03-comparison-followup](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-03-comparison-followup/README.md), [report](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-03-comparison-followup/REPORT.md) |
| Engine comparison | Fork and Zvec were competitive on small filtered workloads; Zvec was about 2.7 times faster on one SIFT 10%-eligible case. No engine won all shapes or justified a universal ranking. | [2026-11-03-engine-comparison](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-03-engine-comparison/README.md), [report](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-03-engine-comparison/REPORT.md) |
| Adaptive sparse flat reads | Held-out random-0.1% medians improved SIFT 2.478→1.700 ms and SciFact 0.514→0.390 ms. Dense/small-vector fallback prevented larger regressions; some cases still regressed slightly. | [2026-11-03-sparse-flat](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-03-sparse-flat/README.md) |
| Local datastore packaging | Isolated C/Rust consumers, included-input invalidation, per-connection registration and default/IVF local bundles were checked on macOS arm64. This was not cross-platform release qualification. | [2026-11-07-local-datastore](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-07-local-datastore/README.md) |
| Capture/history and Rust review | Session plus explicit request/revision metadata was selected for a prototype. Raw inverse changesets rewind revisions. Later writer/index prototypes and Rust review counterexamples are distinguished from shipped write tools. | [2026-11-07-write-history](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-07-write-history/README.md), [review](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-07-write-history/rust-review.md), [prototype](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-07-write-history/rust-prototype.md) |
| Lance DROP repair | Dataset retention and failed-DROP lifetime fixes passed 70 hybrid tests and native/sanitizer controls. Seven existing Clippy diagnostics and formatting gaps remained. | [2026-11-08-lance-drop](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-08-lance-drop/README.md) |
| Late interaction | Frozen SciFact reranking reduced nDCG@10 from selected dense 0.708804 to RRF+late 0.634724. Both relevance gates failed; native MaxSim was rejected for that configuration. | [2026-11-08-late-interaction](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-08-late-interaction/README.md), [report](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-08-late-interaction/REPORT.md), [protocol](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-08-late-interaction/SPEC.md) |
| Full writer/history and synchronization | Fifteen task-only measured cases passed an independent oracle. Separate source/FTS5/vec0 synchronization acceptance passed; indexed performance/public transport and the existing cancellation-test failure remained open. | [2026-11-08-writer-sync](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-08-writer-sync/README.md), [acceptance](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-08-writer-sync/ACCEPTANCE.md) |
| Lance identity/conversion | Final checks recorded 88 hybrid plus 66 native passes and four skips; actual conversion OOM controls returned SQLITE_NOMEM without staged writes. Seven existing Clippy findings remained. | [2026-11-10-lance-identity](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-10-lance-identity/README.md) |
| Contributor onboarding | Two context-free agent trials completed native setup and priority recovery. Vendor fail-fast handling, host SIMD preservation and queue/provenance guidance were repaired; Python remained an optional wrapper over Make. | [2026-11-11-agent-onboarding](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-11-agent-onboarding/README.md) |
| Dependency onboarding | A fresh agent built and relocated a separate consumer. Five installed-bundle checks passed; the retained live starter example fixed quoted backup paths and refuses disabled assertions. | [2026-11-11-dependency-onboarding](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/2026-11-11-dependency-onboarding/README.md) |
| SciFact BlitzRank, 150 queries | RRF + BlitzRank 0.798189 vs dense 0.708804 nDCG@10; +0.089385, paired 95% interval [+0.042886,+0.138554]. Relevance gate passed; defaults unchanged. | [Result, limits and verified recovery](BlitzRank-Evaluation) |
| Pinned native Nix onboarding | Both fresh-agent routes passed native checks. Acquisition plus first entry was 40.523 s ordinary vs 43.247 s Nix; no speed advantage established. The integrated Nix route passed independent Linux arm64 verification. | [Setup, evidence and reproduction](Nix-Onboarding) |
| Native CLI build verification | The baseline wrote the CLI twice. The repair builds it once, reuses unchanged inputs and still executes C-unit/KNN/FTS checks; 14 integration tests passed on macOS arm64. | [Build contract, checks and reproduction](Native-CLI-Build) |
| Lance schema isolation | Both entrypoints resolve metadata in the owning database. The original fixed suite passed 114 tests, including 26 namespace/rollback cases; integration preserves the published Make contract. | [Repair, integration and reproduction](Lance-Schema-Isolation) |

## Replay BlitzRank from its own recovery snapshot

BlitzRank postdates the original cleanup and is **not** in `4c5a5d1`.
Its immutable executable recovery commit is
`d502752999b6dad2812e89b85c801380676b499b`. Follow the [BlitzRank page](BlitzRank-Evaluation)
for its pinned reproduction guide, package prerequisites, measured outcome and
independent replay checks. The current summary commit descends from that recovery
object, so a normal clone of the development branch contains the required history.
Replay needs no native library, database, model weights, API key or model calls;
obtaining pinned Python packages may require registry access.

## Reproduce the Nix onboarding comparison

The maintained flake and lockfile stay with the source; the completed experiment
keeps its text-only protocol and measurements. Use the [Nix page](Nix-Onboarding)
and its pinned report for the original baseline revision, Debian image digest,
separate ordinary/Nix container commands, timing boundaries and independent SQL
oracle. Original temporary checkouts, environments and logs were retired rather
than preserved in a recovery commit. Regenerate them from the documented inputs;
do not present new timings as identical historical measurements.

## Reproduce Lance schema isolation

Use the maintained hybrid test file and the [schema-isolation report](Lance-Schema-Isolation).
The source commit retains runnable regressions beside the code; its completed
experiment directory contains only the text receipt. Supply vendor inputs,
`protoc`, the locked Cargo dependencies and Python test packages explicitly.
Keep the C-only collection library separate from the hybrid artifact under test.
The report records the original negative control and later Make/Lance integration
checks without treating retired binaries or local scratch as required inputs.

## Historical cleanup boundaries

At the original cleanup, active BlitzRank work was excluded. Its owner copied 17 required files to its
own ignored workspace, exercised the reader path and released the old paths;
the cleanup owner verified copy hashes before and after removal. Additional active
inputs may subsequently appear. Shared tool/model caches, development environments,
current source examples and unrelated edits remain outside this retirement.

The cleanup record reports 55,212 removed files and 10,118,213,899 logical bytes
across retired outputs and builds. These are recorded logical sizes, not a new
measurement of free disk space. Raw cleanup bookkeeping was intentionally not
retained; the [text index](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/benchmarks-ann/experiments/README.md) records scope, counts, exceptions and checks.

Independent publication review confirmed the Markdown-only tree, 276 tracked
archive-only deletions, all 420 result-table lines preserved across 39 records,
87 historical Git targets and 188 local links. All ten bootstrap boundary tests
and four manifest/failure tests passed. Offline locked Cargo metadata resolves the
normal adapter library/binary; only its retired keyword-profile example was removed.
No live experiment, native build or full Rust/Lance/platform suite was rerun for
this review. The cleanup owner's historical HNSW/late-interaction verifier results
and initial missing-NumPy failure are recorded separately in the index.

## Follow the project hygiene skill

The [experiment-hygiene skill](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/.agents/skills/experiment-hygiene/SKILL.md) covers run planning, explicit keep/remove
inventories, active-owner coordination, copy/hash/reader checks, pinned recovery,
Markdown-only completed records, constrained teardown, interruption/retry handling
and verification. Its AGENTS.md link makes it discoverable in the repository.
It is text guidance, not deletion authority or an automatic cleanup service.
Obtain task authorization, preserve uncertain/unique data, avoid symlink traversal
and broad clean/reset operations, and publish only reviewed paths.

## Reproduce native CLI build verification

The [CLI repair page](Native-CLI-Build) and [pinned text receipt](https://github.com/cercova-studios/sqlite-vec/blob/e499938acab28496297ebad0cedbf94ba399c116/benchmarks-ann/experiments/2026-11-11-cli-build/README.md)
record the failing pre-fix source, maintained regression, vendor hashes, exact
bootstrap/Make commands, independent SQL oracle and platform limits. The current
packaging test verifies one fresh CLI compilation, no repeat compilation and
source/header dependency invalidation. It also retains static and Rust-staged C
consumer checks. No raw trial scripts or generated binaries are kept in the
completed archive; rebuild in a disposable checkout with a fresh output directory.
The Nix timing comparison predates this repair.

---

## Recovering Retired Benchmark & Utility Python Scripts (`5549df6`)

On 28 November 2026, standalone benchmark runners, one-off A/B timing scripts, and manual-only upstream Python harnesses were removed from `ann-hnsw` so the repository retains only core code, active tests, and contributor tooling. All retired scripts remain recoverable in full from commit `5549df6`:

```sh
# Recover the ANN benchmark/profiling harness (bench.py, profile.py, faiss_kmeans.py, ground_truth.py, A/B scripts)
git checkout 5549df6 -- benchmarks-ann/

# Recover retired utility/verification scripts individually
git checkout 5549df6 -- tests/generate_legacy_db.py
git checkout 5549df6 -- examples/search-lab/measure.py
git checkout 5549df6 -- tests/afbd/ tests/correctness/
```

The committed `tests/fixtures/legacy-v0.1.6.db` fixture remains in the repository; `tests/generate_legacy_db.py` is only needed if regenerating that legacy database from scratch with `sqlite-vec` v0.1.6.
