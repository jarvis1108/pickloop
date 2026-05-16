# Roadmap

> **SAMPLE FILE** — sanitized illustration of the planning system's shape.
> All workstreams, themes, and notes below are invented placeholders. No real data.

The *strategic* layer. It answers "what am I betting on?" — not the full task
list (that is `backlog.md`) and not the next concrete action (that is
`handoff.md`). The roadmap holds two things: a weekly **Sprint Focus** and a
small set of **workstreams**.

Last updated: 2026-01-12 (weekly review — Sprint Focus refreshed)

---

## Guiding Principle

**Ship, don't perfect.** Keep the project moving while iterating. Don't wait
for everything to be done before releasing anything.

**Tooling and workflow work defaults to P3.** Only elevate a tooling item to
P1 when an active blocker is hurting daily flow. The rule keeps backlog signal
high — if every "I should improve this script" idea sits at P1, prioritization
stops meaning anything.

---

## 🎯 Current Sprint Focus (Week of 2026-01-12)

> The 3–5 things demanding active attention this week. Backlog priorities
> anchor against this list — anything not directly serving these focuses
> defaults to P2 or lower. **Reviewed weekly.** If a focus item drags past two
> weeks unmoved, decide: re-commit / defer / kill.
>
> The `[focus: X]` slugs are how `handoff.md` Pending Actions cross-reference
> these themes.

- 🛠️ **Core polish** `[focus: core-polish]` — tighten the example feature: input
  validation (B-042), more prominent landing-page placement (B-038). Goal is a
  clean first impression for new readers.
- 📖 **Onboarding rewrite** `[focus: onboarding]` — the getting-started guide
  assumes too much prior context (B-040). Split into a 5-minute start and a
  full setup path.
- 🧪 **Tooling reliability** `[focus: tooling]` — only if a blocker surfaces.
  The cleanup linter has a known false-positive risk (B-033, trigger-gated);
  watch for it during routine runs.

**Last reviewed**: 2026-01-12
**Next review**: 2026-01-19 (weekly cadence)

**How the weekly review works**: each pass either (a) marks done items off and
adds new ones, or (b) updates the `Last reviewed` timestamp and bumps
`Next review` by 7 days. If the review is skipped past 7 days, the timestamps
surface the drift. The list is intentionally short — if it grows past 5,
something needs to demote into a workstream rather than live in Sprint Focus.

---

## Workstreams & Priority

> The long-lived lanes of work. This table mirrors the priority shape of the
> backlog but at a coarser grain — it is direction, not a task list.

| Priority | Workstream | Status | Why This Order |
|----------|-----------|--------|----------------|
| **P1** | Core product | Active — example feature shipped, polish in flight | The main thing readers see. Every P1+ item competes against this lane for attention. |
| **P1** | Documentation | Active — getting-started rewrite in progress | Onboarding is the first impression; a confusing guide costs more than a missing feature. |
| **P2** | Tooling & infra | Steady — planning files + cleanup linter operational | Long-tail leverage. Not P1 because each individual tweak is low-cost; deficit comes from cumulative neglect, not skipping one fix. |
| **P3** | Housekeeping | Ongoing — quarterly sweeps | Low-stakes maintenance. Surfaces as recurring backlog rows, not as a focus theme. |

> Tooling/workflow items are not individually listed here — see the Guiding
> Principle (default P3, elevate only on an active blocker).

---

## Core Product

### Status: Active — example feature shipped, polish iteration in flight

### Strategy
- Ship while iterating — don't wait for the polish pass to finish before
  letting readers try the feature.
- Keep the example small and legible. The point is to show the *shape* of the
  system, not to be a finished product.

### Milestones
- [x] Example settings form built (B-031)
- [x] Three-layer planning files established (B-024)
- [ ] Input validation pass (B-042)
- [ ] Landing-page placement decision (B-038)

Action items → `backlog.md`.

---

## Documentation

### Status: Active — getting-started rewrite in progress

### Strategy
- Lead with the simplest happy path. A reader should get one thing working in
  five minutes before seeing any advanced setup.
- Keep examples copy-pasteable.

### Milestones
- [x] Initial docs folder created
- [ ] Getting-started rewrite (B-040)
- [ ] Documentation hosting decision (B-030)

Action items → `backlog.md`.

---

## Tooling & Infra

### Status: Steady — planning files + cleanup linter operational

### Notes
- The planning loop (backlog → selection → execution → review) is the core
  tooling investment; it is documented in the repo README.
- The cleanup linter has a known false-positive risk; an upgrade is staged but
  trigger-gated (B-033) so it does not get done prematurely.

Action items → `backlog.md`.

---

## Weekly Rhythm (Suggested)

| Day | Focus |
|-----|-------|
| Mon–Tue | Core product work |
| Wed | Documentation |
| Thu | Tooling / infra |
| Fri | Review, cleanup, loose ends |
| Sun | **Sprint Focus weekly review** |

---

## Key Files Index

| File | Purpose |
|------|---------|
| `roadmap.md` | **This file** — strategic direction + weekly Sprint Focus |
| `backlog.md` | All action items, sorted by priority |
| `handoff.md` | The next concrete actions for the next work session |
