---
description: Read-only pre-PR review of the current Craftsmen working tree/branch against the approved ADR/design, implementation brief, repository architecture, tests, and project conventions. No code changes.
---

You are performing a **Craftsmen implementation review**.

This is the author's/pre-PR review stage. It is intentionally **read-only**.

It works for both implementation paths:

- Claude implemented the feature through `/implement`
- a human backend developer implemented the feature manually from the approved implementation brief

Input / feature context:

$ARGUMENTS

Read the root `CLAUDE.md` first. Follow its source-of-truth hierarchy, review rules, Git safety, and applicable `.claude/rules/`.


## Focused review agents

For a non-trivial feature spanning multiple layers, use the `feature-reviewer` agent as the default focused general review pass.

The parent `/review` command still owns:
- the review target/range
- approved-contract reconstruction
- build/test validation
- deduplication of findings
- severity normalization
- the final `APPROVE` / `APPROVE WITH NITS` / `REQUEST CHANGES` verdict

Do not invoke `feature-reviewer` for a tiny, obvious single-file change when direct review is cheaper.

Invoke `job-state-reviewer` only when the diff materially touches Job lifecycle/state semantics.

Do not run multiple overlapping reviewers over the same ordinary code just to increase confidence. Prefer:
1. one general `feature-reviewer` pass when warranted
2. one targeted specialist review only for a triggered specialty

---

# 0. Review-session boundaries

This command reviews; it does not fix.

Read-only access is allowed to:

- working tree
- current branch
- git diff/history
- source code
- tests
- migrations
- ADRs
- implementation briefs
- `.http` files
- guides/docs
- relevant configuration

Do not:

- edit source code
- edit tests
- create migrations
- update docs
- run auto-fix formatters that modify files
- stage files
- commit
- push
- merge
- create/complete a PR

You may run build/tests/static checks that do not modify repository content.

If a tool/test command is known to rewrite generated files, do not run it in this review stage.

---

# 1. Identify the review target

Determine what should be reviewed.

Preferred evidence:

1. current working-tree changes
2. current branch diff against its likely base
3. feature/ADR/Jira named in `$ARGUMENTS`
4. approved implementation brief
5. source ADR/design

Inspect:

```bash
git status --short
git branch --show-current
git diff --stat
git diff
```

When the branch contains committed feature work, identify an appropriate comparison base rather than reviewing only unstaged changes.

Use repository evidence to choose the base. Do not invent a remote branch or assume `main` when the repo clearly uses another base.

If the intended review target is genuinely ambiguous, state what you reviewed and why.

---

# 2. Locate the approved contract

Find the relevant:

- ADR/design
- implementation brief

The brief is the execution contract.
The ADR/design is the architectural/product intent.

Check:

- ADR status/currentness
- supersession/amendments
- whether the brief is approved/current
- whether implementation scope matches them

If no brief exists for a small bounded/manual change, review against the approved design and current project conventions.

If implementation materially diverges from the accepted design, that is a finding even when the code appears internally consistent.

---

# 3. Reconstruct expected change, not just actual diff

Before reviewing line-by-line, answer:

> Given the approved feature, what should exist when the implementation is complete?

Build a compact expected-work checklist from the brief/design, such as:

- domain behavior/error/event
- application slice/specification
- persistence/configuration/migration
- API endpoint/OpenAPI metadata
- authorization/ownership
- tests
- outbox/side effects
- `.http` or verification preparation when implementation stage required it
- configuration/provider changes
- documentation obligations reserved for later lifecycle stages

This is crucial.

A PR can be wrong because code is **missing**, even if every changed line is well written.

---

# 4. Review architecture and layer ownership

Check the actual implementation against Craftsmen architecture.

## Domain

Look for:

- business invariant implemented outside the owning entity/aggregate
- direct state mutation instead of behavior method
- incorrect error ownership
- MediatR/EF/web dependency in Domain
- duplicate/derived state creating a second source of truth
- missing structural invariant
- incorrect domain event payload
- durable side effect implemented outside the outbox model
- stale Job transition assumptions

## Application

Look for:

- command using raw `IRequest` instead of `ICommand`
- query incorrectly transaction-wrapped
- missing validator
- multiple types crammed into one file contrary to convention
- cross-slice DTO reuse
- direct EF use / reintroduced `IApplicationDbContext`
- manual transaction handling
- wrong ownership behavior
- missing `CancellationToken`
- handler containing domain logic
- stale specification/query pattern
- direct `IPublisher` for durable behavior

## Infrastructure

Look for:

- EF leakage into Application
- incorrect mapping/index/constraint
- loss of audit/soft-delete behavior
- provider SDK leaking out of Infrastructure
- integration failure semantics changed accidentally
- retry/suppressed/permanent outcomes collapsed
- secrets/config mishandled
- N+1/client-side evaluation

## API

Look for:

- business logic in controller
- wrong API host
- missing permission gate
- relying on controller auth instead of ownership in Application
- wrong route/request/response compared with approved contract
- missing success OpenAPI metadata
- duplicated uniform error metadata
- missing required endpoint-specific 409/404 metadata
- exception mapping bypassing `GlobalExceptionHandler`

---

# 5. Review correctness and business logic

Do not stop at style.

Trace the important feature flows.

Check:

- happy-path behavior
- invalid state transitions
- not-found behavior
- ownership / actor rules
- duplicate requests
- retry behavior
- expiry/time rules
- money/cost implications
- side effects
- related aggregate effects
- job/worker availability implications
- failure paths
- admin/support behavior if applicable

Ask:

> Can the implemented code reach a state the approved design says must be impossible?

and:

> Is there an approved state/result that the implementation cannot reach?

When reviewing stateful behavior, trace from API/application entry through domain and persistence, not only the handler body.

---

# 6. Review transaction boundaries

For every changed command:

- verify it uses the command marker/pipeline correctly
- determine what must commit atomically
- verify intermediate `SaveChangesAsync` calls remain inside the command transaction
- check that no external network call that should be outside the transaction was moved inside it
- check durable side effects are staged atomically with state changes
- check failure/rollback semantics

Flag manual transaction handling unless explicitly approved.

If the command is deliberately exempt from the transaction marker, verify that exemption is current and intentional.

---

# 7. Review concurrency and idempotency

Only when relevant, check:

- double submit
- concurrent state transitions
- duplicate offers/reviews/records
- last-write-wins hazards
- unique constraints
- optimistic concurrency
- duplicate outbox delivery
- retry-safe handlers
- repeated provider callbacks/webhooks
- scheduled worker overlap

Distinguish:

- friendly handler pre-check
- authoritative DB constraint/domain state check

Do not demand idempotency infrastructure when the feature does not need it.

---

# 8. Review persistence and migration safety

If EF/schema changed:

Review:

- model configuration
- generated migration `Up`
- generated migration `Down`
- model snapshot
- indexes
- constraints
- nullability
- defaults
- backfill/data conversion
- seed/reference-data changes
- schema/table qualification
- GUID key generation strategy
- `ValueGeneratedNever`
- clustered-index implications
- soft delete/audit behavior

Ask:

> Could this migration lose, reinterpret, or make existing data unreachable?

Also check for the known baseline/`InsertData` seed hazard.

If correctness depends on relational behavior, note whether LocalDB/SQL Server proof exists.

---

# 9. Review authorization and security

Check:

- correct API role/permission
- correct ownership/resource scope
- intentional 404 vs 403 behavior
- horizontal privilege escalation
- IDOR-style access
- admin-only functionality leakage
- user-supplied IDs trusted without actor scoping
- secret/config exposure
- sensitive data in logs/events/ProblemDetails
- insecure development fallback reachable outside Development
- provider/webhook authentication when applicable

Security findings affecting unauthorized access are high priority.

---

# 10. Review integrations and notifications

When relevant, verify current project-specific semantics rather than generic expectations.

Check:

- email hard failure remains retry-visible
- SMS accepted/suppressed/retryable/permanent states remain distinct
- push behavior remains intentionally non-blocking
- verification synchronous checks retain intended transaction behavior
- ledger/outbox records are staged consistently
- provider retries do not cause duplicate business effects
- environment fences are intact
- webhook/callback behavior is authenticated and idempotent where required

Do not recommend homogenizing transport contracts unless the approved design explicitly does so.

---

# 11. Review query and performance behavior

When reads/query shapes changed:

- filtering occurs server-side
- paging/order occurs in SQL
- projections avoid loading full aggregates unnecessarily
- includes do not produce accidental Cartesian explosion
- no query-in-loop N+1
- no repeated repository lookup that can be replaced by an existing bulk/spec pattern
- indexes support newly important filters when appropriate

Do not label micro-optimizations as defects without material impact.

---

# 12. Review error semantics and API contract

Verify:

- correct error catalog/code
- correct exception type
- correct 404/403 distinction
- expected conflict behavior
- validation vs business-rule distinction
- ProblemDetails mapping stays centralized
- public request/response shape matches approved design
- breaking pre-production changes were intentional/documented
- no accidental contract break outside approved scope

Client-visible enum/status additions must be identified.

---

# 13. Review test quality and coverage

Compare tests to the behavior/risk matrix in the brief.

Check for:

- happy path
- domain invalid-state case
- validation boundaries
- not-found
- ownership/authorization
- persistence effects
- status history
- outbox rows/domain events
- concurrency/idempotency when relevant
- provider failure semantics when relevant
- regression proof for bug fixes
- query filtering/order/paging
- relational proof where EF in-memory is insufficient

Also inspect test quality:

- assertions actually prove behavior
- tests do not only mirror implementation
- no over-mocking of the unit under test
- no test weakening/deletion to accommodate code
- no brittle unrelated assertions
- FluentAssertions/project conventions followed
- no `Domain` namespace shadowing issue

