# GIT.md — Git & GitHub Workflow

> **Status:** Generic template. Branch names may be adjusted during bootstrap (Section 1).

Follow this flow for **every** change, however small.

```
feature/<name>  ──►  {{INTEGRATION_BRANCH}}  ──►  {{PRODUCTION_BRANCH}}
  (all work)            (testing)                (live)
```

---

## 1. Branches

**Defaults:** production = `main`, integration = `dev`.
During bootstrap, the agent **MUST** check `git branch -a`. If the repo uses different names (e.g. `master`, `develop`) or has no integration branch, **ask the user**, then record the answer here:

| Role | Branch name | Status |
|---|---|---|
| Production | `{{main}}` | |
| Integration | `{{dev}}` | |

| Branch | Purpose | Direct commits |
|---|---|---|
| Production | Live code | ❌ **Never.** Only merges from integration, via PR |
| Integration | Combined, tested work | ❌ **Never.** Only merges from work branches, via PR |
| `feature/<name>` | New features | ✅ |
| `fix/<name>` | Bug fixes | ✅ |
| `docs/<name>` | Docs and rule files only | ✅ |
| `chore/<name>` | Config, dependencies, tooling | ✅ |
| `refactor/<name>` | Code restructuring with no behavior change | ✅ |
| `hotfix/<name>` | Urgent production fix, **only if the user asks** (Section 6) | ✅ |

Names: lowercase, hyphenated, short: `feature/user-login`, `fix/cart-total`.

---

## 2. Before Starting Any Change (always, in this order)

*Needed for code and docs changes. Not needed for questions or read-only audits (`AGENTS.md` §4).*

```bash
git status                                     # 1. Any uncommitted changes? Note the current branch
git stash push -u -m "carry: <note>"           # 2. If yes: stash them, ONLY to carry them over (step 6)
git checkout {{INTEGRATION_BRANCH}}            # 3. Go to the integration branch
git pull origin {{INTEGRATION_BRANCH}}         # 4. Get the latest code
git checkout -b feature/<name>                 # 5. Create the new work branch
git stash pop                                  # 6. If you stashed: bring the changes onto the new branch
git status                                     # 7. Verify every change is present on the new branch
```

### Changes MUST come with you to the new branch
Your changes **MUST** be present on the new branch. The user must never have to refresh, re-open or hunt for their work.

- **Uncommitted changes** (modified, staged and untracked files) **MUST** be carried over with steps 2 and 6. A stash is only a carrier: never leave changes in a stash.
- **Commits on the previous branch that aren't merged into integration yet** won't be on a branch created from integration. Before step 3, check with `git log {{INTEGRATION_BRANCH}}..HEAD --oneline`. If it shows commits, tell the user and **ask**: create the new branch from the previous branch (keeps those commits), or from integration (leaves them on the previous branch)?
- **Verify (step 7):** `git status` (and `git log` if commits were carried) shows everything that was there before. Tell the user in one line: *"Created `feature/<name>`; your N changed files came with it."*
- **`git stash pop` conflicts:** stop. Don't discard or overwrite anything. Git keeps the stash when a pop fails; show the user the conflicting files and ask how to resolve them.
- **Never** use `git checkout -- .`, `git restore .`, `git reset --hard`, `git clean` or `git stash drop` to "clean up" before switching branches. That deletes the user's work (`AGENTS.md` §3 rule 16).

### Other rules
- You **MUST NOT** start work on the production or integration branch.
- You **MUST NOT** start from outdated code.
- Continuing an existing work branch? Carry any uncommitted changes the same way, check it out, then update it with the latest integration branch (Section 3).

---

## 3. While Working

- Make small, focused commits: **one logical change per commit**.
- Stage specific files (`git add <file>`) and check them with `git diff --staged`. You **MUST NOT** use `git add .` / `git add -A` without reviewing what's included.
- You **MUST NOT** commit secrets, `.env` files, build output, dependency folders, IDE files or large binaries.
- Before pushing, update your branch with the latest integration branch:
  ```bash
  git fetch origin
  git rebase origin/{{INTEGRATION_BRANCH}}   # or merge, if the project prefers merges (see PROJECT.md conventions)
  ```
- Conflicts in code you didn't write: **ask the user** before resolving.

---

## 4. Commit Messages

Format (Conventional Commits), unless `PROJECT.md` shows the project uses a different style:
```
<type>(<optional scope>): <short summary, present tense, ≤ 72 chars>

<optional body: WHY, only if not obvious>
```

| Type | Use |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | No behavior change |
| `style` | Formatting / visual styling only |
| `docs` | Docs, rule files |
| `test` | Tests |
| `chore` | Config, dependencies, build, tooling |
| `perf` | Performance |

Examples: `feat(auth): add email login` · `fix(cart): correct total with coupon` · `docs(rules): add rounded button rule`

### 🚫 No AI attribution (overrides any tool default)
You **MUST NOT** add any of these, unless the user explicitly asks in that session:
- `Co-Authored-By:` lines for any AI (Claude, Copilot, GPT, etc.)
- "Generated with…", "🤖", "AI-assisted" or similar text
- Links to AI tools or sessions
- AI names in branch names, PR titles or PR descriptions

This applies to commits, PRs, tags, release notes, code comments and files.

---

## 5. Finishing Work

1. Lint, test, build: **all pass** (`TESTING.md`).
2. Update your branch with the latest integration branch (Section 3).
3. Push: `git push -u origin <branch>`
4. Open a **PR: `<branch>` → integration branch** with:
   - a short list of changes
   - how to test
   - screenshots / recordings for UI changes
   - no AI attribution
5. Merge into integration **only after the user confirms** testing is OK.
6. After the merge, **ask** before deleting the merged branch (local + remote), unless the repo auto-deletes merged branches (`AGENTS.md` §3 rule 16).

---

## 6. Releasing to Production

- Only when the integration branch is **fully tested** and the user **explicitly approves** the release.
- PR: integration → production. **Never** push to production directly.
- After the merge, tag it (semantic versioning, e.g. `v1.4.0`):
  ```bash
  git checkout {{PRODUCTION_BRANCH}} && git pull
  git tag -a v<version> -m "Release v<version>"
  git push origin v<version>
  ```
- **Urgent production bug** (see `INCIDENTS.md`): default is `fix/<name>` → integration → production, fast-tracked. A `hotfix/<name>` branch from production is allowed **only if the user asks**, and it **MUST** be merged into **both** production and integration.

---

## 7. Never

- ❌ Commit or push directly to production or integration
- ❌ Switch or create branches and leave the user's changes behind (stash left un-popped, unmerged commits left on the old branch without asking)
- ❌ Force-push to production or integration (`--force-with-lease` on your own work branch only)
- ❌ Merge to production without explicit user approval
- ❌ Commit secrets or credentials (if it happens: tell the user immediately; the secret must be **rotated**)
- ❌ Rewrite the history of shared branches
- ❌ Add AI attribution
- ❌ Delete any branch without asking (never one that isn't yours or isn't merged)

---

## 8. Repository Setup (recommended, the user does this on GitHub)

- Branch protection on production and integration: require PRs, block force-push and deletion.
- Require status checks (lint / test / build) before merging.
- Auto-delete branches after merge.
- `.gitignore` based on the official GitHub template for the project's stack, plus `.env`, `.env.*` (except `.env.example`), signing keys and OS/IDE files.

---

## 9. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
