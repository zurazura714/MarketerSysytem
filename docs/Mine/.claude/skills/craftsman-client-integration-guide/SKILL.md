---
name: craftsman-client-integration-guide
description: |
  Craftsmen-specific guidance for producing final client integration documentation
  after a backend feature is implemented and verified. Use when /complete needs to
  document a feature for Web, iOS, and Android consumers, synchronize examples with
  the real API contract, and generate both Markdown and standalone HTML guides.
  The guide is flow-oriented, not an endpoint dump. Read current controllers/contracts,
  enums/errors, .http verification, and the approved design before writing.
---

# Craftsmen client integration guide

Use this skill near the end of the feature lifecycle, normally from `/complete`.

It produces integration documentation that a Web, iOS, or Android developer can use without reading backend source code.

The guide must explain:

- what the feature does
- when the client should call it
- what state changes mean
- which endpoint(s) are involved
- exact request/response shapes
- authentication/authorization expectations
- important error cases
- retry/refresh/polling behavior
- lifecycle/status implications
- platform-specific integration notes
- how to verify the flow against Development/Integration

This is not a generic REST reference generator.

---

# 1. Source-of-truth order

Before writing documentation, read:

1. root `CLAUDE.md`
2. approved ADR/design
3. approved implementation brief
4. current controllers/routes
5. current request/response contracts
6. current domain enums/statuses/errors exposed to clients
7. current authentication/permission behavior
8. relevant `.http` flow produced/updated by `/verify`
9. relevant testing guide
10. existing client guide for the same feature, if updating one

Do not rely on:
- old examples
- stale Swagger screenshots
- ticket text
- implementation brief request shapes if code changed
- previous chat descriptions

The current implemented API plus approved design are authoritative for what clients integrate.

If current code materially contradicts the approved design/brief, stop and surface the mismatch instead of documenting the accidental behavior as intended.

---

# 2. Output location and format

For compatibility with the existing repository layout, use:

```text
docs/guides/frontend/
```

even though the guide now serves Web, iOS, and Android.

Preferred output names:

```text
docs/guides/frontend/<feature>-client-integration-guide.md
docs/guides/frontend/<feature>-client-integration-guide.html
```

If an existing feature already uses:

```text
<feature>-frontend-guide.md
<feature>-frontend-guide.html
```

update those existing files instead of creating duplicate parallel guides unless the approved documentation structure has changed.

Produce both:

- Markdown source
- standalone HTML

The two versions must contain the same substantive information.

Do not maintain two independently written documents.

---

# 3. Use the repository HTML template

Before generating HTML, inspect the current guide template under:

```text
docs/_templates/
```

Use the repository's existing standalone HTML guide template when available.

Preserve the current design language unless explicitly asked to redesign it.

The HTML must:

- be self-contained
- use no external CSS
- use no external fonts
- use no external JavaScript
- render without a build step
- remain readable when opened directly from disk
- include copyable code examples
- preserve logical heading hierarchy

Do not embed secrets/tokens in HTML or Markdown.

---

# 4. Start from the user flow, not endpoints

The guide should explain the feature in the order a client developer experiences it.

Preferred structure:

1. Get started
2. Mental model
3. User flows
4. State/lifecycle behavior
5. API integration details
6. Error handling
7. Platform notes
8. Admin/support flow if relevant
9. Reference
10. Verification/testing notes

Do not start with a giant endpoint table unless the feature is truly just one isolated endpoint.

Example:

Bad:

```text
POST /jobs/{id}/cancel
GET /jobs/{id}
POST /support/tickets
```

Better:

```text
Client cancellation flow

1. Client opens an active Job.
2. App decides whether cancellation is offered based on current status.
3. User selects cancellation reason.
4. App submits cancellation.
5. Backend returns the updated Job state.
6. Client refreshes the Job detail.
7. If cancellation occurred in a settlement-eligible state, support/review behavior may follow.
```

Then document the concrete endpoints used by that flow.

---

# 5. Get started section

