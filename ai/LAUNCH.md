# LAUNCH.md — Release & Launch Guide

> **Status:** Generic template for any project type: mobile app, game, website, web app, desktop app, backend/API, library/CLI.
> Use **only** the sections that match the project type in `PROJECT.md`. Store rules and laws change, so you **MUST** tell the user to verify them on the official sources before launch.

---

## 🤖 Rules for the Agent

1. **Ask before writing.** Use the Intake Questions (Section 0), one group at a time. Skip any group that doesn't apply. Reuse answers already in `PROJECT.md`; don't ask again.
2. **Never invent details:** names, emails, URLs, prices, dates, legal entities. Unknown → `TODO:` and list all TODOs at the end.
3. **Confirm first.** Show a short summary and get a "yes" before producing outputs.
4. **Apply the Conditional Rules** (Section 1): include only what this project needs.
5. **Legal text** (privacy policy, terms, agreements) you draft is a **template, not legal advice**. Say so once, and suggest a professional review when money or sensitive data is involved.
6. **No irreversible actions** (publishing, deploying to production, DNS changes, store submission) without the user's explicit approval.
7. Save the answers as facts in `PROJECT.md`.
8. **Every production release has a rollback plan** (how to revert the app, and the database if migrations ran), stated before the release.
9. Deep checklists: `checklists/deployment.md` (go-live, infrastructure, monitoring, rollback runbook) and `checklists/seo.md` (websites).

---

## 0. Intake Questions

**A. Project:** type(s) and platforms · name · one-line description · stage.
**B. Publisher & ownership:** publisher name (store developer / site owner) · account type (individual / organization) · is the idea owner different from the publisher? · owner name and links · credit wording · copyright holder · written agreement exists?
**C. Contact:** support email · website · social links.
**D. Features & data:** accounts/login · ads · payments/subscriptions · user-generated content · permissions · personal data collected · analytics/tracking · EU/UK users · aimed at children · backend/services.
**E. Distribution:** stores (e.g. Google Play, App Store, Microsoft Store, Mac App Store, Steam), direct download, web hosting, package registry (e.g. npm, PyPI, pub.dev).
**F. Testing:** current stage · testers available · beta channel.
**G. Web only:** domain · hosting · static or server · forms · SEO targets.
**H. Output wanted first.**

---

## 1. Conditional Rules

| If… | Then… |
|---|---|
| Users can create accounts | Account + data deletion is **required** (in-product, plus a web URL for stores that ask for one) |
| Ads or tracking **and** EU/UK users | Consent screen / cookie banner |
| Payments | Terms **required**; refund policy; "restore purchases" for app stores |
| User-generated content | Content rules in Terms; report + block options; a moderation plan |
| Sensitive permissions | Explain each one before requesting it |
| Aimed at children | Children's privacy laws + store family policies; minimal data; no personalized ads |
| Idea owner ≠ publisher | Two-credit About + agreement checklist (Section 7) |
| Game | Feedback only from pause/menu screens; a Credits screen |
| No UI (API, library, CLI) | Skip the UI pages; use Section 5.4 |

---

## 2. Beta Testing

### Channels (examples; check current rules)
| Platform | Beta channel | Notes |
|---|---|---|
| Google Play | Internal / closed / open testing | New **personal** accounts must run a **closed test with a minimum number of testers for a minimum number of days** before production. The current numbers are in Play Console Help; at the time of writing, **12 testers for 14 continuous days**. Internal testing doesn't count toward it |
| Apple | TestFlight | External testers need a beta review; a public link is available |
| Desktop | Beta download / store test flights / beta branch | |
| Web | Staging / preview URL, beta flag | |
| Libraries | Pre-release versions (e.g. `1.0.0-beta.1`) | |

