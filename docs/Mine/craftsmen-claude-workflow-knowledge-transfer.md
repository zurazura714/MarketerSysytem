# Craftsmen × Claude Code — Workflow Knowledge-Transfer Guide

> **What this is.** A study guide to the Claude Code setup in the Craftsmen backend repository: every
> command, skill, agent and rule, the workflow that connects them, the ideas behind them, and a playbook
> for reusing the same approach in other projects.
>
> **Source.** `craftsman` repository. `CLAUDE.md` and `.claude/` were last changed in commit `99225b2`
> ("chore(claude): rebuild feature development workflow", 2026-10-07). Read on 2026-11-04 at `1581556`
> (branch `fix/create-job-saved-address`). No uncommitted changes in `.claude/` or `CLAUDE.md`.
> If the repository and this document disagree, **the repository wins**.

---

## Contents

1. [TL;DR](#1-tldr)
2. [Quick reference (cheat sheet)](#2-quick-reference-cheat-sheet)
3. [The building blocks: how Claude Code loads each piece](#3-the-building-blocks-how-claude-code-loads-each-piece)
4. [The source-of-truth model](#4-the-source-of-truth-model)
5. [The feature lifecycle](#5-the-feature-lifecycle)
6. [Commands (8)](#6-commands-8)
7. [Skills (8)](#7-skills-8)
8. [Agents (4)](#8-agents-4)
9. [CLAUDE.md and the path-scoped rules (7)](#9-claudemd-and-the-path-scoped-rules-7)
10. [Durable artifacts: the workflow's memory](#10-durable-artifacts-the-workflows-memory)
11. [Transferable principles](#11-transferable-principles)
12. [Playbook: bring this to another project](#12-playbook-bring-this-to-another-project)
13. [Templates](#13-templates)
14. [Lessons learned from this repository](#14-lessons-learned-from-this-repository)
15. [Known gaps and drift in the current setup](#15-known-gaps-and-drift-in-the-current-setup)
16. [Appendix A: file inventory](#appendix-a-file-inventory)
17. [Appendix B: glossary](#appendix-b-glossary)

---

## 1. TL;DR

- Craftsmen turns Claude Code into a **gated feature pipeline**:
  `/design → /brief → /implement (optional) → /review → /pr-review → /verify → /complete`, plus `/handoff`
  to move work between sessions or people.
- Each command **owns one stage**. It has strict "allowed writes", an exact verdict vocabulary and a report
  template. Work does not move forward without an explicit approval or a passing verdict.
- **Knowledge is layered by how often it is needed:**
  - `CLAUDE.md` (190 lines, always loaded): project map, source-of-truth order, gates, universal rules.
  - `.claude/rules/*.md` (7 files, loaded only when matching files are touched): per-layer conventions.
  - `.claude/skills/*/SKILL.md` (8, loaded on demand): *how* to do one kind of task.
  - `.claude/agents/*.md` (4): focused workers that run in their own context window.
  - Repository artifacts (ADRs, briefs, `.http` flows, client guides, handoffs): the memory between sessions.
- **Skills and agents are never the authority.** Accepted ADRs and current code are. The specialist skills
  even say: "Never trust a memorized transition table / formula — reconstruct it from the repository."
- **The implementation brief is written so that a human or Claude can implement it.** Both paths meet at `/review`.
- **Evidence over assertion:** green tests ≠ approval, HTTP 200 ≠ pass, "outbox row staged" ≠ "SMS delivered",
  "feature complete" ≠ deployed.
- Most of the setup is **stack-independent process**. You can port it by replacing the stack vocabulary (§12).

---

## 2. Quick reference (cheat sheet)

### 2.1 Which command, when

| Situation | Run | Result |
|---|---|---|
| New ticket, idea, or a bug whose correct behavior is unclear | `/design <ticket text>` | classification, grouped questions with recommendations, design decision, then ADR if warranted |
| Design (or ADR) approved | `/brief <ADR path / feature>` | `docs/briefs/<feature>-implementation-brief.md` |
| Brief approved, Claude implements | `/implement <brief / Jira / slug>` | code + tests + optional local commits → `IMPLEMENTATION READY FOR REVIEW` |
| Brief approved, a developer implements | developer follows the brief | — |
| Implementation finished (by anyone) | `/review` | `APPROVE` / `APPROVE WITH NITS` / `REQUEST CHANGES` |
| Formal review of a teammate's branch / PR | `/pr-review <branch / range / PR>` | same verdicts + merge recommendation (stricter) |
| Review is green | `/verify <feature>` | `http/<feature>-flow.http` + `VERIFICATION PASSED / FAILED / BLOCKED` |
| Verified | `/complete <feature>` | client guide (MD + HTML), docs sync → `FEATURE COMPLETE` / `COMPLETION BLOCKED` |
| Pausing, switching session, handing over | `/handoff` | `docs/handoffs/<feature>-handoff.md` (or chat summary) with **one** next action |

Example invocations (illustrative):

```text
/design RDXF-145: client "Post request" must assign the job to the first free worker with the selected skills ...
/brief docs/decisions/0039-anonymous-dispatch-via-match.md
/implement docs/briefs/anonymous-dispatch-via-match-implementation-brief.md
/review
/pr-review feat/adr-0039-RDXF-145-anonymous-dispatch   (or: main...HEAD)
/verify anonymous-dispatch
/complete anonymous-dispatch
/handoff
```

Answering design questions compactly works well. The real brief for the current branch records the
approval as "bounded `/design` approved 2026-11-04 (Q1 = A, Q2 = A)".

### 2.2 Verdict vocabulary (exactly one per run)

| Stage | Possible results |
|---|---|
| `/design` | `DISCOVERY STOP` · `SPIKE READY` / `SPIKE COMPLETE` · `BOUNDED DESIGN APPROVED` · `ADR READY FOR USER REVIEW` |
| `/brief` | `BRIEF READY FOR USER REVIEW` |
| `/implement` | `IMPLEMENTATION READY FOR REVIEW` (or a stop: "Implementation blocked by design decision") |
| `/review`, `/pr-review` | `APPROVE` · `APPROVE WITH NITS` · `REQUEST CHANGES` |
| `/verify` | `VERIFICATION PASSED` · `VERIFICATION FAILED` · `VERIFICATION BLOCKED` |
| `/complete` | `FEATURE COMPLETE` · `COMPLETION BLOCKED` |
| `/handoff` | "Handoff Ready" + lifecycle stage + exactly one next action |

### 2.3 Classification vocabulary (used by `/design`)

- **Repository state:** `NEW` · `PARTIALLY IMPLEMENTED` · `ALREADY IMPLEMENTED` · `PREREQUISITE MISSING` ·
  `CONFLICTS WITH EXISTING DESIGN` · `AMBIGUOUS / INCOMPLETE`
- **Process depth:** `SPIKE` (research, no production code) · `BOUNDED` (small change to an existing flow) ·
  `ARCHITECTURAL` (new subsystem, schema/API contract, cross-cutting, security, transactions).
  Depth can be **raised** when hidden complexity appears; it is never silently lowered.

### 2.4 Severity and finding format (all reviews)

| Severity | Meaning | Typical examples |
|---|---|---|
| `P0 — BLOCKER` | exploitable, destructive or unusable | auth bypass, data-loss migration, core flow broken |
| `P1 — MUST FIX` | wrong or missing required behavior | missing ownership check, broken transaction, unsafe migration, wrong public contract, high-risk code untested |
| `P2 — SHOULD FIX` | real but lower-risk defect | meaningful coverage gap, costly query, harmful scope creep |
| `NIT` | optional readability/style | use sparingly |

Any P0, P1 or P2 ⇒ `REQUEST CHANGES`. Severity reflects merge risk, not emphasis.

```markdown
### [P1] Short finding title
**Location:** `path/to/file.cs:123`        (missing work: "Missing — expected <layer/feature/type>")
**Problem:** what is wrong
**Why it matters / Impact:** business, data, security or runtime consequence
**Required fix:** concrete direction
**Evidence:** ADR / brief / project convention / test / current behavior
```

### 2.5 Deviation blocks (during implementation)

```markdown
**Implementation deviation**                      ← minor: report it, then continue
- Brief expected:
- Repository reality:
- Required adjustment:
- Design impact: none

**Implementation blocked by design decision**     ← material: STOP
- What was discovered
- Why the brief cannot resolve it
- Options
- Recommendation
- Whether /design or /brief must be revisited
```

**Material** means a new decision about: architecture or bounded-context ownership, schema/persistence semantics,
public API semantics, authorization/security, transaction boundaries, business lifecycle, external provider
semantics, data-migration strategy, or a new prerequisite / sequencing change.

### 2.6 Fresh-session read order

`CLAUDE.md` → the command for the next stage → handoff file (if any) → ADR/design → implementation brief →
`git status` / diff → only the relevant rules, skills and code. **Do not re-feed the old chat.**

### 2.7 Day-to-day tips

- Start each stage in a fresh session; the artifacts carry the state.
- If Claude starts writing code during `/design` or `/brief`, stop it. Those stages forbid production code.
- Keep the brief's **Status** line current (the real brief records `/review` and `/verify` results there).
- When `/review` returns `REQUEST CHANGES`, fix and run `/review` again before `/verify`.
- For client-facing changes, run `/complete` before calling the feature done; it owns the Web/iOS/Android guide.

---

## 3. The building blocks: how Claude Code loads each piece

| Piece | Location in Craftsmen | When it enters Claude's context | Triggered by | Best used for |
|---|---|---|---|---|
| Project memory | `CLAUDE.md` (190 lines) | every session, automatically | — | facts and rules needed in **every** task |
| Path-scoped rules | `.claude/rules/*.md` with `paths:` globs (7) | when Claude works with files matching the globs | file access | per-layer / per-folder conventions |
| Slash commands | `.claude/commands/*.md` (8) | when the user types `/name …`; `$ARGUMENTS` is replaced by the text after the command | user | a workflow **stage** with gates and a verdict |
| Skills | `.claude/skills/<name>/SKILL.md` (8) | the `description` is always visible; the body loads when Claude (or the user via `/name`) invokes it | model or user | **how** to do one kind of task |
| Subagents | `.claude/agents/*.md` (4) | when the main session delegates; runs in a **separate context window**, returns one report | the main session (told to by a command) | focused work that would flood the main context |
| Auto-memory | `~/.claude/projects/<repo>/memory/` (personal, not in git) | `MEMORY.md` index loaded each session | Claude / user | personal lessons and environment traps |
| Plugins | `~/.claude/settings.json` → `enabledPlugins` (user level) | per plugin | user setup | generic skills (superpowers, pr-review-toolkit, code-review, csharp-lsp, supabase) |
| Project settings / hooks | none (no `.claude/settings.json`) | — | — | could hold a permission allow-list or hooks |
| Repository artifacts | `docs/decisions`, `docs/briefs`, `http/`, `docs/guides`, `docs/handoffs` | read by commands when needed | commands | **durable memory between sessions and people** |

Notes:

- In the Claude Code version used here, the 8 command files also appear in the skills list (same descriptions).
  You still start them with `/design`, `/brief`, and so on.
- Commands refer to skills and agents **by name, in plain text**, for example "Also use the
  `craftsman-http-verification` skill" or "use the `feature-reviewer` agent". There is no wiring file; the
  instruction is the wiring.
- An agent's `tools:` line limits what it can do. Reviewers have `Read, Grep, Glob, Bash` (no `Edit`/`Write`);
  the implementer and test writer also have `Edit, Write`. The read-only **commands** (`/review`, `/pr-review`)
  are read-only only because their instructions say so, and `Bash` can still change files.

### 3.1 How the pieces connect

| Command | Skills it uses | Agents it may delegate to | What it writes |
|---|---|---|---|
| `/design` | — | none (implementation agents are forbidden) | ADR in `docs/decisions/` (only after approval, only if warranted) |
| `/brief` | — | none | one brief in `docs/briefs/` |
| `/implement` | `craftsman-cqrs` (via the agent); job-state / matching / migration skills when triggered | `cqrs-slice-implementer` (one coherent slice at a time) | code, tests, EF configuration/migrations, local commits |
| `/review` | `craftsman-migration-safety`, `craftsman-matching` when triggered | `feature-reviewer`; `job-state-reviewer` only for lifecycle changes | nothing (read-only) |
| `/pr-review` | `craftsman-pr-review` (+ specialists when triggered) | `feature-reviewer`; `job-state-reviewer` only for lifecycle changes | nothing (read-only) |
| `/verify` | `craftsman-http-verification` | none for routine work | `http/<feature-slug>-flow.http` |
| `/complete` | `craftsman-feature-workflow`; `craftsman-client-integration-guide` when clients are affected | none | documentation only |
| `/handoff` | `craftsman-feature-workflow` | none | one optional handoff file |

`handler-test-writer` is not named by any command. Its own description says to use it after implementation or
alongside an approved CQRS slice, so use it on request (see §15).

```text
                 CLAUDE.md (always)        .claude/rules/* (by file path)
                        │                            │
 /design ───────────────┴──── discovery, questions, design ─────────────► docs/decisions/NNNN-*.md
 /brief  ─────────────────── re-verify repo, ordered steps ─────────────► docs/briefs/*-implementation-brief.md
 /implement ─► [cqrs-slice-implementer] + craftsman-cqrs (+ specialists) ► src/, tests/, migrations, local commits
 /review ────► [feature-reviewer] (+ [job-state-reviewer]) ─────────────► Review Summary (verdict)
 /pr-review ─► craftsman-pr-review + [feature-reviewer] (+ specialists) ─► PR Review (verdict + merge advice)
 /verify ────► craftsman-http-verification ─────────────────────────────► http/*-flow.http + Verification Report
 /complete ──► craftsman-feature-workflow + craftsman-client-integration-guide ► docs/guides/frontend/*.md + .html
 /handoff ───► craftsman-feature-workflow ──────────────────────────────► docs/handoffs/*-handoff.md
```

---

## 4. The source-of-truth model

This is the most important idea in the setup. When sources disagree, Claude uses this order (from `CLAUDE.md`):

1. Explicit current requirement and user-approved decisions for the active task.
2. Accepted, non-superseded ADRs in `docs/decisions/`: architectural/product **intent**.
3. Current code, tests and migrations: implemented **reality**.
4. The approved implementation brief: scope and execution order.
5. `CLAUDE.md` and applicable `.claude/rules/`.
6. Relevant Craftsmen skills.
7. Similar existing code.
8. Generic framework knowledge.

What follows from it:

- A brief cannot override an accepted ADR.
- If an accepted ADR and the code disagree, Claude must **surface the conflict**, never choose silently.
- Before applying an ADR, check its status, supersession notes and later amendments.
- Skills rank 6th: "operational guidance, not architectural authority". Each skill says early on that it is not the
  authority, and lists the real sources to read first.
- Old briefs are "historical execution artifacts", not authority.

What each artifact answers (from `craftsman-feature-workflow`):

| Artifact | Question it answers | Role |
|---|---|---|
| ADR / approved design | What was decided, and why? | intent |
| Implementation brief | What concrete work, in what order? | execution contract |
| Code / tests / migrations | What exists right now? | reality |
| `CLAUDE.md` + rules | Which stable conventions must every change follow? | conventions |
| Skills | How should Claude execute or review this kind of task? | method |

---

## 5. The feature lifecycle

### 5.1 Two equivalent paths

```text
Claude path:  /design → approved design/ADR → /brief → approved brief → /implement      → /review → PR review → /verify → /complete → (/handoff)
Human path:   /design → approved design/ADR → /brief → approved brief → developer codes → /review → PR review → /verify → /complete
```

`/implement` is optional. The brief is written so that a developer can execute it without asking Claude
anything, and `/review` "must not assume Claude authored the code".

### 5.2 Approval gates

| Gate | Condition | Key sentence |
|---|---|---|
| Design approval | a compact "Design decision" is presented and explicitly approved | "I like the direction" ≠ "the design is approved" |
| ADR review | ADR written after approval, self-reviewed, then reviewed by the user | "Approval of the idea is not approval of an unwritten ADR." |
| Brief approval | `BRIEF READY FOR USER REVIEW`, then user approval | "Approval of an ADR is not approval to implement." |
| Review → verify | no open P0/P1/P2 findings | `/verify` does not proceed as if the feature were ready otherwise |
| Verify → complete | review approved **and** `VERIFICATION PASSED` | otherwise `COMPLETION BLOCKED` |

### 5.3 Loops back

```text
/review    REQUEST CHANGES               → fix → /review
/verify    FAILED (implementation bug)   → fix → /review → /verify
/verify    design / contract gap         → /design
/complete  BLOCKED                       → earliest stage that can fix it (design, fix, review, verify)
/implement material deviation            → /design or /brief
```

> "Return to the earliest stage capable of resolving the problem. Do not solve a design problem in
> implementation, a code problem in documentation, or a verification problem by changing the expected outcome."

### 5.4 Variants

| Case | Flow |
|---|---|
| **Bounded bug fix** | concise discovery → **root cause** → approved bounded fix → brief if useful → implement → regression test → `/review` → `/verify` if runtime matters → `/complete` if docs/contracts changed. Root cause must state: what failed, why, blast radius, why tests/guards missed it, how to prevent it. |
| **Spike** | `/design` classifies `SPIKE` → state the exact question → approve the investigation → minimal experiment → findings + recommendation. No production code. A real decision goes back to `/design`. |
| **Prerequisite missing** | describe it → why it is required → own ticket/ADR? → implement it first → return to the feature. Never hide foundations inside the feature. |
| **Already implemented** | stop; show route, slice, domain behavior, tests; decide whether the ticket is obsolete, an extension, a defect report, or different behavior. Never duplicate endpoints to match ticket wording. |
| **Partially implemented** | split into exists / missing / differs from ticket / obsolete; design and brief cover only the delta. |

### 5.5 Session boundaries

Good places for a fresh session: `/design` → `/brief`, `/brief` → `/implement`, `/implement` → `/review`,
review fixes → `/verify`. All state lives in repository artifacts, so a new session needs only `CLAUDE.md`,
the command, the ADR, the brief and the diff.

### 5.6 Status model (for summaries and handoffs)

`DISCOVERY` · `DESIGN PENDING APPROVAL` · `ADR APPROVED` · `BRIEF PENDING APPROVAL` · `READY TO IMPLEMENT` ·
`IMPLEMENTING` · `IMPLEMENTATION READY FOR REVIEW` · `REVIEW CHANGES REQUESTED` · `REVIEW APPROVED` · `VERIFYING` ·
`VERIFICATION FAILED` · `VERIFICATION BLOCKED` · `VERIFICATION PASSED` · `COMPLETING DOCS` · `FEATURE COMPLETE` ·
`BLOCKED BY DESIGN` · `BLOCKED BY PREREQUISITE`

### 5.7 Real examples in this repository

- **Architectural feature: ADR 0039, anonymous dispatch (Jira RDXF-145).** One commit (`603b14c`) contains the full
  set: `docs/decisions/0039-anonymous-dispatch-via-match.md`,
  `docs/briefs/anonymous-dispatch-via-match-implementation-brief.md`, `http/anonymous-dispatch-flow.http`,
  `docs/guides/frontend/anonymous-dispatch-frontend-guide.md` + `.html`. The ADR has a **revision note**: the first
  version (a dedicated `POST /api/Job/dispatch` endpoint, accepted and implemented in stash `v3`, never merged)
  was rejected because the app already calls `POST /api/Job` and then `/match`. The ADR was rewritten around `/match`,
  and the old brief was declared obsolete. It also lists **relationships** to other ADRs (Implements / Changes / Uses).
- **Bounded fix: branch `fix/create-job-saved-address`.** Bounded `/design` approved with recorded answers. **No
  new ADR**, because ADR 0024 had already decided the direction. The brief
  (`docs/briefs/create-job-saved-address-implementation-brief.md`) has a status line ("Complete … `/review` APPROVE
  WITH NITS … `/verify` PASSED"), a dated "Verified current state" table that marks where the bug comes from, 8
  ordered steps, and a post-review addendum. It is verified by `http/create-job-saved-address-flow.http`.

---

## 6. Commands (8)

All command files share one anatomy:

```text
frontmatter:  description only
role:         "You are running a Craftsmen backend design session." (etc.)
input:        $ARGUMENTS
first rule:   "Read the root CLAUDE.md first. Follow its source-of-truth hierarchy … and applicable .claude/rules/."
delegation:   which skill/agent to use + what the parent command still owns
# 0.          boundaries: allowed writes / "Do not" list
# 1..N.       numbered steps
              self-review
              verdict: "Use exactly one"
              final report template
              Context-efficiency rules
              Behavioral rules
```

### 6.1 `/design` — discovery and design (no production code)

- **Purpose:** find out what actually needs to be built, whether it already exists, and what is missing, *before*
  implementation.
- **Input:** ticket / Jira text. It is treated as **intent**, not as a correct technical specification.
- **May write:** only a new ADR in `docs/decisions/`, only after approval, and only when an ADR is warranted.
- **Must not:** write production code, scaffold slices, create migrations, change tests, write a brief, invoke
  implementation skills/agents, push or open a PR.
- **Flow:**
  1. Separate the **business outcome** from the ticket's **suggested implementation**.
  2. Write a **Shared understanding**: business outcome, actors/API surfaces, success criteria, constraints, what the
     ticket explicitly says, assumptions not yet confirmed (facts separated from assumptions).
  3. **Targeted discovery**: relevant ADRs (and their supersessions), rules, controllers, slices, domain, EF
     configuration, workers, auth patterns, providers, tests, `.http` flows, guides, git history when useful.
     Cite concrete paths; never speculate.
  4. Classify **repository state** (6 values) with evidence, and **process depth** (3 values).
  5. **Requirements completeness gate**: who may act, ownership, allowed/terminal states, idempotency, duplicates,
     concurrency, timing/time zones, money, notifications, related aggregates, matching, admin behavior, failures,
     audit, compatibility, retention, provider semantics. Ask the **smallest coherent group** of blocking
     questions; each one explains why it matters, gives options and **recommends** one.
  6. **Verified current state**: existing behavior, required delta, reused architecture, non-goals.
  7. **Approaches** (2–3) only when there is a real choice. Lead with the recommendation, use concrete trade-offs,
     apply YAGNI.
  8. **Production-risk review**: only relevant risks, each with its mitigation.
  9. **Design approval gate**: a compact "Design decision" (classification, depth, outcome, delta, selected design,
     API / domain / persistence / security impact, side effects, edge cases, migration, testing, non-goals,
     unresolved items, which should be "none").
  10. **ADR decision**: warranted for persistence/lifecycle models, transaction semantics, security, integrations,
      durable API models, cross-cutting infrastructure, supersessions. Not for trivial fixes, mechanical refactors
      or things already decided.
  11. **Write the ADR**: next free number, `docs/decisions/0000-template.md`, related ADRs. Then **self-review**:
      placeholders/TBD? contradictions? scope? and "Could a human developer and Claude implement materially
      different behavior from this ADR?"
- **Ends with:** `DISCOVERY STOP` | `SPIKE READY` / `SPIKE COMPLETE` | `BOUNDED DESIGN APPROVED` |
  `ADR READY FOR USER REVIEW`.
- **Worth reusing:**
  - The question format:
    > **Cancellation after `OnWay`** — why the decision matters … A — … B — … C — … **Recommendation: B**, and why.
  - The trade-off quality bar. Bad: "Approach A is simpler." Good: "Approach A reuses the existing owner-scoped
    specification and needs no schema change; Approach B adds a persisted status flag that becomes a second source
    of truth for availability and requires synchronization with scheduled jobs."
  - "Do not mechanically mention Redis, mobile compatibility, metrics, or other systems that are not involved."

### 6.2 `/brief` — the execution contract

- **Purpose:** turn an approved design into a durable, step-by-step plan that `/implement` **or a developer** can
  follow in a fresh session.
- **May write:** exactly one file, `docs/briefs/<feature>-implementation-brief.md`.
- **Stops when:** the design result was `ALREADY IMPLEMENTED`, a prerequisite/conflict/business rule is unresolved,
  the design isn't approved, or the scope cannot be stated precisely.
- **Re-verifies reality first.** "The brief is not a copy of the ADR." Neutral code drift → update paths; a material
  conflict → stop and go back to design.
- **The core is the ordered sequence**, in dependency order (not layer order). Every step has:
  **Purpose · Changes · Rules to preserve · Tests/proof · Completion signal**.
- **Also contains:** test matrix (mark non-applicable categories explicitly), migration plan
  (`Migration required: No` or full details), transaction / concurrency / idempotency / durable side effects,
  authorization (actor, permission, ownership, deliberate 404 vs 403), API contract per endpoint (host, method,
  route, shapes, statuses; additive / breaking-but-approved / internal; OpenAPI duties), `.http` scenarios for
  `/verify`, client-documentation impact, operational impact (`Operational/configuration impact: None`), risks
  (**Risk · Why it matters · Mitigation · Proof**), the **autonomy rules** (may / must report / must STOP), a Definition
  of Done checklist, and out-of-scope guardrails, including tempting refactors.
- **Self-review "fresh-session test":** could a developer who never saw the chat understand the goal, find the
  code, implement in order, know what not to change, know which tests to write, and know when to stop?
- **Document structure (20 parts):** Title · Status / ADR / Jira · Goal · Approved design summary · Verified current
  state · Scope / required delta · Out of scope · Expected affected areas · Ordered implementation sequence · Test
  matrix · Migration/data plan · Transaction/concurrency/idempotency · Authorization/security · API contract impact
  · HTTP/runtime verification plan · Client integration impact · Operational/configuration impact · Risks/safeguards
  · Implementation autonomy/deviation rules · Definition of Done. Empty sections are omitted.
- **Ends with:** `BRIEF READY FOR USER REVIEW` (path, number of steps, migration?, public API change?, client docs?).

### 6.3 `/implement` — execute the approved brief

- **Optional.** May change production code, tests, EF configuration/migrations and feature configuration. Final
  `.http` verification and client docs belong to `/verify` and `/complete`.
- **Locate the contract:** the brief, its ADR, `CLAUDE.md`, the applicable rules. Nothing else. Stop if there is no
  brief for a non-trivial feature, open questions remain, or brief and ADR contradict each other.
- **Git safety:** inspect `git status`; preserve unrelated changes (never reset or stash them); create branch
  `<type>/adr-<NNNN>-<JIRA>-<slug>` (or `<type>/<JIRA>-<slug>` without an ADR); never invent ADR or Jira numbers;
  never push.
- **Targeted preflight**, "not a second `/design`". Then a checklist mapped 1:1 to the brief steps, not a second plan.
- **Per step:** inspect the closest current code → make the smallest coherent change → add/update the tests → run the
  narrowest useful build/test → fix failures before the next dependent step.
- **Layer rules** (summarized from the rules files): domain invariants in aggregates; `ICommand` / `IRequest`; one
  type per file; no `IApplicationDbContext`; no manual MediatR registration; no manual transactions; Mapster; GUID
  `ValueGeneratedNever`; providers keep their failure semantics; thin controllers; no unapproved contract change.
- **Migrations:** model/configuration first → `dotnet ef migrations add` → inspect `Up`, `Down`, snapshot, seed
  effects, destructive operations → LocalDB check when required. No baseline regeneration and no edits to
  historical migrations unless the brief says so.
- **Tests are part of the feature:** focused `dotnet test --filter …` after each change; never delete or weaken
  tests; EF in-memory tests are not SQL Server proof; assert outbox rows, not `IPublisher.Publish` calls.
- **Deviation protocol:** see §2.5.
- **Gates:** `dotnet build`, `dotnet test`, plus focused, LocalDB and contract tests. Report unrelated pre-existing
  failures separately and never claim "fully green" while relevant failures remain.
- **Self-review against every brief step:** scope, architecture, behavior, persistence, tests, hygiene (secrets,
  debug code, TODO/TBD, commented-out code, formatting sweeps).
- **Commits:** local Conventional Commits, one behavior per commit. Never push, merge, force-push, rebase shared
  history or amend a user's commit.
- **Delegation:** `cqrs-slice-implementer` handles one coherent approved CQRS slice when that saves main-session
  context. The parent keeps ordering, integration and the final self-review. Do not delegate trivial work,
  unresolved slices or mostly-migration work.
- **Ends with:** `IMPLEMENTATION READY FOR REVIEW`: Implemented (mapped to brief steps), Deviations, Validation
  (truthful pass/fail), Git state, and "Not done yet": `/review`, `/verify`, `/complete`.

### 6.4 `/review` — the author's pre-PR review (read-only)

- Works for code written by Claude **or** by a human.
- **Flow:**
  1. Choose the target (working tree, or branch vs. a base chosen from evidence, not by assuming `main`).
  2. Locate the contract (brief = execution contract, ADR = intent). Divergence from the design is a finding even
     when the code is internally consistent.
  3. **Reconstruct the expected change before reading lines**: what should exist when this feature is complete?
  4. Review layer ownership (Domain / Application / Infrastructure / API checklists).
  5. Correctness: "Can the implemented code reach a state the approved design says must be impossible?" and "Is
     there an approved state/result that the implementation cannot reach?"
  6. Transactions, concurrency/idempotency (a friendly handler pre-check vs. the authoritative DB constraint),
     persistence/migrations ("Could this migration lose, reinterpret, or make existing data unreachable?"),
     security (IDOR, 404 vs 403, development bypasses), integrations, queries, errors and contract, test quality.
  7. Completeness per brief item: `DONE` / `MISSING` / `PARTIAL` / `DEFERRED BY DESIGN` / `NOT APPLICABLE`.
  8. Scope and hygiene; then `dotnet build` and `dotnet test` (never tools that rewrite files).
- **Delegation:** one `feature-reviewer` pass for multi-layer features; `job-state-reviewer` only when Job lifecycle
  is touched; no overlapping reviewers. The parent owns deduplication, severity and the verdict.
- **Key sentences:** "A PR can be wrong because code is **missing**, even if every changed line is well written."
  "Do not approve merely because tests pass."
- **Output, "Review Summary":** Verdict · Scope reviewed · Validation · Findings (P0 → NIT) · Missing-work audit ·
  Architecture check · Next action.

### 6.5 `/pr-review` — formal, independent peer review (read-only)

- For a teammate's branch or PR, or a formal senior pass. Uses the `craftsman-pr-review` skill; one
  `feature-reviewer` pass plus only the specialists the diff actually triggers.
- **On top of `/review`:**
  - Exact reviewed range (`git log`, `git diff <base>...HEAD`); committed PR content kept apart from local-only changes.
  - The expected-feature checklist is built **before** detailed reading.
  - Review the system, not changed lines:
    `API → MediatR → handler → domain → persistence → outbox/integration → response`; reads:
    `API → query → specification/query service → SQL projection → response`.
  - "Is there a route around the intended invariant through another handler/path?"
  - Migration deployability: "Can this deploy over the current Integration/Development database without losing
    valid data?"
  - "Do not accept 'handler checks first' as sufficient where a DB race remains."
  - Deployment/ops: Staging and Production are not provisioned, but "do not treat absence of Production as
    permission for unsafe schema/data changes".
  - Missing-work audit outside the diff; scope-creep review.
- **Output, "PR Review":** Verdict · Reviewed range · Feature contract · Validation · Findings · Missing-work audit ·
  Architecture verdict (Clean Architecture, DDD, CQRS, transaction/outbox) · Merge recommendation (one sentence) ·
  Next step.
- **Reviewer mindset:** independent of the author; don't assume missing code is deferred; behavior over
  aesthetics; repository evidence over generic best practice; "tests pass" is evidence, not proof.

| | `/review` | `/pr-review` |
|---|---|---|
| Who | author, before the PR | independent peer / senior |
| Main question | "Did we implement the approved feature correctly?" | "Is this branch ready for another team to merge, deploy, debug and maintain?" |
| Scope | working tree or branch | whole branch range, commit history, local extras |
| Extra focus | — | reviewability, history (e.g. a secret that was ever committed means rotation), deployment, rollback, client compatibility |
| Verdicts | same three | same three + merge recommendation |

### 6.6 `/verify` — runtime proof

- **Environment:** Development + SQL Server LocalDB + the real API hosts + Rider-compatible `.http` requests. Uses
  `craftsman-http-verification`. Requires that `/review` passed.
- **May:** start the needed hosts, create/update `http/<feature-slug>-flow.http`, inspect local persistence, run
  targeted tests. **Never** fixes code or design.
- **Flow:**
  1. Build the scenario checklist from the brief (every scenario starts `PENDING`).
  2. Re-check the **live** contract in controllers and DTOs; don't copy request shapes from the brief.
  3. Check prerequisites: don't assume reference IDs exist; prefer AdminApi/public API setup over hidden DB edits;
     no destructive reset without approval.
  4. Start only the hosts the feature needs.
  5. Log in as the real actors: no admin token for client flows, no auth bypass, no tokens committed.
  6. Write the flow as a chronological story with `# Expected:` comments, run it, mark each scenario
     `PASS` / `FAIL` / `BLOCKED`.
- **Failure classes:** `TEST SETUP ERROR` · `HTTP FLOW ERROR` · `IMPLEMENTATION BUG` · `DESIGN/CONTRACT CONFLICT` ·
  `ENVIRONMENT/INFRASTRUCTURE ISSUE`. Only an implementation bug leads to a code change (fix → `/review` → `/verify`).
- **What to check:**
  - The body, enum values and IDs, not only the status code ("A `200` with wrong state is a failure").
  - Persistence: status, history, offers, matching log, outbox, ledgers, constraints.
  - Durable side effects in four separate layers: state committed → outbox staged → dispatcher processed → provider
    delivered/suppressed. Never claim real delivery unless it was proven.
  - 401 vs 403 vs owner-scoped 404 as separate cases.
  - Repeated requests (don't assume idempotency) and cross-role sequences with separate tokens.
  - Sequential requests **cannot** prove a race.
  - Migration applied, and the new constraint exercised.
- **Ends with:** `VERIFICATION PASSED / FAILED / BLOCKED` plus a scenario table. "Do not use BLOCKED to conceal an
  implementation defect." A pass is not "feature complete".

### 6.7 `/complete` — close the feature (documentation only)

- **Requires:** review `APPROVE` / `APPROVE WITH NITS` **and** `VERIFICATION PASSED`. Otherwise `COMPLETION BLOCKED`.
- **May edit:** `docs/guides/**`, `docs/ENVIRONMENTS.md`, testing docs, the brief's status, `http/*-flow.http`.
  **Must not edit:** production code, tests, migrations, contracts, authorization or provider behavior.
- **Flow:**
  1. Confirm readiness; summarize final scope (client-visible impact, operational impact); check git state.
  2. Build the checklist from the brief's Definition of Done.
  3. **Reconcile** ADR → brief → code → verification: "Do not 'fix' the discrepancy by documenting the implementation
     as intended."
  4. Finalize the `.http` flow.
  5. Write the client guide if clients are affected (Markdown + HTML twin, template in `docs/_templates/`, Web / iOS /
     Android), or state `Client integration documentation impact: None`.
  6. Update testing, environment, migration/deployment and reference-data docs where needed.
  7. Audit errors/statuses and async behavior (never promise delivery the backend does not guarantee).
  8. Clean stale docs without rewriting historical ADRs; run a hygiene audit and `git diff --check`; self-review.
- **Ends with:** `FEATURE COMPLETE` | `COMPLETION BLOCKED`. "Feature complete" ≠ deployed, merged or released.

### 6.8 `/handoff` — context transfer

- Read-only, except one optional file: `docs/handoffs/<feature-or-branch>-handoff.md`. The folder does not exist
  yet and is created on first use.
- **Captures:**
  - The lifecycle stage (status model §5.6) and git state.
  - Artifact **paths**, not copies of their content.
  - A goal paragraph and the approved decisions.
  - Completed work (only `DONE` items) and validation that was actually run.
  - Deviations (or `Implementation deviations: None`).
  - Blocking vs. non-blocking issues and the out-of-scope guardrails.
  - **Exactly one next action**.
  - A fresh-session bootstrap list.
  - Notes for a human developer, translated from command names, e.g. "Claude: `/review` — Human equivalent: review
    the current diff against ADR + brief before opening the PR."
- **Rules:** "Truthful state over optimistic wording." No secrets, no pasted logs, much shorter than ADR + brief.

---

## 7. Skills (8)

All skill files share one anatomy:

```text
frontmatter:  name + multi-line description = WHAT + WHEN (trigger words) + "not the source of truth for X;
              derive it from <files> first"
opening:      when to use it + the one key rule in a quote block
1.            source-of-truth reading order
2..N.         method sections
              checklist
              severity guidance (when used in reviews)
              output contribution to the parent command (a skill never issues the overall verdict)
              Stop conditions → return to /design
last line:    a one-line guardrail, e.g. "Do not hide a design decision inside a CQRS handler."
```

| Skill | Kind | Used by | Key rule |
|---|---|---|---|
| `craftsman-feature-workflow` | process / coordinator | `/complete`, `/handoff`, any "what next?" question | durable repository artifacts are the workflow memory |
| `craftsman-pr-review` | process / review mindset | `/pr-review` | "Is this entire branch safe, complete, understandable, and ready to merge?" |
| `craftsman-cqrs` | technical method | `/implement` (via agent), reviews | slices own their types; commands use `ICommand`; durable effects go through the outbox |
| `craftsman-migration-safety` | technical method | `/implement`, `/review`, `/pr-review` | "Treat migrations as production-grade even while Craftsmen is pre-production." |
| `craftsman-http-verification` | technical method | `/verify` | prove behavior through real HTTP, real actors and real persistence evidence |
| `craftsman-client-integration-guide` | documentation method | `/complete` | flow-oriented consumer docs; Markdown and HTML kept identical |
| `craftsman-job-state-machine` | domain specialist | lifecycle work, `job-state-reviewer` | "Never trust a memorized transition table." |
| `craftsman-matching` | domain specialist | matching work, reviews | "Do not trust a hard-coded matching formula in a skill." |

### 7.1 `craftsman-feature-workflow` (coordinator)

- Answers: What stage are we in? Which artifact should already exist? Which command runs next? Is implementation
  allowed yet? Can a human take over safely? What must survive into a fresh session? When must work return to design?
- Defines both lifecycle paths, the approval gates, minor vs. material deviations, the role of each artifact, the
  fresh-session strategy, subagent discipline, the status model, the bug-fix / spike / prerequisite /
  already-implemented / partially-implemented variants and a completion-audit checklist.
- **No silent shortcuts:** do not skip a stage because the work seems easy, Jira already suggests code, tests pass,
  a similar feature exists, the user is in a hurry, or a skill has an example. Allowed shortcuts (no ADR for a
  trivial bounded fix, no `/implement` when a human codes, a short brief for tiny work, no production code in a
  spike) must be **stated explicitly**.
- "Load a specialist because the feature touches that concern, not because it exists."
- Subagents "cost additional model usage": use one focused subagent for broad exploration, a migration, a large
  lifecycle or matching change, or a big PR; avoid fan-out, overlap and loops.

### 7.2 `craftsman-cqrs` (slice implementation guide)

- **Layout:** `src/Craftsmen.Application/<Feature>/{Commands/<Action>/, Queries/<Action>/, Specifications/}`. Find the
  owning bounded context first. Don't create a new top-level feature because a ticket uses a new noun, and don't
  keep a hard-coded list of feature folders (it drifts).
- **A slice owns its types:** `XCommand.cs`, `XCommandHandler.cs`, `XCommandValidator.cs`, `XResponse.cs`. One type
  per file; no reuse of another slice's DTO "because the fields match"; no generic shared `JobDto`.
- **Commands** are `sealed record … : ICommand<TResponse>` (or `ICommand`). The marker places them inside
  `TransactionBehaviour`, and `CommandMarkerContractTests` protects it. Never invent a transaction exemption.
- **Queries** are `IRequest<T>`, non-transactional, usually `IQueryService<TEntity,TDto>.PaginatedListAsync(spec, …)`.
  Pagination clamping is owned by the query service.
- **Validators** (FluentValidation) check input shape only. A `Guid` uses `NotEmpty()`, never `GreaterThan(0)`.
  Aggregate invariants stay in the domain.
- **Handlers orchestrate:** resolve the actor (`Ensure.NotNull(currentUser.Id)`) → load via a specification
  (`Ensure.Found(…, JobErrors.NotFound)`) → enforce ownership → call domain behavior → `IUnitOfWork.SaveChangesAsync`
  → `Adapt<TResponse>()`.
- **Errors:** `DomainException(XErrors.Y)` inside entities; `NotFound`, `Conflict`, `Forbidden`, `BusinessRule`,
  `Unauthorized` and `ValidationException` in handlers; catalogs at
  `src/Craftsmen.Domain/<Context>/Errors/<Aggregate>Errors.cs`. No generic `Exception` / `InvalidOperationException`
  for expected business behavior.
- **Durable side effects:** the aggregate calls `RaiseDomainEvent(...)` → `DomainEventsToOutboxInterceptor` harvests it
  during `SaveChanges` → state and outbox row commit atomically → the dispatcher publishes
  `DomainEventNotification<T>` → an idempotent handler does the work. Never `publisher.Publish(...)` after save for a
  durable effect. Events carry IDs and minimal facts, never rendered bodies, secrets or unnecessary PII.
- Several `SaveChangesAsync` calls inside one command are fine because the pipeline owns the transaction.
- **API wiring:** pick the host by actor (ClientApi / WorkerApi / AdminApi); keep controllers thin
  (`Ok(await Sender.Send(cmd, ct))`); auth/role/permission at the boundary, ownership in Application; declare the
  success `ProducesResponseType`; don't repeat the uniform 400/401/403/404/500 metadata.
- Ends with a 20-item implementation checklist and stop conditions.

### 7.3 `craftsman-migration-safety`

- **Classify first:** *additive* (new nullable column, new table) / *transitional* (expand → backfill → switch readers
  and writers → contract, possibly across releases) / *destructive* (drop, truncate, lossy conversion, baseline
  rebuild; needs explicit approval and a stated reason).
- **Clean breaks are documented exceptions, not precedent.** "We did it once before, so dropping/recreating is
  fine" is not policy (ADR 0032's GUID baseline was the approved exception).
- **Generate from the model:** entity → configuration → build →
  `dotnet ef migrations add <Name> --project src/Craftsmen.Infrastructure` → inspect migration and snapshot →
  hand-edit only for a safe data transition → verify on LocalDB.
- **Always inspect `Up`** ("Could valid current data make this operation fail? Could it silently reinterpret existing
  data?") **and `Down`** (fully reversible / structurally reversible but data-lossy / intentionally irreversible;
  never a fake `Down`).
- Nullability changes need data proof; type conversions need semantic review; FK delete behavior is never left to EF
  defaults; race-sensitive invariants get DB constraints (if the dedupe policy is undefined, go back to `/design`);
  every index needs a reason.
- **Keys:** client-generated GUIDs with `ValueGeneratedNever`. UUID v7 does **not** give SQL Server clustered-index
  locality (because of how `uniqueidentifier` sorts).
- **Reference data:** "integer-keyed ≠ migration-seeded". Permission IDs are load-bearing (`[HasPermission(...)]`)
  and are never renumbered.
- **Known hazard:** regenerating a baseline keeps `HasData` but **loses `migrationBuilder.InsertData`** seeds. Check
  old seed migrations, compare a fresh database, and run/extend `SeededLookupContractTests` (see §14.2). Don't "fix"
  it by moving admin-mutable data into `HasData`.
- LocalDB is the relational proof. EF in-memory proves none of: migrations, FKs, unique constraints, defaults,
  computed columns, SQL types, collation, filtered indexes, locking, query translation.
- Test with representative existing rows (null, empty, max length, legacy enum, duplicates, orphans, soft-deleted).
  Document multi-release sequencing. Use descriptive names (`AddUniqueReviewPerJobSide`, not `UpdateDb`). Never edit
  a migration that may already be on Integration; add a corrective one instead.

### 7.4 `craftsman-http-verification`

- **Method for `/verify`:** ASP.NET APIs + Development + SQL Server LocalDB + Rider `.http`. The command owns the stage
  and the verdict.
- **Read first:** `CLAUDE.md`, ADR, brief, current controllers, contracts, auth, lifecycle/errors, dev seeding,
  existing flows. Never verify against ticket prose, stale samples or chat memory.
- **One durable file per feature** (`http/<feature-slug>-flow.http`); no giant repository-wide file; update an
  existing flow instead of creating a near-duplicate.
- Use Rider-supported syntax and match the existing files when unsure. No secrets. Use the correct host and actor for
  every request.
- **Deterministic state:** prefer Development seed data, then AdminApi setup requests, then public API setup, then a
  documented reset. Never reset Integration or later environments.
- **Real actors:** no commented-out `[Authorize]`, no fake `ICurrentUser`, no test-only endpoint, no admin token for a
  client flow. Include negative ownership cases (client B asks for client A's job → the approved 404).
- **Write the file as a story** (numbered sections from variables and logins to final state checks), with an expected
  result on every request (`# Expected: 409`, `# Reason: Job is already terminal`).
- Development provider behavior must be understood and stated (email logging/no-op, SMS suppressed, the verification
  dev client, Qwen/OpenRouter, webhooks). For time-based flows, read the real TTL from source/config instead of waiting.
- **Debug before blaming code** (12 checks): right process? right environment? base URL/port? LocalDB? seed data? token
  actor? token still valid? route/body current? preconditions? expected behavior right? logs? persistence state? Then
  classify the failure.
- Keep the `.http` file after the pass. It serves as a regression, frontend-integration, smoke-test and onboarding
  artifact.

### 7.5 `craftsman-pr-review`

- **Core question:** "Is this entire branch safe, complete, understandable, and ready to merge for the approved feature
  scope?" Not: "Does each changed line look reasonable?"
- **Posture:** independent senior reviewer; "Be skeptical of the implementation, not the author."
- Review the whole branch: base, head, merge base, every commit, local changes. History reveals unrelated commits,
  revert/reapply patterns, migration rewrites and generated churn.
- "Could this have been reviewed or rolled back independently?" A secret that ever appeared in history needs
  rotation and history handling, not only removal.
- Pre-production breaking changes are fine only if intentional, approved, documented and consistent. An accidental
  break is a defect.
- If one lifecycle state changes, search for all code that interprets that state.
- **Detect weakened tests:** deleted assertions, relaxed statuses, broad mocks, skipped tests, arbitrary delays,
  in-memory tests presented as migration/concurrency proof. "A green suite produced by weakening expectations can be
  worse than a failing suite."
- Don't file a P1 because the final client HTML isn't written before `/complete`, but do file one when the docs
  contradict the new behavior.
- **One root cause → one finding** with several locations. No speculative findings ("an unfamiliar pattern" or "a
  cleaner architecture" is not a defect).
- **Returns a contribution:** branch completeness, merge-risk findings, specialist escalation, operational concerns,
  reviewability concerns, one assessment sentence. "A peer reviewer validates approved intent; they do not invent it."

### 7.6 `craftsman-client-integration-guide`

- **Audience:** Web, iOS and Android developers who will not read backend code.
- **Output:** `docs/guides/frontend/<feature>-client-integration-guide.md` + `.html`, or update an existing
  `<feature>-frontend-guide.*` pair. Markdown and HTML carry the same substance. The HTML follows the
  `docs/_templates/` template and is self-contained (no external CSS, fonts or JS; opens from disk).
- **Flow-first structure:** Get started → Mental model → User flows → State/lifecycle → API details → Error handling →
  Platform notes → Admin/support → Reference → Verification notes. Not an endpoint dump.
- **Exact contract:** property names, casing, enum serialization, nullability and pagination from current code. JSON
  examples are built from real DTOs (GUIDs as strings, lookup IDs as numbers).
- **Errors by client reaction:** 404 = "missing or not accessible, do not reveal ownership"; 409 = "refresh and
  re-evaluate, do not retry blindly"; 400 = "show field feedback".
- **Retries:** "Network timeout after mutation: refresh Job detail before re-submitting because the first request may
  have committed." **Async:** the API state is the truth; notifications can arrive later.
- **Platform notes:** unknown-enum fallback for forward compatibility (iOS Codable, Android), background/resume
  refresh, process recreation, deep links, multi-tab staleness (Web).
- Reference data: never tell clients to hard-code IDs unless they are stable by design. Permission IDs are internal.
- Point to the real `.http` flow instead of copying it; include a client testing checklist; leave out internals
  (repositories, EF, outbox tables, migration names).

### 7.7 `craftsman-job-state-machine` (domain specialist)

- **Key rule:** "Never trust a memorized transition table. Reconstruct the current transition graph from the
  repository." Sources: `Job.cs`, `JobStatus`, the Job error catalog, transition tests, handlers, accepted ADRs,
  `JobStatusHistory` behavior, outbox handlers.
- A temporary review table (state → allowed targets → actor/command → preconditions → side effects) is allowed, but
  "Do not save this table back into the skill as a permanent source of truth."
- The aggregate owns transitions (`Job.Transition(...)`); never `job.Status = …`. Status history is part of
  correctness. Domain legality and actor eligibility are separate checks; both must be correct.
- Look at related effects (worker availability, matching eligibility, offers, booking, disputes, reviews,
  notifications, expiry). Don't add a second source of truth such as `IsBusy`.
- Cancellation needs explicit state semantics. Booking states (Requested/Accepted/Declined/Expired) and end-of-life
  states (Working/AwaitingClientConfirmation/Completed/Disputed/Rejected) come from current code. Removing a legacy
  status is a migration/contract decision, not a cleanup.
- Externally visible lifecycle changes are **architectural**: `/design`, often an ADR. Includes a 14-step
  implementation order, a test matrix, a review checklist, severity guidance and a one-sentence "Lifecycle verdict".

### 7.8 `craftsman-matching` (domain specialist)

- **Key rule:** "Do not trust a hard-coded matching formula in a skill. Reconstruct the current eligibility and scoring
  model from the repository."
- **Eligibility** (hard filter: remove the worker) is separate from **ranking** (score). Never turn a hard requirement
  into a soft score without an approved design.
- **Profession** was removed as a business concept. It must not come back unless a newer ADR reintroduces it.
- Filter in SQL (no loading all workers, no query per candidate). Availability and schedules are correctness concerns,
  not UI flags. Workload comes from authoritative data (no `CurrentJobCount` / `IsBusy` counters). Watch distance
  units and nulls, rating semantics, and division by zero.
- Scoring must be deterministic and explainable, with a stable tie-break. **Changing weights, components,
  normalization or tie-breaks is a product decision.** "Do not silently tune matching weights during `/implement`."
- Offers and `MatchingLog` must stay consistent. `MatchingLog` is an audit artifact, not the algorithm. Review races:
  two matching runs, a cancel during a run, scheduler overlap, duplicate outbox dispatch.

---

## 8. Agents (4)

| Agent | Mode | `tools:` | Called from | Returns |
|---|---|---|---|---|
| `cqrs-slice-implementer` | writes code | Read, Grep, Glob, Edit, Write, Bash | `/implement`, one coherent approved slice | Implemented · Tests · Deviations · Blockers · Remaining brief items · Recommended next stage |
| `handler-test-writer` | writes tests | Read, Grep, Glob, Edit, Write, Bash | on request (no command names it) | Tests added · Commands run · Coverage matrix · Gaps · Production-code issues found · Next step |
| `feature-reviewer` | read-only | Read, Grep, Glob, Bash | `/review`, `/pr-review` (multi-layer features) | Feature contract · Expected-work audit · Findings · Validation · Specialist review needed · one-sentence verdict |
| `job-state-reviewer` | read-only | Read, Grep, Glob, Bash | `/review`, `/pr-review` when Job lifecycle changes | Lifecycle evidence · Intended delta · Findings · Missing work · Test gaps · one-sentence lifecycle verdict |

**Agent design pattern (shared by all four):**

1. Identity and what it is **not** ("not a product designer, architect, or general refactoring agent").
2. The minimum authoritative context to read (`CLAUDE.md`, brief, ADR, rules, the relevant skill, the closest
   current example).
3. Method sections.
4. Scope discipline (implementers) or read-only discipline (reviewers).
5. Stop conditions: report a design conflict instead of deciding.
6. A fixed return format that ends in a **one-sentence verdict**. The parent command owns the overall verdict.
7. Context-efficiency rules: start from the brief and diff, read one or two analogous files, no repository-wide
   scans. `job-state-reviewer` is also told not to spawn further subagents.

**Highlights:**

- **`cqrs-slice-implementer`:** "Implement, do not redesign." Inspect one or two *genuinely analogous* current slices
  first; don't copy stale historical slices. Never used while the design is unresolved.
- **`handler-test-writer`:**
  - Start from a behavior/risk matrix (`behavior → expected outcome → best test level → evidence`) and pick the
    narrowest level that proves the concern: validator / domain / handler / query-spec / relational / runtime `.http`.
  - Use GUID IDs (`Guid.CreateVersion7()`) where the entity uses GUIDs.
  - Assert outcomes, not call counts, and never `publisher.Verify(Publish)` for durable effects.
  - A regression test must fail on the old code.
  - "Tests protect approved behavior; they do not define new product behavior."
- **`feature-reviewer`:** reviews API → Application → Domain → Persistence → outbox/integrations → tests →
  docs/verification obligations. Reminders: handler tests don't prove routing/serialization, in-memory EF doesn't
  prove SQL Server, sequential tests don't prove concurrency. "A reviewer must not invent the intended product."
- **`job-state-reviewer`:** reconstructs only the affected part of the lifecycle from `Job.cs`; checks history,
  cancellation, booking/expiry, completion/dispute, availability and matching consequences, and read filters. "A
  correct write path with stale read filters is still a defect."

**Evolution note.** v1 had a `cqrs-scaffolder` agent that ran "PROACTIVELY whenever the user asks to add a command"
and created *all* files in one pass. Its `tools:` line used names that are not Claude Code tools
(`view, str_replace, create_file, bash_tool`), and it described the codebase as ".NET 8". v2 replaced it with a
brief-driven implementer that must stop on any design decision.

---

## 9. CLAUDE.md and the path-scoped rules (7)

### 9.1 `CLAUDE.md` (190 lines, always loaded)

Sections: Project · Source of truth · Feature discovery before design · Shared understanding and approval gates ·
Implementation autonomy · Build and test · Universal engineering rules · API contract policy · Git safety · Reviews and
incident analysis · Context efficiency.

The v1 file had 344 lines and held the whole architecture handbook (CQRS flow, persistence, identifiers, domain
model, testing, authorization, errors, OpenAPI). v2 moved those details into path-scoped rules so they load only when
relevant, and kept in `CLAUDE.md` only what every task needs.

**Where should a piece of knowledge live?**

| If the knowledge is… | Put it in |
|---|---|
| needed in every task (project map, priorities, gates, git safety) | `CLAUDE.md` |
| a convention for one layer or folder | `.claude/rules/<layer>.md` with `paths:` |
| a procedure for one kind of task | a skill |
| a lifecycle stage with gates and a verdict | a command |
| a focused job that would flood the main context | an agent |
| a decision and its reasons | an ADR |
| the plan for one feature | a brief |
| a personal environment trap | auto-memory |
| a convention that can be checked mechanically | **a contract test** (best of all) |

### 9.2 The seven rules

| Rule file | Applies to (globs) | Most important content |
|---|---|---|
| `api.md` | the three API projects + `Web.Common` | Thin controllers. Authorization layering `JWT bearer → role → permission ([HasPermission]) → resource ownership`. `GlobalExceptionHandler` is the only exception → ProblemDetails mapping. Every action declares its success `ProducesResponseType`; the uniform 400/401/403/404/500 come from `ProblemResponsesOperationFilter`; add only bare 409 (handlers that throw `ConflictException`) and the `me`-scoped 404. Protected by `OpenApiResponseContractTests`. Pre-production contract changes are allowed but must be synchronized with tests, `.http` and client docs. |
| `application-cqrs.md` | `src/Craftsmen.Application/**` | EF-free. Slice structure and exact file names. `ICommand` marker (protected by `CommandMarkerContractTests`). Automatic registration (`AddCqrsPipeline`, `AddApplicationDomainServices`). Persistence kernel: `ISpecification`, `IReadRepository`, `IRepository`, `IUnitOfWork`, `IQueryService`. `IApplicationDbContext` was **deliberately deleted**. `TransactionBehaviour` (ADR 0031): multiple saves are fine, no manual transactions. `ICurrentUser.Id` is `Guid?` → `Ensure.NotNull`. Ownership by an owner-scoped spec (404) or an explicit check. Typed error hierarchy. |
| `domain.md` | `src/Craftsmen.Domain/**`, domain tests | Bounded contexts (Identity, Profiles, Jobs, Matching, Reviews). `Errors/` and `Enums/` folders. `IAggregateRoot` marker (child entities don't get it). Construction pattern: private EF constructor, private full constructor, `Create(...)` factory, `internal static Hydrate(...)`, private setters, behavior methods. One `<Aggregate>Errors` catalog. Domain events → outbox (handlers idempotent, no `ICurrentUser`, minimal payload). DB-enforced structural invariants. Exemplars: `Job.Transition()`, `JobOffer`, `WorkerProfile`, `Review`, `User`, `MatchingLog`. |
| `integrations-notifications.md` | ports, Auth, `ApiProviders`, `*Email*`, `*Sms*`, `*Push*`, `*Verification*`, configuration, webhooks | The transport ports **intentionally** have different failure contracts. Push: non-blocking. Email: hard failures stay visible to the outbox retry (send-or-throw). SMS: accepted / suppressed / retryable / permanent results plus a cost ledger. Verification: synchronous checks outside the command transaction (an explicit exemption). Development fallbacks must be fenced. Vendor code lives in `Infrastructure/ApiProviders/<Vendor>/` (options, DI, startup validation, adapter). Removing a provider removes its whole surface. |
| `migrations.md` | `Migrations/**`, `Data/Configurations/**` | Production-grade even pre-production. Expand → backfill → contract. Inspect `Up` and `Down`. The ADR 0032 clean break is not precedent. Baseline/`InsertData` seed hazard + `SeededLookupContractTests`. Don't move admin-mutable data into `HasData`. Verify on a temporary LocalDB. |
| `persistence.md` | `Infrastructure/Data`, `Persistence`, `*Repository*`, `*QueryService*`, Domain | Audit interceptor and soft-delete query filter. Client-generated GUID v7 assigned in `Create(...)`, `ValueGeneratedNever`, never `Guid.Empty`. UUID v7 doesn't fix SQL Server clustered locality. Integer lookups (City, Skill, Role, SupportTopic, CancellationReason, DisputeReason, Permission `short`) and which ones are migration-seeded vs. admin-managed. `GetByIdAsync<T,TKey>` gives compile-time key safety. Server-side queries; DB constraints for races. |
| `testing.md` | `tests/**` (`*.cs`, `*.ps1`, `*.sh`) | xUnit + FluentAssertions + Moq. Handler tests use `TestDbContext.Create()` + real repositories + `Builders` / `Hydrate`. `await act.Should().ThrowAsync<T>()` style, no `Assert.Throws`. **Namespace trap: never name a test namespace segment `Domain`** (it shadows `Craftsmen.Domain`). Behavior-based tests, outbox-row assertions, in-memory limits stated. |

### 9.3 Conventions enforced by tests (the safety net)

Prose rules tell Claude what to do; **contract tests make the build fail** when anyone, Claude or human, breaks a
convention. The rules name the protecting test, so Claude knows the convention is load-bearing.

- `tests/Craftsmen.Tests/Architecture/`: `CommandMarkerContractTests` (every command implements the transaction marker,
  no query does, the exemption list has no stale entries), `FileNameMatchesTypeContractTests`,
  `ClientGeneratedIdContractTests`, `SeededLookupContractTests`, `MigrationSnapshotContractTests`,
  `EnvironmentNameContractTests`, `HostStartupFailureContractTests`, `LoggingContractTests`,
  `SerilogConfigurationContractTests`.
- `tests/Craftsmen.Tests/Documentation/`: `OpenApiResponseContractTests`, `GeneratedOpenApiDocumentTests`, and
  feature-level contract tests such as `AnonymousDispatchContractTests` and `AnonymousDispatchOpenApiTests`.

---

## 10. Durable artifacts: the workflow's memory

| Artifact | Path / naming | Produced by | Notes |
|---|---|---|---|
| ADR | `docs/decisions/NNNN-short-slug.md` | `/design` | template `0000-template.md`; status proposed / accepted / superseded by NNNN / withdrawn; immutable in spirit |
| Implementation brief | `docs/briefs/<feature>-implementation-brief.md` | `/brief` | status line at the top updated as the feature moves on |
| Verification flow | `http/<feature>-flow.http` | `/verify` | shared env variables, manual tokens, `# Expected:` comments |
| Client guide | `docs/guides/frontend/<feature>-frontend-guide.md` + `.html` (name used in practice; the skill prefers `-client-integration-guide`, see §15) | `/complete` | HTML from `docs/_templates/feature-frontend-guide.template.html` |
| Testing guide | `docs/guides/testing/<feature>-flow-testing-guide.md` | `/complete` | refers to the `.http` file, doesn't copy it |
| Environment matrix | `docs/ENVIRONMENTS.md` | `/complete` when configuration changes | Development / Integration / Staging / Production, override conventions, provider runbooks |
| Handoff | `docs/handoffs/<feature-or-branch>-handoff.md` | `/handoff` | not created yet |
| Branch | `<type>/adr-<NNNN>-<JIRA>-<slug>` or `<type>/<JIRA>-<slug>` | `/implement` | never invent numbers; no fake ADRs for branch names |
| Commit | `<type>(<scope>): <imperative description>` | `/implement` | coherent units; local only |

Current volume: 40 ADR files (0001–0039, with one duplicated number), 26 briefs, 10 `.http` flows, 5 frontend-guide
pairs, 2 testing guides.

### 10.1 ADR conventions (`docs/decisions/README.md` + template)

- **Write one when** at least two are true: the wrong choice is expensive to reverse (schema, API contract, auth
  model, domain boundary); there were genuine alternatives; clients depend on the outcome; someone will later ask
  "why did we do it this way?". Skip it for bug fixes, single-file refactors and renames.
- **Template sections:** Status · Date · Driver · Context · Considered options (API shape, schema impact, domain
  impact, pros, cons) · Decision (why this one, why the others were weaker) · Consequences (enables, costs,
  migration/rollout, client compatibility, cache invalidation, observability, authorization) · Open questions.
- **Supersession:** write a new ADR (`accepted`), set the old one to `superseded by NNNN` with a one-line pointer,
  and never rewrite the old content.
- **Refinements seen in ADR 0039:** a *Revision note* (what an earlier version chose and why it was replaced) and
  *Relationships* (Implements / Changes / Uses other ADRs).

### 10.2 Brief conventions (seen in `create-job-saved-address-implementation-brief.md`)

- **Header:** Status (with the `/review` and `/verify` results) · Design authority (which approval, and why no new
  ADR) · Related ADRs · Jira · branch suggestion · "Do not invent an ADR number."
- **"Verified current state (date)" table:** Area → current reality, with file paths. The line that causes the bug is
  marked.
- **Steps:** "Step N — action", each with Purpose / Changes / Rules to preserve / Tests/proof / Completion signal. The
  remaining sections follow §6.2. A post-review addendum is appended instead of rewriting earlier sections.

### 10.3 `.http` conventions (`http/README.md`)

- A shared env file, `http/http-client.env.json`, defines `local-https` and `local-http` (base URLs plus **dev seed
  accounts**, non-secret fixtures). Requests use `{{clientApi}}`, `{{workerApi}}`, `{{adminApi}}`, `{{clientUser}}` and
  so on. No base URLs or credentials are written inside flow files.
- The same variables exist for VS Code REST Client in `.vscode/settings.json`, because the team uses several editors.
- Tokens are manual: run the login, paste `accessToken` into an `@token` variable (response-chaining syntax differs
  between editors). Tokens last about 10 hours.
- Real secrets go only in git-ignored private files (`http-client.private.env.json`, `http-client.env.json.user`,
  `.env`); see the committed `.example`.
- **A good flow header** (from `anonymous-dispatch-flow.http`):
  - ADR/Jira and a story summary.
  - "Covers (implementation brief §13, V1–V16)".
  - Prerequisites: which hosts to run, and env-var tweaks such as a 1-minute offer timeout.
  - Development provider behavior (SMS staged then suppressed; push to a log-only transport).
  - Seed data and IDs.
  - **Useful DB checks**: SQL queries with enum-value legends.

### 10.4 Client guide conventions (HTML template)

- Section order: Get started → Mental model → Flows → Admin → Reference (endpoints, enums, gotchas).
- House-style components (method badges by HTTP verb, actor chips, auth/permission chips, severity callouts).
  "Enums travel as STRINGS."
- Inline CSS only ("CSP blocks" external fonts/CSS/JS). Worked example: `active-job-tracking-frontend-guide.html`.
  There is always a Markdown twin.

---

## 11. Transferable principles

These are the ideas worth carrying into any project, whatever the stack:

1. **Ticket = intent, not specification.** Separate the business outcome from the suggested implementation; class names
   or routes in a ticket never skip design.
2. **Classify before designing:** repository state + process depth. Raise depth when complexity appears; never lower it
   silently.
3. **Ask little, ask well:** the smallest coherent set of blocking questions, each with why it matters, options and a
   recommendation. Never ask what the repository already answers.
4. **Approvals don't chain:** idea ≠ design ≠ ADR ≠ brief ≠ permission to implement.
5. **Plans must survive a fresh session and a human:** the "fresh-session test" for briefs.
6. **Minor vs. material deviation:** report and continue vs. stop and return to design. The same list of "material"
   categories appears in `CLAUDE.md`, the brief, `/implement` and the agents.
7. **Reconstruct expected work, then review:** missing work is a finding, even if every changed line is fine.
8. **Fixed vocabularies:** classifications, verdicts, severities, failure classes and lifecycle stages make output
   comparable between sessions and people.
9. **No frozen facts in prompts:** derive transition graphs and formulas from source, never save temporary tables back,
   avoid hard-coded counts and lists ("it drifts").
10. **Skills are method, not authority:** every skill carries a disclaimer and a reading order.
11. **Every file has stop conditions:** "return to the earliest stage capable of resolving the problem."
12. **Evidence over assertion:** tests pass ≠ correct; 200 ≠ pass; staged ≠ delivered; sequential ≠ concurrent;
    in-memory ≠ SQL Server; `BLOCKED` cannot hide a defect; complete ≠ deployed.
13. **One owner per verdict:** agents and skills contribute; the command decides.
14. **Context efficiency by design:** targeted reads, the brief as task index, one general reviewer plus one triggered
    specialist, no fan-out, fresh sessions between stages.
15. **Git safety:** local branches and commits are fine; never push, merge or rewrite history; never stash or reset the
    user's changes; never invent ADR or Jira numbers.
16. **Secrets never travel:** not in code, tests, logs, `.http` files, docs, handoffs or Claude configuration.
17. **Pre-production is not permission:** migrations, contracts and authorization are treated as production-grade.
18. **Belt and braces:** write the rule for Claude *and* a contract test for the build.
19. **Durable artifacts are the memory:** ADR, brief, code/tests, `.http`, guides, handoff. Chat is disposable.
20. **Stale instructions are worse than dead code:** an agent reads them as orders and writes the old pattern back (§14.3).

---

## 12. Playbook: bring this to another project

### 12.1 Copy, adapt, or only learn from

| Piece | Portability | What to do |
|---|---|---|
| The 8 lifecycle commands | **High** (pure process) | copy; replace project name, build/test commands, environments, hosts, stack terms (§12.3) |
| `craftsman-feature-workflow`, `craftsman-pr-review` | **High** | copy, rename, adjust paths |
| ADR README + template, docs layout, `.http` env pattern | **High** | copy and trim |
| `craftsman-migration-safety` | Medium-high | keep the principles; replace EF/SQL Server specifics with your ORM/DB |
| `craftsman-http-verification` | Medium | keep the method; replace the tool, hosts, environment and actors |
| `craftsman-client-integration-guide` | Medium | keep it if you have API consumers; change platforms/template |
| `cqrs-slice-implementer`, `handler-test-writer`, `feature-reviewer` | Medium | keep the pattern; replace the stack vocabulary |
| `craftsman-cqrs` and the rules `application-cqrs`, `domain`, `api`, `persistence`, `testing` | Low (stack-specific) | **rewrite from your own code**; keep the structure (layout, markers, errors, side effects, tests) |
| `integrations-notifications` rule | Low | write one only if you have providers with different failure semantics |
| `craftsman-job-state-machine`, `craftsman-matching`, `job-state-reviewer` | Domain-specific | don't copy; write equivalents for your 1–3 riskiest domain areas using the "derive from source" pattern |

### 12.2 Step by step

**Step 0 — Choose the depth.**
- Minimal kit (solo or small project): `CLAUDE.md`, a few rules, `/design`, `/brief`, `/review`, `/handoff`.
- Team kit: all 8 commands, the workflow and PR-review skills, one implementer, one test writer, one reviewer.
- Add verification and client-guide pieces when you have runtime environments and API consumers.

**Step 1 — Create the skeleton.**

```text
CLAUDE.md
.claude/
  commands/  design.md  brief.md  implement.md  review.md  pr-review.md  verify.md  complete.md  handoff.md
  skills/    <proj>-feature-workflow/SKILL.md   <proj>-pr-review/SKILL.md
             <proj>-<pattern>/SKILL.md          <proj>-migration-safety/SKILL.md
             <proj>-api-verification/SKILL.md   (domain specialists later)
  agents/    slice-implementer.md  test-writer.md  feature-reviewer.md   (domain reviewer later)
  rules/     api.md  application.md  domain.md  persistence.md  migrations.md  testing.md
docs/
  README.md  ENVIRONMENTS.md
  decisions/  README.md  0000-template.md
  briefs/  guides/frontend/  guides/testing/  handoffs/  _templates/
http/  README.md  http-client.env.json  http-client.private.env.json.example
```

**Step 2 — Write a compact `CLAUDE.md`** (template §13.1). Aim for under ~200 lines, and move details into rules.

**Step 3 — Mine conventions into path-scoped rules.** Let Claude read 3–5 representative files per layer and write
down only stable, checkable conventions. Name the tests that protect them. Avoid counts and inventories that drift.

**Step 4 — Port the commands** using the find-and-replace map (§12.3). Keep the boundaries, numbered steps, verdict
vocabulary, report templates, stop conditions and behavioral rules exactly as they are.

**Step 5 — Write the technical method skills** for your stack: the slice/pattern guide, migration safety, API
verification.

**Step 6 — Add agents only where they save context:** one implementer for a coherent slice, one test writer, one
general reviewer. Give reviewers no `Edit`/`Write`.

**Step 7 — Add contract tests** for the conventions you care about most (marker interfaces, file name = type name, ID
generation, API documentation metadata, seeded reference data, environment names, host startup failure).

**Step 8 — Pilot** on one bounded change, then on one architectural change. After each one, fix whatever confused
Claude: a rule for a convention, a skill section for a method, a stop condition for a decision boundary, or a test.

**Step 9 — Add domain specialists** for areas where mistakes are expensive: state machines, pricing, permissions,
billing, scheduling. Use the "reconstruct from source, never store the table" pattern.

**Step 10 — Maintain:** one vocabulary across files, no stale references, no frozen facts. §15 shows what drift
looks like; review the Claude files whenever you remove an API or rename a project.

### 12.3 Find-and-replace map for porting

| Craftsmen term | Replace with your… |
|---|---|
| "Craftsmen" | project name |
| `dotnet build`, `dotnet test`, `dotnet test --filter "FullyQualifiedName~…"` | build, test and focused-test commands |
| `dotnet ef migrations add <Name> --project src/Craftsmen.Infrastructure` | migration command |
| Development + SQL Server LocalDB | local environment + a real local database |
| ClientApi / WorkerApi / AdminApi | your hosts or actor surfaces |
| Rider-compatible `.http` | your API-flow format |
| `ICommand`, `TransactionBehaviour`, MediatR | your command/transaction mechanism |
| "`IApplicationDbContext` was deliberately deleted" | your own "never do this" architecture rules |
| domain events + `DomainEventsToOutboxInterceptor` | your durable side-effect mechanism (or a decision to add one) |
| `GlobalExceptionHandler`, ProblemDetails, `ProducesResponseType` | your error mapping and API-documentation mechanism |
| Job lifecycle, matching, Profession | your domain hotspots |
| "Integration is deployed; Staging/Production not provisioned" | your real environment status |
| P0/P1/P2/NIT, verdicts, failure classes, lifecycle stages | **keep unchanged** |

### 12.4 Rough mapping to other stacks (examples only; use what your project already has)

| Concern | .NET (Craftsmen) | Node / NestJS | Python / Django | Java / Spring |
|---|---|---|---|---|
| Build / test | `dotnet build` / `dotnet test` | `npm run build` / `npm test` | `pytest` | `./gradlew test` or `mvn verify` |
| Command/query split | MediatR `ICommand` / `IRequest` | `@nestjs/cqrs` or a service layer | service / use-case functions | application services |
| Transaction per command | `TransactionBehaviour` | interceptor / ORM transaction | `transaction.atomic` | `@Transactional` |
| Migrations | EF Core migrations | Prisma Migrate / TypeORM | Django migrations / Alembic | Flyway / Liquibase |
| Real-DB proof | SQL Server LocalDB | Docker Postgres / Testcontainers | Docker Postgres | Testcontainers |
| Runtime flows | Rider `.http` | `.http` / Hurl / Bruno | `.http` / Hurl | IntelliJ `.http` |
| Architecture contract tests | reflection / IL-scanning tests | dependency-cruiser, ts-morph checks | import-linter, pytest checks | ArchUnit |

### 12.5 How this relates to the generic plugins you have installed

Your user-level plugins (superpowers, pr-review-toolkit, code-review) provide generic process skills. Rough mapping:

| Craftsmen stage | Similar generic skill |
|---|---|
| `/design` | `superpowers:brainstorming` |
| `/brief` | `superpowers:writing-plans` |
| `/implement` | `superpowers:executing-plans`, `superpowers:subagent-driven-development` (+ `test-driven-development`) |
| `/review`, `/pr-review` | `superpowers:requesting-code-review`, `pr-review-toolkit:review-pr`, `code-review` |
| `/verify` | `superpowers:verification-before-completion` |
| `/complete` | `superpowers:finishing-a-development-branch` |
| bug root cause | `superpowers:systematic-debugging` |

- In a project with its own lifecycle (like Craftsmen), `CLAUDE.md` and the user's explicit commands take precedence
  over plugin skills. Start work with the project command (`/design …`) so the project's gates apply.
- In a project without its own workflow, the generic skills are a reasonable start. The Craftsmen commands show how to
  make them project-specific: real paths, real conventions, real verdicts.

---

## 13. Templates

### 13.1 `CLAUDE.md` skeleton

````markdown
# CLAUDE.md

Always-on guidance for Claude Code in <Project>. Keep it compact. Detailed conventions live in path-scoped
files under `.claude/rules/`; procedures live in skills and commands.

## Project
<stack, main projects/modules, environments; which file is authoritative for environment behavior>

## Source of truth
1. Explicit current requirement and user-approved decisions for the active task.
2. Accepted, non-superseded ADRs in `docs/decisions/`.
3. Current code, tests and migrations.
4. The approved implementation brief for the active feature.
5. `CLAUDE.md` and applicable `.claude/rules/`.
6. Project skills.
7. Similar existing code.
8. Generic framework knowledge.
A brief cannot override an accepted ADR. If an ADR conflicts with code, surface the conflict.

## Feature discovery before design
Treat ticket text as intent. Classify: NEW, PARTIALLY IMPLEMENTED, ALREADY IMPLEMENTED,
PREREQUISITE MISSING, CONFLICTS WITH EXISTING DESIGN, AMBIGUOUS / INCOMPLETE.
Process depth: SPIKE, BOUNDED, ARCHITECTURAL. Hidden complexity may raise depth; never lower it silently.

## Shared understanding and approval gates
Summarize outcome, constraints, success criteria, findings, assumptions. Ask the smallest coherent set of
blocking questions with recommended answers. Implementation starts only after explicit approval.
Lifecycle: /design → ADR/design → /brief → brief → implementation (Claude or human) → /review → PR review → /verify → /complete

## Implementation autonomy
Minor deviation (moved file, omitted DI file): report and continue.
Stop and ask before a new decision about architecture, schema semantics, public API, authorization,
transaction boundaries or externally observable behavior.

## Build and test
```bash
<build>   <test>   <focused test>   <migration add>   <run each host>
```

## Universal engineering rules
- <layer rule, e.g. "Application has no ORM dependency">
- <command/query convention>
- <where business rules live>
- <durable side effects mechanism>
- Propagate cancellation; typed errors; explicit and tested authorization/ownership.
- No N+1 / client-side evaluation. Migrations need data-safety and rollback review.
- Structured logging templates only. Never put secrets in source, docs, logs, tests or Claude config.

## API contract policy
<pre-production: breaking changes allowed if documented and synced; after productization: additive-only>

## Git safety
Local branches/commits allowed. Never push, merge, rewrite shared history or open/complete a PR unless asked.
Branch: <type>/adr-<NNNN>-<TICKET>-<slug>. Conventional Commits.

## Reviews and incident analysis
Findings: severity, location, reason, concrete fix. Bugs: root cause, blast radius, prevention.

## Context efficiency
Durable state lives in ADRs, briefs, code/tests, API flows, guides and handoffs. Fresh sessions between stages.
````

### 13.2 Command skeleton (`.claude/commands/<stage>.md`)

````markdown
---
description: <One sentence: what this stage does and what it must not do. E.g. "Read-only pre-PR review … No code changes.">
argument-hint: <ticket, ADR path or feature slug>
---

You are running the **<Project> <stage>** stage.

Input / feature context:

$ARGUMENTS

Read the root `CLAUDE.md` first. Follow its source-of-truth hierarchy, approval gates, Git safety and applicable
`.claude/rules/`. Use the `<project>-<skill>` skill. (optional)

---

# 0. Boundaries
Allowed writes:
- <exact paths>
Do not:
- <forbidden actions: production code, tests, migrations, push, merge, …>

# 1. Locate the approved contract
<which artifacts to read; stop conditions if they are missing or contradict each other>

# 2..N. Steps
<numbered, each short and checkable>

# Self-review
<questions to answer before finishing>

# Verdict
Use exactly one: `<STAGE> PASSED` / `<STAGE> FAILED` / `<STAGE> BLOCKED`

# Final report
## <Report title>
### Verdict
### Contract (ADR / brief / branch)
### Results
### Next step

# Context-efficiency rules
- Start from the brief/diff; read only what this stage needs; no repository-wide scans; no agent fan-out.

# Behavioral rules
- <5–8 one-line rules, e.g. "Never approve solely because tests are green.">
````

### 13.3 Skill skeleton (`.claude/skills/<project>-<topic>/SKILL.md`)

```markdown
---
name: <project>-<topic>
description: |
  <Project>-specific guidance for <task>. Use when work touches <concrete trigger words: types, folders,
  concepts>. This skill is operational guidance, not the source of truth for <X>: derive <X> from
  <files/ADRs/tests> first.
---

# <Project> <topic> guide

> **Key rule:** <the one thing Claude must never get wrong>

## 1. Source-of-truth order
1. root `CLAUDE.md`  2. approved ADR/brief  3. <current source files>  4. <tests>  5. applicable rules
Do not infer the current model from this skill, old briefs or chat history.

## 2..N. Method
<how to reconstruct the current model, how to change it safely, what to check>

## Checklist
- [ ] …

## Severity guidance (when used in reviews)
P0 / P1 / P2 examples specific to this area.

## Output contribution
Report findings in the parent command's format and end with one sentence:
"<area> behavior matches / does not match the approved design." The parent owns the verdict.

## Stop conditions
Return to /design when <list of decisions this skill must not make>.
Do not hide <a product decision> inside <a code location>.
```

### 13.4 Agent skeleton (`.claude/agents/<role>.md`)

```markdown
---
name: <role>
description: |
  Focused <read-only?> <Project> <role>. Use during <commands> when <trigger>. Must not <decisions it may
  never make>.
tools: Read, Grep, Glob, Bash          # add Edit, Write only for implementer / test-writer agents
---

You are a **<role> for <Project>**. You do not <redesign / edit code / invent behavior>.

# Mission
<one paragraph>

# 1. Read authoritative context first
`CLAUDE.md`, approved brief, source ADR, applicable rules, `<skill>`, the closest current example.

# 2..N. Method
…

# Severity and finding format (reviewers)
[P1] Title / Location / Problem / Impact / Required fix / Evidence

# Return format
## <sections>
## Verdict — exactly one sentence. The parent command owns the overall verdict.

# Discipline
<read-only, or scope limits>. Do not spawn further subagents.

# Stop conditions
Report a design conflict instead of assuming when <…>.
```

### 13.5 Rule skeleton (`.claude/rules/<layer>.md`)

```markdown
---
paths:
  - "src/<Project>.<Layer>/**/*.<ext>"
---

# <Layer> rules

Short, stable, checkable conventions only. For each one, say why and name the test that protects it.

- <convention> (protected by `<ContractTestName>`)
- <"never do X" with the reason>
- <the closest current exemplar to copy: `<TypeName>`>
```

---

## 14. Lessons learned from this repository

### 14.1 The v1 → v2 rebuild (commit `99225b2`, 30 files, +14,371 / −834 lines)

| | v1 | v2 |
|---|---|---|
| `CLAUDE.md` | 344 lines, the full architecture handbook | 190 lines + 7 path-scoped rules |
| Commands | `/design` only | 8 lifecycle commands |
| Skills | `craftsman-cqrs`, `craftsman-job-state-machine`, `craftsman-matching`, `feature-frontend-guide` | 8 skills (workflow, PR review, HTTP verification, migration safety and client guide added; frontend-guide replaced) |
| Agents | `cqrs-scaffolder` (proactive, everything in one pass), `handler-test-writer`, `job-state-reviewer` | `cqrs-slice-implementer` (brief-driven, stops on decisions), `feature-reviewer` added, the other two rewritten |

Why it matters:
- "Always loaded" space is expensive.
- "Proactive" generators skip design.
- Prompts that contain hard facts (".NET 8", tool names from another environment) silently rot.

### 14.2 A green suite can hide data loss (commit `e7a17854`)

- **What happened:** the ADR 0032 baseline was regenerated from the model snapshot. The snapshot reproduces `HasData`
  only, so 18 lookup rows seeded with `InsertData` (SupportTopic, CancellationReason, DisputeReason) disappeared.
- **Why nothing failed:** the schema was correct, the build was green and all 919 tests passed, because the suite runs
  on an in-memory context that never applies a migration.
- **How it was found:** by applying the baseline to an empty LocalDB and counting rows.
- **Impact on a fresh database:** cancel and dispute flows returned 404, and a settlement ticket that decides a worker's
  payout was skipped silently (it was resolved by label and only logged a warning).
- **Fix:** restore the rows with `InsertData`, **not** `HasData`. These rows are admin-mutable, and `HasData` would
  reconcile admin edits back to the seeded literals. "The obvious-looking fix is the wrong one."
- **Guardrail:** `SeededLookupContractTests` reads the migrations' own insert operations, so it runs in-memory but
  asserts what a fresh database really contains. It was negative-tested.
- **Lessons:** relational proof for persistence changes, contract tests for invariants, and a rule
  (`migrations.md`) so Claude knows.

### 14.3 Stale instruction files are worse than dead code (commit `ca6ec2ff`)

- **What happened:** a cleanup found that every agent and skill file under `.claude/` described an architecture the
  code no longer had.
- **What was stale:**
  - Wrong project paths (pre-rename names).
  - Deleted APIs presented as the pattern: `IApplicationDbContext`, `Guard.Against…`, `CommonException`/`AppErrors`.
  - A removed `Profession` concept.
  - A query exemplar that re-introduced page-size clamping, which ADR 0020 had removed.
- **Quote:** "These are worse than dead code — an agent reads them as instructions and writes the stale pattern back in."
- **Lessons:**
  - Treat `.claude/` as code; update it in the same change that removes an API.
  - Prefer "read the closest current slice" over embedded examples.
  - Grep the Claude files for every type you delete.

### 14.4 Environment traps (from personal auto-memory)

- **Design-time DB fallback.** The EF design-time factory (`ApplicationDbContextFactory`) falls back to a **shared remote
  development database** when `ConnectionStrings__DefaultConnection` is not set. During one `/implement`, migration
  apply/rollback checks hit that shared database by accident, including a destructive migration.
  Rule: before any `dotnet ef database …`, set the connection env var to LocalDB in the same command and confirm the
  target. In new projects, make design-time tooling default to local, or fail closed.
- **Invisible host-level overrides.** On Integration, an environment variable in the IIS site's `web.config` silently
  overrode appsettings (an old provider key) and survived every deploy. Rule: when a configuration change "doesn't take
  effect", check host-level environment variables first, and ask only for names or masked values.

### 14.5 Other technical truths captured as rules

- UUID v7 does not give SQL Server clustered-index locality (`uniqueidentifier` sort order).
- EF in-memory tests prove nothing about migrations, FKs, unique constraints, SQL translation or locking.
- A handler pre-check is a friendly message, not concurrency control; the DB constraint is the guarantee.
- Transport ports may legitimately have different failure contracts (push non-blocking, email send-or-throw, SMS
  multi-outcome); "simplifying" them breaks retries.

### 14.6 Gates catch expensive mistakes

ADR 0039's first version was accepted and implemented (kept in stash `v3`, never merged). It was then rejected
because the client app already calls `POST /api/Job` followed by `/match`. The ADR was rewritten with a revision note,
and the earlier brief was marked obsolete. Lessons:
- During `/design`, check how consumers already call the API.
- Record a revision note instead of quietly replacing a decision.
- Keep unmerged experiments out of the reference path.

---

## 15. Known gaps and drift in the current setup

Worth fixing in Craftsmen, and worth avoiding in new projects:

| # | Where | Observation | Suggested fix |
|---|---|---|---|
| 1 | `craftsman-feature-workflow` §15 | says "Future specialist skills may cover migrations, HTTP verification, or PR review"; those skills already exist | list the existing skills |
| 2 | status vocabulary | the skill's status model uses `COMPLETE` and lacks `VERIFICATION FAILED` / `BLOCKED`; `/handoff` uses `FEATURE COMPLETE` and includes both | keep one list and reference it everywhere |
| 3 | `docs/README.md` | still points to the deleted `feature-frontend-guide` skill | point to `/complete` + `craftsman-client-integration-guide` |
| 4 | guide naming | the skill prefers `<feature>-client-integration-guide.*`, but all 5 existing guides (including the newest, ADR 0039) use `<feature>-frontend-guide.*` | pick one convention |
| 5 | `craftsman-http-verification` §4 | example `@clientBaseUrl = http://localhost:5001`; the repo uses `{{clientApi}}` from `http-client.env.json` (local ports 5213/5212/5214 or 7289/7288/7290), and `http/README.md` says not to add `@clientApi = …` lines | replace the example with the repo convention |
| 6 | ADR template | always asks for "Cache invalidation: which Redis keys" and "Mobile BC impact", while `/design` says not to mention Redis or mobile mechanically | mark those lines "if applicable" |
| 7 | ADR numbering | two ADRs share `0011` (`0011-domain-error-catalog-placement.md`, `0011-openapi-contract-conventions.md`); the README says numbers are never reused | renumber one or document the exception |
| 8 | `handler-test-writer` | no command names it | mention it in `/implement` (e.g. "for a large test matrix") |
| 9 | `.ai/mcp/mcp.json` | empty file (0 bytes) | remove it or fill it |
| 10 | project settings | no `.claude/settings.json`, so no permission allow-list and no hooks; read-only stages are read-only by instruction only, and reviewer agents keep `Bash` (needed for git/build, but able to write) | consider an allow-list for safe read-only commands; remember `Bash` can write |
| 11 | command frontmatter | `description` only | add `argument-hint` (e.g. `<Jira key, ADR path or feature slug>`) |
| 12 | size | commands, skills and agents are 10–21 KB each, and one stage may load several | consider moving long checklists into separate reference files inside the skill folder |

---

## Appendix A: file inventory

| File | Lines | Bytes | Frontmatter |
|---|---:|---:|---|
| `CLAUDE.md` | 190 | 8,401 | — |
| `.claude/commands/design.md` | 552 | 17,336 | description |
| `.claude/commands/brief.md` | 685 | 17,826 | description |
| `.claude/commands/implement.md` | 544 | 16,066 | description |
| `.claude/commands/review.md` | 651 | 17,483 | description |
| `.claude/commands/pr-review.md` | 831 | 20,753 | description |
| `.claude/commands/verify.md` | 706 | 15,302 | description |
| `.claude/commands/complete.md` | 728 | 16,629 | description |
| `.claude/commands/handoff.md` | 558 | 10,731 | description |
| `.claude/skills/craftsman-feature-workflow/SKILL.md` | 802 | 16,971 | name, description |
| `.claude/skills/craftsman-cqrs/SKILL.md` | 587 | 15,995 | name, description |
| `.claude/skills/craftsman-http-verification/SKILL.md` | 804 | 19,117 | name, description |
| `.claude/skills/craftsman-migration-safety/SKILL.md` | 866 | 19,915 | name, description |
| `.claude/skills/craftsman-pr-review/SKILL.md` | 807 | 17,023 | name, description |
| `.claude/skills/craftsman-client-integration-guide/SKILL.md` | 752 | 19,328 | name, description |
| `.claude/skills/craftsman-job-state-machine/SKILL.md` | 492 | 14,158 | name, description |
| `.claude/skills/craftsman-matching/SKILL.md` | 607 | 17,515 | name, description |
| `.claude/agents/cqrs-slice-implementer.md` | 648 | 14,054 | name, description, tools (incl. Edit, Write) |
| `.claude/agents/handler-test-writer.md` | 879 | 18,832 | name, description, tools (incl. Edit, Write) |
| `.claude/agents/feature-reviewer.md` | 723 | 15,624 | name, description, tools (read-only + Bash) |
| `.claude/agents/job-state-reviewer.md` | 627 | 14,307 | name, description, tools (read-only + Bash) |
| `.claude/rules/api.md` | 76 | 2,799 | paths |
| `.claude/rules/application-cqrs.md` | 108 | 4,280 | paths |
| `.claude/rules/domain.md` | 83 | 4,298 | paths |
| `.claude/rules/integrations-notifications.md` | 93 | 4,325 | paths |
| `.claude/rules/migrations.md` | 41 | 1,818 | paths |
| `.claude/rules/persistence.md` | 79 | 3,432 | paths |
| `.claude/rules/testing.md` | 64 | 2,193 | paths |
| **Total** | **14,583** | **366,511** | |

Related, outside `.claude/`: `docs/decisions/README.md`, `docs/decisions/0000-template.md`, `docs/README.md`,
`docs/ENVIRONMENTS.md`, `docs/_templates/feature-frontend-guide.template.html`, `http/README.md`,
`http/http-client.env.json`, `http/http-client.private.env.json.example`.

User-level (not in the repository): plugins superpowers, pr-review-toolkit, code-review, csharp-lsp, supabase; personal
auto-memory with three entries (reply separator, EF design-time DB trap, Integration `web.config` overrides).

## Appendix B: glossary

| Term | Meaning here |
|---|---|
| **ADR** | Architecture Decision Record: a short, numbered, immutable-in-spirit record of a decision and why it was made |
| **Brief** | implementation brief: the ordered, testable execution plan for one feature, usable by Claude or a human |
| **Bounded / Architectural / Spike** | process depths: small change to an existing flow / new boundary or contract / research only |
| **Slice** | one command or query with its own request, handler, validator and response files |
| **`ICommand` marker** | interface that puts a command inside `TransactionBehaviour` (one transaction per command) |
| **Aggregate** | a domain entity that owns its invariants and state changes (e.g. `Job`) |
| **Outbox** | table where domain events are stored in the same transaction as the state change, then dispatched later |
| **Owner-scoped 404** | a non-owner gets "not found" (not 403), so the API doesn't reveal that the resource exists |
| **ProblemDetails** | the standard JSON error body; mapped centrally by `GlobalExceptionHandler` |
| **LocalDB** | SQL Server LocalDB, the local relational database used as real-DB proof |
| **Development / Integration** | local environment / the only deployed environment today (Staging and Production not provisioned) |
| **`.http` flow** | a runnable request file that tells a feature's story and doubles as a regression and onboarding artifact |
| **Contract test** | a test that enforces a convention (e.g. every command implements the marker) instead of a behavior |
| **Specialist skill/agent** | guidance for one high-risk domain area (Job lifecycle, matching) that derives its model from source |
| **Handoff** | a short, truthful state transfer with exactly one next action |
| **P0 / P1 / P2 / NIT** | finding severities: blocker / must fix / should fix / optional |
