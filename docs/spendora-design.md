# Spendora MVP decisions and proposed contracts

This file preserves product intent from the workspace and API instructions. The tables describe the intended MVP. Verify actual availability in controllers, OpenAPI and tests. Entries marked **Open** require a decision when the affected work begins. Examples are acceptance criteria for discussion. They do not authorize implementing the entire MVP.

## Scope and language

Personal monthly finances for one account owner. Use Spanish (es-ES) for the UI, EUR for all amounts, English in code and Europe/Madrid for the accounting calendar. The product includes onboarding, categories, income, recurring payments, variable spending, budgets and dashboard alerts. Household sharing, imports, banking integrations, receipt OCR, multi-currency, savings goals and offline support are outside the MVP.

## Model

Business entities derive from `UserOwnedEntity`, which adds the owner’s Guid to the application-generated Id and audit fields inherited from `BaseEntity`. Infrastructure maintains UTC timestamps on save using TimeProvider and maps the foreign key to Identity. Domain has no Identity navigation. Calendar days use DateOnly.

| Entity | Additional planned fields |
| --- | --- |
| Category | Name, Kind (Fixed or Variable)?, ParentId?, IsArchived |
| Income | Period, Concept, ExpectedAmount, ReceivedAmount?, ReceivedOn? |
| RecurringExpense | CategoryId, Name, Amount, Frequency, DueDay, StartsOn, EndsOn?, IsActive |
| FixedOccurrence | RecurringExpenseId, Period, ExpectedAmount, ActualAmount?, DueDate, Status (Pending, Paid or Skipped) |
| VariableExpense | CategoryId, Period, SpentOn, Amount, Description? |
| Budget | Period, CategoryId, Amount |

- A group has no Kind or parent. Only a group may contain child categories. A leaf has a Kind and may be at the root or directly under a group. Leaves have no children. Reject self-parenting and assigning a Kind to a group with children. Archive active children before their group.
- Recurring expenses reference Fixed leaves. Variable expenses and budgets reference Variable leaves. Return 404 for absent or foreign references, then 409 for conflicting state such as the wrong Kind or an archived category.
- Category names stay reserved per owner and parent, including roots, even after archival. Use an unfiltered unique SQL Server index on (UserId, ParentId, Name). Include archived rows when checking duplicates and always retain the owner restriction.
- A creation attempt matching an active category returns 409. An archived match returns 409 with a distinct stable code so Angular can offer to restore the original category or cancel. Neither the failed creation nor cancellation changes data. Only an explicit restoration request may reactivate the same record. Recheck ownership and state, keep its ID and preserve historical links and amounts. Never infer restoration from a name alone.
- Enforce uniqueness for (UserId, Period, CategoryId) on budgets and (RecurringExpenseId, Period) on occurrences. Retain the occurrence owner. Check consistency of owners across relationships. Consider composite foreign keys to (UserId, Id), including for ParentId. Restrict deletion of referenced parents.
- Preserve the owner restriction during historical queries. Exclude archived categories from new expense choices, but keep their historical expenses, labels and totals visible to the owner. Archive of a category, deactivation of a template and skipping an occurrence are distinct actions.
- **Open** — Name normalization, restoration under an archived group, changes of Kind after use, deletion semantics by entity, retroactive corrections, historical visibility beyond category archival and the response to a repeated archive.

## Monthly rules

