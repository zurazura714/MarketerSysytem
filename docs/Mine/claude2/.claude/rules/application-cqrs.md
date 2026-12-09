---
paths:
  - "src/Craftsmen.Application/**/*.cs"
---

# Application / CQRS rules

Application depends on Domain at the package level and remains EF-free.

## Slice structure

All operations go through MediatR.

- One type per file.
- File name matches type name exactly.
- One slice owns its own request/response/input types.
- Do not share DTOs across independent slices just because their shapes currently match.
- Commands live under `<Feature>/Commands/<Action>/`.
- Queries live under `<Feature>/Queries/<Action>/`.
- Specifications live under `<Feature>/Specifications/`, not inside command/query folders, unless the
  current repository has an explicitly newer convention.
- Feature-level shared types belong in a dedicated feature subfolder only when genuinely shared within
  that feature.

Standard slice files:

- `XCommand.cs` / `XQuery.cs` — request record only.
- `XCommandHandler.cs` / `XQueryHandler.cs` — handler.
- `XCommandValidator.cs` / `XQueryValidator.cs` — FluentValidation validator.
- `XResponse.cs` / `XResponseItem.cs` — response when needed.
- `X<Name>Input.cs` — per-slice nested input where needed.

Commands implement `ICommand` / `ICommand<TResponse>` from `Common/Messaging`, never raw `IRequest`.
That marker is what places commands inside `TransactionBehaviour`. `CommandMarkerContractTests` protects
this convention. Queries use `IRequest` / `IRequest<T>` and are not transaction-wrapped.

Registration is automatic through the existing application registration methods (`AddCqrsPipeline`,
`AddApplicationDomainServices`). Do not manually register a normal new handler/validator unless the current
code explicitly requires it.

## Persistence boundary

Use the application-owned persistence kernel:

- `ISpecification<T>` / `Specification<T>`
- `IReadRepository<T>`
- `IRepository<T>`
- `IUnitOfWork`
- `IQueryService<TEntity,TDto>`

Infrastructure implements these abstractions.

`IApplicationDbContext` was deliberately deleted. Do not reintroduce it.

Use `IQueryService<TEntity,TDto>` / Mapster projection for projected reads when it fits the existing pattern.
Do not add AutoMapper.

## Transactions

`TransactionBehaviour` wraps every `ICommand` (ADR 0031).

- A command handler may call `SaveChangesAsync` more than once and remain atomic.
- Do not call the project's manual transaction helper from a handler; the pipeline owns the command transaction.
- Cache invalidation owned by the handler happens only after the relevant `SaveChangesAsync` succeeds.

## Current user, authorization and ownership

`ICurrentUser.Id` is `Guid?`; guard it with `Ensure.NotNull`.

Authorization has two separate concerns:

- coarse permission/role authorization at the API boundary
- resource ownership/actor authorization in handlers

Ownership may be enforced by:

- an owner-scoped specification that intentionally returns 404 to a non-owner, or
- an explicit ownership check using the current typed authorization exception pattern

Do not load a resource broadly and forget the actor constraint.

## Errors and guards

Use the existing hierarchy:

- `DomainException(Error)` for intrinsic domain rule violations.
- `ApiException` hierarchy in handlers, including:
  - `NotFoundException`
  - `ConflictException`
  - `ForbiddenException`
  - `BusinessRuleException`
  - `UnauthorizedException`
  - `ValidationException`

Use owning aggregate error catalogs where appropriate. Cross-cutting application errors use the existing
`AuthErrors`, `VerificationErrors`, `CommonErrors` style.

Use `Ensure.Found` / `Ensure.NotNull`. Do not introduce `InvalidOperationException` for expected business flows.

## Handler discipline

- Handlers orchestrate authorization, cross-aggregate preconditions and domain behavior.
- Entities own intrinsic state transitions.
- Propagate the incoming `CancellationToken` through every async call.
- Durable side effects originate as domain events/outbox work; do not publish them directly with `IPublisher`
  after save.
- Before adding a new slice, inspect the closest current slice in the same feature and match current imports,
  ordering and structure rather than copying a stale skill example.
