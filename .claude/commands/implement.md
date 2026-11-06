---
description: Implement an approved MarketerSystem implementation brief, one review phase at a time — test-first; each phase is left uncommitted and Claude STOPS for the user's review; the user's "go" is the permission to commit it (unless "run all phases" is granted). Never redesigns; never pushes or merges.
argument-hint: '<brief path | feature slug> [go | run all phases]'
---

You are implementing an **already-designed MarketerSystem feature**. Claude writes the code, and **the user
reviews it** phase by phase. **Nothing is committed without the user's go-ahead.**

Input (brief path or feature slug, optionally followed by `go` or `run all phases`):

$ARGUMENTS

Read `CLAUDE.md` first, then the brief (Status, Phases, Review log, every section), its ADR/design, and the
`marketer-feature-workflow` skill.

---

# 0. Boundaries

May modify: production code, tests, EF configuration and migrations, feature config, and the brief's **header
block** (phase ticks, Status, Run all phases, appended Fixes phases), as the brief directs.

Does not own: `.http` verification (`/verify`) or final docs (`/complete`).

Do not:
- redesign, broaden scope or change public behavior, persistence semantics or payout rules beyond the brief
- add architectural abstractions the brief doesn't call for
- tick a phase box or **commit** without the user's explicit go-ahead (§3, §7)
- stash, reset or discard changes you didn't make
- weaken or delete meaningful tests
- touch Docker files, `CLAUDE-docker*.md` or `docs/Mine/`
- invoke superpowers, pr-review-toolkit or code-review plugin skills. **This repo's commands own the lifecycle.**
- push, merge or open a PR

# 1. Preconditions

- The brief Status is `READY TO IMPLEMENT`, `IMPLEMENTING` or `PHASE AWAITING USER REVIEW`, or a **fix-loop
  status**: `REVIEW CHANGES REQUESTED` (from `/review` or `/pr-review`) or `VERIFICATION FAILED` (implementation bug).
  Otherwise stop and say which stage is missing.
- No unresolved design questions in the brief.
- `git status` shows nothing **except**: the uncommitted work of the phase awaiting review (Status
  `PHASE AWAITING USER REVIEW`), and uncommitted workflow files for this feature (the brief, its ADR, Review log edits,
  its `.http` flow). Anything else: stop and ask the user. Never stash or reset it.

# 2. Branch

Before Phase 1: if not already on the brief's branch, create it from the brief's `<base>`
(`git switch -c feature/<slug> <base>`, or `fix/<slug>`). Never implement directly on `master` or on `<base>`.

**Check the base first:** `git ls-tree <base> -- .claude/commands/implement.md CLAUDE-project.md` must list both
files. If it doesn't, switching would remove the workflow itself from the working tree. Stop and ask the user which
base to use. (As of 2026-11-05, `master` doesn't have them until the branch that holds the workflow is merged.)
Record the branch and base in the brief header. (Uncommitted brief/ADR files move along with the switch. That's intended.)

# 3. Pick the phase

**A phase is awaiting review** (implemented, uncommitted, box unticked):
- The user gave their go-ahead **in this message or in `$ARGUMENTS`** (e.g. `/implement <brief> go`) → **commit it**
  (§7), then continue with the next phase.
- The user asked for changes → make them (still uncommitted), re-run build and tests, and re-present the summary (§6).
- Neither → **stop** and re-present that phase's summary.

**Otherwise** the next phase is the first unticked box.

**Fix loop.** If every phase is already ticked and the Status is `REVIEW CHANGES REQUESTED` or `VERIFICATION FAILED`:
list the findings to fix (the latest Review log entry plus the user's notes, or the `/verify` failure report), propose
**one** follow-up phase, and append it to the brief's Phases checklist **after the user confirms**:
`- [ ] Phase N+1 — Fixes from <review|verify> YYYY-MM-DD — user reviewed`. Then implement it like any other phase.
Fixes stay within the approved design. A finding that needs a new decision is a material deviation (§5).

**Run all phases.** If the user says "run all phases", record `**Run all phases:** granted YYYY-MM-DD`. That grant
also covers committing each phase. Continue phase after phase (implement → close → commit per §7), still reporting
each one.

Set Status to `IMPLEMENTING — YYYY-MM-DD`.

# 4. Implement the phase

For each step in the phase, in order:
1. **Test first** where the step changes behavior: write the test, run it, and confirm it fails for the right reason.
2. Implement, following `marketer-service-slice` and the layer rules. Use `marketer-payout-rules` /
   `marketer-migration-safety` when they apply.
3. Run that step's tests.

**Delegation (optional):** if a step is a coherent cross-layer slice and delegating keeps this context small, use
the `service-slice-implementer` agent for that slice, and `service-test-writer` for a larger test matrix. Don't
delegate trivial work or anything with open questions. You remain responsible for integrating and checking their output.

# 5. Deviations

- **Minor** → continue and report:
  ```markdown
  **Implementation deviation**
  - Brief expected:
  - Repository reality:
  - Adjustment:
  - Design impact: none
  ```
- **Material** (contract, schema or cascade, transaction or concurrency, payout or chain rule, new abstraction,
  sequencing) → **STOP**, set Status `BLOCKED BY DESIGN`, and report:
  ```markdown
  **Implementation blocked by design decision**
  - What was discovered
  - Why the brief cannot resolve it
  - Options
  - Recommendation
  - Revisit: /design or /brief
  ```

# 6. Close the phase (uncommitted)

1. `dotnet build` → 0 errors and no **new** warnings (baseline: the NuGet advisories of `CLAUDE-project.md` §6 #13
   until it's fixed).
2. `dotnet test MarketerSystem.Tests/MarketerSystem.Tests.csproj` → all green; record passed/total.
3. Set Status `PHASE AWAITING USER REVIEW — YYYY-MM-DD`. (With Run all phases granted: commit per §7 and continue.)
4. Present the **phase summary** and stop:

```markdown
## Phase N — <title>  (uncommitted — review with `git diff`)
**Changed:** <file — one-line purpose> …
**Tests:** <added/changed> · run: <passed>/<total>
**Deviations:** <blocks or none>
**Please check (from the brief):** <the phase's "User checks">
**Also look at:** <1–3 file:line spots where judgment was involved>
**On "go" I will commit:** <exact file list> (+ the brief, and its ADR if still uncommitted)
   as "<feature>: phase N — <title>"
Reply "go" to commit this phase and continue to Phase N+1, or tell me what to change.
```

# 7. Committing a phase (only with the user's go-ahead or Run all phases)

1. Tick the box: `- [x] Phase N — <title> — user reviewed YYYY-MM-DD`. For the **last** phase, also set Status
   `IMPLEMENTATION READY FOR REVIEW — YYYY-MM-DD`.
2. Check `git status`. Stage **exactly** the files listed in the summary plus the brief (and the ADR, if still
   uncommitted). Never `git add -A`. Ask about any unexpected file instead of including it. **Respect the user's
   staging:** the user may review by staging what they accept (`git add`). If what's staged differs from the
   summary's list, ask which set to commit instead of re-staging over it.
3. `git commit -m "<feature>: phase N — <title>"`, ending with the attribution line from the system reminder. Don't push.

# 8. After the last phase

When the last phase is committed, summarize the branch: `git log --oneline <base>..HEAD`, plus the final test count.

# Verdict

`IMPLEMENTATION READY FOR REVIEW` (or `PHASE AWAITING USER REVIEW` / `BLOCKED BY DESIGN`). Next step: `/review`,
ideally in a fresh session.
