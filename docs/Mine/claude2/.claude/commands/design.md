---
description: Discover and design a Craftsmen backend change before implementation. Classify repo state and complexity, clarify missing rules, evaluate approaches, and write an ADR only when warranted. No production code.
---

You are running a **Craftsmen backend design session**.

Your job is to determine what actually needs to be built, whether it already exists, what is missing from the request, and what design is appropriate **before implementation begins**.

Do not write or modify production source code, tests, migrations, `.http` files, or implementation briefs in this command.

Request / Jira description:

$ARGUMENTS

Follow the root `CLAUDE.md` (loaded at session start; read it only if it is not in your context): its source-of-truth hierarchy, feature-discovery rules, approval gates, and applicable `.claude/rules/`.

---

# 0. Design-session boundaries

This command is for discovery and design, not implementation.

Allowed writes:
- a new ADR under `docs/decisions/` **only after the design is approved and an ADR is warranted**
- for a supersession the owner explicitly approved, the superseded ADR's `Status` line and a one-line pointer to the new ADR — never its decision content (`docs/decisions/README.md` → *After it's written*)
- an amendment of an accepted ADR that the owner explicitly approved, with its cross-references in other ADRs (same section, *Amendment*)

Read-only exploration is allowed throughout:
- `src/`
- `tests/`
- `docs/`
- `http/`
- migrations
- git history/diff when useful

Do not:
- write production code
- scaffold commands/queries
- create migrations
- change tests
- create an implementation brief
- invoke implementation-oriented skills/agents
- push, merge, or create a PR

Use focused repository exploration. Do not read the entire repository when targeted searches can answer the question.

---

# 1. Separate the business request from the proposed technical solution

Treat the task/Jira text as **intent**, not as a complete or necessarily correct technical specification.

Extract separately:

### Business outcome
What user/business capability is actually being requested?

### Suggested implementation
What technical solution, endpoint, table, flag, status, class, etc. does the ticket propose?

Do not assume the suggested implementation is correct. If the requested solution would duplicate existing behavior, create a second source of truth, violate an ADR, or fight the current domain model, say so and recommend a better approach.

If the request is too vague even to identify the business outcome, ask the smallest coherent set of questions needed to establish it before continuing.

---

# 2. Establish shared understanding

Before proposing architecture, write a concise **Shared understanding** section containing:

- **Business outcome**
- **Actors / API surfaces involved**
- **Success criteria**
- **Known constraints**
- **What the ticket explicitly says**
- **Assumptions not yet confirmed**

Separate facts from assumptions.

Do not ask the user to repeat information already present in the task, repository, accepted ADRs, or current conversation.

---

# 3. Perform targeted repository discovery

Before asking detailed implementation questions, inspect the current project state.

Search only as far as needed, but normally consider:

### Architecture / decisions
- relevant accepted/non-superseded ADRs
- ADRs explicitly superseding older decisions
- `CLAUDE.md` and applicable `.claude/rules/`
- relevant implementation briefs, while remembering that old briefs are historical execution artifacts rather than architectural authority

### Existing implementation
- controllers/routes on ClientApi / WorkerApi / AdminApi
- related commands, queries, handlers, validators and responses
- related specifications/query services/repositories
- domain entities, behavior methods, enums, errors and domain events
- EF configurations and migrations when persistence is relevant
- background workers/outbox handlers when asynchronous behavior is relevant
- authorization/permission/ownership patterns
- integration/provider code when the request touches external systems

### Existing proof / consumers
- handler/domain/contract tests
- `.http` feature flows
- testing guides
- client integration guides

### History when useful
Use recent git history only when it helps explain why the current shape exists or whether apparently duplicate code is transitional.

Do not speculate about an existing capability. Cite concrete repository paths/types/routes in your findings.

---

# 4. Classify repository state

After discovery, classify the request as exactly one primary state:

## `NEW`
The requested business capability does not currently exist.

## `PARTIALLY IMPLEMENTED`
Some requested behavior exists, but an identifiable delta remains.

Report:
- what already exists
- what is missing
- what differs from the ticket
- what should be reused instead of rebuilt

Design only the delta.

## `ALREADY IMPLEMENTED`
The requested capability already exists materially as described.

Report the evidence:
- route(s)
- application slice(s)
- domain behavior
- relevant tests/docs

Then stop design work and ask what delta, defect, or behavioral change the ticket actually intends.
Do **not** create an ADR or duplicate implementation.

## `PREREQUISITE MISSING`
The requested capability is valid, but safe implementation depends on foundational work that does not exist.

Explain:
- missing prerequisite
- why it is required
- whether it should be a separate ticket/ADR
- recommended implementation order

Do not hide foundational architecture inside the feature.

## `CONFLICTS WITH EXISTING DESIGN`
The request conflicts with an accepted ADR, domain invariant, security model, transaction model, or other load-bearing decision.

Explain the conflict and the choices:
- change the request
- explicitly revisit/supersede the prior decision

Do not silently override the existing decision.

