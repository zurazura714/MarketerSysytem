# HTTP request files

Runnable request files for the MarketerSystem API, written for **Visual Studio 2022's built-in `.http` editor**
(works on 17.8). Every request in these files was executed exactly as written against the running API on
2026-11-05, and every status and amount matched.

## Running them

1. Start the API: `dotnet run --project MarketerSysytem.Web` (or F5 with the `MarketerSystem.Web` profile).
   Development auto-migrates LocalDB `MarketerDB`. The base URL is `http://localhost:5023`, from
   `MarketerSysytem.Web/Properties/launchSettings.json`.
2. Open a file in Visual Studio. The `http/` folder isn't inside a project, so use **File → Open → File…**, or add
   the files to the solution once (right-click the solution → **Add → Existing Item…**, which puts them under
   "Solution Items"). Then click **Send request** above a `###` block.
3. **IDs are filled in by hand.** VS 17.8 can't chain responses (request variables need a newer VS, about 17.12+).
   Each file declares `@xxxId = 0` variables at the top, and the requests that produce an ID say
   `Copy "<field>" → @xxxId`. Edit the value, then send the next request.
4. **Run tags.** `payouts-flow.http` and `known-defects.http` have a `@runTag` variable, used as the created
   distributors' `lastName`. Change it on every full re-run (`Payout2`, `Defect2`, …) so the filter requests only
   see that run's rows.

The template file `MarketerSysytem.Web/MarketerSysytem.Web.http` only has a health check and points here.

## Files (run in this order the first time)

| File | Covers |
|---|---|
| `00-smoke.http` | health, OpenAPI document, seed data |
| `products.http` | product CRUD, not-found cases |
| `distributors-flow.http` | create, the recruitment chain (`generationLinker`), depth limit, validation, PUT replace, delete |
| `sells.http` | sale creation with the price snapshot, validation, filters |
| `payouts-flow.http` | builds a 4-level chain, sells, runs payouts, checks exact amounts, rerun = `[]`, filters |
| `known-defects.http` | reproduces the open defects in `CLAUDE-project.md` §6 (**current buggy behavior**, so don't "fix" the expectations) |

## Conventions

- `### N. <action> → expect <status> …`: every request states its expected result. Known-defect requests say
  `CURRENT: <status>` (today's behavior), plus a "CORRECT would be" line.
- `Copy "<field>" → @var` produces an ID. `# VERIFY:` lines say what to check in the body. `# DB:` lines are optional
  `sqlcmd` checks: `sqlcmd -S "(localdb)\mssqllocaldb" -d MarketerDB -Q "<query>"`.
- Comments go on their own line. VS would treat a `#` after a variable's value as part of the value.
- URL-encode the `+` of a time-zone offset in query strings as `%2B`.
- No auth headers: no endpoint has `[Authorize]` yet. No secrets, ever.

## Money note

`POST /api/BonusPayment` returns the amounts **before** rounding (e.g. `0.6275`). The database stores them rounded
to 2 decimals, half away from zero (`0.63`), so GET endpoints show the stored value. This is `CLAUDE-project.md` §6 #12,
reproduced in `known-defects.http` requests 11–14. With the seeded integer prices the two always agree.

## State notes

- The files **create rows** in your dev database. Seed IDs (products 1–4, distributors 1–2) are stable. New IDs
  depend on what already exists, so always copy them from the responses.
- Payout windows: sales already paid in a window are skipped, so re-running is safe.
- To reset the dev database completely, drop it and start the API again (migrations and seeds re-apply):
  `sqlcmd -S "(localdb)\mssqllocaldb" -Q "DROP DATABASE MarketerDB"`

## Keeping them current

These files are also the baseline for the workflow's `/verify` stage. A feature's flow goes in
`http/<feature>-flow.http`, written the same way (see `.claude/skills/marketer-http-verification`). When a §6 defect
gets fixed, `/verify` changes its request in `known-defects.http` to the correct expectation, and `/complete` moves the
defect to §6 "Fixed".
