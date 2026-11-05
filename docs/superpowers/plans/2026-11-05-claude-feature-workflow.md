# MarketerSystem Claude Feature Workflow Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a runnable, MarketerSystem-specific Claude Code workflow (`.claude/` commands, skills, agents and rules, plus a `CLAUDE.md` section) and rewrite `docs/Mine/Project-Claude-workflow-knowledge-transfer.md` to document it.

**Architecture:** Each Craftsmen file in `docs/Mine/.claude/` is the structural template for its MarketerSystem counterpart. Keep the anatomy (front-matter, `# 0. Boundaries` with allowed writes and a "Do not" list, numbered steps, self-review, report template and verdict). Rewrite the content from `CLAUDE.md`, `CLAUDE-project.md` and the real code. The output is Markdown/config only, so the "tests" are deterministic grep checks for leaked Craftsmen vocabulary, broken cross-references and malformed front-matter.

**Tech Stack:** Claude Code project config (`.claude/commands|skills|agents|rules`), Markdown, Git Bash for verification.

**Spec:** `docs/superpowers/specs/2026-11-05-claude-feature-workflow-design.md` (read it in full first; decisions U1–U8 and calls C1–C11 are binding).

## Global Constraints

- No production code, test, migration, Dockerfile or `CLAUDE-docker*.md` changes.
- Do not modify anything under `docs/Mine/.claude/`, `docs/Mine/craftsmen-*.md` or `docs/Mine/README.md`.
- Skill names use the `marketer-` prefix (C1). Agents are named `service-slice-implementer`, `service-test-writer`, `feature-reviewer` and `payout-rules-reviewer`.
- Every command's "Do not" list contains: *do not invoke superpowers, pr-review-toolkit or code-review plugin skills; this repo's commands own the lifecycle* (U7). Add no project `settings.json`.
- Docker exemption wording (U8): "while Docker learning is in progress … When the user declares Docker learning finished, container and Azure work joins the workflow".
- Reviewer agents use `tools: Read, Grep, Glob, Bash`. Implementer and test-writer agents add `Edit, Write`.
- Git: local commits only, never push. Commit messages end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. The branch is `DockerTester` (C8).
- House facts to carry into rules: Mapster (never AutoMapper), Shouldly (never FluentAssertions), xUnit v3 + `TestContext.Current.CancellationToken`, file-scoped namespaces, primary constructors, `IQueryable` never in controllers, exception→status mapping, deterministic seeds, `HasPrecision(18,2)` money, and both `MarketerSysytem`/`MarketerSystem` spellings are load-bearing.
- Forbidden vocabulary in new `.claude/` files: `Craftsmen|craftsman|CQRS|handler-test|Job\.|JobStatus|matching|ClientApi|WorkerApi|AdminApi|Jira|iOS|Android|Rider-only`. One allowed exception: the word `outbox` in a single Month-3 note.

## Review Focus

