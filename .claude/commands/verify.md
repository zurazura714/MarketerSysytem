---
description: Prove a reviewed MarketerSystem feature works end-to-end through the real API on Development + LocalDB with a durable http/<feature>-flow.http, including database side-effect checks. Requires the user's review APPROVE. No production fixes.
argument-hint: '<feature slug | brief path>'
---

You are running **MarketerSystem runtime verification**. Tests aren't runtime proof. This command proves the
real HTTP flow and the database effects.

Input (feature slug or brief path):

$ARGUMENTS

Read `CLAUDE.md` first, then the brief (§10 API impact, §11 HTTP scenarios, Review log), and use the
`marketer-http-verification` skill.

---

# 0. Boundaries

Allowed writes: `http/<feature-slug>-flow.http`, the matching request in `http/known-defects.http` when the feature
fixes a `CLAUDE-project.md` §6 defect (skill §5b), and one `/verify` line plus Status in the brief. All of them stay
**uncommitted**. Mention them in the report so the user can commit them.

Do not:
- change production code, tests, migrations or expected behavior to make a request pass
- edit `appsettings*.json`; use environment variables for any one-off override
- invoke superpowers, pr-review-toolkit or code-review plugin skills. **This repo's commands own the lifecycle.**
- push, merge or open a PR

# 1. Gate (check before anything else)

The **latest** `/review` (or `/pr-review`) entry in the brief's Review log must have
**user verdict `APPROVE` or `APPROVE WITH NITS`**.

If it's `pending`, `REQUEST CHANGES` or missing → **`VERIFICATION BLOCKED`**: "review gate not passed — the user's
verdict is <x>". Stop. Don't treat Claude's recommendation as the verdict.

# 2. Prepare

Set Status `VERIFYING — YYYY-MM-DD`. Build, start the API (`dotnet run --project MarketerSysytem.Web` in the
background), and wait for `/healthz` → 200. The base URL comes from `launchSettings.json` (skill §2).

# 3. Write or update the flow

Create `http/<feature-slug>-flow.http` from brief §11, in the skill's §3 format: numbered requests, expected results in
the titles, data created through the API, and IDs chained from responses.

# 4. Execute

Run each request with `curl`, exactly as the `.http` file says, substituting the IDs you captured, and compare the status
and body with expectations. Run the DB checks from brief §11 via `sqlcmd` (skill §5). Assert money on the **stored**
values (GET or `sqlcmd`), because the payout POST response is unrounded (§6 #12). Cover the brief's scenarios:
happy path, validation, not found, conflict, rerun/idempotency, boundaries, regression.

# 5. Classify failures

Use skill §6: TEST SETUP ERROR / HTTP FLOW ERROR / IMPLEMENTATION BUG / DESIGN / CONTRACT CONFLICT /
ENVIRONMENT / INFRASTRUCTURE ISSUE. Fix only flow and setup errors yourself, then re-run.

# 6. Report and record

A scenario table (request → expected → actual → result), the DB checks, any failure classifications, the files you
wrote (uncommitted), and then stop the API (`taskkill /F /IM MarketerSysytem.Web.exe` on Windows).

Append to the Review log: `- YYYY-MM-DD /verify — <VERDICT> (http/<feature-slug>-flow.http)` and set Status
`VERIFICATION PASSED|FAILED|BLOCKED — YYYY-MM-DD`.

# Verdict (exactly one)

`VERIFICATION PASSED` → next `/complete` · `VERIFICATION FAILED` (implementation bug) → fix via `/implement` → `/review`
→ `/verify` · `VERIFICATION BLOCKED` (gate, design conflict or environment) → name the stage that resolves it.