### Tester recruitment (store apps)
1. Create **one tester group** (e.g. a Google Group set to "anyone can join") and attach it to the test track of **every** app.
2. Make **one landing page**: Step 1, join the group → Step 2, an opt-in link + store link for each app. Remind testers to use the same account as on their device's store.
3. Share the single link (personal messaging is free; automated business messaging usually isn't).
4. Recruit about **1.5–2×** the required number, because testers drop out.
5. Keep testers active: regular updates, release notes, reminders.

---

## 3. Feedback System (any product with a UI)

**Flow:** feedback button → saved to the project's backend (or a form/email service if there is no backend) → notification to the team (email, or a sheet/board).
**Errors:** a crash/error reporting tool appropriate to the stack.

**Fields:** type (bug / suggestion / other) · message · optional screenshot · automatic: product, version, platform/OS/device/browser, screen or URL, user or anonymous ID, timestamp, status.

**Placement:** settings/help menu (apps, desktop) · floating button or footer link (web) · pause/menu screens only (games). Optional shake-to-report in mobile test builds.

**Prompt:** ask once after a few days of real use: "How's it going? Found anything broken?" Max once per session.

**Rules:** users can only **create** feedback, never read others' · collect nothing extra · mention it in the privacy policy · the feature is reusable across projects (config-driven).

### Prompt template
```
Add a feedback feature to {{PRODUCT_NAME}} ({{PROJECT_TYPE}}, stack: see PROJECT.md).
- Form: type (Bug/Suggestion/Other), message (required, max 1000), optional screenshot of the current view (captured before the form opens), loading state, success message, offline queue.
- Entry points: {{settings menu / floating button / pause menu}}.
- Auto fields: product, version, platform/OS/device/browser, current screen/URL, user or anonymous ID, server timestamp, status "new".
- Storage: {{backend from PROJECT.md}}; screenshots compressed; access rules: create-only.
- Notify {{FEEDBACK_EMAIL}} on new feedback {{and add a row to a sheet/board}}.
- Error reporting with version + user ID.
- Gentle one-time prompt after a few days of use.
Follow AGENTS.md, CODE_REVIEW.md, DESIGN.md, SECURITY.md. Ask before any database access. List the files and setup steps.
```

---

## 4. Required Pages & Screens

### 🔴 Must-have (any product with users)
| Page | Notes |
|---|---|
| **Privacy Policy** | Required by app stores and by privacy laws whenever personal data is collected, including analytics, crash reports and feedback. Must be a public URL |
| **Contact / Support** | Required by stores; basic trust |
| **Account & data deletion** | If accounts exist |
| **Open-source licenses / notices** | Required by the licenses of most libraries |
| **404 / error pages** | Websites and web apps |

### 🟡 Strongly recommended
Terms & Conditions (**required** with payments or user content) · About (version, credits, links) · Send Feedback · Settings · Cookie Policy + banner (web tracking + EU/UK).

### 🟢 As needed
Consent screen (ads) · permission explanations · pricing / refund policy / restore purchases · report & block / community guidelines · FAQ / help · changelog / what's new · onboarding · status page (SaaS) · accessibility statement · credits (games, licensed assets) · download page (website for an app) · rate-the-app prompt · system requirements (desktop/games).

### Typical structure
**App / desktop:** Settings → Account (Delete) · Preferences · Feedback · Rate · About (version, credits, links) · Contact · Privacy · Terms · Licenses
**Website footer:** Product · Company (About, Contact) · Legal (Privacy, Terms, Cookies, Licenses) · Social · © year + holder

---

## 5. Launch Checklists by Project Type

### 5.1 Mobile app / game (store)
- [ ] Privacy policy URL in the store console and in the app
- [ ] Store privacy / data-safety forms match the policy
- [ ] Content rating questionnaire
- [ ] Store listing: icon, screenshots, feature graphic, descriptions, category, contact
- [ ] Release build: signed, debug off, version bumped; signing keys backed up **outside** the repo
- [ ] Required beta testing completed (Section 2)
- [ ] Crash reporting + feedback live
- [ ] Required pages present (Section 4)

### 5.2 Website / web app
- [ ] Domain + DNS + HTTPS; one canonical host (www or root)
- [ ] Separate preview/staging and production environments; env vars set in hosting, not in code
- [ ] SEO: unique title + meta description per page · one H1 · `sitemap.xml` · `robots.txt` · canonical URLs · Open Graph/social tags + share image · favicon/manifest · alt text · structured data where useful
- [ ] Performance: compressed modern images, lazy loading, font loading strategy, caching/CDN, Core Web Vitals in the green
- [ ] Analytics (with consent if required) + error tracking
- [ ] Forms: server validation, spam protection, confirmation, privacy note
- [ ] Custom domain email with SPF/DKIM/DMARC (if sending email)
- [ ] Uptime monitoring; backups (if there's a backend)
- [ ] Launch day: remove `noindex`, test all pages, links and forms, submit the sitemap to search consoles

### 5.3 Desktop app
- [ ] Code signing (and notarization where the platform requires it)
- [ ] Installer / package for each target OS; uninstall works cleanly
- [ ] Auto-update mechanism (or a documented update path)
- [ ] System requirements documented
- [ ] Crash reporting + feedback
- [ ] Store listings, if distributed through stores

### 5.4 Backend / API / library / CLI
- [ ] Versioning (semantic) + changelog
- [ ] README: install, usage, configuration, examples
- [ ] API docs (e.g. an OpenAPI spec) or reference docs
- [ ] License file
- [ ] CI: tests + build on each PR; release automation
- [ ] Monitoring, logging, alerting (services)
- [ ] Rate limits, auth, backups, rollback plan (services)
- [ ] Publish to the registry **only after approval**

### After launch (all)
- [ ] Watch crashes, errors and uptime closely for the first week
- [ ] Respond to feedback and reviews
- [ ] Plan the first update from real feedback

---

## 6. AI Prompt — Info & Legal Pages

```
Build the standard info and legal pages/screens for {{PRODUCT_NAME}} ({{PROJECT_TYPE}}).
Publisher: {{PUBLISHER_NAME}} · {{SUPPORT_EMAIL}} · {{WEBSITE}}
Idea owner (omit if same): {{OWNER_NAME}} · {{OWNER_LINKS}}
Copyright: {{COPYRIGHT_HOLDER}}
Accounts: {{…}} · Ads: {{…}} · Payments: {{…}} · User content: {{…}} · Tracking: {{…}} · EU/UK users: {{…}}
URLs: privacy {{…}}, terms {{…}}, deletion {{…}}

Build only what applies (LAUNCH.md Sections 1 and 4): settings/footer structure, About with credits, Contact (pre-filled subject with version + device/browser info), Privacy & Terms (open URLs), Licenses (use the platform's built-in tool if one exists), account deletion (confirm + re-authenticate), consent/cookie handling, restore purchases, report/block, credits, 404, SEO tags.
All texts and links in one config file. Follow DESIGN.md, CODE_REVIEW.md and SECURITY.md. Ask before any database access. List the files and setup steps.
```

---

## 7. Publisher vs Idea Owner

They **can** be different (e.g. a developer builds and publishes someone else's idea).

| Where | Shows |
|---|---|
| Store developer / site owner | Always the publishing account |
| About screen / page, footer | Credit both; links allowed |
| Privacy policy | Whoever handles user data (usually the publisher); include the owner if they access data |

**Single credit:** `Designed, developed & published by {{PUBLISHER_NAME}}`
**Two credits:** `Concept & idea by {{OWNER_NAME}} ({{OWNER_LINKS}}) · Designed, developed & published by {{PUBLISHER_NAME}}`
`© {{YEAR}} {{COPYRIGHT_HOLDER}}. All rights reserved.`

Credits are allowed; impersonation (implying someone else made the product) is not.

**Agreement checklist (if different):** ownership of the code, name, brand and domain · ownership of the store/hosting accounts · revenue split · who pays running costs · who can update or remove the product · what happens on exit (transfer, code handover) · responsibility for user data and complaints. *Not legal advice.*

---

## 8. Project-Specific Rules

<!-- rules:start -->
<!-- rules:end -->
