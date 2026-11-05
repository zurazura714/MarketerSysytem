---
paths:
  - "src/Craftsmen.Domain/**/*.cs"
  - "tests/Craftsmen.Tests/DomainModel/**/*.cs"
---

# Domain model rules

Craftsmen uses a rich domain model. Domain types are packaged by bounded context. Current principal contexts
include `Identity`, `Profiles`, `Jobs`, `Matching` and `Reviews`; folder and namespace must stay aligned.

## Structure

- Aggregates/entities live at the context root.
- Error catalogs live under `<Context>/Errors/` with namespace `Craftsmen.Domain.<Context>.Errors`.
- Enums live under `<Context>/Enums/` with namespace `Craftsmen.Domain.<Context>.Enums`.
- Shared base types, `Error`, `DomainException` and `IAggregateRoot` live in `Domain/Common`.
- Shared-kernel errors belong in `Domain/Common/Errors` only when they genuinely have no aggregate owner.
- Every aggregate root carries the non-enforcing `IAggregateRoot` marker.
- Child entities do not implement `IAggregateRoot` merely because they are persisted; `JobStatusHistory`
  is a child of `Job`.
- Do not maintain a hard-coded aggregate-count list; it drifts.

## Construction and mutation

New rich entities follow the existing pattern:

1. Private parameterless constructor for EF.
2. Private full constructor.
3. Public static `Create(...)` factory enforcing creation invariants.
4. `internal static Hydrate(...)` for tests/reconstruction where the existing model uses it.
5. Mutable domain state uses private setters.
6. State changes happen through behavior methods rather than direct assignment.

Business-rule violations inside entities throw `DomainException(Error)` using the owning aggregate/context
error catalog.

Each aggregate has one `<Aggregate>Errors` catalog for intrinsic invariants and use-case errors such as
NotFound, ownership and preconditions. Codes are lowercase/namespaced according to current project convention.
Only truly cross-cutting catalogs remain in `Application/Common/Errors`.

## Collections and navigations

- A collection that a use case mutates gets a behavior method and private setter where the current model
  follows that pattern (`Role.SetPermissions`, `AdminProfile.SetPermissions` are examples).
- Pure EF navigation properties may retain public setters. Do not "clean them up" into private setters
  without checking mapping/materialization requirements.

## Domain events and durable side effects

Entities never reference MediatR.

- Aggregates raise plain Domain-owned `IDomainEvent` values through `RaiseDomainEvent(...)`.
- `DomainEventsToOutboxInterceptor` harvests them into the outbox during the same `SaveChanges`.
- Durable side effects therefore commit atomically with the state change.
- The dispatcher republishes them in-process wrapped as `DomainEventNotification<T>`.
- Side-effect handlers resolve their own required data and send through application-owned ports.
- Event payloads carry identifiers/minimal durable facts only. Do not put rendered bodies, secrets,
  HTTP context or unnecessary PII into an event payload.
- Aggregate GUID IDs are created before INSERT, so a creation-time event may carry the aggregate ID.
- Outbox handlers execute with no request HTTP context; do not depend on `ICurrentUser`.
- Outbox handlers must be idempotent and should treat a missing aggregate as already handled when appropriate.
- Direct MediatR notifications from handlers are reserved for non-durable in-process concerns.

## Structural invariants

Uniqueness and other structural invariants that must survive races are DB-enforced where appropriate
(for example one review per job or one offer per worker per job). Handler checks are friendly pre-checks,
not the final concurrency guarantee.

## Existing exemplars

Before adding behavior, inspect current implementations such as:

- `Job.Transition()` — state machine + status history
- `JobOffer` behavior methods — turn tracking/counter behavior
- `WorkerProfile` behavior — approval/availability/rating
- `Review` behavior — side-specific submission guards
- `User` — verification/lockout behavior
- `MatchingLog` — guarded transitions

For Job lifecycle changes, verify the current state machine from `Job.cs` and accepted ADRs. Never rely on
a memorized transition list in a skill or agent.
