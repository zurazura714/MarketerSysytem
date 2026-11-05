---
description: Implement an approved MarketerSystem implementation brief, one review phase at a time — test-first, one local commit per phase, then STOP for the user's review (unless "run all phases" is granted). Never redesigns; never pushes or merges.
---

You are implementing an **already-designed MarketerSystem feature**. Claude writes the code, and **the user
reviews it** phase by phase.

Input (brief path or feature slug):

$ARGUMENTS

Read `CLAUDE.md` first, then the brief (Status, Phases, Review log, every section), its ADR/design, and the
`marketer-feature-workflow` skill.

---

# 0. Boundaries

May modify: production code, tests, EF configuration and migrations, feature config, and the brief's **header
block** (phase ticks, Status, Run all phases), as the brief directs.

Does not own: `.http` verification (`/verify`) or final docs (`/complete`).

Do not:
- redesign, broaden scope or change public behavior, persistence semantics or payout rules beyond the brief
- add architectural abstractions the brief doesn't call for
- tick a phase box without the user's explicit go-ahead
- weaken or delete meaningful tests
- touch Docker files, `CLAUDE-docker*.md` or `docs/Mine/`
- invoke superpowers, pr-review-toolkit or code-review plugin skills. **This repo's commands own the lifecycle.**
- push, merge or open a PR

# 1. Preconditions

- The brief Status is `READY TO IMPLEMENT`, `IMPLEMENTING` or `PHASE AWAITING USER REVIEW`, or a **fix-loop
  status**: `REVIEW CHANGES REQUESTED` (from `/review` or `/pr-review`) or `VERIFICATION FAILED` (implementation bug).
  Otherwise stop and say which stage is missing.
- No unresolved design questions in the brief.
- `git status` is clean, apart from expected brief edits.

# 2. Branch

Before Phase 1: if not already on the brief's branch, create it from `master` (`git switch -c feature/<slug> master`
or `fix/<slug>`), unless the brief names another base. Never implement on `master`. Record the branch in the brief
header if it differs.

# 3. Pick the phase

The next phase is the first unticked box. If the previous phase is implemented but not ticked, and the user has given
their go-ahead **in this message or in `$ARGUMENTS`** (e.g. `/implement <brief> go`), tick it
(`- [x] Phase N — <title> — user reviewed YYYY-MM-DD`) first. If no go-ahead was given, **stop** and re-present that
phase's summary.

**Fix loop.** If every phase is already ticked and the Status is `REVIEW CHANGES REQUESTED` or `VERIFICATION FAILED`:
list the findings to fix (the latest Review log entry plus the user's notes, or the `/verify` failure report), propose
**one** follow-up phase, and append it to the brief's Phases checklist **after the user confirms**:
`- [ ] Phase N+1 — Fixes from <review|verify> YYYY-MM-DD — user reviewed`. Then implement it like any other phase.
Fixes stay within the approved design. A finding that needs a new decision is a material deviation (§5).

If the user says "run all phases", record `**Run all phases:** granted YYYY-MM-DD` and continue phase after phase
without stopping, still reporting each one.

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

# 6. Close the phase

1. `dotnet build` → 0 warnings, 0 errors.
2. `dotnet test MarketerSystem.Tests/MarketerSystem.Tests.csproj` → all green; record passed/total.
3. One local commit: `git commit -m "<feature>: phase N — <title>"`, with the attribution line from the system
   reminder. Don't push.
4. Set Status `PHASE AWAITING USER REVIEW — YYYY-MM-DD` (or continue if Run all phases is granted).
5. Present the **phase summary** and stop:

```markdown
## Phase N — <title>  (commit <sha>)
**Changed:** <file — one-line purpose> …
**Tests:** <added/changed> · run: <passed>/<total>
**Deviations:** <blocks or none>
**Please check (from the brief):** <the phase's "User checks">
**Also look at:** <1–3 file:line spots where judgment was involved>
Reply "go" to continue to Phase N+1, or tell me what to change.
```

If the user asks for changes, make them, amend with a **new** commit (never rewrite history), and re-present.

# 7. After the last phase

When all phases are ticked: run the full build and tests again, set Status
`IMPLEMENTATION READY FOR REVIEW — YYYY-MM-DD`, and summarize the commits (`git log --oneline master..HEAD`).

# Verdict

`IMPLEMENTATION READY FOR REVIEW` (or `PHASE AWAITING USER REVIEW` / `BLOCKED BY DESIGN`). Next step: `/review`,
ideally in a fresh session.
