# Backlog

> **SAMPLE FILE** — sanitized illustration of the planning system's shape.
> All IDs, tasks, and notes below are invented placeholders. No real data.

The single catalog of everything I might want to do. Add anytime, review on a
cadence, sort by priority. This is the *open-horizon* layer — it answers
"what could I work on?", not "what am I doing right now?".

Priority: P0 urgent · P1 important · P2 nice-to-have · P3 low priority
Area: `core` main product · `docs` documentation · `infra` tooling · `other`
Est: **minimum review time only** — assume the AI agent does the heavy prep;
this is just the human review/decide/iterate time. Format: `5m` / `15m` /
`30m` / `1h` / `2h` / `recurring`.
Created: ISO date the item first entered the backlog. Used to spot stale rows
(e.g. a P2 sitting untouched for 45 days should be demoted or dropped).

---

## Admit criteria — what goes in the backlog

The backlog holds every **schedulable** task with **no dedicated home of its
own**. Schedulable = something a human can pick up during discretion time
(while browsing the backlog), not something fired by a calendar or a wait
trigger.

Two kinds of work are **exempt** from getting a backlog row:

1. **Trigger-driven passive work** — waiting on an outcome, a date, or an
   external reply. Its source of truth is the relevant tracking file.
2. **Calendar-triggered active work that already has a dedicated artifact** —
   its source of truth is that artifact, not the backlog.

Everything else — self-originated work, cross-session projects, improvement
ideas — gets a backlog row, even if it is mostly hands-on human work (mark it
with the `🙋` tag).

## Plan ↔ backlog pattern

For large cross-session or multi-phase work, the **content and sequencing**
live in a separate plan file (the plan is its own source of truth). The
**execution slices** each get a one-line backlog row (with its own Est,
priority, tag); the Notes field links back to the plan file.

**The plan itself is not a backlog row** — each slice inside the plan is.

---

## Active

> **Sort**: by (Priority ASC, ID DESC) — within a priority block, newer items
> float to the top, old stale ones sink. Scanning top-down, the most relevant
> items hit the eye first; items that sink to the bottom of a P2/P3 block are
> a natural signal to "close or demote me".
>
> **New items**: insert at the START of their priority block. Every item must
> have an Est and a Created value.
>
> **Demote convention**: a demoted item must carry a **Re-elevate trigger**
> line stating what condition bumps it back to its original priority — so a
> demotion never loses its context.
>
> **Tag conventions** (orthogonal to priority — emoji prefix in the Item field
> for fast scanning; full text in Notes):
>
> | Emoji | Tag | Meaning |
> |-------|-----|---------|
> | 🕒 | `[trigger: X]` | Waiting on an external condition; do not start until it fires |
> | 🙋 | `[user-only]` | The AI cannot help; purely hands-on human work |
> | 🛑 | `[blocked: X]` | Blocked on an offline dependency or third-party action |
> | 🔗 | `[gated: B-XX]` | Depends on another backlog item finishing first |
> | 🤖 | `[async-OK]` | The AI agent can complete 80%+ autonomously; safe to batch during async runs. Strict definition: ≥80% AI-autonomous + no real-time human decision needed + output reviewable after the fact + irreversible actions (publishing, sending, going public) still need human confirmation |
>
> During an async session the agent scans by the `🤖` tag, not by priority.

