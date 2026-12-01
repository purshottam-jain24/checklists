# checklists/ — Audit Checklists (reference, on demand)

> These are **long, exhaustive checklists** for audits, reviews and deep work.
> They are **not** read every session. Open one **only** when a task calls for it (see the table below).
> The rule files (`AGENTS.md`, `ai/*.md`) **always override** these checklists.

---

## 1. Rules vs Checklists

| | Rule files (`ai/*.md`) | Checklists (`ai/checklists/*.md`) |
|---|---|---|
| Purpose | How the agent **must** behave | What to **check** during an audit or deep task |
| Read | Every session / every matching task | Only when the task needs it |
| Authority | Binding | Reference. Items are suggestions, not orders |
| Changes | User rules only (`RULES.md`) | User-approved edits only |

If a checklist item conflicts with a rule file, **the rule file wins**. Tell the user about the conflict.

---

## 2. Which Checklist to Open

| Task | Checklist | Related rule file |
|---|---|---|
| Understand an unfamiliar codebase / deep bootstrap | `codebase-analysis.md` | `AGENTS.md` §4 |
| Write onboarding / developer documentation | `documentation.md` | `PROJECT.md` |
| Design or review an API (REST, GraphQL, RPC, server actions, webhooks) | `api-design.md` | `API.md` |
| Review schema, indexes, migrations, data integrity | `database.md` | `DATABASE.md`, `SECURITY.md` §1 |
| Security audit of web app **code** (auth, access control, injection, headers, APIs) | `security.md` | `SECURITY.md` |
| App security audit: **secrets** (incl. git history), reverse-engineering exposure, client-side trust / paywall bypass, mobile/desktop hardening. Has its own phases and report format; follow them | `app-security-audit.md` | `SECURITY.md` |
| "Full security audit" | Both: `app-security-audit.md` first, then `security.md` (skip items already covered) | `SECURITY.md` |
| Testing strategy / test audit | `testing.md` | `TESTING.md` |
| Performance audit / optimization | `performance.md` | `PERFORMANCE.md` |
| Accessibility audit (WCAG 2.1 AA) | `accessibility.md` | `DESIGN.md` §5 |
| SEO audit | `seo.md` | `LAUNCH.md` §5.2 |
| Full code review of a PR / diff | `code-review.md` | `CODE_REVIEW.md` |
| Plan or execute a refactor | `refactoring.md` | `CODE_REVIEW.md` §6 |
| Set up or review deployment / go-live | `deployment.md` | `LAUNCH.md` |
| Production incident / postmortem | `incident-response.md` | `INCIDENTS.md` |

Most checklists are written for **web apps**. For other project types (mobile, desktop, game, CLI, library), use the items that apply and mark the rest `N/A`.

---

## 3. Audit Protocol (MUST follow when running a checklist)

1. **Confirm scope first.** Tell the user which checklist, which sections, and which folders/files you'll cover. For a large codebase, propose auditing one section or module at a time.
2. **Read-only.** An audit **MUST NOT** change code, run migrations, or touch any database/production system. Fixes come later, only if the user asks, through the normal workflow (`FEATURES.md` / `GIT.md`).
3. **Cover every item in scope, in order.** Don't silently skip. Each item gets exactly one status:
   - ✅ **Pass**: with evidence (`path:line`)
   - ❌ **Fail**: with evidence, the impact, and a suggested fix
   - ⚠️ **Partial / risk**: with evidence and what's missing
   - ➖ **N/A**: with a one-line reason
   - ❓ **Not found**: with **where you looked**
4. **Evidence or it didn't happen.** Never mark ✅ or ❌ without having opened the file. Never invent line numbers.
5. **Commands.** You **MAY** run read-only inspection commands (listing files, `grep`, `git log`, lint, static analysis, a local build). Anything that touches a database, network service, production, cloud or user data needs permission (`SECURITY.md` §1, §6).
6. **Report format** (one Markdown report, same section order as the checklist):
   ```
   # <Checklist> Audit — <project> — <YYYY-MM-DD>
   Scope: <sections, folders>
   ## Summary
   - Critical: N · High: N · Medium: N · Low: N
   - Top 3 issues: …
   ## <Section name>
   | # | Item | Status | Evidence | Notes / fix |
   ## Open Questions
   ```
7. **Severity order** for findings: bugs → security → data loss → performance → simplicity → style (`CODE_REVIEW.md` §7).
8. **Where to save.** Show the report in chat. Save it to a file **only** if the user asks; ask where (don't create new folders on your own, `REPO.md`).
9. **Follow-ups.** Real problems found become proposed tasks. Add confirmed tech debt to `PROJECT.md` §13 (Known Issues).

---

## 4. Editing These Checklists

- You **MUST NOT** edit a checklist unless the user asks.
- Project-specific additions go in the related **rule file's** Project-Specific Rules section, not here.
