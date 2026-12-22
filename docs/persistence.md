# Spendora persistence rules

Apply these rules alongside the [backend instructions](../AGENTS.md) and [product decisions](spendora-design.md) within the authorized scope.

## Entities and value objects

- Keep `BaseEntity` abstract and small. Give each entity an application-generated `Guid Id` and UTC `DateTimeOffset` audit properties `CreatedAt` and `UpdatedAt`. Derive abstract `UserOwnedEntity` from it for business entities that require a non-empty `Guid UserId`. Keep archive flags, activity flags and other lifecycle rules on the relevant concrete entities.
- Use `sealed class` for concrete entities. Protect invariants with `private set` or read-only properties and named domain operations. Prefer named static factories when they clarify creation rules, for example `Category.CreateGroup` and `Category.Create`. Only provide a private parameterless constructor for a concrete entity or a protected one for a base class when materialization requires it. Keep EF configuration outside Domain.
- Introduce `Period` in `Domain/ValueObjects` with the first period-based feature. Represent a valid calendar year and month without an ID, audit fields or mutable state. Two periods with the same year and month must compare equal. Validate every creation path, including factories. Keep a calendar day such as `SpentOn` or `DueDate` as `DateOnly`.
- Use `decimal` for amounts and `int` for the nominal `DueDay` initially. Validate the nominal day in the range 1–31. Clamp the calculated due date to the target month without changing the nominal day. Defer separate Money and DueDay types until a concrete need arises.
- Domain enforces intrinsic rules even when called outside HTTP. Use a Domain-owned `DomainException` for business rule violations without HTTP status codes. Application coordinates external checks, including ownership and references. SQL constraints protect persisted integrity. Reuse shared rule definitions where practical. Api handles error translation.
- Infrastructure maintains audit values automatically on save via `TimeProvider`. Preserve the original creation timestamp during updates. Keep the concrete tables independent when configuring shared base members. Map `Period` to a SQL Server `date` representing the first day of its month. Keep persistence conversion out of entities and HTTP DTOs.
- Test equality across independent instances, invalid years and months, December to January, leap years and restoration of the nominal due day after February. Verify persistence round trips and audit fields in integration tests.

## Repositories, queries and unit of work

- Declare persistence interfaces in `Spendora.Application/Common/Abstractions/Persistence/`. Implement them in `Spendora.Infrastructure/Persistence/`. Keep `SpendoraDbContext`, `DbSet`, EF types, deferred `IQueryable` and SQL inside Infrastructure. Application works through narrow interfaces.
- **Commands** change state. Use specific repositories such as `ICategoryRepository` for operations the use case needs. A repository can load a tracked entity for a change, check a prerequisite or stage additions. Invoke the entity's domain method to change state. Avoid generic CRUD interfaces such as `IRepository<T>` and automatic repositories per table.
- **Queries** are read-only. Add a dedicated query service such as `ICategoryQueries` when a read model or projection benefits from it. Avoid generating a repository and query service pair by default. Project directly to application DTOs with `Select` where suitable and materialize results before returning. For financial summaries, fetch inputs for the pure Domain calculations.
- Scope all user-owned reads, writes and referenced IDs to the authenticated owner. Use tracking for entities that will change and `AsNoTracking()` for read-only entity queries. Prefer `AnyAsync` for existence checks. Load navigations explicitly only when needed. Avoid lazy loading, unnecessary `Include` calls and N+1 queries. Use LINQ or parameterized SQL, never concatenate user input. Pass cancellation tokens to I/O. Avoid `Task.Run` for EF operations and keep purely in-memory work synchronous.
- **Save boundary.** Application defines a minimal `IUnitOfWork` exposing `Task<int> SaveChangesAsync(CancellationToken cancellationToken)`. Let `SpendoraDbContext` implement it directly. Resolve `IUnitOfWork` to the same scoped context used by the repositories. Do not construct a second context or a forwarding wrapper.
- For ordinary tracked writes, the command handler coordinates changes and normally calls `SaveChangesAsync` once after all changes are ready. Repositories do not save independently. Query handlers never save. For example, when copying budgets, stage the entire batch and save it once.
- **Atomicity.** When several saves or independently persisted operations must succeed together, encapsulate the transaction in Infrastructure behind a use-case-specific abstraction. For registration, include Identity user creation and category seeding in the same transaction. Verify rollback when seeding fails. A final save alone cannot undo a prior commit. Enforce SQL constraints and translate only recognized business conflicts.

## EF Core and SQL Server

