# HTTP request files

Runnable request files for the MarketerSystem API, written for **Visual Studio 2022's built-in `.http` editor**
(works on 17.8). Every expected result here was observed against the real API on 2026-11-05.

## Running them

1. Start the API: `dotnet run --project MarketerSysytem.Web` (or F5 with the `MarketerSystem.Web` profile).
   Development auto-migrates LocalDB `MarketerDB`. The base URL is `http://localhost:5023`, from
   `MarketerSysytem.Web/Properties/launchSettings.json`.
2. Open a file and click **Send request** above a `###` block.
3. **IDs are filled in by hand.** VS 17.8 can't chain responses (request variables need about 17.12+). Each file
   declares `@xxxId = 0` variables at the top, and the request comments say which response to copy each ID from.
   Edit the value and send the next request.

## Files (run in this order the first time)

| File | Covers |
|---|---|
| `00-smoke.http` | health, OpenAPI document, seed data |
| `products.http` | product CRUD, not-found cases |
| `distributors-flow.http` | create, the recruitment chain (`generationLinker`), depth limit, validation, PUT replace, delete |
| `sells.http` | sale creation with the price snapshot, validation, filters |
| `payouts-flow.http` | builds a 3-level chain, sells, runs a payout, checks exact amounts, rerun = `[]`, filters |
| `known-defects.http` | reproduces the open defects in `CLAUDE-project.md` §6 (**current buggy behavior**, so don't "fix" the expectations) |

## Conventions

- `### N. <action> → expect <status> …`: every request states its expected result.
- `# VERIFY:` lines describe what to check in the response body.
- `# DB:` lines are optional `sqlcmd` checks:
  `sqlcmd -S "(localdb)\mssqllocaldb" -d MarketerDB -Q "<query>"`
- No auth headers: no endpoint has `[Authorize]` yet.
- No secrets, ever.

## State notes

- The files **create rows** in your dev database. Seed IDs (products 1–4, distributors 1–2) are stable, but new IDs
  depend on what already exists. Always copy them from the responses.
- `payouts-flow.http` uses the window `@from`/`@to` (March 2031 by default). Sales already paid in that window are
  skipped. Change the month for a completely clean run.
- To reset the dev database completely, drop `MarketerDB` (`sqlcmd -S "(localdb)\mssqllocaldb" -Q "DROP DATABASE MarketerDB"`)
  and start the API again. Migrations and seeds re-apply.

These files are also the baseline for `/verify`: feature flows go in `http/<feature>-flow.http`, written the same way
(see `.claude/skills/marketer-http-verification`).
