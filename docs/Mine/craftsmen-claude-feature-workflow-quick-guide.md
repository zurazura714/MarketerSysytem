# Craftsmen — Claude Feature Workflow Quick Guide

> **Purpose:** a short operational guide for backend developers working with Claude Code in the Craftsmen repository.
>
> This is a **navigation guide**, not a source of product or architecture truth.  
> The authoritative sources remain the current requirement, accepted ADRs, implementation briefs, code/tests/migrations, `CLAUDE.md`, and path-scoped rules.

---

## 1. The normal feature lifecycle

```mermaid
flowchart TD
    A[New Jira / feature request] --> B[/design]

    B --> C{Repository state}
    C -->|Already implemented| C1[Stop and clarify ticket]
    C -->|Prerequisite missing| C2[Resolve prerequisite first]
    C -->|Ambiguous / conflict| C3[Resolve design questions]
    C -->|New / partial and clear| D{Design depth}

    D -->|Spike| D1[Research / prove uncertainty]
    D -->|Bounded| E[Approve design]
    D -->|Architectural| E

    E --> F[/brief]

    F --> G{Who implements?}

    G -->|Claude| H[/implement]
    G -->|Human developer| I[Implement from brief]

    H --> J[/review]
    I --> J

    J --> K{Review result}
    K -->|Request changes| L[Fix implementation]
    L --> J
    K -->|Approved| M[/verify]

    M --> N{Runtime verification}
    N -->|Failed| L
    N -->|Blocked by design| B
    N -->|Passed| O[/complete]

    O --> P[Feature complete]

    P --> Q{Need transfer?}
    Q -->|Yes| R[/handoff]
    Q -->|No| S[Normal PR / merge / release process]
```

### Short version

```text
/design
   ↓
/brief
   ↓
implementation
   ├─ Claude: /implement
   └─ Human: implement manually from the brief
   ↓
/review
   ↓
/verify
   ↓
/complete
```

`/implement` is optional. Everything else exists to keep design, implementation, review, verification, and documentation separated.

---

# 2. What each command is for

| Command | Use it when | Main output | Does it change production code? |
|---|---|---|---|
| `/design` | A new Jira/feature/behavior change arrives | Approved design and ADR when needed | No |
| `/brief` | Design is approved | Durable step-by-step implementation brief | No |
| `/implement` | Claude will implement the approved brief | Production implementation + tests | Yes |
| `/review` | Implementation is ready for author/self-review | Findings + `APPROVE`, `APPROVE WITH NITS`, or `REQUEST CHANGES` | No |
| `/pr-review` | Independent peer/branch review is required | Formal merge-risk review | No |
| `/verify` | Review is green enough for runtime proof | Rider `.http` flow + runtime verification verdict | No production fixes |
| `/complete` | Review and verification are complete | Final docs/client guidance/completion audit | Documentation only |
| `/handoff` | Work moves to another developer/session | Concise current-state handoff | No |

---

# 3. `/design` — start here for a new feature

Do **not** treat Jira text as a complete technical specification.

Claude first inspects the relevant repository state:

```text
controllers
commands / queries / handlers
domain entities
specifications
migrations
tests
ADRs
implementation briefs
HTTP flows
integration docs
```

Then it classifies what already exists.

## Repository-state classification

```text
NEW
PARTIALLY IMPLEMENTED
ALREADY IMPLEMENTED
PREREQUISITE MISSING
CONFLICTS WITH EXISTING DESIGN
AMBIGUOUS / INCOMPLETE
```

It also determines design depth:

```text
SPIKE
BOUNDED
ARCHITECTURAL
```

### Important rule

If the ticket says:

> Add class X, table Y, and endpoint Z

Claude does **not** automatically accept those technical suggestions.

The real question is:

> What business behavior is required, and what solution fits the current Craftsmen architecture?

### `/design` finishes with

One of:

```text
DISCOVERY STOP
SPIKE READY / COMPLETE
BOUNDED DESIGN APPROVED
ADR READY FOR USER REVIEW
```

No production implementation should happen here.

---

# 4. `/brief` — the implementation contract

After design approval, `/brief` translates the decision into a plan a developer can execute without needing the original Claude conversation.

The brief should contain:

1. goal and scope
2. current repository state
3. approved decisions
4. affected areas/files
5. ordered implementation sequence
6. tests
7. migrations/configuration
8. runtime `.http` scenarios
9. documentation/client impact
10. Definition of Done
11. explicit out-of-scope items

## Why the brief matters

It allows both paths:

```text
Claude implementation
/brief → /implement
```

and:

```text
Human implementation
/brief → developer writes code manually
```

Both paths must converge on `/review`.

---

# 5. Implementation — Claude or human

## Claude path

```text
/brief
  ↓
/implement
  ↓
/review
```

Claude may use the focused:

```text
cqrs-slice-implementer
```

agent when one approved CQRS slice can be delegated efficiently.

It should **not** delegate every task automatically.

## Human path

```text
/brief
  ↓
developer implements manually
  ↓
/review
```

