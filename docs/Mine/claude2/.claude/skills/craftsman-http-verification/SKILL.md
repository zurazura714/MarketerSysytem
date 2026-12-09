---
name: craftsman-http-verification
description: |
  Craftsmen-specific operational guidance for verifying implemented backend features
  end-to-end with Rider-compatible .http flows against Development + LocalDB. Use when
  /verify needs to create or update http/*-flow.http, exercise ClientApi/WorkerApi/AdminApi
  flows, authenticate test actors, prepare deterministic local data, validate HTTP results,
  and confirm important persistence/history/outbox side effects. This skill verifies
  implemented behavior; it does not redesign features or silently patch failures.
---

# Craftsmen HTTP verification guide

Use this skill after implementation has passed `/review` sufficiently to proceed to runtime verification.

The goal is to prove:

> the implemented feature works through the real HTTP surface with realistic local data and produces the expected persisted effects.

The normal verification environment is:

```text
ASP.NET APIs
+
Development environment
+
SQL Server LocalDB
+
Rider-compatible .http requests
```

This skill defines the verification method.
The `/verify` command owns the workflow stage and final verdict.

---

# 1. Source-of-truth order

Before creating or editing a verification flow, read:

1. root `CLAUDE.md`
2. approved ADR/design
3. approved implementation brief
4. current controllers/routes
5. current request/response contracts
6. current auth/permission behavior
7. current domain lifecycle/error behavior
8. current Development environment/seeding behavior
9. existing relevant `.http` flows
10. applicable specialist skills

Do not verify against:
- ticket prose alone
- stale request samples
- old implementation briefs that no longer match code
- previous chat memory

If the implemented API materially contradicts the approved design, do not normalize the mismatch in `.http`.
Report it and return to the appropriate earlier stage.

---

# 2. Verification is not implementation

During HTTP verification, do not:

- redesign the feature
- add new business behavior to make a request pass
- silently change expected status codes
- weaken authorization
- bypass validation
- change database constraints
- add hidden test-only production behavior
- hard-code a provider success response into production
- mask a broken setup by changing the feature contract

If verification finds a code defect:

```text
verification failure
→ identify root cause
→ fix implementation
→ /review
→ /verify again
```

If verification finds an unresolved business/design decision:

```text
/design
```

Do not fix design in `.http`.

---

# 3. Prefer one durable feature flow file

Use:

```text
http/<feature-slug>-flow.http
```

for a complete end-to-end feature flow when practical.

Examples:

```text
http/client-job-cancellation-flow.http
http/direct-booking-flow.http
http/phone-verification-flow.http
```

If an existing feature already has a relevant file, update it rather than creating a duplicate parallel flow.

Keep the file focused on one coherent feature/lifecycle.

Do not build one giant repository-wide `.http` file.

---

# 4. Rider compatibility

The `.http` file must run in JetBrains Rider's HTTP Client.

Use syntax supported by Rider.

Follow `http/README.md`: base URLs and dev-seed accounts come from `http/http-client.env.json` (`local-https` /
`local-http`) as `{{clientApi}}`, `{{workerApi}}`, `{{adminApi}}`, `{{clientUser}}`…; request files declare no
base-URL variables and no inline credentials. `.vscode/settings.json` mirrors the same variables for VS Code. A
verification run on other ports (§8a) passes its own base URLs and leaves these files unchanged.

Use named response handlers / environment variables only when the current repository already uses Rider-compatible syntax.

Do not introduce syntax that only works in:
- VS Code REST Client
- Postman scripts
- curl shell pipelines
- a custom runner

unless the repository intentionally supports it.

When uncertain, match an existing working `.http` file in the repo.

---

# 5. Never put real secrets in `.http`

Do not commit:

- real passwords
- production tokens
- API keys
- provider secrets
- refresh tokens belonging to real users
- webhook secrets

Use:
- Development seed credentials already intentionally documented for local use
- environment variables
- placeholders
- variables populated from prior safe local responses

Do not copy secrets from `appsettings.*`, user-secrets, logs, or settings into the flow.

If a test requires a provider secret that cannot be safely represented, document the prerequisite instead of embedding it.

---

# 6. Verify the correct API hosts

Craftsmen has multiple independent hosts:

```text
ClientApi
WorkerApi
AdminApi
```

A feature flow may cross more than one host.

Examples:

```text
client creates Job
→ worker sees/responds
→ client confirms
```

or:

```text
admin creates reference data
→ client uses it
```

For every request, verify:

- correct host
- correct route
- correct actor/token
- correct permission/ownership

Do not accidentally verify a feature through the wrong API simply because a similar controller exists.

---

# 7. Start with deterministic local state

A verification flow should be reproducible.

Before the happy path, determine what state must exist.

Examples:

- client account
- worker account/profile
- admin account
- role/permission
- Skill
- City
- CancellationReason
- DisputeReason
- SupportTopic
- Job
- JobOffer
- verification state

Prefer one of:

1. Development seed data
2. explicit AdminApi setup requests
3. feature setup requests through public APIs
4. a reset or reseed only with the owner's authorization naming the target (§8a); a new database for the run is
   usually simpler

Do not assume an integer lookup row exists merely because the ID appears in an old sample.

Remember that some reference data may be admin/dev-seed managed rather than migration-seeded.

If the flow depends on a specific seed record, verify its existence first or create it deterministically.

---

# 8a. Host-boot safety

Every verification run that starts API hosts — `/verify`, a review's runtime check, a reproduction:

- **Database — fresh and isolated per run or scenario:** create a new LocalDB database for the verification run,
  or for each scenario that needs its own state (for example `Craftsmen<Purpose>_<yyyyMMddHHmm>`; hosts migrate
  it on start), and set it explicitly with `ConnectionStrings__DefaultConnection` on every host. All hosts taking
  part in the same cross-API run use that same database. Every host migrates and seeds it at startup, before it
  starts listening, so start the first host alone and wait for its `Now listening on:` line before starting any
  other host on the same database. Never use the developer's normal database or the EF design-time factory's
  remote fallback, and never rely on a default. Record the database name in the evidence line.
- **Environment — explicit and verified:** set both `ASPNETCORE_ENVIRONMENT=Development` and
  `DOTNET_ENVIRONMENT=Development` on every host and start it with `dotnet run --no-launch-profile` (otherwise the
  launch profile imposes its own environment and ports). Before sending a request, confirm the startup log shows
  `Hosting environment: Development`; if it shows anything else, stop the host. Booting with Integration, Staging
  or Production configuration needs the owner's explicit approval.
- **Ports — explicitly chosen and free:** choose a port per host, confirm nothing listens on it (for example
  `netstat -ano | grep ":<port> "` prints nothing), set `ASPNETCORE_URLS=http://localhost:<port>` and confirm the
  `Now listening on:` line. If a request is redirected (307/308), stop and report. Use these URLs as the run's base
  URLs; do not edit the committed `http/http-client.env.json`.
- **Seeding:** `DevSeed__Reset=false`.
- **Outbox and providers — off by default:** `OutboxOptions__Enabled=false`, `SendGridOptions__Enabled=false`,
  `TwilioOptions__Verify__Enabled=false`, `TwilioOptions__Messaging__Enabled=false`, `VisionOptions__Enabled=false`
  (Development enables the outbox and Vision). Enabling any of them needs the owner's explicit approval for a named
  scenario; report each switch turned on and why.
- **Destructive database actions** — dropping, recreating or resetting a database (a clean database means a new one),
  `database update` to an earlier migration, `DevSeed__Reset=true`, raw `DROP`/`DELETE`/`TRUNCATE` — only with the
  owner's authorization naming the target, and never against Integration, Staging or Production.
- **Credentials:** never put a credential value in a command, `.http` file, report or note — an approved command is
  saved verbatim into Claude settings, value included. The owner supplies a credential through user-secrets or their
  own shell environment; refer to it by key name only.
- **Cleanup:** stop every host you started and confirm its port is free again before the session ends; say so in
  the report.

---

# 9. Authenticate real test actors

Verification should exercise the real authentication surface when the feature requires auth.

Typical actor setup:

```text
Client token
Worker token
Admin token
```

Use current login/auth endpoints and current local test credentials.

Capture/use tokens with the repository's existing `.http` convention.

Do not bypass auth by:
- commenting out `[Authorize]`
- injecting fake `ICurrentUser`
- adding a test-only endpoint
- using an admin token for client behavior

unless the approved feature genuinely targets admin.

The point is to verify actor boundaries, not only handler logic.

---

# 10. Verify ownership, not just authentication

For resource-scoped features, include a negative actor case when material.

Examples:

```text
client A owns Job
client B requests same Job
→ expected 404
```

or:

```text
worker A assigned to Job
worker B attempts transition
→ expected not-found/forbidden according to approved contract
```

Use the current owner-scoped 404 vs explicit 403 behavior.

Do not write the expected code from generic REST intuition.

---

# 11. Structure the `.http` flow as a runnable story

A good file is chronological and readable.

Example structure:

```http
### 0. Variables / prerequisites

### 1. Login client

### 2. Login worker

### 3. Create/setup required reference state

### 4. Create feature resource

### 5. Happy-path mutation

### 6. Fetch/confirm resulting state

### 7. Invalid-state case

### 8. Non-owner case

### 9. Repeated-request case

### 10. Final persistence/side-effect notes
```

Use comments to explain **why** a request exists, not to restate obvious HTTP syntax.

Avoid interleaving unrelated flows.

---

# 12. Every request should have an expected result

For each verification request, document the expectation.

Example:

```http
### Client cancels accepted Job
# Expected: 200
# Expected body: status == "Cancelled"
# Persistence: JobStatusHistory contains cancellation transition
POST {{clientApi}}/api/jobs/{{jobId}}/cancel
Authorization: Bearer {{clientToken}}
Content-Type: application/json

{
  "cancellationReasonId": {{cancellationReasonId}},
  "note": "Local verification"
}
```

Do not leave the reviewer guessing what constitutes success.

For error cases:

```http
# Expected: 409
# Reason: Job is already terminal
```

Use actual expected project semantics.

---

# 13. Verify the response contract, not only the status code

Check:

- status code
- response body fields
- enum/status values
- IDs
- timestamps when relevant
- nullability
- pagination wrapper
- error shape/code where the client depends on it

A `200` with the wrong state is a failed verification.

A `400` with the wrong business/validation classification can also be a defect.

---

# 14. Verify persistence effects when they matter

HTTP response alone may be insufficient.

Depending on the feature, verify:

- Job status
- JobStatusHistory
- JobOffer state
- MatchingLog state
- User verification state
- refresh/session state
- worker availability/profile state
- Review
- SupportTicket
- outbox row
- delivery ledger
- reference-data row
- uniqueness/constraint effect

Prefer verification through existing APIs when the state is client-observable.

For internal durability effects that are not exposed through an API, use safe local DB inspection or targeted tests where appropriate.

Do not add debug endpoints solely to inspect internal state.

---

# 15. Outbox verification

When durable side effects are part of the feature, distinguish:

```text
business state committed
```

from:

```text
external delivery completed
```

Verification may need to prove:

1. state change persisted
2. outbox row was staged
3. dispatcher processed it, if local dispatcher/runtime is running
4. provider result behaved according to Development configuration

Do not treat absence of a real SMS/email/push in Development as proof that the business operation failed.

Use the current integration/provider semantics.

---

# 16. Development provider behavior

For external providers:

- inspect current Development configuration
- determine whether the provider is real, simulated, suppressed, or logging
- verify the correct Development-only fence
- never weaken a fence to make verification easier

Examples of relevant concerns:

- email logging/no-op vs real provider
- SMS suppressed result
- verification development client
- Qwen vision (`VisionOptions`)
- webhook callbacks

Document which part of the external effect can and cannot be proven locally.

Do not claim real delivery when only staging/outbox/suppression was verified.

---

# 17. Time-dependent flows

For expiry/cooldown/scheduling features, avoid making the `.http` flow depend on long manual waiting when a deterministic current project mechanism exists.

Verify:

- actual TTL/cooldown from current source/config
- UTC/local-time assumptions
- scheduler command/worker behavior
- expiry state transition
- retry window

Do not hard-code old TTLs from historical docs.

If a test cannot be made deterministic without changing production behavior, document the limitation and use an appropriate lower-level test alongside runtime verification.

---

# 18. Idempotency and repeated requests

When applicable, include a repeated-request scenario.

Possible outcomes:

```text
same success result
typed 409/conflict
not-found after state removal
domain-rule error
```

Use the approved design.

Especially verify repeats for:
- accept/decline
- cancellation
- review submission
- verification
- webhook/provider callback
- matching run
- admin create/update where uniqueness matters

Do not assume repeats should always be idempotent.

---

# 19. Concurrency cannot always be proven with sequential `.http`

A Rider `.http` flow is excellent for end-to-end sequencing but weak for precise concurrency races.

When the feature's correctness depends on concurrent requests:

- verify the normal HTTP path with `.http`
- rely on dedicated concurrency/relational tests for the race itself
- optionally document a manual concurrent reproduction when useful

Do not claim a race is proven safe because two sequential requests behaved correctly.

---

# 20. Migration/relational verification

When a feature includes a migration:

- apply it to Development/temporary LocalDB as required by the brief
- confirm the API starts successfully
- verify affected reads/writes
- inspect expected data/backfill behavior
- verify constraints through an applicable negative case

Do not use EF in-memory tests as migration proof.

Migration verification uses a fresh isolated database (§8a); any reset or other destructive step, including a migration's `Down`, needs the owner's authorization naming the target.

---

# 21. Verification scenarios should come from the brief

The implementation brief should already define expected runtime scenarios.

Use those as the starting set.

Classify each:

```text
PASS
FAIL
BLOCKED
NOT APPLICABLE
```

Do not invent dozens of unrelated cases.

Add a new scenario only when runtime behavior reveals a meaningful gap in the original verification plan.

If the new case exposes a missing business decision, return to `/design`.

---

# 22. Common scenario categories

Use only what applies.

## Setup
- services start
- required seed/reference data exists
- actor accounts can authenticate

## Happy path
- primary user flow completes

## Validation
- malformed/invalid input rejected correctly

## Authorization
- anonymous denied
- wrong role/permission denied
- non-owner handled correctly

## Lifecycle
- invalid source state rejected
- terminal/repeated operation behavior correct

## Cross-role
- client → worker → client sequence

## Persistence
- resource state/history correct

## Durable side effect
- outbox/ledger/provider-development behavior correct

## Query
- resulting resource appears/disappears from expected lists

Do not force every category into every flow.

---

# 23. Debugging a failed `.http` request

When a verification request fails, diagnose before changing code.

Check in this order:

1. correct API process running?
2. correct Development environment?
3. correct base URL/port?
4. correct LocalDB connection/database?
5. required seed/setup data exists?
6. token belongs to intended actor?
7. token still valid?
8. route/method/body matches current controller/DTO?
9. ownership/state preconditions satisfied?
10. expected business behavior correct?
11. application logs / exception response
12. persistence state

Classify the failure:

```text
TEST SETUP ERROR
HTTP FLOW ERROR
IMPLEMENTATION BUG
DESIGN/CONTRACT CONFLICT
ENVIRONMENT/INFRASTRUCTURE ISSUE
```

Do not edit production code until classification points to an implementation bug.

---

# 24. Verification result format

For each scenario, record:

### Scenario
Short name.

### Result
`PASS` / `FAIL` / `BLOCKED`

### Request
Method + route.

### Expected
Status/body/state.

### Observed
Actual result.

### Persistence/side effect
Relevant result.

### Notes
Only if needed.

Keep this in the `/verify` report; the `.http` file itself should remain clean and reusable.

---

# 25. Verification verdict

The parent `/verify` command should ultimately use one of:

```text
VERIFICATION PASSED
VERIFICATION FAILED
VERIFICATION BLOCKED
```

## PASSED
All required applicable scenarios pass and required persistence/side-effect evidence is present.

## FAILED
Implemented behavior does not match approved behavior.

## BLOCKED
Verification cannot proceed because of environment/setup/external dependency conditions that cannot be safely resolved in the current stage.

Do not use BLOCKED to hide an implementation defect.

---

# 26. Keep the `.http` flow after verification

The `.http` flow is a durable regression/diagnostic artifact.

It should remain useful for:

- future backend development
- frontend/mobile integration
- manual smoke tests
- regression investigation
- onboarding

Therefore:

- remove temporary one-off debugging requests
- remove real tokens
- keep meaningful negative scenarios
- keep comments concise
- keep variables portable

Do not delete the flow after the feature passes.

---

# 27. Synchronize verification with documentation

After verification passes, `/complete` may use the `.http` file as evidence for client integration docs.

Before handing off to `/complete`, confirm:

- route examples are current
- request JSON is current
- response expectations are current
- lifecycle/error behavior is current
- obsolete requests are removed

The client guide and `.http` file should not disagree.

---

# 28. Self-review checklist

Before declaring runtime verification complete:

### Environment
- [ ] Development used
- [ ] correct LocalDB/database
- [ ] correct API hosts
- [ ] no Integration/Staging/Production destructive operations

### Security
- [ ] no real secrets committed
- [ ] actors use real auth path
- [ ] ownership/permission tested where relevant

### Contract
- [ ] routes current
- [ ] request shapes current
- [ ] response shapes current
- [ ] error expectations current

### Behavior
- [ ] happy path
- [ ] required negative scenarios
- [ ] lifecycle behavior
- [ ] repeated request when relevant
- [ ] cross-role flow when relevant

### Persistence
- [ ] important state verified
- [ ] history verified where relevant
- [ ] outbox/ledger verified where relevant
- [ ] migration/constraint proof where relevant

### Artifact quality
- [ ] Rider-compatible
- [ ] reproducible
- [ ] no debug-only noise
- [ ] no secrets
- [ ] ready for future developers

---

# Stop conditions

Stop verification and return to an earlier lifecycle stage when:

- implemented contract differs materially from approved design
- a required actor/ownership rule is unresolved
- a status/lifecycle expectation is ambiguous
- verification reveals missing schema semantics
- provider behavior requires a new product decision
- concurrency semantics are undefined
- required prerequisite does not exist

Do not make `.http` expectations authoritative over the approved feature contract.
