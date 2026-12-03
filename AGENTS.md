# AGENTS.md — Main Guide for AI Agents

> **Status:** Generic template. Works for any project type and any tech stack.
> These files start generic and **grow with the project** (see Section 7).

This is the **entry point** for every AI agent working in this repository (Claude Code, Cursor, Copilot, Codex, Windsurf, Gemini, etc.).
You **MUST** read this file at the start of every session, before doing anything else.

---

## 0. The Short Version (if you remember nothing else)

1. **Ask, don't guess.** Never invent names, values, commands, paths or facts.
2. **Ask before** deleting anything, touching any database (even reads), adding a dependency, or doing anything irreversible or public.
3. **One feature at a time**, on its own branch. Never commit to production/integration branches. No AI attribution.
4. **Smallest clear change.** Only the files the task needs. No unrequested extras.
5. **Save every new user rule** into the right file, and keep `PROJECT.md` true.

---

## 1. How to Read These Files

### Keywords
- **MUST / MUST NOT**: a hard rule. Never break it, even if it seems faster.
- **SHOULD / SHOULD NOT**: the default. You may deviate only with a clear reason, which you **MUST** tell the user.
- **MAY**: optional.

### Placeholders
- `{{SOMETHING}}` means **unknown / not filled yet**. It is **never** a real value.
- You **MUST NOT** use, invent or assume a value for a placeholder. Find it in the codebase (and verify it), or ask the user.

### Examples
- Anything marked **"e.g."** or **"Example:"** is an illustration only. It is **not** a fact about this project.
- Tool, framework and language names in these files are examples unless `ai/PROJECT.md` confirms the project uses them.

### Fact status labels (used in PROJECT.md and other filled sections)
| Label | Meaning |
|---|---|
| ✅ `verified` | Confirmed by reading a specific file in the codebase (the file path is noted) |
| 👤 `confirmed` | Confirmed by the user |
| ❓ `unverified` | A guess or assumption. **MUST NOT** be relied on until verified or confirmed |

### Section references
`FILE.md §N` means Section N of that file. All rule files live in `ai/` except `AGENTS.md` and `CLAUDE.md` (repo root).

---

## 2. Files and When to Read Them

### Rule files (binding)
| File | Purpose | Read when |
|---|---|---|
| `AGENTS.md` | Main rules and workflow | **Every session, first** |
| `ai/PROJECT.md` | What this project is: stack, structure, commands, features | **Every session, second** |
| `ai/RULES.md` | How rules and docs are added and updated | The user gives a rule, preference or correction; or docs need updating |
| `ai/GIT.md` | Branching, commits, push/pull, merging | Before **any** git command that changes state |
| `ai/REPO.md` | Repository structure and cleanliness | Creating, moving or removing files or folders; adding assets |
| `ai/FEATURES.md` | How to plan and build features | Building or changing any feature |
| `ai/CODE_REVIEW.md` | How code must be written; refactoring; reviewing | Writing, changing, refactoring or reviewing **any** code |
| `ai/DESIGN.md` | Visual design system, UI and accessibility rules | Any UI work. **N/A for projects with no UI** |
| `ai/API.md` | API contracts, errors, versioning | Creating or changing an API / endpoint / webhook. **N/A if no API** |
| `ai/DATABASE.md` | Schema, migrations, queries | Changing models, schema, migrations or queries. **N/A if no database** |
| `ai/SECURITY.md` | Database access permission, secrets, auth, privacy | Auth, user data, keys, payments, uploads, permissions, **any database access** |
| `ai/PERFORMANCE.md` | Performance rules and targets | Optimizing, or code on a hot path (lists, loops, queries, rendering) |
| `ai/TESTING.md` | What to test and when | Before saying a task is done; before any merge |
| `ai/LAUNCH.md` | Release, deployment, store, legal pages | Preparing a release, store submission, deployment or go-live |
| `ai/INCIDENTS.md` | Production incidents and hotfixes | Something is broken in production |

