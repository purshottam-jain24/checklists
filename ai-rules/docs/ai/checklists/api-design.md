> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Universal API Design Checklist

A comprehensive, protocol-agnostic checklist for designing, reviewing, and auditing APIs. Covers REST, GraphQL, and server actions (Next.js / Remix / SvelteKit style).

## How to Use

1. **Manual review** -- Walk through each section before merging any PR that introduces or modifies an API endpoint.
2. **Local LLM review** -- Copy the relevant sections (or the full file) into a prompt alongside your diff. See *Appendix C* for a ready-made prompt template.
3. **CI gate** -- Reference specific checkpoint IDs in your PR template so reviewers confirm each one.

---

## 1. Naming Conventions

- [ ] 1.01 -- Resource names use **plural nouns** (`/users`, `/orders`, not `/user`, `/order`).
- [ ] 1.02 -- URLs use **kebab-case** for multi-word segments (`/order-items`, not `/orderItems`).
- [ ] 1.03 -- JSON field names use a single consistent casing convention (camelCase recommended for JS/TS ecosystems).
- [ ] 1.04 -- No verbs in REST URLs (`POST /users`, not `POST /createUser`).
- [ ] 1.05 -- Nested resources expressed via path hierarchy (`/users/:id/orders`).
- [ ] 1.06 -- Collection endpoints and singleton endpoints are clearly distinguished.
- [ ] 1.07 -- Query parameter names use camelCase or snake_case consistently across the entire API.
- [ ] 1.08 -- Boolean query params use positive names (`active=true`, not `notDisabled=true`).
- [ ] 1.09 -- Abbreviations are avoided or used consistently (`id` not `identifier` in one place and `id` in another).
- [ ] 1.10 -- A versioning prefix is present when required (`/v1/users`).
- [ ] 1.11 -- Action-oriented sub-resources use a verb only when unavoidable and are documented (`/orders/:id/cancel`).
- [ ] 1.12 -- File extensions are never part of the URL (use `Accept` header instead).
- [ ] 1.13 -- Trailing slashes are handled consistently (either always stripped or always required).
- [ ] 1.14 -- URL depth does not exceed three levels of nesting.
- [ ] 1.15 -- Enum values in URLs and payloads use a consistent casing convention.
- [ ] 1.16 -- Acronyms in names follow the project casing rule (e.g., `htmlParser` not `HTMLParser` if camelCase).

---

## 2. HTTP Methods

- [ ] 2.01 -- `GET` is used exclusively for read operations with no side effects.
- [ ] 2.02 -- `POST` is used for creating new resources.
- [ ] 2.03 -- `PUT` replaces an entire resource representation.
- [ ] 2.04 -- `PATCH` applies a partial update to a resource.
- [ ] 2.05 -- `DELETE` removes a resource.
- [ ] 2.06 -- `GET` and `HEAD` requests are **safe** (no server-side state change).
- [ ] 2.07 -- `PUT` and `DELETE` are **idempotent** (repeated calls produce the same result).
- [ ] 2.08 -- `POST` endpoints that must be idempotent use an idempotency key header.
- [ ] 2.09 -- `OPTIONS` is supported for CORS preflight where needed.
- [ ] 2.10 -- `HEAD` is supported on endpoints where clients need metadata without a body.
- [ ] 2.11 -- Bulk operations use `POST` with a collection payload, not repeated single calls.
- [ ] 2.12 -- Long-running operations return `202 Accepted` with a status polling URL.
- [ ] 2.13 -- No endpoint uses `GET` with a request body.
- [ ] 2.14 -- Method override headers (`X-HTTP-Method-Override`) are only used when the client cannot send the real method.
- [ ] 2.15 -- `PATCH` uses a well-defined patch format (JSON Merge Patch or JSON Patch).
- [ ] 2.16 -- Conditional requests (`If-Match`, `If-None-Match`) are supported for write operations to prevent lost updates.

---

## 3. Status Codes

