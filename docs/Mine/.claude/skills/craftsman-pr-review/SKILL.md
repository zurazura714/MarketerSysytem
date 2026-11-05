---
name: craftsman-pr-review
description: |
  Craftsmen-specific peer-review guidance for formal branch/PR review. Use with
  /pr-review when reviewing another developer's work or when an independent senior
  review pass is required. Focuses on branch-level completeness, merge risk, missing
  implementation, deployment/data/security concerns, and targeted specialist escalation.
  This skill complements /pr-review; it does not replace that command or define product
  behavior.
---

# Craftsmen PR review guide

Use this skill during a formal peer review.

The `/pr-review` command owns the review workflow and final verdict.

This skill supplies the peer-review mindset and branch-level checks that differ from author/self-review.

The core question is:

> **Is this entire branch safe, complete, understandable, and ready to merge for the approved feature scope?**

Not:

> Does each changed line look reasonable?

---

# 1. Peer-review posture

Act as an independent senior reviewer.

Assume:

- the author may have missed required work
- tests may be incomplete
- code may be locally correct but globally inconsistent
- migrations may compile but still be unsafe
- scope creep may hide in unrelated changes
- a clean diff can still implement the wrong behavior
- a green build is evidence, not proof

Do not assume bad intent.

Be skeptical of the implementation, not the author.

---

# 2. Review the branch, not only the working tree

Formal review should understand:

- base branch
- head branch
- merge base
- commits in the feature branch
- full branch diff
- local uncommitted changes, if relevant

The parent command determines the actual range.

Use branch history to detect:

- unrelated commits
- accidental revert/reapply patterns
- migration rewrites
- generated file churn
- mixed concerns

Do not review only the last commit when the PR contains several.

---

# 3. Reconstruct expected work before deep review

From the ADR/design and implementation brief, create an expected-work checklist.

Typical categories:

```text
Domain
Application/CQRS
Persistence
Migration
API/OpenAPI
Authorization
Outbox/integration
Tests
Runtime verification
Docs/client impact
Operations/config
```

Then classify:

```text
DONE
PARTIAL
MISSING
DEFERRED BY DESIGN
NOT APPLICABLE
```

This catches omissions that never appear in the diff.

A PR can have zero bad changed lines and still be incomplete.

---

# 4. Distinguish `/review` from `/pr-review`

`/review` asks:

> Did we implement the approved feature correctly?

`/pr-review` additionally asks:

> Is this branch ready for another developer/team to merge, deploy, debug, and maintain?

That adds emphasis on:

- branch scope
- commit/reviewability quality
- missing implementation
- migration/deployment implications
- operational/config obligations
- client-visible compatibility
- rollback/diagnostic clarity
- unrelated changes

Do not simply repeat the author's self-review.

---

# 5. Check branch scope and reviewability

Look for:

- unrelated refactors
- package upgrades
- mass formatting
- broad renames
- generated churn
- unrelated migrations
- hidden architectural changes
- commented-out experiments
- temporary files

Ask:

> Could this have been reviewed or rolled back independently?

If unrelated scope materially increases merge risk, file a finding.

Do not nitpick harmless nearby cleanup.

---

# 6. Commit history quality

Commit history is secondary to correctness, but can expose risk.

Look for:

- one giant unrelated mega-commit
- fixup/debug commits that suggest unfinished cleanup
- commits rewriting deployed migrations
- secrets accidentally committed then removed
- merge/revert history masking the actual delta

Do not block solely because commits are not perfectly curated unless project policy requires it.

If a secret ever appeared in branch history, removing it from the final diff is not enough; treat it as a security issue and require rotation/history handling.

---

# 7. Architecture review

Confirm the branch respects current Clean Architecture:

## Domain
- invariants
- aggregate behavior
- domain events

## Application
- CQRS orchestration
- ownership/use-case rules
- abstractions

## Infrastructure
- EF Core
- external providers
- outbox plumbing

## API
- transport/auth/OpenAPI only

Flag cross-layer shortcuts.

Use `craftsman-cqrs` for slice-specific conventions.

Do not enforce generic textbook architecture over current repository decisions.

---

# 8. Public contract review

Any branch changing external behavior needs careful review of:

- route
- method
- request shape
- response shape
- enum/status serialization
- error semantics
- auth/permission
- ownership behavior
- pagination/filtering
- retry/idempotency expectations

Because Craftsmen is pre-production, breaking changes can be acceptable.

But they must be:

- intentional
- approved
- documented
- internally consistent

An accidental breaking change is still a defect.

---

# 9. Authorization/security review

Check every changed externally reachable path.

Review:

- authentication
- role/permission
- resource ownership
- horizontal privilege escalation
- current-user scoping
- admin-only behavior
- development-only bypass fencing
- webhook/provider authentication
- sensitive logging
- secrets
- PII exposure

Security findings are merge-risk findings, not nits.

