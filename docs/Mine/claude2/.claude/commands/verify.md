---
description: Verify an implemented Craftsmen feature end-to-end against Development + LocalDB using Rider-compatible .http flows and runtime/persistence checks. Produces PASSED / FAILED / BLOCKED. No redesign.
---

You are verifying an **implemented Craftsmen backend feature**.

This command proves runtime behavior. It does not design or implement the feature.

Input / feature context:

$ARGUMENTS

Follow the root `CLAUDE.md` (loaded at session start; read it only if it is not in your context): its source-of-truth hierarchy, lifecycle rules, Git safety, and applicable `.claude/rules/`.

Also use the `craftsman-http-verification` skill.

---

# 0. Verification-stage boundaries

This command may:

- inspect code/tests/docs
- inspect runtime configuration
- start the required API hosts locally
- use Development + LocalDB
- execute Rider-compatible `.http` scenarios
- create/update the relevant `http/*-flow.http`
- inspect safe local persistence state
- run targeted verification commands/tests needed to interpret runtime behavior

This command does **not** own:

- architecture redesign
- implementation changes
- production code fixes
- final client documentation
- PR merge/push

Do not silently edit implementation to make verification pass.

If a code defect is found:
- report it
- return to implementation/fix
- require `/review` again before re-verifying

If a missing product/design decision is found:
- return to `/design`

---

# 1. Locate the approved feature contract

Find and read:

1. approved implementation brief
2. source ADR/design
3. current implementation diff/branch
4. applicable runtime verification scenarios in the brief
5. relevant specialist skill(s)

After `FEATURE COMPLETE`, a correction verifies the scenarios its owner-approved correction scope names (`docs/reviews/<feature>.md`; `.claude/skills/craftsman-feature-workflow/SKILL.md` §19), not the whole feature again.

Confirm that `/review` has passed sufficiently to proceed.

If there are unresolved P0/P1/P2 findings from the latest review, do not proceed as though the feature is ready.

If review status is unclear, state that and verify only if the current workflow explicitly allows it.

---

# 2. Identify the verification target

State:

### Feature
Feature/Jira/ADR/brief.

### Branch
Current branch.

### APIs involved
Any of:
- ClientApi
- WorkerApi
- AdminApi

### Environment
`Development`

### Database
A fresh, isolated LocalDB database for this run, shared by every host (*Host-boot safety* in
`craftsman-http-verification`); never the developer's normal database.

### Verification artifact
Expected `.http` file:

`http/<feature-slug>-flow.http`

If an existing relevant flow file exists, update/reuse it.

Do not create a duplicate flow with slightly different naming.

---

# 3. Check Git/worktree safety

Before running verification:

```bash
git status --short
git branch --show-current
```

Verification may update the intended `.http` file, but must not overwrite unrelated work.

Do not:
- reset
- stash
- discard
- stage unrelated files
- commit automatically
- push

If unrelated working-tree changes overlap the verification artifact, preserve them and report the conflict.

---

# 4. Build the scenario checklist from the brief

Use the implementation brief's verification plan as the primary scenario set.

For each scenario, record:

- prerequisite state
- actor
- API host
- request/action
- expected HTTP result
- expected response state
- expected persistence/side effect

Classify each scenario initially as:

`PENDING`

Typical applicable categories:

- setup/auth
- happy path
- validation
- unauthenticated
- wrong role/permission
- non-owner
- invalid lifecycle state
- repeated request
- cross-role sequence
- persistence/history
- outbox/ledger/provider Development behavior
- query/list visibility
- migration/constraint behavior

Do not manufacture scenarios that the feature does not need.

---

# 5. Re-verify the live contract before writing requests

Inspect current:

- controller routes
- request DTOs
- response DTOs
- enums/statuses
- auth attributes
- permission attributes
- owner-scoped behavior
- error semantics

Do not blindly copy route/body examples from the brief.

If implementation-neutral naming changed since the brief, update the `.http` flow to match current code.

If current implementation materially changes the approved behavior, stop and report:

`DESIGN/CONTRACT CONFLICT`

Do not rewrite expectations to match an accidental implementation.

---

# 6. Verify Development prerequisites

Before executing feature requests, confirm:

- required APIs can start
- Development configuration is active
- LocalDB connection succeeds
- required migrations are applied
- required seed/reference data exists
- required local accounts/roles/permissions exist
- required external-provider Development behavior is understood

Do not assume reference IDs exist.

If setup can be created safely through AdminApi/public APIs, prefer that over hidden DB mutation.

Any reset or reseed, including `DevSeed__Reset=true`, is a destructive database action and needs the owner's authorization naming the target (*Host-boot safety* in `craftsman-http-verification`).

Classify setup blockers explicitly.

---

# 7. Start only the API hosts needed

Start the minimum required hosts.

Apply *Host-boot safety* in `craftsman-http-verification`: one fresh isolated LocalDB database per run or scenario,
shared by every host of that run; the first host started alone until it is listening; Development set and verified; explicit free
ports; outbox and providers off by default; no destructive database action without authorization; cleanup.

