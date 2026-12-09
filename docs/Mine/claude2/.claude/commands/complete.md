---
description: Complete a verified Craftsmen feature by synchronizing durable documentation, client integration guidance, verification artifacts, and final lifecycle checks. No production-code changes.
---

You are completing an **implemented, reviewed, and verified Craftsmen backend feature**.

This command closes the feature lifecycle after implementation and runtime verification.

Input / feature context:

$ARGUMENTS

Follow the root `CLAUDE.md` (loaded at session start; read it only if it is not in your context): its source-of-truth hierarchy, lifecycle rules, Git safety, and applicable `.claude/rules/`.

Use the `craftsman-feature-workflow` skill.

When client-facing behavior changed, also use:

`craftsman-client-integration-guide`

Do not treat this command as another implementation pass.

---

# 0. Completion-stage boundaries

This command may modify documentation and durable verification artifacts, including as applicable:

- `docs/guides/**`
- `docs/ENVIRONMENTS.md`
- feature/testing documentation
- the implementation brief: its status (`complete (YYYY-MM-DD)` only with `FEATURE COMPLETE`), the unit's progress line, and an in-place edit for an owner decision (`.claude/rules/documentation.md`). A correction after `FEATURE COMPLETE` (`.claude/skills/craftsman-feature-workflow/SKILL.md` §19) changes neither the brief's status nor the ADR's `Implementation:` line
- `http/*-flow.http`
- other documentation explicitly required by the approved brief
- the source ADR's `Implementation:` line (adding it if the ADR has none) → `complete (YYYY-MM-DD[, <existing verified commit>])`, only with `FEATURE COMPLETE` (repository implementation complete and approved; not a Production release or a closed ticket). Never a self-referencing SHA; never `Status`, and decision content only through an amendment the owner explicitly approved, with its cross-references (`docs/decisions/README.md` → *After it's written*).
- `docs/reviews/<feature>.md`: copy review and verification record blocks unchanged, and record an owner-approved stale-ref ADR exception (the four facts in `docs/decisions/README.md` → *Stale refs*); nothing else

This command must **not** modify:

- production source code
- application/domain/infrastructure behavior
- tests to make failures disappear
- migrations
- API contracts
- authorization rules
- provider behavior

If production behavior still needs changing:

```text
fix implementation
→ /review
→ /verify
→ /complete again
```

Do not silently fix code during completion.

Do not:
- push
- merge
- force-update shared history
- create/complete a PR unless explicitly requested

---

# 1. Confirm the feature is ready to complete

Locate:

1. approved ADR/design
2. approved implementation brief
3. current implementation branch/diff
4. latest `/review` result
5. latest `/pr-review` result when one is required/available
6. latest `/verify` record (`docs/reviews/<feature>.md`, or its report while `Record: not committed`)
7. current `.http` verification artifact

Completion should normally require:

```text
review: APPROVE or APPROVE WITH NITS
verification: VERIFICATION PASSED
```

If material P0/P1/P2 findings remain:

`COMPLETION BLOCKED`

If verification is `FAILED`:

`COMPLETION BLOCKED`

If verification is `BLOCKED`, do not declare the feature complete unless the approved workflow explicitly permits that limitation and the remaining blocker is documented as a release/deployment prerequisite.

Do not infer approval from "tests passed."

`VERIFICATION PASSED` holds for the commit its record names; for `<sha>+uncommitted`, `<sha>` itself, and only when the record's `Uncommitted:` line lists nothing but documentation, tests and the `.http` flow; otherwise it holds for no commit, so `/verify` first runs again on the commit being completed: every scenario that uses a listed path or a path changed since `<sha>`, or every scenario when the line is missing. If later changes affect executable behaviour, runtime configuration, migrations or the verification's assumptions, name the affected scenarios and have `/verify` re-verify them first (a code change goes through `/review` before that), under its database rules; documentation-only changes need none.

---

# 2. Identify final feature scope

Summarize:

### Feature
Jira/ADR/feature name.

### Approved outcome
One sentence.

### Implemented delta
What changed.

