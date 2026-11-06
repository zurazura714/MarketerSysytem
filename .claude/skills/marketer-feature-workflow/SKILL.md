---
name: marketer-feature-workflow
description: |
  MarketerSystem lifecycle coordinator for carrying a feature or fix from discovery through
  design, brief, implementation, user review, runtime verification, documentation, and handoff.
  Use when deciding which workflow stage/command runs next, what durable artifact must already
  exist, whether a gate (design approval, brief approval, phase review, user review verdict,
  verification) has been passed, how to read or update the brief's Status line / phase checklist /
  Review log, or how a fresh session recovers feature state without chat history. Coordinates
  the workflow; does not replace /design, /brief, /implement, /review, /pr-review, /verify,
  /complete, or /handoff.
---

# MarketerSystem feature workflow

This skill answers: *What stage are we in? What artifact should exist? Which command runs next? Is the next
gate passed? What must survive into a fresh session? When must work go back to design?*

The detailed behavior of each stage lives in its command (`.claude/commands/*.md`). Don't duplicate it here.

**Scope exemption:** while the user is learning Docker, Docker work follows its own standing rule in `CLAUDE.md`
(the user drafts, Claude reviews, progress goes in `CLAUDE-docker-learning-v2.md`) and **never** goes through
this workflow. Once the user declares Docker learning finished, container and Azure work joins the workflow.

**Plugins:** in this repo the project commands own the feature lifecycle. Don't invoke superpowers,
pr-review-toolkit or code-review skills inside a workflow stage.

---

## 1. The lifecycle

```text
/design ──► approved design (+ ADR when ARCHITECTURAL)
   ▼
/brief ──► approved brief (phased)
   ▼
/implement ──► phase 1 (uncommitted) ─► STOP: user reviews ─► "go" = commit phase 1 ─► phase 2 ─► STOP … (or "run all phases")
   ▼
/review ──► Claude's findings + review packet ─► USER's verdict (binding)
   ▼
/pr-review (before merging the feature branch into its base, normally master)
   ▼
/verify ──► http/<feature>-flow.http + VERIFICATION verdict
   ▼
/complete ──► docs synced ─► FEATURE COMPLETE
   ▼
/handoff (any time work pauses or changes session)
```

**Claude always implements; the user is the reviewer.** There is no "human implements from the brief" path in
this repo. The brief still has to be self-contained, because the *user* reviews against it and fresh sessions
execute from it.

## 2. Durable artifacts (the workflow's memory)

| Artifact | Answers | Role |
|---|---|---|
| `docs/decisions/NNNN-*.md` (+ `docs/superpowers/specs/*` prior records) | What was decided, and why? | intent |
| `docs/briefs/<feature>-implementation-brief.md` | What work, in what order, and where are we? | execution contract **and gate ledger** |
| code / tests / migrations | What exists right now? | reality |
| `http/<feature>-flow.http` | Does it work through the real API? | runtime proof |
| `README.md`, `CLAUDE-project.md`, `CLAUDE.md` | How the system works and what's known broken | project docs |
| `docs/handoffs/<feature>-handoff.md` | Where active work stands | transfer |

A fresh session reconstructs the feature from these plus `git status`/`git log`. Never from the old chat.

## 3. Source-of-truth order

1. The user's explicit current requirement and approved decisions
2. Accepted ADRs (`Accepted`, `Accepted (retroactive)`) and prior design records
3. Current code, tests and migrations
4. The approved implementation brief
5. `CLAUDE.md`, `CLAUDE-project.md` and `.claude/rules/`
6. `marketer-*` skills (method, not authority)
7. Similar existing code
8. General framework knowledge

A brief can't override an ADR. If an ADR and the code disagree, **surface the conflict** and never pick silently.

## 4. Gate ledger formats (the brief carries them)

Every brief starts with this block. Commands read it to check gates and update it as stages pass.

```markdown
**Status:** <status value> — YYYY-MM-DD
**Branch:** feature/<slug>  (base: <base>)
**Design:** <ADR path, spec path, or "bounded design approved YYYY-MM-DD (Q1 = A, …)">

### Phases
- [ ] Phase 1 — <title> — user reviewed
- [ ] Phase 2 — <title> — user reviewed
**Run all phases:** not granted

### Review log
_(none yet)_
```

Rules:
- **`<base>`** is the branch a feature starts from and merges back into. It's `master` by default, but only if
  `master` contains the workflow itself: `git ls-tree master -- .claude/commands/implement.md CLAUDE-project.md` must
  list both files. As of 2026-11-05 it doesn't, because the workflow lives on `DockerTester` until that's merged. Until
  then, ask the user and record the chosen base in the brief. Every git range in the commands uses `<base>`, never a
  hard-coded `master`.
- A phase box is ticked **only** after the user's explicit go-ahead: `- [x] Phase 1 — <title> — user reviewed YYYY-MM-DD`.
- When the user says "run all phases", record `**Run all phases:** granted YYYY-MM-DD`. From then on `/implement`
  doesn't stop between phases, but it still reports each one.
- **Commits need the user's go-ahead** (user rule, 2026-11-05). A phase stays uncommitted while the user reviews it.
  The user's "go" ticks the box **and** is the permission to commit that phase. "Run all phases" grants it for every
  phase. The first phase commit also includes the brief and its ADR if they're still uncommitted, and the phase
  summary lists exactly what will be committed. Every other stage's writes (Review log lines, `.http` flows, docs,
  handoffs) stay uncommitted until the user asks.