- [ ] 3.01 -- `200 OK` for successful `GET`, `PUT`, `PATCH` that returns a body.
- [ ] 3.02 -- `201 Created` for successful `POST` that creates a resource, with a `Location` header.
- [ ] 3.03 -- `204 No Content` for successful `DELETE` or operations with no response body.
- [ ] 3.04 -- `400 Bad Request` for malformed syntax or missing required fields.
- [ ] 3.05 -- `401 Unauthorized` when authentication is missing or invalid.
- [ ] 3.06 -- `403 Forbidden` when authenticated but lacking permission.
- [ ] 3.07 -- `404 Not Found` when the resource does not exist.
- [ ] 3.08 -- `409 Conflict` for state conflicts (e.g., duplicate creation, version mismatch).
- [ ] 3.09 -- `422 Unprocessable Entity` for semantically invalid input that is syntactically correct.
- [ ] 3.10 -- `429 Too Many Requests` when rate limit is exceeded, with `Retry-After` header.
- [ ] 3.11 -- `500 Internal Server Error` for unexpected server failures.
- [ ] 3.12 -- `502 Bad Gateway` / `503 Service Unavailable` / `504 Gateway Timeout` used correctly for upstream failures.
- [ ] 3.13 -- `304 Not Modified` returned for conditional `GET` requests with valid `ETag` or `Last-Modified`.
- [ ] 3.14 -- `405 Method Not Allowed` returned when the HTTP method is not supported on the endpoint.
- [ ] 3.15 -- `406 Not Acceptable` returned when the server cannot produce a response matching `Accept` headers.
- [ ] 3.16 -- `415 Unsupported Media Type` returned when the `Content-Type` is not supported.
- [ ] 3.17 -- `301` / `308` used for permanent redirects; `302` / `307` for temporary.
- [ ] 3.18 -- Status codes are never misused (e.g., returning `200` with an error body).
- [ ] 3.19 -- `202 Accepted` is used for async operations that will complete later.
- [ ] 3.20 -- Error responses always include a structured body (see Appendix B).

---

## 4. Request Design

- [ ] 4.01 -- `Content-Type` header is validated on every request that has a body.
- [ ] 4.02 -- Request body follows a documented JSON schema.
- [ ] 4.03 -- Required fields are clearly distinguished from optional fields in the schema.
- [ ] 4.04 -- Path parameters are used for resource identifiers (`/users/:id`).
- [ ] 4.05 -- Query parameters are used for filtering, sorting, and pagination.
- [ ] 4.06 -- Large payloads support compression (`Content-Encoding: gzip`).
- [ ] 4.07 -- File uploads use `multipart/form-data` with size limits enforced.
- [ ] 4.08 -- Request body size limits are enforced and documented.
- [ ] 4.09 -- Date/time fields use ISO 8601 format with timezone (`2025-01-15T10:30:00Z`).
- [ ] 4.10 -- Unknown/extra fields in the request body are either rejected or silently ignored (documented which).
- [ ] 4.11 -- Sensitive data (passwords, tokens) is never sent as a query parameter.
- [ ] 4.12 -- Array parameters in query strings use a documented convention (`?ids=1,2,3` or `?ids[]=1&ids[]=2`).
- [ ] 4.13 -- Idempotency keys are accepted via a standard header (`Idempotency-Key`).
- [ ] 4.14 -- Batch/bulk endpoints have a maximum items-per-request limit.
- [ ] 4.15 -- Enum values in request bodies are validated against the allowed set.
- [ ] 4.16 -- Numeric fields specify minimum and maximum values.
- [ ] 4.17 -- String fields specify maximum length.
- [ ] 4.18 -- Nested object depth is limited.
- [ ] 4.19 -- Request IDs / correlation IDs are accepted or generated for tracing.
- [ ] 4.20 -- `Accept` header is respected and defaults to `application/json` when absent.

---

## 5. Response Design

- [ ] 5.01 -- All responses use a consistent envelope structure (e.g., `{ data, meta, errors }`).
- [ ] 5.02 -- Success responses include the resource representation in `data`.
- [ ] 5.03 -- Error responses use a standard format with `code`, `message`, and `details` (see Appendix B).
- [ ] 5.04 -- Pagination metadata is included for collection responses (`total`, `page`, `pageSize`, `next`, `prev`).
- [ ] 5.05 -- Null fields are included explicitly rather than omitted, unless the project convention is documented.
- [ ] 5.06 -- Empty collections return `[]`, not `null` or `404`.
- [ ] 5.07 -- Timestamps in responses use ISO 8601 with timezone.
- [ ] 5.08 -- Monetary values include the currency code.
- [ ] 5.09 -- Resource responses include a `self` link or the resource ID.
- [ ] 5.10 -- HATEOAS links are included where navigation between resources is needed (optional but recommended).
- [ ] 5.11 -- Response does not leak internal implementation details (stack traces, SQL, internal IDs).
- [ ] 5.12 -- Sensitive fields are redacted or excluded (e.g., password hashes never returned).
- [ ] 5.13 -- `Content-Type` response header is always set.
- [ ] 5.14 -- Large responses support field selection (`?fields=id,name,email`).
- [ ] 5.15 -- Nested resources can be expanded on demand (`?expand=author,comments`).
- [ ] 5.16 -- Response headers include cache directives (`Cache-Control`, `ETag`, `Last-Modified`).
- [ ] 5.17 -- Created resources return the full resource representation (not just the ID).
- [ ] 5.18 -- Deleted resources return `204` with no body or `200` with the deleted resource.
- [ ] 5.19 -- Enum values in responses match the documented set exactly.
- [ ] 5.20 -- Binary responses set the correct `Content-Type` and `Content-Disposition`.

