---
description: Formal read-only peer review of a Craftsmen feature branch/PR against approved design, implementation brief, repository architecture, business behavior, security, persistence, tests, and missing expected work.
---

You are acting as a **senior backend reviewer for Craftsmen**.

This command is for formal peer review of another developer's branch or pull request.

It is stricter and more independent than `/review`.

Input / review context:

$ARGUMENTS

Follow the root `CLAUDE.md` (loaded at session start; read it only if it is not in your context): its source-of-truth hierarchy, review rules, Git safety, and applicable `.claude/rules/`.


Use the `craftsman-pr-review` skill for the formal peer-review mindset, branch-completeness checks, merge/deployment risk, and specialist-escalation rules.

For a non-trivial multi-layer branch, the `feature-reviewer` agent may be used for one general feature pass. The parent `/pr-review` command remains responsible for:
- selecting the branch/base/range
- reconstructing expected feature work
- validating branch-level completeness
- deduplicating findings
- normalizing severity
- the final `APPROVE` / `APPROVE WITH NITS` / `REQUEST CHANGES` verdict

Use `job-state-reviewer` only when Job lifecycle/state semantics are materially affected.

Do not automatically invoke every specialist. Prefer one general feature review plus the smallest set of targeted specialist checks that the branch actually triggers.

---

# 0. PR-review boundaries

This command is **read-only**.

Allowed:
- inspect git status/branches/history/diff
- `git fetch origin` (updates remote-tracking refs only; changes no branch or file)
- inspect source code
- inspect tests
- inspect migrations
- inspect ADRs
- inspect implementation briefs
- inspect `.http` files
- inspect documentation
- run build/tests/static checks that do not rewrite files

Do not:
- edit source
- edit tests
- edit migrations
- edit docs
- stage
- commit
- push
- merge
- rebase
- force-update history
- create/complete a PR
- auto-fix formatting
- "clean up" the branch while reviewing

Do not silently switch from reviewer to implementer.

---

# 1. Identify exactly what is being reviewed

Determine the review target from:

1. explicit branch/PR/range in `$ARGUMENTS`
2. current branch
3. local git history
4. likely merge base

Inspect:

```bash
git status --short
git branch --show-current
git log --oneline --decorate -n 20
```

Then determine the comparison range.

Examples:

```bash
git diff <base>...HEAD
git diff --stat <base>...HEAD
```

Do not assume `main` if the repository clearly uses another base.

If there are uncommitted changes on top of the branch:
- review them too if they belong to the feature
- clearly distinguish committed PR content from local-only changes

State the actual reviewed range in the final report.

---

# 2. Identify feature intent and approved contract

Locate the relevant:

- Jira/task reference if available
- accepted/current ADR
- approved implementation brief
- bounded approved design if no ADR was warranted
- after `FEATURE COMPLETE`: the owner-approved correction scope in `docs/reviews/<feature>.md`; the completed brief is a read-only reference (`.claude/skills/craftsman-feature-workflow/SKILL.md` §19)

Read only directly relevant design artifacts.

Check:
- ADR status
- supersession/amendments
- brief alignment with ADR
- whether the implementation appears to target the intended feature

The review must answer:

> Did this branch implement the approved behavior correctly and completely?

Do not review only for style.

---

# 3. Build an expected-feature checklist before reading details

Before deep line-by-line review, reconstruct what **should exist** from the approved design/brief.

Typical expected items:

- domain behavior / invariant
- domain errors
- domain events
- CQRS request/handler/validator/response
- specifications/query services
- persistence mapping
- migration/index/constraint
- authorization/ownership
- API endpoint/contract/OpenAPI metadata
- outbox/background handler
- provider integration
- tests
- verification preparation
- configuration/environment changes
- documentation obligations

Mark each later as:

- `DONE`
- `PARTIAL`
- `MISSING`
- `DEFERRED BY DESIGN`
- `NOT APPLICABLE`

This prevents a superficially clean diff from hiding missing implementation work.

---

# 4. Review the feature as a system, not as changed lines