- Use the exact `yyyy-MM` format for periods in routes, query parameters and JSON bodies, including responses. Reject invalid months. Use an immutable `Period` value object in Domain. It represents a calendar month, compares by year and month, and has no independent identity. Only the database representation needs a day. Infrastructure persists the first of the month as a SQL Server `date`. The server chooses the current month in Europe/Madrid for an omitted period on period-scoped collections. Use `yyyy-MM-dd` for JSON calendar days. Never derive the accounting month from the client machine's timezone.
- Use decimal(18,2), invariant JSON numbers and midpoint rounding away from zero once at the end of a calculation. The backend calculates all financial totals in pure Domain services. Application supplies the inputs and maps the results to the dashboard DTO. Angular displays the returned totals.
- Support Monthly, Bimonthly, Quarterly, Semiannual and Annual. Store the nominal DueDay as an integer from 1 through 31. Clamp DueDay to the number of days in the target month. A nominal day 31 yields 28 February 2027, 29 February 2028 and 31 March. Never mutate the template day while clamping.
- Utilities can be Fixed with an actual amount different from the expected amount. Materialize missing occurrences lazily via ensure. Summary projects missing occurrences without persisting them. Prefer persisted state over the virtual equivalent. Share the same eligibility and due-date rules.
- Idempotency includes concurrent requests. For an expected uniqueness race, verify the final set and complete any missing rows. Preserve Paid and Skipped records. Never swallow unrelated database errors.
- Distinguish current cash from projected month-end balance. The workspace defines the baseline projection as expected income − expected fixed expenses − variable budget. Daily allowance is remaining variable budget divided by remaining days. Without budgets, use the spending pace for projection.
- Alert on an upcoming pending fixed payment, category spending at or above 80% of its budget and negative projected balance.
- **Open** — Define actual cash, starting balance or carry-over, unpaid and skipped items, refunds and partial receipts. Decide whether actual values replace estimates in the projection. Specify the accounting month of a late receipt or a SpentOn mismatch.
- **Open** — Define the frequency anchor, inclusive start/end boundaries and behavior when a template changes before or after a historical month is materialized. Choose input limits, negative amounts and excess precision handling.
- **Open** — Define remaining days including or excluding today, last-day behavior, zero and partial budgets, overspending, spending pace with no observations, due-date alert window and treatment of past and future months.

### Acceptance examples

| Scenario | Expected check |
| --- | --- |
| Expected income €1,900, expected fixed €750, variable budget €400 | Baseline projection €750. Vary actual payments separately to test the agreed policy. |
| Variable budget €400, spending €320, ten remaining days | 80% alert and €8 daily allowance for that day count |
| Two independently constructed periods for February 2028 | Equal by value. JSON period is `"2028-02"` and SQL date is 2028-02-01. A payment on 2028-02-29 retains its actual day. |
| 28 February 2027 at 23:30 UTC | Omitted period selects March in Madrid |
| A submits B's category Id | 404, no new record, no information about B |
| A and B use identical root names | Both succeed. A's second identical active root conflicts |
| A tries to recreate an archived root or child under the same parent | 409 with a restoration option. No insert or automatic reactivation. B receives no information about A |
| A cancels restoration | Original stays archived and no duplicate is created |
| A confirms restoration of an eligible category | Same ID, same expense and budget references, unchanged historical totals |
| Two ensure calls with one paid occurrence and missing rows | Complete unique set, payment unchanged, no duplicate conflict exposed |
| Summary before and after ensure with identical inputs | Same financial totals, zero writes by GET |
| Registration fails during seeding | No partially created user or categories |

## Planned HTTP contract

Relative to `/api/v1` except the absolute health path. Resource-level methods below do not settle item paths or payloads. Keep OpenAPI accurate for implemented endpoints. Do not generate Angular DTOs from placeholders.

| Resource | Methods | Intent |
| --- | --- | --- |
| `auth/register` | POST | Create user and seed categories atomically, 201 without tokens |
| `auth/login` | POST | Credentials to access token and cookie |
| `auth/refresh` | POST | Rotate refresh token and issue access token |
| `auth/logout` | POST | Revoke the current session immediately and clear the cookie, 204 even when expired |
| `categories` | GET, POST, PUT, DELETE | Flat list with parentId, archive and explicit restoration. Restoration contract pending |
| `incomes` | GET, POST, PUT, DELETE | Period-scoped collection |
| `recurring-expenses` | GET, POST, PUT, DELETE | Templates |
| `variable-expenses` | GET, POST, PUT, DELETE | Period-scoped collection |
| `budgets` | GET, PUT | Period-scoped budgets |
| `budgets/copy-previous` | POST | Copy to target period, 409 if already copied |
| `periods/{period}/ensure` | POST | Idempotent generation |
| `periods/{period}/summary` | GET | Read-only dashboard, 200 also for an empty period |
| `/health` | GET | Anonymous database reachability, 200 or 503, no internals |

