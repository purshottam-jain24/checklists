# FEATURES.md — How Features Are Built

> **Status:** Generic template. The Feature Log (Section 5) grows with the project.

**One feature at a time.** Never start the next feature until the current one is built, tested, committed, pushed and confirmed by the user.

---

## 1. Workflow

```
Understand → Ask → Plan → Approve → Branch → Build → Test → Review → Commit & Push → Report → Update docs
```

1. **Understand.** Read `PROJECT.md` and only the relevant files. Restate the feature in 1–3 lines.
2. **Ask.** Clear up behavior, edge cases, design, data, permissions and target platforms. **Never assume.**
3. **Plan.** Share a short plan:
   - the smallest working version
   - files to create or change
   - new dependencies, APIs, database or schema changes (each needs approval)
   - what's **out of scope**
4. **Approve.** Wait for the user's OK before any non-trivial work.
5. **Branch.** `GIT.md` Section 2.
6. **Build.** Follow `CODE_REVIEW.md`, `DESIGN.md` (UI), `API.md` (endpoints), `DATABASE.md` (schema/queries), `SECURITY.md` (data), `PERFORMANCE.md` (hot paths) and `REPO.md` (file placement).
7. **Test.** `TESTING.md`.
8. **Review.** The `CODE_REVIEW.md` checklist.
9. **Commit & push.** `GIT.md`, with no AI attribution. Open a PR to the integration branch.
10. **Report.** What was built, the files changed, how to test, open TODOs.
11. **Update docs.** Feature Log (Section 5) and `PROJECT.md` (features, routes, models, services).

---

## 2. Rules

- **One at a time.** For several requests: list them, propose an order, and build each one separately on its own branch.
- **Split big features** into small steps that each work on their own and can be tested and committed separately.
- **No scope creep.** Don't add features, options or "improvements" that weren't requested. **Suggest** them instead.
- **Don't break existing behavior.** Check what else uses the code you change.
- **Cross-platform parity.** If the project has several platforms (e.g. web + mobile + desktop), keep behavior and design consistent unless the user says otherwise.
- **All states:** every user-facing feature handles loading, empty, error, success, and offline / no permission where relevant.
- **Risky or unfinished work:** suggest a feature flag.
- **Blocked or unsure:** stop and ask.

---

## 3. Feature Definition Template

```
Feature:
Platforms:
Goal (problem, for whom):
User flow:
  1.
Acceptance criteria:
  - [ ]
States: loading / empty / error / success / offline / no permission
Data (read/write, where):
Permissions needed (incl. database access):
Out of scope:
Design reference:
```

---

## 4. Definition of Done

- [ ] All acceptance criteria met
- [ ] All states handled
- [ ] `CODE_REVIEW.md` checklist passed
- [ ] `DESIGN.md` followed (if UI)
- [ ] Tested per `TESTING.md`
- [ ] Committed, pushed, PR opened
- [ ] User informed
- [ ] Feature Log and `PROJECT.md` updated

---

## 5. Feature Log

| # | Feature | Platforms | Branch | Status | Date |
|---|---|---|---|---|---|

*Status values: Planned · In progress · In review · In integration · Released*

---

## 6. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
