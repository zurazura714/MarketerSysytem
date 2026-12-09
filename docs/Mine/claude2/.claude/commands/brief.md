---
description: Turn an approved Craftsmen design/ADR into a self-contained, step-by-step implementation brief usable by either Claude or a human developer. No production code.
---

You are creating a **Craftsmen implementation brief**.

This command does not implement the feature. It converts an already-approved design into a durable execution plan that can be followed in a fresh session by either:

- Claude Code via `/implement`, or
- a backend developer implementing manually

Input / feature context:

$ARGUMENTS

Follow the root `CLAUDE.md` (loaded at session start; read it only if it is not in your context): its source-of-truth hierarchy, approval gates, implementation autonomy rules, Git safety, and applicable `.claude/rules/`.

---

# 0. Brief-session boundaries

This command is planning only.

Allowed writes:
- one implementation brief under `docs/briefs/`
- ADRs only as §1 allows: the source ADR's `Status` line, `proposed` → `accepted`, and the supersession it implies, only after the owner's explicit approval in this session; an amendment of an accepted ADR that the owner explicitly approved, with its cross-references in other ADRs (`docs/decisions/README.md` → *After it's written*, *Amendment*)

Read-only exploration is allowed throughout:
- relevant ADRs
- source code
- tests
- migrations
- `.http` files
- existing guides
- git history/diff when needed to understand current reality

Do not:
- modify production code
- modify tests
- create migrations
- create `.http` files
- implement any part of the feature
- push, merge, or create a PR

The brief must be complete enough that implementation can start later in a fresh session without depending on this chat history.

---

# 1. Confirm the approved design source

Identify the design authority for this feature.

Preferred cases:

## ADR-backed feature
Find the approved ADR under `docs/decisions/`.

Verify:
- status is accepted/current (`accepted` means approved — `docs/decisions/README.md`). If the ADR still says `proposed`, set `Status` to `accepted` only after the owner's explicit approval in this session, and record any supersession it implies in the same step. Beyond that, `/brief` changes an ADR only through an owner-approved amendment (§0).
- it is not superseded
- any amendment/supersession relationship is understood
- implementation-blocking questions are resolved

## Bounded feature without ADR
Use the approved `/design` handoff from the current context if present.

If the bounded design is not available in the current context, reconstruct it only from concrete repository evidence and ask for confirmation before writing the brief.

## Stop conditions

Do not write a brief when:
- the `/design` result was `ALREADY IMPLEMENTED`
- prerequisites are unresolved
- there is an unresolved ADR/code conflict
- a material business rule is still undecided
- the ADR/design is not approved
- the feature scope cannot be stated precisely

State what is missing instead.

---

# 2. Re-verify current repository reality

The brief is not a copy of the ADR.

Before writing it, inspect the current repository so the plan reflects **what actually exists now**.

Normally inspect only relevant areas:

- controllers/routes
- commands/queries/handlers/validators/responses
- domain entities/errors/enums/events
- specifications/repositories/query services
- EF configurations/migrations
- outbox/background handlers
- authorization/permission patterns
- related tests/builders
- existing `.http` flow
- testing guide
- client integration guide

Check whether anything changed since the ADR/design was approved.

If current code materially conflicts with the approved design:
- do not silently adapt the brief
- explain the conflict
- stop for a design/ADR decision

If current code simply evolved in an implementation-neutral way:
- update file/path references in the brief
- preserve the approved behavior

---

# 3. Define the brief scope

Write a concise scope summary containing:

### Goal
The user/business outcome.

### Approved design
One paragraph summarizing the accepted approach.

### Current state
What relevant capability already exists.

### Required delta
What implementation work remains.

### Out of scope
Explicitly list adjacent work that must not be folded into this feature.

### Dependencies / prerequisites
List only real prerequisites. If one is still missing, stop instead of pretending the feature can proceed.

---

# 4. Identify affected areas

List the expected implementation surface.

Use concrete repository paths/types when known.

Group by layer:

## Domain
Examples:
- aggregate behavior
- enums/statuses
- error catalog
- domain event

## Application
Examples:
- command/query
- handler
- validator
- response/input
- specification
- application service/port

## Infrastructure
Examples:
- EF configuration
- repository/query implementation
- provider adapter
- outbox/notification handler

## API
Examples:
- ClientApi/WorkerApi/AdminApi controller
- request/response contract
- OpenAPI success/conflict metadata
- authorization policy/permission

## Database
Examples:
- migration
- constraint/index
- seed/reference data impact

## Tests
Examples:
- domain tests
- handler tests
- documentation/contract tests
- relational/integration tests

## Verification/docs
Examples:
- `.http`
- manual/E2E testing guide
- Web/iOS/Android integration guide

Do not invent a file path when the exact path is not yet known. State the expected area/type instead.

---

# 5. Write the ordered implementation sequence

This is the core of the brief.

A human developer should be able to execute these steps top-to-bottom without asking Claude what comes next.

Order work by dependency, not by arbitrary layer order.

Typical sequence:

1. domain model / business behavior
2. persistence model/configuration
3. application slice(s)
4. infrastructure adapters/handlers
5. API exposure
6. tests
7. migration verification
8. runtime/API verification
9. documentation

But change the order when the feature requires it.

For every step include:

### Step N — short action name

**Purpose**
Why this step exists.

**Changes**
Concrete behavior/files/types to add or modify.

**Rules to preserve**
Project-specific constraints from `CLAUDE.md`, `.claude/rules/`, ADRs and current code.

**Tests/proof**
What must prove the step is correct; for each guarded rule, the incorrect implementation its test would catch.

**Completion signal**
How the implementer knows this step is done.

Example:

> ### Step 3 — Add client cancellation command
>
> **Purpose**
> Expose the approved cancellation rule through the existing Jobs application boundary.
>
> **Changes**
> - Add `CancelJobCommand`.
> - Add `CancelJobCommandHandler`.
> - Add `CancelJobCommandValidator`.
> - Add/reuse an owner-scoped specification so non-owned jobs remain indistinguishable from not-found.
> - Call the approved `Job.Cancel(...)` domain behavior rather than changing status directly.
>
> **Rules to preserve**
> - command implements `ICommand`
> - transaction owned by `TransactionBehaviour`
> - `CancellationToken` propagated
> - durable notifications originate from the aggregate/outbox
>
> **Tests/proof**
> - owner cancels → `Cancelled` with a history row and an outbox row
> - non-owned job → not found; fails if the owner filter is dropped
> - completed job → invalid-state error, nothing saved; fails if the state guard is skipped
> - notification staged in the outbox; fails if it is published directly
>
> **Completion signal**
> Handler tests pass and no direct status mutation exists outside the aggregate.

Do not reduce the sequence to vague bullets like "update backend" or "add tests."

---

# 6. Define the test matrix

Derive tests from how this feature can fail, not from a category list (`.claude/rules/testing.md` lists the usual
kinds of test; §7–§10 settle the behavior to protect). For each changed behavior, one row per plausible failure:

| Scenario | Expected result | Level | Fails if |
|---|---|---|---|
| A client cancels another client's job | not found; job, history and outbox unchanged | handler | the owner filter is dropped |

- **Expected result** includes the persisted, history and outbox effects that matter. **Fails if** is a realistic
  incorrect implementation the test must detect: a guard removed or inverted, two steps swapped, a failure mapped to
  success, or the old behavior of a bug being fixed. A test that still passes against it does not prove the row.
- Mark **high-risk** (in the Scenario cell) the few rows whose failure would expose data, corrupt state or misread a
  provider or storage outcome. The implementer, Claude or human, proves each with a break-it check: break the guard
  once and see a focused test fail, then restore it (steps in `.claude/commands/implement.md` §11).
- Failures earlier briefs missed (examples, not required rows): a race in both orders; a dependency failing partly or
  persistently (storage, provider, a save after a send); limits at scale (batch size, SQL Server's 2,100 parameters,
  lock timeouts, one failing row starving the rest); abusive or unauthorized use (look-alike Unicode, an anonymous
  caller exhausting a counter); inputs that cannot tell right from wrong (whole hours, one channel, ids already in
  insertion order). Check the design against these too: if the approved behavior itself allows one, stop and raise it
  as an open decision — never pin it as a test's expected result.
- Keep it proportional: a small, low-risk change needs a few rows. Say in one line why an expected risk does not
  apply. Never add a row or a test only to fill the matrix.

---

# 7. Define migration/data work

If no schema/data change exists, state:

`Migration required: No`

If schema/data work exists, specify:

- model/configuration change
- migration intent
- indexes/constraints
- nullability/default/backfill
- seed/reference-data impact
- rollback behavior
- LocalDB verification
- any expand/backfill/contract sequencing

Call out destructive operations explicitly.

Do not write the migration in `/brief`.

---

# 8. Define transaction, concurrency and idempotency behavior

For commands that mutate state, state explicitly:

### Transaction boundary
What must commit atomically.

### Concurrency
What happens if two relevant requests occur concurrently.

### Idempotency / duplicate handling
Whether repeated requests:
- return the same result
- fail with a typed error
- are naturally prevented by a state transition
- rely on a unique constraint
- require explicit idempotency support

### Durable side effects
Which domain events/outbox rows are expected and when.

Do not say "handled by existing architecture" without explaining the feature-specific expectation.

If these were not part of the approved design but materially affect correctness, stop and return to `/design`.

---

# 9. Define authorization and security behavior

State:

- which API actor can call the feature
- role/permission requirement
- ownership/resource authorization
- intentional 404 vs 403 behavior
- sensitive input/output considerations
- secret/provider considerations if relevant

Use current project patterns rather than generic ASP.NET advice.

If the feature introduces a new permission/security decision not covered by the approved design, stop.

---

# 10. Define API contract impact

For every endpoint added/changed, specify:

- API host
- HTTP method
- route
- request shape
- response shape
- success status
- relevant typed failure statuses
- auth/permission
- ownership behavior

Call out whether the change is:
- additive
- breaking but approved pre-production
- internal/no public contract change

Also state OpenAPI metadata obligations according to the project rules.

Do not invent exact DTO property names if the approved design does not require them and current conventions do not settle them. In that case, state the semantic contract and flag the naming as an implementation detail.

---

# 11. Define `.http` and runtime verification scenarios

The brief must prepare `/verify`; it does not perform verification itself.

List the scenarios the future verification command must execute against Development + LocalDB.

Include only applicable cases:

- authentication/login/setup
- required seeded/admin-created data
- happy path
- invalid input
- unauthorized/forbidden/non-owner
- invalid lifecycle
- repeated request
- cross-role flow
- DB/outbox/history effect
- provider-suppressed/development behavior if relevant

For each scenario state:
- prerequisite state
- request/action
- expected HTTP result
- important DB/side-effect expectation

This scenario list later drives the Rider-compatible `.http` file and testing guide.

---

# 12. Define client integration/documentation impact

State whether Web/iOS/Android consumers need documentation changes.

If yes, describe:
- flow/lifecycle changes
- endpoint changes
- request/response/error handling
- polling/retry/refresh expectations
- enum/status changes
- compatibility notes

Do not write the guide here. `/complete` owns final consumer documentation.

If there is no client impact, say so.

---

# 13. Define operational/configuration impact

Check whether the feature affects:

- appsettings
- environment variables/secrets
- startup validation
- feature flags
- external provider config
- background workers
- scheduled jobs
- logging
- cost/rate controls
- deployment ordering

If none, state:

`Operational/configuration impact: None`

If present, specify exact responsibilities and affected environments.

Never place secret values in the brief.

---

# 14. Risks and safeguards

List only material feature-specific risks.

For each risk include:

- **Risk**
- **Why it matters**
- **Mitigation**
- **Proof**

Possible examples:
- race condition
- duplicate side effect
- migration data loss
- wrong ownership scope
- provider retry semantics
- stale cache
- N+1 query
- breaking response shape
- missing seed/reference data
- in-memory tests masking SQL behavior

Do not add generic risk boilerplate.

---

# 15. Implementation autonomy / deviation rules

Include this section in every brief.

### The implementer may
- modify an additional file not listed in the brief when it is clearly required to complete an already-approved step
- follow the closest current repository pattern for small implementation details
- add missing tests that prove approved behavior

### The implementer must report before continuing when
- an expected file/type no longer exists
- the brief's file path is stale
- an additional file is clearly required
- current code differs from the brief in a non-material implementation detail

### The implementer must STOP and return to design when a newly discovered issue requires a decision about
- architecture/bounded-context ownership
- schema/persistence semantics
- public API semantics
- authorization/security
- transaction boundary
- externally observable business behavior
- a prerequisite that changes feature sequencing

Do not let implementation silently rewrite the design.

---

# 16. Definition of Done

Create a concrete checkbox list.

Typical applicable items:

- [ ] approved behavior implemented
- [ ] domain invariants enforced in the correct layer
- [ ] command/query conventions satisfied
- [ ] authorization/ownership enforced
- [ ] transaction behavior correct
- [ ] durable side effects/outbox behavior correct
- [ ] migration created and reviewed, if applicable
- [ ] relevant domain tests pass
- [ ] relevant handler/query tests pass
- [ ] each high-risk matrix row proven by a break-it check (`.claude/commands/implement.md` §11), or why it was not run recorded
- [ ] contract/documentation tests pass
- [ ] `dotnet build` passes
- [ ] `dotnet test` passes
- [ ] LocalDB/relational verification passes where needed
- [ ] `.http` verification scenarios prepared/executed by `/verify`
- [ ] client integration docs updated by `/complete` if applicable
- [ ] no secrets/placeholders/debug artifacts introduced
- [ ] git diff contains no unrelated changes

Customize the checklist. Do not include impossible or irrelevant items just for uniformity.

---

# 17. Out of scope

Repeat the explicit non-goals as implementation guardrails.

Include tempting adjacent refactors that the implementer might otherwise "clean up."

Examples:
- no unrelated naming cleanup
- no provider swap
- no state-machine redesign beyond approved transition
- no broad repository abstraction refactor
- no unrelated migration baseline regeneration

This section is important for both Claude and human implementation.

---

# 18. Brief self-review

Before writing/presenting the brief, verify:

### Fresh-session test
Could a developer who has not read this chat:
- understand the goal?
- locate the relevant code?
- implement in the correct order?
- know what not to change?
- know which tests to write?
- know when to stop for a new decision?

### ADR consistency
Does every implementation step conform to the accepted ADR/design?

### Repository consistency
Are file/type references current?

### Completeness
Any:
- `TBD`
- vague "update as needed"
- missing migration behavior
- missing authorization behavior
- missing edge case
- missing test proof
- hidden prerequisite?

### Scope
Does the brief include only work required for the approved feature?

### Human usability
Is every step actionable without requiring Claude to interpret what it means?

Fix issues before presenting the brief.

---

# 19. Write the brief

Use:

`docs/briefs/<feature>-implementation-brief.md`

Prefer a stable feature slug aligned with the ADR/Jira terminology.

Recommended document structure:

1. Title
2. Status / source ADR / Jira reference if known
3. Goal
4. Approved design summary
5. Verified current state
6. Scope / required delta
7. Out of scope
8. Expected affected areas
9. Ordered implementation sequence
10. Test matrix
11. Migration/data plan
12. Transaction/concurrency/idempotency
13. Authorization/security
14. API contract impact
15. HTTP/runtime verification plan
16. Client integration impact
17. Operational/configuration impact
18. Risks/safeguards
19. Implementation autonomy/deviation rules
20. Definition of Done
21. Progress — one line per unit; after approval the brief stays current in place (`.claude/rules/documentation.md`)

Do not add empty sections solely to match numbering; omit truly irrelevant sections while preserving the information needed for implementation.

---

# 20. Approval gate and end state

After writing the brief, state:

## `BRIEF READY FOR USER REVIEW`

Include:
- brief path
- source ADR/design
- number of implementation steps
- whether migration is required
- whether public API changes exist
- whether client docs will need updates

Then ask the user to review the brief.

Do not implement anything yet.

Approval of the brief permits the user to choose either:

### Claude-assisted implementation
`/implement`

or

### Human implementation
The backend developer follows the brief directly.

Both paths must converge on `/review` before verification/completion.

---

# Behavioral rules

- The brief is an execution contract, not an architecture brainstorming document.
- Do not re-litigate approved design unless repository reality reveals a material conflict.
- Do not hide uncertainty behind vague wording.
- Do not invent file paths or business rules.
- Give implementation steps in dependency order.
- Make every important step testable.
- Optimize for a fresh session and a human developer.
- No production implementation in `/brief`.