Examples:

```bash
# each with the Host-boot safety environment set first (database, environments, URL, switches)
dotnet run --project src/Craftsmen.ClientApi --no-launch-profile
dotnet run --project src/Craftsmen.WorkerApi --no-launch-profile
dotnet run --project src/Craftsmen.AdminApi --no-launch-profile
```

Do not start all three automatically when the feature uses only one.

Confirm startup success.

If startup fails because of environment/config/database issues, classify:

`ENVIRONMENT/INFRASTRUCTURE ISSUE`

unless the failure is caused by the feature's implementation.

Capture enough log evidence to explain the failure, but do not dump large unrelated logs.

---

# 8. Authenticate real actors

Use the actual auth/login flow when the feature requires authentication.

Prepare the intended actor tokens:

- client
- worker
- admin

Do not substitute an admin token for a client/worker flow.

Do not bypass auth.

Do not commit real credentials or tokens to the `.http` file.

Use the repository's current Rider-compatible variable/token pattern.

---

# 9. Create/update the Rider `.http` flow

Create or update:

`http/<feature-slug>-flow.http`

Structure it as a chronological runnable story.

Recommended shape:

```http
### Variables / prerequisites

### Login / actor setup

### Reference/setup data

### Happy path

### Confirm resulting state

### Validation/negative cases

### Ownership/permission cases

### Repeated/invalid-state cases

### Final state checks
```

For every request, add concise expectation comments:

```http
# Expected: 200
# Expected body: status == "Cancelled"
```

When relevant:

```http
# Persistence: JobStatusHistory gets one cancellation transition
# Durable effect: outbox row staged
```

Keep the artifact reusable after verification.

Remove one-off debugging requests before finishing.

---

# 10. Execute scenarios

Run each required scenario.

For each, collect:

### Expected
- HTTP status
- response state/body
- persistence/side effect

### Observed
- actual status
- relevant body/result
- relevant DB/side-effect evidence

Then classify:

`PASS`
`FAIL`
`BLOCKED`

Do not infer PASS from "request returned something reasonable."

---

# 11. Failure classification

When a scenario fails, classify it before proposing action.

Use exactly one primary class:

## `TEST SETUP ERROR`
Examples:
- missing seed row
- wrong local actor
- stale local data
- wrong prerequisite state

## `HTTP FLOW ERROR`
Examples:
- `.http` route/body no longer matches current code
- wrong variable/token wiring
- request order invalid

## `IMPLEMENTATION BUG`
Examples:
- approved behavior not implemented
- wrong state/error/ownership
- missing outbox/history side effect

## `DESIGN/CONTRACT CONFLICT`
Examples:
- current code and approved design materially disagree
- expected behavior remains ambiguous

## `ENVIRONMENT/INFRASTRUCTURE ISSUE`
Examples:
- API cannot start due to local dependency/config
- LocalDB unavailable
- external Development dependency unavailable

Do not edit production code until the class is `IMPLEMENTATION BUG`.

---

# 12. Verify response semantics

For each relevant request, check more than status code:

- expected DTO fields
- enum/status value
- IDs
- nullability
- pagination wrapper
- error type/code where contractually relevant

A `200` with wrong state is a failure.

A `400` where design requires typed conflict/business behavior may be a failure.

---

# 13. Verify persistence effects

When the brief requires it, confirm internal state through safe means.

Possible evidence:

- follow-up GET endpoint
- existing admin/read endpoint
- local DB inspection
- targeted test/query

Verify applicable items:

- Job status
- JobStatusHistory
- JobOffer
- MatchingLog
- User verification state
- Review
- SupportTicket
- worker availability
- refresh/session state
- outbox
- SMS/email verification ledger
- uniqueness/constraint effect

Do not add debug endpoints.

---

# 14. Verify durable side effects correctly

Separate:

1. business state committed
2. outbox/ledger staged
3. dispatcher processed
4. provider delivered/suppressed/failed

Development may not prove real delivery.

Use current provider semantics.

Report truthfully:

- staged successfully
- dispatcher processed
- suppressed in Development
- real provider not exercised
- blocked by unavailable provider

Do not claim a real SMS/email/push was delivered unless actually proven.

---

# 15. Verify auth and ownership cases

When relevant, execute:

- anonymous request
- wrong actor type/permission
- non-owner
- correct owner/assigned actor

Verify intentional:

- 401
- 403
- owner-scoped 404

Do not treat all auth failures as equivalent.

---

# 16. Verify repeated/invalid-state behavior

When applicable:

- send the mutation again
- use terminal/invalid source state
- retry after state already changed

Verify the approved behavior:

- same result
- conflict
- not-found
- business-rule error

Do not assume idempotency.

---

# 17. Verify cross-role flows

For multi-actor features, execute the actual sequence.

Example:

```text
client creates/request
→ worker accepts/changes state
→ client observes/confirms
```

Use separate actor tokens and correct API hosts.

Do not shortcut by calling internal methods or changing the DB manually between user-visible steps unless the brief explicitly requires setup outside the API.

