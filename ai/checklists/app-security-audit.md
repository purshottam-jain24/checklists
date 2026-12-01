> **Audit checklist — reference only. Read `ai/checklists/README.md` before using it.**
> The rule files in `ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# App Security Audit — Agent Playbook

> **Status:** Generic. Works for any project: mobile (Flutter, React Native, native Android/iOS, Capacitor/Ionic, Unity), web (SPA, SSR, static), desktop (Electron, Tauri, native), backend/API.
> **Trigger:** "Run the security audit" / "Audit this app's security" / "Check if this app has secrets".

This playbook makes an AI agent work out **how the project is built**, **whether it contains secrets**, **what an attacker could extract or bypass**, and **how to fix it**, ending with a prioritized report.

If the project uses the rule kit (`AGENTS.md`, `ai/`), read `AGENTS.md` and `ai/PROJECT.md` first. Their rules still apply.

---

## 0. Hard Rules for This Audit

1. **Read-only.** You **MUST NOT** change, create, move or delete any project file during the audit. Fixes come later, only after the user approves them (Section 11).
2. **Never reveal secret values.** When you find a secret, show only its **type, file, line, and a redacted preview** (first 4 characters + `…`). Never paste the full value into chat, the report, logs or commits.
3. **Never use discovered secrets.** Don't test keys against live services, don't call discovered endpoints, don't log in anywhere.
4. **No database access**: no reads, no writes, no admin consoles, no rules deployment. Read **code and config files only**.
5. **No network attacks.** No scanning, fuzzing or probing of live servers. This is a code and config review.
6. **Only this project.** Don't analyze, decompile or download third-party apps.
7. **Commands:** you **MAY** run read-only commands (`git log`, `git ls-files`, `grep`/`rg`, the stack's dependency audit or list command). Ask before installing any tool (e.g. a secret scanner) or running a build.
8. **No guessing.** Every finding **MUST** cite a file and line, or a command output. If something can't be determined from the code, list it as a **question for the user**, not as a finding.
9. **Mark how confident each finding is:** ✅ `confirmed` (seen in code) · ⚠️ `likely` (strong evidence, needs the user to confirm) · ❓ `unknown`.

---

## 1. Phase 1 — Discover the Stack

Scan the root and the top 2–3 folder levels (skip `node_modules`, `build`, `dist`, `.dart_tool`, `Pods`, `vendor`, `target`, `.git`).

| Signal file(s) | Means |
|---|---|
| `pubspec.yaml`, `lib/main.dart` | Flutter / Dart |
| `package.json` + `react-native`, `metro.config.*` | React Native (check for Hermes) |
| `capacitor.config.*`, `ionic.config.json`, `config.xml` (Cordova) | Web app in a native WebView |
| `android/` with `build.gradle(.kts)`, `AndroidManifest.xml` | Android (native or as part of a cross-platform app) |
| `ios/`, `*.xcodeproj`, `Info.plist`, `Podfile`, `Package.swift` | iOS |
| `vite.config.*`, `next.config.*`, `webpack.config.*`, `angular.json`, `svelte.config.*`, `nuxt.config.*` | Web frontend (find out which is SPA, SSR or static) |
| `electron` in `package.json`, `main.js` / `preload.js` | Electron desktop |
| `src-tauri/`, `tauri.conf.json` | Tauri desktop |
| `ProjectSettings/`, `Assets/`, `*.unity` | Unity (check whether it builds with Mono or IL2CPP) |
| `firebase.json`, `firestore.rules`, `storage.rules`, `functions/` | Firebase backend |
| `supabase/`, migrations with RLS policies | Supabase backend |
| `server/`, `api/`, `Dockerfile`, `serverless.yml`, `wrangler.toml`, `vercel.json`, `netlify.toml` | Backend / serverless / hosting |
| `.github/workflows/`, `codemagic.yaml`, `bitrise.yml`, `fastlane/` | CI/CD (often holds secrets and release flags) |

**Output of this phase:** a table of each app/platform with its language, framework, build tool, backend and hosting, each with its source file.

---

## 2. Phase 2 — Map Where Trust Lives

Draw the trust map: **what runs on the user's device (untrusted) vs on servers you control (trusted).**

```
Device (attacker controls this)          Server / cloud (you control this)
├── UI, business logic                    ├── APIs / functions
├── local DB / storage                    ├── database + access rules
├── entitlement / premium checks?         ├── purchase verification?
└── calls to: ……                          └── third-party APIs with secret keys
```

For each **important decision**, record where it's enforced:

| Decision | Enforced on | File | Risk if client-only |
|---|---|---|---|
| Is the user logged in / who are they | | | |
| Is the user Pro / premium / subscribed | | | |
| Purchase validity | | | |
| Usage limits, quotas, free-tier caps | | | |
| Scores, rewards, currency, referrals (games/apps) | | | |
| Access to other users' data | | | |
| Admin / staff features | | | |
| Feature flags | | | |

**Rule of thumb:** anything enforced **only** on the device can be bypassed by a modified app or browser dev tools.

---

## 3. Phase 3 — Secrets Scan

### 3.1 Files to check
- `.env`, `.env.*`, `*.env` (check whether they're **tracked by git**: `git ls-files | grep -i env`)
- `google-services.json`, `GoogleService-Info.plist`, `firebase_options.dart`, `firebase.json`
- `key.properties`, `local.properties`, `gradle.properties`, `*.jks`, `*.keystore`, `*.p12`, `*.pem`, `*.key`, `*.mobileprovision`
- Constants / config files (`constants.*`, `config.*`, `env.*`, `secrets.*`, `api.*`)
- `AndroidManifest.xml` meta-data, `Info.plist`, `strings.xml`, `app.json`, `capacitor.config.*`
- Web `public/` / `static/` folders and built output if committed (`dist/`, `build/`)
- CI files (`.github/workflows/*`, `codemagic.yaml`, `fastlane/*`)
- Test fixtures, scripts, notebooks, docs and README files (keys often leak here)

### 3.2 Patterns to search (redact results)
| Pattern | Likely |
|---|---|
| `AKIA[0-9A-Z]{16}` | AWS access key ID |
| `AIza[0-9A-Za-z_-]{35}` | Google API key (often public-by-design, see 3.3) |
| `sk_live_`, `rk_live_` | Stripe **secret** key 🔴 |
| `pk_live_` | Stripe publishable key (public) |
| `-----BEGIN (RSA \|EC \|OPENSSH \|)PRIVATE KEY-----` | Private key 🔴 |
| `"private_key":` / `"type": "service_account"` | Google service account 🔴 |
| `ghp_`, `github_pat_`, `glpat-` | GitHub / GitLab token 🔴 |
| `xox[baprs]-` | Slack token 🔴 |
| `eyJ[A-Za-z0-9_-]{10,}\.` | JWT (check for `service_role` in Supabase keys 🔴) |
| `rzp_live_` + a secret nearby | Razorpay key (the key_secret is 🔴) |
| `mongodb(\+srv)?://.*:.*@`, `postgres(ql)?://.*:.*@`, `mysql://.*:.*@` | Database URL with a password 🔴 |
| `(?i)(secret\|password\|passwd\|api[_-]?key\|token\|auth)["'\s:=]+["'][^"']{8,}` | Generic hardcoded credential |

### 3.3 Classify every hit
| Class | Examples | Verdict |
|---|---|---|
| 🔴 **Real secret** | Stripe `sk_`, service-account JSON, Supabase `service_role`, DB passwords, private keys, OpenAI/LLM keys, SMTP passwords, any third-party API secret | **Must never be in client code or the repo.** Rotate it if it's in git history |
| 🟡 **Public-by-design, needs restriction** | Firebase web/app config, Google Maps/Places key, Supabase `anon` key, Stripe `pk_`, Algolia search-only key | Fine to ship **only if** protected by access rules / RLS / API key restrictions (package name, SHA-1, HTTP referrer, API limits). Check that those restrictions exist |
| 🟢 **Not a secret** | Public URLs, IDs, analytics IDs | Info only |

### 3.4 Git history
Secrets removed from the files may still be in history:
- `git log --all --oneline -- <sensitive-file>` for each file in 3.1
- `git log --all -p -S "<pattern prefix>" --oneline | head` (show only the commit hashes and file names in the report, not the values)
- If a secret scanner (gitleaks, trufflehog) is installed, run it **read-only**. Ask before installing one.

A secret that was **ever** pushed is **compromised**. The fix is **rotate it**, not just delete it.

---

## 4. Phase 4 — Reverse-Engineering Exposure

For each platform found, check the relevant rows and record what an attacker can recover.

| Stack | What attackers can recover | Check in the project |
|---|---|---|
| **Web SPA / static** | All JS; original source if source maps are shipped; every API endpoint and client key | Source maps disabled in production (`build.sourcemap`, `devtool`, `productionBrowserSourceMaps`); no `.map` files in `public/` or committed build output; no secrets in `VITE_*` / `NEXT_PUBLIC_*` / `REACT_APP_*` variables (these are **always public**) |
| **Web SSR** (Next/Nuxt/etc.) | Client bundles as above; server code stays private | Secrets used **only** in server code / API routes; never passed to client components or props |
| **Flutter** | Native ARM snapshot (`libapp.so`); class/function names and strings with tools; logic is hard but possible to recover | Release builds use `--obfuscate --split-debug-info` (check build scripts, CI, docs); no secrets in Dart constants; `kDebugMode` blocks don't expose dev features |
| **React Native** | JS bundle inside the APK/IPA; readable unless Hermes bytecode is used | Hermes enabled; no secrets in JS; no `__DEV__`-only bypasses left reachable |
| **Capacitor / Cordova / Ionic** | **Plain web assets** inside the APK; as easy to read as a website | Treat as a web SPA; source maps off; `webDir` contains only production files |
| **Native Android (Kotlin/Java)** | Near-original code via decompilers unless shrunk/obfuscated | `minifyEnabled`/`isMinifyEnabled true` (R8) in release; ProGuard rules not over-broad (`-keep class **`); `debuggable` not true in release |
| **Native iOS** | Harder (compiled), but strings, endpoints and class names are visible | No secrets in `Info.plist` / code; release config strips debug symbols |
| **Unity** | Mono: near-original C# with decompilers; IL2CPP: much harder | Scripting backend = IL2CPP for release; no secrets in `Resources` / StreamingAssets |
| **Electron** | `app.asar` is just an archive, so all JS is readable | Secrets not in the renderer or main process code; `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`; safe IPC |
| **Tauri** | Frontend assets readable; Rust core harder | Commands allow-listed; no secrets in the frontend |

Rate each platform: 🟢 Easy to extract · 🟡 Medium · 🟠 Hard · 🔴 Very hard.

---

## 5. Phase 5 — Client-Side Trust & Paywall Bypass

For each item enforced client-side in Phase 2:
- **Premium / Pro:** find how the app learns the user is Pro (server response, local flag, store SDK). Plain boolean saved locally = 🟢 easy bypass. **Signed entitlement checked with a built-in public key** = harder. Feature needs the server to work = can't be bypassed by patching.
- **Purchases:** verified on a server through the official store API (Google Play Developer API / App Store Server API), or only in the app?
- **App attestation:** Play Integrity / App Attest / DeviceCheck / Firebase App Check used on sensitive server calls?
- **Single point of check:** is there one `isPro()` that a patch can flip? Suggest checking in each premium feature.
- **Games:** scores, currency and rewards validated on the server?
- **Rate limits / quotas:** enforced server-side?

---

## 6. Phase 6 — Device, Data & Platform Hardening

**Data at rest**
- Tokens and credentials in secure storage (Keystore/EncryptedSharedPreferences, Keychain, OS credential vault), not plain prefs, localStorage or files.
- Is sensitive local data encrypted where needed? (A user's own non-sensitive data, e.g. a personal library, is low risk.)
- Android `allowBackup` / data extraction rules: is sensitive data excluded from backups?
- Nothing sensitive in logs (`print`, `console.log`, `Log.d`, `debugPrint`) in release builds.

**Data in transit**
- HTTPS only; Android `usesCleartextTraffic` false / network security config; iOS ATS without broad exceptions.
- Certificate pinning: present? Needed? (Recommended for finance/health; optional otherwise.)

**Inputs from outside the app** (common blind spot)
- **Deep links / app links / URL schemes:** parameters validated; no sensitive action without confirmation.
- **Share intents / share extensions:** shared text/links validated and parsed strictly (expected domain and format only).
- **Imported files (ZIP, JSON, CSV, images):** size limits, zip-bomb protection (max uncompressed size / file count), no path traversal when extracting (`../`), malformed JSON handled, parsing off the UI thread.
- **Exported components (Android):** activities, services, receivers and providers marked `exported="true"` only when needed, with permissions.
- **WebViews:** no `setJavaScriptEnabled` + `addJavascriptInterface` on untrusted content; file access off; only trusted origins loaded.

**Sensitive screens**
- `FLAG_SECURE` / screenshot protection where needed (payments, private content).
- Clipboard: don't copy secrets; clear it if you do copy sensitive values.

**Permissions**
- Requested permissions match real use (manifest / `Info.plist`); remove unused ones.

---

## 7. Phase 7 — Backend & Cloud (if the project has one)

Read code and config only. No database access, no deployments.
- **Access rules:** Firestore/Storage rules, Supabase RLS, API auth middleware. Do they default to deny? Can users only access their own data? Look for `allow read, write: if true` / disabled RLS.
- **Functions / API:** auth checked on every protected endpoint; input validated; errors don't leak stack traces or secrets.
- **CORS:** not `*` on authenticated APIs.
- **Secrets:** in environment / secret managers, not in code.
- **Rate limiting / abuse protection** on auth, purchase verification and expensive endpoints.
- **Webhooks:** signatures verified (payment providers, etc.).

---

## 8. Phase 8 — Dependencies & Build

- Run the stack's **read-only** audit/outdated command (e.g. `npm audit`, `pnpm audit`, `flutter pub outdated`, `./gradlew dependencies`, `pip-audit` if installed). Ask before installing anything.
- Flag abandoned packages, packages with known vulnerabilities, and unnecessary packages with broad permissions.
- Release config: debug flags off, logging reduced, dev menus/endpoints unreachable, signing keys **not** in the repo.
- CI: secrets come from CI secret storage, not plain YAML; release jobs don't print secrets.

---

## 9. Phase 9 — Privacy & Store Compliance (quick check)

- Data actually collected (analytics, crash reporting, network calls) vs what the privacy policy / store data forms claim.
- Third-party SDKs that collect data (analytics, ads, attribution), all disclosed?
- Account/data deletion present if accounts exist.
- Claims like "no server" or "everything stays on device": do they still hold, given the network calls the code makes?

---

## 10. Report Format

Produce the report in this structure. Save it **only if the user asks**, and ask where (suggestion: `docs/security-audit-YYYY-MM-DD.md` if a `docs/` folder already exists; don't create new folders unasked, `ai/REPO.md`). Never include secret values.

```
# Security Audit — <project> — <date>

## 1. Summary
- Overall risk: Low / Medium / High / Critical
- Top 3 issues (one line each)
- Secrets found: <count> real · <count> public-by-design · <count> in git history

## 2. How the project is built
<Phase 1 table>

## 3. Trust map
<Phase 2 diagram + decisions table>

## 4. Secrets
| # | Type | File:line | Preview (redacted) | Class 🔴/🟡/🟢 | In git history? | Action |

## 5. Reverse-engineering exposure
| Platform | Difficulty | What an attacker gets | Current protections | Missing |

## 6. Findings
For each, sorted by severity:
### [SEVERITY] <title>  (confidence: ✅/⚠️/❓)
- Where: <file:line>
- What an attacker can do: <concrete, one or two sentences>
- Fix: <specific change>
- Effort: S / M / L

## 7. Fix plan (in order)
1. Immediately (Critical/High): …
2. Before release: …
3. Later / nice to have: …

## 8. Not worth doing (for this project)
<Protections that cost more than they save, with a one-line reason>

## 9. Questions for the user
<Things the code can't answer: key restrictions set in consoles, server config not in repo, threat model, price/value of what's protected>
```

### Severity
| Level | Meaning |
|---|---|
| 🔴 **Critical** | Real secret exposed (repo, client or history), open database rules, server auth bypass, other users' data reachable |
| 🟠 **High** | Paid features / purchases bypassable with easy tools; sensitive data stored in plain text; exploitable input handling |
| 🟡 **Medium** | Missing obfuscation/minification; source maps shipped; public keys without restrictions; missing attestation |
| 🔵 **Low** | Hardening gaps with limited impact; debug leftovers; extra permissions |
| ⚪ **Info** | Good practices found, notes, accepted risks |

**Calibrate to the project.** A free, offline, no-account app doesn't need bank-level shielding. A payments app does. Say which protections are **worth it** for this project and which aren't (Section 8).

---

## 11. After the Report

1. Ask the user which fixes to apply.
2. Apply them **one at a time**, each on its own branch (`fix/security-<short-name>`), following the project's git and code rules (`ai/GIT.md`, `ai/CODE_REVIEW.md` if present).
3. **Exposed secrets:** first tell the user to **rotate** them in the provider's console (you can't do this for them). Then remove them from the code and move them to server-side or secret storage. Rewriting git history needs **explicit user approval** and coordination, because it rewrites shared history.
4. Re-run the relevant audit phases after fixing, and update the report.
5. If the project uses the rule kit: record new security rules the user approves in `ai/SECURITY.md`, and record facts (e.g. "Pro is verified server-side with signed entitlements") in `ai/PROJECT.md`.

---

## 12. Never

- ❌ Print, copy or commit a full secret value
- ❌ Use a discovered key or call a discovered endpoint
- ❌ Access a database, admin console or cloud resource
- ❌ Modify files during the audit
- ❌ Install tools or run builds without asking
- ❌ Report a finding you didn't see in the code (put it under questions instead)
- ❌ Rewrite git history or rotate keys on your own