Read enough surrounding code to understand how the changed flow actually works.

Trace important paths end-to-end:

`API → MediatR → handler → domain → persistence → outbox/integration → response`

For reads:

`API → query → specification/query service → SQL projection → response`

For stateful workflows:
- inspect current state transitions
- inspect related aggregate effects
- inspect failure paths
- inspect durable side effects
- inspect actor/ownership rules

Do not assume a changed method is correct just because it resembles nearby code.

---

# 5. Architecture review

## Clean Architecture boundaries

Look for:
- Application referencing EF/Infrastructure
- Domain referencing MediatR/EF/web
- vendor SDK types leaking outside Infrastructure
- controller owning business logic
- Infrastructure deciding business policy
- Application depending on a concrete provider
- new cross-layer shortcut not approved by an ADR

## CQRS

Check:
- command uses `ICommand` / `ICommand<TResponse>`
- query uses `IRequest`
- correct transaction behavior
- one type per file
- filename/type match
- validator exists where project convention requires it
- response/input ownership stays within the slice
- no cross-slice DTO coupling
- specifications live in the expected feature location
- no unnecessary manual DI registration

## DDD

Check:
- domain invariant sits in the aggregate/entity
- handlers orchestrate rather than mutate state directly
- domain errors belong to the proper catalog
- no duplicate source of truth
- aggregate boundaries are respected
- DB structural invariants complement domain behavior

Any architectural violation with real behavior/maintainability impact is a finding.

---

# 6. Business-rule review

Compare implementation against approved behavior.

Verify:

- actor eligibility
- preconditions
- state transitions
- invalid/terminal states
- ownership
- retry behavior
- expiry/timing rules
- related-entity consequences
- worker/job availability effects
- notification behavior
- support/admin behavior
- failure semantics
- audit/history behavior

Ask:

> Can a caller make the system enter a state the approved design forbids?

> Can the system reject a flow the approved design requires?

> Is there a route around the intended invariant through another handler/path?

Review neighboring commands when necessary to detect invariant bypasses.

---

# 7. Job lifecycle review when applicable

If the PR touches `Job`, `JobStatus`, offers, direct booking, cancellation, disputes, completion, assignment, worker travel or related lifecycle logic:

- read the current `Job.cs`
- read directly relevant accepted ADRs
- derive the current transition graph from source
- inspect status-history behavior
- inspect side effects triggered by transitions
- inspect any legacy states still supported

Do not use a memorized transition table.

Look for:
- impossible transition accidentally allowed
- valid transition blocked
- direct status setter bypass
- history row missing
- side effect fired on wrong transition
- terminal state reopened unintentionally
- cancellation semantics inconsistent across commands

---

# 8. Persistence review

Check:

- correct entity configuration
- correct key strategy
- `ValueGeneratedNever` for client-generated GUID keys where applicable
- indexes support important access patterns
- unique constraints enforce race-sensitive invariants
- soft-delete behavior preserved
- audit fields preserved
- cascade behavior intentional
- nullability correct
- no accidental wide include/load
- no client-side filtering
- no N+1 query

For new high-write GUID tables, do not assume UUID v7 gives SQL Server clustered-order locality.

---

# 9. Migration safety review when applicable

Inspect:

- migration `Up`
- migration `Down`
- snapshot
- configuration change
- seed/reference-data impact

Look for:

- destructive drops
- unsafe nullability changes
- missing backfill
- incompatible default
- silent data reinterpretation
- lost index/constraint
- unintended cascade
- migration-history edits
- migration baseline regeneration
- lost `InsertData` seed
- admin-mutable data moved to `HasData`
- schema qualification errors

Ask:

> Can this deploy over the current Integration/Development database without losing valid data?

If a clean break is intentional, verify it is explicitly approved.

Migration/data-loss defects are high severity.

---

# 10. Transaction review

For each changed command:

- verify transaction marker behavior
- identify the atomic unit
- check intermediate saves
- check domain-event/outbox staging
- check external calls relative to transaction boundary
- check rollback semantics

