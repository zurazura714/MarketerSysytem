# MarketerSystem × Claude Code — Feature Workflow Design

> Status: **APPROVED 2026-11-05 — implemented 2026-11-05; amended 2026-11-05 (see §8)** · Date: 2026-11-05 · Branch: `DockerTester`
> Source pattern: the Craftsmen setup copied into `docs/Mine/.claude/` and documented in
> `docs/Mine/craftsmen-claude-workflow-knowledge-transfer.md` (+ `craftsmen-claude-feature-workflow-quick-guide.md`).

## 1. Intent

The user uses a gated Claude Code feature workflow at work (Craftsmen) and likes it:
**/design → /brief → /implement → /review → /verify → /complete**, plus `/handoff`. They want that same way of
working in **this** repository, adapted to MarketerSystem's architecture and domain:

1. **Real, runnable files** in the repo-root `.claude/` folder (commands, skills, agents, path-scoped rules), plus a
   short workflow section in the root `CLAUDE.md`.
2. **A rewritten study guide**, `docs/Mine/Project-Claude-workflow-knowledge-transfer.md`, which today is a verbatim copy
   of the Craftsmen guide. It must document the MarketerSystem setup the way the Craftsmen guide documents its own:
   same depth, same section structure and accurate to the files created in (1).

Why: the user wants to build upcoming MarketerSystem features (the Month 2–4 roadmap and the open defects in
`CLAUDE-project.md` §6) through a disciplined, artifact-driven AI workflow, and wants a guide they can study and reuse.

## 2. Decisions the user made (verbatim intent)

| # | Decision |
|---|---|
| U1 | Create the **real `.claude/` files**, and the guide documents them. A guide that only exists on paper was rejected. |
| U2 | **Claude writes the code** in `/implement`, and **the user reviews it**. `/design` and `/brief` are always required first. |
| U3 | **No superpowers merging.** The Craftsmen setup is self-contained, and this one must be too. The project commands own the lifecycle in this repo. |
| U4 | **Docker learning stays exactly as it is.** `CLAUDE-docker-learning-v2.md`, its standing rule ("they draft, Claude reviews") and the Docker knowledge files are out of scope and must not be routed through this workflow. |
| U5 | Modify **`docs/Mine/Project-Claude-workflow-knowledge-transfer.md`** specifically. |
| U6 | A **global "start any new project from scratch with AI" guide** comes **later** and is a separate request. It is not part of this work. |
| U7 | **Plugin precedence is soft** (option A). `CLAUDE.md` states that the project commands own the feature lifecycle, and every command's "Do not" list forbids invoking superpowers / pr-review-toolkit / code-review skills. There is **no** project `settings.json` that disables plugins, so superpowers stays available in this repo for anything outside the feature workflow (Docker learning, specs like this one). |
| U8 | **The Docker exemption lasts while the user is learning Docker.** After that, *all* work goes through the workflow, including container and Azure work. The user's planned sequence: finish Docker learning → **backfill decision records (ADRs) for the existing code** → then start new features with `/design` → `/brief` as in `craftsmen-claude-feature-workflow-quick-guide.md`. |

## 3. Goals, non-goals, anti-goals

**Goals**
- Keep the workflow mechanics the user likes, close to unchanged: stage-owning commands, strict allowed-writes per
  stage, exact verdict vocabulary, approval gates, minor-vs-material deviation handling, the source-of-truth hierarchy,
  read-only reviews, separating `.http` runtime verification from tests, repository artifacts as memory, and fresh
  sessions per stage.
- Replace every Craftsmen-specific concept with the MarketerSystem equivalent (see §5). No dangling references to
  CQRS, handlers, Job lifecycle, matching, outbox, ClientApi/WorkerApi/AdminApi, Jira, Rider-only or iOS/Android.