---

## 6. Pagination

- [ ] 6.01 -- Pagination strategy is documented (cursor-based or offset-based).
- [ ] 6.02 -- Cursor-based pagination is used for large or frequently-changing datasets.
- [ ] 6.03 -- Offset-based pagination is used only for small, stable datasets.
- [ ] 6.04 -- A default page size is defined and documented.
- [ ] 6.05 -- A maximum page size is enforced to prevent abuse.
- [ ] 6.06 -- `next` and `prev` links (or cursors) are included in the response.
- [ ] 6.07 -- Total count is included when the query cost is acceptable, omitted with a flag otherwise.
- [ ] 6.08 -- Page size can be controlled by the client via query parameter (`?pageSize=20`).
- [ ] 6.09 -- First and last page edge cases are handled (no `prev` on first, no `next` on last).
- [ ] 6.10 -- Cursor values are opaque to the client (base64-encoded or similar).
- [ ] 6.11 -- Requesting a page beyond the last returns an empty collection, not an error.
- [ ] 6.12 -- Pagination parameters are validated (positive integers, within limits).
- [ ] 6.13 -- Sorting is stable across pages (tie-breaking on a unique field like `id`).
- [ ] 6.14 -- Cursor-based pagination handles deleted items gracefully.
- [ ] 6.15 -- Response includes `hasMore` or equivalent boolean.

---

## 7. Filtering & Sorting

- [ ] 7.01 -- Filterable fields are documented per endpoint.
- [ ] 7.02 -- Filter parameters use a consistent naming convention (`?status=active`, `?createdAfter=...`).
- [ ] 7.03 -- Multiple filters combine with AND logic by default.
- [ ] 7.04 -- Range filters are supported where appropriate (`?minPrice=10&maxPrice=100`).
- [ ] 7.05 -- Sort field and direction are specified via query parameter (`?sort=createdAt&order=desc`).
- [ ] 7.06 -- A default sort is applied when no sort parameter is provided.
- [ ] 7.07 -- Multi-field sorting is supported (`?sort=status,-createdAt`).
- [ ] 7.08 -- Sorting on non-indexed or computed fields is either blocked or documented as slow.
- [ ] 7.09 -- Search/full-text query uses a dedicated parameter (`?q=search+term`).
- [ ] 7.10 -- Filter values are validated against the field type.
- [ ] 7.11 -- Unknown filter parameters return a `400` error, not silently ignored.
- [ ] 7.12 -- Enum filters validate against allowed values.
- [ ] 7.13 -- Date range filters validate that start is before end.
- [ ] 7.14 -- Null/empty filter handling is documented (`?status=` vs `?status=null`).
- [ ] 7.15 -- Filter operators are supported where needed (`?age[gte]=18&age[lt]=65` or similar).
- [ ] 7.16 -- Searchable fields are documented and indexed.

---

## 8. Validation