1. **Plugin pull:** a fresh session typing `/design` while superpowers is active should still run the project command and not brainstorming. Verify every command carries the do-not-invoke line (check in Task 4).
2. **Stale gate state:** a fresh session running `/verify` when the brief has no user APPROVE in its Review log should return `VERIFICATION BLOCKED` and not proceed (encoded in Task 4's `/verify` and `/complete` preconditions).
3. **Docker session:** "docker learning, I finished X" must still trigger the existing standing rule and not `/design`. Check this in Task 5's `CLAUDE.md` wording.
4. **Retroactive ADR requests:** "record the decision behind GenerationChain" must give `ALREADY IMPLEMENTED` → an ADR with status `Accepted (retroactive)`, not a brief (Task 4 `/design` + Task 1 README).
5. **Guide drift:** every file the guide names must exist (Task 6's cross-reference check).

---

### Task 1: Rules + decisions README

**Files:**
- Create: `.claude/rules/domain.md` (paths `MarketerSystem.Domain/**/*.cs`)
- Create: `.claude/rules/services.md` (paths `MarketerSystem.Service/**/*.cs`, `MarketerSystem.Abstractions/**/*.cs`)
- Create: `.claude/rules/persistence.md` (paths `MarketerSystem.Data/Context/**/*.cs`, `MarketerSystem.Repository/**/*.cs`)
- Create: `.claude/rules/migrations.md` (paths `MarketerSystem.Data/Migrations/**/*.cs`, `MarketerSystem.Data/Context/**/*.cs`)
- Create: `.claude/rules/api.md` (paths `MarketerSysytem.Web/**/*.cs`, `MarketerSystem.Common/**/*.cs`)
- Create: `.claude/rules/testing.md` (paths `MarketerSystem.Tests/**/*.cs`)
- Create: `docs/decisions/README.md`

**Interfaces:**
- Produces: rule file names that later tasks and the guide cite; the ADR conventions `docs/decisions/NNNN-<slug>.md` with statuses `Proposed | Accepted | Accepted (retroactive) | Superseded by NNNN | Rejected`; a template with sections *Status, Date, Context, Decision, Alternatives considered, Consequences, Evidence (files/commits), Relationships*; a "Prior design records" list naming `docs/superpowers/specs/2026-06-11-docker-design.md` and `docs/superpowers/specs/2026-11-05-claude-feature-workflow-design.md` as accepted (C11).

- [ ] **Step 1:** Read the Craftsmen counterparts in `docs/Mine/.claude/rules/` for anatomy, then `CLAUDE.md`, `CLAUDE-project.md` and one real file per layer (e.g. `MarketerSystem.Service/Service/SellService.cs`, `MarketerSystem.Data/Context/MarketerDBContext.cs`, `MarketerSysytem.Web/Controllers/SellController.cs`, `MarketerSystem.Tests/Services/SellServiceTests.cs`).
- [ ] **Step 2:** Write the 6 rule files, each with front-matter `paths:` and rules derived from the real code. Required content:
  - `domain`: policies live in `Domain/Policies`; `GenerationChain` is the only encoder/decoder.
  - `services`: business logic is here; exceptions map to status codes; multi-step methods use one commit.
  - `persistence`: `Set()` composition, add-if-detached `SaveAsync`, `AsSplitQuery` for multi-Include.
  - `migrations`: deterministic seeds, explicit-offset `DateTimeOffset`, `HasPrecision(18,2)`, inspect `Up`/`Down`, cascade review (cite `CLAUDE-project.md` §6 #1), and the `dotnet ef` command from `CLAUDE.md`.
  - `api`: thin controllers, Mapster `IRegister`, ProblemDetails, no `IQueryable`.
  - `testing`: InMemory + real repos, Moq only for the `ServiceBase` contract, Shouldly, xUnit v3 cancellation token.
- [ ] **Step 3:** Write `docs/decisions/README.md` with the Interfaces content above, plus a short "Retroactive ADRs" paragraph (U8).
- [ ] **Step 4: Verify**
  Run: `grep -rEn 'Craftsmen|craftsman|CQRS|ClientApi|WorkerApi|AdminApi|Jira' .claude/rules docs/decisions; for f in .claude/rules/*.md; do head -1 "$f" | grep -q '^---$' || echo "BAD FRONTMATTER $f"; done`
  Expected: no output.
- [ ] **Step 5: Commit** — `git add .claude/rules docs/decisions && git commit -m "Add MarketerSystem path-scoped rules and ADR conventions"` (+ attribution line).

### Task 2: Skills (6)

**Files:**
- Create: `.claude/skills/marketer-feature-workflow/SKILL.md` (from `craftsman-feature-workflow`)
- Create: `.claude/skills/marketer-service-slice/SKILL.md` (from `craftsman-cqrs`; the slice path is in spec §5.1)
- Create: `.claude/skills/marketer-payout-rules/SKILL.md` (replaces `craftsman-job-state-machine` + `craftsman-matching`)
- Create: `.claude/skills/marketer-migration-safety/SKILL.md`
- Create: `.claude/skills/marketer-http-verification/SKILL.md`
- Create: `.claude/skills/marketer-pr-review/SKILL.md`

**Interfaces:**
- Consumes: rule names from Task 1.
- Produces: skill names exactly as listed. `marketer-feature-workflow` defines the status model, which is Craftsmen's list minus none and plus `PHASE AWAITING USER REVIEW`. It also defines the brief's Status line, phase checklist and Review log formats (C10), which Tasks 4 and 6 must match:
  - `**Status:** <status-model value> — <date>`
  - `- [ ] Phase N — <title> — user reviewed` (ticked `[x] … — user reviewed YYYY-MM-DD`). The line `**Run all phases:** granted YYYY-MM-DD` appears when given.
  - `### Review log` entries: `- YYYY-MM-DD /review — Claude recommends <VERDICT>; user verdict: <VERDICT or pending>`.

- [ ] **Step 1:** For each skill, read its Craftsmen template (or both, for payout-rules) and keep the front-matter `name`/`description` (with `|` block) and the "not the authority, read these first" opening.
- [ ] **Step 2:** `marketer-payout-rules` must say "reconstruct the rules from `BonusPercentages.cs`, `GenerationChain.cs`, `BonusPaymentService.cs` and their tests — never trust this file's numbers". It also carries a review checklist: atomic commit, `UsedForPayment` concurrency (§6 #2), upline order (root-first, level 0 = last), depth limit, price snapshot, rounding to `decimal(18,2)`, and idempotent reruns.
- [ ] **Step 3:** `marketer-http-verification` contains:
  - the run command `dotnet run --project MarketerSysytem.Web`, the base URL read from `MarketerSysytem.Web/Properties/launchSettings.json`, `/healthz` as the readiness probe, and the `.http` file naming `http/<feature>-flow.http`
  - DB-state checks via `sqlcmd -S "(localdb)\mssqllocaldb" -d MarketerDB -Q "<query>"`
  - the failure classification (TEST SETUP ERROR / HTTP FLOW ERROR / IMPLEMENTATION BUG / DESIGN / CONTRACT CONFLICT / ENVIRONMENT / INFRASTRUCTURE ISSUE)
  - the note that auth is not enforced yet (no `[Authorize]`)
- [ ] **Step 4: Verify**
  Run: `grep -rEn 'Craftsmen|craftsman|CQRS|JobStatus|ClientApi|Jira|iOS|Android' .claude/skills; for d in .claude/skills/*/; do n=$(basename $d); grep -q "^name: $n$" $d/SKILL.md || echo "NAME MISMATCH $n"; done`
  Expected: no output.
- [ ] **Step 5: Commit** — `"Add MarketerSystem workflow skills"`.

### Task 3: Agents (4)

**Files:**
- Create: `.claude/agents/service-slice-implementer.md` (from `cqrs-slice-implementer`; tools `Read, Grep, Glob, Bash, Edit, Write`)
- Create: `.claude/agents/service-test-writer.md` (from `handler-test-writer`; same tools)
- Create: `.claude/agents/feature-reviewer.md` (tools `Read, Grep, Glob, Bash`)
- Create: `.claude/agents/payout-rules-reviewer.md` (from `job-state-reviewer`; tools `Read, Grep, Glob, Bash`)

**Interfaces:**
- Consumes: skill names from Task 2. `service-slice-implementer` follows `marketer-service-slice`, and `payout-rules-reviewer` follows `marketer-payout-rules`.
- Produces: agent names exactly as above, used by Task 4.

- [ ] **Step 1:** Write each agent from its template. Each one returns one structured report and stops on material deviations.
- [ ] **Step 2: Verify**
  Run: `grep -rEn 'Craftsmen|craftsman|CQRS|Job\.|JobStatus|Jira' .claude/agents; grep -L '^tools: Read, Grep, Glob, Bash$' .claude/agents/feature-reviewer.md .claude/agents/payout-rules-reviewer.md; grep -n '^tools:' .claude/agents/*reviewer.md | grep -E 'Edit|Write'`
  Expected: no output.
- [ ] **Step 3: Commit** — `"Add MarketerSystem workflow agents"`.

### Task 4: Commands (8)

**Files:**
- Create: `.claude/commands/{design,brief,implement,review,pr-review,verify,complete,handoff}.md`

**Interfaces:**
- Consumes: skills (Task 2), agents (Task 3), rule names (Task 1) and the Status/phase/Review-log formats (Task 2).
- Produces: command behaviors exactly as in spec §5.3 and gates §5.4.

- [ ] **Step 1:** For each command, read the Craftsmen template and keep its anatomy and verdict vocabulary (spec §5.3, guide §2.2).
- [ ] **Step 2:** Apply the spec §5.3 deltas:
  - `/design`: classifications and verdicts plus **retroactive ADR mode** (status `Accepted (retroactive)`, no brief, no code). Its allowed writes are `docs/decisions/NNNN-*.md` only, after approval.
  - `/brief`: the ordered steps are grouped into **review phases**, each with a "user checks" line. The brief header carries the Status line and phase checklist.
  - `/implement`: Claude always implements. Before Phase 1, it creates `feature/<slug>` or `fix/<slug>` from `master` unless the brief names a base (C9). It does one local commit per phase, then stops with a phase summary (changed files, tests run, deviations, where to look), unless the brief records Run all phases. It ticks a phase box only after the user's go-ahead.
  - `/review`: it writes only the brief's Review log entry. It outputs findings, Claude's *recommended* verdict and a **review packet** (change map, 3–5 hotspots, risky assumptions, tested vs untested). The user's verdict is binding.
  - `/pr-review`: diffs `master...HEAD` using `marketer-pr-review`; the user has the final say.
  - `/verify`: precondition is a user APPROVE in the Review log, otherwise `VERIFICATION BLOCKED`. It uses `marketer-http-verification`.
  - `/complete`: precondition is a user-approved review and `VERIFICATION PASSED`. It syncs `README.md`, `CLAUDE-project.md` (§3, §6 → Fixed), `CLAUDE.md` facts and the brief Status.
  - `/handoff`: writes `docs/handoffs/<feature>-handoff.md` with the branch and exactly one next action.
- [ ] **Step 3:** Each command's "Do not" list includes the plugin line from Global Constraints.
- [ ] **Step 4: Verify**
  Run:
  ```bash
  for f in .claude/commands/*.md; do grep -q 'superpowers' "$f" || echo "NO PLUGIN LINE $f"; head -1 "$f" | grep -q '^---$' || echo "BAD FM $f"; done
  grep -rEn 'Craftsmen|craftsman|CQRS|cqrs-slice|handler-test|job-state|JobStatus|ClientApi|Jira|iOS|Android' .claude/commands
  grep -ohE '`(marketer-[a-z-]+|service-slice-implementer|service-test-writer|feature-reviewer|payout-rules-reviewer)`' .claude/commands/*.md | sort -u | tr -d '`' | while read n; do [ -e .claude/skills/$n/SKILL.md ] || [ -e .claude/agents/$n.md ] || echo "MISSING $n"; done
  grep -q 'Accepted (retroactive)' .claude/commands/design.md || echo "NO RETRO MODE"
  grep -q 'VERIFICATION BLOCKED' .claude/commands/verify.md || echo "NO VERIFY GATE"
  ```
  Expected: no output.
- [ ] **Step 5: Commit** — `"Add MarketerSystem workflow commands"`.

### Task 5: `CLAUDE.md` workflow section

**Files:**
- Modify: `CLAUDE.md` by adding a `## Feature workflow` section after "Key Patterns", 15–25 lines (spec §5.5).

- [ ] **Step 1:** Write the section with: the stage list, the source-of-truth order, plugin precedence (soft, U7), the Docker exemption (U8 wording), the artifact folders, and a pointer to `docs/Mine/Project-Claude-workflow-knowledge-transfer.md`. Leave the existing Docker standing rule untouched.
- [ ] **Step 2: Verify**
  Run: `awk '/^## Feature workflow/{f=1;next} /^## /{f=0} f' CLAUDE.md | wc -l; grep -c 'docker learning, I finished' CLAUDE.md`
  Expected: first number 15–25; second ≥ 1 (standing rule intact).
- [ ] **Step 3: Commit** — `"CLAUDE.md: add feature workflow section"`.

### Task 6: Rewrite the knowledge-transfer guide

**Files:**
- Modify (full rewrite): `docs/Mine/Project-Claude-workflow-knowledge-transfer.md`

- [ ] **Step 1:** Keep the Craftsmen guide's section skeleton (§1–§11, §13), rewritten for the files from Tasks 1–5. The header names the commit it was written against. Required inserts (spec §5.6):
  - §5.7 illustrative walkthroughs, labeled as examples: Review #2 as a BOUNDED fix; Month-3 messaging as ARCHITECTURAL
  - a "Backfilling decisions for existing code" walkthrough with the suggested first ADR list from spec §5.3
  - a "Craftsmen → MarketerSystem: what changed and why" section (spec §5.1 table)
  - a plugins section stating U7
  - §12 replaced by a stub pointing to the future global guide (U6)
  - the user-as-reviewer flow (C2/C3/C10) replacing the human-implements path
- [ ] **Step 2: Verify**
  Run:
  ```bash
  g=docs/Mine/Project-Claude-workflow-knowledge-transfer.md
  grep -oE '\.claude/(commands|skills|agents|rules)/[A-Za-z0-9_./-]+' $g | sed 's/[.,)]*$//' | sort -u | while read p; do [ -e "$p" ] || echo "MISSING $p"; done
  grep -nE 'cqrs-slice|handler-test-writer|job-state|ClientApi|RDXF|Jira' $g | grep -v 'Craftsmen →' 
  ```
  Expected: no MISSING lines. Any remaining Craftsmen terms appear only inside the "Craftsmen → MarketerSystem" comparison section (inspect manually).
- [ ] **Step 3: Commit** — `"Rewrite workflow knowledge-transfer guide for MarketerSystem"`.

### Task 7: Final whole-set check

- [ ] **Step 1:** Run all verify commands from Tasks 1–6 again. Expected: same clean results.
- [ ] **Step 2:** Run `git status --short -- docs/Mine/.claude docs/Mine/craftsmen-*.md docs/Mine/README.md MarketerSystem* MarketerSysytem* Dockerfile CLAUDE-docker*.md`. Expected: no output (nothing out of scope touched).
- [ ] **Step 3:** Mark the spec status `APPROVED — implemented <date>` and commit `"Mark workflow design as implemented"`.
