# REPO.md — Repository Structure & Cleanliness

> **Status:** Generic template. Section 2 is filled in during bootstrap and grows with the project.

The repository **MUST** stay clean, organized and easy to understand. Every file and folder should have a reason to exist.

---

## 1. Core Rules

1. **Nothing useless.** No unused files, assets, images, fonts, icons, components, scripts, configs, dependencies, test leftovers or old copies in **any** folder: source, `public/`, `assets/`, `static/`, `res/`, `resources/`, etc.
2. **Ask before deleting. Always.** If something looks unused, you **MUST NOT** delete it. List it and ask the user (Section 4). Delete **only** what the user confirms.
3. **Never delete automatically.** This covers files, folders, code, assets, branches, dependencies, database data and cloud resources, even if they look obviously unused.
4. **Follow the existing structure.** Put new files where similar files already live. You **MUST NOT** invent a new folder structure without approval.
5. **No duplicates.** Don't create `file-copy`, `file2`, `old_`, `backup_`, `new_`, `final_` or `temp` versions. Git keeps history.
6. **No junk files.** OS and IDE files (`.DS_Store`, `Thumbs.db`, `.idea/`, `*.swp`), logs, build output and local caches **MUST** be in `.gitignore`, never committed.
7. **Public folders hold public files only.** Anything in `public/` / `static/` (or similar) is downloadable by anyone. Never put secrets, private data, source files, design originals or unused assets there.
8. **Assets are optimized.** Compress images, use suitable formats, and don't commit oversized originals (keep design source files outside the repo, or use Git LFS if the user wants them in the repo).
9. **The root is tidy.** The root folder should contain only essential files (README, license, manifest/config files, main folders). Ask before adding new root-level files.

---

## 2. Project Structure

*Filled in during bootstrap from the actual codebase (verified), then kept up to date. Should match `PROJECT.md` Section 4.*

```
{{folder tree with a one-line purpose for each main folder}}
```

### Where things go
| Kind of file | Location | Status |
|---|---|---|
| Source code | `{{…}}` | |
| Reusable components / modules | `{{…}}` | |
| Shared utilities / helpers | `{{…}}` | |
| Styles / theme / tokens | `{{…}}` | |
| Images / icons / fonts | `{{…}}` | |
| Public static files | `{{…}}` | |
| Tests | `{{…}}` | |
| Config | `{{…}}` | |
| Scripts / tooling | `{{…}}` | |
| Docs | `docs/` | ✅ |
| AI rule files | `AGENTS.md`, `CLAUDE.md`, `docs/ai/` | ✅ |

### Naming conventions
- Files: `{{e.g. kebab-case / snake_case / PascalCase, taken from the existing code}}`
- Folders: `{{…}}`
- Assets: `{{e.g. icon-<name>.svg, img-<screen>-<name>.webp}}`

---

## 3. When Adding Files

- Check that a similar file doesn't already exist (reuse it instead).
- Put it in the correct location (Section 2).
- Follow the naming conventions.
- For assets: optimize them first, and remove any version you replaced (**ask** before removing it).
- If you create a new folder or a new type of file, update Section 2 and `PROJECT.md`.

---

## 4. Cleanup Process (ask → confirm → delete)

When you notice unused or unnecessary items, during a task or when the user asks for a cleanup:

1. **Find candidates.** Check imports and references across the codebase; for assets, search for the file name everywhere (code, styles, config, HTML/templates, manifests). Remember that some files are used **without** imports (config files, files loaded by framework conventions, files loaded dynamically, store/SEO assets). If in doubt, treat the file as **used**.
2. **List them for the user.** Never delete first:
   ```
   These look unused. Can I delete them?
   | # | Path | Why it looks unused | Size |
   |---|------|---------------------|------|
   | 1 | public/old-logo.png | No references found | 240 KB |
   Reply with the numbers to delete, or "keep all".
   ```
3. **Wait for confirmation.** Delete **only** the items the user confirms. No answer = keep.
4. **Delete on a branch** (`chore/cleanup-<area>`), following `GIT.md`.
5. **Verify.** Run the build and tests (`TESTING.md`) after deleting.
6. **Update the docs.** `PROJECT.md` / Section 2, if the structure changed.

Unused **dependencies** follow the same process: list them, ask, and remove only the confirmed ones.

---

## 5. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
