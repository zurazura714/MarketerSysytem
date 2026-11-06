---
name: marketer-pr-review
description: |
  MarketerSystem whole-branch, pre-merge review guidance for /pr-review: reconstructs the intended
  feature independently, reviews the complete <base>...HEAD diff for completeness, unrelated scope,
  migration/data risk, contract compatibility, security, test quality, and reviewability, and escalates
  to a specialist only when triggered. Complements /pr-review; does not define product behavior.
  The user gives the binding verdict.
---

# MarketerSystem pre-merge (PR) review

`/review` asks: *did we implement the brief correctly?* `/pr-review` asks: **is this whole branch safe,
complete, understandable and ready to merge into its base (normally `master`)?**

## 1. Independent reconstruction

Don't inherit the author's assumptions, even though the author is Claude.

1. Read the ADR/design and the brief, including its Status, Phases and Review log.
2. Write down, *before reading the diff*, what you expect to see changed, layer by layer
   (`marketer-service-slice` §1).
3. Then read `git diff <base>...HEAD --stat` and the full diff. Compare.

## 2. Branch-level questions

- **Completeness:** is every brief step and phase present? Are tests present for every behavior? Is the `.http` flow
  present if `/verify` ran? Do docs need updating (`/complete`)? Check `git status` too: commits need the user's
  go-ahead, so verified flows, docs or Review log lines may still be **uncommitted** and therefore not part of the
  branch. List them.
- **Unrelated scope:** are there changes not in the brief (drive-by refactors, formatting churn, Docker/learning
  files, `docs/Mine/`)? Each one is a finding.
- **Data and migrations:** see `marketer-migration-safety` §4. Are there cascades touching Sells or BonusPayments?
- **Contract compatibility:** routes, DTO fields, query parameter names (`Todate`), status codes, response shapes.
  Was every change approved?
- **Money and the chain:** if the payout or chain code changed, run the `marketer-payout-rules` §4 checklist, or
  delegate it to the `payout-rules-reviewer` agent.
- **Security:** no secrets in `appsettings*.json` or `.http` files, no new anonymous destructive endpoint without a
  design note (auth isn't enforced yet; don't make that worse silently), and nothing new that leaks exception details.
- **Operational:** does it still start? (`dotnet run` with auto-migrate, `/healthz`), and are config keys documented.
- **Test quality:** tests assert behavior and exact money values, a bug-fix regression test exists, and no test was weakened.
- **Reviewability:** commit messages, phase-sized commits, no generated noise.

## 3. Evidence

Run `dotnet build` (expect 0 errors and no warnings beyond the §6 #13 baseline) and `dotnet test MarketerSystem.Tests/MarketerSystem.Tests.csproj`, and
record the counts. Green tests are evidence, not approval.

## 4. Output

Findings in the P0/P1/P2/NIT format (see `/review`), then:

```markdown
## PR Review — <branch>  (<base>...HEAD, <n> commits)
**Claude recommends:** APPROVE | APPROVE WITH NITS | REQUEST CHANGES
**Merge advice:** merge / merge after nits / do not merge — <one line>
**Your verdict:** (please reply with APPROVE / APPROVE WITH NITS / REQUEST CHANGES)
```

Append the Review log line to the brief (the format is in `marketer-feature-workflow` §4), using `/pr-review` as the
stage name.