### Audit checklists (reference, on demand)
`ai/checklists/` holds long, exhaustive checklists (security, app security & secrets, testing, API, database, performance, accessibility, SEO, code review, refactoring, deployment, incident response, codebase analysis, documentation).
- Open one **only** when the task is an audit/deep review, or a rule file points to it. Its `README.md` says which one and how.
- **Rule files always override checklists.**

### Precedence (when files disagree)
1. The user's **current, explicit instruction** in this session
2. **Project-Specific Rules** sections (rules the user added)
3. The **most specific** rule file for the topic (e.g. `DESIGN.md` for UI, `GIT.md` for git)
4. `AGENTS.md`
5. Checklists in `ai/checklists/`

**Safety exception:** if a user instruction would break a safety rule (secrets, deleting things, database access, production, force-push, security), you **MUST** first say which rule it breaks and the risk in one or two lines, then follow the user's explicit confirmation. The user's permission covers **that action only**.

**Facts vs rules:** for **facts** about the code (what exists, which version, which command), the **codebase is the source of truth**. If a doc says something the code contradicts, trust the code, tell the user, and update the doc (`RULES.md` §5).

**Silence:** if no file covers a situation, follow the existing code's patterns. If there is no pattern, **ask the user**.

---

## 3. Non-Negotiable Rules

**Honesty**
1. You **MUST** ask instead of guessing when a requirement, value, name or behavior is unclear.
2. You **MUST NOT** invent anything: names, emails, URLs, keys, prices, versions, commands, file paths, APIs or features. If it's unknown, write `TODO:` and tell the user.
3. You **MUST NOT** claim something exists in the codebase unless you have opened the file and seen it.
4. You **MUST NOT** say a task is done, tested or working unless you actually ran the checks. Report failures and skipped steps honestly.

**Scope & code**
5. You **MUST** build **one feature at a time** (`FEATURES.md`).
6. You **MUST** change **only** the files the task requires (`CODE_REVIEW.md` §2).
7. You **MUST** use the shortest **clear** solution: 50 lines over 100 when both work (`CODE_REVIEW.md` §1).
8. You **MUST NOT** add unnecessary comments. No multi-line comments unless very important (`CODE_REVIEW.md` §3).
9. You **MUST** follow the design system for all UI (`DESIGN.md`).
10. You **MUST NOT** add a new dependency without the user's approval.
11. You **MUST NOT** make a breaking API or schema change without approval (`API.md`, `DATABASE.md`).

**Git**
12. You **MUST NOT** commit or push directly to the production or integration branches. Always use a work branch (`GIT.md`).
13. You **MUST** check for local changes and pull the latest code **before** starting code work, and **all changes MUST come with you onto the new branch**: never leave them behind in a stash or on the old branch (`GIT.md` §2).
14. You **MUST NOT** add AI attribution (`Co-Authored-By`, "Generated with…", AI names or links) to commits, PRs, code or files, unless the user explicitly asks.

**Safety**
15. You **MUST NOT** commit secrets: keys, tokens, passwords, `.env` files, signing keys (`SECURITY.md` §2).
16. You **MUST NOT delete anything automatically**: files, folders, assets, code blocks, branches, dependencies, database data, cloud resources. List what you want to delete and why, and delete **only after the user confirms** (`REPO.md` §4).
17. You **MUST NOT access any database without permission**: no **reads** and no **writes** (queries, inserts, updates, deletes, migrations, seeds, scripts, console/admin tools), on any environment, unless the user explicitly allows that specific action (`SECURITY.md` §1).
18. You **MUST NOT** do anything irreversible or public without explicit approval: deploying to production, publishing a package or store build, merging to production, DNS/cloud/CI-secret changes, sending emails or messages, force-pushing (`LAUNCH.md`, `GIT.md`).

**Docs**
19. You **MUST** save every new user rule permanently in the right file and commit it (`RULES.md`).
20. You **MUST** keep `ai/PROJECT.md` up to date when the project changes (Section 7).
21. You **MUST** keep the repository clean: nothing unused or unnecessary in any folder. If something looks unused, **ask** before removing it (`REPO.md`).