### Client-visible impact
- none
or
- routes
- request/response shapes
- statuses/enums
- errors
- flow/lifecycle behavior

### Operational impact
- none
or
- configuration
- provider
- background worker
- migration/deployment
- reference data

This scope controls which completion artifacts need updating.

---

# 3. Check current Git state

Inspect:

```bash
git status --short
git branch --show-current
git diff --stat
```

Understand:

- implementation changes
- verification artifacts
- existing docs changes
- unrelated working-tree changes

Do not reset, stash, or discard user changes.

Do not stage/commit automatically unless the user explicitly asks.

Completion edits must stay within the approved feature/documentation scope.

---

# 4. Build the completion checklist from the brief

Use the implementation brief's Definition of Done and documentation impact.

Classify applicable items as:

- `DONE`
- `MISSING`
- `PARTIAL`
- `NOT APPLICABLE`
- `BLOCKED`

Typical areas:

- approved implementation behavior
- tests
- migration verification
- runtime `.http` verification
- client integration docs
- operational/environment docs
- testing guide
- stale documentation cleanup
- no secrets/debug artifacts
- no unrelated scope

Do not create documentation just because a generic checklist contains a category.

---

# 5. Reconcile design, implementation, and verification

Before updating docs, compare:

```text
approved ADR/design
        ↓
implementation brief
        ↓
actual code/API
        ↓
verification results
```

Look for contradictions. Check every claim the completion docs make, the ones you add and the ones you keep, as
`.claude/rules/documentation.md` → *Evidence* requires; the report lists the behavioural ones added or changed (§21).

If the implementation differs materially from approved intent:

`COMPLETION BLOCKED`

Do not "fix" the discrepancy by documenting the implementation as intended.

Return to the appropriate earlier stage.

---

# 6. Finalize the `.http` verification artifact

Inspect the feature flow under:

```text
http/
```

Ensure it is:

- Rider-compatible
- reproducible
- ordered logically
- free of real secrets/tokens
- using current routes/contracts
- containing meaningful required negative scenarios
- free of one-off debugging requests
- consistent with verification results

Keep concise expected-result comments.

Do not embed a long test report in the `.http` file.

If `/verify` already left the file clean and current, do not rewrite it unnecessarily.

---

# 7. Determine whether client integration docs are required

Client documentation is required when the feature changes something Web/iOS/Android developers must know, such as:

- new endpoint
- changed route
- request/response change
- new status/enum
- changed lifecycle
- changed error behavior
- retry/refresh expectation
- verification flow
- pagination/filtering behavior
- async notification timing
- reference-data usage

If no client-visible behavior changed, state:

`Client integration documentation impact: None`

and do not manufacture a guide update.

If client impact exists, continue with the `craftsman-client-integration-guide` skill.

---

# 8. Update/create the client integration guide

Use the current repository guide location.

Normally:

```text
docs/guides/frontend/<feature>-client-integration-guide.md
docs/guides/frontend/<feature>-client-integration-guide.html
```

If the feature already has an established `*-frontend-guide.*`, update that pair rather than creating duplicates.

The guide is based on current controllers, DTOs, enums and error semantics, the verified `.http` flow and the
approved behavior (§5).

It should cover Web, iOS, and Android semantics.

Do not document internal architecture unless it changes client behavior.

Do not include real:
- tokens
- passwords
- provider credentials
- secrets

---

# 9. Keep Markdown and HTML synchronized

When a client guide exists:

- Markdown and HTML must contain the same substantive information
- examples, enums/statuses, routes and errors in both pass the §5 claim check

Use the repository's current HTML template/design system under:

```text
docs/_templates/
```

when applicable.

Do not independently author contradictory Markdown and HTML versions.

If existing generated HTML has a repository-supported generation method, follow that method.

---

# 10. Update testing/verification documentation when needed

Inspect the repository for existing feature/testing guide conventions.

Update only when the feature changes what developers/testers must know.

Possible content:

- required local setup
- actor accounts/roles
- test data prerequisites
- happy-path sequence
- negative/runtime scenarios
- migration/relational checks
- provider Development behavior
- known verification limitation

