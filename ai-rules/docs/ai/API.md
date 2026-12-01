# API.md — API Design Rules

> **Status:** Generic template. Applies to any API the project **exposes**: REST, GraphQL, RPC, server actions, webhooks, public library APIs.
> **N/A** if the project exposes no API. Then write `N/A` in Section 1 and skip this file.
> Deep review: `checklists/api-design.md`.

The API is a **contract**. Other code, apps and people depend on it. Breaking it silently breaks them.

---

## 1. Project API Conventions

*Filled in during bootstrap from the existing code (verified), then kept up to date. Existing conventions **win** over the defaults in Section 2.*

| Item | Value | Status |
|---|---|---|
| API style | `{{REST / GraphQL / RPC / server actions}}` | |
| Base path / versioning | `{{e.g. /api/v1}}` | |
| URL / field naming | `{{e.g. kebab-case URLs, camelCase JSON}}` | |
| Error format | `{{path to the error helper or an example}}` | |
| Auth mechanism | `{{…}}` | |
| Pagination style | `{{cursor / offset}}` | |
| API docs location | `{{e.g. OpenAPI file path}}` | |

---

## 2. Defaults (when the project has no convention yet)

- **Naming:** plural nouns for resources (`/users`, `/orders/{id}`), no verbs in REST paths, consistent casing everywhere.
- **Methods:** `GET` reads and never changes data · `POST` creates · `PUT` replaces · `PATCH` partly updates · `DELETE` removes. `PUT` / `DELETE` are idempotent.
- **Status codes:** `200` OK · `201` created · `204` no content · `400` invalid input · `401` not authenticated · `403` not allowed · `404` not found · `409` conflict · `422` validation failed · `429` rate limited · `500` server error. Never return `200` for an error.
- **One error shape** for every endpoint, e.g.:
  ```json
  { "error": { "code": "VALIDATION_FAILED", "message": "Email is invalid", "details": [{ "field": "email", "issue": "format" }] } }
  ```
  Never expose stack traces, SQL, internal paths or secrets in errors.
- **Lists are paginated** with a maximum page size. Never return unbounded lists.
- **Dates** in ISO 8601 UTC. **Money** in integer minor units (cents) plus a currency code.
- **IDs** are opaque strings to clients; don't expose sequential internal IDs when they leak business data.

---

## 3. Hard Rules

1. You **MUST NOT** make a **breaking change** to an existing API without the user's approval. Breaking = removing/renaming an endpoint or field, changing a type, making an optional field required, changing auth or status codes.
2. Breaking changes, when approved, go out as a **new version** or behind a **deprecation period**, never in place.
3. Validate **every** input on the server (`SECURITY.md` §4). Reject unknown fields where the framework allows it.
4. Every endpoint has **auth and permission checks** on the server, unless the user confirms it's public (`SECURITY.md` §3).
5. Public and auth endpoints are **rate-limited** (`SECURITY.md` §4).
6. Mutations that may be retried (payments, orders, webhooks) **SHOULD** support idempotency keys.
7. **Webhooks** you receive: verify the signature, handle duplicates, respond fast, do heavy work async. Webhooks you send: sign them and retry with backoff.
8. Update the API docs (Section 1 location) **in the same branch** as the API change.
9. New endpoints and changed contracts get tests (`TESTING.md` §6 Backend / API).

---

## 4. API Change Checklist

- [ ] Follows the conventions in Section 1
- [ ] No breaking change, or the break is approved and versioned
- [ ] Input validated, auth + permissions checked server-side
- [ ] Correct status codes and the standard error shape
- [ ] Lists paginated
- [ ] Docs updated
- [ ] Tests added / updated
- [ ] `PROJECT.md` updated (routes, services)

---

## 5. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