The opening should answer:

- Who is this guide for?
- Which API host is involved?
- What must be implemented on the client?
- What auth is required?
- What is the shortest happy-path flow?
- Which environment can developers test against?

Keep this section short.

Example:

```text
This guide covers client-side integration for direct booking across Web, iOS, and Android.

Primary API: ClientApi
Authentication: Bearer JWT
Development verification: see `http/customer-direct-booking-flow.http`
```

Do not include hostnames/secrets unless they are intentionally documented in the repository's environment guide.

Reference `docs/ENVIRONMENTS.md` for environment-specific base URLs/configuration rather than duplicating values that can drift.

---

# 6. Mental model

Explain the backend concepts the client needs to understand.

Examples:

- Job vs JobOffer
- requested direct booking vs ordinary matched Job
- verification start vs verification check
- asynchronous notification vs synchronous API response
- Job lifecycle states
- pagination model
- ownership semantics
- admin-managed reference data

Only explain concepts that matter to integration.

Do not teach internal repository architecture such as repositories/specifications unless it changes client behavior.

---

# 7. Exact API contract extraction

For every client-used endpoint, inspect the current controller and contract types.

Document:

- API host
- method
- route
- auth requirement
- permission when relevant
- route parameters
- query parameters
- request body
- success status
- success response
- important error responses

Use exact property names, casing, enum representation, nullable behavior, and collection shapes from current code.

Do not invent convenience aliases.

Example:

```http
POST /api/jobs/{jobId}/cancel
Authorization: Bearer <token>
Content-Type: application/json

{
  "cancellationReasonId": 3,
  "note": "Schedule changed"
}
```

Only use this shape if it matches current code.

---

# 8. Response examples must match real DTOs

Build JSON examples from actual response types.

Verify:

- GUIDs are strings
- integer lookup IDs stay numbers
- timestamps use the API's actual serialization
- nullable values are represented correctly
- enum serialization matches current configuration
- nested objects/arrays match real DTOs
- pagination wrapper matches current implementation

Do not include fields that "would be useful" but are not returned.

Do not omit required fields merely to shorten examples.

Use realistic but fictional values.

---

# 9. Enum and status documentation

If a client-visible enum/status matters, document it explicitly.

For each relevant value explain:

- serialized value
- client meaning
- whether user action is allowed
- whether UI is expected to refresh/poll/wait
- whether terminal

Do not copy a stale enum list from another guide.

Read the current enum and serialization behavior.

For Job lifecycle documentation, derive current states from current source/accepted design rather than the `craftsman-job-state-machine` skill alone.

If clients should not make business decisions solely from a status, say so.

---

# 10. Error handling

Do not dump every possible `ProblemDetails`.

Document the errors a client must react to differently.

For each meaningful case include:

- HTTP status
- error code/title when stable and relevant
- user-facing interpretation
- recommended client action

Example:

```text
404 — resource not found
Treat this as either missing or not accessible to the current user. Do not reveal ownership information.

409 — state conflict
Refresh the Job and re-evaluate available actions. Do not retry blindly.

400 — validation
Display field/input feedback where possible.
```

Use the project's actual behavior.

Do not promise a 403 when the owner-scoped flow intentionally returns 404.

---

# 11. Authentication and token behavior

When authentication matters, document:

- bearer token requirement
- which actor/account type calls the endpoint
- whether refresh behavior matters to the flow
- whether an endpoint is anonymous

Do not expose token internals unless the client genuinely needs them.

Do not include real access/refresh tokens.

For `.http` examples, keep placeholders/manual variables consistent with the repository's portable `.http` convention.

---

# 12. Client-side state management guidance

Explain what the client should do after successful mutations.

Examples:

- replace current detail object with returned response
- refresh the Job detail
- invalidate a list/query
- remove an item from an active list
- wait for server state rather than optimistically inventing a transition
- poll only when the backend flow requires it
- avoid retrying a non-idempotent mutation blindly

