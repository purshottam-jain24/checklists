> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Universal Deployment & Launch Checklist

## Purpose

This checklist ensures nothing is missed when deploying a web application to production. It covers infrastructure, security, performance, compliance, and post-launch verification. Use it for first launches and subsequent major releases alike.

## How to Use

1. Copy this file or open it in your editor.
2. Work through each section, checking off items as you complete them.
3. Items marked **(Critical)** must be completed before go-live. Others are strongly recommended.
4. Adapt sections to your stack -- skip what does not apply, add what is missing.
5. For automated review, feed the relevant sections to a local LLM with the prompt template in Appendix C.

---

## 1. Pre-Deployment Checks

### Build & Compilation

- [ ] Application builds successfully with no errors **(Critical)**
- [ ] No TypeScript / type-checking errors **(Critical)**
- [ ] No lint errors or warnings treated as errors **(Critical)**
- [ ] Build output size is within acceptable limits
- [ ] Build completes in a reasonable time (no regressions)
- [ ] Source maps generated for production debugging (if applicable)
- [ ] Build artifacts are reproducible (same input produces same output)
- [ ] Dead code elimination is working (tree-shaking)

### Tests

- [ ] All unit tests pass **(Critical)**
- [ ] All integration tests pass **(Critical)**
- [ ] All end-to-end tests pass **(Critical)**
- [ ] Test coverage meets minimum threshold
- [ ] No skipped or pending tests that should be active
- [ ] Tests run against production-like configuration
- [ ] Performance / load tests executed and results acceptable
- [ ] Visual regression tests pass (if applicable)
- [ ] Accessibility tests pass (axe, pa11y, or equivalent)

### Dependencies

- [ ] Lock file (pnpm-lock.yaml, package-lock.json, yarn.lock) is committed **(Critical)**
- [ ] No known critical or high-severity vulnerabilities (`npm audit`, `pnpm audit`) **(Critical)**
- [ ] All dependencies are on stable, non-deprecated versions
- [ ] No unnecessary dev dependencies included in production bundle
- [ ] License audit passed -- no incompatible licenses
- [ ] Private registry credentials configured (if applicable)
- [ ] Peer dependency warnings resolved
- [ ] Lock file has not diverged from manifest (install is clean)

### Code Quality

- [ ] No TODO/FIXME/HACK comments that block release
- [ ] No console.log or debug statements left in production code
- [ ] No hardcoded secrets, tokens, or passwords in source **(Critical)**
- [ ] No hardcoded localhost or development URLs
- [ ] Feature flags for incomplete features are set to off
- [ ] Code has been reviewed and approved
- [ ] All merge conflicts resolved
- [ ] Branch is up to date with main/production branch

### Version & Release

- [ ] Version number bumped appropriately (semver)
- [ ] Changelog updated with release notes
- [ ] Git tag created for the release
- [ ] Release branch or commit identified and documented

---

## 2. Environment Configuration

### Environment Variables

- [ ] All required production environment variables are set **(Critical)**
- [ ] Environment variables documented in .env.example or equivalent **(Critical)**
- [ ] No development/test values leaking into production **(Critical)**
- [ ] NODE_ENV set to "production" **(Critical)**
- [ ] API base URLs point to production endpoints **(Critical)**
- [ ] Database connection strings point to production database **(Critical)**
- [ ] Secret values stored in a vault or secret manager, not plaintext config
- [ ] Environment variable names follow consistent naming convention
- [ ] Sensitive variables are not logged at startup

### Secrets Management

- [ ] All secrets rotated since last deployment (if policy requires)
- [ ] Old secrets revoked after rotation
- [ ] API keys are scoped to minimum required permissions
- [ ] Secrets are not embedded in Docker images or build artifacts **(Critical)**
- [ ] Secret access is audited and logged
- [ ] Emergency secret rotation procedure documented

### Debug & Logging

- [ ] Debug mode is off **(Critical)**
- [ ] Verbose/trace logging disabled for production
- [ ] Log level set to appropriate production level (info or warn)
- [ ] Stack traces not exposed to end users **(Critical)**
- [ ] Sensitive data (passwords, tokens, PII) not written to logs **(Critical)**
- [ ] Structured logging format enabled (JSON)
- [ ] Log rotation configured to prevent disk exhaustion
- [ ] Request ID / correlation ID included in logs