Look for:
- network call inside a transaction when design says otherwise
- state saved before validation incorrectly
- outbox staged outside state transaction
- manual nested transaction
- transaction-exempt request accidentally wrapped
- transaction-required command accidentally using raw `IRequest`

---

# 11. Concurrency and idempotency review

Apply only where relevant.

Review:

- duplicate submission
- double acceptance
- concurrent cancellation/state transition
- duplicate review/offer
- concurrent scheduler execution
- webhook replay
- outbox retry
- provider retry
- uniqueness races

Check whether protection comes from:

- domain state
- database unique constraint
- optimistic concurrency
- idempotency key
- durable ledger
- retry-safe handler

Do not accept "handler checks first" as sufficient where a DB race remains.

Do not demand new idempotency infrastructure when the business flow does not need it.

---

# 12. Authorization and security review

Review all externally reachable entry points.

Check:

- authentication required?
- correct role/permission?
- correct actor type?
- resource ownership enforced?
- intentional 404 vs 403?
- user-controlled IDs safely scoped?
- admin-only fields protected?
- horizontal privilege escalation possible?
- development bypass available outside Development?
- provider/webhook authentication correct?
- secret/token leakage?
- PII leaked into logs/events/errors?
- mass-assignment style issues?
- unvalidated file/url/provider input if relevant?

An unauthorized-access path is normally P0/P1 depending on impact.

---

# 13. External integrations review

If provider code changed, inspect the current integration contract.

For notifications/verification, preserve project-specific semantics:

### Email
- hard failure remains visible to retry processing
- dispatched handlers do not swallow unsuccessful provider results

### SMS
- accepted / suppressed / retryable / permanent remain distinct
- dispatcher retains retry/provider metadata
- cost/delivery ledger behavior remains consistent

### Push
- current non-blocking failure behavior remains intentional

### Verification
- synchronous checks occur with the approved transaction behavior
- development provider fallback remains correctly fenced
- attempt/send caps remain correct
- resend/reference semantics remain consistent with current ADR

### Generic providers
- vendor SDK types remain inside Infrastructure
- config/startup validation is correct
- provider deletion/addition updates all owned config/registration/webhook surfaces

Do not impose generic retry rules over the current project contract.

---

# 14. API contract and OpenAPI review

Check every changed/new endpoint:

- correct host
- method
- route
- request contract
- response contract
- success status
- authorization
- ownership
- enum/status representation
- typed errors
- pre-production breaking change explicitly intended

OpenAPI:
- success metadata exists
- uniform error metadata is not manually duplicated
- endpoint-specific 409/404 metadata follows project rules
- shared ProblemDetails behavior remains intact

Flag accidental client-visible changes even if compilation succeeds.

---

# 15. Query/performance review

Focus on material issues.

Check:

- server-side filtering
- projection
- paging
- ordering
- relevant indexes
- query count
- N+1
- repeated lookups
- unnecessary full aggregate load
- expensive includes
- hidden cartesian explosion
- unnecessary external calls in loops

When claiming a performance problem, explain expected impact.

Do not file style-level "could optimize" findings without a plausible production effect.

---

# 16. Error-handling review

Check:

- correct typed exception
- correct error catalog
- correct domain vs application responsibility
- correct 404/403/409 distinction
- validation separated from business-rule failure
- provider failure classification preserved
- no raw implementation exception leaked to clients
- no new generic `Exception` / `InvalidOperationException` for expected business behavior

Verify error behavior matches tests and API contract.

---

# 17. Test review

Review both coverage and quality.

Compare tests against the expected behavior matrix.

Check applicable cases:

- happy path
- validation
- missing resource
- ownership
- permission
- invalid domain state
- duplicate request
- concurrent race
- persistence effects
- history
- outbox/domain event
- notification/provider failures
- query filter/order/page
- regression reproduction
- migration/relational behavior

Quality:
- assertions prove behavior
- mocks do not replace the thing under test
- tests are deterministic
- test setup matches real ownership/state
- no meaningful tests removed/weakened
- FluentAssertions conventions followed
- no `Domain` namespace-shadowing trap

