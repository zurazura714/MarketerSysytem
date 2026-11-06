# Decision records (ADRs)

Architecture Decision Records for MarketerSystem. An ADR records **what was decided and why**. It is the *intent*
layer in the source-of-truth order (see `CLAUDE.md` → "Feature workflow"): it ranks above the implementation brief
and below an explicit decision the user has just made.

## When to write one

- `/design` classifies a change as **ARCHITECTURAL**: a new subsystem, a schema or public API contract change,
  transactions/concurrency, security, a cross-cutting concern, or a new infrastructure dependency.
- **Retroactively**, to record a decision that already exists in the code (see below).
- BOUNDED changes don't need an ADR. The approved design summary lives in the brief.

An ADR is written **only after** the user approves the design ("approval of the idea is not approval of an
unwritten ADR"), and the user then reviews the written ADR. Like every workflow file, it stays **uncommitted** until
the user says to commit it, or until it's included in the feature's first phase commit on the user's "go".

## Naming and status

`docs/decisions/NNNN-short-kebab-slug.md`, using the next free 4-digit number, never reused.

| Status | Meaning |
|---|---|
| `Proposed` | written, awaiting the user's review |
| `Accepted` | approved; binding intent |
| `Accepted (retroactive)` | records a decision already implemented before this workflow existed; binding like `Accepted` |
| `Superseded by NNNN` | replaced; keep the file, add the pointer |
| `Rejected` | considered and declined; keep it for the record |

ADRs are immutable in spirit. Don't rewrite history. Small corrections go in a dated **Amendments** section,
and a changed decision gets a new ADR that supersedes the old one.

## Retroactive ADRs (backfilling existing code)

Use `/design record the decision behind <X>`. `/design` classifies the request as `ALREADY IMPLEMENTED`,
reconstructs the decision from the code, tests and git history, presents it for approval, and then writes an ADR
with status `Accepted (retroactive)`. It produces no brief and no code changes. The **Evidence** section must cite
real files and commits (e.g. `b0f089d` "Refactor 2"). **Consequences** links any known defects in
`CLAUDE-project.md` §6.

## Template

```markdown
# NNNN — <Decision title>

- **Status:** Proposed | Accepted | Accepted (retroactive) | Superseded by NNNN | Rejected
- **Date:** YYYY-MM-DD
- **Depth:** BOUNDED | ARCHITECTURAL
- **Relationships:** Implements / Changes / Supersedes / Uses <NNNN or spec path>

## Context
The problem, the forces at play and the current state of the repository (with file paths).

## Decision
What we do, stated so a builder can follow it.

## Alternatives considered
Each option with why it was not chosen.

## Consequences
What gets easier, what gets harder, new risks, follow-up work, linked defects.

## Evidence
Files, tests and commits that implement or justify this decision.

## Amendments
_(dated entries only)_
```

## Prior design records (accepted, ADR-equivalent)

These were written before this folder existed. They count as accepted design records and stay where they are:

- `docs/superpowers/specs/2026-06-11-docker-design.md`: Month-1 containerization design.
- `docs/superpowers/specs/2026-11-05-claude-feature-workflow-design.md`: this Claude feature workflow.

New decisions go here, in `docs/decisions/`.
