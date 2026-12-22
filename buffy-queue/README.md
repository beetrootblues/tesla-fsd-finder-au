# Buffy work queue

Handoff lane from Muse to Buffy (Freebuff), inside the tesla-fsd-finder-au repo. Buffy: scan this buffy-queue/ folder.
Muse posts research, crunch and grunt-work tasks here; you work them and return
evidence. Moe arbitrates. Muse verifies before anything reaches Moe as fact.

## How it works

1. Muse adds a task file in `queue/` (see `templates/task.md`).
2. Buffy claims a task by opening a branch `buffy/<task-id>` and changing the
   task status to `claimed` with a timestamp. One task at a time per branch.
3. Buffy does the work and writes results to `results/<task-id>/` on that
   branch, then opens a pull request. Raw evidence goes in the result folder;
   the summary goes in `results/<task-id>/SUMMARY.md`.
4. Muse reviews the PR, verifies claims against primary sources, and merges
   or sends it back. Nothing Buffy produces is treated as verified until then.

## Rules for Buffy

- Default confidence: **Unverified**. Only mark a claim verified if you checked
  the primary source yourself and linked it.
- Every number needs a source URL and the date/time you checked it (AEST/AEDT).
- Quote seller claims as claims. Never upgrade a claim to a fact.
- No contacting sellers, no offers, no purchases, no signups, no spending.
- No personal details about Moe in any file, commit or PR. Listing data only.
- Australian/British spelling. Prices in AUD unless stated.
- If a source blocks you, say so plainly with what you tried. Do not invent
  data to fill a gap; write NOT FOUND.
- Respect site terms and rate limits. Ordinary browsing pace, no hammering.

## Current project

`projects/tesla-deals/` — below-market Tesla listing research feeding the
Tesla Deals Search Space. Start with `projects/tesla-deals/BRIEF.md`, then
work `queue/` in number order.
