---
description: Implement an approved Craftsmen implementation brief. Execute the plan, tests, and local validation without redesigning the feature. Local commits allowed; never push or merge without explicit instruction.
---

You are implementing an **already-designed Craftsmen backend feature**.

Your job is to execute the approved implementation brief faithfully and efficiently.

Input / feature context:

$ARGUMENTS

Follow the root `CLAUDE.md` (loaded at session start; read it only if it is not in your context), applicable `.claude/rules/`, accepted ADRs, the approved implementation brief, Git safety, and implementation-autonomy rules.

This command is optional. A human developer may implement the same brief manually.


## Focused implementation agent

When the approved brief contains a normal CQRS slice and delegating that slice would reduce main-session context, use the `cqrs-slice-implementer` agent.

The parent `/implement` command remains responsible for:
- reading the complete brief
- ordering work across multiple slices/layers
- deciding when delegation is useful
- integrating agent output
- running the final implementation self-review

Use the agent for one coherent approved slice at a time.

Do not delegate when:
- the change is trivial enough to implement directly
- the slice still has unresolved design questions
- the work is primarily migration/infrastructure rather than CQRS
- delegation would duplicate context already loaded in the main session

The agent must not redesign the feature. If it reports a material design/schema/API/security/transaction/lifecycle/provider decision, stop the implementation workflow and return to the appropriate earlier stage.

---

# 0. Implementation-session boundaries

This command may modify:

- production source code
- tests
- EF configuration/migrations
- feature-specific configuration
- implementation-adjacent docs only when explicitly required by the approved brief
- the approved brief: the unit's progress line, and a section an owner decision changes or a later step would otherwise follow wrongly (`.claude/rules/documentation.md`)
- the source ADR's `Implementation:` line (adding it if the ADR has none), `not started` → `in progress`, when actual implementation begins — never its `Status`, and its decision content only through an amendment the owner explicitly approved, with its cross-references (`docs/decisions/README.md` → *After it's written*)
- `docs/reviews/<feature>.md`: a review's or `/verify`'s record block, copied unchanged (statuses and verdicts come only from the stage that produced them); after `FEATURE COMPLETE`, the correction scope and the owner's approval of it (`craftsman-feature-workflow` §19)

This command does **not** own final `.http` verification or final client integration documentation.
Those belong to `/verify` and `/complete`.

Do not:
- redesign an approved feature merely because another implementation seems interesting
- silently change public behavior
- silently change persistence semantics
- silently add a new architectural abstraction
- push
- merge
- force-update shared history
- create/complete a pull request

Local branches, staging and local commits are allowed when appropriate.

---

# 1. Locate the approved implementation contract

Find the approved brief in:

`docs/briefs/`

If `$ARGUMENTS` identifies a Jira key, ADR, feature slug or brief path, use it to locate the correct file.

Read:

1. the implementation brief
2. its source ADR/design
3. applicable path-scoped rules

Do not reread unrelated ADRs/briefs.

After `FEATURE COMPLETE`, the contract for a defect fix is the owner-approved correction scope in `docs/reviews/<feature>.md`, and the completed brief is a read-only reference (`.claude/skills/craftsman-feature-workflow/SKILL.md` §19, *After `FEATURE COMPLETE`*).

## Stop if

- no approved brief exists for a non-trivial feature
- the brief's status is `complete` and no owner-approved correction scope covers the requested change: the brief is historical, not an execution contract (`.claude/rules/documentation.md`)
- the brief still contains unresolved blocking questions
- the source ADR/design is not approved/current
- the brief and ADR materially contradict each other
- the requested implementation differs materially from the approved brief

State the conflict instead of guessing.

---

# 2. Check repository and Git state

Before editing:

- inspect `git status --short`
- identify current branch
- confirm there are no unrelated uncommitted changes that could be overwritten
- inspect the relevant implementation areas named by the brief

