# Spendora HTTP contracts and OpenAPI

Follow the [backend instructions](../AGENTS.md). Use [product decisions](spendora-design.md) for intent and the verified OpenAPI document for the implemented HTTP contract. A proposed route or placeholder does not authorize implementation.

## Requests, responses and mapping

- Define public request DTOs as `sealed record` types named `<UseCase>Request` under `Spendora.Api/Contracts/<Feature>/`. Map HTTP inputs explicitly to a separate command or query in `Spendora.Application/Features/<Feature>/<UseCase>/`. Never bind a public request body directly to a handler message. Simple route or query parameters can be mapped directly without inventing a request body.
- Keep HTTP binding and serialization in Api. Pass the application message to the handler. For example, map `CreateBudgetRequest` to `CreateBudgetCommand`, keeping the public month string separate from the validated period used for calculations. Never take the authenticated owner from the request.
- Define response DTOs as `sealed record` types. Return an Application response directly when its fields, types and meaning match the public contract. Add a dedicated Api response only for a public representation, transformation or field restriction that requires one. Never expose entities. Include internal fields such as `UserId`, `CreatedAt` and `UpdatedAt` only for an explicit consumer need.
- Map explicitly without AutoMapper or Mapster. For a simple mapping, use a constructor. Use extension methods when reuse or complexity warrants them. Keep HTTP-to-application mappings in Api. For reads, prefer database-translatable `Select` projections in Infrastructure. Apply any required non-translatable formatting after materializing the selected data.
- Return successful DTOs directly without a generic response envelope. Use `[]` for empty collections and reserve `null` for explicitly nullable values. Keep OpenAPI examples, error schemas and Angular expectations aligned with the actual JSON.

## Document each implemented operation

- Keep Swashbuckle. Serve Swagger UI only in Development. Check the generated document at `/swagger/v1/swagger.json` in Development. Keep technical descriptions in English and user-facing messages in Spanish. Use fictional examples without credentials, tokens or personal data.
- Prefer `ActionResult<T>` when a successful action returns a known DTO or collection. Use `IActionResult` for an action with no response body. Describe relevant status codes and types with `[ProducesResponseType]` where needed. Declaring a response does not implement it. Verify the actual status, content type, headers and body. Never declare a body for 204.
- Add XML comments selectively for non-obvious public behavior, parameter formats and business meanings. Explain the difference between projected and actual amounts where relevant. Skip comments that just repeat member names. When XML comments supply OpenAPI descriptions, verify that the generated document includes them.
- Describe route, query and body inputs, required fields, nullability and enum strings. Represent a period as a `yyyy-MM` string such as `2026-12`, a calendar day as `yyyy-MM-dd` and an instant as a UTC ISO 8601 string. Keep amounts numeric and IDs in their public representation.
- Describe actual error schemas per operation, including `ValidationProblemDetails` with field errors and `ProblemDetails` for other failures. Include the public `code` and `traceId` fields explicitly in relevant schemas. Verify automatic binding errors, authentication challenges and bodyless paths. Document a 401 or 403 body only when the pipeline actually supplies it.
- When JWT authentication is implemented, configure Swagger UI for bearer authorization with credential persistence disabled. Apply the bearer requirement according to the effective authorization policy, including fallback protection. Mark anonymous operations accurately and document cookie and CSRF requirements separately. Do not prefill secrets.

## Verification and Angular handoff

1. During planning, identify affected consumers and compare the proposed contract with the existing schema and behavior. Treat incompatible changes to paths, payloads, nullability, status codes, security or field semantics as requiring analysis, a plan and explicit implementation approval. Reopen approval for material deviations from an approved contract.
2. Within approved scope, add or update [HTTP integration tests](testing.md). Compare the generated OpenAPI operation and schemas with the tested responses for representative success and failure cases. Include headers and empty bodies where applicable. When documentation and runtime disagree, resolve the mismatch within scope or report it before creating client models.
3. For example, when a real period summary is authorized, check a valid month against its documented JSON schema and an invalid month such as `2026-13` against the documented 400 validation response. A temporary text response with a 200 status is insufficient evidence for a summary DTO.
4. Initially write Angular models manually from the verified contract. Distinguish required but nullable fields from optional fields. Defer type and client generators until a justified and approved change. Do not infer DTOs from placeholders or edit a sibling checkout outside the authorized scope.
5. Report which operations were verified, discrepancies, compatibility impact and checks that could not run. Do not describe a proposed schema as verified.

## Public formats

- Use plural kebab-case routes under `/api/v1`. Use `yyyy-MM` for periods in routes, query parameters and JSON requests and responses. Reject invalid months with 400. Use camelCase JSON fields, enum names as strings, numeric amounts, `yyyy-MM-dd` for calendar days and ISO 8601 UTC strings for instants. Document a period as a month string in OpenAPI, distinct from a full date.

## Errors and exceptions

- Keep successful responses direct. Avoid `ResponseBase`, `Success` flags and generic `Result<T>` wrappers. Controllers handle success. Do not add routine `try/catch` blocks to controllers or handlers. Catch only for a specific recovery and propagate request cancellation.
- Start with one `GlobalExceptionHandler` implementing `IExceptionHandler` in `Spendora.Api/ExceptionHandlers/`. Register it with `AddExceptionHandler<GlobalExceptionHandler>()` and use the existing `AddProblemDetails()`, `UseExceptionHandler()` and `UseStatusCodePages()` setup. Keep HTTP status selection in Api. Match exception types and stable rule codes, never message text.
- Reuse `FluentValidation.ValidationException` for invalid input (400). Put reusable `NotFoundException` (404) and `ConflictException` (409) in Application's `Common/Exceptions/`. Return the same 404 for absent and foreign resources. Map known `DomainException` rules to 400 for invalid input or 409 for conflicting state. Let authentication and authorization handle 401 and 403 respectively. Preserve challenge headers.
- In Infrastructure, translate only recognized database conflicts. Preserve the idempotent ensure behavior for an expected uniqueness race. Never map every `DbUpdateException` to 409. Unexpected failures produce a sanitized 500. Never expose stack traces, SQL, credentials or raw exception messages.
- Use `ProblemDetails` for API failures and `ValidationProblemDetails` for input errors. Include `status`, a Spanish `title`, a stable machine-readable `code` and `traceId`. Keep any `detail` safe and in Spanish. Example codes include `validation_error`, `category.name_already_exists` and `internal_error`. Clients must not parse human-readable text.
- Align automatic MVC 400s via `InvalidModelStateResponseFactory` with explicit format and FluentValidation failures. Use arrays of Spanish messages in `errors`, keyed by public camelCase field paths, preserving collection indices. Keep request-wide errors separate from field errors. Apply the same problem contract to otherwise empty API error responses where a body is allowed. Never overwrite an existing response.
- Apply [the logging guide](logging.md) to diagnostics and error handling. Use structured `ILogger<T>` with built-in providers. Log unexpected failures once with the same `traceId` as the API response. Exclude secrets, bodies and financial data. Verify handled exceptions.
- Document actual success and error schemas in OpenAPI. Integration-test status, content type, codes, trace IDs, validation field paths, safe messages and relevant headers. Cover binding, handler failures, indistinguishable 404s, auth challenges, empty error paths and unexpected errors as applicable.

The API may directly reference Domain for this one boundary. Handle known `DomainException` types and stable codes inside `GlobalExceptionHandler`. This exception to the reference rule does not extend to controller signatures, entity access or other API code. See [architecture checks](testing.md).
