---
description: Close a reviewed and verified MarketerSystem feature — sync README.md, CLAUDE-project.md (rules, API catalog, defect list), CLAUDE.md facts, and the brief's Status; run the completion audit; propose (not make) the final commit. Documentation only.
argument-hint: '<feature slug | brief path>'
---

You are **closing a MarketerSystem feature**. This command syncs documentation with what was actually built
and verified. It doesn't change behavior.

Input (feature slug or brief path):

$ARGUMENTS

Read `CLAUDE.md` first, then the brief (§12 docs impact, §15 Definition of Done, Review log), the ADR/design, the
final diff (`git diff <base>...HEAD`) and `http/<feature>-flow.http`.

---

# 0. Boundaries

Allowed writes: documentation only. That means `README.md`, `CLAUDE-project.md`, `CLAUDE.md`, the brief (Status,
plus a short "Completion notes" section), the ADR (a dated **Amendments** entry only, if implementation refined a
detail), and `docs/decisions/README.md` if a prior-records list changed.

Do not:
- change production code, tests, migrations or `.http` expectations
- reopen the design. If docs would require inventing a contract, that's `COMPLETION BLOCKED`.
- touch `CLAUDE-docker*.md` or `docs/Mine/`
- invoke superpowers, pr-review-toolkit or code-review plugin skills. **This repo's commands own the lifecycle.**
- push, merge or open a PR

# 1. Gate

The Review log has a user `APPROVE` / `APPROVE WITH NITS` **and** a later `/verify — VERIFICATION PASSED`.
Otherwise → `COMPLETION BLOCKED`, naming the missing stage.

# 2. Sync documentation (only what applies, per brief §12)

| File | What to update |
|---|---|
| `CLAUDE-project.md` | §2 business rules if behavior changed · §3 API catalog (routes, params, responses, errors) · §4 data model · **§6 defects: move fixed items to "Fixed" with the date and branch** · §7 gaps |
| `CLAUDE.md` | the test count (run `dotnet test` and use the real number) · "API behavior notes" for contract changes · Known Issues if one was resolved · Domain Highlights if a core rule changed |
| `README.md` | user-facing overview and endpoints, if the public surface changed |
| ADR | an Amendments entry only for implementation-time refinements that don't change the decision |
| `http/known-defects.http` | don't edit it here. **Check** that `/verify` already flipped the fixed defect's request to the correct expectation; if not → `COMPLETION BLOCKED` (back to `/verify`) |

Every statement must match the code **as it is now** on this branch. Cite nothing that isn't there.

# 3. Completion audit (relevant items only)

- [ ] design approved; ADR present when ARCHITECTURAL
- [ ] all brief phases user-reviewed
- [ ] build 0 errors and no new warnings (baseline §6 #13 until fixed); tests green (count recorded)
- [ ] user review APPROVE in the Review log; no open P0/P1/P2, or the user explicitly accepted them
- [ ] `VERIFICATION PASSED` with a flow file
- [ ] migration verified on LocalDB (if any)
- [ ] docs synced (above)
- [ ] no TODO/TBD, secrets or debug leftovers in the diff
- [ ] no unrelated scope
- [ ] every uncommitted file belongs to this feature and is listed for the user (§4)

# 4. Finish

Set the brief Status to `FEATURE COMPLETE — YYYY-MM-DD` and add "Completion notes" (what was synced, any follow-ups).
**Don't commit.** List everything still uncommitted for this feature (`git status --short`: docs, brief, Review log
lines, `.http` flows) and propose one commit message (`"<feature>: complete — docs, verification flow"` + the
attribution line). Commit only when the user says so, staging exactly the listed files.

`FEATURE COMPLETE` means the approved scope is done on the branch. It does **not** mean merged or deployed. Merging
into `<base>` is the user's action (after `/pr-review` if not done yet).

# Verdict

`FEATURE COMPLETE` · `COMPLETION BLOCKED` (name the earliest stage that can fix it).