### Runtime Configuration

- [ ] Server timeout values configured appropriately
- [ ] Memory limits set for the application process
- [ ] CPU limits set (containerized deployments)
- [ ] Graceful shutdown handler implemented
- [ ] Health check endpoint responding correctly
- [ ] Readiness probe configured (Kubernetes / container orchestration)
- [ ] Liveness probe configured
- [ ] Auto-scaling rules defined and tested

---

## 3. Database

### Schema & Migrations

- [ ] All migrations run successfully against a production-like database **(Critical)**
- [ ] Migrations are idempotent (safe to run twice)
- [ ] No destructive migrations without explicit approval (DROP TABLE, DROP COLUMN)
- [ ] Migration order is deterministic and correct
- [ ] Rollback migrations exist and have been tested **(Critical)**
- [ ] Schema changes are backward-compatible with the current running version
- [ ] Database schema version is tracked

### Indexes & Performance

- [ ] Required indexes created for all frequent queries **(Critical)**
- [ ] Composite indexes created where needed
- [ ] No missing indexes flagged by query analyzer / slow query log
- [ ] Index creation tested on production-sized data
- [ ] Full-text search indexes built (if applicable)
- [ ] Query execution plans reviewed for critical queries
- [ ] No N+1 query patterns remaining
- [ ] Database query timeouts configured

### Backup & Recovery

- [ ] Full database backup taken immediately before deployment **(Critical)**
- [ ] Backup verified by restoring to a test environment **(Critical)**
- [ ] Point-in-time recovery enabled (WAL archiving, binlog, etc.)
- [ ] Backup retention policy configured
- [ ] Automated backup schedule confirmed active
- [ ] Backup encryption enabled
- [ ] Backup storage in a different region / availability zone

### Connection & Pooling

- [ ] Connection pooling configured (PgBouncer, connection pool size) **(Critical)**
- [ ] Maximum connections appropriate for expected load
- [ ] Connection timeout configured
- [ ] Idle connection timeout configured
- [ ] SSL/TLS enabled for database connections **(Critical)**
- [ ] Database credentials use least-privilege principle
- [ ] Read replicas configured for read-heavy workloads (if applicable)
- [ ] Connection retry logic implemented

### Data Integrity

- [ ] Foreign key constraints in place
- [ ] Unique constraints on fields that require uniqueness
- [ ] NOT NULL constraints on required fields
- [ ] Check constraints for data validation
- [ ] Seed data loaded (if required for fresh deployments)
- [ ] Data sanitization verified -- no test/dummy data in production **(Critical)**

---

## 4. DNS & Domain

### DNS Records

- [ ] A/AAAA records point to correct IP or load balancer **(Critical)**
- [ ] CNAME records configured for subdomains **(Critical)**
- [ ] MX records correct for email delivery
- [ ] TXT records set for domain verification (Google, etc.)
- [ ] CAA record configured to restrict certificate authorities
- [ ] DNS TTL lowered before migration (300s or less)
- [ ] DNS TTL raised after migration confirmed successful
- [ ] DNS propagation verified from multiple locations

### SSL / TLS

- [ ] SSL certificate is valid and not expired **(Critical)**
- [ ] SSL certificate covers all required domains and subdomains **(Critical)**
- [ ] Auto-renewal configured and tested **(Critical)**
- [ ] Certificate chain is complete (intermediate certificates included)
- [ ] TLS 1.2 minimum enforced (TLS 1.0 and 1.1 disabled) **(Critical)**
- [ ] Strong cipher suites configured
- [ ] OCSP stapling enabled
- [ ] SSL Labs score is A or higher
- [ ] HSTS header configured with appropriate max-age
- [ ] HSTS preload submitted (if applicable)

### Redirects

- [ ] HTTP to HTTPS redirect working **(Critical)**
- [ ] www to non-www redirect (or vice versa) working **(Critical)**
- [ ] Old domain to new domain redirect (if migrating)
- [ ] Trailing slash behavior consistent
- [ ] No redirect loops
- [ ] Redirect status codes correct (301 for permanent, 302 for temporary)
- [ ] All internal links use HTTPS

---

## 5. Security

### HTTP Security Headers

