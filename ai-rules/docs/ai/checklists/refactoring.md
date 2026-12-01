> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Universal Refactoring Guide & Checklist

## Purpose

This guide provides a systematic, comprehensive approach to identifying, prioritizing, and executing code refactoring safely. It is designed for use by any developer regardless of stack, and is structured to work well as context for a local LLM assistant.

## How to Use with a Local LLM

1. Paste or attach this checklist as system context for your LLM session.
2. Provide the code you want to evaluate alongside the relevant section.
3. Ask the LLM to audit against the checklist items and report findings.
4. Use the prompt templates in Appendix C to structure your requests.
5. Work through findings incrementally, committing after each safe step.

---

## 1. When to Refactor

Use this section to decide whether refactoring is warranted right now.

- [ ] Code smells have been identified (see Section 2)
- [ ] A bug fix requires understanding overly complex code first
- [ ] A new feature is blocked by poor existing structure
- [ ] A performance issue is rooted in architectural decisions, not surface-level code
- [ ] Team velocity is measurably decreasing sprint over sprint
- [ ] Onboarding new developers takes significantly longer than expected
- [ ] Code review cycles are lengthening due to hard-to-follow logic
- [ ] Test coverage cannot be increased because code is untestable
- [ ] Merge conflicts are frequent in the same files (high contention)
- [ ] Copy-paste programming is becoming the default because modifying shared code is too risky
- [ ] The same bug keeps reappearing in slightly different forms
- [ ] Developers avoid touching certain files or modules out of fear
- [ ] Documentation cannot accurately describe what the code does because it has diverged
- [ ] Static analysis tools report increasing warnings over time
- [ ] Build or startup times have grown unreasonably

---

## 2. Code Smells to Identify

Audit the codebase for these smells before deciding what to refactor.

### Size Smells

- [ ] Long methods or functions (50+ lines of logic)
- [ ] Very long methods or functions (100+ lines)
- [ ] Large classes or files (500+ lines)
- [ ] Very large classes or files (1000+ lines)
- [ ] Monolithic modules that handle multiple unrelated responsibilities
- [ ] Oversized React components (200+ lines of JSX)
- [ ] God objects that know or do too much
- [ ] Long parameter lists (4+ parameters)
- [ ] Very long parameter lists (7+ parameters)
- [ ] Functions with boolean parameters that switch behavior (flag arguments)

### Duplication Smells

- [ ] Exact duplicate code blocks across files
- [ ] Near-duplicate code with minor variations (clone-and-modify)
- [ ] Duplicate logic with different data types (missing generics/polymorphism)
- [ ] Repeated conditional checks for the same condition in different locations
- [ ] Parallel class/component hierarchies that mirror each other
- [ ] Copy-pasted validation logic across form handlers
- [ ] Repeated error handling patterns that could be centralized
- [ ] Identical API call patterns without a shared service

### Complexity Smells

- [ ] Deep nesting (3+ levels of indentation)
- [ ] Very deep nesting (5+ levels)
- [ ] Complex conditional expressions (3+ conditions in one statement)
- [ ] Nested ternary operators
- [ ] Switch statements with identical structure repeated in multiple places
- [ ] Cyclomatic complexity above 10 in a single function
- [ ] Callback hell or deeply chained promises
- [ ] Complex regex without documentation or named groups

### Coupling Smells