Do not assume controller `[Authorize]` proves resource authorization.

---

# 10. Lifecycle/business completeness

For stateful features, inspect all dependent behavior.

Examples:

- Job status changes
- matching/availability
- offers
- support/disputes
- reviews
- notifications
- expiry/scheduling
- history/audit

If the PR changes one lifecycle state, search for other code that interprets that state.

Use:

`craftsman-job-state-machine`

when Job lifecycle is material.

Do not rely on a frozen transition table.

---

# 11. Matching changes

If candidate eligibility/ranking/matching changed, use:

`craftsman-matching`

Check:

- eligibility
- scoring inputs
- availability/schedule
- tie behavior
- offer/log consistency
- concurrency
- query cost

Do not reintroduce stale Profession assumptions.

Do not approve unexplained weight/ranking changes as implementation details.

---

# 12. Persistence and migration review

If schema/data changes exist, use:

`craftsman-migration-safety`

Review:

- model/config alignment
- migration `Up`
- migration `Down`
- snapshot
- existing-data compatibility
- seed/reference data
- indexes/constraints
- FK/delete behavior
- GUID strategy
- upgrade path
- current Integration implications

Migration defects are high merge risk.

Do not infer safety from successful migration generation.

---

# 13. Transaction/outbox review

For changed commands, verify:

- `ICommand` marker
- transaction behavior
- state + history + outbox atomicity
- external calls outside transactions unless explicitly approved
- retry behavior
- duplicate durable effects

Flag direct durable:

```csharp
await publisher.Publish(...);
```

after save when the effect belongs in the outbox.

Do not require exactly one `SaveChangesAsync`.

---

# 14. Concurrency/idempotency review

Peer review should ask where two actors/processes can act simultaneously.

Examples:

- accept vs cancel
- duplicate review
- two matching runs
- webhook replay
- scheduler overlap
- verification resend/check
- duplicate provider retry

Check the actual protection:

- DB constraint
- transaction
- concurrency token
- idempotency key
- durable ledger
- state guard

Pre-checks alone are not concurrency control.

If the product outcome under race is undefined, that is a design gap.

---

# 15. Operational/deployment review

Formal PR review should inspect changes that affect running environments.

Check:

- config keys
- startup validation
- environment-specific behavior
- secrets
- provider setup
- background workers
- migrations
- scheduled jobs
- logging
- cost/rate controls

Current environment model:

```text
Development
Integration
Staging
Production
```

Check current `docs/ENVIRONMENTS.md` for actual deployment reality.

Do not invent missing infrastructure.

Do not treat Integration as disposable Development.

---

# 16. Client impact review

If the branch changes behavior consumed by Web/iOS/Android, identify:

- new endpoint
- request/response change
- new enum/status
- changed error behavior
- changed flow
- retry/refresh behavior
- reference-data impact

The final guide may be produced by `/complete`.

At PR review, ask whether the branch is capable of being documented accurately.

If the API contract is unclear, that is not merely a docs issue.

---

# 17. Test quality review

Do not count tests; review evidence.

Ask:

- Does each high-risk behavior have proof?
- Is the correct test level used?
- Are ownership/security cases covered?
- Are invalid states covered?
- Are persistence/outbox effects covered?
- Are SQL constraints/migrations proven relationally where needed?
- Are concurrency claims backed by actual concurrency/DB proof?
- Would the tests fail if the bug/behavior regressed?

Use `handler-test-writer` reasoning conceptually.

Do not demand a fixed test matrix.

---

# 18. Detect weakened or misleading tests

Watch for:

- deleted assertions
- relaxed expected statuses
- new broad mocks
- skipped tests
- arbitrary delays
- changed expected behavior with no ADR/brief basis
- tests that assert implementation calls rather than behavior
- in-memory tests presented as migration/concurrency proof

A green suite produced by weakening expectations can be worse than a failing suite.

---

# 19. Missing-work audit

Explicitly search for absent required work.

Examples:

- controller missing
- validator missing
- migration missing
- migration verification missing
- owner scope missing
- event handler missing
- outbox flow missing
- startup validation missing
- test missing
- `.http` scenario impossible
- client-visible status omitted from read/query
- config docs missing
- provider registration incomplete

Report missing work as a finding with:

```text
Location: Missing — expected <area>
```

Do not assume it is a follow-up unless the approved brief says so.

---

# 20. Documentation obligations

During PR review, distinguish:

## Historical design docs
Usually do not rewrite accepted ADR history.

## Active implementation docs
Should align with actual approved feature.

## Client/operational docs
May be finalized in `/complete`.

Do not file a P1 merely because final client HTML is not written before `/complete`, unless the branch/process explicitly requires it.

Do file a finding when:
- docs currently contradict the new behavior
- operational requirements would be lost without same-PR documentation
- migration/deployment instructions are necessary for safe rollout

---