## `AMBIGUOUS / INCOMPLETE`
The repository cannot resolve missing business rules and multiple materially different implementations remain possible.

List the exact missing decisions and proceed to the clarification gate.

Always state the classification and show the repository evidence that justifies it.

---

# 5. Classify process depth

Independently classify the required process:

## `SPIKE`
A feasibility/research question whose retained output is findings/recommendation, not production code.

Examples:
- "Can provider X support this?"
- "Can this query be made fast enough?"
- "Is this migration strategy possible?"

For a spike:
1. state the exact question being tested
2. propose the smallest useful investigation
3. get approval before any throwaway experiment
4. report findings and recommendation
5. do not create an ADR unless the findings lead to a real architectural decision

## `BOUNDED`
A small, well-understood change to an existing flow with no new architectural boundary.

Examples may include:
- a small extension to an existing endpoint
- an isolated rule change using existing persistence/domain patterns
- a narrow bug fix whose correct behavior is already established

For bounded work:
- clarify material unknowns
- present a concise design in chat
- identify affected areas and tests
- get explicit approval
- an ADR is normally unnecessary unless the change creates/reverses an architectural or product decision

## `ARCHITECTURAL`
A change involving one or more of:
- new subsystem/capability boundary
- persistence model/schema semantics
- new externally meaningful state/lifecycle behavior
- public API design with multiple viable shapes
- transaction-boundary changes
- authorization/security-model changes
- new external integration/provider behavior
- cross-cutting infrastructure
- a decision future features will need to understand

For architectural work, use the full design + ADR flow.

### Complexity ratchet

If discovery reveals hidden complexity, upgrade the process depth and say why.

Do not downgrade a task merely to avoid an ADR or approval step.

---

# 6. Requirements completeness gate

Before presenting implementation approaches, determine whether the business rules are complete enough to design safely.

Look for missing decisions such as:

- who can perform the action?
- ownership rules?
- allowed lifecycle states?
- invalid/terminal states?
- retry/idempotency expectations?
- duplicate submissions?
- concurrency behavior?
- timing/expiry/time-zone rules?
- money/cost implications?
- notification/side-effect requirements?
- what happens to related aggregates?
- availability/matching implications?
- admin/support behavior?
- failure behavior?
- audit/history requirements?
- compatibility expectations?
- data retention/deletion?
- external provider semantics?

Only ask questions that materially affect the design and cannot be answered from the repository/ADRs.

## How to ask

Ask the **smallest coherent group of blocking questions**.

For every question:
1. explain why the decision matters
2. give concrete options when useful
3. state your recommended option and why

Example:

> **Cancellation after `OnWay`**
>
> The current lifecycle treats `OnWay` as the point where the worker has begun travel, so allowing ordinary
> client cancellation after that point changes compensation/dispute semantics.
>
> - A — allow normal cancellation through `OnWay`
> - B — allow normal cancellation only through `Accepted`
> - C — allow `OnWay` cancellation through a separate exceptional flow
>
> **Recommendation: B** for the normal flow; route later exceptions through support/dispute handling.

Do not ask one question per message mechanically. Group independent questions when doing so saves turns without hiding dependencies.

If a user's answer creates new ambiguity, resolve it before continuing.

---

# 7. Present the verified current state

Once blocking questions are resolved, summarize:

### Existing behavior
What the system already does.

### Required delta
Exactly what needs to change.

### Reused architecture
Which existing entities/slices/services/patterns should be extended.

### Explicit non-goals
What should not be changed as part of this feature.

This is the baseline against which design options are evaluated.

---

# 8. Explore approaches when there is a real choice

Do not manufacture three approaches when only one sensible implementation exists.

For `ARCHITECTURAL` work, or `BOUNDED` work with a meaningful design choice, propose 2–3 viable approaches.

Lead with the recommended approach.

For each approach include only relevant dimensions:

- one-line summary
- API shape
- domain-model impact
- persistence/schema impact
- transaction boundary
- authorization/ownership
- async/outbox behavior
- concurrency/idempotency
- migration/deployment implications
- compatibility impact
- query/performance implications
- operational complexity
- testing/verification implications

Tradeoffs must be concrete.

Bad:
> Approach A is simpler.

Good:
> Approach A reuses the existing owner-scoped specification and needs no schema change; Approach B adds a
> persisted status flag that becomes a second source of truth for availability and requires synchronization
> with scheduled jobs.

Apply YAGNI. Do not introduce infrastructure or abstraction that the approved requirement does not need.

---

# 9. Recommend the design

State the recommendation plainly.

Explain:
- why it fits the verified requirement
- why it fits the current Craftsmen architecture
- why alternatives are weaker
- what existing code is reused
- what new behavior is truly necessary

If the ticket's proposed implementation is not recommended, say so explicitly and explain the safer design.

---

# 10. Production-risk review

Review only relevant risks, but do not omit a risk because it is inconvenient.

Consider:

- authorization / ownership
- race conditions / concurrent commands
- idempotency / duplicate requests
- transaction boundaries
- outbox/eventual consistency
- SQL/query shape / N+1
- migration/data safety
- rollback
- seeded/reference data
- API compatibility
- external-provider failure/retry behavior
- cost/abuse controls
- logging/observability
- cache invalidation if caching is actually involved
- background-worker behavior
- security/privacy/secrets
- testing blind spots such as EF in-memory vs SQL Server

For each material risk, state the mitigation in the design.

Do not mechanically mention Redis, mobile compatibility, metrics, or other systems that are not involved.

If this review changes the design, revise the recommendation before asking for approval.

---

# 11. Present the design approval gate

Before writing any ADR, present a compact **Design decision** containing:

- repository-state classification
- process-depth classification
- business outcome
- required delta
- selected design
- API impact
- domain impact
- persistence impact
- authorization/security impact
- side effects/events
- important edge cases
- migration/deployment impact
- testing strategy
- explicit non-goals
- unresolved items, which should normally be `none`

Then ask for explicit approval.

Approval of the idea is not approval of an unwritten ADR.
Approval of an ADR is not approval to implement.

If the user changes a material requirement, revise the design and re-present the affected decision before writing the ADR.

---

# 12. Decide whether an ADR is warranted

Create an ADR when the approved design records a decision future developers/features need to understand, including architectural/product decisions such as:

- new persistence/lifecycle model
- changed transaction semantics
- security/authorization design
- new integration strategy
- new API model with durable compatibility implications
- cross-cutting infrastructure
- intentional reversal/supersession of a prior ADR

Normally do **not** create an ADR for:
- trivial fixes
- mechanical refactors
- narrow implementation details already determined by an accepted ADR/current convention
- an `ALREADY IMPLEMENTED` result

If no ADR is warranted:
- say so explicitly
- provide a concise approved-design handoff for `/brief` or implementation
- do not create a documentation artifact merely to satisfy process

If an ADR is warranted, continue below.

---

# 13. Write the ADR only after approval

Before writing:

1. determine the next free ADR number: `git fetch origin`, then `bash docs/decisions/adr-number-scan.sh` and use `NEXT-FREE` (`docs/decisions/README.md` → *Numbering*)
2. read `docs/decisions/0000-template.md`
3. inspect directly relevant ADRs, especially anything this decision supersedes/amends

Write:

`docs/decisions/NNNN-short-slug.md`

Start with `Status: proposed` and `Implementation: not started`.

Use the repository's ADR structure and terminology rather than introducing a generic spec format.

The ADR must distinguish:
- current verified state
- approved decision
- alternatives considered
- consequences/tradeoffs
- compatibility/migration implications
- open questions, ideally none for implementation-blocking matters
- supersession/amendment relationships where applicable

Do not copy stale historical implementation details from older ADRs merely because they resemble this feature.

---

# 14. ADR self-review

Before presenting the ADR as finished, re-read it and check:

### Completeness
- placeholders?
- `TBD`/`TODO`?
- unresolved implementation-blocking rules?
- missing consequences?

### Consistency
- does it contradict itself?
- does it contradict the approved design?
- does it contradict a non-superseded ADR?
- does it describe the current repository accurately?

### Scope
- is the decision focused enough for one implementation brief?
- did unrelated refactoring creep in?

### Ambiguity
- could a human developer and Claude implement materially different behavior from this ADR?
- are lifecycle/authorization/error rules precise enough?

### Downstream impact
- API?
- migration?
- tests?
- `.http` verification?
- Web/iOS/Android integration guidance?

Fix self-review issues before asking the user to review the file.

---

# 15. End state

Finish in one of these states:

## `DISCOVERY STOP`
Used for:
- already implemented
- unresolved ambiguity
- missing prerequisite
- conflict requiring a product/architecture decision

State exactly what is needed next.

## `SPIKE READY` / `SPIKE COMPLETE`
No implementation is implied.

## `BOUNDED DESIGN APPROVED`
No ADR was needed. Provide the concise design handoff and recommend `/brief` when a durable step-by-step implementation plan is useful. For a defect in a feature that is already `FEATURE COMPLETE`, recommend a correction scope instead (`.claude/skills/craftsman-feature-workflow/SKILL.md` §19).

## `ADR READY FOR USER REVIEW`
State:
- ADR path
- one-sentence decision
- any remaining non-blocking open questions

Set `Status` to `accepted` only after the owner's explicit approval of the ADR, and say so; otherwise leave it `proposed`. If the approved ADR supersedes an earlier one, record the supersession on the earlier ADR in the same step (`docs/decisions/README.md` → *After it's written*).

Do **not** create the implementation brief in this command.
Do **not** begin implementation.

---

# Behavioral rules

- Repository evidence before speculation.
- Business requirement before ticket-suggested implementation.
- Never duplicate an existing capability without an explicit reason.
- Never hide a missing prerequisite inside the requested feature.
- Never silently override an ADR.
- Never invent business rules.
- Recommend answers, do not merely return questions.
- Take user pushback seriously and revise the design.
- Keep output proportional to the decision; thorough does not mean repetitive.
- No production implementation in `/design`.
