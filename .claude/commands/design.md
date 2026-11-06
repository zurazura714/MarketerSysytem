---
description: Discover and design a MarketerSystem change before implementation — classify repo state and depth, clarify missing rules, evaluate approaches, get explicit approval, and write an ADR only when warranted (including retroactive ADRs for existing code). No production code.
argument-hint: '<feature request | "record the decision behind X" | CLAUDE-project.md §6 defect, e.g. "#2">'
---

You are running a **MarketerSystem design session**. Determine what actually needs to be built, whether it already
exists, what is missing from the request, and what design fits, **before** any implementation.

Request:

$ARGUMENTS

Read `CLAUDE.md` first (the "Feature workflow" section, source-of-truth order), then `CLAUDE-project.md` and the
`marketer-feature-workflow` skill.

---

# 0. Boundaries

Allowed writes: **one** ADR under `docs/decisions/`, only after the design is approved and an ADR is warranted.

Read-only exploration: all projects, `docs/`, `http/`, migrations, git history.

Do not:
- write or change production code, tests, migrations, `.http` files or briefs
- invoke `service-slice-implementer` / `service-test-writer` or any implementation skill
- invoke superpowers, pr-review-toolkit or code-review plugin skills. **This repo's commands own the lifecycle.**
- handle Docker work while Docker learning is in progress (it follows the standing rule in `CLAUDE.md`)
- push, merge or open a PR

Search in a targeted way. Don't read the whole repository.

# 1. Separate the business request from the proposed solution

Extract the **business outcome** (what capability or behavior change) separately from any **suggested
implementation** (endpoint, column, class). The suggestion is not automatically right. If it would duplicate
behavior, create a second source of truth (e.g. a second linker parser) or fight the layering, say so.

If the request is a defect ID from `CLAUDE-project.md` §6 (e.g. "§6 #2", "#2" or "Review #2"), the business outcome is the corrected
behavior, plus a root cause: what failed, why, blast radius, why tests missed it, and how to prevent it.

# 2. Shared understanding

A short section with: business outcome · endpoints/actors involved · success criteria · constraints · what the request
says explicitly · assumptions not yet confirmed. Keep facts and assumptions separate.

# 3. Targeted discovery

Consider:
- **Decisions:** `docs/decisions/*` (accepted, not superseded) and the prior records in `docs/superpowers/specs/*`
  listed in `docs/decisions/README.md`
- **Implementation:** controllers (`MarketerSysytem.Web/Controllers`), services, repositories, the entities and
  `Domain/Policies`, DTOs and Mapster profiles, `MarketerDBContext` and migrations when persistence is relevant
- **Proof:** tests in `MarketerSystem.Tests`, `http/*-flow.http`
- **Known state:** `CLAUDE-project.md` §2 (rules), §3 (API), §6 (defects)
- **History** when it explains the current shape (e.g. `b0f089d` "Refactor 2")

Cite concrete paths, types and routes. Don't speculate.

# 4. Classify repository state (exactly one)

| State | Then |
|---|---|
| `NEW` | design it |
| `PARTIALLY IMPLEMENTED` | report what exists, what's missing, what differs and what to reuse; design only the delta |
| `ALREADY IMPLEMENTED` | show the evidence (route, service method, tests) and **stop**, unless this is a retroactive-ADR request (§12) |
| `PREREQUISITE MISSING` | name the prerequisite, why it's needed, and the order; don't hide it inside the feature |
| `CONFLICTS WITH EXISTING DESIGN` | explain the conflict; the choices are to change the request or explicitly supersede the decision |
| `AMBIGUOUS / INCOMPLETE` | list the exact missing decisions → §6 |

# 5. Classify depth

- `SPIKE`: a research question. State it, propose the smallest investigation, get approval, report findings. No
  production code.
- `BOUNDED`: a small change to an existing flow with no new boundary. A concise design in chat; usually no ADR.
- `ARCHITECTURAL`: a schema or cascade change, public API shape with real options, transaction or concurrency model,
  payout/chain semantics, security/auth, a new dependency or infrastructure (e.g. Month-3 messaging), cross-cutting
  work. Full design + ADR.

