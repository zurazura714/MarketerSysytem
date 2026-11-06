---
paths:
  - "MarketerSystem.Domain/**/*.cs"
---

# Domain rules

`MarketerSystem.Domain` is the innermost project. It holds POCO entities (`Model/`), filter/parameter classes
(`ResourceParameters/`) and pure business policies (`Policies/`). It references only `MarketerSystem.Common`
(for enums). It must never reference EF Core, Repository, Service or Web.

## Entities (`Model/`)

- Entities are anemic POCOs with public setters and data annotations (`[Key]`, `[Required]`, `[MaxLength]`).
  This is the current style; do not convert entities to a rich-model style (private setters, factories) unless an
  approved design says so.
- `Distributor` is the root aggregate: Passport is 1:1; Address, ContactInfo, Picture and BonusPayment are 1:N. It
  is self-referencing via `RecomendatorID`.
- Navigation properties are mostly `virtual` (`Distributor.Passport` isn't), but **lazy-loading proxies are not enabled**.
  Related data loads only through `Include` in a service query, so never rely on touching a navigation to load it.
  Collections default to `[]` when `[Required]`, otherwise they're nullable.
- New money properties are `decimal`, and their precision is configured in `MarketerDBContext` (see
  persistence/migration rules), not here.
- Dates are `DateTimeOffset` for events and periods (`SoldDate`, `FromDate`, `ToDate`). `Distributor.BirthDate` is a
  legacy `DateTime`.
- Known model debts, which must not be "fixed" opportunistically: the `DocumentType.Pasport` typo, the dead
  `Distributor.PassportID` column, the three identical `Sell` price columns, and the mislabeled `[ForeignKey]`
  attributes. Each needs its own design (see `CLAUDE-project.md` §6).

## Policies (`Policies/`)

Business rules that are pure functions live here, as static classes with no I/O:

- `BonusPercentages`: the payout rates and `ForUplineLevel(level)`.
- `GenerationChain`: the **only** encoder/decoder of `Distributor.GenerationLinker` (Parse, Append, Depth,
  IsAtMaxDepth, `MaxDepth = 5`). Never `Split(',')` or concatenate the linker anywhere else.

A new pure business rule (a rate, a limit, a format) belongs in a policy class with its own
`MarketerSystem.Tests/Domain/<Policy>Tests.cs`, not inline in a service.

## Resource parameters

Query/filter inputs bound from `[FromQuery]` live in `ResourceParameters/`. Every property is optional (nullable)
unless the endpoint genuinely requires it. Non-nullable value types (like `PaymentParameters.FromDate`/`Todate` today)
silently bind to `default` (`0001-01-01`) when missing (`CLAUDE-project.md` §6 #8). Query binding is case-insensitive, so
renaming `Todate` → `ToDate` wouldn't break callers. It only changes the OpenAPI parameter name, so mention it in the brief.

## Enums

Enums live in `MarketerSystem.Common/Enums`, start at 1, and are stored **and** serialized as integers (no
`JsonStringEnumConverter`). Renaming a member is code-only (no migration, no JSON change). **Renumbering or reordering
values is a data change**, because existing rows store the numbers.
