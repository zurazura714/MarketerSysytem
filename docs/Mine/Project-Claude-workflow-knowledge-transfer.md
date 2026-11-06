# MarketerSystem × Claude Code — Workflow Knowledge-Transfer Guide

> **What this is.** A study guide to the Claude Code setup in this repository: every command, skill, agent and
> rule, the workflow that connects them, the ideas behind them, and how it differs from the Craftsmen setup it was
> adapted from.
>
> **Source.** The `MarketerSysytem` repository. `.claude/` and the `CLAUDE.md` "Feature workflow" section were created
> on 2026-11-05 on branch `DockerTester` (commits `eb8a8fb` → `c441043`) from the design
> `docs/superpowers/specs/2026-11-05-claude-feature-workflow-design.md`.
> **Revised 2026-11-05 (later the same day):** fix loops added; `/verify` gate wording aligned; baseline `.http`
> files for Visual Studio 2022; commit-on-go (nothing is committed without your go-ahead); and facts re-verified
> against the running API (rounding, DI instances, enum serialization).
> If the repository and this document disagree, **the repository wins**. Update this guide when `.claude/` changes.
>
> **The Craftsmen original** stays in `docs/Mine/craftsmen-claude-workflow-knowledge-transfer.md`, with its files in
> `docs/Mine/.claude/`. It's reference material only and never applies to this repo.

---

## Contents