- Use camelCase JSON, enum names as strings and numeric amounts. Empty collections are `[]`. Use `null` only for nullable fields. Expose owner and audit metadata only when the contract explicitly needs it.
- Return DTOs directly. Use 201 on creation with Location where an item route exists, 204 for successful archive or logout, 400 for invalid input, 401 for invalid authentication, 403 for denied policies, 404 for foreign or missing resources, 409 for known business conflicts and sanitized 500 for unexpected failures. The ensure duplicate race is a special success case.
- Use GET query parameters for collection months. No general paging, sorting, versioning package, response envelopes or generic repository layer in the MVP. Last-write-wins applies to ordinary edits. Atomic invariants still apply.
- **Open** — Define the restore method, route and payload, stable conflict codes and how the client identifies the archived category. Define item paths for PUT and DELETE, success bodies, paying and skipping occurrences, budget upsert semantics and partial copies. Define the summary response, including selected period, breakdown, alerts, nullability and error codes. Check the real challenge and error body on each auth action.

## Authentication plan

- Protected endpoints require authentication. The four named auth actions and health allow anonymous entry. Cookie-dependent actions validate the refresh cookie as applicable. Never trust a request owner ID.
- Registration takes email, password and displayName. Email is the username. Seed default categories in the same transaction. Return a public user DTO. The initial plan specifies a minimum of eight characters and a digit and 409 for duplicate registration. Review the policy, disclosure and abuse protections before external exposure.
- Login accepts email and password. Wrong credentials yield a generic 401. Login and refresh return accessToken, expiresAt and a user object containing id, email and displayName. Keep the access token only in memory. Refresh takes no body.
- Validate HS256 signature, issuer, audience and lifetime, with zero clock skew. Claims include sub, email, name, jti and sid. Check session ownership, expiry and revocation in the database on every protected request. Validate required configuration at startup. Map the validated subject to a Guid and reject missing or malformed subjects on protected requests.
- Apply the [session and authentication rules](authentication.md). Configurable defaults are 10 minutes for a JWT, 7 days of inactivity and 30 days absolute per session. Allow concurrent sessions. Logout immediately invalidates the current session only.
- Rotate opaque 256-bit refresh tokens atomically. Store SHA-256 hashes and lifecycle metadata. Reuse of a consumed token revokes that session. Use the host-only HttpOnly cookie `spendora_refresh` with SameSite=Lax, Secure outside Development and Path=/api/v1/auth. Coordinate renewal across tabs and restore on reload.
- Require a custom header and trusted origin validation for authentication POSTs. **Open** — Confirm the header contract, environment-specific origins, idle activity definition and logout behavior for missing or conflicting credentials in the implementation plan. Keep email workflows and external login outside this MVP.

## Decisions to close in the affected plan

The following questions are open. Record accepted answers with tests in the relevant plan before implementing the affected behavior. Do not treat illustrative API routes or examples as verified contracts.

| ID | Trigger | Evidence or decision needed |
| --- | --- | --- |
| F1 | First monetary field | Define realistic input and aggregate limits across SQL, decimal, numeric JSON and JavaScript. Test adjacent cents, maximum, overflow, excess precision and accumulated totals. |
| F2 | Registration and sessions | Confirm public duplicate-account behavior, password policy, abuse safeguards and exact initial categories. Test transactional rollback. Settle the idle reset, CSRF header, origins and concurrent tab recovery. |
| F3 | Monthly summary | Define how a direct dashboard visit gets the server-selected month, the selected period, category IDs, percentage scale, empty data and nulls. |
| F4 | Recurring payments | Define effective dates, late payments and historical behavior after editing or deactivating a template. Compare virtual and persisted January data after a February price change. Keep GET read-only. |
| F5 | Category history | Specify name equivalence, conflict codes, recovery identifier and route, archived parents and repeated archive behavior. Preserve owner scope and the original ID. |
| F6 | Budget copy | Define copy into empty, partial or already populated targets, an empty source and concurrent edits. Unique rows alone cannot prove a previous copy. Protect manual entries and test atomicity. |
| F7 | Integration and coverage | Confirm packages, runner compatibility, isolated SQL Server and prerequisites using the [testing guide](testing.md). Keep unit tests independent of Docker. |
| F8 | Large expense lists | If measurements warrant numbered pages, plan stable ordering, counts, filters, response shape and compatibility before any contract change. Totals cover the whole period. |
