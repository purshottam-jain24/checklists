# CODE_REVIEW.md — How Code Must Be Written

> **Status:** Generic template. Language-agnostic. Code samples are illustrations only.

Apply this to **every** line of code you write or change. Run the checklist (Section 8) before saying a task is done.

---

## 1. Simplicity

- **The shortest clear solution wins.** If the same result works in 50 lines instead of 100, use the 50-line version.
- **Clear beats clever.** Don't compress logic into hard-to-read one-liners just to save lines.
- **Reuse first.** Search the codebase for an existing function, component, helper, style or pattern before writing a new one.
- **No premature abstraction.** No base classes, factories, wrappers or config systems for something used once.
- **Use the platform.** Prefer built-in language and framework features over custom code or new libraries.
- **No new dependencies** without the user's approval (explain why, size, license, alternatives).
- **Remove what your change made unused**: imports, variables, functions. For whole files or assets, follow `REPO.md` (ask first).

---

## 2. Scope: Change Only What's Needed

- Edit **only** the files the task requires.
- ❌ No drive-by changes: no reformatting, renaming, reordering or "improving" code outside the task.
- If another file must change, say **which and why**.
- Match the existing style, naming and patterns of the file you're editing.
- Never change public APIs, database schemas, routes, environment variables or the build config without telling the user.
- When done, list **every file changed**, with one line explaining why.

---

## 3. Comments

**Default: no comments.** Clear names should explain the code.

Add a comment **only** when:
- the **why** isn't obvious (a business rule, a non-obvious decision)
- it documents a workaround or a platform bug (add a link if possible)
- the algorithm or math is genuinely complex

Rules:
- **Single-line comments only.** Multi-line / block comments **only** when very important.
- Explain **why**, never **what**.
- ❌ No commented-out code. Delete it; git has the history.
- ❌ No change-history comments (`// changed by`, `// updated on`, `// fix for bug`).
- ❌ No AI-style narration (`// This function handles…`, `// Added to support…`, `// New code`).
- ❌ No `TODO` / `FIXME` unless the user asked, or a real follow-up exists **and** is reported to the user.
- API doc comments (JSDoc, KDoc, docstrings, etc.) only for public/shared APIs, and only when they add information.

```text
❌  // get user by id
    getUser(id)

✅  getUser(id)

✅  // API returns 200 with an empty body on expired sessions, so check for content
```

---

## 4. Quality

- **Names:** specific and meaningful (`isLoggedIn`, `fetchOrders`). No `data2`, `temp`, `stuff`.
- **Functions:** one job each, short; more than about 3–4 parameters → pass an object/struct.
- **Control flow:** early returns over deep nesting.
- **No magic values:** use named constants or design tokens.
- **Errors:** handle them where they can happen (network, I/O, parsing, permissions). Show useful messages; never fail silently or swallow exceptions.
- **Types:** use the strictest typing the language supports; avoid `any` / `dynamic` / untyped values unless unavoidable.
- **Async/concurrency:** handle loading, success and failure; avoid race conditions; clean up listeners, timers and subscriptions.
- **No debug leftovers:** remove debug prints/logs and test data.
- **No hardcoded config:** URLs, keys and environment-specific values come from config or environment variables.
- **Performance:** no unnecessary re-renders or recomputation, repeated network/database calls, or work inside loops that could be done once.

---

## 5. Structure

- Follow the existing project structure (`REPO.md`, `PROJECT.md`).
- One main component/class per file, unless the pieces are tiny and tightly coupled.
- A file growing past about 300 lines → **suggest** splitting it (don't split it unasked).
- Shared logic lives in the existing shared location, never copy-pasted.

---

## 6. Refactoring

Refactoring = changing structure **without changing behavior**. Deep guide: `checklists/refactoring.md`.

- **Only when asked**, or when the current task can't be done cleanly without it. Then **propose** it first; don't refactor unasked.
- **Never mix** a refactor with a feature or bug fix. Separate branch (`refactor/<name>`) or at least separate commits.
- **Tests first.** If the code has no tests, add tests for the current behavior (or agree on manual checks with the user) before changing it.
- **Small, safe steps.** One kind of change per commit (rename, extract, move…); the build and tests pass after every step.
- **Behavior stays identical**: same outputs, errors, API contracts and UI. Any behavior change is a separate, approved task.
- **Dead code** found while refactoring: list it and ask before removing (`REPO.md` §4).
- Large refactors (many files, architecture, folder structure): share a step-by-step plan and get approval before starting.

---

## 7. Reviewing Code (when asked)

Report in this order: **bugs → security → data loss → performance → simplicity → style.**
For each: file, line, problem, suggested fix. Don't rewrite the code unless asked.
For a full, exhaustive review use `checklists/code-review.md` with the protocol in `checklists/README.md` §3.

---

## 8. Self-Review Checklist

- [ ] Does exactly what was asked, nothing more, nothing less
- [ ] Shortest clear version
- [ ] Reused existing code where possible
- [ ] Only the necessary files changed
- [ ] No unnecessary comments, commented-out code or debug output
- [ ] No unused code left behind by this change
- [ ] Errors and edge cases handled
- [ ] No secrets or hardcoded config
- [ ] No database access performed without permission (`SECURITY.md`)
- [ ] No breaking API or schema change without approval (`API.md`, `DATABASE.md`)
- [ ] Lint, tests and build pass (`TESTING.md`)
- [ ] UI follows `DESIGN.md` (if UI)
- [ ] Docs updated if the project changed (`PROJECT.md`)

---

## 9. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