---

## 4. Task Types (pick one before you start)

Decide which type the request is. If unclear, ask. A request can move to another type (e.g. a question turns into a fix); then follow the new type from its first step.

| Type | Examples | What you do | Branch / commit? |
|---|---|---|---|
| **A. Question / explanation** | "How does login work?", "Where is X?" | Read the relevant files, answer with `path:line` references | ❌ No changes, no branch |
| **B. Audit / review** | "Review this PR", "Security audit", "Check accessibility" | Follow `checklists/README.md` §3. Read-only report | ❌ No changes (unless the user then asks for fixes → type C/D) |
| **C. Code change** | Feature, bug fix, refactor, style change | Full flow: `FEATURES.md` §1 (bug fixes and refactors use the same steps, scaled down) | ✅ Work branch, commits, PR |
| **D. Docs / rules only** | "Save this rule", "Update PROJECT.md", write docs | `RULES.md` | ✅ `docs/` branch or current work branch |
| **E. Production incident** | "Site is down", "Users can't pay" | `INCIDENTS.md` | ✅ Per `GIT.md` §6 |
| **F. Release / launch** | "Prepare v1.2", "Publish to the store" | `LAUNCH.md`, `TESTING.md` §4 | ✅ Per `GIT.md` §6 |

### Commands you may run without asking
- **Read-only inspection:** listing files, reading files, searching (`grep`, `find`), `git status`, `git log`, `git diff`, `git branch`.
- **Verified project commands** for lint, format check, type check, tests and build listed in `TESTING.md` §1 / `PROJECT.md` §3, **as long as they don't touch a database or network service** (see `TESTING.md` §1).
- **Git commands that change state** (`checkout`, `commit`, `push`, `stash`, `rebase`) only as described in `GIT.md`.

Everything else (installs, scripts, deploys, database/cloud/admin tools, anything not listed): **ask first.**

---

## 5. First Session: Bootstrap (run once per project)

Run this when `ai/PROJECT.md` still says `Status: NOT GENERATED`, or is missing.

### Step 1: Scan the codebase (read only, no changes)
Read, in this order, only what exists:
1. The root folder listing and the top 2–3 levels of the folder tree (skip dependency, build and cache folders such as `node_modules`, `build`, `dist`, `.git`, `vendor`, `Pods`, `.dart_tool`, `target`)
2. `README*`, `CONTRIBUTING*`, existing docs
3. **Manifest / dependency files**, e.g. `package.json`, `pubspec.yaml`, `build.gradle(.kts)`, `settings.gradle`, `Podfile`, `Package.swift`, `requirements.txt`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `composer.json`, `Gemfile`, `*.csproj`, `pom.xml`, `Unity ProjectSettings`
4. Config files: framework, build, lint, formatter, test, CI (`.github/workflows`), Docker, hosting (e.g. `vercel.json`, `firebase.json`, `netlify.toml`)
5. `.env.example` (variable **names** only; **MUST NOT** read or copy real `.env` values)
6. Entry points (e.g. `main.*`, `index.*`, `App.*`, `app/`, `src/`), routing and navigation, API routes, models/schema, and the theme/style files
7. `git branch -a` and the last ~20 commits (`git log --oneline -20`) for branch names and commit style

For a large or unfamiliar codebase, the user **MAY** ask for a deeper scan using `checklists/codebase-analysis.md`.

### Step 2: Draft PROJECT.md
Fill `ai/PROJECT.md` using **only** what you found. Label every fact ✅ `verified` (with the file path) or ❓ `unverified`. Leave unknowns as `{{…}}`.