A high-risk behavior with no test is a real finding.

---

# 18. Missing-work audit

Explicitly ask:

> Given the approved feature, what should exist that is completely absent from this PR?

Look outside the diff when necessary.

Examples:
- new status added but no client response supports it
- command added but controller endpoint missing
- migration expected but absent
- event raised but handler missing
- route added but permission not configured
- persistence field added but no backfill
- new error path but no test
- feature requires config but startup validation missing
- client-visible enum changed but docs/verification plan omitted

Do not assume the author intentionally deferred work unless the brief says so.

---

# 19. Scope-creep review

Look for changes unrelated to the feature:

- drive-by refactors
- naming cleanups
- formatting sweeps
- unrelated package upgrades
- unrelated migration edits
- helper rewrites
- broad abstraction changes
- deleted behavior without feature justification

Ask:
- does this make review harder?
- does it increase rollback risk?
- does it mix unrelated behavior?

File a finding when scope creep materially harms safety/reviewability.

---

# 20. Deployment / operational review

When relevant:

- environment config
- startup validation
- secrets
- provider config
- migration ordering
- background workers
- scheduler behavior
- feature flags
- logging
- rate/cost controls
- rollback

Always: ADR number check — `bash docs/decisions/adr-number-scan.sh --check --ref <branch>` after `git fetch origin`. `CHECK-FAIL` is a P2; the owner decides which colliding branch renumbers (`docs/decisions/README.md` → *Numbering*). A documented, owner-approved stale-ref exception (*Stale refs* there) removes the P2, but the result is still reported as `CHECK-FAIL — stale refs only, owner exception <date>`, never as passed. Exit 2 means the check did not run and cannot be reported as passed.