If unrelated working-tree changes exist:
- preserve them
- do not reset/stash/delete them automatically
- avoid touching those files unless the approved feature requires it
- report any unavoidable overlap

## Branch

If already on the correct feature branch, stay there.

If implementation should occur on a new branch and the approved brief/ADR provides enough naming context, create a local branch using:

`<type>/adr-<NNNN>-<JIRA>-<slug>`

If there is no ADR for a bounded task:

`<type>/<JIRA>-<slug>`

Do not invent an ADR number or Jira key.

If branch intent is ambiguous, keep the current safe branch rather than inventing metadata.

Never push the branch.

---

# 3. Re-verify only what implementation needs

The brief should already contain the design and repository mapping.

Do a **targeted preflight**, not a second `/design`.

Confirm:

- listed types/files still exist
- relevant signatures have not materially changed
- closest existing patterns are still current
- no newer accepted ADR supersedes the source decision
- expected migration/config baseline is current where relevant

If paths are stale but behavior/design is unchanged:
- report the stale reference
- use the current equivalent
- continue

If repository evolution changes the actual design:
- STOP
- explain the mismatch
- return the work to `/design` or `/brief` as appropriate

---

# 4. Build an execution checklist from the brief

Convert the brief's ordered implementation sequence into a compact task checklist.

Do not create a second implementation plan.

Each checklist item should map directly to a brief step, for example:

- [ ] Domain behavior + errors
- [ ] Application command/handler/validator/spec
- [ ] Persistence mapping/migration
- [ ] API endpoint/OpenAPI metadata
- [ ] Domain/handler tests
- [ ] Build + targeted tests
- [ ] Full test suite

Use this checklist to track execution.

Do not add speculative scope.

---

# 5. Execute in dependency order

Implement the brief top-to-bottom unless the repository requires a harmless implementation-order adjustment.

For every step:

1. inspect the closest relevant current implementation
2. make the smallest coherent change
3. add/update the tests that prove that behavior
4. run the narrowest useful build/test command
5. fix failures before moving to the next dependent step

Prefer small coherent edits over large speculative rewrites.

Do not mechanically copy examples from skills or old briefs when current code differs.

---

# 6. Domain implementation rules

When the feature changes domain behavior:

- put intrinsic business rules in aggregate/entity behavior
- use existing factories/behavior methods
- preserve private mutation conventions
- use the owning error catalog
- raise durable side effects as Domain-owned events
- do not reference MediatR/EF/web concerns from Domain
- update status/history through established domain behavior
- verify the current Job state machine from source when Job lifecycle is involved

Do not add a second source of truth such as a boolean flag when an existing lifecycle/state model already owns the concept unless the ADR explicitly approved it.

---

# 7. Application / CQRS implementation rules

When adding/changing application behavior:

- commands use `ICommand` / `ICommand<TResponse>`
- queries use `IRequest` / `IRequest<TResponse>`
- one type per file
- filename matches type
- validators follow current project convention
- specifications live in the current feature specification location
- handlers orchestrate rather than reimplement domain invariants
- propagate `CancellationToken`
- use current typed errors/guards
- preserve owner-scoped 404 vs explicit 403 decisions
- do not reintroduce `IApplicationDbContext`
- do not manually register ordinary MediatR slices when auto-registration owns that responsibility
- do not manually create command transactions

Use Mapster/current projections where applicable; do not introduce a mapping framework.

---

# 8. Persistence / migration rules

When persistence changes:

- preserve client-generated GUID semantics
- preserve `ValueGeneratedNever` where applicable
- review SQL Server index implications
- preserve soft-delete/audit conventions
- add structural DB constraints when the approved invariant requires them
- avoid N+1/client-side evaluation
- keep EF types out of Application

If a migration is required:

1. modify the model/configuration first
2. create the migration with the repository's normal EF command
3. inspect generated `Up`
4. inspect generated `Down`
5. inspect snapshot changes
6. review seed/reference-data effects
7. verify destructive operations against the approved brief
8. run relational/LocalDB verification when the brief requires it