Do not duplicate the whole `.http` flow into a testing guide.

Reference the runnable artifact.

If no testing guide update is needed, say so.

---

# 11. Update environment/configuration documentation when needed

If the feature changed:

- appsettings keys
- environment variables
- provider requirements
- startup validation
- Development/Integration behavior
- background worker configuration
- scheduled jobs
- secrets/deployment responsibilities

verify that:

```text
docs/ENVIRONMENTS.md
```

and any related operational docs are aligned with actual code.

Do not put secret values in documentation.

Preserve the current environment model:

```text
Development
Integration
Staging
Production
```

and current reality about which environments are provisioned.

Do not create fictional Staging/Production deployment instructions for infrastructure that does not yet exist.

---

# 12. Migration/deployment documentation

If the feature includes a schema/data migration, ensure durable docs capture only what future developers/operators need.

Check:

- migration exists
- verification passed against LocalDB/relational environment as required
- deploy ordering documented when important
- expand/backfill/contract sequence documented when applicable
- destructive clean break explicitly approved if applicable
- seed/reference-data requirements documented
- rollback limitations as the ADR/brief decided them; an undecided one is an open owner decision

Do not rewrite migration history in `/complete`.

Do not treat "pre-production" as permission to omit data-safety notes.

---

# 13. Reference-data documentation

If the feature depends on reference data such as:

- Skill
- City
- CancellationReason
- DisputeReason
- SupportTopic
- Role

ensure client/testing docs explain how to obtain/create valid data.

Do not hard-code unstable IDs.

If a row is Development-seeded only, say so where relevant.

Do not present Permission IDs as ordinary client-managed lookup values.

---

# 14. Error and status consistency audit

For client-visible behavior, cross-check:

### Errors
- 400 validation
- 401 auth
- 403 permission when applicable
- owner-scoped 404
- explicit 404
- 409 state/conflict
- business-rule ProblemDetails

### Status/enums
- serialized values
- new/removed values
- terminal states
- client action implications

---

# 15. Async/integration consistency audit

If notifications or providers are involved, ensure docs reflect observable behavior accurately.

Examples:

- API success may precede push/email/SMS
- outbox retry means delivery can be delayed
- Development may suppress/log provider activity
- verification/provider check may be synchronous
- notification delivery is not authoritative business state

Do not expose unnecessary provider internals.

---

# 16. Clean stale feature documentation

Search only the relevant feature docs for obsolete material.

Remove/update:

- old route examples
- obsolete request/response shapes
- superseded state diagrams
- old provider behavior
- Profession-based matching references if no longer valid
- direct `IPublisher` durable-event guidance
- stale setup instructions
- contradictory duplicate guides

Do not perform a broad docs rewrite unrelated to the feature.

If old historical implementation briefs/ADRs are intentionally preserved as history, do not rewrite them to look current.
Use supersession/current-guide references instead when needed.

---

# 17. Final repository hygiene audit

Inspect the feature diff for:

- real secrets
- tokens
- passwords
- debug logging
- commented-out code
- temporary files
- generated local artifacts
- `.http` captured tokens
- TODO/TBD/placeholders (an `Open owner decision` line is not one)
- stale copied examples
- unrelated changes
- ADR number check: `bash docs/decisions/adr-number-scan.sh --check` after `git fetch origin` — exit 1 blocks completion (the owner decides which branch renumbers) unless the owner has approved a documented stale-ref exception (`docs/decisions/README.md` → *Stale refs*), which the report states as `CHECK-FAIL — stale refs only, owner exception <date>`, never as passed; exit 2 means the check did not run, and completion stays blocked until it does

This is a completion audit, not a new code review.

If a production-code issue is found, block completion and return to `/review`/implementation.

Do not silently fix source code here.

---

# 18. Re-run only necessary documentation checks

Do not rerun the full implementation test suite just because docs changed, unless repository tooling requires it.

Useful checks may include:

- documentation link/path checks if available
- HTML validity/build tooling if repository has it
- ensuring generated guide files exist
- comparing `.http` routes to controllers manually
- `git diff --check`

