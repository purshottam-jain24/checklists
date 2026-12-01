> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Universal Testing Strategy Checklist

## Purpose

This checklist provides a comprehensive, framework-agnostic testing strategy covering unit, integration, end-to-end, security, performance, and all other testing disciplines. It is designed for use by any developer on any project, and is structured for consumption by local LLMs to assist with test generation and review.

## How to Use

1. Walk through each section before shipping a feature or release.
2. Check off items as you verify them. Not every item applies to every project -- skip what is irrelevant, but do so consciously.
3. To use with a local LLM, paste the relevant section(s) into your prompt along with the code under test. See the appendix for a ready-made prompt template.
4. Treat this as a living document. Add project-specific items as your codebase evolves.

---

## 1. Test Pyramid and Strategy

### Ratio and Planning

- [ ] Unit tests form the largest portion of the test suite (roughly 70%)
- [ ] Integration tests form the middle layer (roughly 20%)
- [ ] End-to-end tests form the smallest layer (roughly 10%)
- [ ] The ratio is adjusted intentionally for the project's risk profile
- [ ] There is a documented testing strategy explaining what is tested where
- [ ] New features include a test plan before implementation begins
- [ ] The team has agreed on testing standards and documented them
- [ ] Test types are clearly separated in the directory structure

### What to Test at Each Level

- [ ] Unit tests cover individual functions, methods, and classes in isolation
- [ ] Unit tests do not touch the network, database, or file system
- [ ] Integration tests verify that modules work together correctly
- [ ] Integration tests cover real database queries (not just mocked)
- [ ] Integration tests cover real HTTP calls between internal services
- [ ] E2E tests cover critical business workflows from the user's perspective
- [ ] E2E tests run against a deployed (or locally running) application
- [ ] Smoke tests exist for deployment verification
- [ ] Regression tests exist for previously discovered bugs

### Test Doubles

- [ ] Mocks are used to verify interactions (function was called with correct args)
- [ ] Stubs are used to provide canned responses to calls made during tests
- [ ] Fakes are used for heavyweight dependencies (in-memory database, fake email service)
- [ ] Spies are used to observe calls without changing behavior
- [ ] The team understands the difference between mocks, stubs, fakes, and spies
- [ ] Test doubles are not overused -- prefer real implementations where practical
- [ ] Test doubles match the interface of the real dependency exactly
- [ ] Test doubles are updated when the real dependency's interface changes

### Testing Philosophy

- [ ] TDD (Test-Driven Development) is practiced where appropriate
- [ ] Red-green-refactor cycle is followed when doing TDD
- [ ] BDD (Behavior-Driven Development) style is used for acceptance tests
- [ ] Tests describe behavior, not implementation
- [ ] Tests serve as living documentation of the system
- [ ] Tests are written before or alongside code, not as an afterthought
- [ ] The team treats test code with the same quality standards as production code
- [ ] Tests are refactored when they become difficult to maintain

---

## 2. Unit Testing

### Core Coverage

- [ ] Every public function/method has at least one unit test
- [ ] Pure functions are tested with a variety of inputs
- [ ] Return values are asserted explicitly
- [ ] Functions with side effects have those effects verified
- [ ] Private methods are tested indirectly through public API
- [ ] Constructor/initialization logic is tested
- [ ] Default parameter values are tested
- [ ] Overloaded or polymorphic methods are tested for each variant

### Edge Cases

- [ ] Empty inputs are tested (empty string, empty array, empty object)
- [ ] Single-element inputs are tested
- [ ] Very large inputs are tested
- [ ] Negative numbers are tested where applicable
- [ ] Zero is tested where applicable
- [ ] Maximum and minimum integer/float values are tested
- [ ] Unicode and special characters are tested for string inputs
- [ ] Whitespace-only strings are tested
- [ ] Very long strings are tested
- [ ] Duplicate values in collections are tested

### Error Paths

- [ ] Functions throw/reject on invalid input
- [ ] Error messages are meaningful and tested
- [ ] Error types/codes are tested
- [ ] Cascading errors are handled (error in error handler)
- [ ] Try/catch blocks are tested for both branches
- [ ] Custom error classes are tested
- [ ] Error logging is verified (if applicable)
- [ ] Graceful degradation is tested

### Boundary Values

- [ ] Off-by-one errors are checked (array index, loop bounds)
- [ ] Boundary between valid and invalid input is tested
- [ ] Minimum valid input is tested
- [ ] Maximum valid input is tested
- [ ] One below minimum is tested
- [ ] One above maximum is tested
- [ ] Date boundaries are tested (midnight, end of month, leap year, DST)
- [ ] Integer overflow/underflow is tested where relevant

### Null and Undefined Handling