| ID | Pri | Est | Created | Area | Item | Notes |
|----|-----|-----|---------|------|------|-------|
| B-042 | P1 | 30m | 2026-01-12 | core | 🤖 Add input validation to the example settings form | **Source**: noticed during the B-031 review that the sample form accepts empty values silently. **Scope**: add required-field checks + a friendly inline error message; cover the three text inputs. **Why P1**: ties to the current Sprint Focus theme `[focus: core-polish]` and a visible quality gap. **Removal**: validation shipped and verified across the sample viewports. |
| B-040 | P1 | 1h | 2026-01-08 | docs | Rewrite the getting-started guide — current draft assumes prior context | **Source**: a reader said the first page jumps straight into advanced setup. **Scope**: split into "5-minute start" and "full setup"; lead with the simplest happy path. **Why P1**: onboarding is the first impression. **Removal**: both sections written and a fresh reader can follow the 5-minute path unaided. |
| B-038 | P1 | 45m | 2026-01-03 | core | 🔗 [gated: B-042] Surface the example feature more prominently on the landing page | **Source**: the example feature is buried below the fold. **Scope candidates**: (a) move it into the hero, (b) add a one-line callout near the top, (c) leave it and only adjust spacing. Decide which at item start. **Why P1**: directly serves the `[focus: core-polish]` Sprint theme. **Removal**: placement decided, shipped, and verified on desktop + mobile. |
| B-035 | P2 | 45m | 2026-01-02 | infra | 🤖 Sanitized public-sample repo v0 — placeholder template + README + diagram | **Source**: a concept note suggested the planning system itself could be a small public artifact. **Scope**: (1) create sanitized sample backlog / roadmap / handoff files with zero real data; (2) a README explaining the loop; (3) one layered diagram. Stage privately first; publish only after explicit confirmation. **Removal**: v0 published, or an explicit decision to keep it private. |
| B-033 | P2 | 1h | 2025-12-20 | infra | 🤖🕒 [trigger: false-positive rate observed ≥2 times] Upgrade the cleanup linter — add a second matching surface | **Source**: a routine cleanup run flagged two healthy rows as stale. Root cause: detection matches only one signal. **Scope when triggered**: add a second matching surface and an evidence-quality score to push down false positives; update the test suite. **Why P2 + trigger-gated**: short-term mitigations may be enough; the upgrade is sizeable. **Re-elevate P2 → P1 trigger**: ≥2 high-confidence false positives during a manual review. |
| B-030 | P2 | 30m | 2025-12-15 | docs | Decide documentation hosting — folder in repo vs separate site | **Source**: docs are growing and the single folder is getting crowded. **Direction**: this is a decision item, not an implementation; produce a short memo with a recommendation + a trigger for when to act. **Re-elevate to P1 trigger**: the docs folder passes ~40 files and navigation becomes painful. |
| B-028 | P2 | 15m | 2025-12-10 | other | 🙋 Submit the project to a community showcase list | **Prep done**: a submission draft exists. **Remaining action is hands-on**: open the showcase form, rephrase the draft fields in your own voice, submit. Do not auto-submit — the target list requires a human submission. After it is accepted, add the badge and move this row to Done. |
| B-021 | P3 | 30m | 2025-11-28 | infra | 🤖 Add a smoke-test script for the example build | **Source**: builds occasionally break silently between releases. **Scope**: a small script that runs the example build and checks the output exists. **Why P3**: tooling defaults to low priority; elevate only on an active blocker. **Re-elevate to P1 trigger**: a silent build break ships to a reader. |
| B-014 | P3 | recurring | 2025-11-10 | docs | Quarterly link-rot sweep across all docs | **Source**: external links go stale over time. **Scope**: every quarter, run a link checker over the docs and fix or remove dead links. **Why P3 + recurring**: low-stakes housekeeping. |

---

## Done

> Append-only, newest first. Keeps a lightweight history of what shipped so
> the active table stays focused on open work.

| ID | Completed | Item | Outcome |
|----|-----------|------|---------|
| B-041 | 2026-01-10 | Split a large change set into reviewable slices | Shipped — the big batch became four small reviewable units. |
| B-039 | 2026-01-05 | Add a morning reconciliation routine | Shipped — a daily routine now reconciles file state against version history. |
| B-031 | 2025-12-18 | Build the example settings form | Shipped — surfaced the empty-value gap now tracked as B-042. |
| B-024 | 2025-12-01 | Set up the three-layer planning files | Shipped — backlog / roadmap / handoff established as the visible planning surface. |