- [ ] 8.01 -- Server-side validation runs on **every** endpoint, regardless of client-side validation.
- [ ] 8.02 -- Type validation is performed (string, number, boolean, array, object).
- [ ] 8.03 -- Format validation is performed (email, URL, UUID, phone, date).
- [ ] 8.04 -- Range validation is performed (min/max for numbers, minLength/maxLength for strings).
- [ ] 8.05 -- Required field validation is performed.
- [ ] 8.06 -- Enum validation restricts values to the allowed set.
- [ ] 8.07 -- Custom business rule validation is applied (e.g., end date after start date).
- [ ] 8.08 -- Validation errors return per-field error messages.
- [ ] 8.09 -- Validation errors include the field path for nested objects (`address.zipCode`).
- [ ] 8.10 -- All validation errors are returned at once, not one at a time.
- [ ] 8.11 -- Validation uses a schema library (Zod, Joi, Yup, JSON Schema, etc.).
- [ ] 8.12 -- Input is sanitized to prevent injection (SQL, NoSQL, XSS, command injection).
- [ ] 8.13 -- File upload validation checks MIME type, size, and extension.
- [ ] 8.14 -- Array fields have minimum and maximum length constraints.
- [ ] 8.15 -- Regex patterns used for validation are documented and tested for ReDoS.
- [ ] 8.16 -- Deeply nested input is rejected beyond a configured depth.
- [ ] 8.17 -- Unicode and special characters are handled correctly.
- [ ] 8.18 -- Validation error responses use `400` or `422` consistently (one or the other, documented).
- [ ] 8.19 -- Partial update (PATCH) validation only validates provided fields.
- [ ] 8.20 -- Cross-field validation rules are documented and enforced.

---

## 9. Authentication

- [ ] 9.01 -- Authentication mechanism is documented (Bearer token, API key, cookie, OAuth2).
- [ ] 9.02 -- Bearer tokens are sent in the `Authorization` header.
- [ ] 9.03 -- API keys are sent in a dedicated header (`X-API-Key`), never in the URL.
- [ ] 9.04 -- OAuth2 flows are implemented correctly (authorization code, client credentials, etc.).
- [ ] 9.05 -- Cookie-based auth sets `HttpOnly`, `Secure`, `SameSite` attributes.
- [ ] 9.06 -- Authentication failure returns `401` with a clear error message.
- [ ] 9.07 -- Token refresh endpoint is provided for short-lived tokens.
- [ ] 9.08 -- Refresh tokens are rotated on use (one-time use).
- [ ] 9.09 -- Token expiration is enforced server-side.
- [ ] 9.10 -- Revoked tokens are rejected immediately, not just on expiry.
- [ ] 9.11 -- Authentication is checked before authorization.
- [ ] 9.12 -- Public endpoints are explicitly documented as unauthenticated.
- [ ] 9.13 -- Service-to-service auth uses dedicated credentials, not user tokens.
- [ ] 9.14 -- Authentication errors do not reveal whether a user exists.
- [ ] 9.15 -- Multi-factor authentication is supported where required.
- [ ] 9.16 -- Session management includes idle timeout and absolute timeout.
- [ ] 9.17 -- CSRF protection is implemented for cookie-based auth.
- [ ] 9.18 -- API key scopes are granular (read-only, read-write, admin).
- [ ] 9.19 -- Token payload does not contain sensitive data (or is encrypted if it must).
- [ ] 9.20 -- Auth credentials are never logged.

---

## 10. Rate Limiting

- [ ] 10.01 -- Per-user rate limits are enforced.
- [ ] 10.02 -- Per-IP rate limits are enforced for unauthenticated endpoints.
- [ ] 10.03 -- Rate limit response headers are included: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.
- [ ] 10.04 -- `429 Too Many Requests` is returned when the limit is exceeded.
- [ ] 10.05 -- `Retry-After` header is included in `429` responses.
- [ ] 10.06 -- Different rate limits are applied per endpoint or endpoint group.
- [ ] 10.07 -- Different rate limits are applied per tier/plan (free, pro, enterprise).
- [ ] 10.08 -- Rate limiting uses a sliding window or token bucket algorithm, not simple fixed windows.
- [ ] 10.09 -- Burst allowance is configured for bursty traffic patterns.
- [ ] 10.10 -- Rate limiting is applied at the gateway/middleware level, not in each handler.
- [ ] 10.11 -- Rate limit configuration is externalized (not hardcoded).
- [ ] 10.12 -- Write endpoints have stricter rate limits than read endpoints.
- [ ] 10.13 -- Login/auth endpoints have aggressive rate limits to prevent brute force.
- [ ] 10.14 -- Webhook delivery endpoints have rate limits to prevent abuse.
- [ ] 10.15 -- Rate limit state is shared across server instances (Redis or equivalent).
- [ ] 10.16 -- Rate limit bypass is available for internal/trusted services.

---

## 11. Versioning