- [ ] Null input is tested
- [ ] Undefined input is tested
- [ ] Missing required fields are tested
- [ ] Optional fields absent are tested
- [ ] Nested null values are tested (e.g., obj.nested.value where nested is null)
- [ ] Empty vs null vs undefined distinction is tested
- [ ] NaN handling is tested for numeric functions
- [ ] Falsy values (0, false, empty string) are tested distinctly from null

### Async Code

- [ ] Promises resolve correctly
- [ ] Promises reject correctly
- [ ] Async/await functions are tested
- [ ] Callback-based code is tested
- [ ] Concurrent operations are tested
- [ ] Race conditions are tested where applicable
- [ ] Timeout behavior is tested
- [ ] Retry logic is tested
- [ ] Cancellation/abort is tested
- [ ] Error propagation in async chains is tested

### Mock Usage

- [ ] External dependencies are mocked at the boundary
- [ ] Mocks are reset between tests
- [ ] Mock return values match real return types
- [ ] Mock implementations do not encode business logic
- [ ] Over-mocking is avoided -- if everything is mocked, the test proves nothing
- [ ] Mocks verify that the correct arguments are passed
- [ ] Mock call counts are verified where order/frequency matters

---

## 3. Integration Testing

### API Endpoint Tests

- [ ] Every API route has at least one integration test
- [ ] GET endpoints return correct data shape
- [ ] POST endpoints create resources and return correct response
- [ ] PUT/PATCH endpoints update resources correctly
- [ ] DELETE endpoints remove resources and return correct status
- [ ] Query parameters are parsed and applied correctly
- [ ] Request body validation rejects malformed input
- [ ] Content-Type headers are enforced
- [ ] Response Content-Type is correct
- [ ] Status codes match the specification (200, 201, 204, 400, 401, 403, 404, 409, 422, 500)

### Database Integration

- [ ] CRUD operations are tested against a real (or test) database
- [ ] Migrations run cleanly in the test environment
- [ ] Database constraints (unique, foreign key, not null) are tested
- [ ] Transactions commit and rollback correctly
- [ ] Concurrent writes are tested for race conditions
- [ ] Indexes are used (query plans checked for critical queries)
- [ ] Database connection pool behavior is tested under load
- [ ] Soft deletes vs hard deletes are tested
- [ ] Cascade deletes behave as expected
- [ ] Database seeding runs without errors

### Service Layer Tests

- [ ] Service methods orchestrate calls correctly
- [ ] Service methods handle partial failures
- [ ] Service methods enforce business rules
- [ ] Service methods return correct types
- [ ] Service layer transactions span multiple repositories correctly
- [ ] Event emission from services is tested

### Middleware Tests

- [ ] Authentication middleware rejects unauthenticated requests
- [ ] Authorization middleware enforces role-based access
- [ ] Rate limiting middleware applies limits correctly
- [ ] CORS middleware allows/denies correct origins
- [ ] Request logging middleware logs correctly
- [ ] Error handling middleware catches and formats errors
- [ ] Body parsing middleware handles valid and invalid payloads
- [ ] Middleware ordering is tested (order matters)

### Authentication Flow Tests

- [ ] Login with valid credentials succeeds
- [ ] Login with invalid credentials returns 401
- [ ] Token generation returns a valid JWT/session
- [ ] Token refresh works before expiry
- [ ] Expired tokens are rejected
- [ ] Token revocation/logout invalidates the session
- [ ] Password reset flow works end-to-end
- [ ] Multi-factor authentication flow is tested
- [ ] OAuth/SSO redirect flows are tested
- [ ] Session fixation is prevented

### Third-Party Integration Tests

- [ ] External API calls are tested with a sandbox/test environment
- [ ] External API failures are handled gracefully (timeout, 5xx, rate limit)
- [ ] Webhook receiving is tested with sample payloads
- [ ] Webhook signature verification is tested
- [ ] Payment gateway integration is tested in sandbox mode
- [ ] Email/SMS sending is tested (or verified via test mode)
- [ ] File storage (S3, GCS) integration is tested
- [ ] External API response schema changes are detected

---

## 4. End-to-End Testing

### Critical User Flows

- [ ] User registration/sign-up flow tested
- [ ] User login flow tested
- [ ] User logout flow tested
- [ ] Password reset flow tested
- [ ] Core business transaction (purchase, submit form, etc.) tested
- [ ] Search and filter flow tested
- [ ] Pagination navigation tested
- [ ] File upload flow tested
- [ ] Notification/email trigger flow tested
- [ ] Admin actions (approve, reject, ban) tested

### Happy Path

- [ ] Every primary user journey has a happy-path test
- [ ] Happy-path tests verify the final state (database, UI, side effects)
- [ ] Happy-path tests run quickly (under 30 seconds each)
- [ ] Happy-path tests do not depend on external services