- Encode the MarketerSystem knowledge that matters: layer rules from `CLAUDE.md`, the payout and recruitment-chain
  rules from `CLAUDE-project.md` §2, the deterministic-seed and migration traps, and the testing strategy (InMemory +
  real repos, plus Moq only for the `ServiceBase` contract).

**Non-goals**
- Fixing the open defects in `CLAUDE-project.md` §6. They become good first features *for* the workflow, later.
- Editing the Craftsmen reference material (`docs/Mine/.claude/`, `craftsmen-*.md`, `docs/Mine/README.md`). It is left untouched.
- Any production-code, test, migration or Docker change.
- The global new-project guide (U6).

**Anti-goals (failure even if it "works")**
- Superpowers skills competing with or being invoked inside the project commands (U3).
- The workflow hijacking Docker learning sessions (U4).
- Leftover Craftsmen domain vocabulary that makes a command give wrong instructions in this repo.
- Bloating the always-loaded `CLAUDE.md`. Workflow detail belongs in commands, skills and rules, not in `CLAUDE.md`.
- A guide that describes files or behaviors that do not exist in `.claude/`.

## 4. Constraints

- **House facts to respect:**
  - the 8-project layout and dependency direction
  - both spellings of `MarketerSysytem` / `MarketerSystem` (don't "fix" either)
  - Mapster, not AutoMapper
  - Shouldly, not FluentAssertions
  - xUnit v3 (`TestContext.Current.CancellationToken` for direct `SaveChangesAsync` calls)
  - file-scoped namespaces and primary constructors
  - `IQueryable` never reaches controllers
  - exceptions map to status codes via `GlobalExceptionHandler`
  - `Migrate()` at startup is dev-only
  - seeds must be deterministic
  - build/test commands as in `CLAUDE.md`
- **Git:**
  - Claude may make **local commits**, and never pushes or merges unless explicitly asked.
  - Commit messages end with the attribution line from the session's system reminder.
  - The current branch is `DockerTester`.
- **Path-scoped rules** use `paths:` globs in front-matter; agents use `tools:` to limit capability (reviewers get no
  `Edit`/`Write`).
- The Craftsmen files remain discoverable under `docs/Mine/.claude/`. Claude Code surfaces their skills only when
  working on files under `docs/Mine/`, which is acceptable. New skill names use a distinct `marketer-` prefix so the
  two sets never collide.

## 5. The design

### 5.1 Concept mapping (Craftsmen → MarketerSystem)

| Craftsmen | MarketerSystem |
|---|---|
| CQRS command/query/handler/validator slice in `Craftsmen.Application` | **Service slice**: entity/DTO → repository interface (Abstractions) → repository (Repository) → service interface + service (Service) → Mapster profile + thin controller (Web) → DI registration in `Program.cs` → tests |
| Job state machine, matching/ranking | **Payout engine and recruitment chain**: `BonusPercentages`, `GenerationChain`, `BonusPaymentService.GenerateBonusPaymentsForPeriodAsync`, `UsedForPayment`, `Sell` price snapshot |
| Outbox / integrations / notifications | Not applicable yet (Month 3). A one-line note says a future rule gets added then |
| 3 APIs (Client/Worker/Admin) | One API, `MarketerSysytem.Web` |
| Web/iOS/Android client integration guide (MD + HTML) | **API & project docs sync**: `README.md`, `CLAUDE-project.md` (§3 API catalog, §6 defect list → "Fixed"), `CLAUDE.md`, the OpenAPI shape |
| Jira ticket | Free-text feature request, or a defect ID from `CLAUDE-project.md` §6 (e.g. "Review #2") |
| Rider `.http` | `.http` files runnable in Rider **or** VS Code REST Client / VS 2022 |
| Second-developer "human implements" path | **Dropped** (U2). Its replacement is the *user as reviewer* (§5.4) |
| `docs/decisions` ADRs, `docs/briefs`, `docs/handoffs`, `http/` | Same folders, created on first use at repo root: `docs/decisions/` (+ README with ADR conventions and template), `docs/briefs/`, `docs/handoffs/`, `http/` |

### 5.2 Files to create

```
CLAUDE.md                          (edit: add a short "Feature workflow" section, see 5.5)
.claude/
├── commands/   design.md  brief.md  implement.md  review.md  pr-review.md  verify.md  complete.md  handoff.md
├── skills/
│   ├── marketer-feature-workflow/SKILL.md    lifecycle coordinator (stage, next command, artifacts, status model)
│   ├── marketer-service-slice/SKILL.md       how to add/change a slice across the 8 projects (replaces craftsman-cqrs)
│   ├── marketer-payout-rules/SKILL.md        payout/chain specialist (replaces job-state-machine + matching)
│   ├── marketer-migration-safety/SKILL.md    EF/SQL Server migrations + deterministic-seed/precision traps
│   ├── marketer-http-verification/SKILL.md   .http flows against Development + LocalDB
│   └── marketer-pr-review/SKILL.md           whole-branch pre-merge review
├── agents/
│   ├── service-slice-implementer.md          implements one approved slice (Edit/Write)
│   ├── service-test-writer.md                risk-derived tests, InMemory + real repos (Edit/Write)
│   ├── feature-reviewer.md                   general read-only multi-layer reviewer
│   └── payout-rules-reviewer.md              read-only specialist for payout/chain changes
└── rules/      (paths: globs)
    ├── domain.md        MarketerSystem.Domain/**
    ├── services.md      MarketerSystem.Service/**, MarketerSystem.Abstractions/**
    ├── persistence.md   MarketerSystem.Data/Context/**, MarketerSystem.Repository/**
    ├── migrations.md    MarketerSystem.Data/Migrations/**
    ├── api.md           MarketerSysytem.Web/**, MarketerSystem.Common/**
    └── testing.md       MarketerSystem.Tests/**
docs/decisions/README.md           ADR conventions + template (folder created now so /design has a target)
docs/Mine/Project-Claude-workflow-knowledge-transfer.md   (rewrite)
```

Each Craftsmen file is the **structural template** for its MarketerSystem counterpart. The builder reads the
Craftsmen file, keeps its anatomy (front-matter, `# 0. Boundaries` with allowed writes and a "Do not" list,
numbered steps, self-review, report template, verdict) and rewrites the content for MarketerSystem. Rules files are
written from `CLAUDE.md`, `CLAUDE-project.md` and the actual code, not translated line by line.

### 5.3 Command-by-command changes vs. Craftsmen

- **`/design`**: unchanged mechanics: repository-state classification (NEW … AMBIGUOUS), depth (SPIKE / BOUNDED /
  ARCHITECTURAL), grouped questions with recommendations, verdicts (DISCOVERY STOP · SPIKE READY/COMPLETE · BOUNDED
  DESIGN APPROVED · ADR READY FOR USER REVIEW). It inspects MarketerSystem layers (§5.1) and
  `CLAUDE-project.md`. It **must not invoke superpowers skills.**
- **`/design` — retroactive ADR mode** (supports U8): when the request is "record the decision behind existing
  code X", `/design` classifies it as `ALREADY IMPLEMENTED`, reconstructs the decision from code, tests and git
  history, and after approval writes an ADR with status **`Accepted (retroactive)`**. It records what was decided, the
  evidence (files and commits), the alternatives visible in history (e.g. Refactor 2's before/after) and known
  consequences (link the `CLAUDE-project.md` §6 defects). No brief, no code. `docs/decisions/README.md` documents this
  status, and the guide gets a short "Backfilling decisions for existing code" walkthrough with a suggested first
  list (e.g. IQueryable repositories, Unit of Work on the DbContext, the GenerationChain format, the payout algorithm and
  its atomic commit, deterministic seeds, Mapster over AutoMapper). The ADRs themselves are **not** written in this
  build; the user does that later.
- **`/brief`**: unchanged contract sections. Additionally, the brief groups its ordered steps into **review
  phases**, small reviewable chunks of usually 1–3 steps. Each phase names what the user should check.
- **`/implement`** (always Claude, U2): executes one phase at a time and makes one local commit per phase. It then
  **stops and presents a phase summary for the user's review**: what changed, files, tests run, deviations and where
  to look. It continues only on the user's go-ahead. A "run all phases" instruction from the user lets it continue
  without stopping. Minor-vs-material deviation blocks are kept. It may delegate a slice to
  `service-slice-implementer`, and tests to `service-test-writer`.
- **`/review`**: Claude's read-only pass (optionally `feature-reviewer`, plus `payout-rules-reviewer` only when payout or
  chain code is touched). It outputs findings in P0/P1/P2/NIT format, Claude's **recommended** verdict and a **review
  packet** for the user: change map, the 3–5 places most worth human eyes, risky assumptions, and what is and isn't
  tested. **The user's verdict is the binding one.** The workflow only proceeds to `/verify` when the user approves.
- **`/pr-review`**: kept as the **whole-branch, pre-merge-to-`master`** review (completeness, unrelated scope,
  migration risk, security and contract compatibility), using `marketer-pr-review`. Same user-has-final-say rule.
- **`/verify`**: unchanged verdicts and failure classification. It creates or updates `http/<feature>-flow.http` and
  runs it against `dotnet run --project MarketerSysytem.Web` (Development, LocalDB). It checks the HTTP result
  **and** the database state (e.g. `UsedForPayment` flags and BonusPayment rows), via the API or `sqlcmd` against LocalDB.
- **`/complete`**: documentation only. It syncs the `README.md`, the `CLAUDE-project.md` API catalog, business rules
  and the defect list (moving fixed items to "Fixed"), `CLAUDE.md` facts (e.g. test count), and the brief's Status line.
  Verdicts are FEATURE COMPLETE / COMPLETION BLOCKED.
- **`/handoff`**: unchanged. It writes `docs/handoffs/<feature>-handoff.md` with exactly one next action.

### 5.4 Gates (MarketerSystem version)

| Gate | Condition |
|---|---|
| Design approval | the user explicitly approves the compact design decision ("I like it" ≠ approved) |
| ADR review | an ADR is written only after approval, and only for ARCHITECTURAL depth |
| Brief approval | `BRIEF READY FOR USER REVIEW` → the user approves |
| Phase gate (new) | each `/implement` phase stops for the user's review unless they said "run all phases" |
| Review → verify | no open P0/P1/P2, **and** the user's APPROVE |
| Verify → complete | review approved **and** `VERIFICATION PASSED` |

### 5.5 `CLAUDE.md` addition (≈15–25 lines, no more)

A "Feature workflow" section containing:
- the stage list, and that the commands live in `.claude/commands/`
- the source-of-truth order: explicit user decision → accepted ADRs → code/tests/migrations → approved brief →
  `CLAUDE.md` + rules → `marketer-*` skills → similar code → general knowledge
- **plugin precedence**: in this repo the project commands own the feature lifecycle, and superpowers / pr-review-toolkit
  / code-review skills are not used inside them
- **the Docker exemption**: *while Docker learning is in progress*, Docker work follows its own standing rule and never
  goes through this workflow. When the user declares Docker learning finished, container and Azure work joins the workflow
- the artifact folders.

### 5.6 The rewritten guide

`docs/Mine/Project-Claude-workflow-knowledge-transfer.md` keeps the Craftsmen guide's section skeleton (TL;DR,
cheat sheet, building blocks, source-of-truth model, lifecycle, commands, skills, agents, CLAUDE.md + rules, durable
artifacts, transferable principles, templates). Its content changes as follows:
- Everything describes the files actually created in §5.2, with real paths. Its header states the commit it was
  written against.
