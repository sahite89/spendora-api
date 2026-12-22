# Spendora logging and diagnostics

Apply these rules alongside the [backend instructions](../AGENTS.md) for approved work. They describe the target behavior and do not authorize any code or package changes.

## Where and how to log

- Use `ILogger<T>` with the built-in .NET providers initially. Defer Serilog until a concrete destination or operational need justifies it. Configure thresholds per environment and category. Keep application code free of `Console.WriteLine`.
- Use stable English message templates with named structured fields. Avoid interpolation, concatenation and object dumps. Keep public error messages in Spanish. Example for an unexpected API failure, where both fields are safe and the trace ID is shared with the response:

```csharp
logger.LogError("Unexpected API failure {ErrorCode}. Trace {TraceId}", errorCode, traceId);
```

- Keep Domain independent of logging. Inject a logger in Application only for a meaningful event. Infrastructure owns technical diagnostics. Api owns HTTP error handling. Avoid automatic handler entry and exit logs and routine success logs for financial operations.

## Event selection

| Level | Use |
| --- | --- |
| Trace | Exceptional, narrowly scoped technical investigation |
| Debug | Development diagnostics |
| Information | Operational milestones such as startup or completed registration |
| Warning | Recoverable anomalies, suspicious login patterns or confirmed refresh-token reuse |
| Error | An unexpected operation failure, such as a database failure |
| Critical | A failure that prevents safe operation, such as missing essential configuration at startup |

- Ordinary validation failures and expected business conflicts need no application log by default. Keep significant security events distinguishable through safe event codes and outcomes. A failed operation must not be reported as a successful security action.

## Privacy and correlation

- Exclude passwords, tokens, cookies, authorization headers, connection strings, keys, email addresses, balances, amounts, financial descriptions and complete request or response bodies. Include entity or user IDs only when justified. Apply these restrictions to scopes, exception details, framework diagnostics and all environments. Avoid logging unreviewed exception text or raw payloads.
- Resolve a single trace identifier for a failed request. Reuse its exact value in the structured log field and the `traceId` extension of `ProblemDetails` or `ValidationProblemDetails`. Never mix distinct request and activity identifiers for the same reference. A trace ID is for diagnosis only. Keep the stable error code separate.
- Centralize unexpected exception logging in the API exception handler. Record one application error per unexpected failure. Avoid duplicate catch-log-rethrow paths and duplicate middleware diagnostics. Verify .NET 10 behavior for handled exceptions. Preserve useful sanitized technical context on the server without exposing internal details to the client.

## Verification

- In the relevant implementation tests, simulate an unexpected failure using synthetic data. Capture the application log and HTTP response. Assert a single error event and an identical nonempty trace value. Check that sensitive test values are absent from log fields, scopes, rendered output and error bodies.
- Verify ordinary validation errors do not emit application errors. Check a security event records a safe warning without credentials. Verify the Angular error view still works when the response has no trace ID or body.