### Error Scenarios

- [ ] Network failure mid-action is handled
- [ ] Server error during submission is handled
- [ ] Invalid user input triggers inline validation
- [ ] Session expiry during action is handled
- [ ] Concurrent edit conflicts are handled
- [ ] 404 pages display correctly for invalid URLs
- [ ] Unauthorized access redirects to login

### Cross-Browser and Device Testing

- [ ] Chrome (latest) tested
- [ ] Firefox (latest) tested
- [ ] Safari (latest) tested
- [ ] Edge (latest) tested
- [ ] Mobile Safari (iOS) tested
- [ ] Mobile Chrome (Android) tested
- [ ] Tablet viewport tested
- [ ] Responsive breakpoints tested
- [ ] Touch interactions tested on mobile
- [ ] Keyboard-only navigation tested

### Visual Regression

- [ ] Visual regression tool is configured (Percy, Chromatic, BackstopJS, Playwright screenshots)
- [ ] Baseline screenshots are committed and versioned
- [ ] Visual diffs are reviewed on PRs
- [ ] Dark mode / theme variants are captured
- [ ] Different viewport sizes are captured
- [ ] Dynamic content areas are masked or stabilized

---

## 5. Component Testing (Frontend)

### Rendering

- [ ] Component renders without crashing
- [ ] Component renders correct HTML structure
- [ ] Component renders correct text content
- [ ] Component renders correct attributes (class, id, data-*)
- [ ] Component renders children correctly
- [ ] Component renders nothing when appropriate (conditional render returns null)
- [ ] SSR/hydration does not cause mismatches

### User Interaction

- [ ] Click events trigger correct handlers
- [ ] Form input changes update state
- [ ] Form submission triggers correct action
- [ ] Keyboard events (Enter, Escape, Tab) work correctly
- [ ] Focus management is correct (modals, drawers, dropdowns)
- [ ] Drag and drop works (if applicable)
- [ ] Scroll events are handled (infinite scroll, lazy load)
- [ ] Debounced/throttled interactions work correctly

### Props and State

- [ ] Required props cause errors when missing (PropTypes/TypeScript)
- [ ] Default prop values render correctly
- [ ] Prop changes trigger re-render with updated output
- [ ] Invalid prop types are caught at compile time or test time
- [ ] Component state transitions are tested
- [ ] Derived/computed state is correct
- [ ] Global state (Redux, Zustand, Context) integrates correctly
- [ ] URL state (query params, route params) is reflected in component

### Conditional Rendering

- [ ] Loading state renders spinner/skeleton
- [ ] Error state renders error message
- [ ] Empty state renders empty message/illustration
- [ ] Authenticated vs unauthenticated views render correctly
- [ ] Feature flags toggle UI correctly
- [ ] Permission-based UI shows/hides elements correctly
- [ ] Different data shapes render correctly (with optional fields)

### Accessibility in Component Tests

- [ ] ARIA roles are set correctly
- [ ] ARIA labels are present and descriptive
- [ ] Focus order is logical
- [ ] Color contrast meets WCAG AA
- [ ] Screen reader announcements work for dynamic content
- [ ] Form labels are associated with inputs
- [ ] Error messages are associated with fields (aria-describedby)
- [ ] Images have alt text
- [ ] Interactive elements are keyboard-accessible
- [ ] axe-core or similar tool is run in component tests

---

## 6. API Testing

### Endpoint Coverage

- [ ] Every route in the API has at least one test
- [ ] Every HTTP method supported by each route is tested
- [ ] Unsupported HTTP methods return 405
- [ ] Trailing slashes are handled consistently
- [ ] Versioned endpoints (v1, v2) are tested separately
- [ ] Deprecated endpoints still function (or return correct deprecation response)

### Request Validation

- [ ] Required fields missing returns 400/422
- [ ] Wrong field types return 400/422
- [ ] Extra/unknown fields are handled (rejected or ignored, consistently)
- [ ] String length limits are enforced
- [ ] Numeric range limits are enforced
- [ ] Enum values are validated
- [ ] Date format is validated
- [ ] Nested object validation works
- [ ] Array item validation works
- [ ] File upload size limits are enforced
- [ ] File upload type restrictions are enforced

### Authentication and Authorization

- [ ] Unauthenticated requests return 401
- [ ] Invalid token returns 401
- [ ] Expired token returns 401
- [ ] Insufficient permissions return 403
- [ ] Users cannot access other users' resources (IDOR prevention)
- [ ] Admin-only endpoints reject non-admin users
- [ ] API keys are validated
- [ ] Rate limiting per user/IP works

### Error Responses

