# Craftsmen — Documentation

How this folder is organized and where new docs go. Only **base/common** files live at the
root of `docs/`; everything feature- or type-specific lives in a subfolder.

## Layout

| Path | What lives here |
|---|---|
| `ENVIRONMENTS.md` | Environment & configuration matrix (Development / Integration / Staging / Production). **Base/common** — referenced by `CLAUDE.md` and by runtime config validation (`ConfigurationValidationServiceCollectionExtensions`). Keep at root. |
| `decisions/` | Architecture Decision Records (ADRs), numbered `NNNN-*.md`. Immutable in spirit — see [`decisions/README.md`](decisions/README.md). |
| `briefs/` | Implementation briefs — one per feature, usually paired with an ADR; the execution contract a build session follows. |
| `guides/frontend/` | Frontend integration guides — a visual standalone `.html` + a `.md` twin per feature (which API to call, flows, request/response shapes, enums, gotchas). |
| `guides/testing/` | Manual / end-to-end testing guides per feature, paired with the request files in [`/http`](../http). |
| `_templates/` | Reusable doc templates (e.g. `feature-frontend-guide.template.html`). |

## Where to add a new doc

- **Architecture decision** → `decisions/NNNN-short-slug.md` (next free number; run `/design` or follow `decisions/README.md`).
- **Implementation brief** → `briefs/<feature>-implementation-brief.md`.
- **Frontend guide** → `guides/frontend/<feature>-frontend-guide.md` + `.html`. Use the
  `feature-frontend-guide` skill (or copy `_templates/feature-frontend-guide.template.html`).
- **Testing guide** → `guides/testing/<feature>-flow-testing-guide.md` (pair it with `http/<feature>-flow.http`).

## Related, outside `docs/`

- `/http` — runnable `.http` request files (one `*-flow.http` per feature).
- `.claude/skills/` — authoring/reference skills (e.g. `feature-frontend-guide`, `craftsman-*`).
