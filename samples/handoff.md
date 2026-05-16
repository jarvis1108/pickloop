# Session Handoff

> **SAMPLE FILE** — sanitized illustration of the planning system's shape.
> All actions and state below are invented placeholders. No real data.

The *next-action* layer. It answers one question: "when I next sit down, what
do I actually do?" Kept short and overwritten each session — it is a living
todo list, not an append-only log.

Last updated: 2026-01-12 (after the core-polish planning session)

> **Conventions** (apply on every edit):
>
> - **Pending Actions = what the human needs to do.** Only items with a
>   concrete action. Passive "waiting on a reply" items belong in their own
>   tracking files, not here. No action and no deadline → it does not belong.
> - **Every Pending Action must carry an explicit reference** — either a
>   pointer to a backlog row (`→ B-XX`), a pointer to a dedicated source-of-
>   truth file, or an explicit `(one-off)` marker for genuine throwaway items.
>   Don't duplicate the backlog row's content; the backlog ID is the source of
>   truth.
> - **Focus tag**: actions tied to a Sprint Focus theme append
>   `[focus: <slug>]`, matching the slugs defined in `roadmap.md`.
> - **Maintenance rule**: when updating handoff, scan Pending Actions —
>   (1) remove completed or stale items, (2) add carry-over items from the
>   current session, (3) link to detail files so the next session can jump
>   straight in.

---

## Pending Actions

- **🔍 Decide landing-page placement for the example feature** `[focus: core-polish]` (→ B-038): three options on the table — move into the hero, add a one-line callout, or just adjust spacing. This needs a human judgment call before the agent can implement. Pick one at the start of the next session.
- **✏️ Review the getting-started rewrite draft** `[focus: onboarding]` (→ B-040): the agent has a draft of the split 5-minute / full-setup structure ready. Read it as a fresh reader would and confirm the 5-minute path actually works unaided.
- **📤 Submit the project to the community showcase** (→ B-028): the submission draft fields exist. Open the showcase form, rephrase the fields in your own voice, and submit — the target list requires a human submission, so this stays a hands-on action.
- **🧭 Publish decision pending for the public-sample repo** (→ B-035): v0 of the sanitized template is staged privately. Whether to publish it as a public repo is an explicit human decision — review the sanitized files first, then decide publish vs keep-private.

## Active State

- **Core product**: example settings form shipped (B-031); input validation (B-042) in flight; landing-page placement (B-038) blocked on the decision above.
- **Documentation**: getting-started rewrite draft ready for review; hosting decision (B-030) parked until the docs folder grows.
- **Tooling**: planning files (backlog / roadmap / handoff) operational. Cleanup linter has a known false-positive risk — upgrade staged but trigger-gated (B-033).
- **Public-sample repo**: v0 staged privately — sanitized backlog / roadmap / handoff samples + README + layered diagram. Not yet published.