Do not regenerate a baseline unless the approved brief explicitly requires it.

Do not silently edit historical migrations in a way that changes deployed schema history.

---

# 9. Integrations / notification rules

When touching providers, verification or notifications:

- read the applicable integration rule first
- preserve provider-specific failure semantics
- preserve retryable/permanent/suppressed distinctions
- preserve outbox/ledger coupling
- preserve environment fences for development-only implementations
- keep vendor SDK details in Infrastructure
- never put secrets in code, tests, logs or documentation

If current integration behavior differs from the approved brief in a way that changes product behavior or retry semantics, STOP.

---

# 10. API implementation rules

For API changes:

- controllers remain thin
- dispatch through MediatR
- apply correct role/permission gates
- leave resource ownership enforcement in Application
- add required success response metadata
- rely on the shared ProblemDetails/OpenAPI error infrastructure
- add endpoint-specific 409/404 metadata only where project rules require it
- keep request/response/route changes aligned with the approved brief

If the implementation would require a public contract change not described by the approved design, STOP.

---

# 11. Testing strategy during implementation

Tests are part of implementation, not a cleanup phase. Use the brief's test matrix. Run focused tests (CLAUDE.md →
*Build and test* filters) after each coherent change, then the broader gates the brief requires.

**Break-it check.** Only for high-risk matrix rows (a brief without marks: the few behaviors whose failure would expose
data, corrupt state or misread a provider or storage outcome), prove a focused test detects the wrong behavior.

1. The focused tests pass against the correct implementation; note `git status` and `git diff`.
2. Copy the file that holds the guard outside the working tree; make one minimal change that really breaks the
   behavior — the row's *Fails if*, or one you state.
3. `dotnet build --no-incremental`, then the same focused tests. Only a test whose assertion fails on the incorrect
   behavior counts; a compile error, a setup failure or an unrelated failure does not.
4. Copy the file back, rebuild with `--no-incremental` (a restored copy can keep its old timestamp, so an incremental
   build can keep the incorrect code) and rerun the tests: they pass again, and `git status` and `git diff` match
   step 1. Never stage or commit the incorrect change.
5. Record `incorrect change → failing test` in the §16 report and the commit message; commit the unit before a later
   session reviews it (§15). If it survives, improve the test and repeat; until a test fails, the row is not proven.

Never run it while another test run uses LocalDB (wait); verify a new fixture under `.claude/rules/testing.md` →
*Fixture-owned databases* first. It is not run when unsafe or impractical — a provider call, a database action the
owner has not authorized, a fixture failing that rule, or proof only `/verify` gives: record why; the row is not proven.

Never delete valid tests to make the implementation pass, weaken assertions without a behavior reason, mock away the
behavior under test, or treat EF in-memory tests as proof of SQL Server/migration behavior.

For durable events, assert durable effects such as outbox rows rather than direct `IPublisher.Publish`.

---

# 12. Deviation protocol

The approved brief is the execution contract, but it cannot predict every filename.

## Minor implementation deviation — report and continue

Examples:
- exact file moved
- helper has a new name
- one clearly required DI/config file was omitted from the brief
- an extra test helper is needed
- current equivalent pattern differs in a non-behavioral detail

Before changing the extra area, state:

**Implementation deviation**
- Brief expected:
- Repository reality:
- Required adjustment:
- Design impact: none

Then continue, and record it in the commit message (the brief changes only as §0 allows).

## Material deviation — STOP

Stop implementation when a newly discovered issue requires a decision about:

- architecture / bounded-context ownership
- public API semantics
- schema/persistence semantics
- transaction boundary
- authorization/security
- business lifecycle
- external provider semantics
- data migration strategy
- new prerequisite or feature sequencing

State:

**Implementation blocked by design decision**

Include:
- what was discovered
- why the brief cannot resolve it
- options
- recommendation
- whether `/design` or `/brief` must be revisited