Run:

```bash
git diff --check
```

when useful to catch whitespace errors.

If completion changed executable/config behavior accidentally, stop; completion should not do that.

---

# 19. Completion self-review

Before declaring completion, answer:

### Design
- approved behavior still matches implementation?

### Review
- no unresolved material findings?

### Verification
- required scenarios passed?

### API
- client-facing contract accurately documented?

### HTTP
- `.http` flow current and reusable?

### Client docs
- Web/iOS/Android guidance updated if needed?
- Markdown/HTML synchronized?

### Operations
- environment/config docs current if needed?

### Migration
- relational/deployment implications documented if needed?

### Security
- no secrets/tokens/debug artifacts?

### Scope
- no unrelated completion changes?

Fix documentation-only issues now.

If any answer requires production-code change, block completion.

---

# 20. Completion verdict

Use exactly one:

## `FEATURE COMPLETE`

Use only when all applicable lifecycle obligations are satisfied. An open owner decision that only gates release or deployment may stay open once the implementation and its required verification are complete; §21 lists it as a release gate, never as satisfied.

## `COMPLETION BLOCKED`

Use when:
- unresolved review finding remains
- verification did not pass
- design/implementation conflict exists
- required client/operational docs cannot be written accurately
- required migration/verification evidence is missing or no longer current (§1)
- production code still needs changing
- an open owner decision about required business behaviour, security, the API contract or required verification

Do not use a softer verdict to hide unfinished work.

---

# 21. Final completion report

Finish with:

# Feature Completion Report

### Verdict
`FEATURE COMPLETE` / `COMPLETION BLOCKED`

### Feature
- Jira/feature
- ADR/design
- implementation brief
- branch

### Review status
- latest `/review` and, if applicable, `/pr-review` verdicts, and whether each record is committed in `docs/reviews/<feature>.md`

### Verification
- verdict, the commit it holds for, and whether its record is committed in `docs/reviews/<feature>.md`
- `.http` path
- key runtime result

### Documentation updated
List only actual files changed, grouped as:
- client integration
- testing/verification
- environment/operations
- other

If none for a category, omit it.

### Claims checked
Each behavioural claim added or changed → its evidence. List removed claims and open owner decisions separately. The commit that lands these documentation changes carries this list in its message.

### Client impact
- Web
- iOS
- Android

State:
- required integration change
or
- `No client-specific change`

### Migration/operations
State:
- not applicable
or
- concise deploy/config note

### Remaining work
If complete:
`None for the approved feature scope.` Then each release gate the brief or `docs/ENVIRONMENTS.md` still lists as open, and each `Open owner decision (` line for this feature (in its brief, or in the `docs/ENVIRONMENTS.md` sections or runbooks it adds or changes), cited by `path:line`.

If blocked:
list exact blockers and required next stage.

### Git state
- branch
- changed/untracked completion artifacts
- local commits if any

### Recommended next action

If complete:
- ready for normal PR/merge/release process
- use `/handoff` if transferring to another developer/session

If blocked:
- name the required stage:
  - `/design`
  - implementation fix
  - `/review`
  - `/verify`

Do not push/merge automatically.

---

# 22. Completion is feature-scope completion, not deployment success

`FEATURE COMPLETE` means the approved repository feature work is complete.

It does not mean:

- deployed to Integration
- deployed to Production
- mobile/web client released
- external provider production credentials configured
- PR merged

Do not conflate repository completion with deployment/release state.

---

# Context-efficiency rules

- Start from ADR + brief + latest review + verification artifact.
- Do not reread the whole repository.
- Inspect only client/ops docs affected by the feature.
- Reuse verified `.http` examples.
- Use the client-integration skill only when client impact exists.
- Avoid subagents for ordinary documentation completion.
- Do not perform another full architecture review unless inconsistencies appear.

---

# Behavioral rules

- Document verified behavior; claims and decisions follow `.claude/rules/documentation.md`.
- Keep client docs flow-oriented and Web/iOS/Android semantics consistent.
