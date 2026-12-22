# Spendora authentication and authorization

Apply these rules alongside the [backend instructions](../AGENTS.md), [product decisions](spendora-design.md) and [persistence rules](persistence.md). These are targets for approved work. They do not authorize an implementation.

## Identity and application boundaries

- Use ASP.NET Core Identity for accounts, credential verification, password hashing and failed-login lockout. Keep `ApplicationUser` in `Spendora.Infrastructure/Identity/` and derive it from `IdentityUser<Guid>`. Add `DisplayName` for the planned user contract. Use email as the username. Keep Identity types out of Domain and Application contracts. Pass credentials to Identity through the account abstraction. Never log passwords or expose them in responses.
- Use application abstractions for account operations. Infrastructure implements them using Identity. Keep business ownership as a non-empty `Guid UserId`. Start with authenticated access and owner isolation. Defer business roles, granular permissions and custom permission tables.

## Current user

- Define `ICurrentUser` in `Spendora.Application/Common/Abstractions/Authentication/`. Implement `CurrentUser` in `Spendora.Api/Services/` with `IHttpContextAccessor` and register it as scoped. Keep HTTP and claims APIs in Api. Read the current request principal, never a raw bearer token. Do not retain a principal across requests.
- Validate the JWT before trusting the subject. Configure claim mapping consistently so the validated `sub` is available under its expected name. Reject missing, malformed, ambiguous or empty GUID subjects during authentication for protected access. Return 401 before invoking a protected action. Never fall back to a supplied owner ID or an empty GUID.
- Expose `bool IsAuthenticated`, `Guid? UserId` and `Guid GetRequiredUserId()`. For a valid authenticated identity, return the same ID from both accessors. With no valid identity, return false and null from the properties. Required access must stop the operation. Translate missing authentication to 401 in Api without returning HTTP types from Application.
- Controllers bind inputs and invoke handlers. Do not extract claims per action or add the acting user's ID to a request or command. Inject `ICurrentUser` into handlers that need an owner. In protected use cases, call `GetRequiredUserId()` before accessing personal data. Use the same scoped owner for EF filters. A missing owner must never broaden a query.

## Endpoint access

- Use JWT bearer authentication for protected API requests. Run authentication before authorization. Set a fallback policy requiring an authenticated user. Keep explicit policies at least as restrictive. Apply `[AllowAnonymous]` only to register, login, refresh and logout actions, plus the equivalent anonymous metadata for health. Avoid controller-wide exemptions that would also expose future actions.
- Anonymous entry to refresh or logout does not establish a user. Validate the cookie and session as required by the agreed contract. Refresh resolves its owner from the stored token. Never accept a client-selected owner. Keep public health responses free of internal details.
- Return the same generic 401 for incorrect credentials and unknown accounts. Preserve 403 for denied policies and identical 404 responses for absent and foreign resources, including referenced IDs.
- Create the Identity account and seed its default categories in one transaction. Use only the newly created account ID for seeding, even if the request has an existing principal. Roll back both on failure. Return 201 with the public user DTO and no tokens or automatic sign-in.

## Verification

- Use a fake or mock `ICurrentUser` in handler unit tests. Verify owner selection and that unauthenticated execution stops before data access. Test subject mapping independently of controller behavior.
- Integration-test the real authentication and authorization pipeline. Cover a protected action without an explicit authorization attribute, invalid subjects, the anonymous allowlist, generic login failures and cookie validation. Verify that registration returns no tokens, seeds only the new account and rolls back on failure.
- Use two users in separate request scopes. Verify isolation for lists, direct IDs, references and writes. Check that the second request cannot inherit the first user's identity and that forged owner input cannot change access.

## Session model and lifetimes

- Keep session persistence and token services in Infrastructure. Allow independent sessions per login across devices. Keep a `UserSession` with `Id`, `UserId`, `CreatedAt`, `LastRefreshedAt`, `ExpiresAt` (absolute) and nullable `RevokedAt`. Link each `RefreshToken` by `SessionId` and store its ID, unique `TokenHash`, creation and expiration instants, nullable `UsedAt` and `RevokedAt`. Use UTC and `TimeProvider`.
- Configure and validate defaults at startup. Access JWTs last 10 minutes, idle expiry is 7 days and absolute expiry is 30 days from login. As the working definition of session activity, start the idle clock at login and reset it on successful refresh. Avoid background renewals solely to keep an idle browser signed in. Explicitly confirm that definition in the session plan. The absolute deadline never moves.
- Enforce both deadlines on the server. At or after either deadline, reject the session. Limit JWT expiry, refresh expiry and cookie lifetime to the remaining applicable windows. Never trust the browser clock for enforcement.
- Issue the agreed JWT with a fresh `jti` and stable session ID in `sid`. Keep access tokens only in client memory. Do not persist the JWT. After JWT validation, verify on every protected request that the database session exists, belongs to `sub`, is active and has not expired. Reject an invalid session with 401 before the action. Do not authorize on a database failure or mistake an outage for invalid credentials. No stale positive cache may delay revocation.

## Renewal and logout

- Generate opaque 256-bit refresh tokens with a cryptographically secure random source. Persist only SHA-256 hashes and lifecycle metadata. Deliver the raw value only through the host-only `spendora_refresh` cookie. Set `HttpOnly`, `SameSite=Lax`, `Path=/api/v1/auth` and `Secure` in production and all non-development environments. Omit `Domain`. Clear using matching scope. Never expose tokens in logs or URLs.
- Renew by POST with no body. Atomically validate the cookie hash, token state and session, mark the token used, add its successor and update the idle deadline. Only one consumer may succeed. Issue the new cookie and JWT after commit. Never resurrect a session revoked during renewal. Reject invalid or expired credentials without issuing tokens.
- On reuse of a known consumed token, revoke its entire session, including its active successor, and commit revocation before returning 401. Do not roll back revocation with the failed refresh. Never revoke unrelated sessions. Unknown tokens cannot identify an owner. Periodically purge expired records in bounded batches, retaining consumed hashes while their session could still be active.
- On logout revoke the identified session and its remaining refresh credentials, clear the cookie and return 204 even for an already expired session. Never rely on cookie deletion alone. After the revocation commits, even a previously issued unexpired JWT must fail subsequent checks. Preserve other device sessions. Define handling of missing or conflicting credentials in the plan. A failed database write must not be reported as confirmed revocation.
- For browser authentication POSTs, including login, refresh and logout, require the agreed custom request header and validate the exact trusted origin before state changes. Reject missing, null or untrusted origins. Restrict credentialed CORS to explicitly trusted origins when needed. SameSite is additional protection. Agree the header name and value and allowed origins with Angular for each environment before implementation.

## Client coordination and acceptance tests

- On reload restore through refresh. Share an in-flight renewal per Angular app and coordinate across tabs sharing the cookie. Prevent stale responses after logout or account changes. Retry an eligible 401 request once at most after successful renewal in the same session. Never refresh on 403 or recursively on authentication requests. Treat network failure separately from invalid credentials.
- Test the 10-minute JWT, idle and absolute boundaries using a controlled clock, including renewal near day 30. Verify cookie attributes, CSRF header and origin rejection, no persistent client tokens, session and subject mismatches, and reload after expiry.
- With isolated SQL Server test atomic rotation, replay after rotation, concurrent refresh and logout, immediate rejection of an unexpired JWT after logout, cleanup without losing replay detection, and isolation across sessions and users. Cover concurrent tabs and retry limits in the client. Verify permission checks and existing financial data are unaffected.