- [ ] Error responses follow a consistent schema
- [ ] Error messages do not leak implementation details
- [ ] Error messages do not leak stack traces in production
- [ ] Validation errors include field-level details
- [ ] 500 errors are logged server-side
- [ ] Custom error codes are documented and tested

### Pagination

- [ ] Default page size is applied
- [ ] Custom page size is respected
- [ ] Page size limits are enforced (max items per page)
- [ ] First page returns correct data
- [ ] Last page returns correct data
- [ ] Out-of-range page returns empty array (not error)
- [ ] Total count is correct
- [ ] Cursor-based pagination works (if applicable)
- [ ] Sorting combined with pagination works correctly

### Rate Limiting

- [ ] Rate limit headers are present (X-RateLimit-Limit, X-RateLimit-Remaining)
- [ ] Exceeding rate limit returns 429
- [ ] Rate limit resets after the window expires
- [ ] Rate limits are per-user or per-IP as designed
- [ ] Different endpoints have different limits if specified

---

## 7. Test Quality

### Readability

- [ ] Test names describe the behavior being tested
- [ ] Test names follow a consistent convention (see Appendix A)
- [ ] Each test has a single clear purpose
- [ ] Arrange-Act-Assert (AAA) pattern is followed
- [ ] Setup code is extracted to beforeEach or helper functions
- [ ] Magic numbers are replaced with named constants
- [ ] Complex assertions use custom matchers or helpers
- [ ] Comments explain "why" for non-obvious test logic

### Independence

- [ ] Tests can run in any order
- [ ] Tests do not share mutable state
- [ ] Tests do not depend on other tests' side effects
- [ ] Tests clean up after themselves (database, files, environment variables)
- [ ] Parallel test execution does not cause failures
- [ ] Test isolation is verified by running tests in random order

### Determinism

- [ ] No flaky tests in the suite
- [ ] Tests do not depend on wall clock time (use fake timers)
- [ ] Tests do not depend on random data without seeding
- [ ] Tests do not depend on network availability
- [ ] Tests do not depend on file system state outside fixtures
- [ ] Tests do not depend on environment-specific configuration
- [ ] Flaky test detection is automated (run N times, check for inconsistency)
- [ ] Known flaky tests are quarantined and tracked

### Speed

- [ ] Unit test suite completes in under 60 seconds
- [ ] Integration test suite completes in under 5 minutes
- [ ] E2E test suite completes in under 15 minutes
- [ ] Slow tests are identified and optimized
- [ ] Tests use in-memory alternatives where possible
- [ ] Test setup is not repeated unnecessarily
- [ ] Database is not re-created between every test (use transactions)

### Assertions

- [ ] Each test has at least one assertion
- [ ] Assertions are specific (not just "truthy")
- [ ] Assertions test the right thing (behavior, not implementation)
- [ ] Negative assertions are used sparingly and with clear intent
- [ ] Assertion messages are descriptive for failures
- [ ] Snapshot assertions are used appropriately (see Section 14)

---

## 8. Test Coverage

### Coverage Targets

- [ ] Line coverage is 80% or higher
- [ ] Branch coverage is 70% or higher
- [ ] Function coverage is 80% or higher
- [ ] Statement coverage is 80% or higher
- [ ] Critical business logic paths have 100% coverage
- [ ] Authentication/authorization code has 100% coverage
- [ ] Payment/financial code has 100% coverage
- [ ] Data validation code has 100% coverage

### Coverage Integrity

- [ ] Coverage is not gamed with meaningless tests
- [ ] Every test has meaningful assertions (not just "runs without error")
- [ ] Dead code is removed rather than tested for coverage
- [ ] Untested code is identified and either tested or justified
- [ ] Coverage reports are generated and reviewed on every PR
- [ ] Coverage thresholds are enforced in CI (build fails below threshold)
- [ ] Coverage trends are tracked over time
- [ ] New code has higher coverage requirements than legacy code

---

## 9. Test Data

### Fixtures and Factories

- [ ] Test fixtures are used for static reference data
- [ ] Factories (faker, factory functions) generate dynamic test data
- [ ] Factories produce valid data by default
- [ ] Factories allow overriding specific fields
- [ ] Factories handle relationships (user has posts, post has comments)
- [ ] Fixtures are versioned with the codebase
- [ ] Fixture data matches current schema

### Data Realism

- [ ] Test data resembles production data in structure
- [ ] Test data includes realistic edge cases (long names, special chars)
- [ ] Test data covers all enum values
- [ ] Test data includes various locales/languages if applicable
- [ ] Test data sizes approximate production volumes for performance tests

### Data Isolation

- [ ] Each test gets fresh data (no leaking between tests)
- [ ] Database is rolled back or cleaned between tests
- [ ] Shared test data is read-only
- [ ] Temporary files are cleaned up after tests
- [ ] Environment variables are restored after tests
- [ ] Test data does not conflict when tests run in parallel