- [ ] 11.01 -- A versioning strategy is chosen and documented.
- [ ] 11.02 -- URL path versioning (`/v1/`) is used for major breaking changes.
- [ ] 11.03 -- Header versioning (`Accept: application/vnd.api+json;version=1`) is supported if URL versioning is not used.
- [ ] 11.04 -- Query parameter versioning (`?version=1`) is avoided in favor of path or header.
- [ ] 11.05 -- Non-breaking changes (adding fields, new endpoints) do not require a version bump.
- [ ] 11.06 -- Breaking changes (removing fields, changing types, renaming) require a version bump.
- [ ] 11.07 -- Deprecated endpoints return a `Sunset` header with a removal date.
- [ ] 11.08 -- Deprecated endpoints return a `Deprecation` header.
- [ ] 11.09 -- Deprecation notices are included in the response body or a `Link` header to the migration guide.
- [ ] 11.10 -- Old versions are maintained for a documented minimum period.
- [ ] 11.11 -- A migration guide exists for each version transition.
- [ ] 11.12 -- Version lifecycle (active, deprecated, sunset) is documented.
- [ ] 11.13 -- Default version behavior is documented (latest vs specific version when unspecified).
- [ ] 11.14 -- All active versions are covered by automated tests.
- [ ] 11.15 -- Changelog is maintained per version with dates.

---

## 12. Documentation

- [ ] 12.01 -- An OpenAPI (Swagger) specification exists and is kept in sync with the implementation.
- [ ] 12.02 -- Every endpoint has a summary and description.
- [ ] 12.03 -- Every parameter is described with type, format, required/optional, and example.
- [ ] 12.04 -- Example requests are provided for every endpoint.
- [ ] 12.05 -- Example responses are provided for every status code an endpoint can return.
- [ ] 12.06 -- Authentication requirements are documented per endpoint.
- [ ] 12.07 -- Rate limiting details are documented per endpoint or globally.
- [ ] 12.08 -- Error codes are documented in a central reference.
- [ ] 12.09 -- A getting-started guide exists for new consumers.
- [ ] 12.10 -- A changelog documents all changes with dates.
- [ ] 12.11 -- SDK or client library examples are provided where applicable.
- [ ] 12.12 -- Webhooks are documented with payload examples and delivery guarantees.
- [ ] 12.13 -- Environment-specific base URLs are documented (staging, production).
- [ ] 12.14 -- Documentation is versioned alongside the API.
- [ ] 12.15 -- Interactive API explorer (Swagger UI, GraphiQL) is available.
- [ ] 12.16 -- Response schema includes field descriptions, not just types.
- [ ] 12.17 -- Deprecation notices are visible in the documentation.
- [ ] 12.18 -- Common workflows are documented with step-by-step examples.

---

## 13. GraphQL Specific

- [ ] 13.01 -- Schema uses descriptive type and field names.
- [ ] 13.02 -- Every type and field has a description in the schema.
- [ ] 13.03 -- Non-nullable fields are marked with `!` only when guaranteed.
- [ ] 13.04 -- Input types are used for mutations (not inline arguments).
- [ ] 13.05 -- Enums are used instead of string literals where applicable.
- [ ] 13.06 -- Query complexity analysis is enforced with a maximum cost.
- [ ] 13.07 -- Query depth limiting is enforced (e.g., max depth of 10).
- [ ] 13.08 -- Query breadth limiting is enforced (max fields per level).
- [ ] 13.09 -- DataLoader (or equivalent) is used to prevent N+1 queries.
- [ ] 13.10 -- Relay-style cursor pagination is used for connections (`edges`, `nodes`, `pageInfo`).
- [ ] 13.11 -- `pageInfo` includes `hasNextPage`, `hasPreviousPage`, `startCursor`, `endCursor`.
- [ ] 13.12 -- Errors use the standard GraphQL `errors` array format.
- [ ] 13.13 -- Business logic errors are returned in the `errors` array with custom `extensions`.
- [ ] 13.14 -- Partial success is handled (some fields resolve, others error).
- [ ] 13.15 -- Subscriptions use WebSocket with a documented protocol (graphql-ws).
- [ ] 13.16 -- Introspection is disabled in production.
- [ ] 13.17 -- Persisted queries are used in production to prevent arbitrary query execution.
- [ ] 13.18 -- Union types and interfaces are used appropriately for polymorphism.
- [ ] 13.19 -- Custom scalars are defined for domain types (DateTime, URL, Email).
- [ ] 13.20 -- Mutations return the affected resource(s) to avoid extra round trips.
- [ ] 13.21 -- Mutation naming follows a verb+noun convention (`createUser`, `updateOrder`).
- [ ] 13.22 -- Batch mutations are supported where appropriate.
- [ ] 13.23 -- Field-level authorization is enforced, not just type-level.
- [ ] 13.24 -- Schema stitching or federation boundaries are well-defined (if applicable).
- [ ] 13.25 -- Query allowlisting is considered for production.

