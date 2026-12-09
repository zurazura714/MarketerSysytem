---
name: craftsman-migration-safety
description: |
  Craftsmen-specific operational guidance for designing, implementing, verifying, and
  reviewing EF Core / SQL Server schema and data migrations. Use when work touches
  entity configuration, migrations, indexes, constraints, nullability, seed/reference
  data, key generation, backfills, baseline regeneration, rollback strategy, or
  deployment sequencing. This skill is not permission to make a schema decision:
  follow the approved ADR/brief and current persistence rules first.
---

# Craftsmen migration safety guide

Use this skill whenever a change affects database schema or migration data behavior.

The key principle is:

> **Treat migrations as production-grade even while Craftsmen is pre-production.**

The absence of Production does not make destructive or ambiguous data changes automatically safe.

This skill provides migration execution/review guidance.
It does not replace `/design`, the approved ADR, the implementation brief, or `.claude/rules/migrations.md`.

---

# 1. Establish the migration contract

Before creating or reviewing a migration, read:

1. approved ADR/design
2. implementation brief
3. root `CLAUDE.md`
4. `.claude/rules/persistence.md`
5. `.claude/rules/migrations.md`
6. relevant entity/configuration
7. current model snapshot
8. recent related migrations
9. relevant seed/lookup tests
10. `docs/ENVIRONMENTS.md` when deployment/config behavior matters

If a schema change is not clearly approved, do not encode it inside implementation.

Return to `/design` when the change affects:

- persistence semantics
- ownership/cardinality
- lifecycle representation
- public contract implications
- data-retention meaning
- destructive migration strategy
- key strategy
- reference-data authority

---

# 2. Classify the migration

Classify the work before generating anything.

## Additive

Examples:

- new nullable column
- new table
- new non-breaking index
- new FK where existing data already satisfies it
- new optional relationship

Usually lowest risk, but still review deployment/runtime behavior.

## Transitional

Examples:

- replace one representation with another
- split/merge a column
- change nullable → required
- move data between tables
- change relationship/cardinality
- change enum/status storage

Usually requires:

```text
expand
→ backfill
→ switch readers/writers
→ contract
```

Possibly across multiple releases.

## Destructive

Examples:

- drop column/table
- truncate/reset data
- incompatible type conversion
- remove enum/status rows
- rebuild baseline and discard history
- recreate DB

Requires explicit approval and a clearly stated reason.

Do not hide a destructive change inside an "add migration" implementation step.

---

# 3. Prefer expand → backfill → contract

For changes that replace existing data representation, default to:

## Expand

Add the new schema while old reads/writes still work.

Examples:

- add nullable replacement column
- add new table
- add dual-write support if approved

## Backfill

Populate new representation safely.

Consider:

- deterministic conversion
- batching if data can be large
- null/invalid legacy rows
- rollback behavior
- idempotency

## Contract

Remove old schema only after the application no longer depends on it.

Do not drop old data in the same release merely because the code stopped writing it unless an approved clean break explicitly allows it.

---

# 4. Clean-break migrations are exceptional

The project may contain past migrations/ADRs that intentionally recreated/reset databases.

Treat those as **documented exceptions**, not precedent.

A clean break is acceptable only when the approved decision explicitly states:

- which environments/data may be discarded
- why preservation is unnecessary
- required reset procedure
- deployment order
- rollback implications

Do not conclude:

> "We did it once before, so dropping/recreating is fine."

Historical one-off exceptions do not establish general migration policy.

---

# 5. Generate migrations from the model change

Normal sequence:

1. update entity/domain model as approved
2. update EF configuration
3. build successfully
4. generate migration
5. inspect generated migration
6. inspect snapshot
7. edit migration only when needed for safe data transition
8. verify against LocalDB/SQL Server

Typical command:

```bash
dotnet ef migrations add <Name> --project src/Craftsmen.Infrastructure
```

Use the repository's current design-time factory/startup convention; any EF command that connects to a database
needs the explicit target in CLAUDE.md → *Build and test*.

Do not create a migration first and reverse-engineer code to match it.

---

# 6. Always inspect `Up`

Never accept generated `Up` blindly.

Review:

- created/dropped objects
- column type
- nullability
- length/precision
- defaults
- computed values
- FK delete behavior
- indexes
- unique constraints
- schema qualification
- data updates/inserts/deletes
- ordering of operations

