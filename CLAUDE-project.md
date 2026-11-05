# Project Knowledge — MarketerSystem (functional spec + review)

> Knowledge file for Claude, committed to the repo (learning-in-public). Written 2026-11-05 from a full read of the codebase.
> The code is effectively unchanged since commit **`b0f089d` "Refactor 2"** (2026-06-12). The only code-adjacent change after it is 6 lines in `Directory.Packages.props`.
> `CLAUDE.md` covers **how the code is built** (architecture, patterns, stack). This file covers **what the system does** (business rules, API contract, data model), **what Refactor 2 changed**, and **open defects found in review**. Keep both current.

---

## 1. What the system is (product terms)

A back office for a **multi-level marketing (MLM)** company:

- **Distributors** are people who sell products. Each one may have been **recommended (recruited) by** another distributor, and that forms a recruitment tree.
- **Products** are a simple catalog: a name and a price.
- **Sells** record that a distributor sold one unit of a product on a date. The price is copied ("snapshotted") from the product at the moment of sale.
- **Bonus payments** are generated per period. Every unpaid sale in the window pays its **seller** plus the seller's **two nearest upline recruiters**.

There are no users, roles or auth yet. Azure AD is wired with placeholder config, and no controller has `[Authorize]`.

## 2. Business rules (the spec)

### 2.1 Recruitment tree — `GenerationChain` (`MarketerSystem.Domain/Policies/GenerationChain.cs`)

- `Distributor.RecomendatorID` is the direct recruiter (nullable means a root distributor). It's a self-referencing FK.
- `Distributor.GenerationLinker` is a **denormalized upline**: comma-separated distributor IDs, **root-first, immediate recruiter last**. Example: A recruited B, and B recruited C, so C's linker is `"A,B"`.
- It's built **once at creation** (`GenerationChain.Append(recruiter.Linker, recruiter.ID)`). It never changes afterwards, and `RecomendatorID` cannot be changed via PUT.
- **Depth limit:** a recruiter whose linker already has ≥ `MaxDepth` (5) IDs cannot recruit, and the API returns 400 *"Try Other Recomendator, Its limit has been reached"*. So a linker holds at most 5 IDs and the tree is at most 6 levels deep.
- A non-existent recruiter returns 400.

### 2.2 Bonus percentages — `BonusPercentages`