- [ ] Strict-Transport-Security (HSTS) configured **(Critical)**
- [ ] Content-Security-Policy (CSP) configured **(Critical)**
- [ ] X-Content-Type-Options: nosniff **(Critical)**
- [ ] X-Frame-Options: DENY or SAMEORIGIN **(Critical)**
- [ ] Referrer-Policy configured
- [ ] Permissions-Policy configured (camera, microphone, geolocation)
- [ ] X-XSS-Protection header set (legacy browser support)
- [ ] Cross-Origin-Opener-Policy configured
- [ ] Cross-Origin-Resource-Policy configured
- [ ] Cross-Origin-Embedder-Policy configured (if needed)
- [ ] Security headers verified with securityheaders.com

### Authentication & Authorization

- [ ] Authentication system tested end-to-end **(Critical)**
- [ ] Password hashing uses bcrypt/scrypt/argon2 **(Critical)**
- [ ] Session management is secure (httpOnly, secure, sameSite cookies) **(Critical)**
- [ ] JWT tokens have appropriate expiration times
- [ ] Refresh token rotation implemented
- [ ] Account lockout after failed login attempts
- [ ] Multi-factor authentication available (if applicable)
- [ ] OAuth redirect URIs restricted to production domains **(Critical)**
- [ ] Admin routes protected and verified **(Critical)**
- [ ] Role-based access control tested
- [ ] Password reset flow is secure (time-limited tokens)
- [ ] Session invalidation on password change

### Input Validation & Injection

- [ ] All user inputs validated on the server side **(Critical)**
- [ ] SQL injection protections in place (parameterized queries) **(Critical)**
- [ ] XSS protections in place (output encoding) **(Critical)**
- [ ] CSRF protections enabled **(Critical)**
- [ ] File upload restrictions enforced (type, size, content validation)
- [ ] Path traversal protections in place
- [ ] Command injection protections in place
- [ ] GraphQL query depth / complexity limits set (if applicable)
- [ ] API request body size limits configured
- [ ] No open redirects

### Secrets & Exposure

- [ ] .env file is in .gitignore **(Critical)**
- [ ] Secrets not present in build output or client bundle **(Critical)**
- [ ] Server-side environment variables not exposed to client **(Critical)**
- [ ] Source maps not publicly accessible (or restricted)
- [ ] Directory listing disabled on web server
- [ ] Default credentials changed or removed
- [ ] Sensitive API endpoints require authentication
- [ ] Error messages do not leak internal details **(Critical)**
- [ ] robots.txt does not expose sensitive paths
- [ ] .git directory not accessible from web

### Network & Infrastructure

- [ ] CORS configured with specific allowed origins (not wildcard) **(Critical)**
- [ ] Rate limiting active on authentication endpoints **(Critical)**
- [ ] Rate limiting active on API endpoints **(Critical)**
- [ ] DDoS protection enabled (Cloudflare, AWS Shield, etc.)
- [ ] Firewall rules configured -- only necessary ports open **(Critical)**
- [ ] SSH access restricted to bastion host or VPN
- [ ] Database not publicly accessible **(Critical)**
- [ ] Internal services not exposed to the internet
- [ ] Network segmentation between application tiers
- [ ] VPC / private networking configured

---

## 6. Performance

### Assets & Bundles

- [ ] JavaScript minified **(Critical)**
- [ ] CSS minified **(Critical)**
- [ ] HTML minified (if applicable)
- [ ] Bundle splitting / code splitting configured
- [ ] Dynamic imports for large non-critical modules
- [ ] No duplicate dependencies in bundle
- [ ] Bundle analyzer reviewed -- no unexpected large modules
- [ ] Total JavaScript bundle size acceptable (< 200KB gzipped target)
- [ ] Critical CSS inlined
- [ ] Unused CSS removed (PurgeCSS or equivalent)

### Compression & Transfer

- [ ] Gzip compression enabled on server **(Critical)**
- [ ] Brotli compression enabled (where supported) **(Critical)**
- [ ] Text-based responses compressed (HTML, CSS, JS, JSON, SVG)
- [ ] Transfer-Encoding: chunked for streaming responses
- [ ] Keep-alive connections enabled
- [ ] HTTP/2 or HTTP/3 enabled

### Caching

