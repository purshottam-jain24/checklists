> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Universal Code Review Checklist

## Purpose

This is an exhaustive, project-agnostic checklist for reviewing any pull request or code change. It is designed to be used by human reviewers and local LLMs alike. To use it with a local LLM, paste the relevant diff along with this checklist (or the prompt template in Appendix A) and ask the model to evaluate each applicable item. Not every item will apply to every PR — skip what is irrelevant, but never skip what is uncomfortable.

Work through each section methodically. A single unchecked box that should have been checked is a potential incident.

---

## 1. Correctness

- [ ] The code produces the correct output for all specified requirements
- [ ] All conditional branches are logically correct and reachable
- [ ] Loop termination conditions are correct (no infinite loops)
- [ ] Off-by-one errors are absent in loops, slices, substring operations, and array indexing
- [ ] Null, undefined, nil, and None values are handled at every boundary
- [ ] Empty collections (empty arrays, empty strings, empty maps) are handled explicitly
- [ ] Negative numbers, zero, and maximum values are handled where numeric input is accepted
- [ ] Integer overflow and underflow are considered where applicable
- [ ] Floating-point precision issues are accounted for (equality comparison, currency, etc.)
- [ ] String encoding (UTF-8, Unicode edge cases, emoji, RTL text) is handled correctly
- [ ] Time zone handling is correct (UTC vs local, DST transitions, leap seconds)
- [ ] Date arithmetic accounts for month-length differences, leap years
- [ ] Concurrency and race conditions: shared state is protected or avoided
- [ ] Deadlock potential is evaluated in any code using multiple locks
- [ ] Recursive functions have correct and reachable base cases
- [ ] Type coercion and implicit casts do not produce unexpected results
- [ ] Boolean logic is correct (De Morgan's law violations, precedence errors)
- [ ] Switch/match statements have exhaustive case coverage or a meaningful default
- [ ] Return values from all function calls are checked and used correctly
- [ ] Short-circuit evaluation side effects are intentional and documented
- [ ] Comparison operators are correct (== vs ===, < vs <=, etc.)
- [ ] Regular expressions are correct, tested, and do not allow catastrophic backtracking
- [ ] File handles, sockets, and connections are properly closed in all code paths
- [ ] Copied/pasted code has been fully adapted (no leftover variable names or constants)
- [ ] The code handles the "nothing" case (no results, no input, no rows returned)

## 2. Security

- [ ] Authentication is enforced on every endpoint/action that requires it
- [ ] Authorization checks verify the acting user has permission for the specific resource
- [ ] All user input is validated on the server side, regardless of client-side validation
- [ ] SQL queries use parameterized statements, never string concatenation
- [ ] NoSQL queries are constructed safely (no operator injection via user input)
- [ ] HTML output is escaped to prevent XSS (stored, reflected, and DOM-based)
- [ ] URLs, filenames, and paths from user input are sanitized against traversal attacks
- [ ] CSRF tokens are present and validated on all state-changing requests
- [ ] CORS policy is restrictive and intentional, not wildcard
- [ ] Secrets, API keys, and credentials are never hardcoded in source
- [ ] Secrets are not logged, included in error messages, or exposed in API responses
- [ ] Sensitive data is not stored in local storage, session storage, or cookies without encryption
- [ ] Password storage uses bcrypt, scrypt, or argon2 — never MD5, SHA-1, or plain SHA-256
- [ ] Rate limiting is applied to authentication endpoints, API endpoints, and form submissions
- [ ] File upload validation checks type, size, and content (not just extension)
- [ ] Deserialization of untrusted data is avoided or uses safe deserialization libraries
- [ ] HTTP security headers are set (Content-Security-Policy, X-Frame-Options, HSTS, etc.)
- [ ] Redirect URLs are validated against an allowlist (no open redirect)
- [ ] Mass assignment/over-posting is prevented (only expected fields are accepted)
- [ ] Cryptographic algorithms are current and key lengths are sufficient
- [ ] JWT tokens are validated correctly (signature, expiration, issuer, audience)
- [ ] Debug endpoints, verbose error output, and stack traces are disabled in production
- [ ] Third-party dependencies are free of known vulnerabilities (check advisories)
- [ ] Server-side request forgery (SSRF) is mitigated for any URL fetching from user input
- [ ] Permissions follow the principle of least privilege

## 3. Performance

- [ ] No N+1 query patterns (querying inside a loop instead of batch fetching)
- [ ] Database queries use appropriate indexes (check EXPLAIN plans for new queries)
- [ ] No unnecessary re-renders in UI components (missing memoization, unstable references)
- [ ] Large lists use virtualization or pagination, not full DOM rendering
- [ ] Images and assets are optimized and lazy-loaded where appropriate
- [ ] Bundle size impact is measured (no large library added for a small utility)
- [ ] Tree-shaking-friendly imports are used (import specific functions, not entire libraries)
- [ ] Computationally expensive operations are debounced, throttled, or cached
- [ ] Network requests are batched or deduped where possible
- [ ] Unnecessary data is not fetched (over-fetching from API or database)
- [ ] Caching strategy is appropriate (TTL, invalidation, stale-while-revalidate)
- [ ] Memory leaks are absent (event listeners removed, subscriptions unsubscribed, timers cleared)
- [ ] Large objects are not held in memory longer than necessary
- [ ] Synchronous blocking operations are not on the main thread or event loop
- [ ] Pagination is implemented for any endpoint that could return unbounded results
- [ ] File I/O uses streaming for large files instead of reading entire files into memory
- [ ] Connection pooling is used for database and HTTP connections
- [ ] Algorithmic complexity is appropriate (no O(n^2) where O(n log n) is possible)
- [ ] Hot paths are profiled or at least considered for optimization
- [ ] Redundant computations inside loops are hoisted out
- [ ] DNS lookups, TLS handshakes, and cold starts are considered for latency-sensitive paths

## 4. Error Handling

- [ ] All external calls (network, file system, database) are wrapped in error handling
- [ ] Errors are caught at the appropriate level, not swallowed silently
- [ ] Catch blocks do not catch overly broad exception types unless rethrowing
- [ ] Error messages are descriptive for developers but safe for end users
- [ ] User-facing error messages do not expose internal details (stack traces, paths, queries)
- [ ] Errors are logged with sufficient context for debugging (request ID, user ID, input)
- [ ] Log levels are appropriate (error vs warn vs info vs debug)
- [ ] Structured logging is used where the project supports it
- [ ] Retry logic has exponential backoff and a maximum retry count
- [ ] Circuit breaker patterns are used for unreliable external dependencies
- [ ] Partial failures are handled gracefully (one item failing does not abort the entire batch)
- [ ] Timeout values are set for all external calls (HTTP, database, message queues)
- [ ] Promise rejections and async errors are handled (no unhandled promise rejections)
- [ ] Error boundaries exist in the UI to prevent full-page crashes
- [ ] Cleanup code runs even when errors occur (finally blocks, defer statements, disposables)
- [ ] Custom error types/classes are used to distinguish between error categories
- [ ] Validation errors return 400-level responses, not 500
- [ ] Fatal errors trigger appropriate alerting or monitoring
- [ ] Stack traces are preserved when wrapping or rethrowing errors
- [ ] The system degrades gracefully when optional features or services are unavailable

## 5. Readability

- [ ] Variable names clearly convey meaning and intent
- [ ] Function names describe what the function does (verb-noun pattern)
- [ ] Boolean variables and functions use is/has/can/should prefixes
- [ ] Abbreviations are avoided unless they are universally understood in the domain
- [ ] Functions are short and do one thing (under 30-40 lines as a guideline)
- [ ] Nesting depth does not exceed 3-4 levels (use early returns, extract functions)
- [ ] Complex conditionals are extracted into well-named variables or functions
- [ ] Magic numbers and strings are replaced with named constants
- [ ] Comments explain "why," not "what" (the code itself should explain "what")
- [ ] No commented-out code remains (use version control instead)
- [ ] Dead code (unreachable branches, unused functions, unused imports) is removed
- [ ] Code follows the project's established style and formatting conventions
- [ ] Consistent naming conventions are used (camelCase, snake_case, etc.)
- [ ] Related code is grouped together; unrelated code is separated
- [ ] Function parameters are ordered consistently and limited in count (under 4-5)
- [ ] Destructuring is used where it improves clarity
- [ ] No deeply nested ternary operators
- [ ] Complex algorithms have a comment or reference explaining the approach
- [ ] TODOs include a ticket number or owner, not just a bare TODO
- [ ] Negated conditions are rewritten for clarity where possible (prefer `if isValid` over `if !isInvalid`)
- [ ] The code reads top-to-bottom without requiring the reader to jump around

## 6. Architecture

- [ ] The change respects existing architectural boundaries (layers, modules, services)
- [ ] Business logic is not embedded in controllers, handlers, or UI components
- [ ] Data access logic is not scattered across the codebase
- [ ] Side effects are isolated and explicit, not hidden deep in utility functions
- [ ] Dependencies flow in one direction (no circular dependencies)
- [ ] The change does not introduce tight coupling between unrelated modules
- [ ] Shared code is genuinely shared, not coincidentally similar
- [ ] The level of abstraction is appropriate (not over-engineered, not under-engineered)
- [ ] New abstractions earn their complexity (used in more than one place, or likely to be)
- [ ] God classes and god functions are avoided
- [ ] Configuration is externalized, not hardcoded in business logic
- [ ] The Single Responsibility Principle is respected (each class/module has one reason to change)
- [ ] The Open/Closed Principle is respected (extendable without modifying existing code)
- [ ] Interface segregation is maintained (no client depends on methods it does not use)
- [ ] Dependency inversion is used where appropriate (depend on abstractions, not concretions)
- [ ] The change does not duplicate existing functionality already available in the codebase
- [ ] State management is centralized and predictable, not scattered
- [ ] The code does not mix concerns across layers (e.g., HTTP response formatting in a service layer)
- [ ] Feature boundaries are clear and could be extracted or replaced independently
- [ ] Global mutable state is avoided or justified

## 7. Testing

- [ ] New code has corresponding unit tests
- [ ] Modified code has updated tests reflecting the new behavior
- [ ] Tests cover the happy path
- [ ] Tests cover edge cases (empty input, null, boundary values, maximum size)
- [ ] Tests cover error paths and exception handling
- [ ] Tests cover all branches of conditional logic
- [ ] Tests are deterministic (no flakiness from timing, ordering, or external state)
- [ ] Tests do not depend on each other or on execution order
- [ ] Tests use meaningful assertion messages
- [ ] Mocks and stubs are used appropriately and do not hide real bugs
- [ ] Mocks verify the correct interactions, not just the absence of errors
- [ ] Integration tests exist for critical paths involving multiple components
- [ ] Test data is realistic but does not use real production data or PII
- [ ] Test setup and teardown are clean (no leftover state between tests)
- [ ] Tests are readable and serve as documentation for expected behavior
- [ ] Snapshot tests, if used, have been reviewed and intentionally updated
- [ ] Performance-sensitive code has benchmark tests
- [ ] Negative tests exist (verifying the code rejects invalid input)
- [ ] Regression tests are added for bugs being fixed
- [ ] Test coverage does not decrease with this change

## 8. API Design

- [ ] Endpoint URLs follow RESTful conventions or the project's established pattern
- [ ] HTTP methods are semantically correct (GET for reads, POST for creates, etc.)
- [ ] Status codes are correct (201 for creation, 204 for no content, 404 for not found, etc.)
- [ ] Request and response schemas are validated
- [ ] Required vs optional fields are clearly defined and enforced
- [ ] Field names are consistent with existing API conventions (camelCase, snake_case)
- [ ] Pagination is implemented for list endpoints
- [ ] Filtering, sorting, and searching follow consistent patterns
- [ ] API versioning strategy is followed if one exists
- [ ] Breaking changes are avoided; if unavoidable, they are versioned
- [ ] Error responses have a consistent structure (error code, message, details)
- [ ] Null vs absent fields have clear and documented semantics
- [ ] Content-Type headers are set correctly
- [ ] Large payloads support compression
- [ ] Idempotency is ensured for non-GET requests where appropriate
- [ ] Rate limiting headers are included in responses
- [ ] API documentation (OpenAPI/Swagger, GraphQL schema) is updated
- [ ] Sensitive fields are excluded from responses by default
- [ ] Bulk operations have reasonable limits
- [ ] Deprecation warnings are included for endpoints being phased out

## 9. Database

- [ ] New migrations are backward compatible with the currently deployed code
- [ ] Migrations can run without locking tables for extended periods
- [ ] Columns added to existing tables have default values or allow null
- [ ] Columns are not renamed or removed if currently deployed code references them
- [ ] Indexes are added for columns used in WHERE, JOIN, and ORDER BY clauses
- [ ] Indexes are not added unnecessarily (every index has write overhead)
- [ ] Composite indexes have columns in the correct order for query patterns
- [ ] Foreign key constraints are present where data integrity requires them
- [ ] Cascading deletes are intentional and do not cause unexpected data loss
- [ ] Large data migrations are batched, not run as a single transaction
- [ ] Migrations are idempotent or guarded against re-execution
- [ ] A rollback migration exists and has been tested
- [ ] Transaction boundaries are correct (not too broad, not too narrow)
- [ ] Queries are not vulnerable to race conditions between read and write
- [ ] Optimistic or pessimistic locking is used where concurrent updates are possible
- [ ] Data types are appropriate (varchar length, integer size, timestamp precision)
- [ ] Enum columns account for future values or use a reference table
- [ ] Soft delete vs hard delete strategy is consistent with the project
- [ ] Sensitive data at rest is encrypted or stored in a dedicated secrets manager
- [ ] Database connection handling is correct (connections are returned to pool)

## 10. Deployment Safety

- [ ] The change can be deployed without downtime
- [ ] The change is backward compatible with the previous version
- [ ] Feature flags gate new functionality that could break production
- [ ] Database migrations run before code deployment if the new code depends on them
- [ ] Database migrations are compatible with old code if code deploys first
- [ ] Environment variables or configuration changes are documented and applied before deploy
- [ ] The change does not require coordinated deployment of multiple services simultaneously
- [ ] Rollback is possible without data loss
- [ ] Health check endpoints still function correctly
- [ ] The change does not break existing monitoring or alerting
- [ ] Cache invalidation is handled during deployment
- [ ] Queue consumers can handle messages from both old and new code versions
- [ ] Scheduled jobs and cron tasks are compatible with the deployment
- [ ] DNS, CDN, and load balancer configurations are updated if needed
- [ ] The change has been tested in a staging or pre-production environment
- [ ] Blue-green or canary deployment is considered for high-risk changes
- [ ] Third-party webhook and callback URLs are updated if endpoints change
- [ ] Secrets rotation is handled if new secrets are introduced
- [ ] The deploy does not exceed resource limits (memory, CPU, disk, connections)
- [ ] Post-deployment verification steps are documented

## 11. Documentation

- [ ] Public function and method signatures have doc comments
- [ ] Complex types, interfaces, and data structures are documented
- [ ] API endpoints are documented (parameters, responses, examples)
- [ ] README is updated if setup steps, dependencies, or usage instructions change
- [ ] Changelog or release notes entry is added for user-facing changes
- [ ] Architecture decision records (ADRs) are created for significant design decisions
- [ ] Configuration options are documented with defaults and valid ranges
- [ ] Error codes and their meanings are documented
- [ ] Migration guide is provided if the change requires action from other developers or users
- [ ] Inline comments explain non-obvious business rules
- [ ] Deprecated functions are marked with alternatives noted
- [ ] Environment variable documentation is updated
- [ ] Runbook is updated for new operational procedures
- [ ] Diagrams are updated if the system architecture changes
- [ ] Known limitations and trade-offs are documented

## 12. Red Flags

Immediately flag these if found. Any single one of these warrants blocking the PR.

- [ ] No use of `eval()`, `exec()`, `Function()` constructor, or equivalent dynamic code execution on untrusted input
- [ ] No use of `innerHTML`, `dangerouslySetInnerHTML`, or raw HTML insertion of user content
- [ ] No hardcoded secrets, API keys, passwords, or tokens in source code
- [ ] No disabled authentication or authorization checks (even temporarily)
- [ ] No commented-out security checks
- [ ] No `// TODO: add auth later` or equivalent deferred security
- [ ] No `catch` blocks that silently swallow errors with no logging
- [ ] No `git push --force` to shared branches
- [ ] No skipped or disabled tests without a linked tracking issue
- [ ] No `eslint-disable`, `@ts-ignore`, `noinspection`, or equivalent suppressions without justification
- [ ] No unrestricted file system access based on user input
- [ ] No shell command execution with user-supplied arguments
- [ ] No overly permissive CORS (Access-Control-Allow-Origin: *)
- [ ] No disabled TLS/SSL verification
- [ ] No use of deprecated cryptographic functions (MD5, SHA-1 for security)
- [ ] No credentials or tokens in URLs (query strings are logged)
- [ ] No PII or sensitive data in log output
- [ ] No unbounded loops or recursion that could be triggered by user input
- [ ] No race conditions in authentication or authorization logic
- [ ] No reliance on client-side-only validation for security-critical checks
- [ ] No third-party dependency added without license review
- [ ] No prototype pollution vectors (merging user input into objects without sanitization)
- [ ] No exposed debug endpoints, admin panels, or development tools in production config
- [ ] No raw SQL concatenation with user input anywhere in the codebase
- [ ] No unvalidated redirects or forwards

---

## Appendix A: Prompt Template for Local LLM Code Review

Use the following prompt to review a diff with a local LLM. Paste the diff in place of `{DIFF}`.

```
You are a senior software engineer performing a thorough code review. Review the following diff and produce a detailed report.

## Diff to Review

{DIFF}

## Instructions

1. For each file changed, analyze the modifications line by line.
2. Evaluate the changes against the following categories:
   - Correctness: logic errors, edge cases, null handling, off-by-one, type safety
   - Security: injection, auth, input validation, secrets, XSS, CSRF
   - Performance: N+1 queries, memory leaks, unnecessary computation, bundle size
   - Error handling: missing try-catch, swallowed errors, poor error messages
   - Readability: naming, complexity, dead code, comments
   - Architecture: coupling, cohesion, separation of concerns, duplication
   - Testing: missing tests, untested edge cases, flaky test patterns
   - Red flags: eval, innerHTML, hardcoded secrets, disabled security, skipped tests

3. For each issue found, provide:
   - Severity: CRITICAL / HIGH / MEDIUM / LOW / NIT
   - File and line number (or range)
   - Description of the issue
   - Suggested fix (with code if applicable)

4. At the end, provide:
   - A summary verdict: APPROVE, REQUEST CHANGES, or NEEDS DISCUSSION
   - A list of the top 3 most important issues
   - Any positive observations about the code

Be ruthless. False negatives (missed bugs) are worse than false positives (nit-picks).
Do not praise code for doing basic things correctly. Focus on what is wrong or risky.
```

---

## Appendix B: Common Code Review Shortcuts and Patterns

### Patterns That Almost Always Indicate a Bug

| Pattern | What is wrong |
|---|---|
| `array.length - 1` in a loop condition combined with `<=` | Off-by-one: last element processed twice or index out of bounds |
| `catch (e) {}` | Silently swallowed error; at minimum log it |
| `== null` when `=== null` or `=== undefined` is intended | Loose equality catches both null and undefined, which may not be desired |
| `async` function without `await` or `.catch()` at call site | Unhandled promise rejection |
| `setTimeout(fn, 0)` for ordering | Fragile timing assumption; use proper sequencing |
| Checking `if (obj)` when `obj` could be `0` or `""` | Falsy value treated as absent |
| `.then()` without `.catch()` | Unhandled promise rejection |
| `JSON.parse()` without try-catch | Will throw on malformed input |
| `new Date(userInput)` | Inconsistent parsing across environments |
| `Math.random()` for security purposes | Not cryptographically secure |

### Shorthand Review Annotations

Use these abbreviations in review comments for efficiency:

| Abbreviation | Meaning |
|---|---|
| **NIT** | Trivial style or preference issue; fix if convenient |
| **OPT** | Optional improvement; not blocking |
| **BUG** | Definite bug; must fix before merge |
| **SEC** | Security issue; must fix before merge |
| **PERF** | Performance concern; evaluate impact |
| **Q** | Question, not necessarily a problem; needs clarification |
| **FYI** | Informational; no action needed |
| **BLOCKER** | PR cannot be merged until this is resolved |
| **FUTURE** | Not required now but should be tracked as tech debt |
| **DUP** | This logic or code already exists elsewhere in the codebase |

### Review Decision Framework

Use this to decide your overall review verdict:

| Condition | Verdict |
|---|---|
| Any CRITICAL severity issue exists | **Request Changes** |
| More than 2 HIGH severity issues exist | **Request Changes** |
| Only MEDIUM, LOW, or NIT issues | **Approve** with comments |
| Questions about intent or design that affect correctness | **Needs Discussion** |
| No issues found | Re-review; you probably missed something |

### Questions to Ask Yourself Before Approving

1. If I mass-deployed this to every user right now, what would break?
2. If a malicious user saw this code, how would they exploit it?
3. If this ran for 6 months without anyone looking at it, what would degrade?
4. If the original author left the team, could I maintain this code?
5. If load increased 100x, where would this fall over first?
6. What happens if the database is down? The cache is cold? The queue is full?
7. What happens if this function receives input I did not expect?
8. Would I be comfortable being paged at 3 AM because of this code?
