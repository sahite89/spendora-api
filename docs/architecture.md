# Spendora API · Architecture and implementation

Follow the [project reference table](../AGENTS.md). Use these conventions for the files needed by the approved task. Check the [product decisions](spendora-design.md), [persistence guide](persistence.md) and [HTTP contracts](http-contracts.md) when applicable.

With the first features, plan architecture checks in Spendora.Tests. Use MSBuild to verify direct project references. Check actual type usage separately, including forbidden dependencies accessible transitively. Defer specialized tooling until a concrete rule justifies it. Manual reflection is not required.

## Responsibilities

- **Domain** uses the BCL only. Model meaningful behavior in entities. Protect invariants during creation and state changes with restricted setters such as `private set` and explicit operations such as `MarkAsPaid`. Keep simple data simple. Use Guid owner IDs. Keep repositories, EF, Identity, JSON and HTTP outside entities.
- **Domain services** own pure rules for cash balance, monthly projections, daily allowance and recurrence dates. Accept explicit data and dates. Return domain values. Keep these functions independent of I/O, clocks, DI and application DTOs. Test them directly with concrete examples.
- Keep the initial model free of domain events. Require a demonstrated business need and a reviewed plan before introducing advanced DDD patterns or more base types.
- **Application** coordinates one use case per handler. Resolve the current user, obtain inputs through narrow interfaces, invoke entity operations or domain services, coordinate persistence and map results. Keep financial formulas and entity transitions in Domain.
- **Infrastructure** implements persistence, transaction mechanics, SQL Server configuration, Identity and token services. Keep ApplicationUser and SpendoraDbContext here. Keep EF types and IQueryable out of Application contracts. Avoid repositories that only forward DbSet calls. Keep financial decisions out of queries and repositories.
- **Api** owns HTTP, authentication schemes, authorization, error mapping, OpenAPI and dependency composition. Implement ICurrentUser here from the validated subject. Keep controllers thin with one use case per action, no DbContext, business logic or routine try/catch. Keep Program small.

## File and folder organization

Use these paths when a task requires them. Create a folder only when adding a necessary file. Never scaffold the entire layout, empty types, placeholder interfaces or speculative abstractions. Check the nearest similar use case and its tests first. In hand-written C#, use one primary public type per file and name the file after the type.

- **Domain** groups entities in `Entities`, enums in `Enums`, pure services in `Services`, value objects in `ValueObjects` and domain exceptions in `Exceptions`. Introduce a value object only when it protects a concrete invariant or expresses meaningful behavior.
- **Application** groups work by feature and then by use case in `Features/<Feature>/<UseCase>/`. Keep the command or query, handler, use-case validator, response DTO and application mapping together when needed. For example, `Features/Categories/CreateCategory/` contains the files specific to creating a category. Avoid separate project-wide folders for handlers, validators or DTOs.
- Keep a DTO local to its use case by default. Move it to `Features/<Feature>/Shared/` only when multiple use cases in that feature share the contract and the same reasons to change. Matching properties alone do not justify sharing.
- Put interfaces for external dependencies in `Spendora.Application/Common/Abstractions/`. Group them under `Authentication`, `Persistence` or `Services` as needed. Put shared typed application exceptions in `Common/Exceptions/`. Keep feature-specific code near its consumers. Avoid generic catch-all folders.
- **Infrastructure** uses `Persistence/` for the DbContext, with `Configurations`, `Repositories`, `Queries`, `Migrations`, `Seeding` and `Converters` as needed. Keep user and credential management in `Identity/`, token concerns in `Authentication/` and infrastructure-specific settings in `Options/`.
- **Composition** belongs in each layer that registers services. Use `DependencyInjection.cs` in Application and Infrastructure for their own registrations. Keep Domain free of DI. Use `Api/Extensions/` for API registration and middleware extensions. Keep `Program.cs` focused on composing the host. Organize HTTP concerns under `Controllers`, `ExceptionHandlers`, `Filters` and `Services` as needed.
- **Tests** stay in one `Spendora.Tests` project. Mirror the code under `Unit/Domain/` and `Unit/Application/Features/<Feature>/<UseCase>/`. Keep endpoint and persistence tests in `Integration/Api/` and `Integration/Infrastructure/`, and dependency checks in `Architecture/`. Use `Common/Fixtures/` and `Common/Builders/` only for reusable test support.

