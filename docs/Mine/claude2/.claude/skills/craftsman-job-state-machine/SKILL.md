---
name: craftsman-job-state-machine
description: |
  Craftsmen-specific operational guidance for designing, implementing, and reviewing
  Job lifecycle/state-machine changes. Use when work touches JobStatus, Job.Transition,
  cancellation, matching/assignment, offers, travel, arrival, working, completion,
  client confirmation, disputes, rejection, requested/declined/expired states, or
  status-history behavior. This skill is not the source of truth for the transition
  graph: derive the current graph from Job.cs, accepted ADRs, handlers, and tests first.
---

# Craftsmen Job lifecycle guide

Use this skill whenever a change touches Job lifecycle behavior.

The most important rule is:

> **Never trust a memorized transition table. Reconstruct the current transition graph from the repository before changing or reviewing Job lifecycle behavior.**

This skill provides the review/implementation method and lifecycle invariants to check.
It does not override current source or accepted ADRs.

---

# 1. Establish the current source of truth

Before reasoning about a Job transition, inspect:

1. `src/Craftsmen.Domain/Jobs/Job.cs`
2. `JobStatus` enum
3. directly relevant Job error catalog(s)
4. current Job transition/domain tests
5. commands/handlers that invoke the transition
6. accepted/non-superseded ADRs that define lifecycle behavior
7. Job status-history persistence behavior
8. relevant outbox/domain-event handlers

Do not infer the current graph from:
- this skill
- an old implementation brief
- a stale diagram
- another command's assumptions
- a previous chat

If code and an accepted ADR conflict materially, stop and surface the conflict.

---

# 2. Reconstruct the transition graph

Build the effective transition graph from current code.

For each status, record:

- allowed next states
- forbidden next states
- whether terminal
- actor allowed to trigger it
- required preconditions
- side effects
- status-history behavior
- related aggregate effects
- whether cancellation remains allowed

Use current repository evidence.

A useful temporary review table is:

```text
Current state
→ allowed next state(s)
→ triggering actor/command
→ domain preconditions
→ history/event side effects
```

Do not save this table back into the skill as a permanent source of truth.

---

# 3. Treat `Job.Transition(...)` and equivalent domain behavior as the state owner

Job state changes must go through the aggregate's approved behavior.

Do not:

```csharp
job.Status = JobStatus.Completed;
```

or use another direct setter/bypass merely because the desired transition looks obvious.

The aggregate should own:

- source-state validation
- target-state validation
- lifecycle invariant enforcement
- status mutation
- status-history behavior when that is part of the model
- lifecycle domain events when approved

Handlers orchestrate actors, ownership, cross-aggregate checks, and persistence.

---

# 4. Status history is part of lifecycle correctness

When a transition is expected to be audited, verify the relevant `JobStatusHistory` behavior.

Check:

- history entry exists for the transition
- source/target status are correct if both are recorded
- timestamp/audit metadata follows current conventions
- no duplicate history rows are created by retries or repeated calls
- terminal/invalid transitions do not append history
- direct state mutation has not bypassed history

A test that checks only `Job.Status` may be insufficient when the feature relies on history.

---

# 5. Actor and ownership matter

A transition is not valid merely because `Job` allows the state change.

Also inspect:

- which API surface exposes it
- which actor can invoke it
- ownership/assignment requirements
- worker/client/admin role/permission
- whether another user's Job should return 404 or 403
- whether a matched/accepted worker identity is required
- whether support/admin has a separate exceptional flow

Separate:
- **domain transition legality**
from
- **application authorization / actor eligibility**

Both must be correct.

---

# 6. Related aggregate and availability effects

Lifecycle transitions can affect more than `Job.Status`.

Depending on the feature, inspect related behavior for:

- worker availability
- matching eligibility
- active-job limits
- offers
- scheduled/direct booking state
- cancellation reason
- disputes
- reviews
- notifications
- client confirmation
- completion eligibility
- background expiry/cleanup