- `/review` and `/pr-review` append one Review log entry per run:
  `- YYYY-MM-DD /review — Claude recommends <APPROVE|APPROVE WITH NITS|REQUEST CHANGES>; user verdict: <… or pending>`
  The user's verdict is filled in when the user gives it, and **only the user's verdict passes the gate**.
- `/verify` appends `- YYYY-MM-DD /verify — <VERIFICATION PASSED|FAILED|BLOCKED> (http/<feature>-flow.http)`.

## 5. Status model

`DISCOVERY` · `DESIGN PENDING APPROVAL` · `ADR APPROVED` · `BRIEF PENDING APPROVAL` · `READY TO IMPLEMENT` ·
`IMPLEMENTING` · `PHASE AWAITING USER REVIEW` · `IMPLEMENTATION READY FOR REVIEW` · `REVIEW CHANGES REQUESTED` ·
`REVIEW APPROVED` · `VERIFYING` · `VERIFICATION FAILED` · `VERIFICATION BLOCKED` · `VERIFICATION PASSED` ·
`COMPLETING DOCS` · `FEATURE COMPLETE` · `BLOCKED BY DESIGN` · `BLOCKED BY PREREQUISITE`

Never claim `FEATURE COMPLETE` before review, verification and docs are done. It also doesn't mean merged or deployed.

## 6. Gates

| Gate | Passed when |
|---|---|
| Design → brief | the user explicitly approves the design decision ("I like the direction" ≠ approved) |
| ADR | written only after approval, only for ARCHITECTURAL depth or a retroactive record, then reviewed by the user |
| Brief → implement | `BRIEF READY FOR USER REVIEW` → the user approves → Status `READY TO IMPLEMENT` |
| Phase → next phase | the user's go-ahead (box ticked, phase committed) or Run all phases granted |
| Review → verify | the latest `/review` (or `/pr-review`) entry in the Review log has user verdict `APPROVE` or `APPROVE WITH NITS` (`/verify` lines don't count). Claude recommends `REQUEST CHANGES` while any P0/P1/P2 is open, but the user's verdict decides |
| Fix loop | `REVIEW CHANGES REQUESTED` or `VERIFICATION FAILED` → `/implement` adds a user-confirmed "Fixes" phase → `/review` again |
| Verify → complete | review gate passed **and** the latest `/verify` entry is `VERIFICATION PASSED` |

## 7. Minor vs material deviation

**Minor** (report and continue): a renamed file, a moved helper, a DI registration the brief forgot, a different
fixture name.

**Material** (STOP and return to `/design` or `/brief`): a new decision about architecture or layer ownership, schema
or cascade semantics, the public API contract (routes, DTO fields, status codes), authorization, transaction or
concurrency boundaries, **payout math or recruitment-chain semantics**, migration/data strategy, or sequencing and
prerequisites.

## 8. Variants

| Case | Flow |
|---|---|
| **Bounded bug fix** (e.g. a `CLAUDE-project.md` §6 defect) | `/design` (root cause: what failed, why, blast radius, why tests missed it, prevention) → brief → implement with a **regression test that fails first** → review → verify (also flips the defect's request in `http/known-defects.http` to the correct expectation) → complete (moves the defect to §6 "Fixed") |
| **Retroactive decision** | `/design record the decision behind X` → `ALREADY IMPLEMENTED` → approval → ADR `Accepted (retroactive)`. No brief, no code |
| **Spike** | `/design` classifies SPIKE → exact question → approved investigation → findings. No production code; a real decision goes back to `/design` |
| **Prerequisite missing** | Name it, design and build it first, then return. Never hide foundations inside a feature |
| **Partially implemented** | The design and brief cover only the delta |

## 9. Fresh-session read order

`CLAUDE.md` → the command for the next stage → handoff (if any) → ADR/design → brief (Status, Phases, Review log)
→ `git status` / `git log <base>..HEAD` → only the relevant rules, skills and code.

Good session boundaries: after `/design` (only when an ADR was written; a BOUNDED design lives only in the chat, so
run `/brief` in the same session), after `/brief`, between `/implement` phases on large features, before `/review`,
and before `/verify`.

## 10. Specialists: only when triggered

| Concern | Skill / agent |
|---|---|
| Adding or changing an entity, service, endpoint or DTO across layers | `marketer-service-slice`, agent `service-slice-implementer` |
| Bonus rates, payout generation, `UsedForPayment`, `GenerationChain`, recruiter rules, sale price snapshot | `marketer-payout-rules`, agent `payout-rules-reviewer` |
| `OnModelCreating`, migrations, seeds, precision, cascades | `marketer-migration-safety` |
| Runtime proof | `marketer-http-verification` |
| Whole-branch pre-merge review | `marketer-pr-review` |
| Focused tests for a slice | agent `service-test-writer` |

One general agent at most, plus one specialist only when its concern is touched. No fan-out.

## 11. Stop conditions

Stop when a material decision belongs to an earlier stage, sources conflict, a prerequisite is missing, scope no
longer matches the brief, verification reveals different intended behavior, or docs would require inventing a
contract. **Return to the earliest stage that can resolve it.** Don't solve a design problem in implementation, a
code problem in documentation, or a verification problem by changing the expected outcome.
