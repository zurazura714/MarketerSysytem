---
name: craftsman-feature-workflow
description: |
  Craftsmen-specific lifecycle guidance for carrying a backend feature from discovery
  through design, implementation, review, verification, documentation, and handoff.
  Use when deciding which workflow stage/command should run next, what durable artifact
  should exist between stages, whether a human or Claude may implement, or when a fresh
  session must recover feature context without relying on chat history. This skill
  coordinates the workflow; it does not replace /design, /brief, /implement, /review,
  /pr-review, /verify, /complete, or /handoff.
---

# Craftsmen feature workflow

This skill coordinates the feature lifecycle.

It exists to answer:

- What stage are we in?
- What artifact should already exist?
- What command should run next?
- Is implementation allowed yet?
- Can a human developer take over safely?
- What must survive into a fresh Claude session?
- When must work stop and return to design?

The detailed behavior of each stage belongs to its command.
Do not duplicate those command instructions here.

---

# 1. Normal feature lifecycle

Claude-assisted path:

```text
/design
   ↓
approved design / ADR when warranted
   ↓
/brief
   ↓
approved implementation brief
   ↓
/implement
   ↓
/review
   ↓
peer review / PR review as appropriate
   ↓
/verify
   ↓
/complete
   ↓
/handoff when work/context must transfer
```

Human-implementation path:

```text
/design
   ↓
approved design / ADR when warranted
   ↓
/brief
   ↓
approved implementation brief
   ↓
human developer implements manually
   ↓
/review
   ↓
peer review / PR review
   ↓
/verify
   ↓
/complete
```

`/implement` is optional.

The implementation brief is deliberately written so Claude and a human developer can execute the same approved plan.

---

# 2. Durable repository artifacts are the workflow memory

Do not make a long chat the only place where feature state exists.

Persist important decisions/results in the repository.

Typical durable artifacts:

```text
docs/decisions/NNNN-*.md
docs/briefs/*-implementation-brief.md
src/...
tests/...
http/*-flow.http
docs/guides/...
```

Use `/handoff` for a concise transfer summary when another session or person needs the current working state.

A fresh session should be able to reconstruct the feature primarily from repository artifacts plus the current Git diff.

---

# 3. Source-of-truth roles

The order of authority is CLAUDE.md → *Source of truth*. In short: an accepted ADR is the decided intent and why;
the brief is the execution contract until its status is `complete`, then it is historical
(`.claude/rules/documentation.md`), and it never overrides an accepted ADR; code, tests and migrations are what is
built; CLAUDE.md and `.claude/rules/` are the conventions; a skill is operational guidance, never authority.

If an accepted ADR and current implementation disagree materially, do not silently decide which one wins.
Surface the conflict.

---

# 4. `/design` owns discovery and product/architecture decisions

Use `/design` before implementation when a request is non-trivial or uncertain.

It must determine repository state:

```text
NEW
PARTIALLY IMPLEMENTED
ALREADY IMPLEMENTED
PREREQUISITE MISSING
CONFLICTS WITH EXISTING DESIGN
AMBIGUOUS / INCOMPLETE
```

and process depth:

```text
SPIKE
BOUNDED
ARCHITECTURAL
```

The ticket/Jira description is intent, not automatically a valid technical design.

Do not skip `/design` merely because the ticket contains class names, table names, routes, statuses, or implementation suggestions.

---

# 5. Approval gate after design

Implementation is not allowed until required design decisions are approved.

For architectural work:

```text
repository discovery
→ requirements clarification
→ alternatives
→ recommendation
→ explicit approval
→ ADR when warranted
```

For bounded work:

```text
repository discovery
→ concise design
→ explicit approval
```

Do not confuse:

```text
"I like the direction"
```

with:

```text
"the design is approved"
```

when material decisions are still unresolved.

---

# 6. `/brief` creates the human/Claude execution contract

Use `/brief` after the design is approved.

The brief must be self-contained enough for a new developer or fresh Claude session.

It should answer:

- goal
- approved design
- verified current state
- required delta
- expected affected areas
- ordered implementation sequence
- test matrix
- migration/data work
- transaction/concurrency/idempotency
- authorization/security
- API impact
- HTTP verification scenarios
- client documentation impact
- operational/config impact
- risks/safeguards
- deviation rules
- Definition of Done
- out of scope

Do not begin implementation while the brief still contains unresolved blocking design questions.

---

# 7. Human and Claude implementation are equivalent workflow branches

After the brief is approved:

## Claude path

Run:

```text
/implement
```

Claude follows the brief, reports minor deviations, and stops on material design decisions.

## Human path

A backend developer implements directly from:

```text
approved ADR/design
+
approved implementation brief
+
CLAUDE.md / applicable rules
```

The human path does not require Claude-generated code.

Both paths converge at:

```text
/review
```

This is important: `/review` must not assume Claude authored the code.

---

# 8. Minor deviation vs material design change

Implementation plans cannot predict every exact filename.

## Minor deviation

Examples:

- a file moved
- a helper was renamed
- one obvious DI/config file was omitted
- an extra test helper is needed
- current equivalent code pattern differs slightly

Report the deviation and continue if design behavior is unchanged.

## Material deviation

Stop and return to the appropriate earlier stage when implementation reveals a new decision about:

- architecture/bounded-context ownership
- persistence/schema semantics
- public API semantics
- authorization/security
- transaction boundaries
- externally observable business behavior
- provider/integration semantics
- feature sequencing/prerequisites

Do not let implementation silently rewrite the design.

---

# 9. `/review` is author/self-review

`/review` is read-only.

Use it after implementation, whether code was written by Claude or a human.

It asks:

> Does the actual implementation match the approved design/brief and Craftsmen conventions?

It must review:

- changed code
- surrounding relevant code
- missing expected work
- tests
- architecture
- authorization
- transaction/outbox behavior
- migrations when relevant
- API contracts
- scope

Possible verdicts:

```text
APPROVE
APPROVE WITH NITS
REQUEST CHANGES
```

If changes are required:

```text
fix
→ /review recheck
```

Do not move to verification with unresolved material review findings.

---

# 10. `/pr-review` is independent formal peer review

`/pr-review` is stricter than `/review`.

Use it when reviewing another developer's branch/PR or when a formal senior-review pass is needed.

It should independently reconstruct:

- intended feature
- expected implementation
- complete branch diff
- missing work
- architecture/security/data risks

It must not simply repeat the author's assumptions.

A green test suite is evidence, not automatic approval.

---

# 11. `/verify` proves the feature behavior end-to-end

`/verify` happens after implementation review is green enough to proceed.

Its job is not to redesign or refactor.

It should validate the real backend behavior through the appropriate local/runtime flow, typically using:

```text
Development
+
LocalDB
+
real API hosts
+
Rider-compatible .http requests
```

Verification should cover only applicable scenarios from the brief:

- setup/auth
- happy path
- invalid input
- unauthorized/non-owner
- lifecycle conflict
- repeated request
- cross-role sequence
- persistence/history/outbox effects
- provider development behavior when relevant

The resulting `.http` file becomes a durable verification artifact.

If verification reveals an implementation bug:

```text
fix implementation
→ /review
→ /verify again
```

If verification reveals a missing product/design decision:

```text
/design
```

Do not patch around a design hole in the `.http` flow.

---

# 12. `/complete` closes documentation and repository obligations

Use `/complete` only after applicable implementation review and verification have passed.

It owns final feature-completion tasks such as:

- client integration guide updates
- Web/iOS/Android integration documentation
- final testing-guide synchronization
- relevant docs cleanup
- cross-checking ADR/brief/implementation/verification
- removing stale feature documentation where appropriate
- final completion audit

It should not reopen architecture unless it discovers a real inconsistency.

A feature is not truly complete merely because code is committed.

---

# 13. `/handoff` is for context transfer, not feature completion

Use `/handoff` when:

- switching Claude sessions
- handing work to another developer
- stopping mid-feature
- preserving branch state before a long pause
- transferring a partially completed review/fix cycle

A handoff should summarize:

- goal
- branch
- ADR/design
- implementation brief
- completed work
- current diff/commits
- tests run
- known failures
- open decisions
- next exact action

Do not duplicate entire ADRs/briefs into the handoff.
Reference them.

A handoff is not an approval artifact.

---

# 14. Fresh-session strategy

Prefer a fresh Claude session between major lifecycle stages (for example `/design` → `/brief` → `/implement` →
`/review`) when context has become large. The new session reads what `/handoff` §13 *Fresh-session bootstrap* lists
(`.claude/commands/handoff.md`), not the previous chat.

---

# 15. Use specialist skills only when relevant

Do not load every skill for every feature.

Examples:

## CQRS slice work

Use:

```text
craftsman-cqrs
```

## Job lifecycle

Use:

```text
craftsman-job-state-machine
```

## Matching

Use:

```text
craftsman-matching
```

## Client documentation

Use:

```text
craftsman-client-integration-guide
```

Also, by concern: `craftsman-migration-safety`, `craftsman-http-verification`, `craftsman-pr-review`.

Load a specialist because the feature touches that concern, not because it exists.

---

# 16. Subagent discipline

Subagents can help keep large searches out of the main context, but they cost additional model usage.

Use one focused subagent when:

- repository exploration is broad
- a migration requires specialized review
- a large Job lifecycle change needs focused state analysis
- a large matching change needs targeted algorithm review
- a PR is large enough that one specialist pass materially helps

Avoid:

- multiple agents exploring the same code
- automatic fan-out for small features
- agents rereading full repository history
- persistent loops/autopilot behavior without need

The goal is context efficiency, not maximum agent count.

---

# 17. No silent workflow shortcuts

Do not skip a stage because:

- the implementation seems easy
- Jira already suggests code
- tests currently pass
- a similar feature exists
- the user is in a hurry
- a skill contains an example

Shortcuts are allowed only when the workflow classification makes them appropriate.

Examples:

- trivial bounded fix may not need an ADR
- `/implement` is optional if a human implements
- tiny bounded work may use a short brief if still sufficient
- a spike may not produce production code

But the reason for the shortcut must be explicit.

---

# 18. Status model for an active feature

When summarizing workflow state, use one of the stage names in `/handoff` §2 (`.claude/commands/handoff.md`; read
that section if it is not in your context), such as `VERIFICATION FAILED` or `FEATURE COMPLETE`.

Use repository evidence. Never name a later stage than the evidence shows, and never `FEATURE COMPLETE` before
`/complete` has declared it.

---

# 19. Bug-fix and correction lifecycle

Not every bug needs a full architectural feature process.

For a bounded defect whose expected behavior is already established:

```text
/design or concise discovery
→ identify root cause
→ approved bounded fix
→ /brief when useful
→ implement
→ regression test
→ /review
→ /verify if runtime behavior matters
→ /complete if docs/contracts changed
```

Root-cause analysis must identify:

- what failed
- why
- blast radius
- why existing tests/guards did not prevent it
- regression prevention

Do not mask symptoms.

## After `FEATURE COMPLETE`

The completed brief is historical, not an execution contract (`.claude/rules/documentation.md`). Classify the
report before changing anything. When the accepted ADR, the brief, the client guide, tests and code disagree about
the expected behavior, do not pick one: surface the conflict to the owner (CLAUDE.md → *Source of truth*).

