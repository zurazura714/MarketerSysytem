---
paths:
  - "src/Craftsmen.ClientApi/**/*.cs"
  - "src/Craftsmen.WorkerApi/**/*.cs"
  - "src/Craftsmen.AdminApi/**/*.cs"
  - "src/Craftsmen.Web.Common/**/*.cs"
---

# API / Web.Common rules

The three APIs run independently:

- ClientApi — client-facing REST API
- WorkerApi — worker-facing REST API
- AdminApi — administrative REST API

Shared host plumbing belongs in `Craftsmen.Web.Common` when genuinely shared.

## Controllers

Controllers stay thin: translate HTTP input to MediatR and return application responses.
Do not place business logic in controllers.

## Authorization

Authorization is layered:

`JWT bearer → role → permission → resource ownership`

Fine-grained API access uses the project's permission authorization infrastructure (`[HasPermission(...)]`,
`PermissionAuthorizationPolicyProvider` and the current permission enum/model).

Permission attributes do not replace resource ownership checks in Application handlers.

## Error handling

`GlobalExceptionHandler` in Web.Common maps the typed project exception model to ProblemDetails responses.
Do not add a competing exception-to-HTTP mapping mechanism.

## OpenAPI response documentation

Every controller action declares the correct success response metadata.

Use the project's current `ProducesResponseType` convention:

- typed success metadata for response bodies
- non-generic metadata for empty/`Ok()`/`NoContent()`/`CreatedAtAction` style results using the actual status code

`OpenApiResponseContractTests` protects this convention.

Do not hand-declare the uniform 400/401/403/404/500 responses. `ProblemResponsesOperationFilter` attaches them
from operation metadata and shapes them as `application/problem+json` (`ValidationProblemDetails` for validation
400 responses).

Endpoint-specific exceptions to the uniform set remain explicit:

- add bare 409 metadata where a handler can throw `ConflictException`
- add the project-standard bare 404 metadata for a `me`-scoped endpoint that can return not-found without a route ID
- add bare 403 (and 401 where it applies) metadata on an anonymous action (`[AllowAnonymous]`, or no authorization
  data) that can refuse with it — the shared filter adds 401/403 only to secured operations, then shapes any
  declared one as ProblemDetails

Let the shared filter shape ProblemDetails; do not duplicate its type/content-type declarations.

Two guards: `OpenApiResponseContractTests` (action metadata) and `GeneratedOpenApiDocumentTests` (the generated
documents of all three hosts; boots them on LocalDB and skips when it is unreachable — a skip is not a pass).

XML `///` comments are source documentation only: no project generates an XML documentation file or calls
`IncludeXmlComments`, so summaries do not reach the OpenAPI documents. Do not describe them to clients as Swagger
content. Wiring them in is a project-wide decision.

## Contracts

While the platform is pre-production, intentional breaking contract changes are allowed, but every route/request/
response change must be called out in the active design/brief and synchronized with:

- contract/handler tests
- `.http` verification
- client integration documentation

After productization, follow the root `CLAUDE.md` additive-only/default compatibility policy.

## Environment and secrets

Environment behavior must remain aligned with `docs/ENVIRONMENTS.md`.
Do not expose raw sensitive configuration through logs, diagnostics, ProblemDetails or startup errors.