The second backend developer should be able to implement directly from the brief.

They do not need to know the entire Claude conversation.

---

# 6. What happens when implementation discovers something unexpected?

Not every difference requires redesign.

## Minor implementation deviation

Examples:

```text
file was renamed
helper moved
an obvious DI registration was omitted from the brief
test fixture has a different current name
```

Claude/developer may adapt and report it.

## Material deviation

Stop and return to design when implementation discovers a new decision involving:

```text
architecture
public API behavior
database/schema semantics
authorization/security
transaction boundaries
Job lifecycle rules
provider behavior
matching/ranking
new prerequisite sequencing
```

Implementation must not silently invent these decisions.

---

# 7. `/review` — implementation review

`/review` is read-only.

It asks:

> Does the actual implementation match the approved design and implementation brief?

For a non-trivial multi-layer feature, Claude may use:

```text
feature-reviewer
```

For Job lifecycle work, it may additionally use:

```text
job-state-reviewer
```

Specialists are triggered only when relevant.

## Review areas

```text
architecture/layer ownership
business correctness
authorization/ownership
transactions
concurrency/idempotency
persistence
migrations
outbox/integrations
API/errors
performance
tests
missing expected work
Definition of Done
```

## Review verdict

```text
APPROVE
APPROVE WITH NITS
REQUEST CHANGES
```

If changes are requested:

```text
fix
↓
/review again
```

---

# 8. `/pr-review` — independent peer review

`/pr-review` is stricter than `/review`.

Think of the distinction as:

```text
/review
"Did we implement this correctly?"
```

versus:

```text
/pr-review
"Is this whole branch safe, complete, understandable, and ready to merge?"
```

It pays extra attention to:

```text
branch completeness
missing implementation
unrelated scope
migration/deployment risk
security
client-visible compatibility
operational configuration
test quality
reviewability
```

It uses the:

```text
craftsman-pr-review
```

skill and only invokes specialized reviewers when needed.

---

# 9. `/verify` — prove the real HTTP flow

Tests are not the same as runtime verification.

The default verification environment is:

```text
Development
+
SQL Server LocalDB
+
real API hosts
+
Rider-compatible .http files
```

Example artifact:

```text
http/client-job-cancellation-flow.http
```

## `/verify` checks applicable scenarios such as

```text
authentication
happy path
validation
wrong role
non-owner
invalid lifecycle state
repeated request
cross-role flow
database state
JobStatusHistory
outbox / ledger
migration constraints
```

A failed request is classified before any code is changed:

```text
TEST SETUP ERROR
HTTP FLOW ERROR
IMPLEMENTATION BUG
DESIGN / CONTRACT CONFLICT
ENVIRONMENT / INFRASTRUCTURE ISSUE
```

## Verification verdict

```text
VERIFICATION PASSED
VERIFICATION FAILED
VERIFICATION BLOCKED
```

If implementation is wrong:

```text
fix
↓
/review
↓
/verify again
```

---

# 10. `/complete` — close the feature

`/complete` happens only after review and runtime verification are sufficiently green.

It does **not** modify production behavior.

It synchronizes applicable durable artifacts:

```text
Rider .http flow
client integration guide
Web / iOS / Android guidance
testing documentation
environment/config documentation
migration/deployment notes
feature documentation
```

## Completion verdict

```text
FEATURE COMPLETE
```

or:

```text
COMPLETION BLOCKED
```

`FEATURE COMPLETE` means the approved repository feature scope is complete.

It does **not** mean:

```text
merged
deployed to Integration
deployed to Production
mobile/web client released
```

---

# 11. `/handoff` — transfer context without the giant chat

Use `/handoff` when:

- starting a fresh Claude session
- another developer takes over
- work pauses for a while
- the current Claude context has become large

A handoff contains only what the next person needs:

```text
branch
current lifecycle stage
ADR/design path
brief path
completed work
validation already run
deviations
blockers
out-of-scope guardrails
exact next action
```

The handoff should **reference** the ADR and brief, not copy them.

---

# 12. Specialist skills — when Claude uses them

These skills provide focused project-specific guidance.

| Skill | Trigger |
|---|---|
| `craftsman-feature-workflow` | Overall lifecycle coordination |
| `craftsman-cqrs` | CQRS/Application slice work |
| `craftsman-job-state-machine` | Job lifecycle/status changes |
| `craftsman-matching` | Worker matching/eligibility/ranking |
| `craftsman-http-verification` | Development + LocalDB HTTP verification |
| `craftsman-migration-safety` | EF/schema/data migrations |
| `craftsman-client-integration-guide` | Web/iOS/Android integration docs |
| `craftsman-pr-review` | Formal peer/branch review |

Skills are **operational guidance**.

They are not allowed to override:

```text
approved requirement
accepted ADR
approved brief
current code/tests/migrations
CLAUDE.md / rules
```

---

# 13. Focused agents — what they do

