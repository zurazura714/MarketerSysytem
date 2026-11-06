---
paths:
  - "MarketerSysytem.Web/**/*.cs"
  - "MarketerSystem.Common/**/*.cs"
---

# API, DTO and mapping rules

One API host: `MarketerSysytem.Web` (note the spelling; the folder, project and namespace all use `MarketerSysytem`
and must not be "fixed").

## Controllers

- `[Route("api/[controller]")]`, `[ApiController]`, `ControllerBase`, and a primary constructor injecting `IMapper`
  and the `IXService`.
- **Thin:** map the DTO to the entity, call **one** intention-revealing service method, map the result to a DTO and
  return it. No business rules, no repository access, no `IQueryable`, no `SaveChanges`.
- New or changed actions return `ActionResult<TDto>` / `ActionResult<IEnumerable<TDto>>`, typed so that OpenAPI/Scalar
  show the right schema. Several existing actions still return untyped `IActionResult` (e.g. `GetDistributorAsync`,
  `CreateDistributorAsync`, `GetProductAsync`). Convert them only when the brief includes it.
- Missing aggregate → `NotFound()`. Validation and business failures are **thrown by the service** and rendered as
  ProblemDetails by `Infrastructure/GlobalExceptionHandler.cs`. Don't build ad-hoc `{ error }` objects.
- Creation → `CreatedAtRoute("<RouteName>", new { id }, dto)`, which needs a named GET route.
- Filters bind with `[FromQuery] <XParameters>` from `MarketerSystem.Domain/ResourceParameters`.
- No `[Authorize]` exists yet. Auth is wired with placeholder Azure AD config. Adding authorization is a design
  decision, not an incidental change.

## DTOs (`MarketerSystem.Common/DTO`)

- `XDTO` is the read/response shape and `XCreateDTO` the write/request shape (also used for PUT).
- Data annotations on create DTOs (`[Required]`, `[MaxLength]`) drive automatic 400s via `[ApiController]`.
  `ProductCreateDTO` and `SellCreateDTO` currently have **none** (`CLAUDE-project.md` §6 #10, #3). Don't assume
  validation exists; check the DTO.
- JSON uses the default System.Text.Json camelCase, with **enums as integers**. Adding `JsonStringEnumConverter` would
  change every response, so it's a contract decision.
- **Changing a DTO changes the public contract.** Renames, removed fields, a type change or a nullability change need
  explicit design approval and a note for `/complete`.
- Watch for non-nullable value types on create DTOs. An omitted JSON field becomes `default` and overwrites entity
  defaults through Mapster (`SellCreateDTO.SoldDate` → `0001-01-01`, `CLAUDE-project.md` §6 #3).

## Mapping (Mapster)

- Mapster only. **Never AutoMapper.** Profiles are `IRegister` classes in `MarketerSysytem.Web/Profiles/`, picked up by
  `TypeAdapterConfig.Scan` in `Program.cs`.
- Mapster maps nested DTO collections by convention. Explicit `NewConfig` entries exist as documentation and
  customization points. Add explicit config only for real customization.

## Cross-cutting (`Program.cs`)

Middleware order: ExceptionHandler → StatusCodePages → (dev: OpenAPI, Scalar, migrate) → HttpsRedirection →
Routing → AuthN → AuthZ → MapControllers → MapHealthChecks(`/healthz`). New middleware needs a deliberate position.
Docker/Azure-driven changes to this file (e.g. removing `UseHttpsRedirection`) follow the Docker exemption in
`CLAUDE.md`.
