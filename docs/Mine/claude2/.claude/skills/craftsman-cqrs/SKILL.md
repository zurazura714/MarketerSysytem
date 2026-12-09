---
name: craftsman-cqrs
description: |
  Craftsmen-specific execution guidance for adding or modifying CQRS slices in
  Craftsmen.Application and wiring them to the APIs. Use when implementation work
  creates or changes commands, queries, handlers, validators, specifications,
  response/input contracts, or their controller endpoints. This skill is operational
  guidance, not architectural authority: verify the approved ADR/brief, CLAUDE.md,
  applicable .claude/rules, and the closest current slice before editing.
---

# Craftsmen CQRS implementation guide

Use this skill **after design is approved**.

It is a practical guide for implementing a CQRS slice in the current Craftsmen codebase.
It does not authorize a new feature, architecture, schema change, API contract, permission,
transaction exception, or business rule.

## Authority and discovery first

Before creating files:

1. Read the active implementation brief.
2. Read its source ADR/design when one exists.
3. Read `CLAUDE.md`.
4. Read applicable `.claude/rules/`, especially:
   - `application-cqrs.md`
   - `domain.md`
   - `api.md`
   - `testing.md`
   - `persistence.md` / `migrations.md` when relevant
5. Inspect the closest current slice in the **same feature/bounded context**.

Do not treat examples in this skill as more authoritative than current repository code.

If the brief and current architecture materially disagree, stop and report the conflict rather than
inventing a new pattern during implementation.

---

# 1. Put the slice in the owning feature

Find the existing feature/bounded-context area first.

Typical layout:

```text
src/Craftsmen.Application/<Feature>/
├── Commands/
│   └── <Action>/
├── Queries/
│   └── <Action>/
└── Specifications/
```

Do **not** create a new top-level Application feature merely because a ticket uses a new noun.
First determine which existing bounded context owns the behavior.

Do not maintain or rely on a hard-coded list of all feature folders; it will drift.

If the feature is genuinely new and the approved design establishes a new boundary, follow that design.

---

# 2. One slice owns its own types

A command/query action owns its request, handler, validator, response and action-specific input types.

Example:

```text
Jobs/Commands/CancelJob/
├── CancelJobCommand.cs
├── CancelJobCommandHandler.cs
├── CancelJobCommandValidator.cs
└── CancelJobResponse.cs        # only when the action returns a body
```

Rules:

- one type per file
- filename matches type name
- do not place handler + request in the same file
- do not reuse another slice's response DTO just because the fields match
- do not introduce a generic shared `JobDto` to save a few lines
- shared feature-level contracts/services are acceptable only when multiple slices genuinely own the same concept

Specifications normally remain under:

```text
<Feature>/Specifications/
```

rather than inside the command/query folder.

---

# 3. Commands use the Craftsmen command marker

Commands implement the project command abstraction:

```csharp
public sealed record CancelJobCommand(Guid JobId)
    : ICommand<CancelJobResponse>;
```

or:

```csharp
public sealed record DeleteSomethingCommand(Guid Id)
    : ICommand;
```

Do **not** implement commands as raw `IRequest` / `IRequest<T>`.

Why:

- `ICommand` is the marker used by `TransactionBehaviour`
- command-marker contract tests protect this convention
- a normal command therefore participates in the application's command transaction automatically

The handler still implements MediatR's handler interface:

```csharp
public sealed class CancelJobCommandHandler(...)
    : IRequestHandler<CancelJobCommand, CancelJobResponse>
{
    ...
}
```

## Transaction exceptions

A request may be intentionally outside the command transaction only when the current architecture/design
explicitly says so.

Do not invent a new exemption during slice implementation.

If a request must perform an external synchronous call outside a transaction and no approved transaction
shape exists, stop and return to design.

---

# 4. Queries stay non-transactional

Queries use MediatR `IRequest<TResponse>` directly:

```csharp
public sealed record GetJobsQuery(
    int PageNumber,
    int PageSize)
    : IRequest<PaginatedList<GetJobsResponse>>;
```

Do not mark queries with `ICommand`.

Prefer the existing query/specification infrastructure rather than loading aggregates and mapping them
manually when a projection is appropriate.

Typical shape:

```csharp
public sealed class GetJobsQueryHandler(
    IQueryService<Job, GetJobsResponse> queries)
    : IRequestHandler<GetJobsQuery, PaginatedList<GetJobsResponse>>
{
    public Task<PaginatedList<GetJobsResponse>> Handle(
        GetJobsQuery request,
        CancellationToken cancellationToken)
        => queries.PaginatedListAsync(
            new JobsSpec(...),
            request.PageNumber,
            request.PageSize,
            cancellationToken);
}
```

Keep filtering/order/pagination in the existing specification/query pipeline so it remains server-side.

