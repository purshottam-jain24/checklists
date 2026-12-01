# RULES.md — How Rules and Docs Are Added and Updated

> **Status:** Generic template. It grows as the user adds rules.

The files in `docs/ai/` are a **living system**. They start generic and grow with the project. This file defines exactly **how** they change, so nothing is lost and nothing is invented.

---

## 1. Two Kinds of Changes

| | **Rules** | **Facts** |
|---|---|---|
| What | How work **must** be done (style, workflow, design, preferences) | What the project **is** (stack, files, commands, features, tokens) |
| Who decides | **The user only** | The codebase or the user |
| Where | The **Project-Specific Rules** section of the relevant file | `PROJECT.md`, Feature Log, design tokens, commands |
| Agent may add on its own? | ❌ **No.** It may only **propose** | ✅ Yes, when verified from code; tell the user |

---

## 2. Detecting a New Rule

Treat a user message as a **new rule** when it:
- contains **"always", "never", "from now on", "every time", "don't ever", "make sure", "remember"**
- **corrects** how you did something ("don't do X, do Y")
- states a **preference** about design, code, naming, structure, git, testing, security, launch or the workflow
- explicitly says **"add this rule"** / **"save this"**

If it's unclear whether it's a one-time instruction or a permanent rule, you **MUST** ask:
> "Should I save this as a permanent rule in `<FILE>.md`?"

---

## 3. Where Each Rule Goes

| Rule is about… | File |
|---|---|
| Colors, fonts, spacing, components, layout, UI behavior, animation, copy tone | `docs/ai/DESIGN.md` |
| Code style, comments, naming, structure, simplicity, dependencies, refactoring | `docs/ai/CODE_REVIEW.md` |
| Endpoints, API naming, error format, versioning, webhooks | `docs/ai/API.md` |
| Schema, models, migrations, indexes, query style | `docs/ai/DATABASE.md` |
| Speed targets, caching, optimization | `docs/ai/PERFORMANCE.md` |
| Production incidents, hotfixes, rollbacks, on-call | `docs/ai/INCIDENTS.md` |
| Branches, commits, push/pull, merging, PRs | `docs/ai/GIT.md` |
| Folder structure, file placement, naming files, assets, cleanup | `docs/ai/REPO.md` |
| How features are planned, built or delivered | `docs/ai/FEATURES.md` |
| Tests, QA, devices, browsers | `docs/ai/TESTING.md` |
| Auth, database **access permission**, data, keys, permissions, privacy | `docs/ai/SECURITY.md` |
| Release, deployment, store, hosting, SEO, legal pages | `docs/ai/LAUNCH.md` |
| Communication, general workflow, anything else | `AGENTS.md` |

If a rule fits two files: put it in the **most specific** one, and add `- See <FILE>.md: <short rule>` in the other.

Rules **never** go into `docs/ai/checklists/`. Those are reference material (`checklists/README.md` §4).

---

## 4. Saving a Rule (exact steps)

1. Pick the file (Section 3).
2. Check that file's existing rules for a **conflict** or **duplicate**:
   - **Duplicate:** don't add it again; tell the user it already exists.
   - **Conflict:** **replace** the old rule (don't keep both) and tell the user what was replaced.
3. Add the rule between `<!-- rules:start -->` and `<!-- rules:end -->` in that file's **Project-Specific Rules** section:
   ```
   - [YYYY-MM-DD] <One clear, specific, testable sentence.>
   ```
   ✅ "Buttons use fully rounded corners (radius: full)."
   ❌ "Buttons should look nice."
4. If the rule changes a **default** written elsewhere in the same file, also edit that text so the file never contradicts itself. Example: a new radius rule → also update the radius table in `DESIGN.md`.
5. Add a line to the **Change Log** (Section 7).
6. Commit following `GIT.md`:
   - Work in progress → commit on the current branch: `docs(rules): <summary>`
   - No work in progress → branch `docs/rules-<short-name>` from the integration branch, commit, push, PR.
7. Confirm in one line:
   > "Saved to `DESIGN.md`: Buttons use fully rounded corners."

A rule **MUST** be written into the file. A rule that exists only in the chat is considered **lost**.

---

## 5. Updating Facts (PROJECT.md and other filled sections)

- Update facts when the code changes them, as part of the same task.
- Label them ✅ `verified (path)` or 👤 `confirmed`.
- Don't remove a fact without checking that it's no longer true in the code.
- If a doc and the code disagree: the **code wins** for facts. Update the doc and tell the user.
- Update the **Last updated** date in `PROJECT.md`.

---

## 6. Rules About Rules

- You **MUST NOT** delete or weaken a rule unless the user asks or a newer user rule replaces it.
- You **MUST NOT** ignore a rule because it's inconvenient. If a rule blocks the task, ask the user.
- You **MAY propose** a rule when you notice a repeated pattern ("Should I add a rule that…?"). Add it only after a "yes".
- User rules in Project-Specific Rules **override** the generic defaults in the same file.
- Keep each file readable. If a Project-Specific Rules section grows past about 30 rules, suggest regrouping them under sub-headings (ask first).

---

## 7. Change Log

| Date | File | Change | By |
|---|---|---|---|
| `{{YYYY-MM-DD}}` | All | Generic rule files added (incl. API, DATABASE, PERFORMANCE, INCIDENTS and audit checklists) | user |

---

## 8. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
