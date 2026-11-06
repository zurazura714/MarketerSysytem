---
name: marketer-payout-rules
description: |
  MarketerSystem domain specialist for the MLM money logic: bonus rates (BonusPercentages), payout
  generation (BonusPaymentService.GenerateBonusPaymentsForPeriodAsync), the UsedForPayment flag, the
  recruitment chain (Distributor.RecomendatorID, GenerationLinker, GenerationChain parse/append/depth
  limit), recruiter validation on distributor creation, and the Sell price snapshot that payouts read.
  Use when designing, implementing, reviewing, or verifying any change that touches those concerns.
  Not the source of truth for the numbers: reconstruct the rules from the code and tests first.
---

# MarketerSystem payout and recruitment-chain rules

**Never trust this file's numbers.** Reconstruct the current rules from:

- `MarketerSystem.Domain/Policies/BonusPercentages.cs`: the rates and `ForUplineLevel`
- `MarketerSystem.Domain/Policies/GenerationChain.cs`: the linker format, `MaxDepth`
- `MarketerSystem.Service/Service/BonusPaymentService.cs`: the payout algorithm
- `MarketerSystem.Service/Service/DistributorService.cs`: chain building on create
- `MarketerSystem.Service/Service/SellService.cs`: the price snapshot
- `MarketerSystem.Tests/Domain/GenerationChainTests.cs`, `MarketerSystem.Tests/Services/BonusPaymentServiceTests.cs`,
  `DistributorServiceTests.cs`, `SellServiceTests.cs`
- accepted ADRs and `CLAUDE-project.md` §2 (a summary, and the code wins if they differ)

What follows is a *map* of where the risk sits, as of the 2026-11-05 code.

## 1. The model in one picture

```text
A (root, linker null)
└─ B  linker "A"        ← recruited by A
   └─ C  linker "A,B"   ← recruited by B   (root-first, immediate recruiter LAST)

C sells (ProductTotalPrice = P):
  C  gets DirectSeller × P      (10%)
  B  gets ForUplineLevel(0) × P (5%)   ← level 0 = LAST id in C's linker
  A  gets ForUplineLevel(1) × P (1%)
  level ≥ 2 → 0, so the walk stops
```

- The linker is written **once** at creation from the recruiter's linker plus the recruiter's ID. It's never
  recomputed.
- A recruiter whose linker depth is ≥ `MaxDepth` can't recruit (400). A missing recruiter → 400.
- A sell snapshots `Product.Price` into all three price columns. Payouts read `ProductTotalPrice`, not the catalog.

## 2. Payout invariants (check every change against these)

1. **Selection:** `FromDate ≤ SoldDate ≤ ToDate` (both inclusive) **and** `!UsedForPayment`.
2. **Exactly-once per sale:** every selected sale is flagged `UsedForPayment = true` in the **same commit** that inserts
   its payments. A partial commit that flags sales without paying them, or pays them without flagging them, is a P0.
3. **One atomic commit** for the whole run (`_context.CommitAsync()` once, at the end).
4. **Upline order:** iterate from the **end** of the parsed linker. An off-by-one here pays the wrong people.
5. **A missing seller row** still pays the direct seller; only the upline walk is skipped.
6. **Money and rounding (verified 2026-11-05):** `decimal` throughout. The domain computes amounts **unrounded**
   (`0.05m × 12.55 = 0.6275`). SQL Server rounds them to `decimal(18,2)` **half away from zero** on insert
   (0.6275 → 0.63, 0.125 → 0.13). So the POST response shows `0.6275` while every GET shows `0.63` (§6 #12), and
   InMemory tests see unrounded values. .NET's default `Math.Round` is **banker's** (0.125 → 0.12), so adding explicit
   rounding without `MidpointRounding.AwayFromZero` would silently change payouts. A rounding change is a design
   decision: per-row vs per-total, mode, and where it happens.
7. **Rows are per sale per beneficiary.** There is no aggregation per distributor per period. Changing that is a
   contract change.
8. **No concurrency protection today** (`CLAUDE-project.md` §6 #2). Two overlapping runs double-pay. Any change to
   payout generation must say whether it fixes, preserves or worsens this.

## 3. Chain invariants

- Encoding and decoding go **only** through `GenerationChain`. `Parse` skips invalid entries silently.
- The linker is `MaxLength(50)`. 5 IDs of up to 9 digits each, plus commas, fit. Larger ID ranges need a design (Known
  Issue #5).
- `RecomendatorID = 0` is treated as "none" by the linker builder but saved as-is (§6 #5, an FK violation).
- Deleting a recruiter with recruits fails at the FK (§6 #4). Deleting a distributor cascades to their sales and
  payments (§6 #1).
- Changing a recruiter after creation is **not supported**. Supporting it would require deciding what happens to
  the descendants' linkers: a material design decision.

## 4. Review checklist (used by `payout-rules-reviewer`)

- [ ] rates come from `BonusPercentages`; no literals like `0.10m` in services
- [ ] the selection window and `UsedForPayment` filter are SQL-side and unchanged (or deliberately changed per the design)
- [ ] flag + payments land in one commit; no early `CommitAsync` inside the loop
- [ ] upline level indexing is correct (test with a 3-level chain: seller, level 0, level 1, plus a level-2 ancestor who must get **nothing**)
- [ ] rerunning the same window creates **no** new payments (idempotency test)
- [ ] concurrency: double-pay addressed or explicitly acknowledged
- [ ] sellers are batch-loaded (one query), not per sale
- [ ] the price snapshot is unchanged or deliberately changed; payouts never read `Product.Price`
- [ ] exact decimal assertions in tests (e.g. price 20.00 → 2.00 / 1.00 / 0.20)
- [ ] rounding unchanged, or changed deliberately per the design (mode stated; the response matches the stored values if #12 is in scope)
- [ ] the API contract (`POST /api/BonusPayment?FromDate=&Todate=` returns 200 with the created payments) is unchanged
      unless the design says otherwise

## 5. Verification hints (with `marketer-http-verification`)

`http/payouts-flow.http` already does this end to end (4-level chain, exact amounts, the level-2 ancestor gets
nothing, rerun = `[]`, an out-of-window sale stays unpaid). Reuse it, or copy its pattern into the feature's flow, and assert:
- the payment rows with the exact amounts, **read back via GET or `sqlcmd`** (stored values), not only from the POST
  response, which is unrounded (§6 #12)
- `UsedForPayment = 1` for the paid sales and `0` for the out-of-window one (`sqlcmd`)
- a second run of the same window returns `[]`
- for rounding work, a price with sub-cent results (`known-defects.http` requests 11–14 use 12.55)