### Data Safety

- [ ] No production data is used in tests
- [ ] No real email addresses in test data
- [ ] No real phone numbers in test data
- [ ] No real payment card numbers in test data
- [ ] No real personally identifiable information in test data
- [ ] Seed data scripts exist for local development
- [ ] Seed data is idempotent (can run multiple times safely)

---

## 10. Mocking and Stubbing

### External Services

- [ ] HTTP calls to external APIs are mocked (nock, msw, WireMock)
- [ ] Mock responses match the real API schema
- [ ] Error responses from external APIs are mocked (500, timeout, rate limit)
- [ ] Slow responses are mocked to test timeout handling
- [ ] External API versioning is accounted for in mocks
- [ ] Mock server is used for complex interaction testing

### Database

- [ ] Database is mocked at the repository/data-access layer for unit tests
- [ ] Database is real (test instance) for integration tests
- [ ] In-memory database (SQLite) is used where appropriate
- [ ] Database mocks return realistic data shapes
- [ ] Database error conditions are mocked (connection lost, timeout, constraint violation)

### Time

- [ ] System clock is mocked for time-dependent logic
- [ ] Timers (setTimeout, setInterval) are mocked
- [ ] Date-dependent business logic is tested across time zones
- [ ] Leap year, DST, and calendar edge cases are tested
- [ ] Cron/scheduled job timing is tested with fake time
- [ ] Token expiry is tested with fake time

### Network

- [ ] Network requests are intercepted in tests (no real HTTP calls in unit tests)
- [ ] Network latency is simulated for timeout tests
- [ ] Network failure is simulated (connection refused, DNS failure)
- [ ] Partial response/streaming is tested
- [ ] WebSocket connections are mocked

### File System

- [ ] File read/write is mocked for unit tests
- [ ] Temporary directories are used for integration tests
- [ ] File system errors are tested (permission denied, disk full, file not found)
- [ ] File path handling is tested cross-platform (Windows vs Unix paths)
- [ ] Large file handling is tested

---

## 11. Security Testing

### Authentication Bypass

- [ ] Accessing protected routes without a token returns 401
- [ ] Accessing protected routes with a tampered token returns 401
- [ ] JWT signature verification is enforced
- [ ] JWT algorithm confusion (none, HS256 vs RS256) is prevented
- [ ] Session fixation is tested
- [ ] Session hijacking via cookie theft is mitigated (HttpOnly, Secure, SameSite)
- [ ] Brute-force login is rate-limited or locked out
- [ ] Account enumeration via login/reset responses is prevented

### Input Validation

- [ ] SQL injection is tested on all database-touching inputs
- [ ] NoSQL injection is tested (MongoDB operator injection)
- [ ] Command injection is tested (if system calls are made)
- [ ] Path traversal is tested on file-serving endpoints
- [ ] XML external entity (XXE) injection is tested (if XML is parsed)
- [ ] LDAP injection is tested (if LDAP is used)
- [ ] Template injection is tested (SSTI)
- [ ] Header injection is tested

### Cross-Site Scripting (XSS)

- [ ] Reflected XSS is tested on all user inputs rendered in HTML
- [ ] Stored XSS is tested on all persisted user content
- [ ] DOM-based XSS is tested for client-side rendering
- [ ] Content Security Policy (CSP) headers are set and tested
- [ ] User-generated HTML is sanitized
- [ ] URL parameters are not rendered unsanitized

### Cross-Site Request Forgery (CSRF)

- [ ] CSRF tokens are required on state-changing requests
- [ ] CSRF tokens are validated server-side
- [ ] SameSite cookie attribute is set
- [ ] CORS policy is restrictive and tested

### Rate Limiting and Abuse

- [ ] Login endpoint is rate-limited
- [ ] Registration endpoint is rate-limited
- [ ] Password reset endpoint is rate-limited
- [ ] API endpoints have rate limits
- [ ] Large payload requests are rejected (request body size limit)
- [ ] Slowloris/slow POST attacks are mitigated

### File Upload Security

- [ ] File type is validated server-side (not just extension)
- [ ] File size limits are enforced
- [ ] Uploaded files are stored outside the web root
- [ ] Filenames are sanitized (no path traversal)
- [ ] Executable files are rejected
- [ ] Virus/malware scanning is in place (or tested for integration)
- [ ] Image files are re-encoded to strip metadata/payloads

---

## 12. Performance Testing

### Load Testing