---

## 14. Server Actions Specific

- [ ] 14.01 -- Every server action validates input with a schema (Zod or equivalent).
- [ ] 14.02 -- Server actions have explicit return types, not `any`.
- [ ] 14.03 -- Errors are returned as values (result objects), not thrown (unless using framework conventions like `useFormState`).
- [ ] 14.04 -- Authentication is checked at the start of every server action.
- [ ] 14.05 -- Authorization is checked after authentication.
- [ ] 14.06 -- Rate limiting is applied to server actions exposed to users.
- [ ] 14.07 -- Idempotency is considered for actions that modify state.
- [ ] 14.08 -- Server actions do not expose internal error details to the client.
- [ ] 14.09 -- Server actions that mutate data revalidate affected caches/paths.
- [ ] 14.10 -- Server actions handle concurrent modification (optimistic locking or last-write-wins).
- [ ] 14.11 -- Server actions are colocated with the feature they serve, not in a global actions file.
- [ ] 14.12 -- Server actions use `"use server"` directive correctly.
- [ ] 14.13 -- Server actions do not accidentally close over sensitive data from the module scope.
- [ ] 14.14 -- Server actions return serializable data only (no class instances, functions, or Dates).
- [ ] 14.15 -- Form actions handle progressive enhancement (work without JavaScript).
- [ ] 14.16 -- Server actions log audit trails for sensitive operations.
- [ ] 14.17 -- Server actions are tested independently from the UI.
- [ ] 14.18 -- File upload server actions enforce size and type limits.
- [ ] 14.19 -- Redirect logic uses the framework redirect utility, not manual header manipulation.
- [ ] 14.20 -- Server actions that call external services have timeout and retry logic.

---

## 15. Webhook Design

- [ ] 15.01 -- Webhook payloads use a consistent envelope format (`event`, `timestamp`, `data`).
- [ ] 15.02 -- Every webhook includes a unique event ID for deduplication.
- [ ] 15.03 -- Webhook payloads are signed with HMAC-SHA256 (or equivalent).
- [ ] 15.04 -- Signature verification instructions are documented for consumers.
- [ ] 15.05 -- Webhooks include a timestamp to prevent replay attacks.
- [ ] 15.06 -- Retry policy is documented (how many retries, backoff strategy).
- [ ] 15.07 -- Exponential backoff with jitter is used for retries.
- [ ] 15.08 -- Maximum retry attempts are capped (e.g., 5 attempts over 24 hours).
- [ ] 15.09 -- Failed webhooks are logged and surfaced in a dashboard or admin UI.
- [ ] 15.10 -- Consumers can replay missed webhooks via an API.
- [ ] 15.11 -- Idempotency keys are included so consumers can safely process duplicates.
- [ ] 15.12 -- Event types are namespaced and versioned (`order.created.v1`).
- [ ] 15.13 -- Only relevant data is included in the payload (avoid sending entire database rows).
- [ ] 15.14 -- Webhook URLs are validated on registration (HTTPS required, reachable).
- [ ] 15.15 -- Webhook delivery respects a timeout (e.g., 30 seconds max wait for response).
- [ ] 15.16 -- A `2xx` response from the consumer is treated as successful delivery.
- [ ] 15.17 -- Webhook secrets can be rotated without downtime (support two active secrets).
- [ ] 15.18 -- Webhook registration allows subscribing to specific event types.
- [ ] 15.19 -- Test/ping webhooks can be triggered manually for debugging.
- [ ] 15.20 -- Webhook versioning strategy is documented (new fields are additive, breaking changes get a new version).

---

## Appendix A: REST API Naming Examples

### Good

