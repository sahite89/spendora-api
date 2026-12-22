# Spendora configuration and secrets

Apply these conventions alongside the [backend instructions](../AGENTS.md). Add only the configuration required for an authorized change. Examples describe planned settings and grant no permission to initialize secrets, change files or enable a feature.

## Sources and environments

- Put shared, non-sensitive defaults in `appsettings.json`. Use `appsettings.{Environment}.json` for non-sensitive overrides when needed. Create neither empty files nor speculative sections for future features.
- Use ASP.NET Core User Secrets for local development. Check whether `Spendora.Api` already has a `UserSecretsId` before initialization. When initialization is in the approved scope and the ID is missing, run `dotnet user-secrets init --project Spendora.Api` from the backend repository root. Preserve an existing ID. The ID is project metadata. Secret values stay outside the repository.
- Use a secure secret provider for the deployment environment in production. Never depend on developer profiles, production credentials in local files or a hardcoded fallback. Keep signing keys and real connection strings out of Git, including development settings, launch profiles, fixtures and documentation.
- Never reveal secret values in tool output, logs, chat, error messages, plans or examples. Avoid listing secrets or dumping configuration. Verify presence and validity without printing values. If a required secret is missing, report its key, environment and safe setup location. Do not ask for its value in chat.
- Use isolated test settings with synthetic credentials and disposable resources. Tests must never fall back to developer or production databases, accounts or keys.

## Binding and validation

- Keep `IConfiguration` primarily at composition and registration boundaries. Bind one typed options class per responsibility. Put infrastructure-specific options under `Spendora.Infrastructure/Options/` and HTTP-specific options under `Spendora.Api/Options/` as needed. Keep configuration libraries and provider access out of Domain.
- Inject `IOptions<T>` for stable settings. Use `IOptionsSnapshot<T>` only for justified scoped snapshots and `IOptionsMonitor<T>` only where live changes are necessary and safe. Explain the required lifetime and reload behavior in the plan.
- Bind and validate critical options at startup with `ValidateOnStart()`. Keep straightforward checks close to registration. Use `IValidateOptions<T>` for complex or cross-property rules. Report the key and failed constraint without exposing its value. Never silently substitute unsafe defaults or disable validation.
- For [authentication](authentication.md), validate issuer, audience, required signing key and its suitability for the configured algorithm, positive durations and consistent session limits. Validate only settings needed by implemented features. Keep the agreed session defaults in sync with the authentication contract.

## Documentation and verification

- For each new setting document its exact key, purpose, units, required environments, safe default if any, source, constraints and restart or reload behavior. For secrets document the key and provisioning method only. Example planned secret names are `ConnectionStrings:DefaultConnection` and `Jwt:SigningKey`.
- Test valid startup and rejection of missing, malformed and inconsistent critical settings with isolated configuration. Verify environment overrides, redacted failure messages and test isolation. Report what was actually checked. Never claim that a setting is active just because this guide describes it.