| Who | Rate |
|---|---|
| Seller (direct) | **10%** of `ProductTotalPrice` |
| Level 0 upline (immediate recruiter = last ID in linker) | **5%** |
| Level 1 upline (recruiter's recruiter) | **1%** |
| Level 2+ | 0, so the walk stops |

The tree may be 6 deep, but only 2 upline levels ever earn.

**Worked example:** with the chain A→B→C, C sells a Book (20.00). C gets 2.00, B gets 1.00 and A gets 0.20. That's 3 `BonusPayment` rows, all stamped with the run's `FromDate`/`ToDate`.

### 2.3 Payout run — `POST /api/BonusPayment?FromDate=..&Todate=..`

1. Select sales where `FromDate ≤ SoldDate ≤ Todate` (both inclusive) and `UsedForPayment == false`.
2. Batch-load the sellers (one `Contains` query).
3. For each sale: set `UsedForPayment = true`, pay the seller 10%, and pay the upline per §2.2.
4. **One commit.** Flags and payments land atomically, and the endpoint returns the created payments (200 OK).

The run is idempotent for sequential calls (paid sales are skipped), but **not** under concurrency (see Review #2). One payment row is created **per sale per beneficiary**; rows are not aggregated per distributor.

### 2.4 Sale creation — `POST /api/Sell`

The product and distributor must exist (otherwise 400). All three price columns are set to `Product.Price`. There is no quantity, so a sell is always one unit (Known Issue #4 in CLAUDE.md).

### 2.5 Distributor update — `PUT /api/Distributor/{id}`

- It updates FirstName, LastName, BirthDate and Gender.
- A non-empty `Addresses`, `ContactInfos` or `Pictures` collection **replaces** the existing one. An empty or null collection leaves it untouched.
- Passport and RecomendatorID are **ignored** on update.
- There is one commit, and it returns 204.

## 3. API catalog (as implemented)

| Method & route | Query/body | Success | Errors |
|---|---|---|---|
| `GET`/`HEAD /api/Distributor` | — | 200 `DistributorDTO[]` (with passport, pictures incl. bytes, contacts, addresses) | — |
| `GET`/`HEAD /api/Distributor/{id}` | — | 200 `DistributorDTO` | 404 |
| `POST /api/Distributor` | `DistributorCreateDTO` | 201 + Location | 400 (bad recruiter / depth limit / model validation) |
| `PUT /api/Distributor/{id}` | `DistributorCreateDTO` | 204 | 404, 400 |
| `DELETE /api/Distributor/{id}` | — | 204 | 404, **500 if they recruited anyone** (Review #4) |
| `GET`/`HEAD /api/Product` | — | 200 `ProductDTO[]` | — |
| `GET /api/Product/{id}` | — | 200 | 404 |
| `POST /api/Product` | `ProductCreateDTO` | 201 | 400 |
| `PUT /api/Product/{id}` | `ProductCreateDTO` | 204 | 404 |
| `DELETE /api/Product/{id}` | — | 204 (**cascades to its sells**, see Review #1) | 404 |
| `GET /api/Sell` | `ProductID?`, `DistributorID?`, `SoldDate?` (exact match) | 200 `SellDTO[]` | — |
| `GET /api/Sell/{id}` | — | 200 `SellDTO` (navs null: `FindAsync`, no Include) | 404 |
| `POST /api/Sell` | `SellCreateDTO {DistributorID, ProductID, SoldDate}` | 201 `SellDTO` (navs populated) | 400 |
| `POST /api/BonusPayment` | `FromDate`, `Todate` (note the lowercase `d`) | **200** `BonusPaymentDTO[]` | — |
| `GET /api/BonusPayment` | `Name?`, `LastName?` (contains), `MinPrice?`, `MaxPrice?` | 200 `BonusPaymentDTO[]` (+ Distributor) | — |
| `GET /healthz` | — | 200 / 503 | — |

Errors use RFC 7807 ProblemDetails via `GlobalExceptionHandler`: `Argument*` maps to 400, `InvalidOperation` to 409, `KeyNotFound` to 404, and anything else to 500. There is no paging anywhere.

## 4. Data model quick reference

```
Distributor (PK DistributorID, unique DistributorGuid, RecomendatorID → Distributor [NoAction], GenerationLinker ≤50)
 ├─1:1  Passport      (FK Passport.DistributorID, cascade)
 ├─1:N  Address       (cascade)      ├─1:N ContactInfo (cascade)
 ├─1:N  Picture       (byte[] Content, cascade)
 ├─1:N  BonusPayment  (cascade)
 └─1:N  Sell          (cascade)  ── Sell N:1 Product (cascade)
```

- Enums are in `MarketerSystem.Common/Enums`: `AddressType {Actual, Registration}`, `ContactInformationType {TelePhone, Mobile, Email, Fax}`, `DocumentType {Pasport, PersonalID}`, `Gender {Male, Female, NonBinary}`. All start at 1.
- Seed data: 4 products (Pen 10, Pencil 9, Book 20, Notepad 14), 2 root distributors (Zura #1, Maiko #2) with passports/addresses/contacts, 1 sell and 1 bonus payment.
- `Distributor.PassportID` is a **dead column**. The `[ForeignKey(nameof(Passport))]` attribute is overridden by the fluent config, which puts the FK on `Passport.DistributorID`. The column is always 0 for API-created distributors.

## 5. What "Refactor 2" (`b0f089d`) changed

28 files, +1488/−356. This was the "deep-review optimization pass" that CLAUDE.md refers to:

| Area | Before | After |
|---|---|---|
| Repository contract | `SetAsync()` returned a materialized `IEnumerable` (whole table loaded, then filtered in memory); separate `AddAsync` | `IQueryable<T> Set()` composes into SQL; `SaveAsync` = add-if-detached |
| Business logic location | Mostly in `DistributorController` (≈100 lines of chain-building / child-appending) and `SellController` | Moved into `DistributorService.CreateAsync/UpdateAsync` and `SellService.CreateSellAsync`; controllers became thin |
| MLM chain | Inline `Split(',')` scattered around | `GenerationChain` policy class (Parse/Append/Depth/IsAtMaxDepth) |
| Payout generation | Per-sale seller lookups (N+1), returned nothing | Batch seller fetch, tracked mutation of `UsedForPayment`, single atomic commit, returns created payments |
| PUT distributor | Appended children, so repeated PUT duplicated them | Replaces provided collections, single commit |
| Detail reads | N+1 lazy loads | `Include` × 4 + `AsSplitQuery` |
| Data | Non-deterministic seeds (`Guid.NewGuid`, `DateTime.Now`) broke EF 10 `Migrate()`; money columns had no precision | Migration `20260611195148_DeterministicSeedAndMoneyPrecision`: fixed GUIDs/offsets, `HasPrecision(18,2)` |
| Tests | Fewer, mock-heavy | 55 tests: InMemory + real repos for services, Moq only for the `ServiceBase` contract; new `GenerationChainTests`, `DistributorServiceTests`, `SellServiceTests` |

**Verdict:** a solid refactor. It's the right direction on every axis: queryable composition, logic in services, a single owner for the chain format, atomic payouts and deterministic migrations. Verified on 2026-11-05: build clean, **55/55 tests pass**.

## 6. Review findings — open defects (found 2026-11-05, NOT fixed)

Ranked by severity. They were found by reading the code and the model snapshot. **#1, #3, #4, #5, #8 and #10 were
also reproduced against the running API on 2026-11-05** (`http/known-defects.http`). #2 needs concurrent calls and
isn't reproduced yet. Don't fix them without the user's go-ahead. When one gets fixed, move it to the "Fixed" list at
the bottom and update its request in `http/known-defects.http`.

1. **[High] Deletes destroy financial history.** Every FK cascades: `DELETE /api/Distributor/{id}` silently deletes that distributor's **Sells and BonusPayments**, and `DELETE /api/Product/{id}` deletes **every sale of that product**. Paid-out bonuses lose their audit trail. *Fix direction:* `OnDelete(Restrict)` on Sell/BonusPayment FKs (migration) + 409 on delete-with-history, or soft delete (`IsActive`).
2. **[High] Concurrent payout runs double-pay.** Two overlapping `POST /api/BonusPayment` calls both read the same `UsedForPayment == false` rows, and each commits its own payments. Nothing stops this: no rowversion, no lock and no unique constraint. *Fix direction:* a `[Timestamp] RowVersion` on `Sell` (the second commit then throws `DbUpdateConcurrencyException`, mapped to 409), or an atomic `ExecuteUpdate ... WHERE UsedForPayment = 0` claim step. This is also a natural topic for Month 3 (outbox/idempotency).
3. **[Medium] An omitted `SoldDate` becomes `0001-01-01`.** `SellCreateDTO.SoldDate` is a non-nullable `DateTimeOffset`, and Mapster overwrites the entity's `= DateTimeOffset.UtcNow` default with `default`. Such a sale never falls into a realistic payout window. Separately, clients can backdate or forward-date sales freely. *Fix direction:* make the DTO field nullable, so the server stamps `UtcNow` when it's absent, or remove it from the DTO.
4. **[Medium] Deleting a recruiter returns 500.** The self-referencing `RecomendatorID` FK has no cascade (NoAction), so deleting anyone who recruited others throws `DbUpdateException`, which falls to 500. It should be a 409 with an explanation, checked in a service (`DistributorService.DeleteAsync` override).
5. **[Medium] `RecomendatorID = 0` returns 500.** `BuildGenerationLinkerAsync` treats 0 as "no recruiter" but leaves `RecomendatorID = 0` on the entity, so the insert violates the FK. *Fix:* normalize 0 to null in `CreateAsync`.
6. **[Medium] The exception mapping is too broad and leaks details.** `InvalidOperationException → 409` also catches EF Core's internal `InvalidOperationException`s (tracking conflicts, misconfigured Includes), so real bugs surface as "409 Conflict". 500 responses put `exception.Message` into `Detail`, which discloses internals. Every handled 4xx is also logged at `Error` level. *Fix direction:* domain-specific exception types (e.g. `DomainConflictException`), a generic detail for 500, and `Warning` for 4xx.
7. **[Low] Payload and PII exposure.** There's no paging. `GET /api/Distributor` returns every distributor with **picture byte arrays** and **passport data**, and `BonusPaymentDTO` and `SellDTO` nest a full `DistributorDTO`.
8. **[Low] Weak filters and validation.** `GET /api/Sell?SoldDate=` matches the exact instant only (it should be a range). `PaymentParameters` doesn't check `FromDate ≤ Todate`, and the query key is spelled `Todate`. `Product.Price` has no `≥ 0` validation.
9. **[Low] Model hygiene.** The dead `Distributor.PassportID` (§4) is exposed in `DistributorDTO`. `[ForeignKey(nameof(DistributorID))]` on `RecomendatorID` and on `Sell.DistributorID`/`ProductID` names the wrong or the same member; it works only because the convention or fluent config wins.
10. **[Medium] Products accept invalid input** (found 2026-11-05 while writing the `.http` files). `ProductCreateDTO`
    has no `[Required]`, `[MaxLength]` or `[Range]`, so `POST`/`PUT /api/Product` accept `{"name":"","price":-3}` → 201.
    Negative prices would then flow into sale snapshots and payouts. *Fix direction:* add validation attributes matching
    the entity (`[Required, MaxLength(50)]` name; `[Range(0, …)]` price). This is a contract change, so it goes through `/design`.

Also observed: `POST /api/BonusPayment` **with no query parameters** binds both dates to `0001-01-01` and pays every
unpaid sale stamped `0001-01-01` (the #3 + #8 combination, `http/known-defects.http` request 5b).

### Fixed
_(none yet)_

## 7. Gaps vs. a "real" MLM product (input for the Month-4 "grow the domain first" plan)

There's no sale quantity or orders, no stock, no payout aggregation per distributor per period, no payout status (pending/paid), no notifications, no auth or self-service, and no reporting. See `CLAUDE-microservices.md` for how these map to future services.