Ask:

> Could valid current data make this operation fail?

and:

> Could this operation silently reinterpret existing data?

---

# 7. Always inspect `Down`

`Down` must be reviewed even if rollback is uncommon.

Classify rollback as:

## Fully reversible
Old schema/data can be restored.

## Structurally reversible but data-lossy
Schema can be recreated, but deleted/transformed values cannot be recovered.

## Intentionally irreversible
Rollback cannot safely restore the prior meaning.

Document non-reversibility honestly.

Do not write a fake `Down` that compiles but pretends lost information is recoverable.

If rollback limitations materially affect deployment strategy, surface them in the brief/ops docs.

---

# 8. Nullability changes need data proof

For:

```text
nullable → required
```

verify existing rows first.

Safe patterns include:

```text
add/backfill
→ validate
→ make required
```

or an approved deterministic default where the default is semantically correct.

Do not add a fake default merely to make the migration succeed.

For:

```text
required → nullable
```

consider whether domain invariants and application validation also changed.

Schema nullability and domain semantics must stay aligned.

---

# 9. Type conversions require semantic review

Changing type can be data-lossy even when SQL accepts it.

Examples:

- string → int
- decimal precision reduction
- datetime/date conversion
- Guid/string conversion
- enum backing-value change
- Unicode/non-Unicode
- max length reduction

Review:

- invalid values
- truncation
- precision
- collation
- timezone meaning
- conversion order
- fallback behavior

Do not rely on implicit SQL conversion for business-critical data.

---

# 10. Foreign keys and delete behavior

For every new/changed relationship, inspect:

- required vs optional
- FK column nullability
- delete behavior
- cascade cycles
- soft-delete interaction
- orphan behavior
- existing rows

Do not introduce cascade delete just because EF defaults to it.

For auditable/business data, accidental cascade can be severe.

Ensure relationship semantics match the approved aggregate/domain model.

---

# 11. Structural invariants belong in the database when needed

Race-sensitive invariants should have database enforcement where appropriate.

Examples:

- one review per Job/side
- one offer per worker per Job
- unique external reference
- single active relation where modeled structurally

A handler pre-check is not enough under concurrency.

When adding a unique constraint/index, verify existing data has no duplicates before migration.

If deduplication policy is undefined, stop and return to `/design`.

---

# 12. Index review

For each new/changed index, ask:

- what query/constraint requires it?
- filter/order columns?
- selectivity?
- uniqueness?
- write cost?
- include columns?
- clustered/nonclustered behavior?
- existing overlapping index?

Do not add indexes by reflex.

Do not drop an index without checking:
- constraints
- current query usage
- uniqueness semantics

For high-write tables, consider insert pattern and clustered-key behavior.

---

# 13. Client-generated GUID key rules

Transactional aggregate GUID keys use the project's client-generated strategy.

Where applicable:

- ID assigned before INSERT
- `ValueGeneratedNever`
- current key-generation convention preserved

Do not switch an existing aggregate to DB-generated GUIDs casually.

Do not assume UUID v7 guarantees append-friendly SQL Server clustered ordering.

SQL Server `uniqueidentifier` comparison semantics make that assumption unsafe.

For append-heavy tables, inspect current clustered/index strategy before adding a new table patterned on GUID PK.

---

# 14. Integer-key lookup/reference data

Keep the distinction:

```text
integer-keyed
≠
migration-seeded
```

Before changing a lookup, determine its authority:

- migration seed
- admin-managed
- Development seed
- enum-backed/stable internal contract

Examples of lookup concepts may include:

- City
- Skill
- Role
- SupportTopic
- CancellationReason
- DisputeReason
- Permission

Do not infer seed behavior from key type.

---

# 15. Permission IDs are load-bearing

Permission database IDs map to compiled authorization semantics.

Do not:

- renumber Permission rows
- regenerate arbitrary IDs
- reseed them differently
- treat them as ordinary mutable lookup data

unless an explicit authorization migration decision exists.

Changing permission IDs can silently break `[HasPermission(...)]` behavior.

---

# 16. Baseline regeneration seed hazard

This project has a known EF migration hazard:

> model-snapshot/baseline regeneration can preserve `HasData` but lose explicit migration `InsertData`.