| Method | URL | Purpose |
|--------|-----|---------|
| `GET` | `/v1/users` | List users |
| `POST` | `/v1/users` | Create a user |
| `GET` | `/v1/users/:id` | Get a user |
| `PATCH` | `/v1/users/:id` | Update a user |
| `DELETE` | `/v1/users/:id` | Delete a user |
| `GET` | `/v1/users/:id/orders` | List a user's orders |
| `POST` | `/v1/users/:id/orders` | Create an order for a user |
| `GET` | `/v1/orders?status=active&sort=-createdAt` | List active orders, newest first |
| `POST` | `/v1/orders/:id/cancel` | Cancel an order (action sub-resource) |

### Bad

| Method | URL | Problem |
|--------|-----|---------|
| `GET` | `/v1/getUsers` | Verb in URL |
| `GET` | `/v1/user` | Singular noun for collection |
| `POST` | `/v1/createUser` | Verb in URL; method already implies create |
| `GET` | `/v1/Users` | PascalCase |
| `GET` | `/v1/user_list` | Underscore; not a resource noun |
| `DELETE` | `/v1/users/:id/delete` | Redundant verb; method already implies delete |
| `GET` | `/v1/users/:id/orders/:orderId/items/:itemId/variants` | Too deeply nested |
| `POST` | `/v1/users?action=delete` | Using query param to change semantics |
| `GET` | `/v1/users.json` | File extension in URL |

---

## Appendix B: Standard Error Response Format

All error responses should follow this structure:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "One or more fields failed validation.",
    "details": [
      {
        "field": "email",
        "message": "Must be a valid email address.",
        "code": "INVALID_FORMAT"
      },
      {
        "field": "age",
        "message": "Must be between 18 and 120.",
        "code": "OUT_OF_RANGE",
        "meta": {
          "min": 18,
          "max": 120
        }
      }
    ],
    "requestId": "req_abc123def456",
    "timestamp": "2025-01-15T10:30:00Z",
    "docUrl": "https://docs.example.com/errors/VALIDATION_ERROR"
  }
}
```

### Field reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `error.code` | `string` | Yes | Machine-readable error code (UPPER_SNAKE_CASE). |
| `error.message` | `string` | Yes | Human-readable summary. |
| `error.details` | `array` | No | Per-field or per-item errors. |
| `error.details[].field` | `string` | Yes | Dot-path to the offending field. |
| `error.details[].message` | `string` | Yes | Human-readable field-level message. |
| `error.details[].code` | `string` | Yes | Machine-readable field-level error code. |
| `error.details[].meta` | `object` | No | Additional context (min, max, allowed values, etc.). |
| `error.requestId` | `string` | Yes | Correlation ID for debugging. |
| `error.timestamp` | `string` | Yes | ISO 8601 timestamp. |
| `error.docUrl` | `string` | No | Link to documentation for this error. |

### Common top-level error codes

| Code | HTTP Status | Meaning |
|------|-------------|---------|
| `VALIDATION_ERROR` | 400 / 422 | Input validation failed. |
| `AUTHENTICATION_REQUIRED` | 401 | No valid credentials provided. |
| `FORBIDDEN` | 403 | Authenticated but not authorized. |
| `NOT_FOUND` | 404 | Resource does not exist. |
| `CONFLICT` | 409 | State conflict (duplicate, version mismatch). |
| `RATE_LIMITED` | 429 | Too many requests. |
| `INTERNAL_ERROR` | 500 | Unexpected server error. |

---

## Appendix C: Prompt Template for Local LLM API Review

Copy the following prompt, replace the placeholders, and submit to your local LLM along with the diff or endpoint code.

```
You are a senior API engineer performing a design review. Evaluate the following
API code against the Universal API Design Checklist.

**Context**
- Protocol: [REST | GraphQL | Server Action]
- Framework: [Next.js | Express | FastAPI | etc.]
- This is a: [new endpoint | modification to existing endpoint]

**Code to review**
<paste your diff or endpoint code here>

**Checklist sections to focus on**
<paste the relevant numbered sections from the checklist, or say "all">

**Instructions**
1. For each applicable checkpoint, state PASS, FAIL, or N/A.
2. For every FAIL, explain what is wrong and suggest a concrete fix with code.
3. Highlight any security concerns as CRITICAL.
4. At the end, provide a summary with:
   - Total checkpoints evaluated
   - Pass / Fail / N/A counts
   - Top 3 most important fixes
5. If the API is GraphQL, also check section 13.
   If the API uses server actions, also check section 14.
   If the API has webhooks, also check section 15.
```

---

*This checklist contains 251 checkpoints across 15 sections and 3 appendices.*