- [ ] Cache-Control headers set for static assets **(Critical)**
- [ ] Long cache TTL with content-hashed filenames for static assets
- [ ] No caching on HTML pages (or short TTL)
- [ ] ETag headers configured
- [ ] CDN configured for static assets **(Critical)**
- [ ] CDN cache invalidation tested
- [ ] Service worker cache strategy appropriate (if using PWA)
- [ ] API response caching configured where appropriate
- [ ] Redis / Memcached configured for application-level caching (if applicable)
- [ ] Browser caching verified with DevTools

### Images & Media

- [ ] Images compressed and optimized **(Critical)**
- [ ] Next-gen formats used (WebP, AVIF) with fallbacks
- [ ] Responsive images with srcset and sizes attributes
- [ ] Lazy loading for below-the-fold images **(Critical)**
- [ ] Image dimensions specified to prevent layout shift
- [ ] SVGs optimized (SVGO)
- [ ] Video assets compressed and use appropriate codecs
- [ ] Favicon and touch icons generated for all sizes
- [ ] Open Graph images created for social sharing

### Loading Performance

- [ ] Largest Contentful Paint (LCP) under 2.5 seconds **(Critical)**
- [ ] First Input Delay (FID) / Interaction to Next Paint (INP) under 200ms
- [ ] Cumulative Layout Shift (CLS) under 0.1
- [ ] Time to First Byte (TTFB) under 600ms
- [ ] Fonts preloaded or use font-display: swap
- [ ] Critical resources preloaded
- [ ] Third-party scripts loaded async or deferred
- [ ] No render-blocking resources
- [ ] Lighthouse performance score above 90
- [ ] PageSpeed Insights score acceptable for mobile and desktop

### Server Performance

- [ ] Response times under target SLA for key endpoints
- [ ] Database queries optimized (no slow queries above threshold)
- [ ] API pagination implemented for list endpoints
- [ ] Connection pooling tuned for expected concurrency
- [ ] Memory usage profiled under load
- [ ] No memory leaks detected in load testing
- [ ] CPU usage acceptable under expected load
- [ ] Auto-scaling tested and triggers confirmed

---

## 7. Monitoring & Alerting

### Error Tracking

- [ ] Error tracking service configured (Sentry, Bugsnag, etc.) **(Critical)**
- [ ] Source maps uploaded to error tracker for readable stack traces
- [ ] Error grouping and deduplication working
- [ ] Error alerts configured for new and regression errors **(Critical)**
- [ ] Sensitive data scrubbed from error reports (PII, tokens)
- [ ] Release tracking configured in error tracker
- [ ] Client-side error tracking active
- [ ] Server-side error tracking active
- [ ] Unhandled promise rejection tracking enabled
- [ ] Error rate baseline established

### Uptime & Health

- [ ] Uptime monitoring active from external locations **(Critical)**
- [ ] Health check endpoint monitored **(Critical)**
- [ ] SSL certificate expiry monitored
- [ ] Domain expiry monitored
- [ ] Uptime SLA target defined
- [ ] Status page configured and accessible to users
- [ ] Incident response contacts configured
- [ ] Escalation policy defined

### Logging & Observability

- [ ] Centralized log aggregation working (ELK, Datadog, CloudWatch, etc.) **(Critical)**
- [ ] Application logs flowing to aggregation
- [ ] Web server / load balancer access logs captured
- [ ] Error logs captured and searchable
- [ ] Log retention policy configured
- [ ] Distributed tracing configured (if microservices)
- [ ] Request tracing with correlation IDs
- [ ] Dashboards created for key metrics

### Alerts

- [ ] Alert on error rate spike **(Critical)**
- [ ] Alert on high response time **(Critical)**
- [ ] Alert on server/container down **(Critical)**
- [ ] Alert on high CPU / memory usage
- [ ] Alert on disk space running low
- [ ] Alert on SSL certificate approaching expiry
- [ ] Alert on database connection pool exhaustion
- [ ] Alert on failed background jobs
- [ ] Alert on deployment failure
- [ ] Alert notification channels configured (Slack, email, PagerDuty)
- [ ] Alert thresholds tuned to avoid alert fatigue

### Performance Monitoring

- [ ] Application Performance Monitoring (APM) configured
- [ ] Real User Monitoring (RUM) configured
- [ ] Synthetic monitoring for critical user flows
- [ ] Database query performance tracked
- [ ] API endpoint response times tracked
- [ ] Core Web Vitals tracked in production
- [ ] Performance budgets configured and enforced
- [ ] Performance regression alerts active

---

## 8. Backup & Recovery