Therefore, when regenerating/rebasing a baseline:

1. inspect old migrations for manual `InsertData`
2. compare fresh-database expected lookup contents
3. run/extend `SeededLookupContractTests`
4. inspect generated migration manually
5. verify a fresh LocalDB database

Do not assume a green build/test suite proves migration seed completeness.

Many tests use EF in-memory and never apply migrations.

---

# 17. Do not "fix" seed loss by moving mutable data into `HasData`

If a lookup is admin-mutable, do not move it to `HasData` merely because baseline generation is easier.

Why:

`HasData` is model-tracked.

Future migrations may try to reconcile admin-edited rows back to compile-time literals.

That turns mutable production/reference data into EF-owned configuration data.

Only use `HasData` when the model intentionally owns those exact values.

---

# 18. Seed changes require identity/stability review

When changing seeded rows, determine:

- is ID externally/reference stable?
- is code compiled against the ID?
- do `.http` samples depend on it?
- do clients persist the ID?
- can row be renamed instead of replaced?
- can it be deleted safely?

Avoid delete + reinsert when identity matters.

For admin-managed taxonomies, migrations should not casually overwrite current names/state.

---

# 19. Soft delete and audit behavior

New entities should preserve current audit/soft-delete conventions when applicable.

Verify:

- base type
- audit interceptor compatibility
- global query filter
- indexes consider `Deleted` where relevant
- uniqueness semantics with soft-deleted rows
- delete behavior does not bypass domain/soft-delete policy

A unique index may need filtered semantics if soft-deleted rows should not block reuse.

Do not invent that behavior without approved requirements.

---

# 20. SQL Server/LocalDB is the relational proof target

EF in-memory tests do **not** prove:

- migrations
- FK enforcement
- unique constraints
- default constraints
- computed columns
- SQL type behavior
- collation
- filtered indexes
- transaction/locking behavior
- query translation

For migration-sensitive features, use LocalDB/SQL Server verification.

Do not declare migration safety based solely on handler tests.

---

# 21. Safe LocalDB verification

Use a fresh, isolated LocalDB database, never the developer's normal database (*Host-boot safety* in
`craftsman-http-verification`). Every EF command that connects needs the explicit, verified target required in
CLAUDE.md → *Build and test*; the design-time factory's default is a remote shared database, not LocalDB.

Verify:

1. migration applies from current schema
2. application starts
3. affected write succeeds
4. affected read succeeds
5. negative constraint case behaves correctly
6. expected backfill/data conversion occurred
7. rollback when materially required and safe to test

Never reset a database automatically: any destructive reset or `Down` test needs the owner's authorization naming the
target database.

Never run destructive migration testing against Integration/Staging/Production from this workflow.

---

# 22. Migration verification for existing data

When a migration transforms existing data, create representative pre-migration rows.

Include edge cases:

- null
- empty
- max length
- legacy enum/status
- duplicates
- orphaned references if historically possible
- soft-deleted rows

Then apply migration and inspect results.

Do not verify only the empty-database path when existing data matters.

---

# 23. Multiple-migration deployment sequencing

Some changes require staged deployment.

Example:

```text
Release A:
- add nullable column
- application writes old + new

Backfill:
- populate new column

Release B:
- application reads new
- enforce non-null

Release C:
- remove old column
```

If sequencing spans releases, document it in:
- ADR/brief
- deployment/operations docs

Do not compress multi-release strategy into one migration for convenience.

---

# 24. Migration naming

Use a descriptive migration name reflecting schema intent.

Good:

```text
AddPhoneVerificationReference
AddUniqueReviewPerJobSide
BackfillWorkerSkillLinks
```

Avoid vague:

```text
UpdateDb
Changes
FixMigration
```

Do not include Jira/ADR number unless the repository convention specifically uses it.

---

# 25. Historical migrations

Normally:

- do not edit a migration that may already have been applied to a shared environment
- add a new corrective migration

Editing historical migrations is only safe when repository/environment state explicitly permits it, such as an approved local-only baseline reset.

Because Integration exists, always verify whether a migration has already been deployed before rewriting it.

Do not infer deploy state from Git age alone.

---

# 26. Environment awareness

Current environment model:

```text
Development
Integration
Staging
Production
```

