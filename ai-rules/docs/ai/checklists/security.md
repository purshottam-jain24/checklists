> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Universal Security Audit Checklist for Web Applications

**Purpose:** A comprehensive, exhaustive checklist for auditing any web application codebase. Designed to be used by local LLMs, manual reviewers, or automated tools — no cloud APIs required. Feed this to any local model with your codebase and it will systematically find bugs, vulnerabilities, and logic flaws.

**How to use:** Give your local model this file + your codebase and say:  
> "Read every file in the codebase. Go through every section of this checklist. For each item, find the relevant code, verify it, and report any failures with exact file paths, line numbers, and concrete attack scenarios."

---

## Table of Contents

1. [Authentication & Session Management](#1-authentication--session-management)
2. [Authorization & Access Control](#2-authorization--access-control)
3. [Input Validation & Sanitization](#3-input-validation--sanitization)
4. [Output Encoding & Injection Prevention](#4-output-encoding--injection-prevention)
5. [API & Endpoint Security](#5-api--endpoint-security)
6. [Payment & Financial Logic](#6-payment--financial-logic)
7. [File Upload & Storage](#7-file-upload--storage)
8. [Cryptography & Secrets](#8-cryptography--secrets)
9. [Cookie & Token Security](#9-cookie--token-security)
10. [Rate Limiting & Abuse Prevention](#10-rate-limiting--abuse-prevention)
11. [Data Integrity & Race Conditions](#11-data-integrity--race-conditions)
12. [Error Handling & Information Leakage](#12-error-handling--information-leakage)
13. [Database Security](#13-database-security)
14. [Server-Side Request Forgery (SSRF)](#14-server-side-request-forgery-ssrf)
15. [Dependency & Supply Chain](#15-dependency--supply-chain)
16. [Configuration & Infrastructure](#16-configuration--infrastructure)
17. [Business Logic Flaws](#17-business-logic-flaws)
18. [Client-Side Security](#18-client-side-security)
19. [Logging & Monitoring](#19-logging--monitoring)
20. [Email & Notification Security](#20-email--notification-security)

---

## 1. Authentication & Session Management

### 1.1 Password & Credential Handling
- [ ] Passwords never stored in plaintext — hashed with bcrypt/scrypt/argon2 with salt
- [ ] Password minimum length enforced (8+ characters)
- [ ] Password complexity requirements exist
- [ ] No hardcoded passwords, API keys, or secrets in source code
- [ ] Default credentials removed or changed
- [ ] Password reset tokens are single-use and time-limited
- [ ] Password reset doesn't reveal whether email exists
- [ ] Old password required to change password
- [ ] Failed login attempts are rate-limited
- [ ] Account lockout after N failed attempts (with unlock mechanism)

### 1.2 Session Management
- [ ] Session tokens are cryptographically random (128+ bits entropy)
- [ ] Sessions expire after inactivity timeout
- [ ] Sessions expire after absolute timeout
- [ ] Session invalidated on logout (server-side, not just cookie deletion)
- [ ] Session invalidated on password change
- [ ] Session fixation prevented (new session ID after login)
- [ ] Concurrent session limits enforced (if applicable)
- [ ] Session tokens not in URLs
- [ ] Session tokens not logged

### 1.3 Multi-Factor Authentication
- [ ] OTP/2FA tokens are time-limited
- [ ] OTP tokens are single-use
- [ ] OTP is bound to the specific action (email, phone, etc.)
- [ ] OTP brute-force prevented via rate limiting
- [ ] OTP retry count limited
- [ ] Backup codes are hashed and single-use

### 1.4 OAuth / Third-Party Auth
- [ ] State parameter used to prevent CSRF
- [ ] Redirect URI strictly validated (exact match, not prefix)
- [ ] Token exchange happens server-side (not client)
- [ ] ID token signature verified
- [ ] Scopes are minimal (least privilege)

---

## 2. Authorization & Access Control

### 2.1 Role-Based Access
- [ ] Every endpoint/action checks authorization (not just authentication)
- [ ] Admin functions require admin role verification
- [ ] Role checks happen server-side (never trust client claims)
- [ ] Horizontal privilege escalation prevented (user A can't access user B's data)
- [ ] Vertical privilege escalation prevented (user can't become admin)
- [ ] Default deny: new endpoints require explicit authorization

### 2.2 Resource Access
- [ ] Direct object references validated (can user access this document ID?)
- [ ] API doesn't expose sequential/predictable IDs that allow enumeration
- [ ] Bulk data endpoints require appropriate authorization level
- [ ] Delete/modify operations verify ownership
- [ ] Soft-deleted data not accessible to unauthorized users

### 2.3 Function-Level Access
- [ ] Every server action/API route has an auth check at the top
- [ ] No debug/test endpoints accessible in production
- [ ] Admin panels protected by authentication
- [ ] Admin panels not accessible via public URLs without auth
- [ ] GraphQL introspection disabled in production (if applicable)

---

## 3. Input Validation & Sanitization

### 3.1 String Inputs
- [ ] Maximum length enforced on ALL string fields (server-side)
- [ ] Minimum length enforced where applicable
- [ ] Regex validation on structured fields (email, phone, dates, zip codes)
- [ ] Unicode/encoding attacks handled (null bytes, overlong UTF-8)
- [ ] Leading/trailing whitespace stripped
- [ ] Control characters rejected or stripped

### 3.2 Numeric Inputs
- [ ] Type validated (is it actually a number?)
- [ ] Range validated (min/max bounds)
- [ ] NaN and Infinity handled
- [ ] Integer overflow checked (if applicable)
- [ ] Negative numbers rejected where inappropriate
- [ ] Decimal precision limited where applicable

### 3.3 Object & Array Inputs
- [ ] Only whitelisted fields accepted (no arbitrary field injection)
- [ ] Nested object depth limited
- [ ] Array length limited
- [ ] Prototype pollution prevented (`__proto__`, `constructor`, `prototype` rejected)
- [ ] JSON parsing errors handled gracefully

### 3.4 File Inputs
- [ ] File type validated by MIME type AND magic bytes (not just extension)
- [ ] File size limited (server-side, not just client)
- [ ] Filename sanitized (no path traversal: `../`, null bytes)
- [ ] File content scanned (no embedded scripts in images/PDFs)
- [ ] Double extensions rejected (file.php.jpg)
- [ ] Null byte injection in filenames prevented

### 3.5 URL & Path Inputs
- [ ] URL scheme validated (only http/https)
- [ ] Internal/private IPs rejected in URL inputs (SSRF prevention)
- [ ] Path traversal prevented (`..`, `%2e%2e`, encoded variants)
- [ ] Path normalized before validation
- [ ] Redirect URLs validated against allowlist

---

## 4. Output Encoding & Injection Prevention

### 4.1 Cross-Site Scripting (XSS)
- [ ] All user input HTML-encoded before rendering in HTML context
- [ ] All user input JS-encoded before rendering in JavaScript context
- [ ] All user input URL-encoded before rendering in URL context
- [ ] All user input CSS-encoded before rendering in CSS context
- [ ] Content-Type headers set correctly on all responses
- [ ] X-Content-Type-Options: nosniff header set
- [ ] Template engine auto-escaping enabled
- [ ] `dangerouslySetInnerHTML` (React) / `v-html` (Vue) audited for user input
- [ ] SVG uploads sanitized (can contain JavaScript)

### 4.2 SQL Injection
- [ ] Parameterized queries used everywhere (no string concatenation)
- [ ] ORM queries don't use raw SQL with user input
- [ ] Stored procedures don't concatenate user input
- [ ] Database user has minimal privileges

### 4.3 NoSQL Injection
- [ ] Query operators (`$gt`, `$ne`, `$where`, `$regex`) can't be injected via user input
- [ ] Object inputs validated before database queries
- [ ] `$where` and JavaScript execution disabled in queries
- [ ] Firestore/DynamoDB: user input never used as field paths without validation

### 4.4 Command Injection
- [ ] No `exec()`, `eval()`, `system()`, `child_process.exec()` with user input
- [ ] If shell commands needed, use parameterized APIs (not string interpolation)
- [ ] Template literals in shell commands fully escaped
- [ ] `new Function()` not used with user input

### 4.5 LDAP / XML / Template Injection
- [ ] XML parsers: external entity processing disabled (XXE prevention)
- [ ] XSLT: user input not used in stylesheets
- [ ] Template engines: user input not used as template strings
- [ ] LDAP queries: special characters escaped

### 4.6 Email Injection
- [ ] Email headers (To, CC, BCC, Subject) don't accept newlines from user input
- [ ] Email body content HTML-escaped if rendering HTML emails
- [ ] From/Reply-To headers not controllable by user

---

## 5. API & Endpoint Security

### 5.1 CSRF Protection
- [ ] State-changing operations require CSRF tokens OR
- [ ] SameSite=Strict cookies used OR
- [ ] Origin/Referer header validated on all state-changing requests
- [ ] GET requests don't modify state
- [ ] Custom headers required for API calls (framework-provided or manual)

### 5.2 CORS
- [ ] Access-Control-Allow-Origin is NOT `*` for authenticated endpoints
- [ ] Allowed origins are specific (not wildcard patterns)
- [ ] Credentials not allowed with wildcard origins
- [ ] Preflight responses cached appropriately
- [ ] CORS not disabled for convenience

### 5.3 Request Validation
- [ ] Content-Type header validated on POST/PUT/PATCH requests
- [ ] Request body size limited (prevent large payload DoS)
- [ ] Unexpected HTTP methods rejected (405 Method Not Allowed)
- [ ] API versioning in place to prevent breaking changes

### 5.4 Response Security
- [ ] No sensitive data in GET responses that could be cached
- [ ] Cache-Control headers set for sensitive responses
- [ ] No sensitive data in error responses
- [ ] Response doesn't include internal server information (versions, paths)
- [ ] Unnecessary response headers removed (X-Powered-By, Server)

### 5.5 Webhook Security
- [ ] Webhook signature verified using timing-safe comparison
- [ ] Webhook secret is required (no fallback values)
- [ ] Webhook payload validated and parsed safely
- [ ] Webhook responses don't leak internal information
- [ ] Webhook idempotency handled (same event processed only once)
- [ ] Webhook replay attacks prevented (timestamp validation)

---

## 6. Payment & Financial Logic

### 6.1 Amount & Currency
- [ ] Amount is server-determined (never from client)
- [ ] Amount verified against payment gateway API (not just client-reported)
- [ ] Currency validated server-side
- [ ] Decimal precision handled correctly (integer cents/paise, not floats)
- [ ] Negative amounts rejected
- [ ] Zero-amount payments rejected (unless intended)

### 6.2 Payment Flow
- [ ] Payment signature verified (timing-safe)
- [ ] Payment status confirmed with gateway API (captured/settled, not just authorized)
- [ ] Order ID binding: payment is tied to a specific order/document
- [ ] Double-payment prevented (idempotency)
- [ ] Partial payment handling defined
- [ ] Refund logic validates original payment
- [ ] Payment callbacks/webhooks are the source of truth (not client redirect)

### 6.3 Order Integrity
- [ ] Order cannot be modified after payment initiated
- [ ] Order total recalculated server-side before payment
- [ ] Coupon/discount codes validated server-side with proper bounds
- [ ] Cart/order race conditions handled (item unavailable during checkout)
- [ ] Duplicate order prevention

---

## 7. File Upload & Storage

### 7.1 Upload Validation
- [ ] File type validated by MIME AND magic bytes (not just Content-Type header)
- [ ] File extension validated against allowlist
- [ ] File size limited server-side
- [ ] Filename sanitized: no `..`, no null bytes, no special characters
- [ ] File renamed to random/UUID on server (don't use user-provided filename)
- [ ] Upload directory is outside web root (if applicable)
- [ ] Antivirus/malware scan on uploads (for high-security apps)

### 7.2 Storage Security
- [ ] Uploaded files not directly executable (no .php, .jsp, .py in web root)
- [ ] Storage path uses allowlisted prefixes (prevent writing to arbitrary paths)
- [ ] File permissions are restrictive (not world-readable unless intended)
- [ ] Signed URLs used for private files (with expiry)
- [ ] File deletion validates ownership and path

### 7.3 Download Security
- [ ] Content-Disposition header set to prevent browser execution
- [ ] Content-Type header set correctly (not from user input)
- [ ] Range requests handled safely (no DoS via many small ranges)
- [ ] Access control checked on every download (not just URL obscurity)

---

## 8. Cryptography & Secrets

### 8.1 Secret Management
- [ ] No secrets in source code (grep for API keys, passwords, private keys)
- [ ] No secrets in git history (check with `git log -p | grep -i secret`)
- [ ] Secrets in environment variables or secret manager (not config files in repo)
- [ ] `.env` files in `.gitignore`
- [ ] Different secrets for dev/staging/production
- [ ] Secrets rotated on suspected compromise
- [ ] File permissions on secret files are restrictive (600 or 400)

### 8.2 Encryption
- [ ] TLS 1.2+ enforced for all connections
- [ ] Strong cipher suites only (no RC4, DES, export ciphers)
- [ ] Certificate pinning for mobile apps (if applicable)
- [ ] Sensitive data encrypted at rest (PII, financial data)
- [ ] Encryption keys separate from encrypted data
- [ ] Key rotation mechanism exists

### 8.3 Hashing & Comparison
- [ ] Passwords hashed with bcrypt/scrypt/argon2 (not MD5/SHA1/SHA256)
- [ ] Signature/HMAC comparisons use timing-safe functions
- [ ] Cryptographic random used for tokens (not `Math.random()` or `Date.now()`)
- [ ] Salt unique per user/record (not global)

---

## 9. Cookie & Token Security

### 9.1 Cookie Flags
- [ ] `HttpOnly` on all auth/session cookies (prevents JavaScript access)
- [ ] `Secure` flag on all cookies in production (HTTPS only)
- [ ] `SameSite=Strict` or `SameSite=Lax` on all cookies
- [ ] `Path` scoped appropriately (not overly broad)
- [ ] `Domain` not set to a parent domain unnecessarily
- [ ] Cookie expiry set appropriately (not excessively long)

### 9.2 JWT Security (if applicable)
- [ ] Algorithm specified and validated (no `alg: none` attack)
- [ ] Secret/key is strong (256+ bits)
- [ ] Expiry (`exp`) claim set and validated
- [ ] Issuer (`iss`) claim validated
- [ ] Audience (`aud`) claim validated
- [ ] JWT not stored in localStorage (use httpOnly cookies)
- [ ] JWT refresh token rotation implemented
- [ ] Revocation mechanism exists (blacklist or short expiry + refresh)

### 9.3 Token Security
- [ ] Tokens are cryptographically random (128+ bits)
- [ ] Tokens are single-use where appropriate (OTP, password reset)
- [ ] Token expiry enforced server-side
- [ ] Tokens invalidated after use
- [ ] Token scope limited (not a universal API key)

---

## 10. Rate Limiting & Abuse Prevention

### 10.1 Rate Limits
- [ ] Login attempts rate-limited (per user and per IP)
- [ ] Registration rate-limited (per IP)
- [ ] Password reset rate-limited (per email and per IP)
- [ ] OTP/2FA attempts rate-limited
- [ ] API endpoints rate-limited (per user/API key and per IP)
- [ ] File upload rate-limited
- [ ] Search/query endpoints rate-limited
- [ ] Email sending rate-limited
- [ ] Payment creation rate-limited

### 10.2 DoS Prevention
- [ ] Request body size limited
- [ ] Request timeout configured
- [ ] Slow-loris protection (connection timeout)
- [ ] Regex denial-of-service (ReDoS) patterns avoided
- [ ] Database query timeout configured
- [ ] Pagination enforced on list endpoints (no unbounded queries)
- [ ] Expensive operations are async/queued

### 10.3 Bot Prevention
- [ ] CAPTCHA on public forms (registration, contact, etc.)
- [ ] Honeypot fields for simple bot detection
- [ ] User-Agent validation (optional, not relied upon)
- [ ] Behavioral analysis for suspicious patterns

---

## 11. Data Integrity & Race Conditions

### 11.1 Race Conditions
- [ ] Check-then-act operations are atomic (or use transactions/locks)
- [ ] Duplicate submission prevented (idempotency keys)
- [ ] Inventory/quota checks use database transactions
- [ ] Concurrent modification of same resource handled
- [ ] Double-click/double-submit protection on forms

### 11.2 Data Consistency
- [ ] Foreign key constraints or application-level referential integrity
- [ ] Cascading deletes handled properly
- [ ] Partial failure rollback (if step 3 of 5 fails, undo steps 1-2)
- [ ] Eventual consistency accounted for (read-after-write scenarios)
- [ ] Optimistic locking for concurrent updates (version field)

### 11.3 Data Validation
- [ ] Server-side validation mirrors (and exceeds) client-side validation
- [ ] Required fields enforced server-side
- [ ] Enum fields validated against allowed values
- [ ] Date/time fields validated and normalized
- [ ] Cross-field validation (start date before end date, etc.)

---

## 12. Error Handling & Information Leakage

### 12.1 Error Responses
- [ ] Stack traces never exposed to users in production
- [ ] Database errors never exposed to users
- [ ] Internal file paths never exposed
- [ ] Framework/library versions never exposed
- [ ] Detailed errors only in development mode
- [ ] Custom error pages for 404, 500, etc.

### 12.2 Enumeration Prevention
- [ ] Login: same error for wrong username vs wrong password
- [ ] Registration: same response whether email exists or not
- [ ] Password reset: same response whether email exists or not
- [ ] OTP: same error for invalid OTP vs expired OTP
- [ ] User search: rate-limited and doesn't confirm existence

### 12.3 Debug Information
- [ ] Debug mode disabled in production
- [ ] Debug endpoints removed or protected
- [ ] Source maps not served in production (or protected)
- [ ] Comments with sensitive information removed from production code
- [ ] TODO/FIXME comments with security implications addressed

---

## 13. Database Security

### 13.1 Access Control
- [ ] Database credentials not hardcoded
- [ ] Database user has minimal privileges (not root/admin)
- [ ] Database not accessible from public internet
- [ ] Connection encrypted (TLS)
- [ ] Connection pooling configured properly

### 13.2 Query Safety
- [ ] No raw query construction with string concatenation
- [ ] Parameterized queries / prepared statements used
- [ ] ORM methods used correctly (no raw SQL escapes)
- [ ] Database-specific injection patterns checked (MongoDB `$where`, etc.)
- [ ] Stored procedures audited for injection

### 13.3 Data Protection
- [ ] PII encrypted at rest or in sensitive fields
- [ ] Database backups encrypted
- [ ] Backup access restricted
- [ ] Data retention policy implemented (auto-delete old data)
- [ ] Soft-delete preferred over hard-delete (audit trail)
- [ ] Sensitive data (SSN, CC#) masked in logs and non-essential views

---

## 14. Server-Side Request Forgery (SSRF)

- [ ] User-provided URLs validated against allowlist
- [ ] Internal/private IP ranges blocked (127.0.0.0/8, 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 169.254.0.0/16)
- [ ] Redirect following disabled or limited for server-side requests
- [ ] DNS rebinding prevented (resolve DNS before validation, or pin)
- [ ] URL scheme restricted (only http/https)
- [ ] Cloud metadata endpoints blocked (169.254.169.254)
- [ ] Webhook URLs validated before storing

---

## 15. Dependency & Supply Chain

### 15.1 Package Security
- [ ] `npm audit` / `pnpm audit` / `yarn audit` run and issues addressed
- [ ] No known vulnerable dependencies (check CVE databases)
- [ ] Lock file committed (`package-lock.json`, `pnpm-lock.yaml`)
- [ ] Lock file integrity verified (no tampering)
- [ ] Unused dependencies removed
- [ ] Dependencies from trusted sources only (no typosquatting)

### 15.2 Build Security
- [ ] Build scripts don't execute arbitrary code from environment
- [ ] Post-install scripts audited for malicious behavior
- [ ] CI/CD secrets not logged or exposed
- [ ] Build artifacts scanned for secrets (accidental inclusion)
- [ ] Docker images (if used) based on official, minimal images

---

## 16. Configuration & Infrastructure

### 16.1 HTTP Security Headers
- [ ] `Strict-Transport-Security` (HSTS) with `max-age` and `includeSubDomains`
- [ ] `X-Frame-Options: DENY` (or `SAMEORIGIN` if needed)
- [ ] `X-Content-Type-Options: nosniff`
- [ ] `Content-Security-Policy` configured (restrict script, style, connect sources)
- [ ] `Referrer-Policy: strict-origin-when-cross-origin` (or stricter)
- [ ] `Permissions-Policy` restricting unnecessary browser features
- [ ] `X-Powered-By` header removed
- [ ] `Server` header removed or generic

### 16.2 TLS Configuration
- [ ] TLS 1.2 minimum (TLS 1.3 preferred)
- [ ] HSTS enabled with long max-age
- [ ] Certificate valid and not expiring soon
- [ ] Certificate chain complete
- [ ] No mixed content (HTTP resources on HTTPS pages)

### 16.3 Environment Configuration
- [ ] `NODE_ENV=production` in production
- [ ] Debug mode disabled in production
- [ ] Verbose logging reduced in production
- [ ] Unnecessary ports closed
- [ ] Admin interfaces not publicly accessible (or behind VPN/IP whitelist)

---

## 17. Business Logic Flaws

### 17.1 Workflow Bypass
- [ ] Multi-step processes can't skip steps (e.g., payment before form submission)
- [ ] State machine transitions validated (can't go from "shipped" to "pending")
- [ ] Time-based restrictions enforced server-side (not just UI)
- [ ] Feature flags/toggles enforced server-side
- [ ] Form closed/open status checked at submission time (not just page load)

### 17.2 Abuse Scenarios
- [ ] Self-referral/self-invite prevented
- [ ] Coupon/code reuse limited
- [ ] Free-tier abuse limited (rate limits, quotas)
- [ ] Data scraping prevented (pagination limits, rate limits)
- [ ] Automated form submission prevented (CAPTCHA, rate limits)
- [ ] Account enumeration prevented across all endpoints

### 17.3 Numeric & Calculation Flaws
- [ ] Floating-point precision issues handled (use integers for money)
- [ ] Rounding consistent across all calculations
- [ ] Integer overflow/underflow checked
- [ ] Negative quantity/amount rejected
- [ ] Division by zero handled
- [ ] Percentage calculations bounded (0-100)

### 17.4 Temporal Flaws
- [ ] Time-of-check-to-time-of-use (TOCTOU) prevented
- [ ] Timezone handling consistent (UTC internally, localize for display)
- [ ] Clock skew handled for distributed systems
- [ ] Expiry checks use server time (not client-reported time)
- [ ] Replay attacks prevented (nonce, timestamp validation)

---

## 18. Client-Side Security

### 18.1 JavaScript Security
- [ ] No `eval()` or `new Function()` with user input
- [ ] No `innerHTML` with user input (use `textContent`)
- [ ] No `document.write()` with user input
- [ ] PostMessage origin validated
- [ ] Third-party scripts reviewed and subresource integrity used
- [ ] Sensitive data not stored in localStorage/sessionStorage
- [ ] Console logging of sensitive data removed in production

### 18.2 Browser Security
- [ ] Autocomplete disabled on sensitive fields (passwords, CC numbers)
- [ ] Form action URLs are HTTPS
- [ ] Mixed content prevented
- [ ] Clickjacking prevented (X-Frame-Options + CSP frame-ancestors)
- [ ] Open redirects prevented (validate redirect URLs server-side)

### 18.3 Client-Server Trust
- [ ] All validation duplicated server-side (client validation is UX only)
- [ ] Hidden form fields not trusted
- [ ] Client-side state not trusted (React state, cookies editable in dev tools)
- [ ] API responses don't include data user shouldn't see
- [ ] Client-side routing doesn't expose admin panels without auth

---

## 19. Logging & Monitoring

### 19.1 Security Logging
- [ ] Authentication failures logged (with IP, timestamp, username)
- [ ] Authorization failures logged
- [ ] Input validation failures logged
- [ ] Payment failures/anomalies logged
- [ ] Rate limit triggers logged
- [ ] Admin actions logged (who did what, when)

### 19.2 Log Safety
- [ ] Passwords never logged
- [ ] Auth tokens never logged
- [ ] Credit card numbers never logged
- [ ] PII masked in logs (email: `j***@example.com`)
- [ ] Request/response bodies not logged in full (truncate/filter)
- [ ] Logs not accessible to unauthorized users
- [ ] Log injection prevented (newlines stripped from user input in logs)

### 19.3 Monitoring & Alerting
- [ ] Failed login spike alerts
- [ ] Unusual payment pattern alerts
- [ ] Error rate spike alerts
- [ ] Rate limit exhaustion alerts
- [ ] New admin account creation alerts
- [ ] Configuration change alerts

---

## 20. Email & Notification Security

### 20.1 Email Content
- [ ] User-supplied data HTML-escaped in email templates
- [ ] Email headers sanitized (no injection via newlines)
- [ ] Reply-To not controllable by user
- [ ] Links in emails use HTTPS
- [ ] Sensitive data (passwords, full tokens) not sent in email

### 20.2 Email Delivery
- [ ] SPF, DKIM, DMARC configured for sending domain
- [ ] Email sending rate-limited
- [ ] Bounce handling configured
- [ ] Unsubscribe mechanism for marketing emails (CAN-SPAM compliance)

### 20.3 SMS / Push Notifications
- [ ] SMS content doesn't include full sensitive data
- [ ] Push notification payload encrypted
- [ ] Notification preferences respected
- [ ] Notification sending rate-limited

---

## Appendix A: Quick Grep Commands for Common Issues

Run these against your codebase to find potential issues:

```bash
# Hardcoded secrets
grep -rn "password\s*=\s*[\"']" --include="*.{ts,tsx,js,jsx,py,go,java}" .
grep -rn "secret\s*=\s*[\"']" --include="*.{ts,tsx,js,jsx,py,go,java}" .
grep -rn "api_key\s*=\s*[\"']" --include="*.{ts,tsx,js,jsx,py,go,java}" .
grep -rn "Bearer\s" --include="*.{ts,tsx,js,jsx}" .
grep -rn "PRIVATE.KEY" --include="*.{ts,tsx,js,jsx}" .

# Dangerous functions
grep -rn "eval(" --include="*.{ts,tsx,js,jsx}" .
grep -rn "new Function(" --include="*.{ts,tsx,js,jsx}" .
grep -rn "dangerouslySetInnerHTML" --include="*.{ts,tsx,js,jsx}" .
grep -rn "innerHTML" --include="*.{ts,tsx,js,jsx}" .
grep -rn "document\.write" --include="*.{ts,tsx,js,jsx}" .
grep -rn "exec(" --include="*.{ts,tsx,js,jsx}" .
grep -rn "child_process" --include="*.{ts,tsx,js,jsx}" .

# SQL/NoSQL injection
grep -rn "raw\s*(" --include="*.{ts,tsx,js,jsx}" .
grep -rn "\$where" --include="*.{ts,tsx,js,jsx}" .
grep -rn "\.query\s*(" --include="*.{ts,tsx,js,jsx}" .

# Missing auth checks
grep -rn "export async function" --include="*.ts" app/actions/
grep -rn "export async function POST\|GET\|PUT\|DELETE" --include="*.ts" app/api/

# Unsafe comparisons
grep -rn "=== signature\|== signature\|!== signature\|!= signature" --include="*.{ts,tsx}" .

# Unvalidated redirects
grep -rn "redirect(" --include="*.{ts,tsx,js,jsx}" .
grep -rn "window\.location" --include="*.{ts,tsx,js,jsx}" .

# Missing rate limiting
grep -rn "export async function POST" --include="*.ts" app/api/

# Cookie security
grep -rn "\.set\(.*cookie\|cookieStore\.set" --include="*.{ts,tsx}" .

# Error messages with details
grep -rn "error\.message\|error\.stack\|err\.message" --include="*.{ts,tsx}" .

# Public files
grep -rn "public:\s*true" --include="*.{ts,tsx}" .
```

## Appendix B: Prompt Template for Local LLM Audit

Copy-paste this to your local model along with the codebase:

```
You are a senior application security engineer performing a penetration test 
on a web application. You have full access to the source code.

Your task:
1. Read every file in the codebase systematically
2. Go through the SECURITY.md checklist section by section
3. For each checklist item, find the relevant code and verify compliance
4. For any failure, provide:
   - Exact file path and line number
   - What the vulnerability is
   - A concrete step-by-step attack scenario
   - Severity: CRITICAL / HIGH / MEDIUM / LOW
   - Suggested fix with code

Rules:
- Do NOT report theoretical issues that are mitigated by other controls
- Do NOT report issues in test files
- DO report issues even if they require authenticated access
- DO check every API route, server action, and server component
- DO trace user input from entry point to storage/output
- DO check for missing checks (auth, validation, rate limiting)
- Focus on REAL exploitable bugs, not style issues

Start with the highest-risk areas:
1. Authentication & payment flows
2. File upload handling
3. Server actions (check for missing auth)
4. Input validation at trust boundaries
5. Error handling and information leakage

Report format:
## [SEVERITY] Title
**File:** path/to/file.ts:LINE
**Issue:** What's wrong
**Attack:** Step-by-step exploitation
**Fix:** Code change needed
```

## Appendix C: OWASP Top 10 (2021) Quick Reference

| # | Category | What to Check |
|---|----------|--------------|
| A01 | Broken Access Control | Auth checks on every endpoint, IDOR, privilege escalation |
| A02 | Cryptographic Failures | Secrets exposure, weak hashing, missing encryption |
| A03 | Injection | SQLi, NoSQLi, XSS, command injection, LDAP injection |
| A04 | Insecure Design | Business logic flaws, missing threat modeling |
| A05 | Security Misconfiguration | Default configs, unnecessary features, missing headers |
| A06 | Vulnerable Components | Outdated dependencies, known CVEs |
| A07 | Auth Failures | Weak passwords, missing MFA, session issues |
| A08 | Data Integrity Failures | Missing signature verification, insecure deserialization |
| A09 | Logging Failures | Missing audit logs, sensitive data in logs |
| A10 | SSRF | Server-side requests to user-controlled URLs |
