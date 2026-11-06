---
name: marketer-migration-safety
description: |
  MarketerSystem guidance for designing, implementing, verifying, and reviewing EF Core 10 / SQL
  Server schema and seed changes: OnModelCreating edits, new or changed columns, precision,
  nullability, indexes, FK cascade behavior, HasData seeds, data backfills, and migration
  rollback. Use when work touches MarketerSystem.Data (context or migrations) or an entity shape that
  maps to a column. Not permission to make a schema decision: the approved ADR/brief and
  .claude/rules/migrations.md come first.
---

# MarketerSystem migration safety

**Not the authority.** Read first: the approved brief/ADR, `.claude/rules/migrations.md`,
`.claude/rules/persistence.md`, `MarketerSystem.Data/Context/MarketerDBContext.cs`, and the latest migration +
`MarketerDBContextModelSnapshot.cs`.

## 1. Before generating

- [ ] The schema change is in the approved brief: columns, types, nullability, defaults, `OnDelete`.
- [ ] New `decimal` money → `HasPrecision(18, 2)` in `OnModelCreating`.
- [ ] New strings have `[MaxLength]`; anything unbounded is deliberate.
- [ ] New FKs have an explicit `OnDelete` decision. The default cascade has already caused data-loss paths (§6 #1).
- [ ] Seed edits use fixed values only: no `Guid.NewGuid()`, no `DateTime.Now`, `DateTimeOffset` with `TimeSpan.Zero`.
- [ ] Existing rows: does a new non-nullable column need a default or backfill?

## 2. Generate and inspect

```powershell
dotnet ef migrations add <PascalCaseName> --project MarketerSystem.Data --startup-project MarketerSysytem.Web
```

Then read the generated `Up` **and** `Down`:

- [ ] Only the intended operations appear. **An unexpected `UpdateData`/`InsertData` means non-determinism** somewhere
      in `HasData`. Fix the seed and regenerate, rather than accepting it.
- [ ] Column drops or renames: is data preserved? Prefer expand → backfill → contract over drop-and-add.
- [ ] `Down` truly reverses `Up`, or the loss is called out in the brief/review.
- [ ] The snapshot diff matches the migration.

## 3. Prove it on LocalDB

InMemory tests prove none of this.

```powershell
dotnet run --project MarketerSysytem.Web     # Development auto-migrates MarketerDB on startup
sqlcmd -S "(localdb)\mssqllocaldb" -d MarketerDB -Q "SELECT TOP 1 * FROM __EFMigrationsHistory ORDER BY MigrationId DESC"
sqlcmd -S "(localdb)\mssqllocaldb" -d MarketerDB -Q "EXEC sp_columns <Table>"
```

- [ ] The app starts (no pending-model-changes failure).
- [ ] Columns, precision and FKs are as designed (`sp_columns`, `sp_fkeys <Table>`).
- [ ] For risky changes, apply to a scratch database first: change `initial catalog` via
      `ConnectionStrings__MarketerDBContext` for one run, never by editing `appsettings.json`.

## 4. Review checklist

P0 if: data loss without approval, a cascade that deletes financial rows (Sells/BonusPayments) without an explicit
decision, or a non-deterministic seed that breaks startup. P1 if: missing precision on money, no backfill for
non-nullable on populated tables, an irreversible `Down` that isn't called out, or a schema change not covered by the brief.

## 5. Known schema debts (don't fix incidentally)

The three `Sell` price columns (Known Issue #4), `GenerationLinker` `MaxLength(50)` (#5), the dead
`Distributor.PassportID` column, and the all-cascade FKs (§6 #1). Each needs its own design.

Not a schema debt: the `DocumentType.Pasport` enum typo. Enums are stored and serialized as integers, so renaming a
member needs no migration and changes no JSON. **Renumbering** enum values, however, *is* a data migration (it
needs a backfill of the stored ints).
