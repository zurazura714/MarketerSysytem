---
paths:
  - "src/Craftsmen.Infrastructure/Data/**/*.cs"
  - "src/Craftsmen.Infrastructure/Persistence/**/*.cs"
  - "src/Craftsmen.Infrastructure/**/*Repository*.cs"
  - "src/Craftsmen.Infrastructure/**/*QueryService*.cs"
  - "src/Craftsmen.Domain/**/*.cs"
---

# Persistence and identifier rules

Craftsmen uses EF Core 10 with SQL Server.

Entity configurations live under `Craftsmen.Infrastructure/Data/Configurations/`; migrations live under
`Craftsmen.Infrastructure/Migrations/`.

## Auditing and soft delete

- `AuditableEntityInterceptor` populates the standard audit fields.
- Soft deletes use the `Deleted` flag and the existing global query-filter configuration.
- New auditable/soft-deletable entities must preserve those conventions.

## Client-generated GUID identifiers

Transactional aggregate GUID keys use the project's client-generated GUID strategy and are assigned in
`Create(...)` before INSERT (currently `Guid.CreateVersion7()` where that convention applies).

Consequences:

- The aggregate ID exists before persistence and may be carried by a domain event raised during creation.
- GUID keys using this strategy are configured `ValueGeneratedNever`.
- A new aggregate must assign its key before tracking/persistence; `Guid.Empty` is not an acceptable fallback.
- Do not claim UUID v7 fixes SQL Server clustered-index locality. SQL Server's `uniqueidentifier` comparison
  order means that assumption is false for this project.
- Append-heavy tables may therefore cluster on a chronological column instead of the GUID key. Inspect the
  current mapping before creating a new high-write table.

## Integer-keyed lookup data

The project intentionally keeps small integer keys for lookup/reference concepts such as:

- `City`
- `Skill`
- `Role`
- `SupportTopic`
- `CancellationReason`
- `DisputeReason`
- `Permission` (`short`)

`Permission` is especially load-bearing because its database ID corresponds to the compiled permission enum
used by permission authorization.

"Integer-keyed" does not mean "migration-seeded." On a fresh database, inspect current migrations/configuration
before assuming a lookup exists. Historically `City`, `Permission`, `SupportTopic`, `CancellationReason` and
`DisputeReason` are migration-seeded, while `Skill` and `Role` are admin/dev-data managed.

Do not hard-code counts of aggregates/lookups in guidance; named behavior is more stable.

## Generic key lookup

Use the existing generic `GetByIdAsync<T,TKey>` pattern where applicable. Passing the wrong key type is intended
to be a compile-time error. Do not add per-key-type overloads simply to bypass that safety, and do not use the
boxed escape hatch casually.

## Query behavior

- Keep EF-specific types out of Application.
- Preserve the specification evaluator/repository semantics.
- Prefer server-side filtering and projection.
- Do not introduce N+1 query patterns or accidental client-side evaluation.
- For read-heavy changes, inspect/trace generated SQL when correctness or performance is material.

## Structural invariants

Use database constraints/indexes for structural uniqueness that must survive races. Domain/handler checks are
not substitutes for the final database guarantee.

Provider-specific behavior that matters to correctness must be verified against SQL Server/LocalDB, not only
the EF in-memory test context.