- [ ] Load testing tool is chosen (k6, Artillery, JMeter, Locust, Gatling)
- [ ] Baseline response times are established
- [ ] Target throughput (requests per second) is defined
- [ ] Load tests simulate realistic user behavior (not just one endpoint)
- [ ] Load tests include think time between requests
- [ ] Load tests ramp up gradually
- [ ] Response time percentiles are measured (p50, p95, p99)
- [ ] Error rate under load is measured
- [ ] Database query performance under load is measured
- [ ] Memory usage under load is measured
- [ ] CPU usage under load is measured

### Stress Testing

- [ ] Maximum capacity is identified (when the system starts to degrade)
- [ ] Behavior beyond capacity is documented (graceful degradation vs crash)
- [ ] Recovery after stress is tested (system returns to normal)
- [ ] Resource leaks under stress are identified (memory, connections, file handles)

### Spike Testing

- [ ] Sudden traffic spikes are simulated
- [ ] Auto-scaling triggers correctly (if applicable)
- [ ] Response time during spike is acceptable
- [ ] No data loss during traffic spike

### Endurance Testing

- [ ] System runs under moderate load for extended period (hours/days)
- [ ] Memory leaks are detected
- [ ] Connection pool exhaustion is detected
- [ ] Log file growth is monitored
- [ ] Database connection stability is verified

### Performance Benchmarks

- [ ] Critical API endpoints have response time SLAs
- [ ] Page load time targets are defined (Core Web Vitals)
- [ ] Database query time limits are defined
- [ ] Performance regression detection is automated
- [ ] Bundle size budget is defined and enforced (frontend)

---

## 13. CI/CD Integration

### Pipeline Configuration

- [ ] Tests run automatically on every push/PR
- [ ] Test failures block merge to main/master
- [ ] Test results are visible in PR checks
- [ ] Flaky test retries are configured (with limit)
- [ ] Test suite is split for parallel execution
- [ ] CI caches dependencies to speed up runs
- [ ] CI caches test artifacts (screenshots, coverage) for debugging
- [ ] Different test types run in separate CI stages (unit, integration, e2e)

### Coverage Reporting

- [ ] Coverage report is generated in CI
- [ ] Coverage report is uploaded to a tracking service (Codecov, Coveralls)
- [ ] Coverage diff is shown on PRs
- [ ] Coverage threshold is enforced (PR fails below threshold)
- [ ] Coverage badge is displayed in the repository README

### Notifications

- [ ] Team is notified on test failure (Slack, email)
- [ ] Test failure notifications include a link to the failing build
- [ ] Flaky test reports are sent periodically
- [ ] Test duration trends are monitored

### Environment

- [ ] CI test environment matches production closely
- [ ] Test database is provisioned automatically in CI
- [ ] Environment variables for tests are managed securely in CI
- [ ] Secrets are not logged in CI output
- [ ] CI tests run in isolated containers

---

## 14. Snapshot Testing

### When to Use

- [ ] Snapshots are used for serializable output (rendered HTML, JSON responses, config files)
- [ ] Snapshots are not used as a substitute for specific assertions
- [ ] Snapshots capture meaningful output (not entire page DOMs)
- [ ] Snapshots are small and focused

### When Not to Use

- [ ] Snapshots are not used for highly dynamic content
- [ ] Snapshots are not used when the output contains timestamps or random IDs
- [ ] Snapshots are not used when the structure changes frequently

### Maintenance

- [ ] Snapshot changes are reviewed carefully in PRs (not blindly updated)
- [ ] Snapshot files are committed to version control
- [ ] Large snapshots (over 50 lines) are questioned and possibly replaced with targeted assertions
- [ ] Inline snapshots are preferred for small outputs
- [ ] Snapshot serializers are configured to strip volatile data (IDs, dates)
- [ ] Stale snapshots are cleaned up periodically

---

## 15. Contract Testing

### API Contract Definition

- [ ] API contracts are defined using OpenAPI/Swagger, GraphQL schema, or Protobuf
- [ ] Contracts are versioned
- [ ] Contracts are the source of truth for both client and server
- [ ] Contract changes go through a review process
- [ ] Breaking changes are detected automatically

### Consumer-Driven Contracts

- [ ] Consumers define their expectations of provider APIs
- [ ] Provider tests verify all consumer contracts (Pact or similar)
- [ ] Contract test failures block deployment
- [ ] New consumers register their contracts

### Schema Validation

- [ ] API responses are validated against the schema in tests
- [ ] Request bodies are validated against the schema in tests
- [ ] Schema drift between documentation and implementation is detected
- [ ] Generated clients (SDK, types) match the current schema

### Backward Compatibility

- [ ] Removing a field is detected as a breaking change
- [ ] Changing a field type is detected as a breaking change
- [ ] Adding a required field is detected as a breaking change
- [ ] Renaming a field is detected as a breaking change
- [ ] Backward compatibility tests run against the previous version's contract
- [ ] Deprecation period is enforced before removing fields

---

## Appendix A: Test Naming Conventions

