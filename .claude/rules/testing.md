---
paths:
  - "MarketerSystem.Tests/**/*.cs"
---

# Testing rules

xUnit v3 + Shouldly + Moq + EF Core InMemory. **Never FluentAssertions** (it went commercial and was removed).

```powershell
dotnet test MarketerSystem.Tests/MarketerSystem.Tests.csproj
dotnet test MarketerSystem.Tests/MarketerSystem.Tests.csproj --filter "FullyQualifiedName~SellServiceTests"
```

## Two-tier strategy

1. **Service behavior tests: EF InMemory + real repositories.** Build the context with
   `InMemoryContextFactory.Create()` (unique DB per test), construct real `XRepository(_db)` instances, and pass
   `_db` as the `IUnitOfWork`. Queries, tracking and commits run for real. Mocks can't fake `IQueryable`
   translation, and `ToListAsync` throws on mocked lists.
2. **Orchestration contracts: Moq.** Only `ServiceBase`'s "repo call + commit" contract is pinned with mocks, in
   `ProductServiceTests`. Don't spread mocks into behavior tests.

## Conventions

- Layout mirrors the layer: `Services/<X>ServiceTests.cs`, `Domain/<Policy>Tests.cs`,
  `Repositories/<X>RepositoryTests.cs`.
- Two context patterns, both valid: a class that holds the context in a field is `public sealed class … : IDisposable`
  and disposes it (`SellServiceTests`); a test that creates its own context uses
  `using var db = InMemoryContextFactory.Create();` (`BonusPaymentRepositoryTests`). Pure domain tests
  (`GenerationChainTests`) and Moq tests (`ProductServiceTests`) need neither.
- Name tests `Method_Condition_Expected` (e.g. `CreateSellAsync_MissingProduct_ThrowsArgumentException`).
- Use Shouldly assertions: `result.ShouldBe(x)`, `await Should.ThrowAsync<T>(() => …)`.
- Direct `_db.SaveChangesAsync()` calls in a test body pass `TestContext.Current.CancellationToken` (xUnit v3,
  analyzer xUnit1051).
- InMemory doesn't apply `HasData` seeds. Every test seeds exactly what it needs, with explicit IDs.
- The test folder `Domain/` uses the namespace `MarketerSystem.Tests.Domain`. Reference production domain types with
  full `using MarketerSystem.Domain.…` directives, never a `Domain.X` shorthand, which would resolve to the test namespace.

## What to test

For each changed behavior, pick the risks that actually apply: the happy path, null/invalid input (400 exception
type), missing references, transaction atomicity (nothing persisted on failure), idempotent re-runs, filter
boundaries (inclusive/exclusive), the payout math with exact decimals, and a regression test for every bug fix that
**fails before the fix**.

## Limits of InMemory

It doesn't prove SQL translation, constraints, cascades, collation, precision rounding or migrations. When those
matter, `/verify` proves them against LocalDB. In particular, InMemory keeps money **unrounded** (`0.6275`), while
SQL Server stores `0.63` (§6 #12): assert the domain's value in unit tests, and check the stored value in `/verify`. Never weaken or delete a meaningful test to make new code pass.
Keep the test count in `CLAUDE.md` current (`/complete` does this).