### Database Backups

- [ ] Automated daily backups configured **(Critical)**
- [ ] Backup schedule appropriate for data change rate
- [ ] Point-in-time recovery enabled **(Critical)**
- [ ] Backups stored in a different region or provider
- [ ] Backup encryption enabled at rest and in transit
- [ ] Backup retention meets compliance requirements
- [ ] Backup size monitored (unexpected changes flag issues)

### Backup Verification

- [ ] Backup restoration tested successfully **(Critical)**
- [ ] Restoration time documented (RTO)
- [ ] Data integrity verified after restoration
- [ ] Restoration runbook documented
- [ ] Restoration tested on a regular schedule
- [ ] Partial restoration tested (single table/collection)

### Application State

- [ ] Uploaded files / user content backed up
- [ ] Configuration backed up
- [ ] Secrets / certificates backed up securely
- [ ] Infrastructure-as-code committed (Terraform, Pulumi, CloudFormation)
- [ ] Container images stored in a registry with retention policy

### Disaster Recovery

- [ ] Recovery Point Objective (RPO) defined and met
- [ ] Recovery Time Objective (RTO) defined and met
- [ ] Disaster recovery plan documented
- [ ] DR plan tested within the last 12 months
- [ ] Multi-region failover configured (if required)
- [ ] Data replication lag monitored (if using replicas)
- [ ] Communication plan for major outages documented

---

## 9. Email & Notifications

### Email Deliverability

- [ ] SPF record configured **(Critical)**
- [ ] DKIM record configured **(Critical)**
- [ ] DMARC record configured **(Critical)**
- [ ] Email sending domain verified with provider
- [ ] From address uses a real, monitored mailbox or alias
- [ ] Reply-to address configured correctly
- [ ] Bounce and complaint handling configured
- [ ] Email sending IP reputation checked

### Email Content

- [ ] Transactional emails tested (welcome, password reset, receipts) **(Critical)**
- [ ] Email templates render correctly across major clients (Gmail, Outlook, Apple Mail)
- [ ] Plain text version included alongside HTML
- [ ] Links in emails point to production URLs **(Critical)**
- [ ] Images in emails hosted on production CDN
- [ ] Unsubscribe link present and functional (CAN-SPAM compliance) **(Critical)**
- [ ] Email footer includes physical address (CAN-SPAM compliance)
- [ ] No test/dummy email content remaining

### Notifications

- [ ] Push notification service configured (if applicable)
- [ ] Push notification permission prompt timing appropriate
- [ ] SMS notifications tested (if applicable)
- [ ] In-app notifications working
- [ ] Notification preferences respected
- [ ] Rate limiting on notifications to prevent spam
- [ ] Notification templates reviewed for grammar and branding

---

## 10. Legal & Compliance

### Privacy

- [ ] Privacy policy published and accessible **(Critical)**
- [ ] Privacy policy covers all data collection and usage
- [ ] Cookie consent banner implemented **(Critical)**
- [ ] Cookie consent respects user choice (no tracking before consent)
- [ ] Cookie policy lists all cookies and their purposes
- [ ] Data processing agreements in place with third-party processors
- [ ] Data retention policy defined and implemented
- [ ] User data export functionality working (GDPR right to portability)
- [ ] User data deletion functionality working (GDPR right to erasure) **(Critical)**
- [ ] Data processing inventory maintained

### Terms & Legal

- [ ] Terms of service published and accessible **(Critical)**
- [ ] Terms accepted by users before account creation
- [ ] Refund / cancellation policy published (if applicable)
- [ ] Intellectual property notices present
- [ ] Open source license compliance verified
- [ ] Third-party attribution listed where required

### Accessibility

- [ ] Accessibility statement published
- [ ] WCAG 2.1 AA compliance verified (minimum)
- [ ] Keyboard navigation works for all interactive elements
- [ ] Screen reader testing completed
- [ ] Color contrast ratios meet minimum requirements
- [ ] Alt text present on all meaningful images
- [ ] Form labels and error messages accessible
- [ ] Focus management correct for modals and dynamic content
- [ ] Skip navigation link present
- [ ] Automated accessibility scan passes (axe, WAVE)

### Regulatory

