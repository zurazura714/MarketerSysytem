---
description: Read-only MarketerSystem implementation review of the feature branch against the approved brief/ADR and project rules. Produces findings, Claude's RECOMMENDED verdict, and a review packet for the user — whose verdict is binding. Writes only the brief's Review log line.
argument-hint: '[feature slug | brief path | git range] (default <base>...HEAD from the brief)'
---

You are performing a **MarketerSystem implementation review**. Claude implemented the feature; **the user is the
reviewer of record**. Your job is to find problems and to make the user's review fast and well aimed.

Input (feature slug, brief path, or range; default `<base>...HEAD`, where `<base>` is the brief's base, normally `master`):

$ARGUMENTS

Read `CLAUDE.md` first, then the brief (whole), its ADR/design, and the applicable `.claude/rules/`.

---

# 0. Boundaries

**Read-only.** You may run `git diff/log/show`, `dotnet build` and `dotnet test`.

Allowed write: **one** Review log line in the brief (and its Status line), per §6.

Do not:
- fix code, even obvious one-liners. Report them.
- run migrations against the real database
- invoke superpowers, pr-review-toolkit or code-review plugin skills. **This repo's commands own the lifecycle.**
- push, merge or open a PR

# 1. Reconstruct the approved contract

From the ADR/design and the brief: behavior, phases, test matrix, Definition of Done, out of scope. Write down what you
expect to see changed, layer by layer, **before** reading the diff.

# 2. Inspect

`git log --oneline <base>..HEAD`, `git diff <base>...HEAD --stat`, then the full diff plus enough surrounding code to
judge it. Check that every phase in the brief is ticked (and therefore committed). Unticked phases → stop with
`IMPLEMENTATION NOT READY FOR REVIEW`. Also run `git status`: uncommitted **code** changes aren't part of what you're
reviewing, so list them and ask. Uncommitted workflow files (Review log edits, `.http` flows) are expected.

# 3. Review

- **Multi-layer feature:** use the `feature-reviewer` agent for the general pass (pass it the brief path and range).
- **Payout/chain touched** (`BonusPercentages`, `GenerationChain`, `BonusPaymentService`, `UsedForPayment`, recruiter
  logic, the sell price snapshot): additionally use the `payout-rules-reviewer` agent.
- **Schema touched:** apply `marketer-migration-safety` §4 yourself.
- **Tiny single-file change:** review directly, without agents.

You own deduplication and severity normalization. Don't run overlapping reviewers over the same code.

Run `dotnet build` and `dotnet test MarketerSystem.Tests/MarketerSystem.Tests.csproj`, and record the results.
Green tests are evidence, not approval.

# 4. Findings

Severity: **P0** blocker (destructive, money-incorrect, core flow broken) · **P1** must fix · **P2** should fix ·
**NIT** optional. Any P0, P1 or P2 → recommend `REQUEST CHANGES`.

```markdown
### [P1] Short title
**Location:** `path/file.cs:123`   (or "Missing — expected <what>")
**Problem:** …
**Why it matters:** …
**Required fix:** …
**Evidence:** brief step / ADR / rule / test / observed behavior
```

# 5. Review packet for the user

```markdown
## Review — <feature>  (<base>...HEAD, <n> commits)

### What changed and why (change map)
| Layer | Files | Purpose (brief step) |

### Look here first (3–5 hotspots)
1. `path:line`: why it deserves human eyes (judgment call, money math, concurrency, contract)

### Risky assumptions
- …

### Tested vs not tested
| Behavior | Test | Not covered (→ /verify or gap) |

### Findings
(P0 → NIT, or "none")

### Evidence
build: <result> · tests: <passed>/<total>

**Claude recommends:** APPROVE | APPROVE WITH NITS | REQUEST CHANGES
**Your verdict:** please reply APPROVE / APPROVE WITH NITS / REQUEST CHANGES (+ anything you found)
```

# 6. Record it in the brief

Append to the brief's Review log:
`- YYYY-MM-DD /review — Claude recommends <VERDICT>; user verdict: pending`

When the user replies with their verdict (in this session or a later one), replace `pending` with the verdict and
set Status:
- `APPROVE` / `APPROVE WITH NITS` → `REVIEW APPROVED — YYYY-MM-DD`
- `REQUEST CHANGES` → `REVIEW CHANGES REQUESTED — YYYY-MM-DD`

The user's findings count as findings. The gate passes **only** on the user's verdict.

# Loop

`REQUEST CHANGES` → `/implement <brief>` (it proposes one "Fixes" phase; the user confirms it, reviews it and says
"go") → `/review` again. Next step when approved: `/pr-review` before merging, and `/verify`.

The Review log line you write stays **uncommitted**. It gets committed with the next phase commit or when the user asks.