Do not create a second source of truth such as `IsBusy` or `IsCompleted` when existing lifecycle/matching data already owns that fact, unless the approved design explicitly introduces it.

If a new status requires changes in matching/availability logic, treat that as part of the feature, not as an implementation afterthought.

---

# 7. Durable lifecycle side effects use the outbox

If a lifecycle transition must cause a durable notification or other external side effect:

1. aggregate transition raises a Domain-owned event
2. `SaveChanges` persists state/history and outbox work atomically
3. dispatcher processes the event later
4. notification/integration handler is retry-safe

Do not publish a durable lifecycle notification directly through `IPublisher` after `SaveChanges`.

Lifecycle events should carry identifiers/minimal durable facts.

Do not put:
- rendered SMS/email text
- HTTP context
- secrets
- unnecessary PII

inside the domain event.

---

# 8. Cancellation needs explicit state semantics

Do not assume "cancellation is allowed until completion."

Whenever cancellation behavior changes, verify:

- exactly which current states allow cancellation
- which actor may cancel in each state
- cancellation reason requirements
- what happens to worker availability
- what happens to offers/matching
- whether notifications fire
- whether compensation/dispute/support behavior begins after a specific state
- whether background/scheduled flows can still cancel/expire
- whether repeated cancellation is idempotent or invalid

If the product requirement does not define these rules and the repository does not already settle them, stop and return to `/design`.

---

# 9. Requested / declined / expired / direct-booking style states

If the current repository contains request/booking-specific lifecycle states, treat them as part of the same lifecycle model only to the extent the source code/ADRs do.

When work touches states such as:

```text
Requested
Accepted
Declined
Expired
```

verify:

- whether they belong to the same Job status graph or a specialized flow
- who creates the request
- acceptance actor
- expiry owner (command/background worker/provider)
- what happens on decline/expiry
- whether matching/availability changes
- whether the normal Job transition flow later takes over
- whether cancellation semantics differ from ordinary Jobs

Do not assume historical direct-booking transitions are still current.

---

# 10. Completion / confirmation / dispute flows

When work touches the end of the lifecycle, inspect current source for states/behavior around concepts such as:

```text
Working
AwaitingClientConfirmation
Completed
Disputed
Rejected
```

The exact status names and allowed transitions must come from current code.

Check:

- who marks work complete
- whether client confirmation is required
- what happens when confirmation times out, if supported
- who opens a dispute
- whether disputed Jobs are terminal
- who resolves disputes
- whether rejection can transition back into work or another state
- when reviews become allowed
- when payments/notifications/other side effects occur if those features exist

Do not collapse a multi-step completion flow into a direct `Working → Completed` transition unless the approved design explicitly does so.

---

# 11. Legacy statuses require deliberate handling

If `JobStatus` contains legacy values, do not remove or ignore them casually.

Determine:

- whether current data may still contain them
- whether handlers still support them
- whether migrations translate them
- whether API clients can still observe them
- whether they are intentionally retained for compatibility

A legacy enum value can remain even when no new command creates it.

Removing it is a migration/contract decision, not a cleanup task.

---

# 12. Transition changes are architectural when externally meaningful

A lifecycle change generally requires `/design` and often an ADR when it changes:

- externally visible status values
- allowed state transitions
- who may trigger a transition
- cancellation semantics
- dispute/completion semantics
- persistence representation
- background expiry behavior
- transaction behavior
- cross-aggregate availability/matching rules
- durable side effects

A small bug fix may be bounded when the accepted lifecycle rule is already clear and implementation merely violates it.

Do not create a new status during `/implement` because it makes a handler easier to write.

---

# 13. Implementation method

For an approved lifecycle change:

1. reconstruct current graph
2. identify exact delta
3. update Domain behavior first
4. update/add error(s)
5. update lifecycle/domain tests
6. update dependent Application command(s)/query logic
7. update related availability/matching/specification behavior
8. update domain event/outbox handling
9. update persistence/migration only if representation changes
10. update API contract if status/flow is externally visible
11. add handler tests
12. run focused tests
13. run full build/test gates
14. later run `/review`, `/verify`, `/complete`

