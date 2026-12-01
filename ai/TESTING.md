# TESTING.md — Testing & QA

> **Status:** Generic template. Section 1 is filled in during bootstrap. Sections 5–6 apply only to the platforms the project has.

Nothing is "done" until it's tested. Nothing goes to the integration branch without passing these checks. Nothing goes to production without the user confirming it was tested on the integration branch.

---

## 1. Project Commands

*Verified from the codebase or confirmed by the user. You **MUST NOT** run a command that isn't verified here or in `PROJECT.md`; ask instead.*

| Purpose | Command | Status |
|---|---|---|
| Lint | `{{…}}` | |
| Format check | `{{…}}` | |
| Type check | `{{…}}` | |
| Unit tests | `{{…}}` | |
| Integration / E2E tests | `{{…}}` | |
| Build | `{{…}}` | |

If a command doesn't exist (e.g. no tests yet), write `N/A` and tell the user.

**Tests that touch a database:** you **MUST** ask before running them unless they use an isolated, local, disposable test database confirmed by the user (`SECURITY.md` Section 1).

**Tests or scripts that call real external services** (payments, email, SMS, third-party APIs, production endpoints): ask first.

Testing strategy audit: `checklists/testing.md`.

---

## 2. Before Every Commit

- [ ] Lint / format / type check pass
- [ ] Build succeeds
- [ ] Existing tests pass
- [ ] No new warnings
- [ ] No debug output or test data left

## 3. Before Every PR to Integration

- [ ] Happy path works
- [ ] Edge cases: empty, very long, special characters, boundary numbers, duplicates
- [ ] Failures: no network, server error, timeout, permission denied, invalid input
- [ ] All UI states display correctly (if UI)
- [ ] Related features still work
- [ ] Tests added for new logic where practical

## 4. Before Merging to Production

- [ ] The user tested on the integration branch / staging and approved
- [ ] The main user flows were checked end to end
- [ ] Version number / changelog updated

---

## 5. What to Test

| Type | Target |
|---|---|
| Unit | Business logic, utilities, calculations, validation |
| Component / widget | Reusable UI pieces: rendering, states, interactions |
| Integration | Modules working together, API contracts |
| End-to-end | Critical user journeys (sign-up, login, core action, payment) |
| Manual | Every feature, using the checklists |

Test what can break and what matters. Don't write tests just to raise a coverage number.

---

## 6. Platform Checks (apply only if the project has them)

**Web:** main browsers (Chromium-based, Safari, Firefox) · mobile browsers · small, medium and large widths · no console errors · Lighthouse/performance check · working 404 page · SEO tags.

**Mobile:** small and large phones (+ tablets if supported) · lowest supported OS + latest · fresh install **and** upgrade · rotate, background and resume · back navigation · permission allow / deny / "never ask" · offline and slow network · no new crashes in crash reporting.

**Desktop:** each supported OS · window resize/minimize/maximize · multiple monitors / scaling · keyboard shortcuts · install, update and uninstall · file system permissions.

**Backend / API:** request validation · auth required where expected · correct status codes and errors · rate limiting · migrations tested on a non-production copy (with permission).

**CLI / library:** documented commands and APIs work · helpful errors · backward compatibility · supported runtime versions.

**All UIs:** light/dark (if supported) · large font setting · accessibility basics.

---

## 7. Bug Report Format

```
Title:
Environment (platform / device / OS / browser / version):
Steps to reproduce:
Expected:
Actual:
Evidence (screenshot / video / logs):
```

---

## 8. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
