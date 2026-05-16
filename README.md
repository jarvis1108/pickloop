# pickloop

A small, sanitized example of a file-based planning loop where an AI agent
reads the same planning files a human uses, proposes options, and does scoped
work that lands as reviewable pull requests.

> **The most useful AI workflow here is not a prompt. It is a review loop.**

This is **v0** — a deliberately tiny artifact. One README, three sample files,
one diagram. It is an *evolving working example*, not a finished product. The
imperfection is part of the point: visible files, review loops, and version
history let a workflow improve in the open without pretending it is final.

---

## Why this exists

Working with an AI agent over a long project runs into three recurring
problems:

1. **Chat memory drifts.** Context from earlier sessions gets stale or lost.
2. **Strategy gets fuzzy.** "What should I even do next?" is hard to answer
   when work is scattered.
3. **Async AI work is hard to review.** A big undifferentiated change is
   exhausting to check.

The fix is not a cleverer prompt. It is to make the human decision layer
**visible** — to put strategy, next actions, and execution boundaries into
plain files the agent can read. Then the agent can help with all three
problems without becoming the source of truth.

The thesis: *use AI less as an output machine and more as an operating layer
for deciding what to do next, preserving context, and turning messy work into
reviewable slices.*

---

## The loop

The system has four layers. See [`diagram.md`](diagram.md) for the full
schematic; here is the narrative version.

```
visible files  →  direction & options  →  scope confirmed  →  pre-plan/spec  →  branch / PR review
 (strategy)        (selection)            (selection)         (execution)        (review)
       ▲                                                                              │
       └──────────────────────  outcomes flow back  ◀──────────────────────────────────┘
```

### 1. Visible planning files (strategy)

Three plain Markdown files hold the strategy. They are the *source of truth* —
not the chat history.

- **`backlog.md`** — the open-horizon catalog. Every task you *might* do, sorted
  by priority. Answers "what could I work on?"
- **`roadmap.md`** — the strategic layer. A weekly **Sprint Focus** (3–5 themes)
  plus longer-lived workstreams. Answers "what am I betting on?"
- **`handoff.md`** — the next-action layer. A short, overwritten todo list.
  Answers "when I next sit down, what do I do?"

Each file answers a *different* question over a *different* time horizon. The
same task can be referenced across all three without duplicating its content —
the backlog ID is the anchor.

The agent reads these files at the start of any session. Because strategy
lives in files instead of chat scrollback, it survives across sessions and the
agent can always re-ground itself.

### 2. Direction and options (selection)

When it is time to pick work, the agent reads the backlog and roadmap and
**proposes directions** — a ranked set of candidates, with the trade-offs
framed. It does not just start the top item.

For async work especially, the rule is: *ask the agent to propose directions
first, before it generates any detailed plan.* Direction is cheap to discuss
and expensive to get wrong.

### 3. Scope confirmation (selection)

Before any work begins, the human **confirms the scope** — which item, how
big, what is explicitly out of bounds. This is the gate. Nothing gets built
until it is passed.

This is where human judgment lives: direction, scope, risk, timing, taste. The
agent is good at options and execution; it should not be guessing at scope.

### 4. Confirmed pre-plan / spec (execution)

*After* scope is agreed, the agent writes a **detailed pre-plan or spec** — the
concrete steps, files, and expected outcome. The human OKs it (a light check
for a small task; a closer read for anything risky). Then the agent does the
work in an **isolated workspace** so it can be reviewed or discarded cleanly.

The ordering matters: a detailed plan comes *after* scope agreement, never
before. Planning a task in depth before agreeing it is worth doing just wastes
the planning.

### 5. Branch / PR review (review)

Every sizeable change lands as **one small pull request**. The human reviews
it and approves, requests changes, or drops it. Merging is always a human
decision.

Small PRs are a reviewer-empathy move: a 200–400 line change with a one-line
title is something a human can actually review. A giant batch is not.

### Outcomes flow back

After review, results flow back *up* into the visible files: merged work marks
its backlog row Done, new findings become new backlog rows, and the next
concrete actions update `handoff.md`. The loop closes — and because everything
is in version-controlled files, the workflow itself improves in public.

---

## What is in this repo

| File | What it is |
|------|------------|
| `README.md` | This file — explains the loop |
| `diagram.md` · `diagram.png` · `diagram.excalidraw` | The four-layer schematic — rendered PNG embedded in `diagram.md`, with the editable Excalidraw source alongside |
| `samples/backlog.md` | Sanitized sample — the open-horizon task catalog |
| `samples/roadmap.md` | Sanitized sample — the strategic layer + Sprint Focus |
| `samples/handoff.md` | Sanitized sample — the next-action todo list |

The three sample files use **invented placeholder content only** — generic
example tasks (`B-042`, "add input validation to the example form", etc.).
They show the *shape* of the system: the table schemas, the tag conventions,
the sort rules, the cross-file references. They are not a real backlog.

---

## What this proves

The interesting signal here is not "I use AI to write things." It is the
design of a human–AI division of labor:

| Signal | What it shows |
|--------|---------------|
| Systems thinking | Fuzzy work is split into layers, each with one source of truth. |
| Judgment, made visible | Clear rules for what enters the backlog, what waits for a trigger, what stays a human-only call. |
| AI collaboration maturity | Not blind delegation — every async task has a scope, a stop condition, and a review surface. |
| Operational craft | Files plus version history resist chat-memory drift. |
| Reviewer empathy | Big batches are split into small PRs so the review surface stays manageable. |

The point is not to automate judgment. It is to make judgment easier to
*see, review, and revise.*

---

## Status and scope

- **v0** — intentionally minimal. It is meant to travel alongside conversations
  about AI-assisted workflows, not to be a polished product.
- This template is **adapted from a private working system** after sanitization.
  No real tasks, names, or personal data appear here.
- It is expected to evolve. Treat it as a thinking artifact with a version
  history, not a finished spec.
