# Spendora backend tests

Read the [backend instructions](../AGENTS.md) first. These conventions guide approved work. They do not authorize a new feature, a package change or test infrastructure setup.

## Scope and structure

- Specify test cases, failure paths and prerequisites in the relevant plan before implementation. Cover new behavior and add a regression test for each fix. Replace the placeholder that asserts a constant with a meaningful check when adding the first real tests.
- Keep one `Spendora.Tests` project initially. Use xUnit v3, Moq for test doubles and FluentAssertions for assertions. Use the configured Microsoft.Testing.Platform runner.
- Mirror Domain under `Unit/Domain/` and use cases under `Unit/Application/Features/<Feature>/<UseCase>/`. Keep HTTP and database integration tests under `Integration/Api/` and `Integration/Infrastructure/`. Use `Architecture/` for dependency checks. Introduce `Common/Builders/` and `Common/Fixtures/` only for shared test setup.
- Name classes `<ClassName>Tests` and methods `MethodName_ShouldExpectedResult_WhenCondition`, for example `Archive_ShouldPreserveId_WhenCategoryIsActive`. Follow Arrange, Act, Assert. Blank lines are sufficient for clear tests. Use `[Fact]` for one scenario and `[Theory]` for the same behavior across multiple inputs.

## Unit tests

- Use real domain entities, value objects, financial calculators and preferably real validators. Test validators independently. Exercise a public behavior and assert its observable result. Use `FakeTimeProvider` for time-sensitive behavior, with explicit instants and boundary cases.
- Mock external boundaries when useful, including repositories, `IUnitOfWork`, `ICurrentUser` and external services. Verify interactions that matter to the contract, such as no write after a validation failure and one save for an ordinary successful command. Never mock `DbContext` or `DbSet`.
- Test examples for normal inputs, boundaries and failures. Cover every identified critical financial scenario, including rounding, end-of-month behavior, leap years, historical totals and duplicate generation. Derive expected amounts independently of the production calculation.

## Integration tests

- An isolated SQL Server test container is separate from application deployment. Include its prerequisites in the relevant plan.
- For HTTP contracts use `WebApplicationFactory` with `Microsoft.AspNetCore.Mvc.Testing`. For relational behavior use isolated SQL Server through `Testcontainers.MsSql`. Plan the required test references, packages, Docker-compatible environment and cleanup before adding them. Keep unit tests runnable independently of the container runtime.
- Apply real migrations to a verified disposable database. Use synthetic data, isolate parallel cases, and dispose of resources even on failure. Never target a development or production database. Avoid EF InMemory and SQLite as substitutes for SQL Server constraints, query translation or transactions.
- Verify indexes, ownership, filters, decimal precision, transaction rollback, concurrent writes and EF projections using a fresh context for persisted assertions. Test HTTP status, headers, body and resulting state. Exercise real authentication for security-sensitive checks.
- Example for the first category feature: create a root category for owner A, then try the same name under the same root for A again. Expect 409 and exactly one row. Owner B can use the same name independently. Also test the actual SQL unique index with a persistence test that reaches the database even when the handler normally checks duplicates first.

## Architecture checks

Allowed example — `Spendora.Api/ExceptionHandlers/GlobalExceptionHandler.cs` maps a known `DomainException` to the documented status and public code. A direct Domain reference is permitted for this purpose. Forbidden examples include a controller returning a Domain entity, a request binding a Domain type or a controller invoking financial calculations. Inspect type usage even when direct references match. Test an invalid rule (400) and a conflicting state (409) through HTTP.

- Use MSBuild evaluation for the initial direct-reference checks. Compare each project's evaluated `ProjectReference` items with the dependency table in the [backend instructions](../AGENTS.md). Use the project paths to identify references. Check each relevant configuration when references are conditional.
- From the API repository root, evaluate each project without running build targets. For example, to inspect the API in Debug and Release, run the following commands.

```powershell
dotnet msbuild Spendora.Api/Spendora.Api.csproj -nologo -getItem:ProjectReference -property:Configuration=Debug
dotnet msbuild Spendora.Api/Spendora.Api.csproj -nologo -getItem:ProjectReference -property:Configuration=Release
```

- Evaluate all five projects. Report the project, configuration and unexpected or missing reference. A failed evaluation is an incomplete check. Distinguish existing deviations from changes introduced by the task. Avoid unrelated project edits.
- Verify actual type usage separately. A controller can expose a domain entity through a transitive reference even when its project passes the direct-reference check. Define a failing example for each usage rule in the relevant plan. Record which rules remain unverified.
- Do not require manual reflection or build a custom architecture framework. Defer choosing a specialized library until a concrete rule needs it. Justify and obtain approval for any new dependency in the relevant plan.

## Line coverage

| Project | Initial target |
| --- | ---: |
| Spendora.Domain | 95% |
| Spendora.Application | 90% |
| Spendora.Infrastructure | 75% |
| Spendora.Api | 80% |

- Treat these as per-project goals. Do not block builds solely on the percentages. Verify that measurement works with the configured runner and includes the intended assemblies. Mark unavailable measurements explicitly. Never claim a target as a measured result.
- The reviewed baseline selects Microsoft.Testing.Platform in `global.json` and references the VSTest data collector `coverlet.collector`. Before measuring coverage, recheck compatibility and plan a supported integration such as `coverlet.MTP` if needed. Keep the runner unchanged. Follow the dependency approval rule for every new package, including time testing and integration helpers.

## Execution and reporting

- While iterating, run focused tests. For code changes run the complete suite before completion when prerequisites are available. Confirm that the intended tests were discovered. Investigate failures and distinguish pre-existing issues. Do not suppress failures by deleting, disabling or weakening tests, changing runners or excluding code from coverage.
- Report the commands and actual runner, total, passed, failed and skipped cases, verification not run and reasons, and measured line coverage by project when available. Distinguish skipped tests from suites that could not start. If a fallback was necessary, identify it and explain what remains unverified.
