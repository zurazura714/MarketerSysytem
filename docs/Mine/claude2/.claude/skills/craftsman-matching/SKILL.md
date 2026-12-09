---
name: craftsman-matching
description: |
  Craftsmen-specific operational guidance for designing, implementing, and reviewing
  worker matching/ranking behavior. Use when work touches matching eligibility,
  candidate filtering, skill fit, distance, rating, workload/availability, offer
  generation, ranking/scoring, MatchingLog, worker schedule conflicts, or related
  matching queries. This skill is not the source of truth for the scoring formula:
  derive the current model from source, accepted ADRs, tests, and configuration first.
---

# Craftsmen matching guide

Use this skill whenever a change affects how workers become eligible for a Job, how candidates are scored/ranked,
or how matching creates offers/assignments.

The critical rule is:

> **Do not trust a hard-coded matching formula in a skill. Reconstruct the current eligibility and scoring model from the repository before changing or reviewing it.**

This skill defines the method and invariants to inspect.
It does not override current code or accepted ADRs.

---

# 1. Establish current matching reality

Before reasoning about matching, inspect the current implementation.

Normally include:

1. matching command(s)/handler(s)
2. matching domain/services under the current bounded context
3. candidate/worker specifications
4. worker availability/schedule logic
5. active-job queries/specifications
6. rating/skill/distance/load inputs actually used
7. `MatchingLog`
8. offer creation behavior
9. relevant EF/query configuration
10. matching tests
11. accepted/non-superseded matching ADRs

Also inspect the current Job lifecycle when eligibility depends on Job status.

Do not infer the current algorithm from:
- this skill
- an old implementation brief
- old screenshots/docs
- a previous chat
- hard-coded weight examples

If code and an accepted ADR materially disagree, stop and surface the conflict.

---

# 2. Separate eligibility from ranking

Matching has two conceptually different stages.

## Eligibility

Eligibility answers:

> Should this worker be considered at all?

Typical categories to verify from current code include:

- worker account/profile state
- approval status
- worker availability
- requested/required skills
- geographic/service-area constraints
- schedule conflicts
- active-job/workload constraints
- exclusion of workers already offered/assigned where applicable
- Job state
- blocked/disabled/deleted entities
- feature-specific constraints

Eligibility failures should normally remove a worker from the candidate set rather than merely lower the score.

Do not turn a hard requirement into a soft score without an approved design decision.

## Ranking

Ranking answers:

> Among eligible workers, how should candidates be ordered?

Possible inputs may include:

- skill fit
- distance
- rating/reputation
- workload/current load
- other explicitly approved signals

The exact inputs, normalization, weights, tie-breakers and caps must be read from current source/configuration.

Do not assume a historic formula remains current.

---

# 3. Profession is not a matching axis unless explicitly reintroduced

The project removed Profession as an active business concept under the accepted architecture.

Do not:

- add Profession back into worker eligibility
- add profession exact/fuzzy matching
- add profession-based scoring
- create a second taxonomy overlapping Skills
- infer a worker's profession from free text

unless a newer accepted ADR explicitly reintroduces the concept.

Use the current Skills model and other approved matching signals instead.

If a Jira ticket asks for "profession matching", separate the business intent from the proposed technical term and
return to `/design` if the requirement cannot be expressed safely through the current model.

---

# 4. Reconstruct the current matching pipeline

Before changing matching, create a temporary mental/model flow from source:

```text
Job becomes matchable
    ↓
candidate query / hard filters
    ↓
availability / schedule checks
    ↓
feature-specific eligibility
    ↓
score component calculation
    ↓
normalization / weighting
    ↓
tie-break ordering
    ↓
top candidate(s)
    ↓
offer / matching-log / state effects
```

For each stage identify:

- owning type/method
- database vs in-memory work
- input data
- failure/exclusion behavior
- persistence side effects
- tests

Do not save this flow into the skill as a permanent algorithm.

---

# 5. Candidate filtering belongs as close to the database as practical

Hard eligibility filtering should be expressed through the current specification/query infrastructure where possible.

Prefer:

- SQL-side filtering
- projection of only required inputs
- bulk access patterns

Avoid:

- loading all workers and filtering in memory
- query-in-loop candidate checks
- one database request per candidate
- repeated skill/rating/schedule lookups
- accidental lazy-loading behavior

When a rule cannot be expressed safely in SQL, make the boundary explicit and understand the candidate-set size.

Review generated SQL for read-heavy matching changes when performance matters.

---

# 6. Skill matching uses the current Skills model

When matching depends on job-required skills:

- inspect the current Job/worker skill relationships
- determine whether "all required", "any required", weighted overlap, or another rule is actually implemented
- preserve the approved semantics
- keep skill IDs/types aligned with current integer-key lookup behavior
- do not assume Skill rows exist on a fresh DB merely because IDs appear in test/example payloads

