# INCIDENTS.md — Production Incidents & Hotfixes

> **Status:** Generic template. Applies when something is broken, slow or unsafe **in production** (live users affected).
> Full playbook, debugging commands and templates: `checklists/incident-response.md`.

In an incident, the goal is: **stop the harm → restore service → find the cause → prevent it**. In that order.

**Urgency never removes the permission rules.** Production, database and cloud actions still need the user's explicit OK, even in an emergency. Ask fast and clearly, then act.

---

## 1. Severity

| Level | Meaning | Example |
|---|---|---|
| **P0** Critical | Product down, data loss, security breach, payments failing | Site returns 500 for everyone |
| **P1** High | Core feature broken for many users | Login fails on one platform |
| **P2** Medium | Feature degraded, workaround exists | Slow search |
| **P3** Low | Minor / cosmetic | Wrong label in production |

P2 / P3 are normal bugs: use the normal flow (`FEATURES.md`, `GIT.md`).

---

## 2. Agent Workflow (P0 / P1)

1. **Gather facts (read-only).** What's broken, since when, who's affected, what changed recently (`git log`, recent deploys, recent config changes). Read logs/dashboards **the user gives you or allows you to access**.
2. **Report in 5 lines** before acting:
   ```
   Incident: <what's broken>  · Severity: P0/P1
   Started: <time / after which change>
   Likely cause: <hypothesis + evidence>  (or "unknown yet")
   Proposed action: <rollback / flag off / config fix / hotfix>
   Risk of the action: <…>  · Reversible: <yes/no>
   ```
3. **Prefer the fastest safe mitigation** over a full fix: roll back the last deploy, turn off a feature flag, revert a config. Each needs approval.
4. **Fix** on a branch following `GIT.md` §6 (urgent production bug). Keep the fix minimal; no refactoring or cleanup in a hotfix.
5. **Verify** after the deploy: the original problem is gone, error rates are normal, main user flows work (`TESTING.md` §4).
6. **Postmortem** (blameless) using the template in `checklists/incident-response.md` Appendix D: summary, impact, timeline, root cause, what went well/wrong, action items.
7. **Update docs.** `PROJECT.md` §13 (Known Issues) and §16 (Decisions); propose new rules or monitoring.

---

## 3. Hard Rules

- ❌ No database writes, data "fixes", restarts, scaling changes, DNS or cloud changes without explicit permission (`SECURITY.md` §1, §6).
- ❌ No debugging by changing production directly (editing live files, toggling settings) without permission.
- ❌ Don't delete logs, data or resources to "clean up" during an incident (`REPO.md`).
- ❌ Don't copy real user data into chat, tickets or docs (`SECURITY.md` §1).
- ✅ Suspected **security breach or leaked secret**: tell the user immediately; secrets must be **rotated** (`SECURITY.md` §2).
- ✅ Say clearly what is **confirmed** and what is a **guess**.

---

## 4. Project Incident Facts

| Item | Value | Status |
|---|---|---|
| Error tracking / logs location | `{{…}}` | |
| Monitoring / uptime | `{{…}}` | |
| How to roll back a deploy | `{{…}}` | |
| Feature flag tool | `{{…}}` | |
| Status page | `{{…}}` | |
| Who to contact / escalate to | `{{…}}` | |

---

## 5. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