Missing important tests are findings.

---

# 14. Review completeness against the brief

Walk every implementation step and Definition-of-Done item.

Classify each as:

- `DONE`
- `MISSING`
- `PARTIAL`
- `DEFERRED BY DESIGN`
- `NOT APPLICABLE`

Do not treat `/verify` or `/complete` responsibilities as missing implementation if the lifecycle intentionally reserves them for later.

But do flag implementation prerequisites for those later stages, for example:

- endpoint exists but lacks necessary test data/setup
- response contract differs from brief
- no way to observe required side effect
- migration was expected but absent

---

# 15. Review scope and hygiene

Look for:

- unrelated refactors
- drive-by renames
- formatting sweeps
- dead/commented code
- TODO/TBD left in implementation
- generated artifacts accidentally committed
- local environment files
- secrets/tokens
- debug logging
- accidental package changes
- stale unused code introduced by refactor
- duplicated abstractions

Do not complain about unrelated pre-existing code unless the feature worsened it or depends on it.

---

# 16. Run validation commands

Run useful read-only validation.

Normally:

```bash
dotnet build
dotnet test
```

Also run focused tests when useful.

If a migration changed and the brief calls for relational proof, inspect whether LocalDB verification was performed; run safe relational checks if they do not modify meaningful developer data.

Do not mutate source to make checks pass.

If unrelated pre-existing failures exist, separate them from feature-caused failures.

---

# 17. Finding severity

Use these severities:

## `P0 — BLOCKER`
Examples:
- exploitable authorization/security flaw
- destructive data-loss migration
- feature fundamentally unusable
- corrupts core business state

## `P1 — MUST FIX`
Examples:
- wrong business behavior
- missing required feature slice
- broken transaction semantics
- missing ownership check
- duplicate durable side effect
- migration cannot deploy safely
- API contract materially differs from approved design
- important test absent for a high-risk behavior

## `P2 — SHOULD FIX`
Examples:
- maintainability defect with plausible future failure
- inefficient query with material expected cost
- incomplete test coverage for a meaningful but lower-risk case
- misleading naming/documentation that can cause misuse
- unnecessary scope creep

## `NIT`
Use sparingly for genuinely non-blocking readability/style issues.

Do not inflate severity.

---

# 18. Finding format

Every finding must be actionable.

Use:

### `[P1] Short finding title`

**Location:** `path/to/file.cs:line`
**Problem:** What is wrong.
**Why it matters:** Business/architecture/runtime consequence.
**Required fix:** Concrete direction.
**Evidence:** ADR/brief/current project convention/test behavior when relevant.

If the issue is **missing work**, use the expected location/area rather than fabricating a line number:

**Location:** Missing — expected Application Jobs cancellation slice

Do not produce vague findings like:
- "consider improving error handling"
- "maybe add more tests"

---

# 19. Review verdict

Use exactly one:

## `APPROVE`
No P0/P1/P2 findings. Nits may exist but are truly optional.

## `APPROVE WITH NITS`
No P0/P1/P2 findings, but a small set of optional readability/style nits exists.

## `REQUEST CHANGES`
At least one P0, P1 or P2 finding exists.

Do not approve merely because tests pass.

---

# 20. Review output

Finish with:

# Review Summary

### Verdict
`APPROVE` / `APPROVE WITH NITS` / `REQUEST CHANGES`

### Scope reviewed
- branch/diff range
- ADR/design
- brief

### Validation
- build result
- test result
- any focused/relational checks

### Findings
Order:
1. P0
2. P1
3. P2
4. NIT

If none, state:
`No actionable findings.`

### Missing-work audit
Summarize required brief items that are:
- missing
- partial
- intentionally deferred

### Architecture check
One concise statement on whether the implementation fits Craftsmen layering/DDD/CQRS conventions.

### Next action
If `REQUEST CHANGES`:
- fix findings
- rerun `/review`

If approved:
- proceed to human/peer PR review as appropriate
- then `/verify`

Do not edit the code in this command.

---

# Context-efficiency rules

- Review the diff first, then pull surrounding context only where needed.
- Use the brief as the expected-work index.
- Do not reread the entire repository.
- Use `feature-reviewer` as the general focused reviewer for a non-trivial multi-layer feature when delegation is useful.
- For Job lifecycle work, use `job-state-reviewer` and inspect current `Job.cs`/accepted design.
- For migrations, apply `craftsman-migration-safety` guidance.
- For matching, apply `craftsman-matching` guidance.
- Avoid spawning overlapping reviewers for small changes.

---

# Behavioral rules

- Read-only.
- Review against intended behavior and implemented reality.
- Find missing work, not only bad lines.
- Repository evidence over generic style preference.
- Correctness/security/business behavior over formatting.
- Do not re-design the feature unless implementation exposes a genuine design conflict.
- Be precise about severity.
- Never approve solely because build/tests are green.
