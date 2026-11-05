---
paths:
  - "MarketerSystem.Data/Migrations/**/*.cs"
  - "MarketerSystem.Data/Context/**/*.cs"
---

# Migration and schema rules

Treat schema changes as production-grade. The data is demo data today, but the Month-2 Azure SQL deployment
will run these same migrations.

## Commands

```powershell
dotnet ef migrations add <Name> --project MarketerSystem.Data --startup-project MarketerSysytem.Web
dotnet ef migrations remove   --project MarketerSystem.Data --startup-project MarketerSysytem.Web
dotnet ef migrations script <From> <To> --project MarketerSystem.Data --startup-project MarketerSysytem.Web
```

Startup applies migrations via `context.Database.Migrate()` **in Development only**.

## Startup trap: pending model changes (EF 10)

EF 10's `Migrate()` fails at startup if the model differs from the last snapshot. The usual causes are:

- **non-deterministic seeds**: `Guid.NewGuid()`, `DateTime.Now`/`UtcNow` inside `HasData`. Use fixed GUIDs and fixed
  dates (see the `ZuraGuid` / `SeedDateOffset` statics in `MarketerDBContext`).
- **implicit `DateTime` → `DateTimeOffset`** in seeds, which bakes in the machine's local offset. Always construct
  with an explicit `TimeSpan.Zero` offset.
- a model change without a migration.

After any `OnModelCreating` or seed change, run `dotnet ef migrations add` and check that the generated migration
contains **only** what you intended. An unexpected `UpdateData` means something non-deterministic is there.

## Safety

- Inspect both `Up` and `Down`. Call out lossy or impossible rollbacks.
- Review nullability, defaults, `HasPrecision`, max lengths, indexes, FK `OnDelete` behavior and the effect on
  existing rows.
- Prefer expand → backfill → contract for destructive column changes (e.g. collapsing the three `Sell` price
  columns, Known Issue #4).
- Seed data lives in `HasData` in `MarketerDBContext.SeedReferenceData`. Changing seed values produces
  `UpdateData` operations. That's expected, but review it.
- Never edit an already-applied migration. Add a new one.

## Verification

InMemory tests don't apply migrations. Prove schema behavior by running the app (auto-migrate) against LocalDB,
or by applying the migration to a scratch database, then checking with `sqlcmd -S "(localdb)\mssqllocaldb"`.
