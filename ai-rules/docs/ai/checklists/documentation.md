> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Project Documentation Checklist

**Purpose:** A single, exhaustive checklist to generate complete onboarding documentation for ANY codebase. Designed for new developers joining a project, and optimized for use with local LLMs (Ollama, LM Studio, llama.cpp) or cloud AIs (Claude, ChatGPT, Gemini). Feed this file + the codebase to any model and it should produce a complete `Documentation.md` without missing a single point.

**How to use:** Give your model this file + the codebase and say:
> "Read the entire codebase and go through every section of this checklist in order. For each bullet, write the actual answer based on what you find in the code — do not skip any item. If something is not present, write `Not found` and explain where you looked. Use exact file paths and line numbers wherever possible. Produce the final output as a single Markdown file named `Documentation.md` with the exact section headings below."

**Output contract for the AI:**
- Keep the section order identical to this checklist.
- Never omit a heading — if empty, write `Not applicable` or `Not found`.
- Use fenced code blocks for commands, env vars, folder trees, and config snippets.
- Reference files using relative paths from the project root.
- At the end, list any open questions the AI could not answer from the code alone.

---

## Table of Contents

1. [Project Name & Client](#1-project-name--client)
2. [Description & Key Features](#2-description--key-features)
3. [Target Users & Tech Stack](#3-target-users--tech-stack)
4. [Setup and Installation Guide](#4-setup-and-installation-guide)
5. [Environment Variables & Database](#5-environment-variables--database)
6. [Folder Structure](#6-folder-structure)
7. [Authentication & Role-Based Access](#7-authentication--role-based-access)
8. [Page / Module & API Documentation](#8-page--module--api-documentation)
9. [Deployment Guide](#9-deployment-guide)
10. [Third-Party Integrations](#10-third-party-integrations)
11. [Branches & Repository Links](#11-branches--repository-links)
12. [Open Questions & Knowledge Gaps](#12-open-questions--knowledge-gaps)

---

## 1. Project Name & Client

### 1.1 Project Identity
- [ ] **Project Name:** (from `package.json`, `README.md`, or repo name)
- [ ] **Internal / Codename:** (if different from the public name)
- [ ] **Version:** (current version from `package.json` / `VERSION` file)
- [ ] **Status:** (active development, maintenance, legacy, MVP, production)
- [ ] **Start date / first commit date**

### 1.2 Client Information
- [ ] **Client / Company Name:**
- [ ] **Client Industry / Domain:** (e-commerce, healthcare, fintech, edtech, SaaS, etc.)
- [ ] **Client Website / Product URL:**
- [ ] **Point of Contact (client side):** (name, role — only if documented in repo)
- [ ] **Project Manager / Tech Lead (internal):** (only if documented in repo)
- [ ] **Is this a white-label / multi-tenant product?**

---

## 2. Description & Key Features

### 2.1 Description
- [ ] **One-line elevator pitch:** What does this application do in a single sentence?
- [ ] **Long description:** 2–3 paragraphs explaining the problem it solves, the value it delivers, and the core user journey.
- [ ] **Business domain and context**
- [ ] **Is it a monolith, microservice, library, mobile app, CLI, or hybrid?**

### 2.2 Key Features
List every major feature with a 1-line description. Group by module if possible.

- [ ] **Core features:** (the features the product cannot ship without)
- [ ] **Secondary features:** (nice-to-haves already built)
- [ ] **Admin / back-office features**
- [ ] **Reporting / analytics features**
- [ ] **Notifications / communication features** (email, SMS, push, in-app)
- [ ] **Payment / billing features**
- [ ] **Search / filtering / export capabilities**
- [ ] **Internationalization / localization support**
- [ ] **Accessibility features**
- [ ] **Upcoming / in-progress features** (from TODOs, feature flags, branches)

---

## 3. Target Users & Tech Stack

### 3.1 Target Users
- [ ] **Primary user persona(s):** (e.g., end customer, store owner, doctor, student)
- [ ] **Secondary user persona(s):** (e.g., admin, support staff, content editor)
- [ ] **Expected scale:** (number of users, requests/day, concurrent users — if documented)
- [ ] **Device targets:** (desktop, tablet, mobile web, native iOS/Android)
- [ ] **Browser support matrix:** (from `browserslist`, `.browserslistrc`, or README)
- [ ] **Geographical region / language support**

### 3.2 Tech Stack

#### Frontend
- [ ] **Framework:** (React, Next.js, Vue, Nuxt, Angular, Svelte, etc.) + version
- [ ] **Language:** (TypeScript / JavaScript) + strict mode?
- [ ] **Styling:** (Tailwind, CSS Modules, styled-components, SCSS, MUI, Chakra, Shadcn, Bootstrap)
- [ ] **State management:** (Redux, Zustand, Pinia, Context, Recoil, Jotai, MobX)
- [ ] **Data fetching:** (React Query, SWR, RTK Query, Apollo, fetch wrapper)
- [ ] **Form library:** (React Hook Form, Formik, VeeValidate) + validation (Zod, Yup)
- [ ] **Routing:** (Next.js App/Pages Router, React Router, TanStack Router, Vue Router)
- [ ] **Build tool:** (Vite, Webpack, Turbopack, Rollup, esbuild, Parcel)
- [ ] **Package manager:** (npm, yarn, pnpm, bun) + lockfile present?
- [ ] **Node version:** (from `.nvmrc`, `engines` field, or `Dockerfile`)

#### Backend
- [ ] **Runtime / Language:** (Node.js, Python, Go, Rust, Java, .NET, PHP, Ruby)
- [ ] **Framework:** (Express, Fastify, NestJS, Django, FastAPI, Laravel, Spring, etc.)
- [ ] **API style:** (REST, GraphQL, tRPC, gRPC, WebSocket)
- [ ] **ORM / DB client:** (Prisma, Drizzle, TypeORM, Sequelize, SQLAlchemy, Mongoose)
- [ ] **Validation:** (Zod, Joi, class-validator, Pydantic)
- [ ] **Background jobs / queues:** (BullMQ, Celery, Sidekiq, Agenda, Temporal)
- [ ] **Caching:** (Redis, Memcached, in-memory)
- [ ] **File storage:** (S3, Cloudinary, Firebase Storage, local disk)

#### Database
- [ ] **Primary database:** (PostgreSQL, MySQL, MongoDB, SQLite, etc.) + version
- [ ] **Secondary databases:** (Redis, Elasticsearch, ClickHouse, DynamoDB)
- [ ] **Migration tool:** (Prisma Migrate, Flyway, Alembic, Knex, Liquibase)

#### DevOps / Infra
- [ ] **Containerization:** (Docker, docker-compose) + file paths
- [ ] **Orchestration:** (Kubernetes, ECS, Nomad — if any)
- [ ] **CI/CD:** (GitHub Actions, GitLab CI, CircleCI, Jenkins) + workflow files
- [ ] **Hosting provider:** (Vercel, Netlify, AWS, GCP, Azure, Render, Railway, DO)
- [ ] **Monitoring / logging:** (Sentry, Datadog, New Relic, LogRocket, CloudWatch)
- [ ] **CDN:** (Cloudflare, AWS CloudFront, Vercel Edge)

---

## 4. Setup and Installation Guide

Document the exact sequence a brand-new developer must follow on a fresh machine to run the project locally.

### 4.1 Prerequisites
- [ ] **OS compatibility:** (macOS, Linux, Windows/WSL)
- [ ] **Required tools and versions:**
  ```
  Node.js vX.Y.Z
  pnpm / npm / yarn vX.Y.Z
  Docker + Docker Compose
  Database engine (Postgres X, MongoDB Y)
  Other CLIs (e.g., Supabase CLI, Firebase CLI, AWS CLI)
  ```
- [ ] **Required accounts / access:** (GitHub org, cloud provider, third-party dashboards)
- [ ] **SSH keys / VPN / SSO requirements**

### 4.2 Clone and Install
```bash
# Clone
git clone <repo-url>
cd <project-folder>

# Install dependencies
<package-manager> install

# Copy env
cp .env.example .env.local
```
- [ ] Exact clone command
- [ ] Exact install command (per app / package in a monorepo)
- [ ] Any post-install steps (husky, prepare scripts, codegen)

### 4.3 Database Setup
- [ ] How to start the DB locally (Docker compose / local install)
- [ ] How to run migrations: `<command>`
- [ ] How to seed data: `<command>`
- [ ] How to reset DB: `<command>`
- [ ] Default test credentials / seeded users

### 4.4 Running the Project
- [ ] **Start dev server:** `<command>`
- [ ] **Start backend (if separate):** `<command>`
- [ ] **Start workers / queues:** `<command>`
- [ ] **Default local URLs:** (frontend, backend, db admin, mailhog, etc.)
- [ ] **Default ports used**

### 4.5 Common Scripts
List every script in `package.json` / `Makefile` / `justfile` with a one-line description.
```
dev        — start local dev server
build      — production build
start      — run production build
lint       — run linter
test       — run unit tests
test:e2e   — run end-to-end tests
format     — run prettier
db:migrate — apply migrations
db:seed    — seed database
```

### 4.6 Troubleshooting
- [ ] Known first-run issues and fixes
- [ ] Port conflicts and how to change them
- [ ] Cache/clean commands (`rm -rf node_modules .next`, `docker volume prune`)

---

## 5. Environment Variables & Database

### 5.1 Environment Variables
Document **every** env var in use. Read `.env.example`, `.env.*`, `config/`, and any runtime reference like `process.env.X` / `import.meta.env.X`.

| Variable | Required | Scope (FE/BE) | Example / Format | Purpose | Where to get it |
|---|---|---|---|---|---|
| `DATABASE_URL` | yes | BE | `postgres://...` | Main DB connection | DevOps |
| `NEXT_PUBLIC_API_URL` | yes | FE | `https://api...` | API base URL | Deployment config |
| `JWT_SECRET` | yes | BE | random 64-char | Auth token signing | 1Password / vault |
| ... | ... | ... | ... | ... | ... |

- [ ] **Secrets storage location:** (1Password, Doppler, Vault, AWS Secrets Manager, .env in repo)
- [ ] **How envs differ between local / staging / production**
- [ ] **How to add a new env var** (where to update: `.env.example`, deployment dashboard, CI secrets)

### 5.2 Database
- [ ] **Engine + version**
- [ ] **Hosting:** (RDS, Supabase, Neon, PlanetScale, Atlas, self-hosted)
- [ ] **Schema overview:** main tables/collections and their relationships (ER diagram if available)
- [ ] **Migration strategy:** (auto-migrate vs manual, rollback policy)
- [ ] **Seed data and fixtures**
- [ ] **Backup policy:** (frequency, retention, restore procedure)
- [ ] **Access model:** (prod read-only access, who has write, bastion host?)
- [ ] **Connection pooling:** (PgBouncer, Prisma Accelerate, built-in)

---

## 6. Folder Structure

Provide a tree of the top 2–3 levels with a one-line description of each folder's purpose.

```
project-root/
├── apps/                  # (monorepo) individual deployable apps
│   ├── web/               # Next.js frontend
│   └── api/               # Node backend
├── packages/              # (monorepo) shared libraries
├── src/
│   ├── components/        # reusable UI components
│   ├── pages/ | app/      # routes
│   ├── hooks/             # React hooks
│   ├── lib/               # utilities, clients, helpers
│   ├── services/          # API / domain services
│   ├── store/             # state management
│   ├── styles/            # global CSS / themes
│   └── types/             # TypeScript types
├── public/                # static assets
├── prisma/ | migrations/  # DB schema + migrations
├── tests/                 # unit / integration / e2e tests
├── scripts/               # build & ops scripts
├── .github/               # CI workflows
└── docs/                  # project documentation
```

- [ ] Is it a monorepo? What tool? (Turborepo, Nx, pnpm workspaces, Lerna)
- [ ] Naming conventions (PascalCase for components, kebab-case for files, etc.)
- [ ] Which folders are generated / should not be edited manually

---

## 7. Authentication & Role-Based Access

### 7.1 Authentication Technique
- [ ] **Auth strategy:** (JWT, session cookies, OAuth2, OIDC, SAML, magic link, passwordless)
- [ ] **Provider:** (custom, Auth0, Clerk, Supabase Auth, Firebase Auth, NextAuth, Cognito, Keycloak)
- [ ] **Login methods supported:** (email+password, Google, Apple, GitHub, phone OTP, SSO)
- [ ] **Token lifetime / refresh strategy**
- [ ] **Where tokens are stored:** (httpOnly cookie, localStorage, memory)
- [ ] **Password policy and hashing:** (bcrypt, argon2, scrypt) + rounds
- [ ] **MFA / 2FA support**
- [ ] **Password reset flow**
- [ ] **Email verification flow**
- [ ] **Session invalidation / logout behavior**
- [ ] **Relevant files:** (middleware, guards, auth routes, auth hooks)

### 7.2 Role-Based Access Control (RBAC)
- [ ] **Does the app have roles?** If not, write `No RBAC — single user type`.
- [ ] **List every role:** (e.g., `super_admin`, `admin`, `manager`, `user`, `guest`)
- [ ] **Permission matrix:** role × feature/route/action
- [ ] **Where roles are enforced:** (frontend route guards, backend middleware, DB RLS)
- [ ] **How roles are assigned** (on signup, by admin, via invite)
- [ ] **Multi-tenancy / organization membership model** (if any)
- [ ] **Audit logging of privileged actions**

---

## 8. Page / Module & API Documentation

### 8.1 Page / Module Documentation
For **every** page or module, document:

- [ ] **Name / Route:** e.g., `/dashboard/orders`
- [ ] **File path:** e.g., `src/app/dashboard/orders/page.tsx`
- [ ] **Purpose:** what it does in one line
- [ ] **Who can access it:** (public, authenticated, role-restricted)
- [ ] **Key components used**
- [ ] **Data sources:** (which APIs / hooks / stores it reads)
- [ ] **Actions / mutations triggered**
- [ ] **Known edge cases or gotchas**

Present as a table grouped by module:

| Route | File | Access | Purpose | Key APIs |
|---|---|---|---|---|
| `/` | `app/page.tsx` | public | Landing | — |
| `/login` | `app/login/page.tsx` | public | Login | `POST /auth/login` |
| `/dashboard` | `app/dashboard/page.tsx` | auth | Main dashboard | `GET /me`, `GET /stats` |
| ... | ... | ... | ... | ... |

### 8.2 API Documentation
For **every** backend endpoint (or tRPC procedure / GraphQL resolver), document:

- [ ] **Method + Path:** e.g., `POST /api/v1/orders`
- [ ] **Handler file + function**
- [ ] **Auth required?** (roles allowed)
- [ ] **Request shape:** (path params, query params, body — with types)
- [ ] **Response shape:** (success + error)
- [ ] **Status codes returned**
- [ ] **Side effects:** (DB writes, emails, webhooks, queue jobs)
- [ ] **Rate limits / caching**

Present as a table grouped by resource:

| Method | Endpoint | Auth | Purpose | Request | Response |
|---|---|---|---|---|---|
| POST | `/auth/login` | public | Log in | `{email, password}` | `{token, user}` |
| GET | `/users/me` | user | Current user | — | `User` |
| ... | ... | ... | ... | ... | ... |

- [ ] **OpenAPI / Swagger / Postman collection present?** Link to it.
- [ ] **GraphQL schema file location** (if applicable)

---

## 9. Deployment Guide

### 9.1 Environments
- [ ] **List every environment:** (local, dev, staging, preview, production)
- [ ] **URL for each environment**
- [ ] **Who has access to each**

### 9.2 Build & Deploy Process
- [ ] **Build command:** `<command>`
- [ ] **Deploy trigger:** (push to branch, manual, tag, PR merge)
- [ ] **CI/CD pipeline file(s):** (`.github/workflows/*.yml`, `.gitlab-ci.yml`)
- [ ] **Step-by-step pipeline stages:** (lint → test → build → deploy → smoke test)
- [ ] **Artifact storage:** (Docker registry, S3, Vercel output)
- [ ] **Rollback procedure**
- [ ] **Zero-downtime / blue-green / canary strategy**
- [ ] **Database migration strategy during deploy**

### 9.3 Manual Deployment (fallback)
Exact commands to deploy manually if CI is down.
```bash
# example
pnpm build
docker build -t app:latest .
docker push ...
kubectl set image ...
```

### 9.4 Post-Deploy Verification
- [ ] Health check URL
- [ ] Smoke test steps
- [ ] Metrics / dashboards to watch
- [ ] On-call / alerting channel

### 9.5 Domains & DNS
- [ ] Primary domain(s)
- [ ] SSL certificate provider (Let's Encrypt, Cloudflare, ACM)
- [ ] DNS provider and where records live

---

## 10. Third-Party Integrations

For **every** external service the project depends on, document:

- [ ] **Service name**
- [ ] **Purpose** (payments, email, SMS, analytics, auth, storage, maps, AI)
- [ ] **SDK / package used**
- [ ] **Env vars / secrets it requires**
- [ ] **Where it's used in code** (file paths)
- [ ] **Account / dashboard link**
- [ ] **Billing owner**
- [ ] **Sandbox vs production mode**
- [ ] **Webhooks received from it** (URL + handler)

### 10.1 Common Integrations to Check
- [ ] **Payments:** Razorpay, Stripe, PayPal, Paddle, PhonePe
- [ ] **Email:** SendGrid, Mailgun, SES, Postmark, Resend, Nodemailer+SMTP
- [ ] **SMS / WhatsApp:** Twilio, MSG91, Gupshup
- [ ] **Push notifications:** Firebase FCM, OneSignal, APNs
- [ ] **Auth:** Auth0, Clerk, Firebase, Supabase, Google/Apple OAuth
- [ ] **Storage / CDN:** AWS S3, Cloudinary, Firebase, Cloudflare R2
- [ ] **Analytics:** Google Analytics, Mixpanel, Amplitude, PostHog, Segment
- [ ] **Error tracking:** Sentry, Bugsnag, Rollbar
- [ ] **Maps / geolocation:** Google Maps, Mapbox, OpenStreetMap
- [ ] **Search:** Algolia, Meilisearch, Elasticsearch, Typesense
- [ ] **AI / ML:** OpenAI, Anthropic, Google AI, HuggingFace, Replicate
- [ ] **Video / streaming:** Mux, Agora, Twilio Video, Daily
- [ ] **Chat / support:** Intercom, Zendesk, Crisp
- [ ] **Dependent internal projects:** sibling services, shared libraries, internal APIs

Present as a table:

| Service | Purpose | Package | Env Vars | Used In | Dashboard |
|---|---|---|---|---|---|
| Razorpay | Payments | `razorpay` | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | `src/services/payment.ts` | dashboard.razorpay.com |
| SendGrid | Email | `@sendgrid/mail` | `SENDGRID_API_KEY` | `src/lib/email.ts` | app.sendgrid.com |
| ... | ... | ... | ... | ... | ... |

---

## 11. Branches & Repository Links

### 11.1 Repository
- [ ] **Main repository URL:**
- [ ] **Hosting:** (GitHub, GitLab, Bitbucket, self-hosted)
- [ ] **Visibility:** (private, internal, public)
- [ ] **Related repositories:** (mobile app, admin panel, shared libs, infra)

### 11.2 Branching Strategy
- [ ] **Default branch:** (usually `main` / `master`)
- [ ] **Production branch:** name + what it deploys to
- [ ] **Staging / Preview branch:** name + what it deploys to
- [ ] **Development branch:** name + what it deploys to
- [ ] **Feature branch naming convention:** (e.g., `feat/xxx`, `fix/xxx`, `chore/xxx`)
- [ ] **Release branch strategy:** (GitFlow, trunk-based, GitHub flow)
- [ ] **Hotfix procedure**
- [ ] **PR review policy:** (required reviewers, required checks, merge strategy)
- [ ] **Branch protection rules**

### 11.3 Environment ↔ Branch Mapping

| Environment | Branch | URL | Auto-deploy |
|---|---|---|---|
| Production | `main` | https://app.example.com | yes |
| Staging / Preview | `develop` | https://staging.example.com | yes |
| Feature previews | `feat/*` | https://<pr>.preview.example.com | yes |

---

## 12. Open Questions & Knowledge Gaps

Anything the AI could not determine from the code alone. Each item should be a specific question a human maintainer can answer.

- [ ] Unknown env var purposes
- [ ] Undocumented third-party services
- [ ] Dead code / unused routes
- [ ] Missing test coverage areas
- [ ] Unclear business rules
- [ ] Contact points for each unknown

---

## Appendix A — Quick Facts Card

A one-page summary at the very top or bottom of the generated `Documentation.md` so a new developer can skim it in 60 seconds.

```
Project:         <name>
Client:          <client>
Stack:           <frontend> + <backend> + <db>
Repo:            <url>
Prod branch:     <main>   → <prod url>
Preview branch:  <develop> → <staging url>
Local run:       <command>
Auth:            <strategy>
Roles:           <list>
Key integrations:<list>
Owner / Lead:    <name>
```

---

## Appendix B — Prompt to Feed a Local / Cloud AI

Copy-paste this prompt together with the checklist file and the codebase:

> You are a senior engineer onboarding documentation writer. I am giving you:
> 1. A checklist file (`Documentation.md` checklist — this file)
> 2. The full source code of a project
>
> Your task: produce a single Markdown file named `Documentation.md` that answers **every single bullet** in the checklist, in the same section order. Rules:
> - Do not skip any heading. If a section is empty, write `Not applicable` or `Not found` and say where you looked.
> - Use exact file paths (relative to project root) and line numbers whenever you reference code.
> - Use tables for API endpoints, env vars, routes, and integrations.
> - Use fenced code blocks for all commands.
> - Be exhaustive, not concise. This document is the single source of truth for a new developer.
> - At the end, list every question you could not answer from the code under "Open Questions".
>
> Begin by scanning the repo structure, then fill each section in order.
