---
description: Create a concise, durable Craftsmen work handoff for a fresh Claude session or another backend developer. Summarizes current branch state, feature contract, completed work, validation, open issues, and the exact next action without duplicating ADRs/briefs.
---

You are creating a **Craftsmen work handoff**.

This command is for transferring active work to:

- a fresh Claude Code session
- another backend developer
- yourself after a pause

It does not implement, review, verify, or complete the feature.

Input / feature context:

$ARGUMENTS

Follow the root `CLAUDE.md` (loaded at session start; read it only if it is not in your context): its source-of-truth hierarchy and Git safety rules.

Use the `craftsman-feature-workflow` skill.

---

# 0. Handoff boundaries

This command is primarily read-only.

It may write **one concise handoff artifact** when a durable file is useful.

Do not:

- modify production code
- modify tests
- create migrations
- change API behavior
- change ADRs
- change implementation briefs
- push
- merge
- create/complete a PR
- hide unresolved issues

A handoff is not an approval artifact.

---

# 1. Determine whether a durable handoff file is needed

Use a repository file when:

- the user is explicitly transferring work
- the branch will be resumed later
- another developer will continue
- the current session/context is large
- the feature is mid-lifecycle
- there are unresolved review/verification issues worth preserving

If the handoff is only a short immediate context transfer, a chat summary may be sufficient.

When writing a file, use:

`docs/handoffs/<feature-or-branch>-handoff.md`

If the repository already has a different established handoff location, follow that instead.

Do not create many incremental handoff files for the same short-lived session unless there is a real transfer event.

---

# 2. Identify the current lifecycle stage

Classify the current work as one of:

```text
DISCOVERY
DESIGN PENDING APPROVAL
ADR APPROVED
BRIEF PENDING APPROVAL
READY TO IMPLEMENT
IMPLEMENTING
IMPLEMENTATION READY FOR REVIEW
REVIEW CHANGES REQUESTED
REVIEW APPROVED
VERIFYING
VERIFICATION FAILED
VERIFICATION BLOCKED
VERIFICATION PASSED
COMPLETING DOCS
FEATURE COMPLETE
BLOCKED BY DESIGN
BLOCKED BY PREREQUISITE
```

Use actual repository/workflow evidence.

Do not invent a more advanced state than the work has reached.

---

# 3. Capture Git state

Inspect:

```bash
git fetch origin
git status --short --branch
git log --oneline --decorate -n 10
```

When useful, inspect:

```bash
git diff --stat
git diff
```

or the relevant branch diff against its base.

Record:

- current branch and exact HEAD (the first `git log` line)
- upstream and ahead/behind when one is configured; remote state only as verified: a branch without an upstream may still exist on `origin` (`git branch -r --list "origin/<branch>"`), a failed fetch leaves it unknown, or as of the last successful fetch (say which), and a branch is never evidence of a PR
- local commits relevant to the feature
- modified/untracked files, or clean
- whether there are unrelated user changes
- whether work is committed or uncommitted

Do not stage, reset, stash, or discard anything.

---

# 4. Identify feature contract artifacts

Locate only relevant artifacts:

- Jira/task reference if known
- accepted ADR/design
- implementation brief
- latest review result
- latest PR review result if applicable
- `.http` verification artifact
- client integration guide if already created
- relevant testing/environment docs

Do not copy their full contents.

Reference paths.

---

# 5. Summarize the goal

Write one concise paragraph:

### Goal

Explain the business/user outcome.

Do not describe the whole architecture.

Example:

> Add client-side cancellation of active Jobs with the approved lifecycle restrictions, ownership behavior, status-history recording, and durable notification side effects.

---

# 6. Summarize approved design decisions

Include only decisions necessary to continue safely.

Use bullets such as:

- chosen API shape
- actor/ownership behavior
- lifecycle rule
- transaction rule
- persistence decision
- integration/provider decision
- migration strategy

Reference the ADR path for rationale.

Do not duplicate alternatives already recorded in the ADR.

If no ADR was needed, reference the approved bounded-design source/brief.

A decision the owner approved that no stage has written yet (an ADR amendment, for example) goes here dated and in the owner's words (`docs/decisions/README.md` → *Amendment*).

---

# 7. Summarize completed work

Map completed implementation to the brief.

Use concrete items:

```text
DONE
- Job.Cancel(...) domain behavior
- cancellation error catalog entries
- CancelJobCommand/handler/validator
- owner-scoped Job specification
- ClientApi endpoint
- handler/domain tests
- migration X
```

Do not include speculative or planned work under DONE.

If implementation is partial, say exactly where it stopped.

---

# 8. Summarize validation already performed

Record only commands/checks actually run.

Examples:

One evidence line per run (CLAUDE.md → *Build and test*), for example:

```text
Evidence: 3f2a91c · build 0 errors/0 warnings · test ~CancelJob 42 passed/0 failed/0 skipped · DB n/a · 2026-11-10
Evidence: 3f2a91c · build 0 errors/0 warnings · test full 3448 passed/0 failed/0 skipped · DB fixtures · 2026-11-10
```

For review:

```text
/review — REQUEST CHANGES
```

or:

```text
/review — APPROVE
```

For verification:

```text
Verify · 3f2a91c · all · VERIFICATION PASSED · DB CraftsmenCancelJobVerify · http/cancel-job-flow.http · 2026-11-10 — Record: not committed
```

A `+uncommitted` verification record travels with its `Uncommitted:` line, copied unchanged.

Include important scenario results only when they matter to continuation.

Do not say "all tests pass" unless the full relevant suite actually passed.

