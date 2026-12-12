# Fixing a RAG retrieval regression: duplicates and stale results

A case study from a Lead Data Engineer trial task for **Ivy** (Fenwick AI). This repo answers **Question 2**.

## Case study

**Problem.** Agents reported that Ivy showed maintenance issues that were already resolved, and duplicate entries for the same ticket.

**Approach.**
- Found two independent root causes. Duplicates: every ingest made a new random `uuid4()` vector ID. Stale results: the vector metadata had no status field, so retrieval had nothing to filter on.
- Fixed both with a minimal change: a deterministic vector ID from `ticket_id`, new `resolved` and `updated_at` metadata fields, and a metadata-only `resolve_ticket()` path, so closing a ticket needs no new embedding call.
- Designed four monitoring checks: a daily duplication check, a daily stale-hit check, a CI idempotency test, and a daily freshness-lag check.
- Wrote a short non-technical update for the founders.

**Result.** Retrieval can now filter on `metadata.resolved == False`, and upserts are idempotent. The duplication check alone would have caught the original bug on day one.

**What it shows.** Root cause analysis, small production-style fixes, data quality monitoring, and explaining a technical problem to non-technical leaders.

> **Two-repo submission.** Q1 — the data architecture, the ingestion function,
> and the lease-expiry retrieval query — lives in
> [`fenwick-ivy-data-task`](https://github.com/hadeelsharaf/fenwick-ivy-data-task).
> The two are split so each question reads as a self-contained piece of work;
> where one genuinely depends on the other, the link is explicit rather than
> implied.

*Tooling note: Claude Code was consulted while preparing this submission, and
reviewed the repo with its skills when asked.*

## Contents

| File | Answers |
|---|---|
| [`ingest_ticket_fixed.py`](ingest_ticket_fixed.py) | **Q2.1** — both root causes, diagnosed in the module docstring alongside the original code, and **Q2.2** — the corrected function, commented at the lines that changed |
| [`MONITORING.md`](MONITORING.md) | **Q2.3** — four checks that catch this class of bug automatically, plus what sharpens if ticket tracking matures |
| [`SLACK_UPDATE.md`](SLACK_UPDATE.md) | **Q2.4** — the non-technical update to the founders |
| [`requirements.txt`](requirements.txt) | Dependencies for `ingest_ticket_fixed.py` — none at runtime; stdlib only, Python 3.10+ |

## The short version

Two independent bugs wearing one costume:

1. **Duplicates** — `id=str(uuid4())` minted a fresh random ID on every call, so
   an edit, a status change, or a retry after a timeout wrote a *second* vector
   beside the first instead of replacing it. Nothing mapped `ticket_id → vector_id`,
   so nothing could tell that two rows were the same ticket. The fix is a
   deterministic ID derived from `ticket_id`, which makes the upsert idempotent.

2. **Stale results** — the metadata carried no status field at all, so the vector
   store never learned a ticket was closed. This reads as a retrieval-quality
   problem but is really a missing-data problem: retrieval had nothing to filter
   on. The fix adds `resolved` and `updated_at`, plus a metadata-only
   `resolve_ticket()` path so closing a ticket doesn't cost an embedding call.

The retrieval side has to hold up its end: every query must filter
`metadata.resolved == False`. The fix makes that filter *possible*; applying it
belongs to whoever owns the query path.

## A note on scope

`ingest_ticket_fixed.py` is deliberately a **minimal diff against the broken
function** — it fixes the two reported bugs and nothing else, which is what a
production regression fix should look like. The Q1 ingester,
[`ingest_ticket.py`](https://github.com/hadeelsharaf/fenwick-ivy-data-task/blob/main/ingest_ticket.py),
is the greenfield version: it builds both fixes in from the start and adds
chunking, which is why its vector ID is keyed on `(ticket_id, chunk_index)`
rather than `ticket_id` alone. `MONITORING.md` assumes that chunked design, since
that is where the system is heading.
