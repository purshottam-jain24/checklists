# SECURITY.md — Security, Data & Privacy

> **Status:** Generic template. Applies to any stack. Tool names are examples only.

Apply this whenever the work touches databases, users, data, auth, payments, files, APIs, keys or infrastructure. If unsure whether something is safe, **stop and ask**.
Schema / migration design rules: `DATABASE.md`. Security audits: `checklists/app-security-audit.md` (secrets, reverse engineering, client trust, mobile/desktop) and `checklists/security.md` (web app code).

---

## 1. Database Access — Permission Required

You **MUST NOT** access any database **without the user's explicit permission**. This covers:

| Action | Allowed without asking? |
|---|---|
| Reading data (queries, `SELECT`, `get`, `find`, listing collections/tables, viewing records) | ❌ **No.** Ask first |
| Writing data (insert, update, upsert, delete) | ❌ **No.** Ask first |
| Schema changes, migrations, indexes, security rules deployment | ❌ **No.** Ask first |
| Seed scripts, import/export, backups, restores | ❌ **No.** Ask first |
| Running scripts or admin/console tools that touch the database | ❌ **No.** Ask first |
| **Writing code** that will access the database when the user runs it | ✅ Yes, as part of the task. But **MUST NOT run it** against a database without permission |

This applies to **every environment**: local, development, staging, production, emulators with shared data.

**How to ask:**
```
I need database access to <purpose>.
- Environment: <local / dev / staging / production>
- Action: <read / write / migrate>, on <table/collection>
- Exact query or script: <…>
- Effect: <what will change, how many records>
- Reversible: <yes / no, and how>
May I run this?
```
- Permission is valid only for **that specific action**. Ask again for anything new.
- **Production** data: also suggest a backup before any write.
- You **MUST NOT** print, copy or store real user data in chat, logs, docs or commits.

---

## 2. Secrets & Keys

- ❌ Never commit API keys, passwords, tokens, private keys, certificates, signing keys or `.env` files.
- ✅ Use environment variables or a secret manager; keep a `.env.example` with **names only, no values**.
- ❌ Never put secret keys in client code (browser, mobile app, desktop app). Anything shipped to users can be extracted. Secret operations belong on a server or in serverless functions.
- Public client keys are acceptable **only** when protected by server-side rules, restrictions or quotas.
- You **MUST NOT** read real `.env` / secret files unless the user asks.
- If a secret is committed or exposed: **tell the user immediately**. It **must be rotated**; deleting the commit isn't enough.

## 3. Authentication & Authorization

- Use a trusted auth provider or library. Never build password storage or crypto yourself.
- Check permissions **on the server / in security rules**, never only in the UI.
- Access rules default to **deny**, then allow only what's needed.
- Users can access **only their own** data unless the feature requires otherwise.
- Tokens and sessions: expire them, refresh them securely, invalidate them on logout and password change.

## 4. Input & Output

- Validate all input **on the server** as well as the client.
- Escape or sanitize output to prevent injection (XSS, HTML/script injection).
- Use parameterized queries / ORM methods. Never build queries by string concatenation.
- Uploads: restrict file type and size, check the real content type, rename the stored files, never execute uploads.
- Rate-limit and add spam/bot protection to login, sign-up, forms and public endpoints.

## 5. Privacy

- Collect **only** the data a feature needs.
- All personal data collected **MUST** be listed in the Privacy Policy (and in store privacy forms, if any).
- Never log passwords, tokens, payment data or sensitive personal data.
- Provide account/data deletion if users can create accounts.
- Request permissions (location, camera, contacts, etc.) only when needed, with an explanation.
- Use consent banners/screens where the law requires them (e.g. tracking or ads with EU/UK users).

## 6. Network, Storage & Infrastructure

- HTTPS / TLS everywhere.
- Store sensitive data on-device only in the platform's secure storage, never in plain local storage or files.
- Use least-privilege access for service accounts, API keys and cloud roles.
- You **MUST NOT** create, change or delete cloud resources, DNS, hosting or CI secrets without the user's permission.

## 7. Dependencies

- Prefer well-maintained, widely used packages. Check the license and the last update.
- Run the stack's dependency audit tool before releases and report vulnerabilities to the user.

## 8. Release Builds

- Debug mode, verbose logs, test endpoints and dev tools **off** in production.
- Signing keys and certificates are stored safely **outside the repo** and backed up (the user's responsibility; remind them).
- Web: security headers (HTTPS redirect, CSP where possible, `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors`).

---

## 9. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