Do not duplicate shared pagination clamping or other infrastructure already owned by the query service.

---

# 5. Validators are slice-local

Follow the current repository convention: a normal command/query slice has a FluentValidation validator.

Example for a GUID:

```csharp
public sealed class CancelJobCommandValidator
    : AbstractValidator<CancelJobCommand>
{
    public CancelJobCommandValidator()
    {
        RuleFor(x => x.JobId)
            .NotEmpty();
    }
}
```

Do **not** use numeric comparisons such as:

```csharp
RuleFor(x => x.JobId).GreaterThan(0);
```

for a `Guid`.

Validators own transport/application input shape validation:

- required fields
- lengths/ranges
- format
- simple cross-field input rules

Do not move aggregate state invariants out of the domain merely to put them in FluentValidation.

---

# 6. Handlers orchestrate; aggregates decide

A command handler normally performs some subset of:

1. resolve current actor
2. load required aggregate(s)
3. enforce ownership/cross-aggregate preconditions
4. call domain behavior
5. save through `IUnitOfWork`
6. map/return response

Example shape:

```csharp
public sealed class CancelJobCommandHandler(
    IRepository<Job> jobs,
    ICurrentUser currentUser,
    IUnitOfWork unitOfWork)
    : IRequestHandler<CancelJobCommand, CancelJobResponse>
{
    public async Task<CancelJobResponse> Handle(
        CancelJobCommand request,
        CancellationToken cancellationToken)
    {
        var userId = Ensure.NotNull(currentUser.Id);

        var job = Ensure.Found(
            await jobs.FirstOrDefaultAsync(
                new JobByIdForClientSpec(request.JobId, userId),
                cancellationToken),
            JobErrors.NotFound);

        job.Cancel(...);

        await unitOfWork.SaveChangesAsync(cancellationToken);

        return job.Adapt<CancelJobResponse>();
    }
}
```

The exact method/spec names above are illustrative. Use current code/brief names.

## Do not

- set domain state directly when an aggregate behavior owns it
- reproduce the same state-machine rule in the handler
- add EF Core to Application
- access a `DbContext`
- reintroduce `IApplicationDbContext`
- open a manual command transaction
- perform unrelated refactoring while adding the slice

---

# 7. Persistence uses the existing Application-owned abstractions

Relevant abstractions include:

```text
ISpecification<T> / Specification<T>
IReadRepository<T>
IRepository<T>
IUnitOfWork
IQueryService<TEntity,TDto>
```

Use the abstraction appropriate to the current pattern.

## Ownership-scoped reads

When the API should intentionally hide another user's resource, prefer the established owner-scoped
specification pattern so a non-owned resource resolves as not-found.

Where the approved behavior requires an explicit forbidden result, perform the explicit actor/ownership
check and use the project's typed `ForbiddenException` flow.

Do not choose 404 vs 403 casually; preserve the approved behavior.

---

# 8. Errors use the existing catalogs and exception model

Intrinsic domain violations:

```csharp
throw new DomainException(JobErrors.InvalidTransition);
```

Application/handler failures use the existing `ApiException` hierarchy, including as applicable:

```text
NotFoundException
ConflictException
ForbiddenException
BusinessRuleException
UnauthorizedException
ValidationException
```

Use:

```csharp
Ensure.Found(...)
Ensure.NotNull(...)
```

when they express the intended behavior.

Prefer the owning aggregate's error catalog:

```text
src/Craftsmen.Domain/<Context>/Errors/<Aggregate>Errors.cs
```

Cross-cutting concerns use the existing Application common error catalogs only when no aggregate owns the rule.

Do not introduce generic `Exception` or `InvalidOperationException` for expected business behavior.

---

# 9. Durable side effects are domain events + outbox

This is a critical rule.

For a state change whose side effect must survive process failure:

1. aggregate behavior raises a plain Domain-owned `IDomainEvent`
2. `SaveChanges` harvests the event through `DomainEventsToOutboxInterceptor`
3. aggregate state and outbox row commit atomically
4. the outbox dispatcher later publishes `DomainEventNotification<T>`
5. the notification handler performs the external/application side effect

Example conceptual domain behavior:

```csharp
public void Cancel(...)
{
    // validate invariant
    // update state/history

    RaiseDomainEvent(new JobCancelledDomainEvent(Id));
}
```

Do **not** add:

```csharp
await publisher.Publish(...);
```

after `SaveChangesAsync` for a durable business side effect.

Direct MediatR notifications are reserved for intentionally non-durable in-process concerns.

Events should carry identifiers/minimal durable facts, not rendered notification bodies, secrets,
HTTP context or unnecessary PII.

Outbox handlers must be retry-safe/idempotent.

---

