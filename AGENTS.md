# Spendora API · 1.2

## Autonomy and approval

Communicate with the user in Spanish, including plans and verification reports. Use English for code, API names and technical identifiers. Use Spanish (es-ES) for user-facing messages.

Before starting or resuming, read the applicable repository work method and decision register. Inspect branch, HEAD, status, user edits, relevant code and tests. Search relevant local plan directories explicitly, including ignored files. Keep one active implementation per working directory. Preserve checkpoints and verify permission on resumption. Never infer authorization from a backup or a status.

Only the official plan template is public. Never stage, force-add, commit, publish, remove or disclose real plans or private metadata in public artifacts. Report tracked plans privately. Keep directly affected guides current within scope. Change instructions, policies and templates only on explicit request. Assess ADR impact in every plan. Author planned ADRs only during the approved implementation phase.

### Git operations

Read the applicable Git workflow before branch work or preparing a change for review. Keep reviews read-only. While implementation approval is pending, write only the plan and its directories. In authorized maintenance or implementation, ordinary fetch without pruning from the expected origin is allowed. Branch creation, switching, pull and conflict resolution need explicit permission. Permission to create a branch alone does not authorize switching to it. Commit permission alone does not authorize staging. Never commit or push directly to master or develop. Leave history rewrites to the user. Leave staging, commits, pushes, PR publication, merges and branch deletion to the user unless specifically delegated. Use task branches and PRs for integration. Propose English Conventional Commit messages and English PR titles and descriptions for completed changes. Keep plans and user reports in Spanish.

### Classify the actual change

- A review or analysis alone is read-only. Report evidence, impact and recommendations. Write a plan when a feature or its plan is requested.
- Handle requested maintenance autonomously within scope. This includes restoring behavior established by an accepted rule, contract or test, behavior-preserving refactoring, tests of existing behavior, documentation and tooling fixes.
- Always plan a new capability or extension, however small, even if listed in the MVP or called a bug. Also plan significant functional or architectural fixes and material changes to agreed behavior, financial rules, ownership, permissions, data exposure, security, public contracts or layer boundaries. If classification is uncertain, plan first.
- Every new direct dependency, including a development or test tool, must be named and justified in an approved plan. If one becomes necessary during maintenance, plan it before adding it. Restoring already declared packages during authorized work is routine.
- Commit, push, publish a PR, deploy or perform a destructive action only with explicit user permission for that action. Approval to implement grants none of these permissions.

### Plan and stop for work requiring approval

1. Inspect code, tests, contracts and constraints read-only. Before implementation approval, the only permitted project writes for planned work are the plan and its containing directories. Do not write code, tests, prototypes, patches or configuration, install packages, generate clients or migrations, change data or write to Git.
2. Locate the task by ID and scope in the available repositories. Keep one plan at its original path for the entire task, even if it later spans both repositories. If a known plan is inaccessible, request its location or access. Never create a competing copy.
3. For a new plan, copy `docs/plans/_template/plan.md` to `docs/plans/<slug>/plan.md` in the host repository. Start in the affected repository. For a new joint task use `spendora-api` when both are available. With a single checkout, use it and record missing evidence. Never create plans in the parent directory that coordinates the two repositories.
4. Record revision, evidence, scope, feasibility, alternatives, risks, affected files, steps, rollback, acceptance checks and unresolved decisions. For each new package give name, version or range, target, reason and alternative. Choose Simple, Standard or Complex by risk and explain why. Use an English kebab-case slug.
5. Set `PendingApproval`. Present the path, revision, recommendation and blockers or decisions. Request explicit implementation permission when ready. End the planning turn here.

### Implement and resume planned work

- Verify an explicit user message authorizing implementation of the presented revision and phase. The initial request, design agreement, silence or plan status alone cannot authorize implementation. Never self-approve. On resumption verify the current revision, authorization, scope and relevant changes. Ask only if evidence is missing or ambiguous.
- Record permission and scope. Resolve blockers before coding. Proceed autonomously within the approved phase. Implement only what it needs. Never scaffold speculative abstractions, services or future features from examples.
- If scope expands or a material decision changes, pause the affected work. This includes a change from one repository to two. Increment the revision in the same file, retain history, mark the new revision PendingApproval, clear its permission and present it for fresh authorization. Never transfer approval to a new revision. Editorial clarifications and progress updates keep the revision.
- During planned work, update `plan.md` as each step starts, finishes or becomes blocked. Record actual checks, results and omissions. Leave unauthorized phases pending. Finish with verified outcomes, limitations and remaining work.

### Working across repositories

Read the AGENTS.md of each affected repository you can access. Review nearby code and tests. Choose the simplest solution within scope and explain necessary departures. A standalone checkout must work without the parent or sibling. For joint work, plan both phases and rollback together. One explicit approval can cover both. Deliver the API first and verify its contract and tests before updating Angular. Respect phase boundaries. If a checkout is missing, verify what is available and identify unverified integration. Report results separately. Preserve unrelated edits.

## Start here

Read the [work method](docs/work-method.md) and [decision register](docs/decisions/README.md) before work.

Use the [plan template](docs/plans/_template/plan.md). Inspect the working tree, nearby tests and configuration. Separate implemented behavior from placeholders. Record the impact on invariants, ownership, layers, data and migrations, historical totals, HTTP schemas and Angular. Keep the diff focused.