- **Defect against approved behavior** — the accepted ADR or the completed brief states the expected behavior (a
  client guide or test may show it too), and the code differs. Before any code change, the session that will fix it
  (or the developer) adds a correction scope to `docs/reviews/<feature>.md` (creating the file if the feature has
  none):

  ```text
  Correction <n> · <finding IDs or bug report> · <YYYY-MM-DD>
  - Defect and evidence: <what fails; file:line, failing request or test>
  - Expected behavior: <what the approved source says; path and section>
  - Scope: <code, tests, documents and verification scenarios affected>
  - Approved by the owner (<YYYY-MM-DD>): "<the owner's words>"
  ```

  The approved correction scope is the execution contract; the completed brief and the ADR are read-only references.
  Then: a regression test that fails without the fix where a test can show it (break-it check for a high-risk case,
  `implement.md` §11); the validation gates of `implement.md` §13; `/review` of the fix — a `/pr-review` finding is
  resolved only by a re-check independent of the author (`review.md` §1); `/verify` of the affected scenarios only;
  `/complete` only for the documents the fix affects. A fix that needs more than the approved scope stops and asks.
- **Documentation-only factual correction** — the code matches the approved behavior and a document is wrong:
  correct it under `documentation.md` → *Corrections* (a client guide in both its `.md` and `.html`; the completed
  brief only when the owner asks; an accepted ADR's decision never — only an owner-approved amendment or supersession
  changes it, `docs/decisions/README.md`), with a documentation-only review. The feature is not reopened.
- **New requirement or a material architectural or product decision** — `/design`, which decides whether an ADR or
  an amendment is warranted, then `/brief` as it recommends. Never present one as a defect.

A correction (the first two classes) keeps the brief's `complete (YYYY-MM-DD)` and the ADR's `Status` and
`Implementation:` lines as they are; `docs/reviews/<feature>.md` keeps its audit trail (correction scope, review
and verification records). A new requirement follows `docs/decisions/README.md` as any new decision does, including
a supersession. In every case `FEATURE COMPLETE` is still not a Production release, and push, merge, destructive
database work and other owner-only actions need the same explicit authorization as before.

---

# 20. Spike lifecycle

For feasibility/research:

```text
/design classifies SPIKE
→ define exact question
→ approve investigation
→ perform minimal experiment/research
→ record findings/recommendation
```

A spike does not automatically become implementation.

If the result creates a real architecture/product decision:

```text
return to /design
→ approve decision
→ ADR if warranted
→ /brief
```

Do not ship spike code accidentally.

---

# 21. Prerequisite lifecycle

If discovery returns:

```text
PREREQUISITE MISSING
```

do not bury the prerequisite inside the requested feature.

Instead:

1. describe prerequisite
2. explain why it is required
3. decide whether it needs its own Jira/ADR
4. implement prerequisite first
5. return to the original feature afterward

This keeps architectural foundations visible and reviewable.

---

# 22. Already-implemented lifecycle

If `/design` finds the feature already implemented:

```text
ALREADY IMPLEMENTED
```

stop.

Report:

- existing route
- application slice
- domain behavior
- tests/docs

Then determine whether the ticket is:

- obsolete
- requesting an extension
- reporting a defect
- describing different behavior

Do not create duplicate endpoints/commands just to satisfy ticket wording.

---

# 23. Partially implemented lifecycle

If the request is:

```text
PARTIALLY IMPLEMENTED
```

separate:

```text
already exists
missing
different from ticket
obsolete
```

The design/brief should cover only the delta.

Do not rebuild an entire flow merely because the ticket describes it from scratch.

---

# 24. Completion audit

Only `/complete` declares a feature complete, against its §1 readiness checks and §19 self-review
(`.claude/commands/complete.md`; read them if they are not in your context). In short: the latest review approved
with no open P0/P1/P2, `VERIFICATION PASSED` for the commit its record names (a later change to behaviour,
configuration or migrations needs the affected scenarios re-verified), and the documentation obligations met.

---

# Stop conditions

Stop the current stage when:

- a material decision belongs to an earlier stage
- source-of-truth artifacts conflict
- prerequisite work is missing
- implementation scope no longer matches the approved brief
- verification reveals different intended behavior
- documentation requires inventing a contract

Return to the earliest stage capable of resolving the problem.

Do not solve a design problem in implementation, a code problem in documentation, or a verification problem by changing the expected outcome.