- [ ] GDPR compliance verified (if serving EU users) **(Critical)**
- [ ] CCPA compliance verified (if serving California users)
- [ ] PCI DSS compliance verified (if handling payment cards) **(Critical)**
- [ ] HIPAA compliance verified (if handling health data)
- [ ] SOC 2 controls in place (if applicable)
- [ ] Age verification implemented (if required by content)
- [ ] Export control compliance (if applicable)
- [ ] Industry-specific regulations addressed

---

## 11. Third-Party Services

### API Keys & Credentials

- [ ] All API keys are production keys, not test/sandbox **(Critical)**
- [ ] Test/sandbox keys removed from production configuration **(Critical)**
- [ ] API keys have minimum required permissions
- [ ] API key expiration dates tracked
- [ ] Fallback behavior defined for third-party outages

### Payment Processing

- [ ] Payment gateway using production credentials **(Critical)**
- [ ] Sandbox/test mode disabled **(Critical)**
- [ ] Payment flow tested end-to-end with real small transaction **(Critical)**
- [ ] Refund flow tested
- [ ] Webhook endpoints configured for production URL **(Critical)**
- [ ] Webhook signature verification enabled **(Critical)**
- [ ] Payment receipt / confirmation emails working
- [ ] Tax calculation configured correctly
- [ ] Currency handling correct
- [ ] Failed payment retry logic implemented
- [ ] PCI compliance requirements met

### Analytics & Tracking

- [ ] Analytics tracking code installed (Google Analytics, Plausible, etc.)
- [ ] Analytics property is the production property (not test)
- [ ] Conversion tracking configured
- [ ] Event tracking for key user actions
- [ ] Analytics data verified as flowing correctly
- [ ] Tracking respects cookie consent / Do Not Track

### External Integrations

- [ ] Webhook URLs updated to production endpoints **(Critical)**
- [ ] Webhook retry logic configured
- [ ] Third-party rate limits reviewed and adequate
- [ ] OAuth callback URLs updated to production **(Critical)**
- [ ] CDN provider configured for production
- [ ] Map API keys restricted to production domains
- [ ] Social login credentials point to production apps
- [ ] CRM / marketing tool integrations verified
- [ ] Search service (Algolia, Elasticsearch) using production index

---

## 12. Post-Deployment Verification

### Smoke Tests

- [ ] Application loads successfully **(Critical)**
- [ ] Home page renders correctly **(Critical)**
- [ ] Static assets loading (CSS, JS, images) **(Critical)**
- [ ] No console errors in browser **(Critical)**
- [ ] No 404 errors on critical resources
- [ ] API health check returns success **(Critical)**
- [ ] Favicon and metadata correct
- [ ] Robots.txt accessible and correct
- [ ] Sitemap.xml accessible and correct

### Critical User Flows

- [ ] User registration working **(Critical)**
- [ ] User login working **(Critical)**
- [ ] Password reset working **(Critical)**
- [ ] User profile update working
- [ ] Main application workflow working **(Critical)**
- [ ] Payment / checkout flow working **(Critical)**
- [ ] Form submissions working **(Critical)**
- [ ] File upload working (if applicable)
- [ ] Search functionality working
- [ ] Email notifications sending correctly
- [ ] Logout working correctly

### Cross-Browser & Device

- [ ] Chrome (latest) tested
- [ ] Firefox (latest) tested
- [ ] Safari (latest) tested
- [ ] Edge (latest) tested
- [ ] Mobile Safari (iOS) tested
- [ ] Mobile Chrome (Android) tested
- [ ] Responsive layout verified on mobile, tablet, and desktop
- [ ] Touch interactions working on mobile devices

### Monitoring Verification

- [ ] Error tracker receiving events (trigger a test error)
- [ ] Logs appearing in aggregation service
- [ ] Uptime monitor confirming site is up
- [ ] Performance metrics being collected
- [ ] Alerts firing correctly (test an alert)
- [ ] Performance baseline captured for comparison

---

## 13. Rollback Plan

### Preparation

- [ ] Previous stable version identified and documented **(Critical)**
- [ ] Rollback procedure documented step-by-step **(Critical)**
- [ ] Rollback procedure tested in staging **(Critical)**
- [ ] Rollback decision criteria defined (what triggers a rollback)
- [ ] Rollback owner / decision maker identified
- [ ] Time estimate for rollback documented

### Database Rollback

