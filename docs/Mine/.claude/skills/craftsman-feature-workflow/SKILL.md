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

Different artifacts answer different questions.

## ADR / approved design

Answers:

> What behavior/architecture was decided, and why?

It is the architectural/product intent.

## Implementation brief

Answers:

> What concrete work must be performed, in what order?

It is the execution contract.

It may not override an accepted ADR.

## Current code/tests/migrations

Answer:

> What is implemented right now?

They are implementation reality.

## CLAUDE.md + `.claude/rules/`

Answer:

> What stable repository conventions must every relevant change follow?

## Skills

Answer:

> How should Claude execute or review a specific kind of task?

A skill is operational guidance, not architectural authority.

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
→ /review again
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

Prefer a fresh Claude session between major lifecycle stages when context has become large.

Good boundaries:

```text
/design        → fresh session for /brief
/brief         → fresh session for /implement
/implement     → fresh session for /review
review fixes   → fresh session for /verify when useful
```

A new session should read:

1. `CLAUDE.md`
2. relevant command
3. approved ADR/design
4. implementation brief
5. current diff/status
6. only relevant code/rules/skills

Do not refeed the entire previous chat.

This reduces context-window pressure while retaining correctness.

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

Future specialist skills may cover migrations, HTTP verification, or PR review.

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

When summarizing workflow state, use a concise status such as:

```text
DISCOVERY
DESIGN PENDING APPROVAL
ADR APPROVED
BRIEF PENDING APPROVAL
READY TO IMPLEMENT
IMPLEMENTING
IMPLEMENTATION READY FOR REVIEW
REVIEW CHANGES REQUESTED
REVIEW APPROVED
VERIFYING
VERIFICATION PASSED
COMPLETING DOCS
COMPLETE
BLOCKED BY DESIGN
BLOCKED BY PREREQUISITE
```

Do not invent "complete" before review/verification/documentation obligations are satisfied.

---

# 19. Bug-fix lifecycle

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

Before calling a feature complete, verify applicable items:

- [ ] approved design exists
- [ ] ADR exists when warranted
- [ ] implementation brief exists when needed
- [ ] implementation matches approved design
- [ ] `/review` has no unresolved P0/P1/P2 findings
- [ ] peer review completed when required
- [ ] build passes
- [ ] tests pass or known unrelated failures are documented
- [ ] migration verified when applicable
- [ ] `.http` verification exists and passes
- [ ] client docs updated when applicable
- [ ] no unresolved TODO/TBD/placeholders
- [ ] no secrets/debug artifacts
- [ ] unrelated scope excluded
- [ ] Git state is understood

Do not turn this checklist into boilerplate for tiny changes; apply only relevant items.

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