Depth can be **raised** when hidden complexity appears (say why). It is never silently lowered.

# 6. Requirements completeness gate

Ask only questions that change the design and that the repository can't answer, for example: who may do this, behavior
on duplicates or reruns, concurrency, time windows and boundaries, money and rounding, effects on related rows
(cascades), error status codes, compatibility of existing responses.

Group the blocking questions. For each one, explain why it matters, give options, and **recommend one**:

> **Payout rerun during an in-flight run**: two overlapping runs currently double-pay.
> - A: optimistic concurrency (`RowVersion` on `Sell`) → second run gets 409
> - B: atomic claim (`ExecuteUpdate … WHERE UsedForPayment = 0`) before computing payments
> **Recommendation: A**: smallest change, uses the existing exception→409 mapping, and is testable.

# 7. Verified current state

Existing behavior · required delta · reused code and patterns · explicit non-goals.

# 8. Approaches (only when there's a real choice)

For a real choice, 2–3 approaches, recommended one first. Use only the relevant dimensions: API shape, domain/policy
impact, schema/migration, transaction boundary, concurrency/idempotency, compatibility, performance, testing and
verification. Tradeoffs must be concrete. Apply YAGNI.

# 9. Recommendation

Say why it fits the requirement and the current layered architecture, why the alternatives are weaker, and what's
reused. If the request's own suggestion isn't recommended, say so.

# 10. Production-risk review (relevant items only)

Money correctness and rounding · exactly-once / idempotency · races · transaction boundaries · N+1 / query shape ·
migration and data safety, cascades · seed determinism · API compatibility · error mapping · security (no
`[Authorize]` today) · InMemory-vs-SQL-Server test blind spots. Give the mitigation for each material risk. If
`marketer-payout-rules` concerns are touched, apply its invariants.

# 11. Design approval gate

Present a compact **Design decision** covering: state · depth · business outcome · required delta · selected design ·
API impact · domain/policy impact · persistence/migration impact · transaction/concurrency · edge cases · testing and
`.http` verification strategy · non-goals · unresolved items (should be `none`).

Ask for **explicit** approval. "I like the direction" ≠ approved. Approval of the idea ≠ approval of an unwritten
ADR. Approval of an ADR ≠ approval to implement.

Record compact answers to your questions in the design decision (e.g. "Q1 = A, Q2 = B"). `/brief` copies them.

# 12. ADR decision

**Write an ADR** for ARCHITECTURAL depth or any decision future work must understand. **Don't** write one for trivial
or bounded fixes already governed by an existing decision, or for a plain `ALREADY IMPLEMENTED` result. If no ADR is
written, say so and give the approved-design summary for `/brief`. **Without an ADR the approved design exists only in
this chat**, so tell the user to run `/brief` in this same session (or the brief must reconstruct it and re-confirm).

**Retroactive ADR mode.** When the request is "record the decision behind <existing code>":
1. Classify `ALREADY IMPLEMENTED`.
2. Reconstruct the decision from the code, tests and `git log -p` (what was chosen, what it replaced, why the code
   suggests it was chosen).
3. Present it as a design decision for approval. The user may correct the "why".
4. After approval, write the ADR with status **`Accepted (retroactive)`**. Evidence cites files and commits;
   Consequences link `CLAUDE-project.md` §6 defects.
5. No brief, no code. Verdict: `ADR READY FOR USER REVIEW`.

# 13. Writing the ADR (after approval only)

List `docs/decisions/`, take the next free `NNNN`, follow the template and conventions in
`docs/decisions/README.md`, and read any ADR this one supersedes or amends. Distinguish the verified current state,
the decision, the alternatives and the consequences. Self-review: no placeholders, it matches the approved design,
there are no implementation steps (those belong in the brief).

# Verdict (exactly one)

`DISCOVERY STOP` · `SPIKE READY` / `SPIKE COMPLETE` · `BOUNDED DESIGN APPROVED` · `ADR READY FOR USER REVIEW`

End with the next step: `/brief <ADR path or feature>` (or none, for retroactive ADRs and discovery stops).
