---
description: Turn an approved MarketerSystem design/ADR into a self-contained, phased implementation brief — the execution contract Claude implements and the user reviews against, plus the gate ledger (Status, phase checklist, Review log). No production code.
argument-hint: '<ADR path | spec path | feature with an approved bounded design>'
---

You are creating a **MarketerSystem implementation brief**. This command plans; it doesn't implement. The brief
must let a **fresh session** run `/implement` and let **the user** review each phase without this chat.

Input (ADR path, spec path, or feature name with an approved bounded design):

$ARGUMENTS

Read `CLAUDE.md` first, then the `marketer-feature-workflow` skill (its §4 defines the brief header formats).

---

# 0. Boundaries

Allowed writes: **one** file, `docs/briefs/<feature-slug>-implementation-brief.md`.

Read-only: ADRs, prior design records, code, tests, migrations, `http/`, git history.

Do not:
- modify production code, tests or migrations, or create `.http` files
- implement any part of the feature
- invoke superpowers, pr-review-toolkit or code-review plugin skills. **This repo's commands own the lifecycle.**
- push, merge or open a PR

# 1. Confirm the approved design source

- **ADR-backed:** the ADR in `docs/decisions/` is `Accepted`, not superseded, and has no open blocking questions.
- **Bounded:** use the approved `/design` decision from this session. If it isn't in context, reconstruct it from
  evidence and **ask for confirmation** before writing.

**Stop** (and say what's missing) if: the design isn't approved, the result was `ALREADY IMPLEMENTED` or a retroactive
ADR, a prerequisite or ADR/code conflict is unresolved, or the scope can't be stated precisely.

# 2. Re-verify repository reality

The brief isn't a copy of the ADR. Inspect the current code in the affected layers. If the code changed in an
implementation-neutral way, update the paths. If it **conflicts** with the design, stop for a design decision.

# 3. Write the brief

Use this structure:

```markdown
# <Feature> — Implementation Brief

**Status:** BRIEF PENDING APPROVAL — YYYY-MM-DD
**Branch:** feature/<slug> (base: <base>)          ← or fix/<slug>; <base> = master, if master has the workflow files (see marketer-feature-workflow §4)
**Design:** <ADR path | spec path | "bounded design approved YYYY-MM-DD (Q1 = A, …)">

### Phases
- [ ] Phase 1 — <title> — user reviewed
- [ ] Phase 2 — <title> — user reviewed
**Run all phases:** not granted

### Review log
_(none yet)_

## 1. Goal
## 2. Approved design (one paragraph)
## 3. Verified current state (dated; with file paths; mark where a bug originates)
## 4. Required delta
## 5. Affected areas (by layer: Domain · Common · Abstractions · Data/Migrations · Repository · Service · Web · Tests)
## 6. Implementation sequence (grouped into review phases)
## 7. Test matrix
## 8. Migration / data
## 9. Transactions, concurrency, idempotency
## 10. API impact
## 11. HTTP verification scenarios (for /verify)
## 12. Documentation impact (for /complete)
## 13. Risks and safeguards
## 14. Deviation rules
## 15. Definition of Done
## 16. Out of scope
```

## Section rules

**§6 Implementation sequence.** Order by dependency. Every step has: **Purpose** · **Changes** (concrete files and
types; if the exact path is unknown, name the area) · **Rules to preserve** (from `CLAUDE.md`, `.claude/rules/`, the
ADR) · **Tests/proof** · **Completion signal**. Then group the steps into **review phases**:

- A phase is 1–3 steps that make sense to review together and leave the build green.
- Each phase ends with **"User checks:"** — the 2–4 things the user should look at in that phase's diff (e.g. "the
  `UsedForPayment` claim happens before payments are computed", "no `CommitAsync` inside the loop").
- Typical phases: (1) test-first + domain/policy, (2) service + persistence, (3) API surface + wiring, (4) migration (if
  any). Adjust to the feature.
- The Phases checklist in the header lists the same phases.

Don't write vague steps like "update backend" or "add tests".

**§7 Test matrix.** For each behavior: layer (Domain / Service-InMemory / Moq contract / LocalDB-only), scenario and
expected result, including exact money values. Mark inapplicable categories `N/A` rather than inventing tests. Bug fixes
need a **regression test that fails before the fix**.

**§8 Migration.** Either `Migration required: No`, or: the change, `OnDelete`/precision/nullability, backfill,
`Up`/`Down` expectations, seed determinism, and the LocalDB check (see `marketer-migration-safety`).

**§11 HTTP scenarios.** Numbered scenarios for `http/<feature>-flow.http`, each with an expected status, key body facts,
and any DB check (`sqlcmd`). Include reruns and boundaries where relevant. Reuse requests from the baseline files in
`http/`. If the feature fixes a §6 defect, name its request in `http/known-defects.http` and its corrected expectation.

**§12 Docs impact.** Which `README.md`, `CLAUDE-project.md` (§2 rules, §3 API catalog, §6 defect → Fixed) and
`CLAUDE.md` facts (test count, behavior notes) change.

**§14 Deviation rules.** Copy the minor-vs-material definitions from `marketer-feature-workflow` §7, adding
feature-specific examples.

**§15 Definition of Done.** Checklist: all phases user-reviewed; build 0 errors and no new warnings; all tests green (state the expected
count); user APPROVE in the Review log; `VERIFICATION PASSED`; docs synced by `/complete`.

# 4. Self-review before presenting

- [ ] no TBD/TODO/placeholders; every step is concrete
- [ ] matches the approved design; nothing added beyond it
- [ ] the phases are small enough to review and each leaves the build green
- [ ] the payout/chain invariants (`marketer-payout-rules` §2) are addressed if touched
- [ ] the test matrix covers the design's edge cases
- [ ] the header block is exactly in the `marketer-feature-workflow` §4 format

# Verdict

`BRIEF READY FOR USER REVIEW`, with the brief path. When the user approves, update the Status line to
`READY TO IMPLEMENT — YYYY-MM-DD` (the only edit allowed after writing). The brief stays **uncommitted**: it's committed
together with Phase 1 when the user says "go" (or earlier, if the user asks). Next step: `/implement <brief path>`,
ideally in a fresh session.