- [ ] Feature envy (method uses more data from another class than its own)
- [ ] Inappropriate intimacy (classes that know too much about each other's internals)
- [ ] Message chains (a.getB().getC().getD().doThing())
- [ ] Middle man (class that only delegates to another class)
- [ ] Circular dependencies between modules
- [ ] Tight coupling to a specific database or external service without abstraction
- [ ] God module that everything imports from
- [ ] Shared mutable global state accessed from many modules

### Data Smells

- [ ] Data clumps (same group of fields always appear together)
- [ ] Primitive obsession (using strings/numbers where a value object is appropriate)
- [ ] Temporary fields (fields only set in certain circumstances)
- [ ] Refused bequest (subclass ignores most of parent's interface)
- [ ] Magic numbers or strings scattered through the code
- [ ] Stringly-typed data where enums or types would be safer
- [ ] Overloaded variable meaning (same variable used for different purposes)
- [ ] Unconstrained types (using `any` in TypeScript, `Object` in Java)

### Abstraction Smells

- [ ] Speculative generality (abstractions built for imagined future use)
- [ ] Lazy classes (classes that do too little to justify their existence)
- [ ] Dead code (unreachable functions, unused imports, commented-out blocks)
- [ ] Divergent change (one class changed for many different reasons)
- [ ] Shotgun surgery (one change requires edits across many files)
- [ ] Over-engineering (factories, builders, strategies for simple cases)
- [ ] Wrong level of abstraction (too high or too low for the context)
- [ ] Leaky abstractions that expose implementation details

### Naming Smells

- [ ] Inconsistent naming conventions across the codebase
- [ ] Ambiguous names (data, info, manager, handler, processor without specificity)
- [ ] Misleading names that do not match what the code does
- [ ] Abbreviated names that sacrifice clarity for brevity
- [ ] Names that do not match domain language
- [ ] Boolean variables without is/has/should/can prefix
- [ ] Function names that do not describe their side effects

---

## 3. Safe Refactoring Process

Follow this process for every refactoring effort.

### Preparation

- [ ] Identify the specific code smell or problem to address
- [ ] Confirm there is a concrete reason to refactor (not speculative cleanup)
- [ ] Check existing test coverage for the area you will change
- [ ] Write characterization tests if coverage is missing (tests that capture current behavior)
- [ ] Write unit tests for edge cases you discover while reading the code
- [ ] Ensure all existing tests pass before starting
- [ ] Create a dedicated branch for the refactoring work
- [ ] Document the goal of the refactoring in the branch description or commit plan
- [ ] Notify team members if the refactoring touches shared code
- [ ] Set a time box to avoid scope creep

### Execution

- [ ] Refactor in the smallest possible steps
- [ ] Each step should be a single, well-defined transformation
- [ ] Run the full test suite after every step
- [ ] Commit after each successful step with a descriptive message
- [ ] Never change behavior and refactor structure in the same commit
- [ ] Use IDE refactoring tools (rename, extract, inline) when available
- [ ] Verify the application still works manually at key milestones
- [ ] Keep a log of what you changed and why
- [ ] If a step breaks tests, revert and try a smaller step
- [ ] If you discover a bug during refactoring, note it and fix it in a separate commit

### Verification

- [ ] All tests pass after the complete refactoring
- [ ] No new warnings from linter or static analysis tools
- [ ] Code coverage has not decreased
- [ ] Manual smoke test of affected features passes
- [ ] Performance has not regressed (measure if relevant)
- [ ] The code is demonstrably easier to read and maintain
- [ ] Review your own diff before requesting code review
- [ ] Update documentation if public API or architecture changed
- [ ] Update or add tests for the new structure

### Team Process

- [ ] Open a focused pull request with clear description of what was refactored and why
- [ ] Link to any relevant tickets or issues
- [ ] Request review from someone familiar with the area
- [ ] Be prepared to explain trade-offs in your approach
- [ ] Merge promptly to avoid long-lived refactoring branches that conflict

---

## 4. Extract Patterns

Use these when code is doing too much in one place.

### Extract Method / Function

- [ ] Identify a block of code with a single purpose within a larger function
- [ ] Name the new function after what it does, not how it does it
- [ ] Pass only the data the extracted function needs as parameters
- [ ] Return only the data the caller needs from the result
- [ ] Ensure the extracted function has no unintended side effects
- [ ] Verify the extracted function is independently testable
- [ ] Replace all occurrences of the same logic with calls to the new function
- [ ] Consider whether the extracted function belongs in a different module

### Extract Class / Module

- [ ] Identify a group of fields and methods that form a cohesive concept
- [ ] Create a new class or module named after that concept
- [ ] Move the relevant fields and methods to the new class
- [ ] Update the original class to delegate to the new one
- [ ] Ensure each class now has a single, clear responsibility
- [ ] Update imports and references across the codebase
- [ ] Verify no circular dependencies were introduced

### Extract Component (React / UI)

- [ ] Identify a reusable portion of JSX or template markup
- [ ] Determine the minimal set of props the component needs
- [ ] Create the component with clear prop types or interfaces
- [ ] Handle default props and edge cases within the component
- [ ] Ensure the component is self-contained with its own styles if applicable
- [ ] Write unit tests for the extracted component
- [ ] Replace all inline instances with the new component
- [ ] Document the component's purpose and usage in a comment or storybook entry

### Extract Hook (React)

- [ ] Identify stateful or side-effect logic that is reusable across components
- [ ] Name the hook with the `use` prefix and a descriptive name
- [ ] Return only the values and functions the consumer needs
- [ ] Handle cleanup in useEffect return functions
- [ ] Ensure the hook does not depend on component-specific structure
- [ ] Write tests for the hook using a testing library hook renderer
- [ ] Replace inline logic with the hook in all applicable components

### Extract Utility

- [ ] Identify pure functions that have no dependency on application state
- [ ] Move them to a utilities file or module appropriate to their domain
- [ ] Ensure they take all inputs as parameters and return results without side effects
- [ ] Write thorough unit tests with edge cases
- [ ] Remove duplicate implementations and replace with the shared utility
- [ ] Add JSDoc or type annotations for clarity

### Extract Constant

- [ ] Identify magic numbers, repeated string literals, or configuration values
- [ ] Name the constant clearly, using UPPER_SNAKE_CASE for true constants
- [ ] Place the constant in a shared constants file if used across modules
- [ ] Place the constant at the top of the file if used only locally
- [ ] Replace all occurrences with the named constant
- [ ] Add a comment explaining the constant's meaning if not obvious from the name

### Extract Type / Interface

- [ ] Identify objects passed around with implicit or repeated shape definitions
- [ ] Define a named type or interface for the shape
- [ ] Place shared types in a dedicated types file or directory
- [ ] Use the named type everywhere the shape appears
- [ ] Ensure the type accurately describes all valid states
- [ ] Consider union types for objects that exist in distinct states
- [ ] Add documentation comments to non-obvious fields

### Extract Module / Package

- [ ] Identify a set of files that form a cohesive feature or domain concept
- [ ] Create a directory with a clear index or barrel file
- [ ] Move the files into the directory
- [ ] Define a clean public API via the index file
- [ ] Keep internal implementation details private (not exported)
- [ ] Update all import paths across the codebase
- [ ] Add module-level documentation if the module is non-trivial

---

## 5. Simplify Patterns

Use these when code is unnecessarily complex or contains dead weight.

### Inline Method

- [ ] Identify methods whose body is as clear as the method name
- [ ] Replace the call site with the method body
- [ ] Remove the now-unused method
- [ ] Verify that inlining does not cause duplication (only inline if called once or trivial)
- [ ] Confirm readability improved, not worsened

### Replace Conditional with Polymorphism

- [ ] Identify switch or if/else chains that select behavior based on type
- [ ] Define a common interface or abstract base for the variants
- [ ] Create a concrete implementation for each variant
- [ ] Replace the conditional with a polymorphic method call
- [ ] Add new variants as new classes without modifying existing ones
- [ ] Write tests for each variant independently

### Replace Nested Conditionals with Guard Clauses

- [ ] Identify deeply nested if/else blocks
- [ ] Convert negative or error conditions to early returns at the top
- [ ] Flatten the remaining logic to a single level of indentation
- [ ] Ensure each guard clause handles one specific edge case
- [ ] Add comments to guard clauses if the reason for early return is non-obvious
- [ ] Verify all code paths are still covered by tests

### Decompose Conditional

- [ ] Identify complex conditional expressions (multiple ANDs, ORs, negations)
- [ ] Extract each sub-condition into a well-named boolean variable or function
- [ ] Replace the complex expression with readable named conditions
- [ ] Ensure the decomposed version matches the original truth table
- [ ] Write tests that exercise all branches

### Consolidate Duplicate Fragments

- [ ] Identify identical code in multiple branches of a conditional
- [ ] Move the duplicated code before or after the conditional as appropriate
- [ ] Verify the moved code produces the same result regardless of branch
- [ ] Simplify the conditional now that branches are shorter

### Remove Dead Code

- [ ] Identify unreachable code (after returns, in impossible branches)
- [ ] Identify unused functions, classes, variables, and imports
- [ ] Identify commented-out code blocks
- [ ] Identify unused feature flags and their associated code paths
- [ ] Remove the dead code in a dedicated commit
- [ ] Verify nothing breaks after removal (tests pass, no runtime errors)
- [ ] Use static analysis tools to find additional dead code

### Remove Feature Flags

- [ ] Identify feature flags that have been fully rolled out
- [ ] Identify feature flags for features that were abandoned
- [ ] Remove the flag check and keep only the active code path
- [ ] Remove the flag from configuration files and databases
- [ ] Remove the unused code path
- [ ] Clean up any conditional CSS or UI logic tied to the flag
- [ ] Update tests to remove flag-specific branches

---

## 6. Move Patterns

Use these when code is in the wrong location or at the wrong level.

### Move Method to Appropriate Class

- [ ] Identify a method that uses more data from another class than its own
- [ ] Move it to the class whose data it primarily operates on
- [ ] Update all call sites to use the new location
- [ ] Consider whether the method should become a static utility if it uses no instance data
- [ ] Verify encapsulation is maintained after the move

### Move Field

- [ ] Identify a field that is used more by another class than its owner
- [ ] Move the field to the class that uses it most
- [ ] Update accessors and references throughout the codebase
- [ ] Adjust constructors, serialization, and database mappings if applicable

### Split Module

- [ ] Identify a module with multiple unrelated responsibilities
- [ ] Define clear boundaries between the responsibilities
- [ ] Create new modules for each responsibility
- [ ] Move code to the appropriate new modules
- [ ] Define clean interfaces between the new modules
- [ ] Update all imports and references
- [ ] Ensure no circular dependencies between the new modules

### Merge Modules

- [ ] Identify modules that are always changed together
- [ ] Identify modules that are too small to justify their own file
- [ ] Combine them into a single cohesive module
- [ ] Remove the old files and update all imports
- [ ] Verify the merged module has a single clear responsibility

### Replace Inheritance with Composition

- [ ] Identify inheritance used for code reuse rather than representing an "is-a" relationship
- [ ] Create a composed object that provides the shared behavior
- [ ] Replace the parent class with the composed object
- [ ] Delegate to the composed object instead of calling super methods
- [ ] Remove the inheritance relationship
- [ ] Verify that polymorphism still works where needed (use interfaces)

### Replace Magic Numbers with Named Constants

- [ ] Identify numeric literals in conditions, calculations, and configurations
- [ ] Determine the meaning and intent of each number
- [ ] Create named constants with descriptive names
- [ ] Replace all occurrences with the named constant
- [ ] Place constants near the code that defines their meaning or in a shared file
- [ ] Add units to the name if applicable (TIMEOUT_MS, MAX_RETRIES, PAGE_SIZE)

---

## 7. Rename Patterns

Use these to improve clarity and consistency.

### Rename Variable / Function / Class

- [ ] Identify names that are ambiguous, misleading, or too abbreviated
- [ ] Choose a name that communicates intent and domain meaning
- [ ] Use IDE rename refactoring to update all references automatically
- [ ] Verify no string-based references were missed (serialized names, API keys, reflection)
- [ ] Update documentation that mentions the old name
- [ ] Update test names and descriptions that reference the old name
- [ ] Search for the old name in comments and update them

### Rename File to Match Content

- [ ] Identify files whose names no longer match their primary export or purpose
- [ ] Rename the file to match the main class, component, or function it contains
- [ ] Follow project naming conventions (PascalCase, camelCase, kebab-case)
- [ ] Update all import paths across the codebase
- [ ] Update build configuration if it references file paths
- [ ] Verify version control tracks the rename (not delete + create)

### Rename to Match Domain Language

- [ ] Review names against the project's domain glossary or ubiquitous language
- [ ] Replace technical jargon with domain terms where appropriate
- [ ] Ensure the team agrees on the canonical term for each concept
- [ ] Update database column names if they are the source of confusion (with migration)
- [ ] Update API field names with a deprecation strategy for public APIs

### Enforce Consistent Naming

- [ ] Choose one convention for each naming category (variables, functions, classes, files)
- [ ] Audit the codebase for deviations
- [ ] Rename deviations to match the convention
- [ ] Add linter rules to enforce the convention going forward
- [ ] Document the naming conventions in the project's contributing guide

---

## 8. Architecture Refactoring

Use these for structural changes that span multiple modules.

### Extract Service Layer

- [ ] Identify business logic embedded in controllers, handlers, or UI components
- [ ] Create service classes or modules that encapsulate the business logic
- [ ] Move the logic out of the presentation or transport layer
- [ ] Ensure services are independently testable with mock dependencies
- [ ] Define clear interfaces for each service
- [ ] Replace direct data access in controllers with service calls

### Introduce Repository Pattern

- [ ] Identify data access logic scattered across the application
- [ ] Create repository interfaces that define data access operations
- [ ] Implement repositories that encapsulate database queries
- [ ] Replace direct database calls throughout the codebase with repository calls
- [ ] Enable easy swapping of data sources for testing (in-memory, mock)
- [ ] Keep repositories focused on CRUD and query operations, not business logic

### Separate Concerns (UI / Logic / Data)

- [ ] Identify components or classes that mix presentation, business, and data logic
- [ ] Extract presentation logic into views or components
- [ ] Extract business logic into services, hooks, or use cases
- [ ] Extract data logic into repositories, stores, or data access layers
- [ ] Define clear data flow between layers
- [ ] Ensure each layer can be tested independently
- [ ] Prevent imports that skip layers (UI importing data access directly)

### Introduce Dependency Injection

- [ ] Identify hard-coded dependencies (direct imports of concrete implementations)
- [ ] Define interfaces or abstractions for the dependencies
- [ ] Accept dependencies as constructor parameters or function arguments
- [ ] Use a DI container if the framework supports one
- [ ] Replace hard-coded instantiation with injected instances
- [ ] Simplify testing by injecting mocks or stubs

### Replace Global State

- [ ] Identify global variables, singletons, or module-level mutable state
- [ ] Determine the appropriate scope for each piece of state
- [ ] Replace globals with context providers, dependency injection, or state management libraries
- [ ] Ensure state changes are traceable and predictable
- [ ] Remove global mutation in favor of immutable updates or controlled setters
- [ ] Add tests that verify state isolation between test cases

### Modularize Monolith

- [ ] Map the existing codebase into logical domains or bounded contexts
- [ ] Define clear module boundaries with explicit public APIs
- [ ] Eliminate circular dependencies between modules
- [ ] Introduce internal package boundaries or barrel files
- [ ] Move shared utilities to a common module
- [ ] Add architectural linting rules to enforce boundaries
- [ ] Consider whether any modules should become separate packages or services

---

## 9. Database Refactoring

Use these when the data layer needs restructuring.

### Add Index

- [ ] Identify slow queries using query analysis (EXPLAIN, query logs)
- [ ] Determine which columns are used in WHERE, JOIN, and ORDER BY clauses
- [ ] Create the index with a descriptive name
- [ ] Verify query performance improved with the index
- [ ] Check that write performance was not unacceptably degraded
- [ ] Monitor index size and maintenance overhead
- [ ] Document why the index was added

### Normalize / Denormalize

- [ ] Identify repeated data across tables (normalization needed)
- [ ] Identify frequently joined tables causing performance issues (denormalization needed)
- [ ] Write a migration that restructures the data
- [ ] Update all queries that access the affected tables
- [ ] Update application code that reads or writes the data
- [ ] Run the migration against a copy of production data first
- [ ] Verify data integrity after migration

### Rename Column

- [ ] Add the new column alongside the old one
- [ ] Write code that writes to both old and new columns
- [ ] Backfill the new column from the old column's data
- [ ] Switch reads to the new column
- [ ] Remove writes to the old column
- [ ] Drop the old column in a subsequent migration
- [ ] Update ORM models, queries, and application references

### Change Data Type

- [ ] Add a new column with the desired type alongside the old one
- [ ] Write a migration that converts existing data to the new type
- [ ] Validate that no data is lost or corrupted during conversion
- [ ] Update application code to use the new column and type
- [ ] Backfill and switch reads/writes following the rename column pattern
- [ ] Drop the old column after verification

### Split Table

- [ ] Identify a table with columns that belong to different concerns
- [ ] Create new tables for each concern with appropriate foreign keys
- [ ] Write a migration that populates the new tables from the old one
- [ ] Update queries to join or access the appropriate new table
- [ ] Update ORM models and application code
- [ ] Verify referential integrity after migration

### Merge Tables

- [ ] Identify tables that are always queried together
- [ ] Create a new combined table with all necessary columns
- [ ] Write a migration that merges data from the source tables
- [ ] Handle conflicts and duplicates during the merge
- [ ] Update queries and application code to use the new table
- [ ] Drop the old tables after verification

### Add Constraints Incrementally

- [ ] Identify missing NOT NULL, UNIQUE, CHECK, or FOREIGN KEY constraints
- [ ] Verify existing data satisfies the constraint before adding it
- [ ] Fix or migrate violating data first
- [ ] Add the constraint in a migration
- [ ] Update application code to prevent future violations
- [ ] Test with realistic data volumes to check performance impact

---

## 10. Performance Refactoring

Use these when performance improvements are needed.

### Memoize Expensive Computations

- [ ] Profile to identify functions called repeatedly with the same inputs
- [ ] Add memoization (useMemo, functools.lru_cache, manual cache)
- [ ] Define an appropriate cache key based on inputs
- [ ] Set a cache size limit to prevent memory leaks
- [ ] Invalidate the cache when underlying data changes
- [ ] Measure the performance improvement after memoization
- [ ] Verify correctness is maintained with cached results

### Add Caching Layer

- [ ] Identify data that is read frequently but written rarely
- [ ] Choose an appropriate caching strategy (in-memory, Redis, CDN)
- [ ] Define cache keys, TTLs, and invalidation rules
- [ ] Implement cache-aside, read-through, or write-through pattern
- [ ] Handle cache misses gracefully
- [ ] Add monitoring for cache hit rates
- [ ] Plan for cache warming and cold start scenarios

### Optimize Database Queries

- [ ] Identify N+1 query patterns and replace with eager loading or joins
- [ ] Select only needed columns instead of SELECT *
- [ ] Add pagination for large result sets
- [ ] Replace correlated subqueries with joins where possible
- [ ] Use database-level aggregation instead of application-level
- [ ] Optimize WHERE clauses to use indexes
- [ ] Batch multiple small queries into single operations

### Lazy Load Components

- [ ] Identify components or modules not needed on initial render
- [ ] Use dynamic imports or lazy loading APIs (React.lazy, loadable)
- [ ] Add loading states or skeleton screens for lazy-loaded content
- [ ] Prefetch components likely to be needed soon
- [ ] Measure the reduction in initial bundle size
- [ ] Verify lazy loading does not introduce flickering or layout shift
- [ ] Test that lazy-loaded components work correctly after loading

### Virtualize Long Lists

- [ ] Identify lists or tables rendering hundreds or thousands of items
- [ ] Replace with a virtualized list component (react-window, react-virtualized)
- [ ] Implement proper item height calculation (fixed or variable)
- [ ] Handle scroll restoration on navigation
- [ ] Test with large datasets to verify smooth scrolling
- [ ] Ensure accessibility is maintained (keyboard navigation, screen readers)

### Debounce and Throttle

- [ ] Identify event handlers that fire too frequently (scroll, resize, input)
- [ ] Apply debounce for actions that should wait for user to pause (search input)
- [ ] Apply throttle for actions that should fire at a limited rate (scroll handler)
- [ ] Choose appropriate delay values based on UX requirements
- [ ] Clean up debounce/throttle timers on component unmount
- [ ] Test that debounced/throttled handlers still fire in all needed scenarios

### Batch API Calls

- [ ] Identify multiple sequential API calls that could be combined
- [ ] Create a batch endpoint on the server if one does not exist
- [ ] Replace individual calls with a single batched request
- [ ] Handle partial failures in batched responses
- [ ] Implement request queuing and flushing on a timer or threshold
- [ ] Measure the reduction in network round trips

---

## 11. Dependency Refactoring

Use these when third-party dependencies need attention.

### Replace Deprecated Library

- [ ] Identify libraries with deprecation warnings or no maintenance
- [ ] Research the recommended replacement or native alternative
- [ ] Compare APIs of old and new libraries to plan the migration
- [ ] Install the new library alongside the old one
- [ ] Migrate usage file by file or feature by feature
- [ ] Run tests after each migration step
- [ ] Remove the old library once all usage is migrated
- [ ] Update documentation and team knowledge base

### Reduce Bundle Size

- [ ] Audit bundle with a bundle analyzer (webpack-bundle-analyzer, source-map-explorer)
- [ ] Identify large dependencies and their actual usage
- [ ] Replace heavy libraries with lighter alternatives (moment -> dayjs, lodash -> lodash-es or native)
- [ ] Use tree-shakeable imports instead of barrel imports
- [ ] Split code into chunks loaded on demand
- [ ] Remove polyfills for browsers you no longer support
- [ ] Measure bundle size before and after changes

### Remove Unused Dependencies

- [ ] Run a dependency check tool (depcheck, npx depcheck, cargo-udeps)
- [ ] Cross-reference with import statements in the codebase
- [ ] Remove confirmed unused dependencies from the manifest
- [ ] Run the full test suite to verify nothing breaks
- [ ] Build and run the application to verify runtime dependencies
- [ ] Check for dependencies used only in scripts, configs, or CLI tools

### Upgrade Major Versions Incrementally

- [ ] Read the changelog and migration guide for the new major version
- [ ] Identify breaking changes that affect your codebase
- [ ] Create a migration plan with prioritized steps
- [ ] Upgrade one major version at a time, not skipping versions
- [ ] Run tests and fix issues after each major version bump
- [ ] Update deprecated API usage flagged by the new version
- [ ] Test in a staging environment before deploying

### Replace Library with Native API

- [ ] Identify libraries that wrap browser or platform APIs now widely available
- [ ] Verify the native API has sufficient browser or runtime support for your targets
- [ ] Replace library calls with native equivalents
- [ ] Add polyfills only for specific environments that need them
- [ ] Remove the library once fully replaced
- [ ] Measure any performance difference

---

## 12. Legacy Code Strategies

Use these when dealing with old, untested, or poorly understood code.

### Strangler Fig Pattern

- [ ] Identify the legacy system boundary and its inputs/outputs
- [ ] Build a new implementation alongside the legacy system
- [ ] Route a small subset of traffic or features to the new implementation
- [ ] Gradually shift more traffic or features to the new system
- [ ] Monitor for regressions and parity with the old system
- [ ] Decommission the legacy system once fully replaced
- [ ] Document lessons learned for future migrations

### Branch by Abstraction

- [ ] Introduce an abstraction layer (interface) in front of the legacy code
- [ ] Make the existing code implement the new interface
- [ ] Build the replacement implementation behind the same interface
- [ ] Switch between implementations using configuration or a toggle
- [ ] Run both implementations in parallel to verify parity
- [ ] Remove the legacy implementation once the replacement is verified
- [ ] Remove the abstraction layer if it is no longer needed

### Feature Toggles for Gradual Migration

- [ ] Define a feature toggle for the migrated feature
- [ ] Implement the new code path behind the toggle
- [ ] Deploy with the toggle off to production
- [ ] Enable the toggle for internal users or a small percentage
- [ ] Monitor error rates, performance, and user feedback
- [ ] Gradually increase the rollout percentage
- [ ] Remove the toggle and old code path once fully rolled out

### Parallel Run (Old + New)

- [ ] Run both old and new implementations simultaneously for every request
- [ ] Compare outputs of old and new implementations programmatically
- [ ] Log discrepancies for investigation
- [ ] Fix discrepancies in the new implementation until parity is achieved
- [ ] Switch to the new implementation as the primary
- [ ] Remove the old implementation and comparison infrastructure
- [ ] Use a library like GitHub Scientist if available for your language

### Characterization Tests Before Changes

- [ ] Write tests that capture the current behavior of the legacy code
- [ ] Include edge cases, error conditions, and boundary values
- [ ] Do not judge whether the behavior is correct -- just capture it
- [ ] Use these tests as a safety net while refactoring
- [ ] Mark tests that capture known bugs so they can be updated later
- [ ] Aim for high coverage of the code paths you plan to change
- [ ] Run characterization tests in CI to prevent regressions during migration

---

## Appendix A: Refactoring Catalog (Martin Fowler's Patterns Summarized)

### Composing Methods

| Pattern | When to Use | What It Does |
|---|---|---|
| Extract Method | Code block has a clear purpose | Pull code into a named function |
| Inline Method | Method body is as clear as name | Replace call with body |
| Inline Temp | Temp variable assigned once and used trivially | Replace variable with expression |
| Replace Temp with Query | Temp variable holds a computed value | Replace with a method call |
| Introduce Explaining Variable | Complex expression is hard to read | Assign sub-expressions to named variables |
| Split Temporary Variable | One temp used for multiple purposes | Create separate variables for each use |
| Remove Assignments to Parameters | Parameter is reassigned inside method | Use a local variable instead |
| Replace Method with Method Object | Long method has many local variables | Create a class where locals become fields |
| Substitute Algorithm | Algorithm is hard to understand | Replace with a clearer equivalent |

### Moving Features Between Objects

| Pattern | When to Use | What It Does |
|---|---|---|
| Move Method | Method used more by another class | Move to the class that uses it most |
| Move Field | Field used more by another class | Move to the class that uses it most |
| Extract Class | One class does two things | Split into two classes |
| Inline Class | Class does too little | Merge into another class |
| Hide Delegate | Client calls through a chain | Add a method to hide the chain |
| Remove Middle Man | Class only delegates | Let client call delegate directly |
| Introduce Foreign Method | Need a method on a class you cannot change | Add a utility method in your own code |
| Introduce Local Extension | Need several methods on a class you cannot change | Create a wrapper or subclass |

### Organizing Data

| Pattern | When to Use | What It Does |
|---|---|---|
| Self Encapsulate Field | Direct field access causes issues | Access field through getter/setter |
| Replace Data Value with Object | Primitive needs associated behavior | Create a value object |
| Change Value to Reference | Multiple copies of same data | Share a single instance |
| Change Reference to Value | Shared reference causes complexity | Use independent value objects |
| Replace Array with Object | Array elements have different meanings | Create an object with named fields |
| Replace Magic Number with Constant | Number appears without context | Define a named constant |
| Encapsulate Field | Public field is accessed directly | Make private with getter/setter |
| Encapsulate Collection | Collection is exposed directly | Return a read-only view |
| Replace Type Code with Class | Type code is just a label | Create a class for the type |
| Replace Type Code with Subclasses | Type code affects behavior | Create subclasses for each type |
| Replace Type Code with Strategy | Type code changes at runtime | Use a strategy object |
| Replace Subclass with Fields | Subclasses differ only in constant values | Use fields on the parent class |

### Simplifying Conditional Expressions

| Pattern | When to Use | What It Does |
|---|---|---|
| Decompose Conditional | Complex if condition | Extract condition into named method |
| Consolidate Conditional | Multiple conditionals with same result | Combine with logical operators |
| Consolidate Duplicate Conditional Fragments | Same code in all branches | Move outside the conditional |
| Remove Control Flag | Loop controlled by a boolean flag | Use break/return instead |
| Replace Nested Conditional with Guard Clauses | Deep nesting from special cases | Return early for each special case |
| Replace Conditional with Polymorphism | Conditional selects based on type | Use method override per type |
| Introduce Null Object | Repeated null checks for same type | Create a null object with default behavior |
| Introduce Assertion | Code assumes a condition is true | Make the assumption explicit |

### Making Method Calls Simpler

| Pattern | When to Use | What It Does |
|---|---|---|
| Rename Method | Name does not communicate intent | Choose a better name |
| Add Parameter | Method needs more information | Add a parameter |
| Remove Parameter | Parameter is no longer used | Remove it |
| Separate Query from Modifier | Method both returns and changes state | Split into two methods |
| Parameterize Method | Multiple methods do similar things with different values | Use a parameter for the varying value |
| Replace Parameter with Explicit Methods | Parameter selects behavior via flag | Create separate methods |
| Preserve Whole Object | Passing several fields from one object | Pass the object instead |
| Replace Parameter with Method Call | Parameter can be derived by the method | Compute it inside the method |
| Introduce Parameter Object | Same group of parameters appear together | Create an object for the group |
| Remove Setting Method | Field should not change after construction | Remove the setter |
| Hide Method | Method is not used outside the class | Make it private |
| Replace Constructor with Factory Method | Constructor is not expressive enough | Use a named factory method |
| Replace Error Code with Exception | Method returns error codes | Throw exceptions instead |
| Replace Exception with Test | Exception used for control flow | Check the condition before calling |

### Dealing with Generalization

| Pattern | When to Use | What It Does |
|---|---|---|
| Pull Up Field | Two subclasses have the same field | Move to the parent class |
| Pull Up Method | Two subclasses have the same method | Move to the parent class |
| Pull Up Constructor Body | Subclass constructors share code | Move shared code to parent constructor |
| Push Down Method | Method is relevant to only one subclass | Move to that subclass |
| Push Down Field | Field is used by only one subclass | Move to that subclass |
| Extract Subclass | Class has features used only in some cases | Create a subclass for those features |
| Extract Superclass | Two classes share common features | Create a shared parent class |
| Extract Interface | Multiple classes share a common API | Define an interface |
| Collapse Hierarchy | Subclass is not adding value | Merge with parent |
| Form Template Method | Subclass methods follow same steps differently | Define steps in parent, override in subclass |
| Replace Inheritance with Delegation | Subclass uses only part of parent's interface | Delegate instead of inheriting |
| Replace Delegation with Inheritance | Class delegates everything to another | Inherit from it instead |

---

## Appendix B: Before/After Code Examples

### Example 1: Extract Method

**Before:**
```javascript
function printInvoice(invoice) {
  let total = 0;
  for (const item of invoice.items) {
    total += item.price * item.quantity;
    if (item.taxable) {
      total += item.price * item.quantity * 0.08;
    }
  }
  // apply discount
  if (invoice.customer.loyaltyYears > 5) {
    total *= 0.9;
  } else if (invoice.customer.loyaltyYears > 2) {
    total *= 0.95;
  }
  console.log(`Customer: ${invoice.customer.name}`);
  console.log(`Total: $${total.toFixed(2)}`);
  console.log(`Date: ${new Date().toLocaleDateString()}`);
}
```

**After:**
```javascript
function calculateSubtotal(items) {
  return items.reduce((sum, item) => {
    const base = item.price * item.quantity;
    const tax = item.taxable ? base * TAX_RATE : 0;
    return sum + base + tax;
  }, 0);
}

function applyLoyaltyDiscount(total, loyaltyYears) {
  if (loyaltyYears > 5) return total * 0.9;
  if (loyaltyYears > 2) return total * 0.95;
  return total;
}

function printInvoice(invoice) {
  const subtotal = calculateSubtotal(invoice.items);
  const total = applyLoyaltyDiscount(subtotal, invoice.customer.loyaltyYears);
  console.log(`Customer: ${invoice.customer.name}`);
  console.log(`Total: $${total.toFixed(2)}`);
  console.log(`Date: ${new Date().toLocaleDateString()}`);
}
```

### Example 2: Replace Nested Conditionals with Guard Clauses

**Before:**
```python
def calculate_pay(employee):
    if employee is not None:
        if employee.is_active:
            if employee.type == "full_time":
                if employee.hours > 0:
                    return employee.hours * employee.rate
                else:
                    return 0
            elif employee.type == "contractor":
                return employee.fixed_rate
            else:
                return 0
        else:
            return 0
    else:
        return 0
```

**After:**
```python
def calculate_pay(employee):
    if employee is None:
        return 0
    if not employee.is_active:
        return 0
    if employee.type == "contractor":
        return employee.fixed_rate
    if employee.type != "full_time":
        return 0
    if employee.hours <= 0:
        return 0
    return employee.hours * employee.rate
```

### Example 3: Replace Data Clump with Object

**Before:**
```typescript
function createUser(
  firstName: string,
  lastName: string,
  street: string,
  city: string,
  state: string,
  zip: string,
  phone: string,
  email: string
) {
  validateAddress(street, city, state, zip);
  sendWelcomeEmail(email, firstName);
  // ...
}

function validateAddress(street: string, city: string, state: string, zip: string) {
  // ...
}

function formatAddress(street: string, city: string, state: string, zip: string): string {
  return `${street}\n${city}, ${state} ${zip}`;
}
```

**After:**
```typescript
interface Address {
  street: string;
  city: string;
  state: string;
  zip: string;
}

interface ContactInfo {
  phone: string;
  email: string;
}

interface UserInput {
  firstName: string;
  lastName: string;
  address: Address;
  contact: ContactInfo;
}

function createUser(input: UserInput) {
  validateAddress(input.address);
  sendWelcomeEmail(input.contact.email, input.firstName);
  // ...
}

function validateAddress(address: Address) {
  // ...
}

function formatAddress(address: Address): string {
  return `${address.street}\n${address.city}, ${address.state} ${address.zip}`;
}
```

### Example 4: Replace Conditional with Polymorphism

**Before:**
```typescript
function calculateShipping(order: Order): number {
  switch (order.shippingMethod) {
    case "standard":
      return order.weight * 0.5 + 4.99;
    case "express":
      return order.weight * 1.2 + 9.99;
    case "overnight":
      return order.weight * 2.0 + 19.99;
    case "pickup":
      return 0;
    default:
      throw new Error(`Unknown shipping method: ${order.shippingMethod}`);
  }
}

function getEstimatedDays(order: Order): number {
  switch (order.shippingMethod) {
    case "standard":
      return 7;
    case "express":
      return 3;
    case "overnight":
      return 1;
    case "pickup":
      return 0;
    default:
      throw new Error(`Unknown shipping method: ${order.shippingMethod}`);
  }
}
```

**After:**
```typescript
interface ShippingStrategy {
  calculateCost(weight: number): number;
  estimatedDays: number;
}

const shippingStrategies: Record<string, ShippingStrategy> = {
  standard: {
    calculateCost: (weight) => weight * 0.5 + 4.99,
    estimatedDays: 7,
  },
  express: {
    calculateCost: (weight) => weight * 1.2 + 9.99,
    estimatedDays: 3,
  },
  overnight: {
    calculateCost: (weight) => weight * 2.0 + 19.99,
    estimatedDays: 1,
  },
  pickup: {
    calculateCost: () => 0,
    estimatedDays: 0,
  },
};

function getShippingStrategy(method: string): ShippingStrategy {
  const strategy = shippingStrategies[method];
  if (!strategy) throw new Error(`Unknown shipping method: ${method}`);
  return strategy;
}

function calculateShipping(order: Order): number {
  return getShippingStrategy(order.shippingMethod).calculateCost(order.weight);
}

function getEstimatedDays(order: Order): number {
  return getShippingStrategy(order.shippingMethod).estimatedDays;
}
```

### Example 5: Extract Hook (React)

**Before:**
```tsx
function UserProfile() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    fetch("/api/user")
      .then((res) => res.json())
      .then((data) => {
        if (!cancelled) {
          setUser(data);
          setLoading(false);
        }
      })
      .catch((err) => {
        if (!cancelled) {
          setError(err.message);
          setLoading(false);
        }
      });
    return () => { cancelled = true; };
  }, []);

  if (loading) return <Spinner />;
  if (error) return <ErrorMessage message={error} />;
  return <div>{user.name}</div>;
}
```

**After:**
```tsx
function useFetch<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let cancelled = false;
    setLoading(true);
    fetch(url)
      .then((res) => res.json())
      .then((result) => {
        if (!cancelled) {
          setData(result);
          setLoading(false);
        }
      })
      .catch((err) => {
        if (!cancelled) {
          setError(err.message);
          setLoading(false);
        }
      });
    return () => { cancelled = true; };
  }, [url]);

  return { data, loading, error };
}

function UserProfile() {
  const { data: user, loading, error } = useFetch<User>("/api/user");

  if (loading) return <Spinner />;
  if (error) return <ErrorMessage message={error} />;
  return <div>{user.name}</div>;
}
```

---

## Appendix C: Prompt Templates for Local LLM

### Template 1: Identify Code Smells

```
I need you to review the following code for code smells. Check for:
- Long methods (50+ lines)
- Large files (500+ lines)
- Duplicate code
- Deep nesting (3+ levels)
- Long parameter lists (4+)
- Feature envy
- Data clumps
- Primitive obsession
- Dead code
- Unclear naming
- Tight coupling
- Missing abstractions

For each smell found, report:
1. The smell name
2. Location (file, line number, function name)
3. Severity (low / medium / high)
4. Suggested refactoring pattern to apply

Code to review:
<paste code here>
```

### Template 2: Plan a Refactoring

```
I want to refactor the following code. My goal is: <describe goal>.

Please provide:
1. A step-by-step refactoring plan where each step is a single safe transformation.
2. For each step, name the refactoring pattern being applied.
3. Identify any risks or things to test after each step.
4. Identify any prerequisite tests I should write before starting.
5. Estimate the impact on the rest of the codebase (what else needs to change).

Current code:
<paste code here>

Related code that depends on this:
<paste dependent code if available>
```

### Template 3: Review a Refactoring Diff

```
I have refactored some code. Please review my changes for:
1. Correctness: Does the refactored code preserve the original behavior?
2. Completeness: Are there any references to the old structure I missed?
3. Quality: Does the new structure actually improve readability and maintainability?
4. Tests: What new tests should be written for the new structure?
5. Risks: What could go wrong with this change?

Original code:
<paste original>

Refactored code:
<paste refactored>
```

### Template 4: Assess Technical Debt

```
Analyze the following codebase structure and identify the top technical debt items.

For each item, provide:
1. Description of the problem
2. Impact on development velocity (low / medium / high)
3. Risk if not addressed (low / medium / high)
4. Estimated effort to fix (hours / days / weeks)
5. Recommended approach
6. Priority score (impact * risk / effort)

File listing:
<paste file tree>

Key files to inspect:
<paste key file contents>
```

### Template 5: Generate Characterization Tests

```
I need characterization tests for the following legacy code. These tests should
capture the CURRENT behavior, not the desired behavior.

For each function or code path:
1. Write a test for the happy path with typical input.
2. Write tests for edge cases (null, empty, zero, negative, max values).
3. Write tests for error conditions.
4. Note any behavior that seems like a bug (but still test for it).
5. Mark unclear or surprising behavior with a comment.

Code to test:
<paste code here>
```

---

## Appendix D: Technical Debt Prioritization Matrix

Use this matrix to prioritize which refactoring work to do first.

### Impact Score (1-5)

| Score | Description |
|---|---|
| 1 | Cosmetic issue, no effect on velocity or reliability |
| 2 | Minor friction, slightly slows development in one area |
| 3 | Moderate friction, regularly slows development or causes minor bugs |
| 4 | Major friction, blocks features or causes frequent bugs |
| 5 | Critical, causes outages, data loss, or makes development nearly impossible |

### Effort Score (1-5)

| Score | Description |
|---|---|
| 1 | Less than 1 hour, simple rename or extract |
| 2 | 1-4 hours, straightforward restructuring |
| 3 | 1-2 days, moderate restructuring with some test updates |
| 4 | 3-5 days, significant restructuring across multiple modules |
| 5 | 1+ weeks, architectural change requiring coordination |

### Risk Score (1-5)

| Score | Description |
|---|---|
| 1 | No risk, fully covered by tests, isolated change |
| 2 | Low risk, good test coverage, limited blast radius |
| 3 | Moderate risk, partial test coverage, some dependent code |
| 4 | High risk, limited test coverage, many dependents |
| 5 | Very high risk, no tests, core system, many unknown dependents |

### Priority Formula

```
Priority = (Impact * Impact_Weight) / (Effort * Risk)
```

Suggested weights:
- Impact_Weight = 3 (value delivering improvements more)
- Higher score = do first

### Priority Buckets

| Bucket | Criteria | Action |
|---|---|---|
| Do Now | High impact, low effort, low risk | Include in current sprint |
| Plan Soon | High impact, moderate effort, moderate risk | Schedule in next 1-2 sprints |
| Plan Later | Moderate impact, high effort, any risk | Add to backlog with target quarter |
| Reconsider | Low impact, high effort, high risk | Probably not worth doing, revisit if impact increases |
| Quick Wins | Any impact, very low effort, low risk | Do opportunistically during related work |

### Tracking Template

| Item | Description | Impact | Effort | Risk | Priority | Status |
|---|---|---|---|---|---|---|
| | | /5 | /5 | /5 | | Not started / In progress / Done |

---

*This checklist contains 260+ checkpoints. Review it periodically and adapt it to your project's specific needs.*
