---
paths:
  - "MarketerSystem.Data/Context/**/*.cs"
  - "MarketerSystem.Repository/**/*.cs"
---

# Persistence rules

EF Core 10 on SQL Server: LocalDB `(localdb)\mssqllocaldb`, database `MarketerDB`, in development.

## DbContext = Unit of Work

- `MarketerDBContext` implements `IUnitOfWork` (`CommitAsync` = `SaveChangesAsync`, `RollbackAsync` =
  `ChangeTracker.Clear()`). It is registered via `AddDbContext<MarketerDBContext>()` **and**
  `AddScoped<IUnitOfWork, MarketerDBContext>()`. These are **two different instances** per scope (`CLAUDE-project.md`
  §6 #11). App code must use `IUnitOfWork` (repositories get it, and `RepositoryBase` casts it). Never inject
  `MarketerDBContext` directly into a repository or service, or its changes won't be part of `CommitAsync()`.
- **Lazy loading is off** (no proxies). The `virtual` navigations load only via `Include` or when already tracked.
- Model configuration lives in `OnModelCreating`, and the data annotations on the entities stay valid. There are no
  `IEntityTypeConfiguration` classes yet, so follow the current inline style unless a design introduces them.
- Money columns need explicit `HasPrecision(18, 2)`. A new decimal without it is a review finding.
- Relationship and cascade choices are schema decisions. **Today every FK cascades** (Sells and BonusPayments go
  with their Distributor/Product; see `CLAUDE-project.md` §6 #1). A new FK must state its `OnDelete` deliberately.

## Repositories

- `RepositoryBase<T>` takes `IUnitOfWork` and casts it to `MarketerDBContext` (it throws `ArgumentException` otherwise).
- Contract: `FetchAsync(id)` (`FindAsync`, no Includes), `Set()` (composable `IQueryable`), `SaveAsync`
  (add-if-detached), `DeleteAsync(id|entity)`. **Repositories never commit**; services do.
- Per-entity repositories are primary-constructor one-liners. Put entity-specific query logic in the **service**
  over `Set()`, not in new repository methods, unless several services need the same query.

## Query behavior

- Server-side filtering only, with no accidental client evaluation and no N+1.
- Use `AsSplitQuery()` when including more than one collection.
- Read-only queries may use `AsNoTracking()` when the result isn't mutated. Today none do; adding it is fine where
  it's clearly safe.
- InMemory tests don't prove SQL translation, constraints, collation (`Contains` case sensitivity) or cascade
  behavior. Verify those against LocalDB (`/verify`).
