# The Four Layers

A schematic of how the planning loop separates concerns. Each layer answers a
different question and has a different owner. The AI agent reads every layer
but is the source of truth for none of them — that is the whole point.

![The Planning Loop — four layers in a clockwise cycle](diagram.png)

> Editable source: [`diagram.excalidraw`](diagram.excalidraw) — open it at [excalidraw.com](https://excalidraw.com).

## Why the layering matters

| Layer | Question | Owner | Source of truth |
|-------|----------|-------|-----------------|
| Strategy | What am I betting on? | Human | `roadmap.md`, `backlog.md` |
| Selection | What next? Is scope right? | Human + agent | the confirmed scope |
| Execution | Do the work in-bounds | Agent | the branch / PR |
| Review | Merge, revise, or drop? | Human | the human's call |

The key invariant: **the AI agent reads every layer and owns none of them.**
It proposes, drafts, and executes — but direction, scope, and the merge
decision all stay with the human. The visible files are what make that
division of labor possible: because strategy lives in plain files the agent
can read, it can help without becoming the source of truth.