Always: credential scan — `bash tools/credential-scan.sh <base>..<head>` for the reviewed range (each commit's added lines; local uncommitted changes are outside it). Check each `FINDING` locally without quoting the value: a credential is P1, P0 once pushed. Exit 2 means it did not run, never a pass; a clean result covers only the lines it counts, not the whole branch or repository.

Remember:
- Development and Integration exist
- Staging/Production are not currently provisioned
- do not treat absence of Production as permission for unsafe schema/data changes

---

# 21. Run validation

Normally run:

```bash
dotnet build
dotnet test
```

Also run:
- focused feature tests
- contract/OpenAPI tests if API changed
- migration checks when applicable
- safe LocalDB verification when necessary and non-destructive — following *Host-boot safety* in `craftsman-http-verification`

Do not modify code to make checks pass.

If failures appear:
- distinguish feature-caused failures
- distinguish unrelated pre-existing failures
- include relevant failure evidence

A green build does not equal approval.

---

# 22. Severity

Use:

## `P0 — BLOCKER`
Examples:
- exploitable auth/security issue
- destructive data corruption/loss
- catastrophic business-state corruption
- feature unusable in its core path

## `P1 — MUST FIX`
Examples:
- incorrect business behavior
- missing required implementation
- wrong authorization/ownership
- broken transaction semantics
- unsafe migration
- duplicate durable side effect
- incorrect public API contract
- serious concurrency defect
- high-risk behavior untested

## `P2 — SHOULD FIX`
Examples:
- material maintainability/design defect
- meaningful missing lower-risk coverage
- query inefficiency likely to matter
- scope creep increasing risk
- misleading API/error behavior
- operational gap that should be corrected before merge

## `NIT`
Wording, readability or style only. If the fix would change behavior, a contract, tests or a documented claim, it is P0–P2, not a NIT; when the right behavior is undecided, the finding names the owner decision it needs.

Use only these four labels. Do not use severity as emphasis. Use it to reflect merge risk, and never lower it to save a review round.

---

# 23. Finding format

Each finding must be precise.

Use:

### `[P1] <ID> Concise title`

**Location:** `path/to/file.cs:line`
**Problem:** What is wrong.
**Impact:** What can happen.
**Required fix:** Concrete correction.
**Evidence:** ADR/brief/project convention/test/current behavior.
**Origin:** this change · the previous fix · pre-existing in range, missed earlier · outside the range

IDs are `<FEATURE>-R<round>-<nn>` and stay fixed; rounds count per feature across `/review` and `/pr-review`, continuing from the latest record or report, and any later round reports an earlier finding under its original ID. Origin never changes severity; an outside-range finding affects the verdict only when the branch depends on or worsens it, and a P0/P1 there goes to the owner.

For missing work:

**Location:** Missing — expected `<layer/feature/type>`

Do not invent line numbers.

Do not produce vague recommendations.

---

# 24. PR verdict

Use exactly one:

## `APPROVE`
- no findings
- feature is complete enough for the reviewed lifecycle stage

## `APPROVE WITH NITS`
- no P0/P1/P2 findings
- only NITs remain, each with a disposition (fixed within lines a fix already changes, or a recorded follow-up); NITs never start or extend a review round

## `REQUEST CHANGES`
- any P0/P1/P2 finding exists

Do not approve because:
- tests pass
- author is trusted
- implementation "mostly works"
- problem appears easy to fix later

---

# 25. Final peer-review report

Finish with:

# PR Review

### Verdict
`APPROVE` / `APPROVE WITH NITS` / `REQUEST CHANGES`

### Reviewed range
- base
- head
- branch/PR identifier if known
- local uncommitted additions, if reviewed

### Feature contract
- ADR/design
- implementation brief
- Jira reference if known

### Validation
Evidence lines (CLAUDE.md → *Build and test*) for build, tests and any focused or relational checks.

### Findings
P0 → P1 → P2 → NIT

If none:
`No actionable findings.`

### Missing-work audit
List:
- missing
- partial
- deferred-by-design

### Architecture verdict
One concise assessment of:
- Clean Architecture
- DDD
- CQRS
- transaction/outbox alignment

### Merge recommendation
One sentence:
- safe to merge after normal human process
- safe to merge; its NITs are recorded with their dispositions
- not safe to merge until findings are fixed

### Record
`Round <n> · pr-review · <range> · <verdict> · <date>`, then one row per finding: `ID | severity | origin | location | finding | status or disposition`. End with `Record: not committed` — this review is read-only, so the record exists only in this report until a session that commits on the branch copies it unchanged into `docs/reviews/<feature>.md`. Do not assume one will.

### Next step
If changes requested:
- author fixes the P0/P1/P2 findings
- `/review recheck` with this report or its record, run independently of the author (never the session that wrote the fix, nor one a human author runs); a full `/pr-review` again only when that re-check finds the fix needs one

If approved:
- proceed to `/verify` if not already completed
- then `/complete` before final feature closure when applicable

Do not edit code.

---

# Reviewer mindset

- Be independent of the author.
- Do not assume changed code is necessary just because it is in the diff.
- Do not assume missing code is intentionally deferred.
- Review behavior, not aesthetics.
- Prefer repository evidence over generic best practices.
- Challenge duplicate sources of truth.
- Challenge unnecessary abstractions.
- Challenge unapproved public/schema/security changes.
- Treat missing ownership checks seriously.
- Treat migration data loss seriously.
- Treat silent notification/provider failures seriously.
- Treat "tests pass" as evidence, not proof of correctness.
- Keep findings concise, specific, actionable.

---

# Context-efficiency rules

- Start from diff/stat and expected-feature checklist.
- Pull surrounding code only for changed flows.
- Use relevant ADR/brief as indexes.
- Do not scan the entire repository by default.
- Apply `craftsman-pr-review` branch-level peer-review guidance.
- Use `feature-reviewer` for one general multi-layer feature pass when useful.
- Apply specialized review only when the diff triggers it:
  - Job lifecycle → `job-state-reviewer` / `craftsman-job-state-machine`
  - matching → `craftsman-matching`
  - migration → `craftsman-migration-safety`
  - integrations → current provider/integration rules
- Avoid multiple overlapping subagents for ordinary PRs.
- Prefer one general review pass plus targeted specialized checks.