- [ ] Database migration rollback scripts tested **(Critical)**
- [ ] Data compatibility between old and new schema verified
- [ ] If migration is irreversible, fallback strategy documented **(Critical)**
- [ ] Database backup taken immediately before deployment **(Critical)**
- [ ] Point-in-time recovery tested for the deployment window

### Gradual Rollout

- [ ] Feature flags configured for gradual enable/disable
- [ ] Canary deployment configured (small percentage of traffic first)
- [ ] Blue-green deployment ready (if applicable)
- [ ] Traffic splitting / percentage rollout configured
- [ ] Rollout metrics defined (error rate, latency, conversion)
- [ ] Automatic rollback triggers configured (if supported)

### Post-Rollback

- [ ] Rollback verification steps documented
- [ ] Communication plan for rollback scenario
- [ ] Root cause analysis process defined
- [ ] Rollback retrospective scheduled

---

## 14. Communication

### Internal

- [ ] Stakeholders notified of deployment schedule **(Critical)**
- [ ] Development team aware and available during deployment
- [ ] On-call engineer assigned for deployment window **(Critical)**
- [ ] Deployment window communicated (start time, expected duration)
- [ ] War room / communication channel established for deployment
- [ ] Go/no-go decision made and documented

### Documentation

- [ ] Changelog updated with all changes in this release **(Critical)**
- [ ] API documentation updated (if API changes)
- [ ] Internal runbook updated
- [ ] Architecture diagrams updated (if infrastructure changes)
- [ ] Knowledge base / wiki updated
- [ ] Migration guide written (if breaking changes)

### External

- [ ] Status page updated if maintenance window needed
- [ ] Users notified of downtime (if applicable)
- [ ] Support team briefed on changes and known issues **(Critical)**
- [ ] Marketing team aware of new features (if applicable)
- [ ] Customer-facing release notes prepared
- [ ] Social media announcement prepared (if applicable)

---

## Appendix A: Deployment Day Runbook Template

Use this template to plan the actual deployment execution.

```
=== DEPLOYMENT RUNBOOK ===

Release:        [version / release name]
Date:           [YYYY-MM-DD]
Time Window:    [HH:MM - HH:MM timezone]
Deploy Lead:    [name]
On-Call:        [name + contact]
Comms Channel:  [Slack channel / Teams channel / phone bridge]

--- PRE-DEPLOYMENT (T-60 minutes) ---

- [ ] Notify team that deployment is starting
- [ ] Verify staging deployment is green
- [ ] Verify all CI/CD checks pass on the release commit
- [ ] Confirm on-call engineer is available
- [ ] Confirm rollback procedure is understood by all participants
- [ ] Take database backup
- [ ] Verify backup completed successfully
- [ ] Record current application version: _______________
- [ ] Record current database migration version: _______________
- [ ] Check current error rate baseline: _______________
- [ ] Check current response time baseline: _______________
- [ ] Lower DNS TTL (if DNS changes planned)

--- DEPLOYMENT (T-0) ---

- [ ] Begin deployment at: _______________
- [ ] Run database migrations
- [ ] Confirm migrations completed successfully
- [ ] Deploy application code
- [ ] Confirm deployment completed successfully
- [ ] Verify health check endpoint is green
- [ ] Verify application version matches expected release
- [ ] Run smoke tests
- [ ] Verify critical user flows

--- POST-DEPLOYMENT (T+15 minutes) ---

- [ ] Monitor error rate -- compare to baseline
- [ ] Monitor response times -- compare to baseline
- [ ] Monitor CPU and memory usage
- [ ] Check logs for unexpected errors or warnings
- [ ] Verify email delivery is working
- [ ] Verify payment processing is working
- [ ] Verify third-party integrations are working
- [ ] Confirm no increase in customer support tickets

--- GO / NO-GO DECISION (T+30 minutes) ---

- [ ] Error rate acceptable:    YES / NO
- [ ] Response times acceptable: YES / NO
- [ ] Critical flows working:    YES / NO
- [ ] No blocking issues found:  YES / NO

Decision: GO / ROLLBACK
Decided by: _______________
Time: _______________

--- IF ROLLBACK ---

- [ ] Announce rollback decision in comms channel
- [ ] Begin rollback at: _______________
- [ ] Rollback application to previous version
- [ ] Rollback database migrations (if applicable)
- [ ] Verify previous version is running
- [ ] Run smoke tests against previous version
- [ ] Confirm error rate returned to baseline
- [ ] Announce rollback complete
- [ ] Schedule post-mortem

--- WRAP-UP ---

- [ ] Raise DNS TTL back to normal (if lowered)
- [ ] Update status page
- [ ] Notify stakeholders of deployment result
- [ ] Update changelog / release notes
- [ ] Close deployment communication channel
- [ ] Schedule retrospective (if issues occurred)

Deployment completed at: _______________
Final status: SUCCESS / ROLLED BACK
Notes: _______________________________________________
```

