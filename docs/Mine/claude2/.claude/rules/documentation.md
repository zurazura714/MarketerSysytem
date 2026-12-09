---
paths:
  - "docs/**"
  - "http/**"
---

# Documentation rules

These apply in every stage that writes or corrects ADRs, briefs, guides, runbooks, `docs/ENVIRONMENTS.md` or
`.http` files.

- **Evidence.** Check each technical claim before you write it: against code, configuration, tests or a verification
  result; an accepted ADR decision supports what was decided, not what is built. A route, DTO, enum or error code is
  a claim, and so is behaviour: when an answer occurs, under which configuration (check each deployed environment
  in `docs/ENVIRONMENTS.md`), how often, what follows a failure, rollback or redeploy, and what is guaranteed.
  Remove a claim you cannot support, or list it as an open question for the owner.
- **Not built is not present.** Never describe unimplemented behaviour as implemented. Say it is not built yet.
- **Where evidence goes.** Put the claim → evidence details (file:line, test, `.http` request, verification result)
  in the stage's report or commit message. User-facing docs state the behaviour without internal source references.
- **Corrections.** Fix the finding and nothing more. Any claim a fix adds needs the same check.
- **Decisions.** Docs record approved decisions. When one is missing (rollback handling, recovery, retention, a new
  procedure), write one line, `Open owner decision (YYYY-MM-DD): <risk>`, in the one document that would hold it:
  the brief for an implementation step, `docs/ENVIRONMENTS.md` or a runbook for an operation; an architectural one
  goes to `/design`, never added to an accepted ADR. Replace the line once decided. Do not work the decision out or
  write a procedure for it; a client guide states only decided behaviour and never presents an open one as guaranteed.
- **Briefs stay current.** When an approved change alters an approved implementation brief, edit the affected section
  in place so it states the current plan. A reversed instruction gets one `Amended YYYY-MM-DD: <change>` line. Review
  history, evidence, test counts and lessons go in commit messages, not the brief. The brief keeps one progress line
  per unit. Name only commits that already exist, never "this commit". With `FEATURE COMPLETE`, `/complete` sets the
  brief's status to `complete (YYYY-MM-DD)`; it is then historical, not an execution contract. A defect against its
  approved behaviour is fixed under an owner-approved correction scope; a new requirement or decision goes to
  `/design` (`.claude/skills/craftsman-feature-workflow/SKILL.md` §19, *After `FEATURE COMPLETE`*). The brief itself
  takes a factual correction or a `Clarified YYYY-MM-DD:` line only when the owner asks for it, never a rewrite of
  its history.
- **One home per fact.** Decision and reason: the ADR. Execution plan: the brief. Configuration, deployment and
  rollback: `docs/ENVIRONMENTS.md`. Runnable requests: `.http`. Other internal docs link there rather than restate.
  A client integration guide stays standalone: it explains the flows and behaviour itself, and may still point to
  `docs/ENVIRONMENTS.md` for environment values and to the `.http` flow.
