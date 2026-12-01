# PROJECT.md — Project Context

> **Status:** NOT GENERATED
> **Last updated:** {{YYYY-MM-DD}}

This file is the **single summary of this project** for AI agents. It lets an agent understand the project **without re-reading the whole codebase** every session.

**For AI agents:**
- If the status above is `NOT GENERATED`, run the **Bootstrap** in `AGENTS.md` §5. Change the status to `GENERATED` only after the user verifies.
- Fill sections **only with facts** you've seen in the code or the user has confirmed. Label every fact:
  ✅ `verified` (with the file path) · 👤 `confirmed` (by the user) · ❓ `unverified` (don't rely on it)
- Unknown → leave `{{…}}` or write `TODO:`. **Never guess.**
- Keep it **short and factual**: bullets and tables, no long prose. Link to files instead of copying code.
- Update it whenever the project changes (`AGENTS.md` §7). Change **Last updated** on every edit.
- If a section doesn't apply (e.g. no backend), write `N/A` and don't delete the section.

---

## 1. Overview

| Item | Value | Status |
|---|---|---|
| Name | `{{…}}` | |
| One-line description | `{{…}}` | |
| Type | `{{e.g. mobile app / web app / website / game / API / library / CLI / desktop}}` | |
| Platforms | `{{e.g. Android, iOS, Web, Windows}}` | |
| Target users | `{{…}}` | |
| Main goal | `{{…}}` | |
| Current stage | `{{idea / in development / testing / live}}` | |
| Publisher / owner | `{{…}}` | |
| Repository | `{{…}}` | |
| Live URLs / store links | `{{…}}` | |

## 2. Tech Stack

| Layer | Technology + version | Source file | Status |
|---|---|---|---|
| Language(s) | `{{…}}` | `{{path}}` | |
| Framework(s) | `{{…}}` | | |
| UI / styling | `{{…}}` | | |
| State management | `{{…}}` | | |
| Navigation / routing | `{{…}}` | | |
| Backend / API | `{{…}}` | | |
| Database / storage | `{{…}}` | | |
| Auth | `{{…}}` | | |
| Hosting / deployment | `{{…}}` | | |
| Analytics / crash reporting | `{{…}}` | | |
| Testing tools | `{{…}}` | | |
| CI/CD | `{{…}}` | | |
| Package manager | `{{…}}` | | |

## 3. Commands

*Only commands verified in the scripts, manifest or docs, or confirmed by the user.*

| Purpose | Command | Status |
|---|---|---|
| Install | `{{…}}` | |
| Run (dev) | `{{…}}` | |
| Lint | `{{…}}` | |
| Format | `{{…}}` | |
| Test | `{{…}}` | |
| Build (production) | `{{…}}` | |
| Deploy / release | `{{…}}` | |

## 4. Folder Structure

```
{{Top-level tree, 2–3 levels, with a short note on what each folder holds}}
```

## 5. Architecture

- Pattern: `{{e.g. feature-based folders, MVVM, clean architecture, MVC}}`
- Data flow: `{{how UI → state → services → backend connect}}`
- Key entry points: `{{paths}}`

## 6. Features & Modules

| Feature / module | Description | Main files / folders | Status |
|---|---|---|---|
| `{{…}}` | | | |

*(Detailed history: the Feature Log in `FEATURES.md`.)*

## 7. Screens / Pages / Routes

| Name | Route / screen ID | File | Notes |
|---|---|---|---|
| `{{…}}` | | | |

## 8. Data Models

| Model / collection / table | Key fields | Where defined |
|---|---|---|
| `{{…}}` | | |

## 9. External Services & APIs

| Service | Used for | Config location |
|---|---|---|
| `{{…}}` | | |

## 10. Environment Variables

*Names and purpose only. **Never** write real values here.*

| Name | Purpose | Required |
|---|---|---|
| `{{…}}` | | |

## 11. Design System

- Tokens and theme location: `{{path}}`
- Component library location: `{{path}}`
- Details and rules: `DESIGN.md`

## 12. Conventions Observed in the Code

- Naming: `{{e.g. camelCase files, PascalCase components}}`
- File organization: `{{…}}`
- Commit style: `{{from git log}}`
- Branches: `{{from git branch -a}}`

## 13. Known Issues / Tech Debt

- `{{…}}`

## 14. Roadmap / Next Up

- `{{…}}`

## 15. Glossary

*Project-specific terms, so agents don't misread them.*

| Term | Meaning |
|---|---|
| `{{…}}` | |

## 16. Decisions Log

*Important decisions and why they were made. Newest first.*

| Date | Decision | Reason | Decided by |
|---|---|---|---|
| `{{YYYY-MM-DD}}` | | | |