If the feature changes required-vs-preferred skill semantics, that is a product/matching decision and should go through `/design`.

Do not create string/fuzzy matching against skill names unless explicitly approved.

---

# 7. Availability and schedule are hard correctness concerns

Do not treat "available" as only a UI flag.

Before matching a worker, inspect current logic for:

- explicit availability controls
- scheduled/direct-booked Jobs
- active Jobs
- overlapping time windows
- current lifecycle states that count as busy
- pending/requested work that reserves capacity
- cancellation/expiry releasing capacity

Use the current availability evaluator/specifications rather than introducing a parallel `IsBusy` source of truth.

When lifecycle changes add a new active/busy status, matching/availability logic may need corresponding updates.

That dependency must be checked explicitly.

---

# 8. Workload/load score must use authoritative data

If current ranking includes load/workload:

- determine exactly what counts as active workload
- derive it from current Job/schedule state
- preserve any caps/normalization
- avoid stale denormalized counters unless the approved architecture owns one
- consider concurrent Job acceptance/matching changes

Do not add a mutable `CurrentJobCount`, `IsBusy`, or similar field merely to simplify scoring unless the approved design introduces and maintains it as authoritative state.

---

# 9. Distance/geographic score must use current coordinate semantics

When distance affects eligibility/ranking:

- inspect current source of worker coordinates
- inspect Job/address coordinates
- inspect distance calculation/service
- inspect units
- inspect null/missing-coordinate behavior
- inspect maximum service radius if any
- inspect tie behavior

Do not mix:
- miles and kilometers
- straight-line and route distance
- nullable coordinates and zero coordinates

without explicit handling.

If a new external maps/routing provider is proposed, that is an integration/design decision, not a matching-skill implementation detail.

---

# 10. Rating/reputation uses current domain semantics

If rating affects ranking:

- inspect current aggregate fields and update behavior
- identify whether rating is average, sum/count, confidence-adjusted, etc.
- verify unrated-worker behavior
- verify range normalization
- avoid division-by-zero/default bias
- preserve the domain's authoritative rating representation

Do not derive a parallel rating value inside matching when the WorkerProfile/Review model already owns it.

---

# 11. Scoring must be deterministic and explainable

For the current score model, identify:

- each component
- component input range
- normalization
- weight/config source
- total score range
- tie-breakers
- null/default handling

The same eligible inputs should produce the same ordering unless the approved design deliberately introduces randomness.

Avoid implicit nondeterminism from:
- unordered database results
- dictionary/hash iteration
- timestamps not meant to be ranking inputs
- floating-point edge cases without tie-breakers

If two workers have equal scores, the current implementation should define a stable tie-break or accept clearly documented nondeterminism.

Do not invent a new tie-break during implementation if it changes product behavior; return to `/design`.

---

# 12. Scoring changes are usually product decisions

Changes to any of these normally require `/design` and often an ADR/approved design:

- adding/removing a score component
- changing component weights materially
- changing hard filter to soft score
- changing normalization
- changing distance/rating/load semantics
- changing tie-breaker
- adding ML/external ranking
- changing how many workers are offered/matched
- changing fairness/load-balancing policy

A bounded bug fix is appropriate when the approved formula is clear but implementation is wrong.

Do not silently tune matching weights during `/implement`.

---

# 13. Matching side effects must follow transaction/outbox rules

When matching changes state or creates durable work, verify:

- Job transition is valid
- MatchingLog is updated consistently
- offer creation is transactional with the intended state
- durable notifications use domain events/outbox
- no external provider call occurs inside a transaction unless explicitly approved
- retries do not create duplicate offers/log rows

Do not publish durable notifications directly through `IPublisher` after save.

---

# 14. Offers and matching must remain consistent

When matching creates/offers work to a worker, inspect:

- whether the worker already has an active offer for the Job
- whether the Job is still matchable
- whether another worker has already accepted/claimed it
- offer state/expiry
- retry behavior
- uniqueness constraints
- re-offer/counter behavior if applicable
- transition timing between Job and JobOffer

Do not rely only on a pre-check where a concurrent request can violate the invariant.

Use DB/domain protections already present.

---

# 15. MatchingLog is an audit/diagnostic artifact, not the algorithm itself

When `MatchingLog` is involved:

- preserve its current guarded transitions
- record enough information to understand matching outcome
- do not use the log as a second source of truth for live Job/worker state unless the current design explicitly does
- keep log writes inside the intended transaction boundary
- avoid storing secrets/PII unnecessarily

If a matching run fails/retries, verify how the log represents that lifecycle.

---

# 16. Concurrency and race review

Matching is especially vulnerable to races.

When relevant, check:

- two match runs for the same Job
- worker availability changes during matching
- worker accepts another Job after scoring but before offer creation
- Job is cancelled while matching runs
- offer is accepted while another run starts
- scheduler overlap
- duplicate outbox dispatch