- "Real examples in this repository" uses **illustrative** walkthroughs based on real defects (e.g. Review #2, the
  concurrent payout double-pay, as a BOUNDED fix; Month-3 messaging as ARCHITECTURAL). They are clearly labeled as
  examples, not completed history.
- The Craftsmen §12 "Playbook: bring this to another project" section is replaced by a short stub pointing to the
  future global guide (U6).
- A new section, **"Craftsmen → MarketerSystem: what changed and why"**, uses the §5.1 table. It's useful for the
  user's own understanding.
- The section on plugins states the no-merge decision (U3).

## 6. Left to the builder

- Exact wording and length of each file. The aim is to be about as thorough as the Craftsmen equivalent, but no padding:
  MarketerSystem is smaller, so most files should be shorter.
- The specific checklists inside rules and skills, derived from the real code.
- The ADR template content (adapt the Craftsmen guide §10.1 conventions).
- Whether `/pr-review` and `feature-reviewer` share wording or cross-reference.

## 7. Calls made by Claude (not user-decided; flag on review)

- C1: the `marketer-` prefix for skills, and the agent names in §5.2.
- C2: `/implement` stops after each review phase, with one local commit per phase (§5.3). *(Amended §8: commit only on the user's "go".)*
- C3: `/review` adds a "review packet", and the user's verdict is binding (§5.3/§5.4).
- C4: keep `/pr-review` as the pre-merge-to-`master` review, even though the user works alone.
- C5: `/complete` targets README / `CLAUDE-project.md` / `CLAUDE.md` instead of client guides.
- C6: `docs/decisions/`, `docs/briefs/`, `docs/handoffs/` and `http/` at repo root; only `docs/decisions/README.md` is created now.
- C7: the Craftsmen reference files are left untouched, and the docs/Mine README is not rewritten.
- C8: the work goes on the current `DockerTester` branch, as local commits only.
- C9: **one branch per feature.** `/implement` creates `feature/<slug>` (or `fix/<slug>`) from `master` unless the brief
  names another base. `/pr-review` diffs `master...HEAD`, and `/handoff` records the branch.
- C10: **binding user decisions are stored in the brief.** The brief carries a `Status` line and a **phase checklist**
  (`[ ] Phase 1 — user reviewed`, …). `/implement` ticks the box only after the user's go-ahead and records "run all
  phases" there when given. `/review` appends a dated **Review log** entry with Claude's recommendation and the
  user's verdict, which is its only allowed write. `/verify` and `/complete` check their gates against the brief.
- C11: the existing `docs/superpowers/specs/*` documents count as **accepted design records** (ADR-equivalent).
  `docs/decisions/README.md` lists them, and new decisions go in `docs/decisions/`. Nothing gets migrated.

## 8. Amendments (dated; the decisions above stay as approved unless amended here)

- **2026-11-05: fix loop (from the final whole-branch review).** `/implement` also accepts the statuses
  `REVIEW CHANGES REQUESTED` / `VERIFICATION FAILED`. It proposes one user-confirmed "Fixes" phase. A go-ahead may be
  passed as an argument (`/implement <brief> go`). The `/verify` gate reads the latest `/review`/`/pr-review` entry
  (`/verify` lines don't count). Open P0/P1/P2 make Claude *recommend* REQUEST CHANGES, but the user's verdict is the
  gate (refines §5.4 "Review → verify").
- **2026-11-05: `.http` format.** The user runs `.http` files in Visual Studio 2022 17.8, which has no response chaining.
  Flows use hand-filled `@xxxId` variables, `Copy … → @var` comments and a `@runTag`. Baseline files for every endpoint
  plus `http/known-defects.http` now exist. `/verify` owns flipping a fixed defect's request there.
- **2026-11-05: commit-on-go (amends C2 and C8).** User rule: "stop committing without me". A phase is left
  **uncommitted** for review. The user's "go" ticks it **and** commits it ("run all phases" grants this for every
  phase). Every other stage leaves its files uncommitted and proposes a commit. The C9 branch-per-feature rule is unchanged.