Read the relevant guides before planning, changing or reviewing each area. Requirements apply within scope. Defaults may be adjusted with a documented reason. Examples and open decisions grant no permission to implement.

| Area | Guide |
| --- | --- |
| Branches, permissions and review | [Git workflow](docs/git-workflow.md) and [PR template](.github/pull_request_template.md) |
| Product scope, calendar, money and proposed routes | [Product decisions](docs/spendora-design.md) |
| Project responsibilities, naming, handlers and validators | [Architecture](docs/architecture.md) |
| Entities, value objects, queries, saves, EF and isolation | [Persistence](docs/persistence.md) |
| Identity, sessions, rotation and current user | [Authentication](docs/authentication.md) |
| Public models, errors, mapping and OpenAPI | [HTTP contracts](docs/http-contracts.md) |
| Startup, typed options and secrets | [Configuration](docs/configuration.md) |
| Diagnostics and trace correlation | [Logging](docs/logging.md) |
| Unit, integration, architecture and coverage checks | [Testing](docs/testing.md) |

## Layer boundaries

Keep one backend, one application database and the existing five projects. Use the following target for direct project references. Check the actual project files before changing them within an authorized task.

| Project | Target direct references within the solution |
| --- | --- |
| Spendora.Domain | None |
| Spendora.Application | Domain |
| Spendora.Infrastructure | Application and Domain when using domain types directly |
| Spendora.Api | Application and Infrastructure. Domain only for centralized translation of domain exceptions |
| Spendora.Tests | Only projects needed by its tests |

- Keep an explicit Infrastructure → Domain reference when using domain types directly. Permit the direct Api → Domain reference only for the centralized exception mapping in `GlobalExceptionHandler`. No Domain types in controllers, requests or response contracts. No business rules, entity manipulation or persistence in controllers. Check type usage as well as direct and transitive references.
- Use simplified CQRS, concrete handlers and separate HTTP request DTOs. Map explicitly to application messages. Never expose domain entities. Validate input before I/O, then verify the owner, references and conflicts. Keep financial rules in Domain and application orchestration in Application. Use one scoped EF context for Identity and business data, specific repositories for tracked writes, projections for reads and one normal save per command.
- Use scoped EF owner filters and independently enforce owner isolation on writes, references and history. Deny personal access without a valid owner. Treat missing and foreign resources alike. Apply archive and activity criteria explicitly. Keep GET free of writes and ensure generation idempotent under concurrency.
- Use ASP.NET Core Identity in Infrastructure, scoped `ICurrentUser` from validated `sub` and a database check for `sid` and `sub` on each protected request. Rotate refresh credentials atomically and revoke immediately on logout. Use a single transaction for registration and the new account’s categories.
- Keep EUR arithmetic decimal and server-side. Round calculated results once with `MidpointRounding.AwayFromZero`. Use `Period` for accounting months, `DateOnly` for days, UTC instants and `TimeProvider` for the Europe/Madrid calendar. Use `yyyy-MM` across HTTP.
- Require authentication by default. Allow anonymous entry only to register, login, refresh, logout and health. Validate the session on every protected request. Never take the acting owner from the client. Never log secrets, credentials or financial payloads.

## Verification

- Target `net10.0`. Use `global.json` for SDK resolution and the test runner, `Directory.Packages.props` for central NuGet versions and each project file for actual references. Check the effective SDK from this directory. Avoid unrelated upgrades or tooling changes. Apply the dependency approval rule to NuGet packages and local tools.
- For authorized changes, run the applicable checks from this repository root. Start with the focused test while iterating and run the complete suite for code changes when prerequisites are available.

```powershell
dotnet --version
dotnet restore spendora-api.slnx
dotnet build spendora-api.slnx --no-restore
dotnet test --no-build
dotnet run --project Spendora.Api --launch-profile http
```

- The HTTP profile in `Spendora.Api/Properties/launchSettings.json` currently uses port 5192. Confirm the listening URL. Check `/swagger/v1/swagger.json` in Development. Coordinate port changes with Angular's proxy. Do not introduce permissive CORS.

- Read and apply [the testing guide](docs/testing.md) when planning, changing or verifying backend behavior. Use xUnit v3 with Microsoft.Testing.Platform. Never treat zero selected tests as success. Do not weaken tests, change runners or hide failures. Report the actual runner, passed, failed and skipped counts and any checks not run.
- Restore local EF tools only when a local manifest exists.
- Use typed options and `ValidateOnStart()` for critical settings. Use User Secrets in development and a secure provider in production. Never reveal connection strings or sensitive settings.
- For documentation-only changes, check links and examples. For code changes add regression tests, verify affected layers and compare the final diff with scope. Report counts, advisories, remaining checks, migration impact and Angular compatibility.

### Schema changes

- When the EF context and local tool exist, generate schema changes in `Spendora.Infrastructure/Persistence/Migrations` using `--project Spendora.Infrastructure --startup-project Spendora.Api`. Inspect snapshot differences and idempotent SQL. Do not hand-edit snapshots, rewrite applied history or use EnsureCreated. Only apply migrations to an authorized target.