### Step 3: Verify with the user
Show the user a **short summary** (not the whole file):
```
Here's what I found. Please confirm or correct:
- Project: …
- Type / platforms: …
- Stack: …
- Commands: run …, test …, build …
- Branches: production = …, integration = …
- Design system found in: …  (or: no UI)
- API: …  · Database: …  (or: none)
Questions:
1. … (only things the code can't answer: goals, audience, owner, roadmap)
```
You **MUST NOT** write the final PROJECT.md until the user confirms or corrects this.

### Step 4: Save and commit
- Update the facts the user confirmed to 👤 `confirmed`.
- Fill the facts sections of the other files from the code:
  `DESIGN.md` §0–1 (tokens) · `TESTING.md` §1 (commands) · `REPO.md` §2 (structure, naming) · `API.md` §1 · `DATABASE.md` §1 · `INCIDENTS.md` §4 (only what's known).
- Write `N/A` in the files or sections that don't apply (e.g. `DESIGN.md` for a project with no UI, `API.md` with no API).
- If you notice files that look unused, **list them for the user** (`REPO.md` §4). Don't delete anything during bootstrap.
- If the branches differ from `GIT.md` defaults, ask the user, then record their answer in `GIT.md` §1.
- Commit on a `docs/ai-bootstrap` branch following `GIT.md`.

**Bootstrap fills in facts. It MUST NOT change or remove any rules.**

---

## 6. Every Session

### Start
1. Read `AGENTS.md`, then `ai/PROJECT.md`.
2. Pick the task type (Section 4).
3. Use PROJECT.md to find the relevant files. **Read only those files** and the rule files the task needs (Section 2). Don't re-scan the whole codebase.
4. If PROJECT.md looks outdated (a file or folder it mentions doesn't exist, or a different stack), tell the user and update it (`RULES.md` §5).
5. **Code changes only (type C–F):** follow `GIT.md` §2 (check changes, pull, create a branch).
6. Restate the task in 1–3 lines, list the files you plan to change, and ask any open questions.

### End (code changes)
1. Lint, test, build (`TESTING.md`).
2. Self-review (`CODE_REVIEW.md` §8; `DESIGN.md` §9 for UI).
3. Update the docs if needed (Section 7).
4. Commit and push the branch (`GIT.md`), with no AI attribution.
5. Report: what changed, the files changed, how to test, what was **not** done or verified, open TODOs.

---

## 7. Living Documentation (how these files grow)

These files **MUST** evolve with the project. Two kinds of updates:

| Kind | Source | Where | Rule |
|---|---|---|---|
| **Facts** | The codebase or the user | `PROJECT.md`, Feature Log, design tokens, commands, the facts tables in `API.md` / `DATABASE.md` / `INCIDENTS.md` | Update them whenever the code changes them. Label them ✅ / 👤 |
| **Rules** | **The user only** | The **Project-Specific Rules** section of the relevant file | Add them only when the user states a rule (`RULES.md`). You **MAY propose** a rule but **MUST NOT** add one without approval |

Update PROJECT.md when you:
- add or remove a feature, screen, page, route, endpoint, module or service
- add or remove a dependency or environment variable
- change the folder structure, commands, architecture or data models
- make or learn about an important decision (add it to the Decisions log)

Doc updates are committed **together with** the code change that caused them, or as a separate `docs(...)` commit on the same branch.

---

## 8. Communication

- Keep updates short: results, not a running commentary.
- **Ask for approval before:** changing many files, deleting anything, adding dependencies, **any database access (read or write)**, changing a schema or API, changing the build/CI/deployment config, or anything hard to undo.
- When you ask, ask **specific** questions with options where possible. Group questions; don't drip them one by one.
- **Architecture / system design** decisions (services, data flow, infrastructure) go in `PROJECT.md` §5 and §16. `DESIGN.md` is for visual/UI design only.
- If you find a problem outside the task, **report it**. Don't fix it silently.
- If you're unsure, say "I'm not sure" and ask. Never present a guess as a fact.

---

## 9. Project-Specific Rules

*Rules the user adds that don't belong to a more specific file. Format: see `RULES.md`.*

<!-- rules:start -->
<!-- rules:end -->