| Agent | Purpose |
|---|---|
| `cqrs-slice-implementer` | Implements one already-approved CQRS slice |
| `handler-test-writer` | Adds focused behavior/risk-derived tests |
| `feature-reviewer` | General multi-layer read-only feature review |
| `job-state-reviewer` | Focused read-only Job lifecycle review |

Claude should not automatically launch all agents.

Preferred pattern:

```text
main command
   ↓
one focused general agent if useful
   ↓
one specialist only when actually triggered
```

This keeps token/context use under control.

---

# 14. The documents are the workflow memory

Do not rely on one giant Claude chat.

Durable state lives in the repository:

```text
ADR/design
   = what was decided and why

implementation brief
   = what should be built

code + tests + migrations
   = what currently exists

.http flow
   = executable runtime behavior

client/ops docs
   = how consumers/operators use it

handoff
   = where active work currently stands
```

This makes fresh Claude sessions practical.

---

# 15. Quick decision guide

## “I just received a Jira ticket.”

Use:

```text
/design
```

---

## “The design is approved. What should we build?”

Use:

```text
/brief
```

---

## “Claude should implement it.”

Use:

```text
/implement
```

---

## “I will implement it myself.”

Read:

```text
docs/briefs/<feature>-implementation-brief.md
```

Then implement and run:

```text
/review
```

---

## “Implementation is done.”

Use:

```text
/review
```

---

## “Another developer opened a branch/PR and I want Claude to review it.”

Use:

```text
/pr-review
```

---

## “Tests pass. Is the feature actually working through the API?”

Use:

```text
/verify
```

---

## “Everything works; now update all final docs.”

Use:

```text
/complete
```

---

## “I need a fresh Claude session or another developer to continue.”

Use:

```text
/handoff
```

---

# 16. Second-developer workflow

A second backend developer does **not** have to let Claude write the code.

Recommended human workflow:

```text
1. Read CLAUDE.md
2. Read accepted ADR/design
3. Read implementation brief
4. Implement the brief manually
5. Run focused tests
6. Ask Claude to run /review
7. Fix findings
8. Run /review again
9. Run /verify
10. Run /complete
11. Normal PR/merge process
```

The implementation brief is deliberately designed to make this possible.

---

# 17. The most important rules

### Design first

Do not let implementation decide architecture.

### The brief is the implementation contract

Claude and humans should implement the same approved behavior.

### `/implement` is optional

Human-written code is a first-class workflow.

### Review is read-only

A reviewer reports problems; it does not silently patch them.

### Runtime verification is separate from tests

Unit tests do not prove the real HTTP/API flow.

### Durable side effects use the outbox

Do not casually publish durable side effects after `SaveChanges`.

### Specialists are selective

Do not launch every agent/skill for every feature.

### Fresh sessions are encouraged

Use repository artifacts instead of carrying an enormous chat forever.

### Git safety

Claude may create local commits when explicitly allowed by the workflow, but it must not push, merge, or complete a PR unless explicitly requested.

---

# 18. One-screen cheat sheet

```text
NEW TASK
   │
   ▼
/design
   │
   │  Understand request
   │  Inspect repository
   │  Classify current state
   │  Resolve questions
   │  Approve architecture
   ▼
/brief
   │
   │  Create durable human/Claude implementation plan
   ▼
IMPLEMENT
   ├───────────────┐
   ▼               ▼
/implement       Human developer
   │               │
   └───────┬───────┘
           ▼
        /review
           │
      issues? ── yes ──► fix ──► /review
           │ no
           ▼
        /verify
           │
      fails? ── implementation ──► fix → /review
           │
           │ design ambiguity ───► /design
           │
           ▼
       /complete
           │
           ▼
     FEATURE COMPLETE
           │
           ├─► /handoff if transferring work
           │
           └─► normal PR / merge / release process
```

---

## Repository workflow files

```text
CLAUDE.md

.claude/
├── commands/
│   ├── design.md
│   ├── brief.md
│   ├── implement.md
│   ├── review.md
│   ├── pr-review.md
│   ├── verify.md
│   ├── complete.md
│   └── handoff.md
│
├── agents/
│   ├── cqrs-slice-implementer.md
│   ├── handler-test-writer.md
│   ├── feature-reviewer.md
│   └── job-state-reviewer.md
│
├── skills/
│   ├── craftsman-feature-workflow/
│   ├── craftsman-cqrs/
│   ├── craftsman-job-state-machine/
│   ├── craftsman-matching/
│   ├── craftsman-http-verification/
│   ├── craftsman-migration-safety/
│   ├── craftsman-client-integration-guide/
│   └── craftsman-pr-review/
│
└── rules/
    ├── domain.md
    ├── application-cqrs.md
    ├── persistence.md
    ├── migrations.md
    ├── api.md
    ├── testing.md
    └── integrations-notifications.md
```

---

> **For day-to-day work, remember only this:**
>
> **Design → Brief → Implement → Review → Verify → Complete**
>
> Claude can implement the feature, or a developer can.  
> The same design, brief, review, verification, and completion process applies to both.