### Pattern: `[unit]_[scenario]_[expected result]`

Examples:

```
calculateTotal_withEmptyCart_returnsZero
calculateTotal_withSingleItem_returnsItemPrice
calculateTotal_withDiscount_appliesDiscountCorrectly
login_withInvalidPassword_returns401
login_withExpiredToken_redirectsToLogin
```

### Pattern: `should [expected behavior] when [condition]`

Examples:

```
should return zero when cart is empty
should apply discount when coupon is valid
should return 401 when password is invalid
should redirect to login when token is expired
```

### Pattern: `describe [unit] > context [scenario] > it [expected]`

```
describe('calculateTotal')
  context('when cart is empty')
    it('returns zero')
  context('when discount is applied')
    it('reduces the total by the discount amount')
```

### General Rules

- Test names should read like a specification
- Avoid vague names like "works correctly" or "handles error"
- Include the input condition and expected output in the name
- Group related tests using describe/context blocks
- Use consistent verb tense (present tense preferred)

---

## Appendix B: What to Test vs What Not to Test

### Always Test

- Business logic and domain rules
- Data validation and transformation
- Authentication and authorization
- Error handling and edge cases
- State transitions
- Public API contracts
- Security-critical code
- Financial calculations
- User input processing
- Integration points between modules

### Usually Test

- Configuration loading and parsing
- Database queries (via integration tests)
- API response formatting
- Middleware behavior
- Event handlers
- Caching logic
- Retry and fallback logic
- Logging output for critical events

### Rarely Test (or Test Indirectly)

