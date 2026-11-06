---
paths:
  - "MarketerSystem.Service/**/*.cs"
  - "MarketerSystem.Abstractions/**/*.cs"
---

# Service-layer and abstractions rules

Business logic lives in `MarketerSystem.Service`. Controllers validate, map and delegate; repositories only
query and track.

## Dependencies

- Service references **Abstractions and Common** (and Domain through Abstractions), never Repository or Data. It
  depends on repository *interfaces* (`IXRepository`) and `IUnitOfWork`. Its EF packages are
  `Microsoft.EntityFrameworkCore` (`Include`, `ToListAsync`, `ToDictionaryAsync`, …) and
  `Microsoft.EntityFrameworkCore.Relational` (`AsSplitQuery`), used only to compose queries on `Set()`.
- Abstractions holds `IRepositoryBase<T>`, `IUnitOfWork`, `IServiceBase<T>` and the per-entity `IXRepository` /
  `IXService`. Most per-entity interfaces are one-line markers. Add members only when a service exposes real behavior.

## Shape of a service

- `XService(IUnitOfWork context, IXRepository repo, …other repos) : ServiceBase<X, IXRepository>(context, repo), IXService`,
  with a primary constructor (`BonusPaymentService` still uses an explicit constructor; that's fine, so leave it).
- `ServiceBase` gives `FetchAsync`, `ListAsync`, `SaveAsync` (repo save + commit), `SaveChangesAsync`, and
  `DeleteAsync`. Simple CRUD uses these.
- Methods return **materialized** results (`List<T>`, `T?`). `IQueryable` never leaves the service.
- Compose queries on `_repository.Set()` (`Where`, `Include`, `AsSplitQuery` for more than one collection Include),
  then materialize. Filters must translate to SQL; never load a table to filter it in memory.
- Batch-load related rows with one `Contains` query instead of per-item lookups (no N+1). See
  `GenerateBonusPaymentsForPeriodAsync`.

## Transactions

- A single mutation commits immediately via `ServiceBase.SaveAsync`/`DeleteAsync`.
- A **multi-step** operation uses repo-level `SaveAsync`/`DeleteAsync` calls and **one** `_context.CommitAsync()` at
  the end, so it is atomic. Examples are `DistributorService.UpdateAsync` and
  `BonusPaymentService.GenerateBonusPaymentsForPeriodAsync`.
- Tracked entities persist on commit without being re-saved (`RepositoryBase.SaveAsync` is add-if-detached).
- There is no concurrency protection yet (`CLAUDE-project.md` §6 #2). Any change that reads, then decides, then writes
  shared state (payouts above all) must address it explicitly in its design.

## Errors

Throw, don't return error codes. `GlobalExceptionHandler` maps:

| Throw | HTTP |
|---|---|
| `ArgumentNullException` / `ArgumentException` | 400 |
| `InvalidOperationException` | 409 |
| `KeyNotFoundException` | 404 |
| anything else | 500 |

Use `ArgumentNullException.ThrowIfNull` for null inputs. Missing *referenced* rows (a product or recruiter that
doesn't exist) are `ArgumentException` (400). Be aware that EF Core itself throws `InvalidOperationException` for
internal errors, which surface as 409 (§6 #6), so don't rely on 409 meaning "business conflict" in tests.

## Business rules

Rates, limits and formats come from `MarketerSystem.Domain/Policies` (`BonusPercentages`, `GenerationChain`).
Services orchestrate; they don't hard-code percentages or parse the linker.

Money is computed unrounded today, and SQL Server rounds on insert (half away from zero, `CLAUDE-project.md` §6 #12).
Don't add `Math.Round` casually: its default is banker's rounding, which would change stored amounts. Any rounding
change is a payout-rule decision (`marketer-payout-rules`).

## Registration

Every new repository and service is registered `AddScoped` in `AddRepositoriesAndServices` in
`MarketerSysytem.Web/Program.cs`. There is no assembly scanning.
