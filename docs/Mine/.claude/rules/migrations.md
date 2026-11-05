---
paths:
  - "src/Craftsmen.Infrastructure/Migrations/**/*.cs"
  - "src/Craftsmen.Infrastructure/Data/Configurations/**/*.cs"
---

# Migration and schema rules

Treat schema changes as production-grade even while Craftsmen is pre-production.

## Safety

- Prefer expand → backfill → contract for destructive column changes.
- Do not drop a column in the same release that stops writing it unless an explicitly approved clean break applies.
- Inspect both `Up` and `Down`.
- Call out intentionally lossy or impossible rollback.
- Review nullability, defaults, constraints, indexes, conversions and schema-qualified table names.
- Never assume "no Production yet" automatically authorizes destructive data loss.

ADR 0032's GUID baseline was an explicitly approved clean break because no environment held data worth preserving.
It is not a general precedent.

## Migration seed hazards

Regenerating/rebasing a migration baseline can silently drop explicit `InsertData` seed operations because the
model snapshot reproduces `HasData` but not arbitrary migration code.

Therefore:

- inspect seed-bearing migrations when regenerating a baseline
- run/extend `SeededLookupContractTests` where they protect current seed expectations
- do not move admin-mutable reference data into `HasData` just to make baseline generation easier; EF would
  then attempt to reconcile later admin edits back to model-tracked literals

"Integer-keyed" is not equivalent to "migration-seeded"; verify the current source of each lookup.

## Verification

Important migration behavior should be exercised against a temporary LocalDB database when practical.
The EF in-memory test context does not prove generated SQL, relational constraints, schema behavior or migration
`Up`/`Down` correctness.