Determine which protection is authoritative:

- Job state transition
- unique constraint
- row/concurrency token
- idempotent command
- scheduler lock
- transactional boundary

Do not assume "we queried first" prevents a race.

If the approved design does not define behavior for a material race, stop and return to `/design`.

---

# 17. Implementation method for approved matching changes

A typical safe sequence:

1. reconstruct current pipeline
2. identify exact approved delta
3. update domain/eligibility invariant if the rule belongs there
4. update candidate specification/query
5. update score component/normalization
6. update matching handler/service orchestration
7. update MatchingLog/offer side effects
8. update availability/workload dependencies
9. add/update tests
10. inspect SQL/query count when read path changed
11. run focused tests
12. run full build/test gates
13. later run `/review`, `/verify`, `/complete`

Change the order only when the implementation brief requires it.

---

# 18. Matching test matrix

Derive tests from the actual rule being changed.

## Eligibility tests

Consider:

- qualified worker included
- missing required skill excluded
- unavailable worker excluded
- schedule conflict excluded
- worker in a busy/active state excluded when required
- inactive/unapproved/deleted worker excluded
- job not in matchable state rejected
- previously offered/assigned candidate handled correctly

## Score-component tests

For each changed component:

- minimum input
- maximum input
- typical input
- null/unrated/no-load behavior
- normalization boundaries

## Ranking tests

- higher expected score ranks first
- tie behavior
- deterministic ordering
- multiple component interaction
- no hard-filter failure can be "rescued" by score

## Side-effect tests

- expected Job transition
- MatchingLog state
- offer creation
- outbox row/event
- duplicate-run behavior

## Query/performance tests

Use when needed:

- filtering occurs server-side
- expected candidate set
- no obvious N+1
- relational SQL behavior if provider-specific

Do not add Profession-based tests unless a newer approved design explicitly reintroduces Profession.

---

# 19. Review checklist

When `/review` or `/pr-review` touches matching, verify:

### Source-derived model
- [ ] eligibility reconstructed from current source
- [ ] scoring components reconstructed from current source
- [ ] current config/weights/tie-breaks verified

### Eligibility
- [ ] skills
- [ ] availability
- [ ] schedule conflicts
- [ ] active workload
- [ ] job state
- [ ] worker status
checked where applicable

### Scoring
- [ ] no stale Profession logic
- [ ] normalization correct
- [ ] weights/config correct
- [ ] null/default behavior
- [ ] deterministic tie behavior

### Persistence/performance
- [ ] server-side filtering
- [ ] no N+1
- [ ] appropriate indexes
- [ ] no unnecessary aggregate loading

### Concurrency
- [ ] duplicate matching run
- [ ] job state race
- [ ] worker capacity race
- [ ] duplicate offer protection

### Side effects
- [ ] MatchingLog correct
- [ ] Job transition correct
- [ ] offer state correct
- [ ] outbox/event behavior correct

### Tests
- [ ] eligibility
- [ ] score boundary
- [ ] ranking
- [ ] side effects
- [ ] race/regression where relevant

---

# 20. PR-review severity guidance

Use actual impact.

## P0
Possible examples:
- matching can assign work to unauthorized/ineligible workers in a way that exposes or corrupts customer work
- widespread data corruption caused by matching side effects

## P1
Examples:
- hard-ineligible worker can rank/win
- required skill ignored
- busy worker matched contrary to approved behavior
- duplicate offer/assignment race
- wrong Job lifecycle transition
- matching run not retry-safe and duplicates durable effects
- approved ranking formula implemented incorrectly
- Profession logic reintroduced contrary to current architecture
- high-risk matching behavior has no regression test

## P2
Examples:
- deterministic tie behavior missing where repeated instability matters
- meaningful but lower-risk matching test missing
- material query inefficiency
- duplicated availability calculation that can drift
- confusing score computation likely to cause maintenance defects

Do not turn style preferences into matching defects.

---

# 21. Review output

When this skill is used for focused review, report:

### Current matching evidence
- eligibility path
- score inputs
- key side effects

### Intended delta
What the approved ADR/brief changes.

### Findings
Use the parent `/review` or `/pr-review` severity format.

### Matching verdict
One sentence:

- matching behavior matches the approved design
or
- matching behavior does not match the approved design

The parent review command owns the overall PR verdict.

---

# Stop conditions

Stop and return to `/design` when matching work reveals an unresolved decision about:

- hard eligibility vs soft ranking
- new skill semantics
- new score component
- weight/normalization change
- availability definition
- worker capacity rule
- tie-break/fairness policy
- distance/provider semantics
- number/order of offers
- concurrency behavior
- new persistence/denormalization
- reintroduction of Profession
- externally visible matching behavior

Do not hide a product-ranking decision inside a score function.
