> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Universal Codebase Analysis Checklist

**Purpose:** A comprehensive, exhaustive checklist for understanding ANY codebase from scratch. Designed for developers joining a project, performing code reviews, or using local LLMs to analyze unfamiliar codebases. No cloud APIs required — feed this to any local model with the code.

**How to use:** Give your local model this file + the codebase and say:
> "Read the codebase and go through every section of this checklist. Build a complete mental model of how this application works. Report your findings for each section with exact file paths and line numbers."

---

## Table of Contents

1. [Project Identity](#1-project-identity)
2. [Tech Stack & Architecture](#2-tech-stack--architecture)
3. [Directory Structure & Organization](#3-directory-structure--organization)
4. [Entry Points & Bootstrapping](#4-entry-points--bootstrapping)
5. [Routing & Navigation](#5-routing--navigation)
6. [Data Models & Schema](#6-data-models--schema)
7. [State Management](#7-state-management)
8. [Authentication & Authorization](#8-authentication--authorization)
9. [API Layer & Server Communication](#9-api-layer--server-communication)
10. [Database & Storage](#10-database--storage)
11. [Business Logic & Domain](#11-business-logic--domain)
12. [UI Components & Design System](#12-ui-components--design-system)
13. [Forms & Validation](#13-forms--validation)
14. [Error Handling & Edge Cases](#14-error-handling--edge-cases)
15. [Third-Party Integrations](#15-third-party-integrations)
16. [Configuration & Environment](#16-configuration--environment)
17. [Build System & Tooling](#17-build-system--tooling)
18. [Testing Strategy](#18-testing-strategy)
19. [Performance & Optimization](#19-performance--optimization)
20. [Deployment & Infrastructure](#20-deployment--infrastructure)
21. [Code Patterns & Conventions](#21-code-patterns--conventions)
22. [Dependencies & Supply Chain](#22-dependencies--supply-chain)
23. [Documentation & Knowledge Gaps](#23-documentation--knowledge-gaps)
24. [Technical Debt & Code Smells](#24-technical-debt--code-smells)

---

## 1. Project Identity

### 1.1 What Is This?
- [ ] What does this application do in one sentence?
- [ ] Who are the end users? (customers, admins, internal team, public)
- [ ] What problem does it solve?
- [ ] Is it a monolith, microservice, library, CLI tool, or something else?
- [ ] What is the business domain? (e-commerce, fintech, healthcare, education, etc.)

### 1.2 Project Metadata
- [ ] Read `package.json` / `Cargo.toml` / `go.mod` / `requirements.txt` for project name and description
- [ ] What version is the project at?
- [ ] What license is it under?
- [ ] Is there a README? What does it say?
- [ ] Is there a CHANGELOG or release notes?
- [ ] Who are the contributors? (check git log)

### 1.3 Project Maturity
- [ ] How old is the project? (first commit date)
- [ ] How many commits? How active is it?
- [ ] Is it in active development, maintenance mode, or abandoned?
- [ ] What's the commit frequency? (daily, weekly, monthly)
- [ ] Are there open issues or PRs?

---

## 2. Tech Stack & Architecture

### 2.1 Language & Runtime
- [ ] What programming language(s)? What version?
- [ ] What runtime? (Node.js, Deno, Bun, Python, Go, JVM, .NET)
- [ ] Is TypeScript used? How strict? (`tsconfig.json` — strict mode, noImplicitAny)
- [ ] What language features are used? (async/await, generators, decorators, generics)

### 2.2 Framework
- [ ] What framework? (Next.js, Express, Django, Rails, Spring, etc.)
- [ ] What version of the framework?
- [ ] Which framework features are used? (SSR, SSG, ISR, API routes, middleware, server actions)
- [ ] Is the framework used idiomatically or fighting against it?
- [ ] Are there framework-specific conventions followed? (file-based routing, convention over configuration)

### 2.3 Architecture Pattern
- [ ] What architecture pattern? (MVC, MVVM, Clean Architecture, Hexagonal, Serverless)
- [ ] Is there a clear separation of concerns? (UI / business logic / data access)
- [ ] Is there a service layer? Repository pattern? Use cases?
- [ ] How is code organized — by feature, by layer, or mixed?
- [ ] Are there clear boundaries between modules?

### 2.4 Rendering Strategy (Web Apps)
- [ ] Server-side rendering (SSR)?
- [ ] Static site generation (SSG)?
- [ ] Client-side rendering (CSR)?
- [ ] Hybrid? Which pages use which strategy?
- [ ] Streaming / partial hydration?
- [ ] Server components vs client components? (React Server Components)

### 2.5 Communication Patterns
- [ ] REST API? GraphQL? gRPC? WebSockets? Server-Sent Events?
- [ ] Synchronous or asynchronous communication?
- [ ] Message queues? (RabbitMQ, Kafka, Redis Pub/Sub)
- [ ] Real-time features? How implemented?
- [ ] Webhooks? (inbound or outbound)

---

## 3. Directory Structure & Organization

### 3.1 Top-Level Structure
- [ ] List every top-level directory and its purpose
- [ ] Is the structure framework-conventional or custom?
- [ ] Where is source code vs config vs build output vs tests?
- [ ] Are there monorepo packages? (`packages/`, `apps/`, `libs/`)
- [ ] Is there a `src/` directory or is code at root?

### 3.2 Key Directories
- [ ] Where are pages/routes defined?
- [ ] Where are components/UI elements?
- [ ] Where is business logic?
- [ ] Where are API routes/controllers?
- [ ] Where are database models/schemas?
- [ ] Where are utilities/helpers?
- [ ] Where are types/interfaces?
- [ ] Where are tests?
- [ ] Where is configuration?
- [ ] Where are static assets?
- [ ] Where are styles?

### 3.3 File Naming Conventions
- [ ] What case is used? (camelCase, PascalCase, kebab-case, snake_case)
- [ ] Are there naming patterns? (`*.test.ts`, `*.spec.ts`, `*.module.ts`, `*.service.ts`)
- [ ] Do file names match export names?
- [ ] Is there an index file pattern? (barrel exports)
- [ ] Are there co-located files? (component + test + styles in same folder)

---

## 4. Entry Points & Bootstrapping

### 4.1 Application Entry
- [ ] What is the main entry point? (`main.ts`, `index.ts`, `app.ts`, `server.ts`)
- [ ] What happens on startup? (database connection, middleware registration, server listen)
- [ ] Is there an initialization sequence? What order?
- [ ] Are there multiple entry points? (web server, worker, CLI, cron)

### 4.2 Middleware & Plugins
- [ ] What middleware is registered? In what order?
- [ ] Global middleware vs route-specific middleware?
- [ ] Auth middleware — where does it run?
- [ ] Logging middleware?
- [ ] Error handling middleware?
- [ ] CORS configuration?

### 4.3 Layout & Wrapping (Frontend)
- [ ] What is the root layout/component?
- [ ] What providers wrap the app? (theme, auth, state, query client)
- [ ] Is there a global error boundary?
- [ ] What scripts are loaded globally?
- [ ] What CSS/styles are loaded globally?

---

## 5. Routing & Navigation

### 5.1 Route Definitions
- [ ] List every route/page in the application
- [ ] For each route: what component/handler does it render?
- [ ] Are routes file-based or config-based?
- [ ] Are there dynamic routes? (`[id]`, `:id`, `{slug}`)
- [ ] Are there catch-all routes? (`[...slug]`, `*`)
- [ ] Are there route groups or layouts? (nested routing)

### 5.2 Route Protection
- [ ] Which routes are public?
- [ ] Which routes require authentication?
- [ ] Which routes require specific roles/permissions?
- [ ] How is route protection implemented? (middleware, layout, HOC, guard)
- [ ] What happens on unauthorized access? (redirect, 403, login page)

### 5.3 Navigation Patterns
- [ ] How do users navigate between pages? (links, programmatic navigation)
- [ ] Is there a navigation menu/sidebar? Where is it defined?
- [ ] Are there breadcrumbs?
- [ ] Is there deep linking support?
- [ ] How is the active route indicated in the UI?

### 5.4 API Routes
- [ ] List every API endpoint
- [ ] For each: HTTP method, path, handler file, auth requirement
- [ ] Are there API route groups or prefixes?
- [ ] Is there API versioning?
- [ ] What is the response format? (JSON, XML, HTML)

---

## 6. Data Models & Schema

### 6.1 Database Schema
- [ ] What are the main entities/collections/tables?
- [ ] For each entity: what fields does it have? What types?
- [ ] What are the relationships between entities? (1:1, 1:N, N:M)
- [ ] Are there indexes? On which fields?
- [ ] Is there a schema definition file? (Prisma schema, Mongoose models, SQL migrations)
- [ ] Are there migration files? What's the migration history?

### 6.2 TypeScript Types & Interfaces
- [ ] Where are types defined? (inline, separate files, shared types folder)
- [ ] Are database models typed?
- [ ] Are API request/response types defined?
- [ ] Are component props typed?
- [ ] Is there a shared types package? (for monorepos)
- [ ] Are there enums? Where and what for?

### 6.3 Data Flow
- [ ] How does data flow from database to UI?
- [ ] How does data flow from user input to database?
- [ ] Are there data transformation layers? (DTOs, serializers, mappers)
- [ ] Where is data validated? (client, server, or both)
- [ ] Where is data sanitized?
- [ ] Are there data aggregation or computation layers?

---

## 7. State Management

### 7.1 Server State
- [ ] How is server data fetched? (fetch, axios, SWR, React Query, tRPC)
- [ ] Is there caching? What strategy? (stale-while-revalidate, TTL)
- [ ] How is loading state handled?
- [ ] How is error state handled?
- [ ] Is there optimistic updating?
- [ ] Is there pagination? Infinite scroll? Cursor-based?
- [ ] How is data refetched/invalidated after mutations?

### 7.2 Client State
- [ ] What state management library? (useState, Redux, Zustand, Jotai, Context, Signals)
- [ ] Is there a global store? What's in it?
- [ ] Is state co-located with components or centralized?
- [ ] Are there state machines? (XState)
- [ ] How is form state managed?

### 7.3 URL State
- [ ] Are query parameters used for state? (filters, pagination, search)
- [ ] Is there URL-based state synchronization?
- [ ] Is browser history managed correctly? (back button works)
- [ ] Are deep links supported?

### 7.4 Persistent State
- [ ] Is anything stored in localStorage/sessionStorage?
- [ ] Are there cookies used for state? What for?
- [ ] Is there IndexedDB usage?
- [ ] How is persistent state cleared/reset?

---

## 8. Authentication & Authorization

### 8.1 Auth Flow
- [ ] What authentication method? (session, JWT, OAuth, Firebase Auth, etc.)
- [ ] Trace the complete login flow step by step
- [ ] Trace the complete logout flow
- [ ] How are auth tokens stored? (cookie, localStorage, memory)
- [ ] How are tokens refreshed?
- [ ] What happens when a token expires?

### 8.2 User Model
- [ ] What user data is stored? Where?
- [ ] What roles/permissions exist?
- [ ] How are roles assigned?
- [ ] Is there an admin user concept?
- [ ] How is the current user accessed in code? (context, hook, middleware)

### 8.3 Auth Guards
- [ ] How are routes protected? (middleware, HOC, layout)
- [ ] How are API endpoints protected?
- [ ] How are server actions protected?
- [ ] Is there row-level security? (user can only access own data)

---

## 9. API Layer & Server Communication

### 9.1 API Client
- [ ] How are API calls made? (fetch, axios, custom wrapper)
- [ ] Is there a centralized API client?
- [ ] How are headers set? (auth tokens, content-type)
- [ ] How are errors handled globally?
- [ ] Is there request/response interceptor?
- [ ] Is there retry logic?

### 9.2 Server Actions (Next.js / Remix / SvelteKit)
- [ ] Which server actions exist?
- [ ] What does each one do?
- [ ] Which are public vs authenticated?
- [ ] How is validation handled in server actions?
- [ ] How are errors returned from server actions?

### 9.3 API Design
- [ ] Is the API RESTful? How closely does it follow REST conventions?
- [ ] What status codes are used?
- [ ] Is there consistent error format?
- [ ] Is there pagination? How?
- [ ] Is there filtering/sorting? How?
- [ ] Is there rate limiting? How is it communicated to clients?

---

## 10. Database & Storage

### 10.1 Database
- [ ] What database? (PostgreSQL, MySQL, MongoDB, Firestore, DynamoDB, SQLite)
- [ ] How is the database connection managed? (connection pool, singleton)
- [ ] Is there an ORM? (Prisma, Drizzle, TypeORM, Mongoose, Sequelize)
- [ ] How are queries written? (ORM methods, raw SQL, query builder)
- [ ] Are there database transactions used? Where?
- [ ] Is there read replica usage?

### 10.2 File Storage
- [ ] Where are files stored? (local disk, S3, GCS, Firebase Storage, Cloudinary)
- [ ] How are files uploaded? (direct upload, presigned URL, server proxy)
- [ ] How are files served? (CDN, signed URL, public URL)
- [ ] Is there file processing? (image resize, PDF generation)
- [ ] What file types are accepted?
- [ ] What is the file size limit?

### 10.3 Caching
- [ ] Is there a cache layer? (Redis, Memcached, in-memory)
- [ ] What is cached? (queries, sessions, API responses, computed values)
- [ ] What is the cache invalidation strategy?
- [ ] Are there cache warming strategies?
- [ ] Is there edge/CDN caching?

---

## 11. Business Logic & Domain

### 11.1 Core Workflows
- [ ] What are the main user workflows? Trace each one end-to-end
- [ ] What is the happy path for each workflow?
- [ ] What are the error/edge cases for each workflow?
- [ ] Where is business logic implemented? (server actions, API routes, service layer, client)
- [ ] Are there business rules that aren't obvious from the code? (check comments, docs)

### 11.2 Domain Concepts
- [ ] What are the key domain objects? (User, Order, Product, etc.)
- [ ] What are the relationships between domain objects?
- [ ] What are the domain events? (OrderPlaced, PaymentReceived, etc.)
- [ ] Is there domain-specific terminology? What does it mean?
- [ ] Are there domain-specific calculations or algorithms?

### 11.3 External Dependencies
- [ ] What external services does the app depend on?
- [ ] What happens if each external service is down?
- [ ] Are there fallback mechanisms?
- [ ] Are there retry mechanisms?
- [ ] What are the SLAs/rate limits of external services?

---

## 12. UI Components & Design System

### 12.1 Component Library
- [ ] Is there a UI component library? (shadcn, MUI, Ant Design, Chakra, custom)
- [ ] Where are shared components defined?
- [ ] Is there a component hierarchy? (atoms, molecules, organisms)
- [ ] Are components reusable or page-specific?
- [ ] Are components well-typed? (props interfaces)

### 12.2 Styling
- [ ] What styling approach? (CSS Modules, Tailwind, styled-components, CSS-in-JS, SCSS)
- [ ] Is there a design token system? (colors, spacing, typography)
- [ ] Is there a theme? Is dark mode supported?
- [ ] Is the styling consistent across the app?
- [ ] Are there responsive breakpoints? What are they?

### 12.3 Layout
- [ ] What layout components exist? (Header, Footer, Sidebar, Container)
- [ ] How are layouts shared across pages?
- [ ] Is the layout responsive?
- [ ] Are there different layouts for different sections? (public, admin, auth)

### 12.4 Accessibility
- [ ] Are semantic HTML elements used?
- [ ] Are ARIA labels present on interactive elements?
- [ ] Is keyboard navigation supported?
- [ ] Are color contrast ratios sufficient?
- [ ] Is there screen reader support?
- [ ] Are form labels associated with inputs?

---

## 13. Forms & Validation

### 13.1 Form Implementation
- [ ] What form library? (React Hook Form, Formik, native, custom)
- [ ] How is form state managed?
- [ ] How are form errors displayed?
- [ ] Is there form-level and field-level validation?
- [ ] How is form submission handled? (API call, server action, form action)
- [ ] Is there loading state during submission?
- [ ] Is double-submit prevented?

### 13.2 Validation Rules
- [ ] Where are validation rules defined? (client, server, shared)
- [ ] Is there a validation library? (Zod, Yup, Joi, class-validator)
- [ ] Are required fields enforced?
- [ ] Are field formats validated? (email, phone, URL, date)
- [ ] Are field lengths validated?
- [ ] Are custom validation rules present? What do they check?

### 13.3 File Uploads in Forms
- [ ] How are file inputs handled?
- [ ] Is there drag-and-drop support?
- [ ] Is there file preview before upload?
- [ ] Is there upload progress indication?
- [ ] How are upload errors handled?

---

## 14. Error Handling & Edge Cases

### 14.1 Error Boundaries
- [ ] Is there a global error boundary? (React Error Boundary, try-catch)
- [ ] Are there component-level error boundaries?
- [ ] What does the user see when an error occurs?
- [ ] Is there a fallback UI?
- [ ] Are errors reported to a monitoring service?

### 14.2 API Error Handling
- [ ] How are API errors handled? (global interceptor, per-request)
- [ ] Is there a consistent error format?
- [ ] Are network errors handled? (offline, timeout)
- [ ] Are 401/403 errors handled? (redirect to login)
- [ ] Are 429 errors handled? (rate limit, retry)
- [ ] Are 500 errors handled? (show error page)

### 14.3 Edge Cases
- [ ] What happens with empty data? (no results, empty list)
- [ ] What happens with very long data? (overflow, truncation)
- [ ] What happens with special characters in input?
- [ ] What happens with concurrent users?
- [ ] What happens when JavaScript is disabled?
- [ ] What happens on slow connections?

---

## 15. Third-Party Integrations

### 15.1 Integration Inventory
- [ ] List every third-party service/API used
- [ ] For each: what is it used for? Where is it configured? Where is it called?
- [ ] What are the API keys/credentials needed?
- [ ] What are the rate limits?
- [ ] What is the pricing model?
- [ ] Is there a sandbox/test mode?

### 15.2 Integration Patterns
- [ ] How are API keys stored? (env vars, secret manager)
- [ ] Is there error handling for third-party failures?
- [ ] Is there retry logic?
- [ ] Is there a fallback if the service is down?
- [ ] Are webhooks used? How are they verified?
- [ ] Is there idempotency handling?

### 15.3 SDKs & Libraries
- [ ] What SDKs are used? (AWS SDK, Firebase SDK, Stripe SDK, etc.)
- [ ] Are SDK versions up to date?
- [ ] Are SDKs initialized correctly? (singleton, lazy initialization)
- [ ] Are SDK calls wrapped in try-catch?

---

## 16. Configuration & Environment

### 16.1 Environment Variables
- [ ] List every environment variable used
- [ ] For each: what is it? Is it required? What's the default?
- [ ] Which are public (exposed to client)? Which are server-only?
- [ ] Is there an `.env.example` or documentation of required vars?
- [ ] Are there different configs for dev/staging/production?

### 16.2 Configuration Files
- [ ] List every config file and its purpose
- [ ] `tsconfig.json` — compiler options, path aliases
- [ ] `next.config.ts` / `vite.config.ts` / framework config
- [ ] `package.json` — scripts, dependencies
- [ ] `.eslintrc` / `.prettierrc` — code style
- [ ] `.gitignore` — what's excluded
- [ ] `Dockerfile` / `docker-compose.yml` — containerization
- [ ] CI/CD config (`.github/workflows/`, `Jenkinsfile`, etc.)

### 16.3 Feature Flags
- [ ] Are there feature flags? Where are they defined?
- [ ] How are they toggled? (env var, database, third-party service)
- [ ] Are there stale feature flags that should be removed?

---

## 17. Build System & Tooling

### 17.1 Build Process
- [ ] What is the build command? What does it do?
- [ ] What bundler? (Webpack, Vite, Turbopack, esbuild, Rollup)
- [ ] What is the build output? Where does it go?
- [ ] How long does the build take?
- [ ] Are there build-time optimizations? (tree-shaking, code splitting, minification)

### 17.2 Development Tools
- [ ] What is the dev server command?
- [ ] Is there hot module replacement (HMR)?
- [ ] Are there code generators? (scaffolding, codegen)
- [ ] What linter is used? What rules?
- [ ] What formatter is used?
- [ ] Are there pre-commit hooks? (husky, lint-staged)

### 17.3 Scripts
- [ ] List every npm/package script and what it does
- [ ] Which scripts are for development?
- [ ] Which scripts are for building?
- [ ] Which scripts are for testing?
- [ ] Which scripts are for deployment?
- [ ] Are there any custom scripts? What do they do?

---

## 18. Testing Strategy

### 18.1 Test Types Present
- [ ] Unit tests? Where? What framework? (Jest, Vitest, Mocha)
- [ ] Integration tests? What do they cover?
- [ ] End-to-end tests? What framework? (Playwright, Cypress, Selenium)
- [ ] API tests? How are they structured?
- [ ] Snapshot tests? For what components?
- [ ] Performance tests?

### 18.2 Test Quality
- [ ] What is the test coverage? (check coverage reports if available)
- [ ] Are critical paths tested? (auth, payment, data mutation)
- [ ] Are edge cases tested?
- [ ] Are error paths tested?
- [ ] Are tests reliable? (no flaky tests)
- [ ] How long does the test suite take?

### 18.3 Test Infrastructure
- [ ] How are tests run? (command, CI pipeline)
- [ ] Is there a test database/environment?
- [ ] Are there test fixtures/factories?
- [ ] Are there mocks? What is mocked?
- [ ] Is there test data seeding?

---

## 19. Performance & Optimization

### 19.1 Loading Performance
- [ ] What is the bundle size? (check build output)
- [ ] Is there code splitting? (lazy loading, dynamic imports)
- [ ] Are images optimized? (next/image, srcset, WebP, lazy loading)
- [ ] Are fonts optimized? (font-display, preload, subset)
- [ ] Is there a CDN for static assets?
- [ ] What is the Time to First Byte (TTFB)?
- [ ] What is the Largest Contentful Paint (LCP)?

### 19.2 Runtime Performance
- [ ] Are there expensive computations? Are they memoized?
- [ ] Are there unnecessary re-renders? (React: useMemo, useCallback, React.memo)
- [ ] Are lists virtualized? (for large datasets)
- [ ] Are there memory leaks? (event listeners, timers, subscriptions not cleaned up)
- [ ] Are database queries optimized? (N+1 problem, missing indexes)

### 19.3 Network Performance
- [ ] Are API calls batched where possible?
- [ ] Is there data prefetching?
- [ ] Are responses compressed? (gzip, brotli)
- [ ] Is there a service worker? For what?
- [ ] Are WebSocket connections managed efficiently?

---

## 20. Deployment & Infrastructure

### 20.1 Deployment
- [ ] Where is it deployed? (Vercel, AWS, GCP, Azure, self-hosted)
- [ ] How is it deployed? (CI/CD pipeline, manual, git push)
- [ ] Is there a staging environment?
- [ ] How are environment variables managed in production?
- [ ] How is the database managed? (hosted, self-managed, serverless)
- [ ] Is there a rollback mechanism?

### 20.2 Infrastructure
- [ ] Is it containerized? (Docker)
- [ ] Is there orchestration? (Kubernetes, ECS)
- [ ] Is there auto-scaling?
- [ ] What is the expected load?
- [ ] Is there a CDN?
- [ ] Is there a load balancer?

### 20.3 Monitoring
- [ ] Is there application monitoring? (Sentry, DataDog, New Relic)
- [ ] Is there infrastructure monitoring?
- [ ] Is there log aggregation? (CloudWatch, ELK, Loki)
- [ ] Are there alerts configured?
- [ ] Is there uptime monitoring?

---

## 21. Code Patterns & Conventions

### 21.1 Code Style
- [ ] Is there a consistent coding style?
- [ ] Are there style guides or contributing docs?
- [ ] Is there linting enforced? What rules?
- [ ] Is there formatting enforced? (Prettier config)
- [ ] Are imports organized consistently?

### 21.2 Design Patterns Used
- [ ] Singleton? Where?
- [ ] Factory? Where?
- [ ] Observer/Event Emitter? Where?
- [ ] Strategy? Where?
- [ ] Repository pattern? Where?
- [ ] Dependency injection? How?
- [ ] Higher-order components/functions? Where?
- [ ] Custom hooks? What do they abstract?
- [ ] Middleware pattern? Where?
- [ ] Builder pattern? Where?

### 21.3 Error Patterns
- [ ] How are errors created? (custom error classes, error codes)
- [ ] How are errors propagated? (throw, return, callback)
- [ ] How are errors logged?
- [ ] Are there error recovery mechanisms?
- [ ] Is there graceful degradation?

### 21.4 Async Patterns
- [ ] Promises, async/await, or callbacks?
- [ ] How are concurrent operations handled? (Promise.all, Promise.race)
- [ ] How are retries implemented?
- [ ] How are timeouts handled?
- [ ] Is there queue/worker processing?

---

## 22. Dependencies & Supply Chain

### 22.1 Dependency Audit
- [ ] How many dependencies? (direct and transitive)
- [ ] Are there outdated dependencies? (`npm outdated`)
- [ ] Are there vulnerable dependencies? (`npm audit`)
- [ ] Are there unused dependencies?
- [ ] Are there duplicate dependencies? (different versions of same package)
- [ ] What is the total install size?

### 22.2 Key Dependencies
- [ ] List the 10 most important dependencies
- [ ] For each: what does it do? Is it well-maintained? Are there alternatives?
- [ ] Are any dependencies deprecated?
- [ ] Are any dependencies unmaintained? (no commits in 1+ year)
- [ ] Could any dependency be replaced with native APIs?

---

## 23. Documentation & Knowledge Gaps

### 23.1 Existing Documentation
- [ ] README quality — does it explain setup, usage, architecture?
- [ ] Are there inline comments? Are they helpful or stale?
- [ ] Are there JSDoc/TSDoc comments on functions?
- [ ] Is there an API documentation? (Swagger, OpenAPI)
- [ ] Is there architectural documentation? (diagrams, ADRs)
- [ ] Are there runbooks for common operations?

### 23.2 Knowledge Gaps
- [ ] What parts of the code are unclear?
- [ ] What business rules are implicit (not documented)?
- [ ] Are there magic numbers or magic strings? What do they mean?
- [ ] Are there abbreviations that aren't obvious?
- [ ] What decisions were made and why? (check git commit messages)

### 23.3 Onboarding Gaps
- [ ] Can a new developer set up the project from the README?
- [ ] Are all environment variables documented?
- [ ] Are external service accounts documented?
- [ ] Is the deployment process documented?
- [ ] Are there gotchas or tribal knowledge that should be written down?

---

## 24. Technical Debt & Code Smells

### 24.1 Code Smells
- [ ] Functions longer than 50 lines?
- [ ] Files longer than 500 lines?
- [ ] Deeply nested conditionals (3+ levels)?
- [ ] Duplicated code blocks?
- [ ] God objects/classes? (doing too many things)
- [ ] Feature envy? (function uses another module's data more than its own)
- [ ] Dead code? (unused functions, unreachable branches)
- [ ] Commented-out code blocks?
- [ ] TODO/FIXME/HACK comments?

### 24.2 Architecture Smells
- [ ] Circular dependencies?
- [ ] Tight coupling between modules?
- [ ] Leaky abstractions?
- [ ] Inconsistent patterns across the codebase?
- [ ] Business logic in UI components?
- [ ] Database queries in UI components?
- [ ] Over-engineering? (unnecessary abstractions for simple problems)
- [ ] Under-engineering? (missing abstractions for complex problems)

### 24.3 Maintenance Risks
- [ ] Single point of knowledge? (only one person understands a part)
- [ ] Fragile tests? (break on unrelated changes)
- [ ] Tightly coupled to specific vendors? (hard to migrate)
- [ ] Hardcoded values that should be configurable?
- [ ] Deprecated API usage?
- [ ] EOL runtime/framework version?

---

## Appendix A: Quick Commands for Codebase Exploration

```bash
# Project overview
cat package.json | head -20
ls -la
find . -name "*.ts" -o -name "*.tsx" | head -50
wc -l $(find . -name "*.ts" -o -name "*.tsx" -not -path "*/node_modules/*") | tail -1

# Dependency overview
cat package.json | grep -A 100 '"dependencies"' | head -50
cat package.json | grep -A 50 '"devDependencies"' | head -50
npm outdated 2>/dev/null || pnpm outdated 2>/dev/null
npm audit 2>/dev/null || pnpm audit 2>/dev/null

# Find entry points
find . -name "page.tsx" -o -name "route.ts" -not -path "*/node_modules/*"
find . -name "layout.tsx" -not -path "*/node_modules/*"

# Find all API routes
find . -path "*/api/*" -name "route.ts" -not -path "*/node_modules/*"

# Find all server actions
grep -rn '"use server"' --include="*.ts" --include="*.tsx" .

# Find all client components
grep -rn '"use client"' --include="*.ts" --include="*.tsx" .

# Find all environment variable usage
grep -rn "process\.env\." --include="*.ts" --include="*.tsx" . | grep -v node_modules

# Find all exports
grep -rn "^export " --include="*.ts" --include="*.tsx" . | grep -v node_modules | head -50

# Find all database calls
grep -rn "\.collection\|\.findOne\|\.find(\|\.query\|prisma\." --include="*.ts" . | grep -v node_modules

# Find all fetch/API calls
grep -rn "fetch(\|axios\.\|\.get(\|\.post(" --include="*.ts" --include="*.tsx" . | grep -v node_modules

# Find TODO/FIXME/HACK
grep -rn "TODO\|FIXME\|HACK\|XXX\|TEMP" --include="*.ts" --include="*.tsx" . | grep -v node_modules

# Find large files
find . -name "*.ts" -o -name "*.tsx" | grep -v node_modules | xargs wc -l | sort -rn | head -20

# Git history
git log --oneline -20
git shortlog -sn
git log --since="1 month ago" --oneline
```

## Appendix B: Prompt Template for Local LLM Analysis

```
You are a senior software engineer doing a thorough code review of an unfamiliar 
codebase. You have full access to the source code.

Your task:
1. Read every file in the codebase systematically
2. Go through the CODEBASE-ANALYSIS.md checklist section by section
3. For each section, find the relevant code and document your findings
4. Build a complete mental model of how the application works

Output format for each section:
## [Section Name]
### Findings
- [Finding with file path and line reference]
### Questions
- [Anything unclear that needs clarification]
### Concerns
- [Code smells, potential bugs, improvement opportunities]

Priority order:
1. Project identity and tech stack (sections 1-2)
2. Entry points, routing, and data flow (sections 4-6)
3. Authentication and API layer (sections 8-9)
4. Business logic and integrations (sections 11, 15)
5. Everything else

Be specific: always cite file paths and line numbers.
Be honest: if something is unclear, say so.
Be constructive: suggest improvements where you see opportunities.
```

## Appendix C: Architecture Diagram Template

Use this structure to document the architecture after analysis:

```
## System Context
[What the system is, who uses it, what external systems it talks to]

## Container Diagram
[Web app, API server, database, file storage, external services]

## Component Diagram
[Key modules/packages and their responsibilities]

## Data Flow
[How data moves through the system for key workflows]

## Key Decisions
[Why things are the way they are — technology choices, architecture choices]

## Risks & Debt
[What could break, what needs attention, what should be refactored]
```
