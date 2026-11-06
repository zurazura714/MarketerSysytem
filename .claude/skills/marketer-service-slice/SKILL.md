---
name: marketer-service-slice
description: |
  MarketerSystem execution guidance for adding or changing a "service slice" — a behavior that
  crosses the layered stack: entity/DTO, repository interface + implementation, service interface +
  service, Mapster profile, thin controller endpoint, DI registration, and tests. Use during
  /implement (or by the service-slice-implementer agent) when approved work creates or changes an
  endpoint, a service method, a DTO, or a repository. Operational guidance only, not architectural
  authority: verify the approved ADR/brief, CLAUDE.md, the applicable .claude/rules, and the closest
  existing slice before editing.
---

# MarketerSystem service slice

**Not the authority.** Read first: the approved brief, the ADR/design, `CLAUDE.md`, the rules for every layer you
touch (`.claude/rules/domain|services|persistence|api|testing.md`), and the **closest existing slice**. Copy the
current code's style, not this file's sketches. `SellService.CreateSellAsync` → `SellController.SellProductAsync`
is the canonical small slice, and `DistributorService.UpdateAsync` the canonical multi-step one.

## 1. The layer path (innermost first)

| # | Project | What you touch | Notes |
|---|---|---|---|
| 1 | `MarketerSystem.Domain` | `Model/<Entity>.cs`, `Policies/*`, `ResourceParameters/*` | A pure rule goes into a policy class, not into the service |
| 2 | `MarketerSystem.Common` | `DTO/<X>DTO.cs`, `DTO/<X>CreateDTO.cs`, `Enums/*` | A DTO change = a contract change; it must be in the brief |
| 3 | `MarketerSystem.Abstractions` | `Repository/I<X>Repository.cs`, `Service/I<X>Service.cs` | Add service members for real behavior only |
| 4 | `MarketerSystem.Data` | `Context/MarketerDBContext.cs` (+ migration) | Triggers `marketer-migration-safety` |
| 5 | `MarketerSystem.Repository` | `Repository/<X>Repository.cs` | A primary-constructor one-liner over `RepositoryBase<T>` |
| 6 | `MarketerSystem.Service` | `Service/<X>Service.cs` | Business logic, validation by throwing, one commit for multi-step work |
| 7 | `MarketerSysytem.Web` | `Profiles/<X>Profile.cs`, `Controllers/<X>Controller.cs`, `Program.cs` | Thin controller, `IRegister` profile, `AddScoped` registrations |
| 8 | `MarketerSystem.Tests` | `Services/<X>ServiceTests.cs` (+ `Domain/…`) | InMemory + real repos |

Only touch the layers the brief needs. Most changes touch 6, 7 and 8.

## 2. Order of work

1. **Test first** for service behavior: write the failing test in `MarketerSystem.Tests/Services/`, run it, and see it fail
   for the right reason.
2. Domain/Common changes (entity, policy, DTO).
3. Abstractions (interface members).
4. Data (`OnModelCreating`, then `dotnet ef migrations add`, per `marketer-migration-safety`) if the schema changes.
5. Repository (usually nothing beyond a new one-liner for a new entity).
6. Service implementation, until the test passes.
7. Web: Mapster profile (if a mapping needs customizing), controller action, DI registration.
8. `dotnet build` (0 errors, no new warnings; §6 #13 is the known baseline) and the full `dotnet test MarketerSystem.Tests/MarketerSystem.Tests.csproj`.

## 3. Checklists

**Service method**
- [ ] `ArgumentNullException.ThrowIfNull` on reference inputs
- [ ] referenced rows are validated, with a missing one → `ArgumentException` (400), a conflict → `InvalidOperationException` (409)
- [ ] the query is composed on `Set()` and materialized; no `IQueryable` returned
- [ ] no N+1: batch with `Contains`; `AsSplitQuery` for more than one collection Include
- [ ] multi-step work → repo-level saves + **one** `_context.CommitAsync()`
- [ ] rates, limits and formats come from `Domain/Policies`

**Controller action**
- [ ] typed `ActionResult<TDto>`; named GET route if a create action uses `CreatedAtRoute`
- [ ] maps DTO → entity, calls **one** service method, maps the result → DTO
- [ ] `NotFound()` for a missing aggregate; everything else is thrown by the service

**DTO / mapping**
- [ ] no non-nullable value type whose `default` would silently overwrite an entity default
- [ ] create-DTO annotations (`[Required]`, `[MaxLength]`) match the entity
- [ ] Mapster only; profile in `MarketerSysytem.Web/Profiles/`

**Wiring**
- [ ] a new repo/service is registered in `AddRepositoriesAndServices` (`Program.cs`)

**Tests** (see `.claude/rules/testing.md`)
- [ ] happy path, invalid input, missing reference, atomicity on failure where relevant
- [ ] exact decimal expectations for money
- [ ] a regression test that failed before the fix, for bug fixes

## 4. Stop conditions

Stop and report "Implementation blocked by design decision" when the slice needs an unapproved public contract
change, a schema or cascade change, a new transaction or concurrency approach, a change to payout or
recruitment-chain semantics, or a new architectural abstraction (new project, base class or pattern).