---

# 18. Concurrency limitations

If the brief includes race/concurrency requirements, do not claim sequential `.http` requests prove them.

Instead:

- run the normal runtime flow
- inspect dedicated concurrency/relational tests
- record whether the race proof exists

If required concurrency proof is missing, verification cannot fully pass.

Classify as:
- implementation/test gap
or
- blocked
depending on the reason

---

# 19. Migration/constraint verification

If the feature has a migration:

- confirm migration applied
- confirm API starts
- exercise affected write/read
- verify expected constraint behavior
- verify backfilled/defaulted data when applicable

Use LocalDB/relational evidence.

Do not treat EF in-memory tests as sufficient migration proof.

Do not reset or drop any database, or run a migration's `Down`, without the owner's authorization naming the target.

---

# 20. Update the verification artifact after execution

Once scenarios are known:

- remove broken/stale request examples
- keep meaningful negative cases
- ensure comments match actual expected behavior
- remove temporary tokens
- remove local-only secret values
- keep reproducible variables

The `.http` file should be useful to another developer later.

Do not embed the full verification report into the `.http` file.

---

# 21. Run supporting validation if needed

When runtime behavior needs confirmation, run focused tests.

Examples:

```bash
dotnet test --filter "FullyQualifiedName~RelevantHandlerTests"
dotnet test --filter "FullyQualifiedName~RelevantDomainTests"
```

Do not rerun the entire full suite unnecessarily if `/review` already did and verification concerns only a narrow runtime issue.

Run `dotnet build` if runtime changes occurred since the last validated review.

Remember: `/verify` does not fix code.

---

# 22. Verification verdict

Use exactly one final verdict.

## `VERIFICATION PASSED`

Use only when:
- all required applicable scenarios pass
- required persistence/side-effect evidence exists
- migration/relational proof exists when required
- no unresolved contract ambiguity remains

## `VERIFICATION FAILED`

Use when:
- implementation behavior does not match approved behavior
- required side effect/persistence outcome is wrong
- required runtime scenario fails due to feature code

## `VERIFICATION BLOCKED`

Use when:
- environment/infrastructure prevents execution
- required external dependency cannot be safely exercised
- local setup prerequisite cannot be established safely

Do not use BLOCKED to conceal an implementation defect.

---

# 23. Final verification report

Finish with:

# Verification Report

### Verdict
`VERIFICATION PASSED` / `VERIFICATION FAILED` / `VERIFICATION BLOCKED`

### Feature contract
- ADR/design
- implementation brief
- branch

### Environment
- `Development`
- LocalDB database/context
- API hosts exercised
- commit verified (`<sha>[+uncommitted]`) and the LocalDB database name
- evidence line (CLAUDE.md → *Build and test*) for any supporting test run

### Verification artifact
- `.http` path

### Scenario results

Use a compact table:

| Scenario | Result | HTTP | Persistence/side effect |
|---|---|---|---|

### Failure classification
If any failure/blocker exists:
- primary class
- root cause
- evidence
- next required stage

### Relational/migration proof
State:
- not applicable
or
- what was proven

### Durable side-effect proof
State:
- not applicable
or
- outbox/ledger/dispatcher/provider evidence

### Record
`Verify · <sha>[+uncommitted] · <all | scenarios …> · <verdict> · DB <LocalDB database> · <.http path> · <date>`, then one row per failed or blocked scenario. End with `Record: not committed` until it is committed in `docs/reviews/<feature>.md`, copied unchanged by a writing stage (normally `/complete`); do not assume one will. With `+uncommitted`, add one line `Uncommitted: <path>, …` listing every changed or untracked path (`git status --short`). The verdict then holds for `<sha>` itself only when every listed path is documentation, a test or the `.http` flow the run used — nothing the hosts execute. Otherwise it holds for no commit: a later run on a commit verifies again every scenario that uses a listed path or a path changed since `<sha>` (all scenarios when the line is missing).

### Next step

If PASSED:
- proceed to `/complete`

If FAILED due to implementation:
- fix
- `/review`
- `/verify` again

If blocked by design:
- `/design`

If blocked by environment:
- state exact unblock requirement

---

# 24. Do not overclaim completion

`VERIFICATION PASSED` means runtime verification passed.

It does not by itself mean the entire feature lifecycle is complete.

Final documentation/completion audit still belongs to:

```text
/complete
```

---

# Context-efficiency rules

- Start from the brief's verification scenarios.
- Read only runtime-relevant code.
- Reuse existing `.http` flows/setup.
- Do not reread the whole repository.
- Do not spawn multiple agents for routine verification.
- Use a focused specialist only when runtime diagnosis is unusually broad.
- Keep logs/evidence concise.

---

# Behavioral rules

- Verify real behavior through real HTTP surfaces.
- Use real actor boundaries.
- Preserve local data; destructive database actions need the owner's authorization.
- Never put secrets in `.http`.
- Classify failures before proposing fixes.
- No implementation changes in `/verify`.
- No design changes in `/verify`.
- Keep the `.http` flow as a durable artifact.
