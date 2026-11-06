---
name: marketer-http-verification
description: |
  MarketerSystem guidance for proving an implemented feature end-to-end through the real API with a
  durable .http flow file against Development + LocalDB. Use when /verify creates or updates
  http/<feature>-flow.http, starts the API, prepares deterministic data through the API, checks HTTP
  status/body, and confirms database side effects (e.g. UsedForPayment flags, BonusPayment rows) with
  sqlcmd. Verifies behavior; never redesigns the feature or patches production code to make a request pass.
---

# MarketerSystem HTTP verification

**Source of truth** for expected behavior: the approved brief (its HTTP scenarios), the ADR/design, then the
current controllers and DTOs. Never stale samples or chat memory.

## 1. Verification is not implementation

Don't change production code, expected status codes, validation or the schema to make a request pass. A failing
request is **classified** first (§6). Fixes go back through `/implement` → `/review`.

## 2. Environment

```powershell
dotnet build
dotnet run --project MarketerSysytem.Web      # run in the background; Development; auto-migrates LocalDB
```

- The base URL comes from `MarketerSysytem.Web/Properties/launchSettings.json` → profile `MarketerSystem.Web` →
  `applicationUrl` (currently `http://localhost:5023`). Read it; don't assume it.
- Readiness: `GET {{baseUrl}}/healthz` → 200 before running the flow.
- **Auth is not enforced** (no `[Authorize]` anywhere). Don't add tokens. If a feature adds auth, the design must say
  how verification authenticates.
- Seed data exists in LocalDB (products 1–4, distributors 1–2). Earlier runs leave rows behind, so **create
  the data each flow needs through the API** and capture the IDs from responses instead of assuming IDs. Use a
  `@runTag` variable (as `lastName`) so name filters only see this run's rows.
- Stop the API process when done. On Windows: `taskkill /F /IM MarketerSysytem.Web.exe`. A running API locks the build
  output, so stop it before `dotnet build`/`dotnet test`.

## 3. One durable flow file per feature

`http/<feature-slug>-flow.http`, one file. **The user runs these in Visual Studio 2022 17.8**, which supports
`@variables` but **not** response chaining (request variables need about 17.12+). So IDs are declared at the top and
filled in by hand. Follow the existing baseline files in `http/` (see `http/README.md`):

```http
@baseUrl = http://localhost:5023

# Copy "distributorID" from request 1:
@rootId = 0

### 1. Create recruiter → expect 201, generationLinker null. Copy distributorID → @rootId
POST {{baseUrl}}/api/Distributor
Content-Type: application/json

{ "firstName": "Root", "lastName": "Verify", "birthDate": "1990-01-01", "gender": 1,
  "contactInfos": [], "addresses": [] }

### 2. Recruit under it → expect 201, generationLinker "<rootId>"
POST {{baseUrl}}/api/Distributor
Content-Type: application/json

{ "firstName": "Child", "lastName": "Verify", "birthDate": "1995-01-01", "gender": 2,
  "recomendatorID": {{rootId}}, "contactInfos": [], "addresses": [] }
```

Rules:
- Each request has a numbered title in the form `### N. <action> → expect <status> …`.
- Put "Copy … → @var" instructions where IDs are produced, and `# VERIFY:` / `# DB:` lines for body and database checks.
- Comments go on their own lines. A `#` after a variable value becomes part of the value.
- URL-encode `+` in query-string offsets as `%2B`.
- Never put real secrets in the file.

When `/verify` itself runs the flow, it executes the same requests with `curl` and substitutes the IDs.

## 4. Scenarios (pick those that apply from the brief)

Happy path · validation failure (400 ProblemDetails, check `title`/`detail`) · missing reference (400) · not found
(404) · conflict (409) · **repeat request / idempotency** (e.g. a payout rerun returns `[]`) · boundaries (window
edges inclusive) · cascade/delete effects · regression scenario for a bug fix (fails before, passes after).

## 5. Database side effects

HTTP 200 ≠ pass. Confirm the state the feature promises:

```powershell
sqlcmd -S "(localdb)\mssqllocaldb" -d MarketerDB -Q "SELECT ID, UsedForPayment FROM Sells WHERE ID = <id>"
sqlcmd -S "(localdb)\mssqllocaldb" -d MarketerDB -Q "SELECT DistributorID, BonusPay FROM BonusPayments WHERE FromDate = '<from>'"
```

`sqlcmd` is installed on the user's machine (ODBC 17 tools). If it's ever missing, read the state back through GET
endpoints and say so in the report.

Money: the `POST /api/BonusPayment` response is unrounded (`0.6275`), but stored values are rounded (`0.63`, §6 #12).
Assert amounts on the **stored** values (GET or `sqlcmd`).

## 5b. Baseline files and known defects

`http/` already holds baseline flows for every endpoint (see `http/README.md`). Reuse their requests instead of
rewriting them. When the feature **fixes a `CLAUDE-project.md` §6 defect**, also update that defect's request in
`http/known-defects.http`: replace `CURRENT: …` with the corrected `expect …`, or move it into the feature's flow and
leave a one-line pointer.

## 6. Classify every failure before acting

| Class | Meaning | Next step |
|---|---|---|
| TEST SETUP ERROR | wrong data, stale IDs, API not running | fix the flow/setup, re-run |
| HTTP FLOW ERROR | wrong URL, body or JSON casing in the `.http` file | fix the file, re-run |
| IMPLEMENTATION BUG | the code violates the approved behavior | `VERIFICATION FAILED` → `/implement` fix → `/review` → `/verify` |
| DESIGN / CONTRACT CONFLICT | the brief and the code disagree on intended behavior | `VERIFICATION BLOCKED` → `/design` |
| ENVIRONMENT / INFRASTRUCTURE ISSUE | LocalDB down, port in use, migration failure | `VERIFICATION BLOCKED` with details |

## 7. Report

A scenario table (request → expected → actual → pass/fail), the DB checks run, the classification of any
failures, and exactly one verdict: `VERIFICATION PASSED` · `VERIFICATION FAILED` · `VERIFICATION BLOCKED`.