Change this order only when the approved brief requires a different dependency order.

---

# 14. Test matrix for lifecycle work

Derive tests from the actual transition delta.

Consider:

## Domain transition tests
- allowed source → target succeeds
- invalid source → target fails
- terminal state cannot transition
- history appended correctly
- domain event raised when applicable
- repeated call behavior

## Handler tests
- correct actor can trigger
- wrong actor/non-owner rejected
- missing Job
- wrong assigned worker/client relationship
- domain error propagates correctly
- persistence/save behavior
- outbox evidence
- related aggregate behavior

## Query/API tests
- new status represented correctly
- filtering includes/excludes it as designed
- OpenAPI/client-visible enum changes covered when applicable

## Relational/concurrency tests
Use when correctness depends on:
- unique constraints
- concurrent transitions
- scheduler overlap
- SQL behavior

Do not invent tests unrelated to the transition.

---

# 15. Review checklist

When reviewing lifecycle changes, ask:

### Transition graph
- [ ] current graph derived from source
- [ ] new transition explicitly approved
- [ ] no old valid transition broken accidentally
- [ ] no forbidden transition opened accidentally
- [ ] terminal semantics preserved

### Domain
- [ ] state mutation occurs through aggregate behavior
- [ ] correct error catalog
- [ ] history behavior correct
- [ ] event behavior correct

### Authorization
- [ ] correct actor
- [ ] ownership/assignment correct
- [ ] correct 404/403 semantics

### Related behavior
- [ ] worker availability
- [ ] matching
- [ ] offers
- [ ] expiry/cancellation
- [ ] completion/dispute
- [ ] reviews/notifications
checked where relevant

### Persistence
- [ ] migration needed? if yes, safe
- [ ] legacy data/status handling considered
- [ ] indexes/constraints still appropriate

### Tests
- [ ] positive transition
- [ ] negative transition
- [ ] actor/ownership
- [ ] history
- [ ] outbox/side effect
- [ ] regression/concurrency where relevant

---

# 16. PR-review severity guidance for lifecycle defects

Use this guidance when `craftsman-job-state-machine` is applied during `/review` or `/pr-review`.

## P0
Possible examples:
- transition allows unauthorized actor to seize/complete/cancel another user's Job
- transition corrupts state irrecoverably across many Jobs
- destructive migration invalidates current lifecycle data

## P1
Examples:
- invalid transition allowed
- valid required transition impossible
- cancellation allowed from a forbidden state
- history not recorded where required
- required outbox side effect lost
- wrong worker/client can trigger transition
- new status not handled by required dependent logic
- concurrency permits impossible lifecycle state

## P2
Examples:
- meaningful lower-risk lifecycle test missing
- confusing duplicate state representation
- query/filter behavior inconsistent with new status
- maintainability issue likely to cause future transition bugs

Do not assign severity mechanically; use actual impact.

---

# 17. Output for a lifecycle review

When this skill is used for focused review, report:

### Current lifecycle evidence
Briefly identify the source-derived relevant transitions.

### Intended delta
What the ADR/brief says should change.

### Findings
Use the parent review command's P0/P1/P2/NIT format.

### Lifecycle verdict
One sentence:

- lifecycle behavior matches the approved design
or
- lifecycle behavior does not match the approved design

Do not invent a separate overall PR verdict; `/review` or `/pr-review` owns that.

---

# Stop conditions

Stop and return to `/design` when a lifecycle task exposes an unresolved decision about:

- new status
- new transition
- cancellation boundary
- actor responsibility
- completion/dispute semantics
- worker availability meaning
- matching eligibility
- expiry semantics
- public status contract
- migration of existing statuses
- new durable side effect

Do not encode a product decision into `Job.Transition(...)` without approval.
