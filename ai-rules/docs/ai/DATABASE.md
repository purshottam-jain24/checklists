# DATABASE.md — Schema, Migrations & Query Rules

> **Status:** Generic template. Applies to SQL and NoSQL databases, ORMs, and client-side databases.
> **N/A** if the project has no database. Then write `N/A` in Section 1 and skip this file.
> **Access permission** (reading or writing real data) is governed by `SECURITY.md` §1, which always applies.
> Deep review: `checklists/database.md`.

This file is about **designing and changing** the database through code. It never grants permission to **run** anything against a database.

---

## 1. Project Database Facts

| Item | Value | Status |
|---|---|---|
| Database(s) + version | `{{…}}` | |
| ORM / client library | `{{…}}` | |
| Schema / model definitions | `{{path}}` | |
| Migrations folder + tool | `{{path, tool}}` | |
| Security rules file (if any, e.g. Firestore/Supabase) | `{{path}}` | |
| Environments | `{{local / dev / staging / production}}` | |

---

## 2. Hard Rules

1. **Writing** a migration, model or query in code is part of the task. **Running** it against any database requires permission (`SECURITY.md` §1).
2. Every schema change goes through a **migration file** (or the project's documented equivalent). Never change a shared schema by hand.
3. You **MUST NOT** edit a migration that has already been applied to a shared environment. Write a new one.
4. **Destructive changes** (drop table/column/collection, change a type, delete data, remove an index used in production) need the user's explicit approval **in the plan**, plus a backup and a rollback plan.
5. Rename or retype columns in safe steps: **add new → backfill → switch reads/writes → remove old later** (expand / contract). Don't do it in one step on live data.
6. Use parameterized queries or ORM methods. Never build queries by string concatenation (`SECURITY.md` §4).
7. Security rules / row-level security default to **deny** (`SECURITY.md` §3). Deploying them needs permission.
8. Schema changes update `PROJECT.md` §8 (Data Models) in the same branch.

---

## 3. Design Defaults

- **Integrity in the database**, not only in code: primary keys, foreign keys, `NOT NULL`, unique constraints, check constraints where supported.
- **Timestamps:** `created_at` / `updated_at` in UTC on main tables.
- **Indexes** for columns used in frequent `WHERE`, `JOIN`, `ORDER BY` and foreign keys. Don't add indexes "just in case"; each one slows writes.
- **NoSQL:** model around the app's **read patterns**; avoid unbounded arrays inside documents; denormalize on purpose, and write down which copy is the source of truth.
- **Money** as integer minor units or a decimal type, never floats.
- **Soft delete** only if the project already uses it or the user asks; respect data-deletion obligations (`SECURITY.md` §5).

---

## 4. Query Rules

- No **N+1** queries: fetch related data in one query / batch.
- Select only the fields you need; avoid `SELECT *` in production code.
- Paginate every list query; set a maximum limit.
- Use **transactions** for multi-step writes that must succeed or fail together.
- Close / pool connections the way the project already does. In serverless, reuse the client.
- Cache only with a clear invalidation rule (`PERFORMANCE.md`).

---

## 5. Migration Checklist

- [ ] Migration file created with the project's tool; reversible (has a down step) where the tool supports it
- [ ] Safe for existing data and for the currently deployed code (no downtime break)
- [ ] Destructive parts approved; backup + rollback plan stated
- [ ] Indexes considered for new query patterns
- [ ] Tested on a local / disposable database (with permission if not local)
- [ ] `PROJECT.md` §8 updated

---

## 6. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
