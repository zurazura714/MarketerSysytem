---
description: Write a concise MarketerSystem handoff so a fresh session (or the user tomorrow) can continue a feature without the old chat — branch, lifecycle stage, artifacts, what's done, evidence, blockers, and exactly one next action.
argument-hint: '[feature slug] (default: the current branch)'
---

You are writing a **MarketerSystem handoff**. Transfer context, don't re-explain the feature. Reference the ADR
and brief instead of copying them.

Input (feature slug, or empty for the current branch):

$ARGUMENTS

Read `CLAUDE.md` and the `marketer-feature-workflow` skill (status model §5, read order §9).

---

# 0. Boundaries

Allowed write: `docs/handoffs/<feature-slug>-handoff.md` (overwrite the previous one for the same feature), or a
chat-only summary if the user prefers.

Do not:
- change code, tests, the brief or the ADR
- mark stages as passed. A handoff is not an approval artifact.
- invoke superpowers, pr-review-toolkit or code-review plugin skills. **This repo's commands own the lifecycle.**
- push, merge or open a PR

# 1. Gather (cheaply)

`git branch --show-current`, `git status --short`, `git diff --stat`, `git log --oneline <base>..HEAD`, the brief's
header (Status, Phases, Review log), and the last test result if one is known in this session. Don't re-run long
checks unless the state is unknown. Uncommitted work is normal here (commits need the user's go-ahead), so say
explicitly which files are uncommitted and why (e.g. "Phase 2 awaiting review").

# 2. Write

```markdown
# Handoff — <feature> — YYYY-MM-DD

**Stage:** <status-model value>
**Branch:** <branch> (base <base>, <n> commits ahead) · uncommitted: none | <files — why (e.g. Phase 2 awaiting review)>
**Design:** <ADR/spec path or bounded-design note>
**Brief:** docs/briefs/<feature>-implementation-brief.md

## Done
- <phase/stage> — <commit sha> — <one line>

## Evidence
- build: … · tests: <passed>/<total> (when run) · review: <latest Review log line> · verify: <latest>

## Deviations / decisions made during work
- … (or none)

## Open issues / blockers
- … (or none)

## Guardrails (out of scope — don't do these)
- … (from the brief §16)

## Next action (exactly one)
`/<command> <args>` — <why this is next>
```

# 3. Output

The file path plus the **one** next action, repeated in chat.

# Verdict

`HANDOFF READY` — <stage> — next: `<command>`.