Keep this framework-neutral unless platform behavior differs.

Do not dictate React/Swift/Kotlin architecture unless the feature requires a platform-specific implementation detail.

---

# 13. Retry and idempotency guidance

For every mutation where retries are plausible, explain:

- whether retrying the same request is safe
- whether a repeated request returns success or conflict
- whether client should refresh before retry
- whether request IDs/idempotency keys exist
- whether external verification/provider calls can be repeated

Never say "retry automatically" without checking the endpoint semantics.

Examples:

```text
Network timeout after mutation:
Refresh Job detail before re-submitting because the first request may have committed.

409:
Do not retry immediately. Fetch current state and update UI.
```

---

# 14. Async/outbox behavior

Clients usually do not need to know the word "outbox," but they do need to understand asynchronous effects.

Document user-observable behavior such as:

- API mutation succeeds before push/email/SMS arrives
- notification delivery is not proof that the business operation succeeded
- external notification may be delayed/retried
- UI should trust API state, not notification timing

Only expose implementation terminology when useful to developers.

---

# 15. Web notes

Include a short Web-specific section when relevant.

Consider:

- route/navigation refresh
- query/cache invalidation
- browser retry behavior
- form validation mapping
- optimistic UI suitability
- multiple-tab stale state
- deep linking

Do not assume React/Next/Vue unless the product stack is known from repository/client context.

Keep guidance at the HTTP/state level by default.

---

# 16. iOS notes

Include iOS-specific guidance only where it helps.

Consider:

- app returning from background
- stale cached lifecycle state
- Codable enum forward compatibility
- date/time decoding
- retry after connectivity restoration
- push notification vs authoritative API refresh
- deep links

For evolving string enums/statuses, recommend an unknown/default decoding strategy when the actual client contract permits future additive values.

Do not fabricate Swift code unless requested or the repository already contains a client pattern.

---

# 17. Android notes

Include Android-specific guidance only where it helps.

Consider:

- process recreation
- cached/stale lifecycle state
- enum forward compatibility
- date/time decoding
- retry after connectivity restoration
- push notification vs authoritative API refresh
- deep links/background work

Do not fabricate Kotlin code unless requested or the repository already contains a client pattern.

---

# 18. Cross-platform consistency

Web, iOS, and Android should implement the same backend semantics.

Make explicit when all clients must agree on:

- status meaning
- allowed user actions
- 404 vs 403 interpretation
- 409 refresh behavior
- retry rules
- required lookup IDs
- pagination
- notification handling
- verification expiry/resend behavior

If platform-specific UI differs, separate UI choice from backend contract.

---

# 19. Reference-data endpoints

When a feature uses admin-managed/reference lookup IDs such as:

- Skill
- Role
- CancellationReason
- DisputeReason
- SupportTopic
- City

do not tell client developers to hard-code IDs unless that ID is explicitly stable by design.

Explain:

- where values come from
- which endpoint/list provides them
- whether they may change
- whether names/labels are client-displayable
- how missing/deactivated values should be handled

Permission IDs are an internal authorization contract and should not be presented as ordinary client-editable reference data.

---

# 20. Pagination, filtering, sorting

When the feature exposes lists, document actual semantics:

- page number base
- page size constraints
- total count/pages if returned
- filter parameters
- sort/order behavior
- empty result behavior

Use current API shapes.

Do not tell clients to reproduce server ranking/matching logic locally.

---

# 21. Time, expiry, and scheduling

When the feature involves time:

- document timestamp format/timezone semantics
- distinguish UTC server timestamps from local presentation
- document expiry windows if client-visible
- explain whether countdowns are advisory or authoritative
- tell client to refresh after background/sleep where relevant

Do not hard-code TTL values from old docs; read current configuration/ADR/code.

---

# 22. Verification flows

When documenting email/phone verification, derive current flow from current code/ADR.

Explain:

- start/send action
- check/validate action
- expiry
- resend/cooldown behavior
- failed-attempt behavior
- development behavior when relevant to testers
- what success changes in account state

