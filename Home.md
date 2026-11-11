# sqlite-vec: a local SQLite platform

This fork extends SQLite for local application data, retrieval experiments and
agent workflows. SQLite remains the SQL engine and transaction authority. Search,
graph operations and host tools build on that foundation.

**Development snapshot: 11 November 2026, `f2098a1`.** The combined work is on
[`codex/dev-local-datastore`](https://github.com/cercova-studios/sqlite-vec/tree/codex/dev-local-datastore).
The upstream-style `main` branch is unchanged. Development capabilities are not a
stable release or a promise of compatibility with every existing database.

## Start here

**New contributor or agent:** start with the [portable onboarding guide](https://github.com/cercova-studios/sqlite-vec/blob/f2098a17eb8cff81c04024b8576dfa144eee0d6e/docs/agent-onboarding.md).
It covers dependency use, contributor bootstrapping and project history without
requiring Codex. `python3 scripts/bootstrap.py` reports prerequisites without
installing tools or downloading data. The guide distinguishes native-core checks
from profile-specific regression suites.

| Page | What it explains |
|---|---|
| [SQLite-first architecture](SQLite-First-Architecture) | What stays in SQLite, where extensions fit, and which boundaries we preserve |
| [Technical decisions](Technical-Decisions) | Decisions, alternatives, rationales and remaining costs |
| [Evidence and experiments](Evidence-and-Experiments) | Measured outcomes, negative results and verification limits |
| [Roadmap](Roadmap) | The original search curriculum, current priorities and gates for later work |

## Current scope

The development branch contains native vector/search and graph extensions, an
optional read-only Rust CLI/MCP adapter, and optional Lance storage. A separate
writer/history library demonstrates transactional writes and index synchronization
on fresh fixtures; it is not exposed as a public agent write tool.

The long-term target is a reusable local datastore, rather than a required server,
model runtime or graph language. New engine machinery must earn its place through
correctness checks and workload measurements.

## Source of truth

[ARCHITECTURE.md](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/ARCHITECTURE.md) describes implemented boundaries.
[TODO.md](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/TODO.md) holds the detailed work queue;
[HANDOFF.md](https://github.com/cercova-studios/sqlite-vec/blob/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/HANDOFF.md) and the
[development archive](https://github.com/cercova-studios/sqlite-vec/tree/f9abe0018512bd2c48db6b72e362c6e16ec04aaa/benchmarks-ann/experiments)
retain history and receipts. Runtime/evaluation links pin the unchanged `f9abe00`
baseline; onboarding links pin `f2098a1`. These wiki pages summarize that work and explain
why decisions were made. Their source links are pinned so future changes cannot
silently change the evidence behind a decision.

The older records' local-only publication instructions describe their original
work boundaries. The development branch and this wiki were explicitly authorized
for publication on 11 November. CI changes, release promotion and unfinished
features remain outside this publication.