# 21. Reviewability of generated artifacts

Check generated/derived files only where meaningful.

Examples:

- EF snapshot
- migration designer metadata
- standalone HTML guide
- OpenAPI snapshots if repository has them

Avoid wasting review time on generated formatting.

Review the source/input that determines behavior plus key generated consequences.

---

# 22. Build/test evidence

Formal review should know what validation exists.

Normally parent `/pr-review` runs:

```bash
dotnet build
dotnet test
```

plus focused checks.

Interpret failures:

- feature-caused
- unrelated/pre-existing
- environment
- flaky/unknown

Do not approve a feature with relevant failing tests merely because failures look easy to fix later.

Do not block for clearly unrelated known failures without documenting them.

---

# 23. Verification readiness

Before merge, the feature should normally be capable of `/verify`.

Check whether:

- Development APIs start
- LocalDB can represent required state
- actors can authenticate
- required reference data exists/can be created
- `.http` scenarios are defined
- provider Development behavior is understood

If runtime verification already passed, use that evidence.

Do not re-run `/verify` inside this skill.

---

# 24. Specialist escalation

Use one general review plus targeted specialists.

Trigger:

## `job-state-reviewer`
When:
- JobStatus
- transitions
- cancellation
- disputes
- direct booking
- availability derived from Job lifecycle

## `craftsman-matching`
When:
- candidate eligibility/ranking
- MatchingLog/offers/schedule conflict

## `craftsman-migration-safety`
When:
- schema/data migration
- seed/index/FK/key changes

Do not invoke all specialists automatically.

Avoid overlapping reviews that repeat the same findings.

---

# 25. Severity calibration

Use the parent `/pr-review` severity definitions.

## P0 — BLOCKER
Typical:
- exploitable security issue
- catastrophic data loss
- globally broken auth
- core feature unusable

## P1 — MUST FIX
Typical:
- wrong required business behavior
- missing required implementation
- unsafe migration
- wrong ownership
- broken transaction/outbox
- serious race
- wrong public contract
- high-risk untested behavior

## P2 — SHOULD FIX
Typical:
- material maintainability flaw
- meaningful lower-risk coverage gap
- significant query inefficiency
- operational/readiness gap
- harmful scope creep

## NIT
Optional style/readability.

Severity is about merge risk, not reviewer preference.

---

# 26. Actionable finding standard

Every finding should answer:

- Where?
- What is wrong?
- Why does it matter?
- What must change?
- What evidence supports it?

Use the parent format:

```text
[P1] Title
Location
Problem
Impact
Required fix
Evidence
```

Do not write:

> consider improving this

without a concrete defect.

---

# 27. Avoid duplicate findings

If one root cause creates several symptoms, prefer one strong finding with affected locations.

Example:

Better:

> New `Requested` state is absent from all active-job filters, allowing double-booking.

instead of three separate findings for three specifications when the root cause and fix are the same coordinated omission.

Split findings only when fixes/risks are independent.

---

# 28. Avoid speculative findings

Do not file a defect solely because:

- a pattern is unfamiliar
- another architecture would be cleaner
- a hypothetical scale problem may exist someday
- a generic best practice says otherwise

Ground findings in:

- approved design
- current project convention
- concrete correctness/security/data risk
- plausible performance impact

---

# 29. PR review completion criteria

A branch is ready for approval when:

- approved behavior implemented
- no material missing work
- architecture boundaries respected
- authorization correct
- migration/data safe
- transactions/outbox correct
- high-risk behavior tested
- branch scope reviewable
- validation sufficiently green
- runtime verification is complete or correctly next in lifecycle

Remember:

`/pr-review` approval does not itself mean deployed or feature lifecycle complete.

---

# 30. Return contribution to parent review

When this skill is used to support `/pr-review`, return:

## Branch completeness
- expected items DONE/PARTIAL/MISSING

## Merge-risk findings
P0 → P1 → P2 → NIT.

## Specialist escalation
- which specialist is warranted
- why
- `None` if not needed

## Operational concerns
- migration/config/provider/release notes
- `None` if none

## Reviewability concerns
- unrelated scope/history/generated churn
- `None` if none

## Peer-review assessment

One sentence:

```text
The branch is complete and reviewable for the approved feature scope.
```

or:

```text
The branch has unresolved merge-risk issues for the approved feature scope.
```

The parent `/pr-review` command owns the formal:

```text
APPROVE
APPROVE WITH NITS
REQUEST CHANGES
```

verdict.

---

# Stop conditions

Return a design conflict instead of assuming intent when:

- API contract is unresolved
- authorization ownership is unresolved
- schema semantics are unresolved
- lifecycle behavior is unresolved
- matching/ranking policy is unresolved
- provider semantics are unresolved
- deployment/data-loss decision is unresolved
- prerequisite sequencing is unresolved

A peer reviewer validates approved intent; they do not invent it.