Current deployment reality may differ by time; check `docs/ENVIRONMENTS.md`.

Do not:
- use Development reset rules for Integration
- assume future Staging/Production are disposable
- include secrets in migrations
- encode environment-specific credentials in migration code

Migrations should generally be environment-independent.

---

# 27. Data backfills

For backfills, decide:

- SQL migration vs application job/script
- volume
- transaction size
- lock duration
- idempotency
- retryability
- auditability
- invalid legacy-data handling

A small deterministic update can be migration SQL.

A large/operationally risky backfill may need staged tooling.

If scale/behavior is unknown and matters, return to `/design`.

---

# 28. Raw SQL in migrations

Raw SQL is acceptable when EF migration APIs cannot express the safe change clearly.

When using it:

- schema qualify names
- make SQL Server syntax explicit
- avoid environment-specific assumptions
- parameterize where relevant
- comment why raw SQL is required
- review rollback
- test in LocalDB/SQL Server

Do not use raw SQL merely because it is faster to type.

---

# 29. Concurrency during deployment

For online/backward-compatible migrations, think about old/new application versions overlapping.

Ask:

- can old code read new schema?
- can new code read old schema before migration?
- will dual-write diverge?
- are new constraints compatible with old writes?
- can index creation block?

Even in pre-production, design migrations in a way that can mature into safe release practice.

---

# 30. Review checklist

When `/review` or `/pr-review` sees schema changes, check:

### Intent
- [ ] schema change approved
- [ ] migration matches brief

### Up
- [ ] nullability
- [ ] types/precision
- [ ] defaults
- [ ] indexes
- [ ] constraints
- [ ] FK/delete behavior
- [ ] data operations
- [ ] schema qualification

### Down
- [ ] valid
- [ ] data-loss limitations documented

### Data
- [ ] existing data considered
- [ ] backfill correct
- [ ] duplicates handled
- [ ] legacy values handled

### Keys/indexes
- [ ] GUID generation correct
- [ ] `ValueGeneratedNever` preserved
- [ ] clustered/index assumptions correct

### Seeds
- [ ] migration seed preserved
- [ ] no accidental `HasData` ownership
- [ ] Permission IDs stable
- [ ] `SeededLookupContractTests` considered

### Verification
- [ ] LocalDB/SQL Server proof
- [ ] fresh DB path if relevant
- [ ] upgrade path if relevant
- [ ] constraints exercised

---

# 31. PR-review severity guidance

Use actual data/deploy risk.

## P0 — BLOCKER

Possible examples:

- migration drops/irreversibly corrupts important existing data without approval
- permission-ID rewrite breaks authorization globally
- migration can render deployed DB unusable

## P1 — MUST FIX

Examples:

- required backfill missing
- non-null migration fails on existing rows
- unique constraint added with existing duplicates
- unsafe cascade delete
- migration seed silently lost
- GUID key misconfigured causing inserts/updates to behave incorrectly
- historical deployed migration rewritten
- schema behavior differs from approved design
- rollback/deploy sequencing materially unsafe

## P2 — SHOULD FIX

Examples:

- missing lower-risk relational verification
- redundant/materially inefficient index
- rollback limitation undocumented
- migration name/structure misleading enough to harm maintenance

Do not treat cosmetic SQL formatting as a migration safety finding.

---

# 32. Migration implementation output

When this skill is used during `/implement`, report:

### Migration intent
One sentence.

### Generated migration
Path/name.

### Safety review
- Up
- Down
- data/backfill
- seeds
- indexes/constraints

### Relational verification
What LocalDB/SQL Server evidence was run.

### Deviations
Any brief deviation.

The parent `/implement` command owns the overall implementation status.

---

# 33. Migration review output

When used during `/review` or `/pr-review`, report findings using the parent command format.

Also provide:

### Migration verdict

One sentence:

- migration matches approved design and is safe for the stated environment/deployment path
or
- migration has unresolved safety/design issues

Do not create a separate PR verdict.

---

# Stop conditions

Stop and return to `/design` when migration work reveals an unresolved decision about:

- destructive data handling
- deduplication policy
- default/backfill semantics
- relationship/cardinality
- key strategy
- status/enum data migration
- reference-data authority
- multi-release deployment
- large backfill strategy
- rollback expectations

Do not hide a data-model decision inside generated migration code.
