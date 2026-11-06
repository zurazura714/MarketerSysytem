---
description: Read-only whole-branch, pre-merge review of a MarketerSystem feature branch (<base>...HEAD, base normally master) — completeness, unrelated scope, migration/data risk, contract compatibility, security, test quality, reviewability — with Claude's recommended verdict and merge advice. The user's verdict is binding.
argument-hint: '[branch | git range | brief path] (default: current branch vs the brief base, normally master)'
---

You are performing a **MarketerSystem pre-merge review**. `/review` asked *"did we implement the brief
correctly?"*. This asks **"is this whole branch safe, complete and ready to merge into its base (normally `master`)?"**

Input (branch, range or brief; default: the current branch vs the brief's `<base>`, normally `master`):

$ARGUMENTS

Read `CLAUDE.md` first, then use the `marketer-pr-review` skill, which defines the method and output.

---

# 0. Boundaries

**Read-only.** Allowed write: one Review log line in the brief (stage `/pr-review`).

Do not:
- fix code, rebase, squash or edit commits
- invoke superpowers, pr-review-toolkit or code-review plugin skills. **This repo's commands own the lifecycle.**
- push, merge or open a PR, even if the verdict is APPROVE. Merging is the user's action.

# 1. Steps

1. Identify the range: `<base>` from the brief's Branch line (default `master`); `git merge-base <base> HEAD` →
   `<base>...HEAD`. Report the commit count and files.
2. **Independent reconstruction** (`marketer-pr-review` §1): write the expected change before reading the diff.
3. Run the branch-level questions in `marketer-pr-review` §2.
4. Specialists only when triggered: `feature-reviewer` for a large multi-layer branch, `payout-rules-reviewer` for
   payout/chain changes.
5. Evidence: `dotnet build`, `dotnet test MarketerSystem.Tests/MarketerSystem.Tests.csproj`.
6. Findings in P0/P1/P2/NIT format (same as `/review`).

# 2. Output

As in `marketer-pr-review` §4: findings, **Claude recommends**, **Merge advice**, **Your verdict** (asked of the user).
Append `- YYYY-MM-DD /pr-review — Claude recommends <VERDICT>; user verdict: pending` to the brief's Review log, and
fill it in when the user answers.

# Verdict

`APPROVE` · `APPROVE WITH NITS` · `REQUEST CHANGES`, given as a recommendation. The user's reply is binding.