---

## Appendix B: Post-Launch Monitoring Checklist

### First 24 Hours

- [ ] Error rate monitored every 30 minutes for the first 4 hours
- [ ] Response time monitored every 30 minutes for the first 4 hours
- [ ] CPU and memory usage reviewed every hour
- [ ] Logs reviewed for unexpected errors or warnings every hour
- [ ] User sign-up flow verified at 1 hour, 4 hours, 12 hours, 24 hours
- [ ] Payment flow verified at 1 hour, 4 hours, 12 hours, 24 hours
- [ ] Email delivery verified at 1 hour, 4 hours, 12 hours, 24 hours
- [ ] Third-party integration health checked at 4 hours, 12 hours, 24 hours
- [ ] Database performance reviewed (slow queries, connection count)
- [ ] Disk usage checked (log growth, temp files, uploads)
- [ ] SSL certificate status verified
- [ ] CDN cache hit ratio reviewed
- [ ] No new critical/high-severity errors in error tracker
- [ ] Customer support queue reviewed for deployment-related issues
- [ ] Uptime monitoring confirms 100% uptime since deployment
- [ ] Backup job completed successfully overnight

### First Week

- [ ] Daily error rate trend reviewed
- [ ] Daily response time trend reviewed
- [ ] Daily active user count compared to pre-deployment baseline
- [ ] Conversion rate compared to pre-deployment baseline
- [ ] Bounce rate compared to pre-deployment baseline
- [ ] Performance metrics compared to pre-deployment baseline
- [ ] Database growth rate normal
- [ ] Disk usage growth rate normal
- [ ] Background job success rate normal
- [ ] No memory leaks detected (steady memory usage over time)
- [ ] Third-party API usage within rate limits
- [ ] Email deliverability rate normal
- [ ] Search engine crawl rate normal (no spike in errors)
- [ ] User feedback reviewed and categorized
- [ ] Any hotfixes deployed and verified
- [ ] Post-launch retrospective completed
- [ ] Documentation updated with any lessons learned
- [ ] Monitoring thresholds adjusted based on new baseline

---

## Appendix C: Prompt Template for Local LLM Deployment Review

Use the following prompt to have a local LLM review your deployment readiness. Replace the placeholders with your actual configuration.

```
You are a senior DevOps engineer reviewing a web application deployment.
Review the following deployment configuration and identify any risks,
missing steps, or recommendations.

## Application Details

- Framework: [e.g., Next.js 14, Django 5, Rails 7]
- Language: [e.g., TypeScript, Python, Ruby]
- Database: [e.g., PostgreSQL 16, MongoDB 7]
- Hosting: [e.g., Vercel, AWS, GCP, self-hosted]
- CI/CD: [e.g., GitHub Actions, GitLab CI, Jenkins]

## Environment Variables

[Paste your .env.example or list of required env vars -- never paste actual secrets]

## Recent Changes

[Paste the output of: git log --oneline -20]

## Current Configuration

### Security Headers
[Paste your security header config or middleware]

### Database Migrations
[List pending migrations or paste migration status]

### Build Output
[Paste the build output summary -- file sizes, warnings]

### Test Results
[Paste test run summary -- pass/fail counts]

### Dependency Audit
[Paste output of: npm audit / pnpm audit]

## Questions

1. Are there any security risks in this configuration?
2. Are there any missing environment variables or misconfigurations?
3. Is the database migration strategy safe for zero-downtime deployment?
4. Are there any performance concerns based on the build output?
5. What monitoring should be set up before going live?
6. What is the recommended rollback strategy?
7. Are there any compliance considerations I may have missed?
8. Rate the overall deployment readiness on a scale of 1-10 and explain.

Provide specific, actionable recommendations. Flag any critical blockers
that must be resolved before deployment.
```

---

*Last updated: 2026-04-08*