# 10. Multiple saves are allowed inside a command

Because `TransactionBehaviour` owns the command transaction, a handler may have more than one
`SaveChangesAsync` call when the approved flow requires it.

Do not assume:

> "one handler must have exactly one save"

and do not replace multiple saves with manual transaction code merely for style.

Review the approved transaction semantics instead.

---

# 11. Response mapping uses current Mapster conventions

Use Mapster when mapping is appropriate.

Example:

```csharp
public sealed class CancelJobResponse
{
    public Guid Id { get; init; }
    public JobStatus Status { get; init; }

    public sealed class Mapping : IRegister
    {
        public void Register(TypeAdapterConfig config)
            => config.NewConfig<Job, CancelJobResponse>();
    }
}
```

Exact style must match the closest current response type.

Do not add AutoMapper.

Do not create a shared DTO solely to reduce duplicate property declarations across unrelated slices.

---

# 12. Wire the correct API host

Route ownership follows the actor/capability:

```text
ClientApi  → client actions
WorkerApi  → worker actions
AdminApi   → administrative actions
```

Use the actual repository path:

```text
src/Craftsmen.ClientApi/
src/Craftsmen.WorkerApi/
src/Craftsmen.AdminApi/
```

Do not reproduce historical path typos from old skills/docs.

Controllers remain thin:

```csharp
[HttpPost("{id:guid}/cancel")]
[ProducesResponseType<CancelJobResponse>(StatusCodes.Status200OK)]
public async Task<IActionResult> Cancel(
    Guid id,
    CancellationToken cancellationToken)
    => Ok(await Sender.Send(
        new CancelJobCommand(id),
        cancellationToken));
```

The exact route/status/response above is illustrative; follow the approved API contract.

## Authorization

Use the current controller/permission convention:

- authentication/role/permission at the API boundary
- resource ownership in Application

Do not assume `[Authorize]` alone is sufficient.

## OpenAPI

Every action declares its success response according to current project rules.

Do not manually repeat the uniform 400/401/403/404/500 ProblemDetails metadata that the shared operation
filter supplies.

Add endpoint-specific 409/404 metadata only when the current project rules require it.

---

# 13. Registration is normally automatic

Normal MediatR handlers and validators are discovered by the existing Application registration pipeline.

Do not add manual registrations for ordinary slices unless current repository code proves the component
falls outside automatic registration.

Feature/application services still follow the project's existing registration mechanism.

---

# 14. Testing is behavior-derived

Do not use a fixed "every command needs exactly these five tests" checklist.

Derive tests from the approved behavior and risks.

Consider when applicable:

- happy path
- validation boundary
- missing required data
- ownership/authorization
- invalid domain state
- transaction rollback
- persistence side effects
- status history
- outbox/domain event
- idempotency/concurrency
- provider failure semantics
- query filtering/order/paging
- regression reproduction

Example for a Job transition command might include:

```text
success
non-owned/missing job
invalid source state
status-history row
outbox row when a durable side effect exists
```

Another command may require a completely different matrix.

Use the current test builders/Hydrate/TestDbContext patterns.

For durable effects, assert durable evidence such as the outbox row, not direct `IPublisher.Publish`.

Remember: EF in-memory tests do not prove SQL Server/migration/provider behavior.

---

# 15. CancellationToken propagation

Pass the handler's `CancellationToken` through all async repository/query/service/unit-of-work calls.

Do not replace it with `CancellationToken.None`.

For external provider calls, use the token when the existing interface supports it.

---

# 16. Implementation checklist

Before declaring a new/changed slice implemented, confirm the applicable items:

- [ ] approved brief/design read
- [ ] closest current slice inspected
- [ ] owning feature selected correctly
- [ ] command/query marker correct
- [ ] request/handler/validator split by file
- [ ] response/input types owned by the slice
- [ ] domain behavior owns intrinsic invariant
- [ ] ownership/authorization behavior correct
- [ ] existing persistence abstractions used
- [ ] no EF leakage into Application
- [ ] no manual command transaction
- [ ] `CancellationToken` propagated
- [ ] typed errors/guards used
- [ ] durable effects use domain event + outbox
- [ ] response mapping matches Mapster convention
- [ ] correct API host/route/permission
- [ ] OpenAPI success metadata correct
- [ ] relevant behavior tests added
- [ ] focused tests pass
- [ ] broader build/test gates required by the brief pass

This checklist does not replace `/review`.

---

# Stop conditions

Stop implementation and return to the approved workflow if the slice exposes a new decision about:

- bounded-context ownership
- persistence/schema semantics
- public API semantics
- authorization/security
- transaction boundaries
- lifecycle/business behavior
- external provider contract
- required prerequisite/feature sequencing

Do not hide a design decision inside a CQRS handler.
