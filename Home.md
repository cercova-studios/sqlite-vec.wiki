# sqlite-vec: a local SQLite platform

This fork extends SQLite for local application data, retrieval experiments and
agent workflows. SQLite remains the SQL engine and transaction authority. Search,
graph operations and host tools build on that foundation.

**Development snapshot: 11 November 2026, `af71877`.** The combined work is on
[`codex/dev-local-datastore`](https://github.com/cercova-studios/sqlite-vec/tree/codex/dev-local-datastore).
The upstream-style `main` branch is unchanged. Development capabilities are not a
stable release or a promise of compatibility with every existing database.

## Start here

For proposed Ladybug compatibility and agent investigations, see the [GraphIR architecture](GraphIR-Architecture) and [implementation roadmap](GraphIR-Roadmap).

**New contributor or agent:** start with the [portable onboarding guide](https://github.com/cercova-studios/sqlite-vec/blob/e499938acab28496297ebad0cedbf94ba399c116/docs/agent-onboarding.md).
It covers dependency use, contributor bootstrapping and project history without
requiring Codex. `python3 scripts/bootstrap.py` reports prerequisites without
installing tools or downloading data. The guide distinguishes native-core checks
from profile-specific regression suites.

| Page | What it explains |
|---|---|
| [SQLite-first architecture](SQLite-First-Architecture) | What stays in SQLite, where extensions fit, and which boundaries we preserve |
| [Technical decisions](Technical-Decisions) | Decisions, alternatives, rationales and remaining costs |
| [Evidence and experiments](Evidence-and-Experiments) | Measured outcomes, negative results and verification limits |
| [Roadmap](Roadmap) | The original search curriculum, current priorities, detailed work queue (`TODO.md` archive) and gates |
| [Agent trace analytics](Trace-Analytics) | SQLite and DuckDB findings, scoped conversation evidence and agent memory experiments |
| [Development handoff archive](Development-Handoff-Archive) | Full historical handoff log migrated from `HANDOFF.md` (commit `91a410e`) |
| [GitHub Issues & Artifacts](https://github.com/cercova-studios/sqlite-vec/issues) | Tracked experiments (`label:experiment`), open fuzzing findings (`#4`), and roadmap tracker (`#5`) with attached `gh issue artifact` documents |
| [Reproducing experiments](Reproducing-Experiments) | Retained summaries, historical recovery and experiment hygiene |
| [BlitzRank evaluation](BlitzRank-Evaluation) | The positive 150-query relevance result, offline replay and limits on adoption |
| [Nix onboarding](Nix-Onboarding) | Optional pinned native tools, verified setup and the limits of the timing comparison |
| [Native CLI builds](Native-CLI-Build) | One CLI compilation, unchanged-input reuse and required checks |
| [Lance schema isolation](Lance-Schema-Isolation) | Correct metadata ownership across attached databases, with rollback and Make integration evidence |

The [fresh-agent follow-up](https://github.com/cercova-studios/sqlite-vec/blob/c1fde29d23c12efcdf7d66e8f315f8ca49f5ef02/benchmarks-ann/experiments/2026-11-11-agent-onboarding/README.md) tested setup and priority discovery without
chat context. It repaired vendor-download failure handling, preserved Make's host
SIMD flags, reconciled the queue, and documented build-version provenance. Python
remains the optional structured wrapper; the guide also provides a direct Make path.

For a working dependency project, use the [checked bundle starter](https://github.com/cercova-studios/sqlite-vec/blob/812a5a38d710cdf492a430e85fcaf3da62ef1b4c/docs/local-bundle.md#run-a-checked-example-project).
It checks vector results, transaction behavior and backup/restore from outside the
source checkout, including after relocation.

Contributors who already use Nix can follow the [optional pinned native route](Nix-Onboarding).
It reuses Make/bootstrap; ordinary host tools and dependency bundles remain available.

Completed experiments now retain text only. [Reproducing experiments](Reproducing-Experiments)
collects every result summary and the isolated historical-checkout procedure.
Removed libraries/bundles must be rebuilt before use; active work is protected.

The [full BlitzRank evaluation](BlitzRank-Evaluation) passed its relevance gate
on the examined SciFact split. Reranking remains experimental, with roughly
19-second request latency; ranking defaults and the C/adapter code are unchanged.

## Current scope

The [Lance schema-isolation repair](Lance-Schema-Isolation) keeps metadata with
the owning main/attached/temp database and preserves rollback. Its integration
retains the [published native CLI build contract](Native-CLI-Build).

The development branch contains native vector/search and graph extensions, an
optional read-only Rust CLI/MCP adapter, and optional Lance storage. A separate
writer/history library demonstrates transactional writes and index synchronization
on fresh fixtures; it is not exposed as a public agent write tool.

The long-term target is a reusable local datastore, rather than a required server,
model runtime or graph language. New engine machinery must earn its place through
correctness checks and workload measurements.

## Branch cleanup (2026-11-28)

On branch `ann-hnsw` (starting from commit `91a410e`), granular markdown documentation and completed experiment records were moved out of the repository so the codebase holds code and contributor instructions only:

- **Handoff archive:** [Development handoff archive](Development-Handoff-Archive) (migrated from `HANDOFF.md`)
- **Work queue / Roadmap:** [Roadmap](Roadmap) + [Issue #5](https://github.com/cercova-studios/sqlite-vec/issues/5) (migrated from `TODO.md`)
- **Fuzzing UBSAN tracker:** [Issue #4](https://github.com/cercova-studios/sqlite-vec/issues/4) (migrated from `tests/fuzz/TODO.md`)
- **Completed experiments (23 issues, #6–#28):** tracked as [GitHub Issues (`label:experiment`)](https://github.com/cercova-studios/sqlite-vec/issues?q=label%3Aexperiment) with every report, protocol, and receipt attached via `gh issue artifact`. See [Reproducing experiments](Reproducing-Experiments) for the full table and CLI commands.

## Source of truth

[ARCHITECTURE.md](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/ARCHITECTURE.md) describes implemented boundaries.
[TODO.md](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/TODO.md) holds the detailed work queue;
[HANDOFF.md](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/HANDOFF.md) and the
[retained experiment index](https://github.com/cercova-studios/sqlite-vec/blob/af718775a9bdd649fe75666a483e22eac3d42854/benchmarks-ann/experiments/README.md)
retain written history and results. Historical receipts/harnesses are in pinned
Git history, with regeneration instructions for ignored inputs. Earlier runtime/evaluation links pin their `f9abe00`
baseline. BlitzRank evidence pins `788ce61`, Nix review evidence pins `c8b8e2e`,
and the unchanged onboarding/CLI repair pins `e499938`. Current architecture, queue,
handoff, index and Lance integration pin `af71877`. These wiki pages summarize that work and explain
why decisions were made. Their source links are pinned so future changes cannot
silently change the evidence behind a decision.

The older records' local-only publication instructions describe their original
work boundaries. The development branch and this wiki were explicitly authorized
for publication on 11 November. CI changes, release promotion and unfinished
features remain outside this publication.
