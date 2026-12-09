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

## Skips and shared LocalDB

Skips come in two kinds (report both per the CLAUDE.md evidence line):

- **Dependency unavailable — unexecuted, never a pass:** `Assert.SkipUnless(fixture.Available, …)` in
  `Integration/**` and `Documentation/**` (LocalDB or a booted host unreachable); `Assert.SkipWhen` in
  `Architecture/` (repository sources unreachable).
- **Platform-specific — legitimate, listed separately:** a test that skips on a platform it does not apply to
  (for example an `Assert.SkipUnless(OperatingSystem.IsWindows(), …)` guard).

On Windows with LocalDB running, the expected skip count is 0.

Fixtures use fixed LocalDB database names (for example `CraftsmenPipelineIT`, `CraftsmenOutboxIT`) and
collections run sequentially (`TestParallelization.cs`). Never run two `dotnet test`
processes against LocalDB at once, including from two worktrees: they interfere, and the symptoms read as
unrelated failures or skips.

## Fixture-owned databases

Some fixtures create and drop their own LocalDB database (`EnsureDeletedAsync`), for example `CraftsmenPipelineIT`,
`CraftsmenOutboxIT` and `CraftsmenOpenApiIT` on `(localdb)\MSSQLLocalDB`. This is not a general exemption from the
rule that destructive database actions need the owner's authorization. It is allowed only when both hold:

- **Authorized test scope:** the run is the stage's own test gate (`dotnet build` plus the relevant tests) or the
  filter the brief or the owner named — never an ad-hoc command written to create, reset or drop a database.
- **Verified scratch target:** for a fixture that is new, or whose connection string the change touches, first
  confirm in its source that it targets `(localdb)\MSSQLLocalDB` and a dedicated database that no other fixture and
  nothing outside the tests uses. A fixture that points anywhere else — the developer's database, the design-time
  factory's fallback, any other server — does not run until the owner authorizes it.

Nothing else is covered: no manual `DROP` or reset, no `DevSeed__Reset=true`, no other database.

## Relational limitations

EF in-memory handler tests do not prove SQL Server behavior, migrations, provider constraints, indexes,
generated SQL, defaults or collation/ordering behavior. Add LocalDB/integration/API verification when the
risk cannot be proven at unit/handler level.

Do not weaken or delete meaningful tests merely to make a new implementation pass.