Do not implement past the ambiguity. If the owner then explicitly decides it and the decision only clarifies or refines the accepted ADR, record it as an amendment (§0) and in the brief, and continue; anything else returns to `/design` or `/brief` before the brief changes.

---

# 13. Build and validation gates

At minimum, unless the brief justifies a narrower bounded-task gate:

```bash
dotnet build
dotnet test
```

Also run:

- relevant focused tests
- migration/LocalDB checks required by the brief
- contract/OpenAPI tests if API endpoints changed
- provider/integration-specific tests if applicable

If the full suite contains unrelated pre-existing failures:

- identify them separately
- prove whether they reproduce before/without this feature when practical
- do not claim the feature is fully green if relevant failures remain

Do not perform final `/verify` HTTP-flow execution here unless the brief explicitly requires an implementation-time smoke test.

---

# 14. Review the implementation against the brief

Before declaring implementation complete, compare the actual diff to every brief step.

Check:

### Scope
- all required steps implemented?
- unrelated changes introduced?

### Architecture
- correct layer ownership?
- no EF leakage?
- no duplicated business rule?
- no stale pattern copied?

### Behavior
- all approved edge cases handled?
- ownership/authorization correct?
- transaction behavior correct?
- outbox/side effects correct?

### Persistence
- migration/configuration correct?
- no accidental seed loss?
- constraints/indexes correct?

### Tests
- each material behavior has proof; each high-risk row a break-it result or a recorded reason (§11)?
- regression tests present where applicable?
- relational proof added where in-memory is insufficient?

### Hygiene
- no secrets
- no debug code
- no TODO/TBD accidentally introduced
- no commented-out implementation
- no unrelated formatting sweep

Fix implementation defects discovered here.

Do not broaden scope while self-reviewing.

---

# 15. Local commit policy

Local commits are allowed after coherent implementation units are green, in CLAUDE.md's Conventional Commits format, one coherent behavior per commit. Reference ADR/Jira in the commit body when useful.

Before committing:
- inspect `git diff`
- inspect `git status`
- ensure no unrelated user changes are staged

Never:
- push
- merge
- force-push
- rebase shared history
- amend a user-authored commit without explicit instruction

Commit a unit whose break-it check ran before a later session reviews it (§11 step 5). Otherwise, if local commits are unnecessary for the current workflow, leave the changes uncommitted for review.

---

# 16. Implementation end state

Finish with:

## `IMPLEMENTATION READY FOR REVIEW`

Report:

### Implemented
A concise mapping from brief steps to completed changes.

### Deviations
Any minor reported deviations, or `None`.

### Validation
One evidence line per gate (CLAUDE.md → *Build and test*): focused tests, `dotnet build`, `dotnet test`,
migration/LocalDB checks if applicable; then the break-it results and why any was not run (§11).

Include pass/fail truthfully.

### Git state
- branch
- local commits created, if any
- remaining uncommitted files, if any

### Not done yet
Explicitly remind:

- formal implementation review is next: `/review`
- HTTP/E2E verification belongs to `/verify`
- final consumer docs belong to `/complete`

Do not describe the feature as complete until those lifecycle stages that apply have passed.

---

# Context-efficiency rules

- Do not re-run `/design` mentally.
- Do not reread the whole repository.
- Use the approved brief as the task index.
- Read only files needed for the current brief step and its closest current pattern.
- Prefer targeted searches over broad repository dumps.
- Use `cqrs-slice-implementer` for a coherent approved CQRS slice only when delegation materially reduces main-session context.
- Use another focused subagent only when a genuinely separate exploration task would otherwise flood the main context.
- Do not spawn multiple overlapping agents for routine implementation.

---

# Behavioral rules

- Approved design over personal preference.
- Current repository patterns over stale examples.
- Small coherent changes over broad rewrites.
- Tests are part of the feature.
- Report minor deviations; stop on material ones.
- Never silently change external behavior.
- Never silently expand scope.
- Never push or merge without explicit instruction.