- Third-party library internals (trust the library's own tests)
- Trivial getters/setters with no logic
- Framework boilerplate (routing config, module declarations)
- CSS styling (use visual regression instead)
- Auto-generated code (unless you modified the generator)
- Constants and enums (unless they encode business logic)
- Type declarations (TypeScript types are checked at compile time)

### Never Test

- Private implementation details that may change without affecting behavior
- Exact log message strings (test that logging occurs, not the exact wording)
- Exact HTML structure (test behavior and accessibility, not DOM nesting)
- Random/non-deterministic output without seeding
- Performance in unit tests (use dedicated performance tests)

---

## Appendix C: Common Testing Anti-Patterns

### 1. The Ice Cream Cone (Inverted Pyramid)

**Problem:** More E2E tests than unit tests. Slow, brittle, expensive.
**Fix:** Push tests down the pyramid. If you can test it with a unit test, do so.

### 2. The Mockery

**Problem:** Everything is mocked. Tests pass but nothing works in production.
**Fix:** Use real implementations in integration tests. Mock only at system boundaries.

### 3. The Slow Poke

**Problem:** Test suite takes 30+ minutes. Developers stop running tests locally.
**Fix:** Parallelize. Use in-memory databases. Split fast and slow suites.

### 4. The Happy Path Only

**Problem:** Only the success case is tested. Errors crash production.
**Fix:** For every happy path test, write at least one error path test.

### 5. The Inspector

**Problem:** Tests verify implementation details (which private method was called, in what order).
**Fix:** Test behavior (inputs and outputs), not implementation.

### 6. The Copy-Paste Test

**Problem:** Tests are duplicated with minor variations. Changes require updating dozens of tests.
**Fix:** Use parameterized tests, data-driven tests, or table-driven tests.

### 7. The Chain Gang

**Problem:** Tests depend on each other (test B requires test A to run first).
**Fix:** Each test must set up its own preconditions and clean up after itself.

### 8. The Silent Catcher

**Problem:** Tests catch exceptions and swallow them, making the test pass when it should fail.
**Fix:** Never catch exceptions in tests unless you are explicitly testing error handling.

### 9. The Giant

**Problem:** Single test is hundreds of lines long, testing multiple behaviors.
**Fix:** Split into focused tests. One behavior per test.

### 10. The Flicker

**Problem:** Test passes sometimes, fails sometimes. Team ignores failures.
**Fix:** Fix or quarantine flaky tests immediately. Never let them rot.

### 11. The Second-Class Citizen

**Problem:** Test code has no standards. Copy-paste, no refactoring, no review.
**Fix:** Treat test code with the same care as production code. Review it. Refactor it.

### 12. The Coverage Chaser

**Problem:** Tests are written only to increase coverage numbers, with no meaningful assertions.
**Fix:** Measure mutation testing score alongside coverage. Ensure tests actually catch bugs.

### 13. The Time Bomb

**Problem:** Tests depend on the current date/time and fail on certain days or in certain time zones.
**Fix:** Mock the system clock. Use fixed dates in tests.

### 14. The Local Hero

**Problem:** Tests pass on one developer's machine but fail everywhere else.
**Fix:** Run tests in CI. Use Docker for consistent environments. Avoid hardcoded paths.

---

## Appendix D: Prompt Template for Local LLM Test Generation

Copy and paste the following prompt, replacing the placeholders:

```
You are a senior software engineer writing tests. Given the following source code, generate comprehensive tests.

## Source Code

File: [FILENAME]
Language: [LANGUAGE]
Framework: [FRAMEWORK]
Test Framework: [TEST_FRAMEWORK]

```[LANGUAGE]
[PASTE SOURCE CODE HERE]
```

## Requirements

1. Write tests for every public function/method.
2. Cover the following:
   - Happy path (expected inputs and outputs)
   - Edge cases (empty, null, undefined, boundary values)
   - Error cases (invalid input, exceptions, rejected promises)
   - Async behavior (if applicable)
3. Follow the Arrange-Act-Assert pattern.
4. Use descriptive test names following this format: "should [expected behavior] when [condition]"
5. Mock external dependencies at the boundary.
6. Do not test private implementation details.
7. Each test should be independent and deterministic.

## Specific Checks

- [ ] Null/undefined inputs handled
- [ ] Empty string/array/object inputs handled
- [ ] Boundary values tested (0, -1, MAX_INT, etc.)
- [ ] Error messages verified
- [ ] Async operations tested (resolve and reject)
- [ ] Return types verified
- [ ] Side effects verified (if any)

## Output Format

Return the complete test file with all imports, setup, and teardown.
Group tests using describe blocks by function name.
Add a brief comment above each test explaining what it verifies.
```

### Variant: Generate Tests from API Specification

```
Given the following API endpoint specification, generate integration tests.

Endpoint: [METHOD] [PATH]
Auth: [AUTH_TYPE]
Request Body: [SCHEMA]
Response: [SCHEMA]
Error Responses: [LIST]

Generate tests for:
1. Successful request with valid data
2. Missing required fields (each field separately)
3. Invalid field types
4. Unauthenticated request
5. Unauthorized request (wrong role)
6. Resource not found
7. Duplicate resource (if applicable)
8. Pagination (if applicable)
9. Rate limiting (if applicable)

Use [TEST_FRAMEWORK] and [HTTP_CLIENT/supertest/etc].
```

---

## Appendix E: Quick Commands

### Run Tests

```bash
# JavaScript/TypeScript (Jest)
npx jest
npx jest --watch
npx jest --verbose
npx jest path/to/test.test.ts

# JavaScript/TypeScript (Vitest)
npx vitest
npx vitest run
npx vitest path/to/test.test.ts

# Python (pytest)
pytest
pytest -v
pytest path/to/test_file.py
pytest -k "test_function_name"

# Go
go test ./...
go test -v ./...
go test -run TestFunctionName ./package

# Rust
cargo test
cargo test -- --nocapture
cargo test test_name

# Java (Maven)
mvn test
mvn test -Dtest=TestClassName

# Java (Gradle)
gradle test
gradle test --tests "TestClassName"
```

### Coverage

```bash
# Jest
npx jest --coverage
npx jest --coverage --coverageReporters=text-summary

# Vitest
npx vitest run --coverage

# pytest
pytest --cov=src --cov-report=term-missing

# Go
go test -cover ./...
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out

# Rust
cargo tarpaulin

# Java (Maven with JaCoCo)
mvn test jacoco:report
```

### Run Specific Tests

```bash
# Jest - by file
npx jest auth.test.ts

# Jest - by test name
npx jest -t "should return 401"

# Jest - by directory
npx jest tests/unit/

# Vitest - by file
npx vitest run auth.test.ts

# pytest - by marker
pytest -m "slow"

# pytest - by keyword
pytest -k "login and not admin"

# Go - by regex
go test -run "TestLogin.*Invalid" ./...
```

### Debugging Tests

```bash
# Jest with Node debugger
node --inspect-brk node_modules/.bin/jest --runInBand path/to/test.ts

# Jest single test file with verbose
npx jest path/to/test.ts --verbose --no-coverage

# pytest with pdb
pytest --pdb path/to/test.py

# pytest - stop on first failure
pytest -x

# Go - verbose with short flag
go test -v -short ./...
```

### Watch Mode

```bash
# Jest
npx jest --watch                    # re-run on file change
npx jest --watchAll                 # re-run all on any change

# Vitest
npx vitest                          # watch mode by default

# pytest (with pytest-watch)
ptw

# Go (with gotestsum)
gotestsum --watch ./...
```

### Lint and Format Test Files

```bash
# ESLint for test files
npx eslint "**/*.test.ts" "**/*.spec.ts"

# Check for focused/skipped tests (should not be committed)
grep -r "\.only\|\.skip\|fdescribe\|fit\|xit\|xdescribe" tests/
```