---

# 9. Record deviations from the implementation brief

If implementation differed from the brief, document each approved/minor deviation:

### Deviation
- Brief expected:
- Repository reality:
- Adjustment made:
- Design impact:

If none:

`Implementation deviations: None`

Do not normalize a material unapproved deviation as harmless.

If a material deviation exists, lifecycle stage should normally be `BLOCKED BY DESIGN` or equivalent.

---

# 10. Record open issues and blockers

Separate:

## Blocking

Issues preventing continuation/completion.

Examples:

- unresolved design decision, including each `Open owner decision (` line for this feature (in its brief, or in the `docs/ENVIRONMENTS.md` sections or runbooks it adds or changes), cited by `path:line`, never copied; one that only gates release or deployment is non-blocking
- failing relevant test
- migration problem
- review P1
- verification infrastructure blocker
- missing prerequisite

## Non-blocking

Examples:

- NIT, with its recorded disposition
- follow-up cleanup
- future optimization explicitly out of scope

For each issue include:

- what
- evidence/path
- required next action

Do not bury blockers in prose.

---

# 11. Record out-of-scope guardrails

Copy the relevant non-goals from the approved brief in condensed form.

Example:

```text
Do not:
- redesign the whole Job lifecycle
- change matching weights
- swap provider
- regenerate migration baseline
```

This helps the next session avoid scope creep.

---

# 12. State the exact next action

The handoff must end with **one primary next action**.

Say what it still needs from the owner. Approved decisions, ADRs and brief requirements hold across sessions until changed; authorization for a destructive database operation or another session-scoped sensitive action does not, and is obtained again in that session, for that action and target. A handoff never authorizes a push, merge, deletion or other protected action.

Examples:

```text
Next: run `/review` against the current working tree.
```

```text
Next: fix P1 ownership issue in CancelJobCommandHandler, then `/review recheck docs/reviews/<feature>.md <finding ID>`.
```

```text
Next: run `/verify` using `http/direct-booking-flow.http` on a new LocalDB database. Owner approval needed: none.
```

```text
Next: return to `/design` to decide cancellation semantics after OnWay.
```

Avoid vague endings like:

> continue implementation

Name the exact command or task.

---

# 13. Fresh-session bootstrap instructions

Include a short section:

### Fresh-session bootstrap

Read in this order:

1. `CLAUDE.md`
2. relevant command for the next stage
3. handoff file
4. ADR/design
5. implementation brief
6. current `git status` / diff
7. only relevant rules/skills/code

Do not tell the next session to reread every ADR or the whole repository.

---

# 14. Human-developer handoff notes

If the next actor may be a human developer, include any practical details they need:

- feature branch
- exact brief path
- what has/hasn't been implemented
- tests to run
- local setup
- expected next review stage

Do not assume the human will use Claude commands.

Translate command intent when useful:

```text
Claude: `/review`
Human equivalent: review the current diff against ADR + implementation brief before opening PR.
```

Keep this concise.

---

# 15. Handoff artifact structure

When writing a file, use:

```markdown
# <Feature> — Handoff

- **Branch:** ...
- **Lifecycle stage:** ...
- **Jira:** ...
- **ADR/design:** ...
- **Implementation brief:** ...
- **Last updated:** YYYY-MM-DD

## Goal

## Approved decisions

## Completed work

## Validation

## Implementation deviations

## Blocking issues

## Non-blocking follow-ups

## Out of scope

## Git/worktree state

## Exact next action

## Fresh-session bootstrap
```

Omit empty optional sections.

Do not add long historical timelines.

---

# 16. Keep handoff concise

The handoff should be much shorter than the ADR + brief combined.

Prefer:

- paths
- current state
- deltas
- validation results
- blockers
- next action

Avoid:

- full code snippets
- full ADR rationale
- full endpoint documentation
- duplicated test matrices
- copied logs
- repeated generic architecture rules

The next person can open the referenced artifacts.

---

# 17. Sensitive information

Never include:

- passwords
- access/refresh tokens
- API keys
- provider secrets
- connection-string secrets
- personal/private user data

If local verification requires a secret, state the configuration key/name only.

---

# 18. Handoff self-review

Before finishing, verify:

### Accuracy
- branch correct?
- stage correct?
- artifact paths correct?
- validation truthful?
- blockers explicit?

### Completeness
Can the next person answer:
- what are we building?
- what is already done?
- what remains?
- what failed?
- what should I do next?

### Scope
- no unrelated repo work included?
- non-goals preserved?

### Efficiency
- no unnecessary duplicated context?
- no giant pasted logs?

Fix the handoff before presenting it.

---

# 19. Final output

Finish with:

# Handoff Ready

### Artifact
- handoff path, if written
or
- `Chat-only handoff`

### Lifecycle stage
Current stage.

### Next action
Exactly one primary next action, and the owner approval it still needs, or `none`.

### Blocking issues
- list
or
- `None`

### Git state
- branch, HEAD, upstream and ahead/behind or remote state as verified (§3)
- committed/uncommitted summary

Do not claim feature completion unless the lifecycle stage is actually `FEATURE COMPLETE`.

---

# Context-efficiency rules

- Use ADR + brief as references, not text to duplicate.
- Read current diff/status before summarizing.
- Pull only relevant code context.
- Do not spawn subagents for ordinary handoff.
- The handoff exists to reduce future context load.

---

# Behavioral rules

- Truthful state over optimistic wording.
- One exact next action.
- Blockers must be explicit.
- No production changes.
- No secrets.
- No duplicated long-form documentation.