## Commands, queries and handlers

- Use simplified CQRS within Application and one shared database. Commands express intent to change state. Queries return data without writes. For example, `GetPeriodSummaryQuery` can project missing occurrences in memory. Only `EnsurePeriodCommand` materializes them for the period. Both use the same Domain recurrence rules.
- Define commands and queries as `sealed record` types and handlers as concrete `sealed class` types. Use one handler per use case. Invoke it directly without MediatR. Start without generic handler interfaces. Add a dedicated handler interface only for a concrete abstraction need.
- Name each type after the business action. Use `<UseCase>Command` or `<UseCase>Query`, `<UseCase>Handler`, `<UseCase>Validator` and `<UseCase>Response` when needed. Use `<Resource>Response` for a shared DTO and `<ClassName>Tests` for a test class. Prefer `ArchiveCategoryCommand` when the operation archives a category.
- Use `HandleAsync` and propagate the caller's `CancellationToken` through all I/O. Queries return a DTO or collection of DTOs. Commands may return a useful DTO via `Task<TResponse>` or just `Task` for no content. Keep HTTP status codes in Api and never return domain entities to the client.
- Avoid handler-to-handler calls. Extract common calculations into Domain services and shared application operations into focused collaborators. Inject a handler's own dependencies through its constructor.
- Register each concrete handler explicitly with `AddScoped` in Application's DI registration, for example `services.AddScoped<GetPeriodSummaryHandler>();`. Group registrations by feature as the list grows.
- In Api, inject an action-specific handler through an explicit `[FromServices]` action parameter. Use constructor injection for dependencies shared by several actions. Keep MVC binding attributes inside Api. Do not resolve handlers manually from `IServiceProvider`.

## Validation

- Api checks HTTP input formats and binding, including malformed JSON, dates and period strings. Keep the built-in `[ApiController]` binding checks. Do not enable automatic MVC validation through FluentValidation or repeat use-case rules on request DTOs.
- In Application, use FluentValidation for commands and queries with input rules. Place a `sealed` validator derived from `AbstractValidator<T>` next to its handler. Skip empty validators. Use Spanish messages and apply `CascadeMode.Stop` to an individual rule chain when later checks depend on earlier ones.
- Register each validator explicitly in Application's `DependencyInjection.cs`, for example `services.AddScoped<IValidator<CreateCategoryCommand>, CreateCategoryValidator>();`. Avoid assembly scanning and generic validation decorators for now.
- Inject `IValidator<T>` through the handler constructor. When a validator exists, make `await validator.ValidateAndThrowAsync(command, cancellationToken);` the first operation in the handler, using the query instead for reads. Validate before any I/O or side effects.
- Keep validators deterministic and independent of databases and external services. After input validation, the handler checks existence, ownership, references and conflicts through Application abstractions. Preserve 404 for missing or foreign resources and 409 for recognized state conflicts.
- Define shared business limits once in Domain. Reuse them in validators and EF Core configuration where applicable. Enforce invariants in Domain independently of validation and keep Domain free of FluentValidation.
- Api centrally translates `FluentValidation.ValidationException` to HTTP 400 with `ValidationProblemDetails`. Use the same error contract and Spanish messages for binding and format failures. Keep HTTP responses out of handlers.
- Unit-test validators independently with valid and invalid inputs, including boundary values, nulls and whitespace where applicable. Verify that invalid input stops the handler before external calls or writes. Cover both HTTP binding errors and use-case validation failures in API tests.

## Implementation conventions

- Place direct dependencies where used. EF design-time tooling in the startup project does not authorize accessing persistence from controllers. Keep package versions out of centrally managed PackageReference entries.
- Use file-scoped namespaces, nullable types and sealed controllers for new work. Avoid generic wrappers.
- Apply only relevant steps. A new read endpoint can reuse an existing model. A calculation fix usually needs no controller, migration or package.