1. [TL;DR](#1-tldr)
2. [Quick reference (cheat sheet)](#2-quick-reference-cheat-sheet)
3. [The building blocks: how Claude Code loads each piece](#3-the-building-blocks-how-claude-code-loads-each-piece)
4. [The source-of-truth model](#4-the-source-of-truth-model)
5. [The feature lifecycle](#5-the-feature-lifecycle)
6. [Commands (8)](#6-commands-8)
7. [Skills (6)](#7-skills-6)
8. [Agents (4)](#8-agents-4)
9. [CLAUDE.md and the path-scoped rules (6)](#9-claudemd-and-the-path-scoped-rules-6)
10. [Durable artifacts: the workflow's memory](#10-durable-artifacts-the-workflows-memory)
11. [Backfilling decisions for existing code](#11-backfilling-decisions-for-existing-code)
12. [Transferable principles](#12-transferable-principles)
13. [Craftsmen → MarketerSystem: what changed and why](#13-craftsmen--marketersystem-what-changed-and-why)
14. [Plugins (superpowers & co.) in this repo](#14-plugins-superpowers--co-in-this-repo)
15. [Starting new projects (placeholder)](#15-starting-new-projects-placeholder)
16. [Appendix A: file inventory](#appendix-a-file-inventory)
17. [Appendix B: glossary](#appendix-b-glossary)

---

## 1. TL;DR

- This repo turns Claude Code into a **gated feature pipeline**:
  `/design → /brief → /implement → /review → /pr-review → /verify → /complete`, plus `/handoff` to move work between
  sessions.
- **Claude writes the code, and you review it.** `/implement` works in small **review phases**. Each phase is left
  **uncommitted** while you review it with `git diff`, and **your "go" is what commits it**. Nothing is committed
  without you. `/review` gives you a review packet and its *recommended* verdict, and **your verdict is the one that
  counts**.
- Each command **owns one stage**: strict "allowed writes", an exact verdict vocabulary, and a report template.
  Nothing moves forward without an explicit approval or a passing verdict.
- **Knowledge is layered by how often it's needed:**
  - `CLAUDE.md` (always loaded): the project map, plus a short "Feature workflow" section with the source-of-truth
    order, gates, plugin rule and Docker exemption.
  - `.claude/rules/*.md` (6 files, loaded only when matching files are touched): per-layer conventions.
  - `.claude/skills/marketer-*/SKILL.md` (6, loaded on demand): *how* to do one kind of task.
  - `.claude/agents/*.md` (4): focused workers that run in their own context window.
  - Repository artifacts (ADRs, briefs, `.http` flows, handoffs): the memory between sessions.
- **The brief is also the gate ledger.** Its header holds the Status, a phase checklist and a Review log, so a fresh
  session knows exactly which gates have passed.
- **Skills and agents are never the authority.** Accepted ADRs and current code are. The payout skill even says
  "never trust this file's numbers; reconstruct them from the code."
- **Evidence over assertion:** green tests ≠ approval, HTTP 200 ≠ pass (check the database), a payout POST response ≠
  the stored amount (it's unrounded), Claude's recommendation ≠ your verdict, "feature complete" ≠ merged.
- **Docker learning is exempt** while you're learning. Afterwards, Docker and Azure work joins the workflow.

---

## 2. Quick reference (cheat sheet)

### 2.1 Which command, when

| Situation | Run | Result |
|---|---|---|
| New idea, roadmap item, or a defect from `CLAUDE-project.md` §6 | `/design <description>` | classification, grouped questions with recommendations, design decision, then an ADR if warranted |
| You want the reasoning behind existing code written down | `/design record the decision behind <X>` | ADR with status `Accepted (retroactive)` (§11) |
| Design (or ADR) approved | `/brief <ADR path / feature>` | `docs/briefs/<feature>-implementation-brief.md` with phases and a gate ledger |
| Brief approved | `/implement <brief>` | Phase 1 code + tests, **uncommitted** → **stops for your review** |
| You reviewed a phase and it's fine | `go` (in the same session), or `/implement <brief> go` (in a new one) | that phase is ticked **and committed**, then the next phase runs |
| You want changes in the phase | tell it what to change | changes applied (still uncommitted), phase re-presented |
| `/review` said REQUEST CHANGES, or `/verify` FAILED | `/implement <brief>` | proposes one "Fixes" phase → you confirm → it runs → `/review` again |
| You don't want to stop between phases | "run all phases" | recorded in the brief; phases run and commit back to back |
| All phases done | `/review` | findings + review packet + Claude's recommendation; **you reply with your verdict** |
| Before merging the branch to `master` | `/pr-review` | whole-branch check + merge advice; you give the verdict |
| Your review verdict is APPROVE | `/verify <feature>` | `http/<feature>-flow.http` + `VERIFICATION PASSED / FAILED / BLOCKED` |
| Verified | `/complete <feature>` | `README.md`, `CLAUDE-project.md` and `CLAUDE.md` synced → `FEATURE COMPLETE` + a proposed commit (you say when) |
| Pausing or switching session | `/handoff` | `docs/handoffs/<feature>-handoff.md` with **one** next action |

Example run (illustrative):

```text
/design §6 #2: concurrent payout runs double-pay
/brief  docs/decisions/0001-payout-run-concurrency.md
/implement docs/briefs/payout-run-concurrency-implementation-brief.md
   ... Phase 1 summary ... → you: "go"
   ... Phase 2 summary ... → you: "go"
/review            → you: "APPROVE WITH NITS"
/pr-review         → you: "APPROVE"
/verify payout-run-concurrency
/complete payout-run-concurrency
```

Answering design questions compactly works well: "Q1 = A, Q2 = B". `/design` records the answers in the design
decision, and `/brief` copies them into the brief header.

### 2.2 Verdict vocabulary (exactly one per run)

| Stage | Possible results |
|---|---|
| `/design` | `DISCOVERY STOP` · `SPIKE READY` / `SPIKE COMPLETE` · `BOUNDED DESIGN APPROVED` · `ADR READY FOR USER REVIEW` |
| `/brief` | `BRIEF READY FOR USER REVIEW` |
| `/implement` | `PHASE AWAITING USER REVIEW` · `IMPLEMENTATION READY FOR REVIEW` · `BLOCKED BY DESIGN` |
| `/review`, `/pr-review` | Claude **recommends** `APPROVE` · `APPROVE WITH NITS` · `REQUEST CHANGES`, and **you decide** (or a stop: `IMPLEMENTATION NOT READY FOR REVIEW` when phases are unticked) |
| `/verify` | `VERIFICATION PASSED` · `VERIFICATION FAILED` · `VERIFICATION BLOCKED` |
| `/complete` | `FEATURE COMPLETE` · `COMPLETION BLOCKED` |
| `/handoff` | `HANDOFF READY` + stage + exactly one next action |

### 2.3 Classification vocabulary (used by `/design`)

- **Repository state:** `NEW` · `PARTIALLY IMPLEMENTED` · `ALREADY IMPLEMENTED` · `PREREQUISITE MISSING` ·
  `CONFLICTS WITH EXISTING DESIGN` · `AMBIGUOUS / INCOMPLETE`
- **Process depth:** `SPIKE` (research, no production code) · `BOUNDED` (a small change to an existing flow) ·
  `ARCHITECTURAL` (schema/cascade, public API shape, transactions/concurrency, payout/chain semantics, auth, new
  infrastructure). Depth can be **raised** when hidden complexity appears. It is never silently lowered.

### 2.4 Severity and finding format (all reviews)

| Severity | Meaning | MarketerSystem examples |
|---|---|---|
| `P0 — BLOCKER` | destructive, money-incorrect, or unusable | wrong bonus amount, a sale flagged paid without payments, a cascade deleting payment history |
| `P1 — MUST FIX` | wrong or missing required behavior | unapproved DTO change, missing `HasPrecision`, no rerun test for payouts |
| `P2 — SHOULD FIX` | real but lower-risk | N+1 query, missing boundary test, drive-by refactor |
| `NIT` | optional | naming, comment wording |

Any P0/P1/P2 ⇒ Claude recommends `REQUEST CHANGES`.

```markdown
### [P1] Short finding title
**Location:** `path/to/file.cs:123`        (missing work: "Missing — expected <what>")
**Problem:** what is wrong
**Why it matters:** business, money, data or runtime consequence
**Required fix:** concrete direction
**Evidence:** brief step / ADR / rule / test / observed behavior
```

### 2.5 Deviation blocks (during `/implement`)

```markdown
**Implementation deviation**                      ← minor: report, then continue
- Brief expected:
- Repository reality:
- Adjustment:
- Design impact: none

**Implementation blocked by design decision**     ← material: STOP
- What was discovered
- Why the brief cannot resolve it
- Options
- Recommendation
- Revisit: /design or /brief
```

**Material** means a new decision about: architecture or layer ownership, schema or cascade semantics, the public
API (routes, DTO fields, status codes), authorization, transaction or concurrency boundaries, **payout math or
recruitment-chain semantics**, migration/data strategy, or sequencing and prerequisites.

### 2.6 Fresh-session read order

`CLAUDE.md` → the command for the next stage → handoff file (if any) → ADR/design → brief (**Status, Phases, Review log**)
→ `git status` / `git log <base>..HEAD` → only the relevant rules, skills and code. **Don't re-feed the old chat.**

### 2.7 Day-to-day tips

- Start each stage in a fresh session. The artifacts carry the state.
- If Claude starts writing code during `/design` or `/brief`, stop it. Those stages forbid production code.
- When reviewing a phase, start with the brief's **"User checks"** for that phase, then the "Also look at" pointers.
- Reply to `/review` with a clear verdict word. Until you do, the Review log says `pending` and `/verify` will refuse to run.
- Ask "run all phases" only for small, low-risk briefs. Phase stops are your main quality lever.
- Saying "docker learning, I finished X" still triggers the Docker standing rule, not this workflow.
- **Nothing is committed without you.** Review a phase with `git diff`. Your "go" commits exactly the files listed in the
  phase summary. `/review`, `/verify` and `/complete` leave their files uncommitted and tell you what's pending.
- **Stage what you've reviewed.** `git add` the parts you accept; Claude's later edits then show up on their own in
  `git diff` (unstaged), and `/implement` asks before committing anything that differs from what you staged.

---

## 3. The building blocks: how Claude Code loads each piece

| Piece | Location here | When it enters Claude's context | Triggered by | Best used for |
|---|---|---|---|---|
| Project memory | `CLAUDE.md` | every session, automatically | — | facts and rules needed in **every** task |
| Knowledge files | `CLAUDE-project.md`, `CLAUDE-microservices.md`, `CLAUDE-docker*.md` | when `CLAUDE.md` points there or a command reads them | Claude | domain spec, defects, roadmap analysis |
| Path-scoped rules | `.claude/rules/*.md` with `paths:` globs (6) | when Claude works with files matching the globs | file access | per-layer conventions |
| Slash commands | `.claude/commands/*.md` (8) | when you type `/name …`; `$ARGUMENTS` is replaced by the text after the command | you | a workflow **stage** with gates and a verdict |
| Skills | `.claude/skills/marketer-*/SKILL.md` (6) | the `description` is always visible; the body loads when invoked | Claude or you | **how** to do one kind of task |
| Subagents | `.claude/agents/*.md` (4) | when a command delegates; runs in a **separate context window** and returns one report | the main session | focused work that would flood the main context |
| Auto-memory | `~/.claude/projects/<repo>/memory/` (personal, not in git) | `MEMORY.md` index each session | Claude / you | personal lessons, environment traps |
| Plugins | user-level `enabledPlugins` | per plugin | your setup | generic skills; **not used inside workflow stages here** (§14) |
| Repository artifacts | `docs/decisions`, `docs/briefs`, `http/`, `docs/handoffs` | read by commands when needed | commands | **durable memory between sessions** |

Notes:
- Commands name skills and agents **in plain text** ("use the `feature-reviewer` agent"). There's no wiring file;
  the instruction is the wiring.
- An agent's `tools:` line limits what it can do. Reviewers have `Read, Grep, Glob, Bash` (no `Edit`/`Write`). The
  implementer and test writer also have `Edit, Write`. The read-only **commands** are read-only because their
  instructions say so, and `Bash` could still change files.
- `docs/Mine/.claude/` also contains (Craftsmen) skills. Claude Code only surfaces them when working on files under
  `docs/Mine/`. The `marketer-` prefix keeps the two sets from colliding.

### 3.1 How the pieces connect

| Command | Skills it uses | Agents it may delegate to | What it writes |
|---|---|---|---|
| `/design` | `marketer-feature-workflow` (+ `marketer-payout-rules` invariants when money is involved) | none | one ADR in `docs/decisions/` (only after approval, only if warranted) |
| `/brief` | `marketer-feature-workflow` (header formats) | none | one brief in `docs/briefs/` |
| `/implement` | `marketer-service-slice`; `marketer-payout-rules` / `marketer-migration-safety` when triggered | `service-slice-implementer`, `service-test-writer` (optional) | code, tests, migrations, brief header ticks; one commit per phase **on your "go"** |
| `/review` | `marketer-migration-safety` when the schema changed | `feature-reviewer`; `payout-rules-reviewer` only when money/chain code changed | one Review log line |
| `/pr-review` | `marketer-pr-review` (+ specialists when triggered) | `feature-reviewer`, `payout-rules-reviewer` when triggered | one Review log line |
| `/verify` | `marketer-http-verification` | none | `http/<feature>-flow.http` (+ the fixed defect's request in `http/known-defects.http`) + a Review log line |
| `/complete` | `marketer-feature-workflow` | none | docs only, then a proposed commit |
| `/handoff` | `marketer-feature-workflow` | none | one handoff file |

```text
                 CLAUDE.md (always)        .claude/rules/* (by file path)
                        │                            │
 /design ───────────────┴──── discovery, questions, design ─────────────► docs/decisions/NNNN-*.md
 /brief  ─────────────────── re-verify repo, phased steps, gate ledger ──► docs/briefs/*-implementation-brief.md
 /implement ─► [service-slice-implementer] + marketer-service-slice ─────► code, tests (uncommitted) ─► YOU review ─► "go" = commit
 /review ────► [feature-reviewer] (+ [payout-rules-reviewer]) ──────────► review packet ─► YOUR verdict ─► Review log
 /pr-review ─► marketer-pr-review (+ specialists) ──────────────────────► merge advice ─► YOUR verdict
 /verify ────► marketer-http-verification ──────────────────────────────► http/*-flow.http + DB checks
 /complete ──► marketer-feature-workflow ───────────────────────────────► README / CLAUDE-project.md / CLAUDE.md
 /handoff ───► marketer-feature-workflow ───────────────────────────────► docs/handoffs/*-handoff.md
```

---

## 4. The source-of-truth model

The most important idea in the setup. When sources disagree, Claude uses this order (from `CLAUDE.md`):

1. Your explicit current requirement and approved decisions for the active task.
2. Accepted ADRs in `docs/decisions/` (including `Accepted (retroactive)`) and the prior design records in
   `docs/superpowers/specs/`: **intent**.
3. Current code, tests and migrations: implemented **reality**.
4. The approved implementation brief: scope and execution order.
5. `CLAUDE.md`, `CLAUDE-project.md` and the applicable `.claude/rules/`.
6. The `marketer-*` skills.
7. Similar existing code.
8. General framework knowledge.

What follows from it:
- A brief can't override an accepted ADR.
- If an accepted ADR and the code disagree, Claude must **surface the conflict**, never choose silently.
- Skills rank 6th: they're method, not authority. Each opens with "not the authority, read these first".
- `CLAUDE-project.md` §2 summarizes the business rules, **but the code wins** if they differ. The payout skill and
  reviewer reconstruct rules from `BonusPercentages.cs` and `GenerationChain.cs` every time.

| Artifact | Question it answers | Role |
|---|---|---|
| ADR / approved design | What was decided, and why? | intent |
| Implementation brief | What work, in what order, and which gates have passed? | execution contract + gate ledger |
| Code / tests / migrations | What exists right now? | reality |
| `CLAUDE.md` + rules | Which conventions must every change follow? | conventions |
| Skills | How should Claude do or review this kind of task? | method |

---

## 5. The feature lifecycle

### 5.1 Your path: Claude implements, you review

```text
/design → approved design (+ADR) → /brief → approved brief
   → /implement Phase 1 → YOU review → Phase 2 → YOU review → …
   → /review (Claude's packet + recommendation) → YOUR verdict
   → /pr-review → YOUR verdict
   → /verify → /complete → (/handoff whenever you pause)
```

The Craftsmen setup had a second path where a human developer implements from the brief. It's dropped here,
because you don't implement features in this repo. The brief still has to be self-contained, because **you review
against it** and fresh sessions execute from it.

Why phase stops matter: reviewing 3–4 small diffs, each with a "User checks" list, beats reviewing one big diff at the
end. A wrong turn in Phase 1 costs one phase, not the whole feature.

### 5.2 Approval gates

| Gate | Condition | Key sentence |
|---|---|---|
| Design approval | a compact "Design decision" is presented and explicitly approved | "I like the direction" ≠ "the design is approved" |
| ADR review | ADR written after approval (ARCHITECTURAL depth, or a retroactive record), then you review it | "Approval of the idea is not approval of an unwritten ADR." |
| Brief approval | `BRIEF READY FOR USER REVIEW` → your approval → Status `READY TO IMPLEMENT` | "Approval of an ADR is not approval to implement." |
| **Phase gate** | your go-ahead ticks the phase box **and commits the phase**, or "run all phases" is recorded | Claude never ticks a box or commits on its own |
| Review → verify | your `APPROVE` / `APPROVE WITH NITS` on the latest `/review` (or `/pr-review`) entry in the Review log | Claude recommends `REQUEST CHANGES` while any P0/P1/P2 is open, but only your verdict passes the gate |
| Verify → complete | review gate passed **and** `VERIFICATION PASSED` | otherwise `COMPLETION BLOCKED` |

### 5.3 Loops back

```text
phase review    you request changes          → fix (still uncommitted) → re-present the phase
/review         your REQUEST CHANGES         → /implement proposes a "Fixes" phase → you confirm → review → "go" → /review
/verify         FAILED (implementation bug)  → same Fixes phase via /implement → /review → /verify
/verify         design / contract gap        → /design
/complete       BLOCKED                      → earliest stage that can fix it
/implement      material deviation           → /design or /brief
```

> "Return to the earliest stage capable of resolving the problem. Don't solve a design problem in implementation,
> a code problem in documentation, or a verification problem by changing the expected outcome."

### 5.4 Variants

| Case | Flow |
|---|---|
| **Bounded bug fix** (e.g. a `CLAUDE-project.md` §6 defect) | `/design` with root cause (what failed, why, blast radius, why tests missed it, prevention) → brief → implement with a **regression test that fails first** → review → verify (flips the defect's request in `http/known-defects.http`) → `/complete` moves the defect to §6 "Fixed" |
| **Retroactive decision** | `/design record the decision behind X` → `ALREADY IMPLEMENTED` → approval → ADR `Accepted (retroactive)`. No brief, no code (§11) |
| **Spike** | `/design` classifies SPIKE → exact question → approved investigation → findings + recommendation. No production code |
| **Prerequisite missing** | name it → why → design and build it first → return. Never hide foundations inside a feature |
| **Already implemented** | stop; show the route, service method and tests; decide whether the request is obsolete, an extension or a defect |
| **Partially implemented** | exists / missing / differs / obsolete; design and brief cover only the delta |

### 5.5 Session boundaries

Good places for a fresh session: after `/design`, after `/brief`, between `/implement` phases on large features,
before `/review`, and before `/verify`. A new session needs only `CLAUDE.md`, the command, the ADR, the brief header
and the diff.

### 5.6 Status model (for summaries and handoffs)

`DISCOVERY` · `DESIGN PENDING APPROVAL` · `ADR APPROVED` · `BRIEF PENDING APPROVAL` · `READY TO IMPLEMENT` ·
`IMPLEMENTING` · `PHASE AWAITING USER REVIEW` · `IMPLEMENTATION READY FOR REVIEW` · `REVIEW CHANGES REQUESTED` ·
`REVIEW APPROVED` · `VERIFYING` · `VERIFICATION FAILED` · `VERIFICATION BLOCKED` · `VERIFICATION PASSED` ·
`COMPLETING DOCS` · `FEATURE COMPLETE` · `BLOCKED BY DESIGN` · `BLOCKED BY PREREQUISITE`

### 5.7 Illustrative walkthroughs (examples, not completed history)

> These are **worked examples** of how the workflow would handle real items from this repo. None of this has
> been executed yet.

**A. A fix that starts BOUNDED and gets raised to ARCHITECTURAL: `CLAUDE-project.md` §6 #2, "concurrent payout runs double-pay".**
1. `/design §6 #2`. Discovery reads `BonusPaymentService.GenerateBonusPaymentsForPeriodAsync`: unpaid sales are
   read, flagged in memory and committed once, with no concurrency token. Classification: `NEW` (no protection
   exists). Depth: raised from BOUNDED to **ARCHITECTURAL**, because it changes the transaction/concurrency model and
   adds a schema column. Questions: Q1 is the mechanism (A: `RowVersion` on `Sell` → second run gets 409; B: atomic
   `ExecuteUpdate` claim). Q2 is the response for the losing run (409 ProblemDetails vs retry). You answer "Q1 = A,
   Q2 = 409". Design approved → ADR `0001-payout-run-concurrency.md`.
2. `/brief` gives Phase 1: a regression test that simulates two overlapping runs (fails today) + the `RowVersion`
   property. Phase 2: the migration (`marketer-migration-safety`, LocalDB check). Phase 3: map
   `DbUpdateConcurrencyException` → 409 in `GlobalExceptionHandler`. User checks for Phase 1: "the test really
   overlaps the two runs", "no `CommitAsync` moved into the loop".
3. `/implement` runs phase by phase: each phase waits uncommitted for your review, and your "go" commits it. `/review`
   uses `feature-reviewer` + `payout-rules-reviewer`. You APPROVE.
4. `/verify` runs two payout POSTs back to back plus `sqlcmd` checks that the payment rows aren't duplicated.
   `/complete` moves #2 to "Fixed" in `CLAUDE-project.md`.

**B. ARCHITECTURAL: Month-3 messaging (Service Bus / RabbitMQ + outbox).**
`/design` classifies `NEW` + `ARCHITECTURAL`, reads `CLAUDE-microservices.md` (agreed direction), and asks about the
broker, the outbox table shape and idempotent consumers. It writes an ADR. The brief is probably 5–6 phases, and a
new rule file (`.claude/rules/integrations.md`) gets added *by that feature's brief*, not up front.

---

## 6. Commands (8)

All command files share one anatomy:

```text
front-matter  description: one line
intro         what this stage is; $ARGUMENTS
# 0.          boundaries: allowed writes / "Do not" list (always includes: no plugin skills)
# 1..N.       numbered steps (gate check first where the stage has one)
              report template
# Verdict     exactly one
```

### 6.1 `/design`: discovery and design (no production code)
- Separates the **business outcome** from the request's suggested solution. A defect ID requires a root cause.
- Writes a "Shared understanding", runs targeted discovery (decisions, layers, tests, `CLAUDE-project.md`, git history),
  then classifies state and depth.
- Asks grouped questions, each with why it matters, options and **a recommendation**.
- Runs a production-risk review (money/rounding, exactly-once, races, transactions, cascades, seed determinism, API
  compatibility, InMemory blind spots).
- Presents a compact **Design decision** and needs explicit approval. Only then does it write an ADR, and only if warranted.
- **Retroactive ADR mode** (§11).
- Writes at most one ADR. Verdicts as in §2.2.

### 6.2 `/brief`: the execution contract and gate ledger
- Confirms the design is approved, re-verifies the current code, and writes **one** brief.
- The header carries **Status / Branch / Design / Phases checklist / Run all phases / Review log** (format in
  `marketer-feature-workflow` §4).
- Sections: goal · approved design · verified current state · delta · affected areas by layer · **implementation
  sequence grouped into review phases**, each ending with **"User checks:"** · test matrix · migration · transactions and
  concurrency · API impact · HTTP scenarios · docs impact · risks · deviation rules · Definition of Done · out of scope.
- Every step has Purpose / Changes / Rules to preserve / Tests/proof / Completion signal.

### 6.3 `/implement`: Claude builds, one phase at a time
- Preconditions: brief `READY TO IMPLEMENT` (or mid-implementation), and nothing uncommitted except this feature's
  phase and workflow files. It creates `feature/<slug>` from the brief's `<base>`, after checking that the base actually
  contains the workflow. **Today `master` doesn't**: the workflow lives on `DockerTester` until you merge it, and
  branching from `master` would make `.claude/` disappear mid-run.
- Per phase: test first → implement (`marketer-service-slice`) → `dotnet build` (0 errors, no new warnings) → `dotnet test` →
  **phase summary**, uncommitted, listing exactly which files your "go" will commit → stop.
- Your "go" (in the chat, or `/implement <brief> go` in a new session) ticks the box and **commits** that phase.
  Change requests are applied uncommitted and re-presented. "Run all phases" is recorded in the brief and also covers
  the per-phase commits. The first commit includes the brief (and the ADR) if they're still uncommitted.
- **Fix loop:** after your REQUEST CHANGES or a failed `/verify`, it proposes one "Fixes" phase for you to confirm.
- Optional delegation to `service-slice-implementer` / `service-test-writer`.
- Minor deviations are reported. Material ones stop it (`BLOCKED BY DESIGN`). It never pushes.

### 6.4 `/review`: Claude's review, your verdict
- Read-only. It reconstructs the expected change **before** reading the diff, checks that every phase is ticked, and uses
  `feature-reviewer` (+ `payout-rules-reviewer` when triggered).
- Output: findings plus a **review packet** with a change map, 3–5 "look here first" hotspots, risky assumptions,
  tested vs untested, build and test evidence, and **Claude recommends …**.
- Writes `- date /review — Claude recommends X; user verdict: pending` and fills in your verdict when you give it.

### 6.5 `/pr-review`: whole-branch, pre-merge
- "Is this whole branch safe, complete and ready to merge into `master`?" It reconstructs the change independently,
  then checks completeness, unrelated scope, migration/data risk, contract compatibility, security, test quality and
  reviewability (`marketer-pr-review`).
- Gives merge advice, but you merge. It never merges or pushes.

### 6.6 `/verify`: runtime proof
- **Gate first:** the latest `/review` (or `/pr-review`) entry in the Review log must carry *your* APPROVE or APPROVE
  WITH NITS (`/verify` lines don't count), otherwise `VERIFICATION BLOCKED`.
- Starts the API on Development + LocalDB, writes `http/<feature>-flow.http` (reusing the baseline files), runs the
  scenarios with curl, and **checks the database** (`sqlcmd`). Money is asserted on stored values, because the payout
  POST response is unrounded (§6 #12).
- If the feature fixes a `CLAUDE-project.md` §6 defect, it flips that defect's request in `http/known-defects.http` to
  the correct expectation. Its files stay uncommitted.
- Classifies failures (setup / flow / implementation bug / design conflict / environment). It never patches production code.

### 6.7 `/complete`: documentation only
- Gate: your review APPROVE + `VERIFICATION PASSED`.
- Syncs `CLAUDE-project.md` (rules, API catalog, data model, **defects → Fixed**), `CLAUDE.md` (test count, behavior
  notes, Known Issues) and `README.md`. It checks that `/verify` flipped `known-defects.http` and runs the completion
  audit. Then it lists everything still uncommitted and **proposes** a commit, which happens only when you say so.
- `FEATURE COMPLETE` ≠ merged or deployed.

### 6.8 `/handoff`: context transfer
- Stage, branch, artifacts, what's done (with SHAs), evidence, deviations, blockers, guardrails, and **exactly one next
  action**. It references the brief and ADR rather than copying them. It isn't an approval artifact.

---

## 7. Skills (6)

| Skill | Replaces (Craftsmen) | Use when |
|---|---|---|
| `marketer-feature-workflow` | `craftsman-feature-workflow` | deciding the stage, checking a gate, reading or writing the brief header, recovering in a fresh session |
| `marketer-service-slice` | `craftsman-cqrs` | adding or changing behavior across the 8 projects |
| `marketer-payout-rules` | `craftsman-job-state-machine` + `craftsman-matching` | anything touching bonus rates, payout generation, `UsedForPayment`, the recruitment chain, or the sell price snapshot |
| `marketer-migration-safety` | `craftsman-migration-safety` | `OnModelCreating`, migrations, seeds, precision, cascades |
| `marketer-http-verification` | `craftsman-http-verification` | `/verify` |
| `marketer-pr-review` | `craftsman-pr-review` | `/pr-review` |

(`craftsman-client-integration-guide` has no counterpart: there are no client apps. `/complete` syncs project docs instead.)

### 7.1 `marketer-feature-workflow` (coordinator)
The lifecycle diagram, the artifacts table, the source-of-truth order, **the gate ledger formats** (the Status line,
phase checkboxes, Run all phases, Review log entries for `/review`, `/pr-review` and `/verify`), the status model, gates,
minor-vs-material, variants, fresh-session read order, the specialist trigger table and stop conditions. It also holds
the Docker exemption and the plugin rule.

### 7.2 `marketer-service-slice`
The **layer path** (Domain → Common → Abstractions → Data → Repository → Service → Web → Tests), the order of work
(test first), and checklists for a service method, controller action, DTO/mapping, wiring and tests. The canonical
examples are `SellService.CreateSellAsync` (small) and `DistributorService.UpdateAsync` (multi-step).

### 7.3 `marketer-payout-rules` (domain specialist)
It says "Never trust this file's numbers" and lists the files to reconstruct the rules from. It has a picture of the
chain (root-first linker, level 0 = last ID), **8 payout invariants** (selection window, exactly-once flag + pay, one
atomic commit, upline order, a missing seller still paid, **implicit half-away-from-zero rounding on write**, per-sale
rows, no concurrency protection yet), the chain invariants, a review checklist and verification hints that reuse
`http/payouts-flow.http`.

### 7.4 `marketer-migration-safety`
Before/after-generation checklists. The big trap is **an unexpected `UpdateData` means non-determinism** in `HasData`.
It covers the LocalDB proof via `sqlcmd`, P0/P1 criteria and the known schema debts not to fix incidentally.

### 7.5 `marketer-http-verification`
How to start and stop the API (`taskkill` on Windows; a running API locks the build), where the base URL comes from
(`launchSettings.json`, currently `http://localhost:5023`), the `/healthz` readiness check, the **Visual Studio 17.8
flow-file format** (hand-filled `@xxxId` variables, `Copy … → @var` comments, a `@runTag` for re-runs), reuse of the
baseline files in `http/`, creating data through the API instead of assuming seed IDs, **DB side-effect checks**, the
`known-defects.http` update rule, the failure classification and the report.

### 7.6 `marketer-pr-review`
Independent reconstruction **before** reading the diff, branch-level questions, evidence, and output with "Claude
recommends / Merge advice / Your verdict".

---

## 8. Agents (4)

| Agent | Tools | Purpose | Used by |
|---|---|---|---|
| `service-slice-implementer` | Read, Grep, Glob, Edit, Write, Bash | implements one approved slice or phase, test first; returns files, tests, deviations and "where the user should look first"; never commits | `/implement` (optional) |
| `service-test-writer` | Read, Grep, Glob, Edit, Write, Bash | builds a behavior/risk matrix and writes tests at the right level (Domain / InMemory service / Moq contract); reports production bugs instead of fixing them | `/implement` (optional) or on request |
| `feature-reviewer` | Read, Grep, Glob, Bash | general multi-layer review: reconstructs the expected delta, then checks layer ownership, transactions, concurrency, persistence, API contract, errors, performance, tests, missing work and scope | `/review`, `/pr-review` |
| `payout-rules-reviewer` | Read, Grep, Glob, Bash | money specialist: reconstructs the rules, **hand-traces a 4-level chain example** (root gets nothing), checks exactly-once/atomicity/idempotency/concurrency | `/review`, `/pr-review` only when money/chain code changed |

Preferred pattern: **main command → at most one general agent → one specialist only when triggered.** No fan-out.

The agents' `tools:` lists don't include the Skill tool, so they can't invoke skills. Each agent therefore **reads the
skill files directly** (`.claude/skills/<name>/SKILL.md`), and that path is spelled out in every agent definition.
That also means they can never invoke a plugin skill.

---

## 9. CLAUDE.md and the path-scoped rules (6)

### 9.1 `CLAUDE.md`
It's always loaded. It has the project map (stack, layout, key patterns, domain highlights, build/run/test, known issues,
roadmap) plus a short **"Feature workflow"** section: stage list, source-of-truth order, gates, plugin rule, Docker
exemption, artifact folders, the git rule (a branch per feature; commits only on your go-ahead), and the note that the Craftsmen files in `docs/Mine/` are reference only (this guide, which lives there too, is maintained). Detail lives in commands and
skills, not in `CLAUDE.md`.

### 9.2 The six rules

| Rule | `paths:` | Key content |
|---|---|---|
| `domain.md` | `MarketerSystem.Domain/**` | POCO style kept; lazy loading is off; policies are pure static classes; `GenerationChain` is the only linker encoder/decoder; enums are stored and serialized as ints (rename = code-only, renumber = data change); known model debts not to fix incidentally |
| `services.md` | `MarketerSystem.Service/**`, `MarketerSystem.Abstractions/**` | Service depends only on interfaces; materialized results; one commit for multi-step work; the exception → status table; rules come from policies; DI registration in `Program.cs` |
| `persistence.md` | `MarketerSystem.Data/Context/**`, `MarketerSystem.Repository/**` | DbContext = Unit of Work, but `IUnitOfWork` and `MarketerDBContext` are **two instances** per scope (§6 #11), so app code uses only `IUnitOfWork`; `HasPrecision(18,2)`; deliberate `OnDelete`; repositories never commit; query discipline |
| `migrations.md` | `MarketerSystem.Data/Migrations/**`, `…/Context/**` | `dotnet ef` commands; **EF 10 pending-model-changes trap** (deterministic seeds, explicit offsets); `Up`/`Down` review; LocalDB proof |
| `api.md` | `MarketerSysytem.Web/**`, `MarketerSystem.Common/**` | thin controllers; typed `ActionResult<T>`; ProblemDetails; DTO = contract; the `default`-overwrite trap; Mapster only; middleware order |
| `testing.md` | `MarketerSystem.Tests/**` | two-tier strategy (InMemory + real repos; Moq only for the `ServiceBase` contract); Shouldly; xUnit v3 cancellation token; the `Domain` namespace trap; what to test |

### 9.3 Conventions protected by the build
`dotnet build` (0 errors, and no warnings beyond the NuGet advisories of `CLAUDE-project.md` §6 #13 until that's
fixed) and the 55-test suite are the safety net today. Unlike Craftsmen, there are no
architecture or contract tests yet (e.g. "controllers never reference repositories"). Adding them would be a good
small feature to run through this workflow.

---

## 10. Durable artifacts: the workflow's memory

| Artifact | Path / naming | Produced by | Notes |
|---|---|---|---|
| ADR | `docs/decisions/NNNN-short-slug.md` | `/design` | conventions and template in `docs/decisions/README.md`; statuses Proposed / Accepted / **Accepted (retroactive)** / Superseded by NNNN / Rejected |
| Prior design records | `docs/superpowers/specs/*.md` | earlier sessions | count as accepted (listed in the decisions README) |
| Implementation brief | `docs/briefs/<feature>-implementation-brief.md` | `/brief` | execution contract **and gate ledger** |
| Verification flow | `http/<feature>-flow.http` | `/verify` | one per feature; Rider / VS Code REST Client / VS 2022 |
| Project docs | `README.md`, `CLAUDE-project.md`, `CLAUDE.md` | `/complete` | defects move to "Fixed" |
| Handoff | `docs/handoffs/<feature>-handoff.md` | `/handoff` | one next action |
| Branch | `feature/<slug>` or `fix/<slug>` from `<base>` (normally `master`, once it holds the workflow) | `/implement` | one branch per feature |
| Commit | `<feature>: phase N — <title>` | `/implement` | one per phase, made **only on your "go"**; local only. Other stages' files stay uncommitted until you say so |

The folders are created on first use (`docs/decisions/README.md` already exists).

### 10.1 ADR conventions
See `docs/decisions/README.md`. Write one for ARCHITECTURAL depth, or when future work needs to know *why*. Write it only
after approval. It's immutable in spirit: corrections go in a dated *Amendments* section, and a changed decision gets a
new ADR that supersedes the old one.

### 10.2 Brief conventions
The header block, exactly:

```markdown
**Status:** VERIFICATION PASSED — 2026-11-22
**Branch:** feature/payout-run-concurrency  (base: master)
**Design:** docs/decisions/0001-payout-run-concurrency.md

### Phases
- [x] Phase 1 — Regression test + RowVersion — user reviewed 2026-11-21
- [x] Phase 2 — Migration — user reviewed 2026-11-21
- [x] Phase 3 — 409 mapping for concurrency conflicts — user reviewed 2026-11-22
**Run all phases:** not granted

### Review log
- 2026-11-22 /review — Claude recommends APPROVE WITH NITS; user verdict: APPROVE
- 2026-11-22 /verify — VERIFICATION PASSED (http/payout-run-concurrency-flow.http)
```

(An illustrative snapshot taken right after `/verify`. The next step would be `/complete`.) Then come the 16 numbered
sections listed in §6.2. The "Verified current state" section is
dated and marks where a bug originates.

### 10.3 `.http` conventions
The files are written for **Visual Studio 2022 17.8**, which has no response chaining. `@baseUrl` and `@xxxId = 0`
variables go at the top. Numbered `### N. <action> → expect <status>` requests include "Copy … → @var" instructions,
and `# VERIFY:` / `# DB:` lines hold the checks. Data is created through the API. There are no secrets (auth isn't
enforced yet).

**Baseline files** (written 2026-11-05, every expectation observed against the running API): `http/README.md`,
`00-smoke.http`, `products.http`, `distributors-flow.http`, `sells.http`, `payouts-flow.http` (exact payout amounts,
rerun = `[]`), and `known-defects.http`, which reproduces the `CLAUDE-project.md` §6 defects with their *current* behavior.
When a defect gets fixed, `/verify` flips its request to the correct expectation, and `/complete` checks that it did and
moves the defect to §6 "Fixed". Every request in these files was executed exactly as written on 2026-11-05.

---

## 11. Backfilling decisions for existing code

Your plan after Docker learning is to **record the decisions already living in the code first**, so that later
`/design` sessions have real ADRs to reason against. Then start new features.

### 11.1 How
```text
/design record the decision behind <X>
```
1. `/design` classifies `ALREADY IMPLEMENTED`.
2. It reconstructs the decision from the code, tests and `git log -p` (what was chosen, what it replaced, what the code
   suggests the reasons were).
3. It presents a Design decision. **You correct the "why"**, because you remember the real reasons and the code doesn't.
4. After approval it writes `docs/decisions/NNNN-<slug>.md` with **Status `Accepted (retroactive)`**, citing evidence
   (files + commits such as `b0f089d` "Refactor 2"). Consequences link known defects (`CLAUDE-project.md` §6).
5. No brief, no code. Verdict `ADR READY FOR USER REVIEW`.

### 11.2 Suggested first list (one `/design` each, in this order)

| # | Decision | Main evidence |
|---|---|---|
| 1 | Layered architecture: 8 projects, Service depends only on Abstractions | `CLAUDE.md` layout, the csproj references |
| 2 | `IQueryable` repositories (`Set()`), composition in services | `IRepositoryBase.cs`, `b0f089d` |
| 3 | DbContext as Unit of Work; add-if-detached `SaveAsync`; one commit for multi-step work (consequence to record: two DbContext instances per scope, §6 #11) | `MarketerDBContext.cs`, `RepositoryBase.cs`, `ServiceBase.cs`, `Program.cs` |
| 4 | Business logic in services, thin controllers, exceptions → ProblemDetails | `GlobalExceptionHandler.cs`, `b0f089d` |
| 5 | `GenerationLinker` denormalized upline + `GenerationChain` policy (format, max depth 5) | `GenerationChain.cs`, its tests |
| 6 | Payout algorithm: 10/5/1 %, per-sale rows, atomic flag-and-pay (consequences to record: no concurrency protection §6 #2; implicit rounding on write §6 #12) | `BonusPaymentService.cs`, `BonusPercentages.cs` |
| 7 | Sell price snapshot (three columns) | `SellService.cs`, Known Issue #4 |
| 8 | Deterministic seeds + `HasPrecision(18,2)` | migration `20260611195148_…` |
| 9 | Mapster and Shouldly instead of AutoMapper and FluentAssertions (licensing) | `Directory.Packages.props` |
| 10 | Testing strategy: InMemory + real repos, Moq only for the contract | `MarketerSystem.Tests` |

Good results look like short ADRs (one screen), honest consequences (#6's ADR should say "no concurrency protection",
linking §6 #2), and the defects become the backlog for the first real features.

---

## 12. Transferable principles

1. **A request is intent, not specification.** Separate the business outcome from the suggested implementation.
2. **Classify before designing:** repository state + process depth. Raise depth when needed; never lower it silently.
3. **Ask little, ask well:** grouped blocking questions, each with why it matters, options and a recommendation.
4. **Approvals don't chain:** idea ≠ design ≠ ADR ≠ brief ≠ permission to implement ≠ phase approval ≠ review approval.
5. **Plans must survive a fresh session:** the brief is the task index *and* the gate ledger.
6. **Small reviewable phases:** the reviewer's attention is the scarcest resource, so spend it on small, pre-annotated diffs.
7. **The human owns the verdict:** AI reviewers recommend; a gate only passes on the human's word, which is written down.
8. **Minor vs material deviation:** report and continue, or stop and return to design.
9. **Reconstruct expected work, then review:** missing work is a finding even if every changed line is fine.
10. **Fixed vocabularies:** classifications, verdicts, severities, failure classes and statuses keep outputs comparable.
11. **No frozen facts in prompts:** reconstruct rates and formats from source, and avoid hard-coded counts.
12. **Skills are method, not authority.**
13. **Every file has stop conditions:** return to the earliest stage that can resolve the problem.
14. **Evidence over assertion:** tests pass ≠ correct; 200 ≠ pass; InMemory ≠ SQL Server; recommended ≠ approved;
    complete ≠ merged.
15. **Context efficiency by design:** targeted reads, one general reviewer + one triggered specialist, fresh sessions.
16. **Git safety and consent:** feature branches are fine; commits happen only on the human's go-ahead; never push,
    merge or rewrite history.
17. **Money code gets a specialist:** the riskiest domain area gets its own skill and reviewer that hand-trace examples.
18. **Durable artifacts are the memory:** chat is disposable.

---

## 13. Craftsmen → MarketerSystem: what changed and why

| Craftsmen | MarketerSystem | Why |
|---|---|---|
| CQRS slices (MediatR command/query/handler/validator) in `Craftsmen.Application` | **Service slice** across 8 layered projects (`marketer-service-slice`) | MarketerSystem uses services + repositories, not CQRS |
| `cqrs-slice-implementer`, `handler-test-writer` | `service-slice-implementer`, `service-test-writer` | same roles, different stack vocabulary |
| `craftsman-job-state-machine` + `craftsman-matching` + `job-state-reviewer` | `marketer-payout-rules` + `payout-rules-reviewer` | the riskiest domain area here is money: payouts and the recruitment chain |
| Outbox / integrations / notifications rule | none yet | arrives with Month-3 messaging, added by that feature's brief |
| 3 APIs (Client/Worker/Admin), permissions, ownership | one API, no auth yet | the current reality; auth becomes a design when Entra ID is real |
| Web/iOS/Android client guide (MD + HTML) | `/complete` syncs `README.md`, `CLAUDE-project.md`, `CLAUDE.md` | no client apps; it's a portfolio repo |
| "Human developer implements from the brief" path | dropped. **Claude implements, you review** | how you work in this repo |
| `/review` gives Claude's verdict | `/review` gives a **recommendation + review packet**; **your verdict is binding** and recorded | you're the reviewer of record |
| `/implement` runs the whole brief and makes local commits | `/implement` runs **one phase** and stops **uncommitted**; **your "go" commits it** | small, reviewable diffs; nothing committed without you (your rule, 2026-11-05) |
| Brief status line | brief **gate ledger** (Status, Phase checklist, Run all phases, Review log) | gates checkable across fresh sessions |
| Jira ticket input | free text or a `CLAUDE-project.md` §6 defect ID | no Jira |
| Rider `.http` + shared env file + manual tokens | Visual Studio 2022 (17.8) `.http` files: `@baseUrl`, hand-filled `@xxxId` variables, a `@runTag`, no tokens; plus baseline files for every endpoint and `known-defects.http` | your editor has no response chaining; single host; auth not enforced |
| `docs/ENVIRONMENTS.md`, testing guides | not needed yet | single Development environment until Month 2 |
| ADR statuses | + **`Accepted (retroactive)`** and a **retroactive mode** in `/design` | your plan to backfill decisions for existing code |
| (none) | **Docker exemption** | Docker is your self-study track until you finish it |

---

## 14. Plugins (superpowers & co.) in this repo

Your user-level plugins (superpowers, pr-review-toolkit, code-review) overlap with this workflow:

| Stage here | Similar plugin skill |
|---|---|
| `/design` | `superpowers:brainstorming` |
| `/brief` | `superpowers:writing-plans` |
| `/implement` | `superpowers:executing-plans`, `subagent-driven-development` |
| `/review`, `/pr-review` | `superpowers:requesting-code-review`, `pr-review-toolkit:review-pr`, `code-review` |
| `/verify` | `superpowers:verification-before-completion` |
| `/complete` | `superpowers:finishing-a-development-branch` |

**Decision (2026-11-05): no merging, soft precedence.**
- Inside a workflow stage, the project commands own the lifecycle. Every command's "Do not" list forbids invoking these
  plugin skills, and `CLAUDE.md` says the same.
- They are **not disabled** (no project `settings.json`), so they stay available for work outside the workflow, like
  this guide's own design, which was produced with superpowers brainstorming and writing-plans.
- If a plugin skill ever fires during a `/design` or `/implement` run, say "use the project command" and it should
  yield to `CLAUDE.md`.
- Revisit if they keep competing. The harder option is a project `.claude/settings.json` that disables them for this repo.

---

## 15. Starting new projects (placeholder)

A separate, **global** guide on starting any new project from scratch with AI (how to create the bots, rules
and architecture, and how to choose a minimal vs full kit) is planned as a later piece of work. Until it exists, the
porting notes in the Craftsmen guide (`docs/Mine/craftsmen-claude-workflow-knowledge-transfer.md` §12) and §13 of this
guide are the best starting points.

---

## Appendix A: file inventory

```text
CLAUDE.md                                   (+ "Feature workflow" section)
CLAUDE-project.md                           functional spec, API catalog, defects
.claude/
├── commands/   design.md · brief.md · implement.md · review.md · pr-review.md · verify.md · complete.md · handoff.md
├── skills/
│   ├── marketer-feature-workflow/SKILL.md
│   ├── marketer-service-slice/SKILL.md
│   ├── marketer-payout-rules/SKILL.md
│   ├── marketer-migration-safety/SKILL.md
│   ├── marketer-http-verification/SKILL.md
│   └── marketer-pr-review/SKILL.md
├── agents/     service-slice-implementer.md · service-test-writer.md · feature-reviewer.md · payout-rules-reviewer.md
└── rules/      domain.md · services.md · persistence.md · migrations.md · api.md · testing.md
docs/decisions/README.md                    ADR conventions, template, prior records
http/README.md                              how to run the .http files in Visual Studio 2022
http/00-smoke.http · products.http · distributors-flow.http · sells.http · payouts-flow.http · known-defects.http
MarketerSysytem.Web/MarketerSysytem.Web.http   template file; health check + pointer to http/
docs/superpowers/specs/2026-11-05-claude-feature-workflow-design.md   the design behind this setup
docs/superpowers/plans/2026-11-05-claude-feature-workflow.md          the build plan
```

## Appendix B: glossary

| Term | Meaning |
|---|---|
| **Brief** | the implementation brief: execution contract + gate ledger for one feature |
| **Gate ledger** | the brief header: Status, Phases checklist, Run all phases, Review log |
| **Phase** | 1–3 brief steps implemented and reviewed together, then committed on your "go" |
| **Review packet** | `/review`'s guide for your review: change map, hotspots, risky assumptions, tested vs untested |
| **Retroactive ADR** | an ADR recording a decision already implemented before this workflow; status `Accepted (retroactive)` |
| **Material deviation** | an implementation discovery that needs a new decision, which stops `/implement` |
| **Linker** | `Distributor.GenerationLinker`, the comma-separated root-first upline |
| **Snapshot price** | the product price copied onto the `Sell` at sale time; payouts read it |
| **Prior design record** | a `docs/superpowers/specs/*` document counted as accepted |
| **Commit-on-go** | a phase stays uncommitted until your "go", which ticks it and commits it |
| **Run tag** | the `@runTag` variable in `.http` files, used as `lastName` so re-runs don't mix in filter results |
| **Known-defects file** | `http/known-defects.http`: today's buggy behavior of the §6 defects, flipped by `/verify` when one is fixed |