Do not assume local OTP storage or provider semantics from historical implementations.

Never include real verification codes or provider credentials.

---

# 23. Admin/support sections

If an end-user feature has admin/support consequences, add a dedicated section after normal user flows.

Examples:

- dispute resolution
- emergency cancellation review
- refund review
- taxonomy management
- manual verification/support

Explain:

- when the client-visible flow hands off to admin/support
- whether the client needs to poll/refresh
- which statuses/results may later change

Do not mix administrative endpoints into the main end-user happy path.

---

# 24. Verification section

Point developers to the real runnable `.http` flow.

Example:

```text
See:
http/customer-direct-booking-flow.http
```

Explain:

- which requests represent the happy path
- which edge cases are included
- any setup/seed prerequisites
- which API(s) must be running

Do not duplicate the entire `.http` file into the guide.

If `/verify` discovered implementation quirks that clients must know, document the **contractual behavior**, not debugging history.

---

# 25. Testing checklist for client teams

Include a concise integration checklist derived from the feature.

Examples:

- [ ] happy path
- [ ] invalid input
- [ ] expired/stale state
- [ ] unauthorized/non-owner
- [ ] 409 state conflict
- [ ] refresh after mutation
- [ ] retry after network timeout
- [ ] notification arrives after state change
- [ ] unknown/new enum fallback
- [ ] app background/resume refresh

Only include applicable items.

---

# 26. Do not document internal implementation unnecessarily

Normally omit:

- repository interfaces
- EF configurations
- transaction pipeline internals
- outbox table schema
- internal domain-event class names
- migration names
- SQL indexes

Include an internal detail only when it changes client integration behavior.

The guide should be usable even if internal implementation is later refactored without changing the API contract.

---

# 27. Keep `.http`, Markdown, and HTML synchronized

Before finishing:

1. verify endpoint names against controllers
2. verify DTOs against code
3. verify error behavior
4. verify enum/status values
5. compare guide examples with `.http`
6. make Markdown and HTML substantively identical

Do not leave an old request body in one artifact and a new body in another.

When updating an existing feature, remove obsolete examples rather than appending contradictory versions.

---

# 28. Self-review checklist

Before marking the guide complete:

### Accuracy
- [ ] routes exact
- [ ] methods exact
- [ ] request fields exact
- [ ] response fields exact
- [ ] status codes exact
- [ ] auth exact
- [ ] enums/statuses exact
- [ ] error semantics exact

### Flow quality
- [ ] explains user journey
- [ ] explains when to call each endpoint
- [ ] explains state changes
- [ ] explains refresh/retry behavior
- [ ] separates normal vs admin/support flows

### Cross-platform
- [ ] Web notes included where useful
- [ ] iOS notes included where useful
- [ ] Android notes included where useful
- [ ] common semantics are clearly shared

### Security
- [ ] no real tokens
- [ ] no secrets
- [ ] no sensitive provider details
- [ ] no misleading ownership disclosure

### Synchronization
- [ ] Markdown matches HTML
- [ ] guide matches `.http`
- [ ] guide matches current code
- [ ] old contradictory examples removed

---

# 29. Completion output

When this skill is used by `/complete`, report:

### Integration guide
- Markdown path
- HTML path

### Client impact
- Web
- iOS
- Android

For each say:
- required changes
- notable state/error behavior
- `None` if no platform-specific behavior exists

### Contract verification
Confirm:
- routes checked against current controllers
- DTOs checked against current code
- examples checked against `.http`

Do not claim the feature is complete if the guide still contains placeholders or unverified shapes.

---

# Stop conditions

Stop and return to the appropriate earlier lifecycle stage if:

- current API differs materially from the approved design
- `.http` verification contradicts the documented contract
- a client-visible enum/status is ambiguous
- required error behavior is not known
- an endpoint exists but ownership/auth semantics are unclear
- documentation would require inventing behavior

Do not use documentation to hide an unresolved backend contract problem.
