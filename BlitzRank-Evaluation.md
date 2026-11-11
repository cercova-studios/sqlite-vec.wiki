# BlitzRank: a positive relevance result, still experimental

The 11 November 2026 SciFact experiment improved retrieval relevance with a hosted
BlitzRank reranker. It changes no SQLite, adapter or ranking default. SQLite stays
the retrieval and transaction engine; model inference remains outside the C core.

## What was compared

The corpus contains 5,183 documents. Fifty previously selected tuning queries chose
dense retrieval as the strongest baseline. Evaluation covers 150 other queries from
public training annotations, using real BGE-small-en-v1.5 embeddings and exact L2.
BM25, dense and reciprocal rank fusion (RRF) each supply their first 50 candidates;
BlitzRank reranks those same candidates to return ten results. RRF uses constant 60
and 50 candidates from each branch before its reranking shortlist.

The experiment uses the pinned upstream tournament algorithm, a 20-document window,
the RankGPT prompt and OpenAI `gpt-6-luna` with low reasoning effort. It rejects
incomplete rankings without repair, retry or model substitution.

| Pipeline | Baseline nDCG@10 | With BlitzRank |
| --- | ---: | ---: |
| BM25 | 0.667205 | 0.766705 |
| Exact dense | 0.708804 | 0.794042 |
| RRF | 0.693716 | 0.798189 |

The primary comparison is **RRF + BlitzRank minus dense alone**: **+0.089385**,
with a paired 95% bootstrap interval of **[+0.042886, +0.138554]**. This clears
the recorded gate of +0.02 absolute nDCG@10 and a lower confidence bound above zero.
The bootstrap uses 10,000 query resamples and seed 20261111. Same-candidate
comparisons are descriptive; this does not establish a universally best pipeline.

## Cost, latency and interpretation

All 450 query/method requests succeeded across 1,622 model calls. Response usage
totals 12,082,471 tokens, including reasoning tokens within output usage. Estimated
API cost is **$1.386508**; conservative ledger accounting is **$1.677428**, with
no unsettled entries, below the original **$5 total cap**. Estimates are not invoices.

The 30-query pilot ran sequentially; the added 120 queries used three concurrent
workers. Their per-request measurements must stay separate:

| Pipeline | Pilot p95, seconds (30 requests) | Extension p95, seconds (120 requests) |
| --- | ---: | ---: |
| BM25 + BlitzRank | 18.483 | 19.038 |
| Dense + BlitzRank | 19.339 | 19.487 |
| RRF + BlitzRank | 21.468 | 19.147 |

These are warm-host service times including encoding where needed, retrieval,
prompt preparation, hosted calls, graph work and durable response logging. They
exclude model initialization and waiting in the worker queue. One pass and different
query subsets do not establish a concurrency speedup or production latency target.

The original pilot did not clear its confidence gate. The user then requested the
full evaluation after seeing that outcome: its 90 requests were reused unchanged,
with the original 322 ledger entries retained in the all-run budget. The additional
360 requests were made under a new frozen extension protocol. This is an exploratory
expansion of previously examined training queries, not a fresh blind confirmation.
Model contamination is unknown, and the hosted model alias may change.

## Decision and next gate

Keep the result and reproducible evidence; keep ranking defaults unchanged. A
positive relevance gate does not resolve the roughly 19-second reranking latency,
model dependency, cost or workload suitability. Candidate recall is unchanged:
reranking cannot recover a relevant document absent from the shortlist.

A separately authorized follow-up should use a fresh labelled workload and explicit
latency/cost requirements before considering an opt-in host-side integration.
No native model dependency or automatic reranking follows from this experiment.

## Evidence and reproduction

The [report](https://github.com/cercova-studios/sqlite-vec/blob/788ce610dd045708ddc7feaa04dd7c0f3dd1fd65/benchmarks-ann/experiments/2026-11-11-blitzrank/REPORT.md),
[protocol](https://github.com/cercova-studios/sqlite-vec/blob/788ce610dd045708ddc7feaa04dd7c0f3dd1fd65/benchmarks-ann/experiments/2026-11-11-blitzrank/PROTOCOL.md)
and [reproduction instructions](https://github.com/cercova-studios/sqlite-vec/blob/788ce610dd045708ddc7feaa04dd7c0f3dd1fd65/benchmarks-ann/experiments/2026-11-11-blitzrank/README.md)
retain the measured settings, query identities, counterexamples and limits.

The immutable executable recovery commit is
`d502752999b6dad2812e89b85c801380676b499b`. Follow the extraction, Python 3.12
environment and pinned-dependency commands in the reproduction instructions.
Package acquisition may need a registry; cached pinned wheels allow offline setup.
The replay itself needs no API key, model weights, native library or database.
It removes `OPENAI_API_KEY` and denies Python connection/DNS calls.

Independent integration review extracted that exact Git object and passed all ten
warning-strict contract tests plus the 450-ranking/1,622-call audit. An additional
file-access guard rejected reads of original-checkout sources/assets; only installed
Python packages were reused. The summary hash matched
`a11e4b92841081a73157491521e2f113f37644c17f572eb6bc26d6d7c355cc7e`.
Separate arithmetic reproduced the full relevance scores, primary bootstrap and
ledger totals. Original pilot provenance and the continuing charge prefix passed
the replay audit. Credential, changed-path, relative-link and whitespace checks
passed before publication. The author separately exercised a fresh environment
installed from cached pinned packages.

The integration review made no model calls and did not rerun live retrieval timing,
native builds or the full Rust/Lance/platform matrix. Current completed files are
Markdown only; raw evidence and executable helpers remain in the recovery commit.
Large ignored input copies were preserved separately, not deleted or backed up by Git.

The [BEIR SciFact dataset card](https://huggingface.co/datasets/BeIR/scifact)
declares CC BY-SA 4.0. Retain the experiment's dataset attribution and transformation
notice with dataset-derived inputs/prompts, plus the MIT notices for the upstream
BlitzRank code and tokenizer cache. These notices do not assert separate rights
over underlying scientific publications.
