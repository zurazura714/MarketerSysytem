---
paths:
  - "tests/**/*.cs"
  - "tests/**/*.ps1"
  - "tests/**/*.sh"
---

# Testing rules

Craftsmen uses xUnit, FluentAssertions, Moq and the repository's existing test builders/context patterns.

## Handler tests

Handler tests mirror Application feature folders. Follow the current repository's one-test-class-per-handler
organization when adding new handler tests.

Typical construction uses `TestDbContext.Create()`, real repository implementations over that context and the
context as `IUnitOfWork`, plus mocks for external/application ports.

Arrange data through existing `Builders` helpers / `Hydrate`.

Use FluentAssertions:

- async exception paths: `Func<Task> act = ...; await act.Should().ThrowAsync<T>()`
- synchronous domain methods: `Action act = ...; act.Should().Throw<T>()`

Do not introduce xUnit `Assert.Throws` where FluentAssertions is the project convention.

## Namespace trap

Do not name a test namespace segment `Domain`. It can shadow `Craftsmen.Domain` for tests that use the
`Domain.<Context>.X` shorthand and cause confusing compile errors.

## Test behavior, not template rows

For every changed behavior, consider the risks that actually apply:

- happy path
- validation boundaries
- missing required data
- authorization/ownership
- invalid domain state
- persistence side effects
- domain-event/outbox effects
- query filtering/order/pagination
- idempotency/concurrency
- regression case for a bug fix

Do not add meaningless tests solely to satisfy a fixed boilerplate matrix.

## Durable events

For durable domain events, assert durable evidence (for example the outbox row), not a direct
`IPublisher.Publish` call.

For Job transitions, assert persisted status and relevant status-history behavior where applicable.

## Relational limitations

EF in-memory handler tests do not prove SQL Server behavior, migrations, provider constraints, indexes,
generated SQL, defaults or collation/ordering behavior. Add LocalDB/integration/API verification when the
risk cannot be proven at unit/handler level.

Do not weaken or delete meaningful tests merely to make a new implementation pass.