- Use Code First with one scoped `SpendoraDbContext` for Identity and business data. Derive it from `IdentityDbContext<ApplicationUser, IdentityRole<Guid>, Guid>` and implement `IUnitOfWork` on that same instance. Add tables, mappings and migrations incrementally within approved feature scope.
- In `OnModelCreating`, call `base.OnModelCreating(modelBuilder)` first, then `modelBuilder.ApplyConfigurationsFromAssembly(typeof(SpendoraDbContext).Assembly)`. Use a separate parameterless `IEntityTypeConfiguration<T>` class for each business entity under `Persistence/Configurations/`. Use Fluent API and keep mapping attributes out of Domain.
- Map business tables to plural PascalCase names and columns to PascalCase. Use `Id` for primary keys and names such as `CategoryId` for foreign keys. Store application-generated GUIDs, explicit stable integer enum values, bounded strings, `decimal(18,2)` amounts, `date` calendar days and UTC `datetimeoffset` instants. Preserve the month mapping and string enum HTTP contract.
- Choose indexes for actual query patterns and enforce uniqueness in SQL Server as well as Application. Protect budgets by `(UserId, Period, CategoryId)` and fixed occurrences by `(RecurringExpenseId, Period)`. Use composite foreign keys to `(UserId, Id)` where needed to prevent cross-owner references. Restrict cascading deletes by default for financial relationships.
- Reserve category names per owner and parent across active and archived rows, including roots. Configure a unique index on `(UserId, ParentId, Name)` with `.HasFilter(null)` to include null parents. Verify the generated SQL. On a matching archived name, report a distinct 409 so the client can offer restoration. Never create a duplicate or restore automatically. Restore only on explicit request, retaining the original ID and history.
- Test these constraints on isolated SQL Server. Cover concurrent duplicates, root names, owner separation, archive conflicts, restoration with existing references and unchanged historical totals.

## Auditing, ownership and record state

### Audit fields

- Centralize audit updates for tracked business entities in `SpendoraDbContext.SaveChangesAsync`. Override the save method and ensure any overloads in use share the same audit logic, applied once per save. Apply the same rules to any synchronous save path in use. Start without interceptors, `CreatedBy` or `UpdatedBy`.
- Read `TimeProvider.GetUtcNow()` once per save. On insert, set both `CreatedAt` and `UpdatedAt` to that UTC instant. On modification, including archive and restoration, keep the original creation instant immutable and advance only `UpdatedAt`. Leave unchanged rows untouched. Never accept audit fields from clients.
- Direct SQL and set-based writes such as `ExecuteUpdate` and `ExecuteDelete` bypass the save hook. Use them only when ownership, domain rules, audit requirements and atomicity are explicitly covered and tested.

### Owner isolation

- Configure a global query filter for every mapped user-owned business entity. Reference the current owner's validated ID through the scoped context instance using `ICurrentUser`. Never capture the first user's ID in the cached EF model. Keep normal entity mappings in their configurations and apply contextual filters in `OnModelCreating` after those mappings.
- Without a valid authenticated owner, deny protected operations and expose no personal rows. Never default to unrestricted queries. Identity lookups for authentication must still work. During registration, restrict initial category inserts to the newly created user ID supplied by the registration workflow in its transaction. Do not rely on an existing login or accept an owner from the client.
- Query filters do not authorize writes. Load targets through owner-scoped queries, verify referenced IDs and prohibit ownership reassignment. Do not attach arbitrary detached objects for updates or deletes. Keep missing and foreign resources indistinguishable.
- Avoid `IgnoreQueryFilters()`. Any exceptional bypass requires a documented reason, equivalent owner restriction and isolation tests. History, duplicate checks and restoration never require disabling owner isolation.

### Lifecycle and history

- Do not use a generic `ISoftDeletable` or convert every deletion to an update. Use explicit domain methods for archiving and restoring categories, deactivating and reactivating recurring expenses, and skipping occurrences. Physically delete only when the entity's agreed rules permit it. Resolve undecided deletion semantics in the relevant feature plan.
- Use explicit per-query criteria for `IsArchived`, `IsActive` and occurrence status. Avoid global state filters. Exclude archived categories from new expense choices. Include them in name checks, restoration and historical joins, always within the same owner. Archived categories must retain their links and historical amounts.

### Verification

- Use a controlled clock to test inserts, updates, unchanged records, archive and restore. Verify the persisted UTC timestamps through each supported write path.
- Test separate scopes for two users against the same SQL Server database and EF model. Cover personal lists, direct IDs, reference checks, forged writes, history, restoration and missing identity. Verify registration creates only the new user's defaults.
- Archive a category with past expenses. Verify it disappears from the new-expense selector, its old transactions and totals remain unchanged, and another user cannot read or restore it.
