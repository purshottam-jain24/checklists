> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Universal Incident Response Playbook

## Purpose

This playbook provides a structured, repeatable process for responding to production incidents. Use it whenever something breaks, degrades, or behaves unexpectedly in production. It is designed to be universal -- any developer, on-call engineer, or team lead can follow it regardless of the specific technology stack.

**When to use this playbook:**
- A monitoring alert fires for a production system
- Users report errors, downtime, or degraded performance
- You discover an anomaly in logs, metrics, or dashboards
- A deployment causes unexpected behavior
- An external dependency fails or degrades
- Security events or suspected breaches occur

---

## 1. Detection & Triage

### How was the incident detected?

- [ ] Automated monitoring alert (specify system: __________)
- [ ] User report (support ticket, email, social media)
- [ ] Internal team member noticed the issue
- [ ] Synthetic monitoring / health check failure
- [ ] Third-party status page notification
- [ ] Log anomaly detection
- [ ] Scheduled audit or review
- [ ] Customer-facing error rate spike

### Severity Classification

- [ ] Determine severity level (see Appendix A for definitions)
- [ ] P0 -- Complete outage, all users affected, data loss risk
- [ ] P1 -- Major feature broken, large subset of users affected
- [ ] P2 -- Minor feature broken, small subset of users affected
- [ ] P3 -- Cosmetic issue, workaround available, minimal impact
- [ ] Document the severity level in the incident record
- [ ] Re-evaluate severity as new information emerges

### Notification

- [ ] Identify the incident commander (IC)
- [ ] Create a dedicated incident channel (Slack, Teams, etc.)
- [ ] Notify the on-call engineer if not already involved
- [ ] Notify the engineering manager for P0/P1
- [ ] Notify the VP/Director of Engineering for P0
- [ ] Notify customer support / success team for P0/P1
- [ ] Notify executive leadership for P0
- [ ] Add relevant subject-matter experts to the incident channel
- [ ] Post initial incident summary in the channel
- [ ] Start an incident document / timeline log

---

## 2. Initial Assessment

### What is broken?

- [ ] Identify the affected service(s) or component(s)
- [ ] Identify the affected endpoint(s) or page(s)
- [ ] Determine if the issue is full outage or partial degradation
- [ ] Confirm the issue is reproducible
- [ ] Determine the specific error messages or symptoms
- [ ] Check if the issue is environment-specific (region, cluster, etc.)

### Who is affected?

- [ ] All users or a subset (by region, plan, feature flag, etc.)
- [ ] Internal users only or external customers
- [ ] Estimate the number of affected users
- [ ] Identify any VIP or high-value customers affected
- [ ] Determine if there is revenue impact
- [ ] Determine if there is data integrity impact

### Timeline

- [ ] When did the issue start (check metrics, logs, alerts)?
- [ ] When was the issue first reported?
- [ ] How long has it been ongoing?
- [ ] Is the issue intermittent or constant?
- [ ] Is the issue getting worse, stable, or improving?

### Recent Changes

- [ ] Check recent deployments (last 24-72 hours)
- [ ] Check recent configuration changes
- [ ] Check recent infrastructure changes
- [ ] Check recent database migrations
- [ ] Check recent feature flag changes
- [ ] Check recent dependency updates
- [ ] Check recent DNS or networking changes
- [ ] Check if any scheduled maintenance is in progress

### Blast Radius Estimation

- [ ] List all downstream services that depend on the affected system
- [ ] Check if downstream services are also showing errors
- [ ] Determine if the issue can cascade further
- [ ] Identify any data pipelines that may be affected
- [ ] Check if background jobs or cron tasks are impacted

---

## 3. Immediate Actions

### Deployment-Related Issues

- [ ] Identify the suspect deployment / commit
- [ ] Roll back to the last known good version
- [ ] Verify the rollback resolved the issue
- [ ] If rollback is not possible, document why
- [ ] Disable the problematic feature via feature flag if available
- [ ] Notify the team that deployed the change

### Load-Related Issues

- [ ] Check current request rate vs. baseline
- [ ] Scale up application instances / pods
- [ ] Scale up database read replicas if applicable
- [ ] Enable or adjust auto-scaling policies
- [ ] Check for traffic anomalies (bot traffic, DDoS)
- [ ] Enable rate limiting if not already active
- [ ] Consider activating CDN or caching layers

### Feature-Related Issues

- [ ] Identify the specific feature causing the issue
- [ ] Disable the feature via feature flag
- [ ] Redirect users to a fallback or alternative workflow
- [ ] Add a user-facing banner explaining the issue
- [ ] Log all affected requests for later recovery

### Maintenance Mode

- [ ] Determine if maintenance mode is necessary
- [ ] Enable maintenance mode / static error page
- [ ] Verify the maintenance page is being served correctly
- [ ] Ensure health check endpoints still respond (for monitoring)
- [ ] Schedule a time to disable maintenance mode

### User Communication

- [ ] Draft a brief user-facing status message
- [ ] Update the public status page
- [ ] Post to relevant social media channels if needed
- [ ] Prepare a support macro / canned response for incoming tickets
- [ ] Notify account managers for enterprise customers

---

## 4. Debugging Playbook

### Error Logs

- [ ] Check application error logs (last 1 hour, then expand)
- [ ] Search for new or unusual error patterns
- [ ] Check for stack traces related to the symptoms
- [ ] Check for error rate increases in log aggregation
- [ ] Check for warnings that preceded the errors
- [ ] Filter logs by affected endpoint or service
- [ ] Check for authentication or authorization errors
- [ ] Check for timeout errors
- [ ] Check for connection refused or reset errors

### Monitoring Dashboards

- [ ] Check application APM (response times, throughput, error rates)
- [ ] Check infrastructure metrics (CPU, memory, disk, network)
- [ ] Check database metrics (connections, query time, replication lag)
- [ ] Check queue / message broker metrics (depth, consumer lag)
- [ ] Check cache hit rates and eviction rates
- [ ] Check load balancer metrics (active connections, 5xx count)
- [ ] Compare current metrics to the same time last week
- [ ] Look for correlations in metric changes across services

### Recent Deployments

- [ ] List all deployments in the last 72 hours
- [ ] Compare deployment timestamps to incident start time
- [ ] Review the diff of the most recent deployment
- [ ] Check CI/CD pipeline for failed or partial deployments
- [ ] Check if all instances are running the same version
- [ ] Verify environment variables and secrets are correct

### Dependency Status

- [ ] Check the status page of each external dependency
- [ ] Check internal service health endpoints
- [ ] Run connectivity tests to external APIs
- [ ] Verify API keys and tokens have not expired
- [ ] Check for rate limiting by external services
- [ ] Verify SSL certificates for outbound connections are valid

### Database Health

- [ ] Check active connection count vs. pool limit
- [ ] Check for long-running queries
- [ ] Check for lock contention or deadlocks
- [ ] Check replication lag (if using replicas)
- [ ] Check disk space on database servers
- [ ] Check for recent schema changes or migrations
- [ ] Check query plan changes (index usage, full table scans)
- [ ] Check for connection pool exhaustion
- [ ] Verify database credentials are valid

### External Service Status

- [ ] Check cloud provider status (AWS, GCP, Azure, etc.)
- [ ] Check CDN provider status
- [ ] Check DNS provider status
- [ ] Check email / SMS provider status
- [ ] Check payment processor status
- [ ] Check third-party API statuses
- [ ] Check monitoring / alerting service status

---

## 5. Common Scenarios

### App is Down (500 Errors)

- [ ] Check if the application process is running
- [ ] Check application logs for crash or OOM errors
- [ ] Check if the application can connect to the database
- [ ] Check if the application can connect to required services
- [ ] Check if the load balancer health checks are passing
- [ ] Check if recent deployments introduced breaking changes
- [ ] Check if environment variables or secrets are missing
- [ ] Restart the application if no other cause is found
- [ ] Check container orchestration logs (Kubernetes events, ECS, etc.)

### App is Slow (High Latency)

- [ ] Check CPU and memory utilization of application servers
- [ ] Check for slow database queries (query logs, slow query log)
- [ ] Check for N+1 query patterns
- [ ] Check external API response times
- [ ] Check cache hit/miss ratios
- [ ] Check for garbage collection pauses
- [ ] Check network latency between services
- [ ] Check for thread pool or connection pool saturation
- [ ] Profile the application if possible
- [ ] Check if a specific endpoint is causing the slowness

### Database Issues

- [ ] Check connection pool usage and limits
- [ ] Check for deadlocks (database logs, lock tables)
- [ ] Check for long-running transactions
- [ ] Check replication status and lag
- [ ] Check disk I/O performance
- [ ] Check table sizes and bloat
- [ ] Run EXPLAIN on slow queries
- [ ] Check for missing indexes
- [ ] Check if autovacuum is running (PostgreSQL)
- [ ] Check binary log / WAL disk usage

### External Service Failure

- [ ] Confirm the external service is down (status page, manual test)
- [ ] Activate circuit breaker if available
- [ ] Switch to fallback / backup provider if available
- [ ] Queue requests for retry when service recovers
- [ ] Return graceful degradation to users
- [ ] Monitor external service status page for updates
- [ ] Contact external service support if prolonged

### DNS Issues

- [ ] Check DNS resolution from multiple locations
- [ ] Check DNS TTL values
- [ ] Verify DNS records are correct (A, CNAME, MX, etc.)
- [ ] Check for recent DNS changes
- [ ] Check DNS provider status
- [ ] Flush DNS caches if stale records are suspected
- [ ] Check for DNSSEC validation failures
- [ ] Try resolving via alternative DNS servers (8.8.8.8, 1.1.1.1)

### SSL Certificate Expired

- [ ] Check certificate expiration date
- [ ] Renew the certificate immediately
- [ ] Deploy the renewed certificate to all endpoints
- [ ] Verify the certificate chain is complete
- [ ] Verify the certificate matches the domain
- [ ] Check all subdomains for certificate coverage
- [ ] Set up automated renewal and monitoring for the future
- [ ] Clear any HSTS or certificate pinning caches if needed

### Disk Full

- [ ] Check disk usage on all servers and volumes
- [ ] Identify the largest files or directories consuming space
- [ ] Clear application log files (rotate, compress, archive)
- [ ] Clear temporary files and caches
- [ ] Remove old deployment artifacts
- [ ] Check for runaway log output
- [ ] Expand disk volume if possible
- [ ] Set up disk usage alerts for the future

### Memory Leak

- [ ] Check memory usage trends over time (hours, days)
- [ ] Check for OOM (Out of Memory) kills in system logs
- [ ] Identify the process consuming the most memory
- [ ] Take a heap dump if possible
- [ ] Restart the affected process as a temporary fix
- [ ] Check for recent code changes that may have introduced the leak
- [ ] Check for unclosed connections, streams, or file handles
- [ ] Review caching logic for unbounded growth
- [ ] Schedule a rolling restart as a stopgap

### DDoS / Abnormal Traffic

- [ ] Check traffic patterns for anomalies (source IPs, request patterns)
- [ ] Enable WAF (Web Application Firewall) rules
- [ ] Activate DDoS protection (Cloudflare, AWS Shield, etc.)
- [ ] Block offending IP ranges
- [ ] Enable aggressive rate limiting
- [ ] Scale infrastructure to absorb traffic if needed
- [ ] Contact your hosting / cloud provider for assistance
- [ ] Preserve access logs for forensic analysis

---

## 6. Communication

### Internal Status Updates

- [ ] Post an initial summary within 15 minutes of detection
- [ ] Include: what is broken, severity, who is affected, current status
- [ ] Update the incident channel every 30 minutes at minimum
- [ ] Include: what has been tried, current hypothesis, next steps
- [ ] Tag relevant stakeholders in updates
- [ ] Keep a running timeline of all actions taken
- [ ] Announce when the issue is mitigated
- [ ] Announce when the issue is fully resolved
- [ ] Share the postmortem link when available

### External Status Page

- [ ] Create an incident on the status page
- [ ] Set the correct severity and affected components
- [ ] Post initial description in plain language
- [ ] Update the status page with each significant development
- [ ] Change status to "monitoring" when fix is deployed
- [ ] Change status to "resolved" when confirmed fixed
- [ ] Include a brief root cause summary in the resolution note

### Customer Communication

- [ ] Draft customer notification using templates (see Appendix C)
- [ ] Have the notification reviewed before sending
- [ ] Send notification through appropriate channel (email, in-app, etc.)
- [ ] Provide an estimated time to resolution if possible
- [ ] Send a follow-up when the issue is resolved
- [ ] Offer remediation (credit, extension, etc.) if SLA was violated
- [ ] Update knowledge base / FAQ if the issue may recur

### Stakeholder Notification

- [ ] Notify product management of customer impact
- [ ] Notify sales team if enterprise customers are affected
- [ ] Notify legal / compliance if data is affected
- [ ] Notify finance if revenue impact is significant
- [ ] Notify executive team for P0/P1 incidents
- [ ] Provide a written summary for leadership within 24 hours

---

## 7. Resolution

### Identify Root Cause

- [ ] Correlate all evidence (logs, metrics, changes, timeline)
- [ ] Distinguish root cause from symptoms and contributing factors
- [ ] Document the root cause clearly
- [ ] Identify any contributing factors
- [ ] Confirm the root cause explains all observed symptoms

### Implement Fix

- [ ] Develop the fix with appropriate code review
- [ ] Write or update tests to cover the failure scenario
- [ ] Verify the fix addresses the root cause, not just symptoms
- [ ] Get the fix reviewed by a second engineer
- [ ] Document any temporary workarounds that are in place

### Verify in Staging

- [ ] Deploy the fix to staging / pre-production
- [ ] Reproduce the original failure scenario
- [ ] Confirm the fix resolves the issue in staging
- [ ] Run the full test suite against staging
- [ ] Check for regressions in related functionality
- [ ] Load test the fix if the issue was load-related

### Deploy to Production

- [ ] Deploy the fix to production (canary / rolling if possible)
- [ ] Monitor error rates during and after deployment
- [ ] Monitor latency and throughput during and after deployment
- [ ] Check that the specific failure scenario is resolved
- [ ] Verify no new errors are introduced

### Post-Deployment Monitoring

- [ ] Monitor the system for at least 1 hour after the fix
- [ ] Compare metrics to pre-incident baseline
- [ ] Confirm no recurrence of the issue
- [ ] Verify downstream services are healthy
- [ ] Remove any temporary workarounds or maintenance mode
- [ ] Re-enable any disabled features
- [ ] Confirm user-facing functionality is fully restored

---

## 8. Post-Incident

### Postmortem (Within 48 Hours)

- [ ] Schedule a postmortem meeting with all responders
- [ ] Write the postmortem document (see Appendix D for template)
- [ ] Include a detailed timeline of events
- [ ] Document the root cause and contributing factors
- [ ] Document what went well during the response
- [ ] Document what went poorly during the response
- [ ] Identify concrete action items

### Action Items

- [ ] Assign an owner to each action item
- [ ] Set a deadline for each action item
- [ ] Prioritize action items by impact and effort
- [ ] Create tickets in the issue tracker for each action item
- [ ] Include action items that improve detection (monitoring, alerts)
- [ ] Include action items that improve prevention (code, process)
- [ ] Include action items that improve response (runbooks, tooling)

### Update Documentation

- [ ] Update runbooks with lessons learned
- [ ] Update this incident response playbook if gaps were found
- [ ] Update architecture diagrams if the system changed
- [ ] Document any new debugging techniques discovered
- [ ] Update on-call handoff documentation

### Improve Monitoring

- [ ] Add alerts for the specific failure mode
- [ ] Improve existing alerts that should have caught it sooner
- [ ] Add dashboard panels for the affected metrics
- [ ] Set up synthetic monitoring for the affected user flows
- [ ] Review and tune alert thresholds

### Follow-Up

- [ ] Schedule a follow-up review in 2 weeks
- [ ] Verify all action items are on track
- [ ] Confirm monitoring improvements are in place
- [ ] Close the incident record when all action items are done
- [ ] Share learnings with the broader engineering team

---

## 9. Postmortem Template

Use this structure for every postmortem. See Appendix D for a copy-paste ready version.

### Incident Summary

- [ ] One-paragraph summary of what happened
- [ ] Severity level and duration
- [ ] Number of users affected
- [ ] Revenue or data impact (if any)

### Timeline

- [ ] Detection time and method
- [ ] Each key action taken, with timestamps
- [ ] Time of mitigation
- [ ] Time of full resolution
- [ ] All times in UTC

### Root Cause

- [ ] Technical root cause
- [ ] Contributing factors
- [ ] Why existing safeguards did not prevent the issue
- [ ] Why existing monitoring did not catch it sooner

### Impact

- [ ] User-facing impact description
- [ ] Number of affected users or requests
- [ ] Duration of impact
- [ ] Financial impact (if any)
- [ ] Data impact (if any)
- [ ] SLA impact (if any)

### What Went Well

- [ ] Quick detection
- [ ] Effective communication
- [ ] Efficient debugging
- [ ] Good teamwork
- [ ] Effective rollback or mitigation

### What Went Wrong

- [ ] Slow detection
- [ ] Missing monitoring or alerts
- [ ] Insufficient documentation or runbooks
- [ ] Communication gaps
- [ ] Lack of testing
- [ ] Missing safeguards (feature flags, canary deploys, etc.)

### Action Items

- [ ] Each item has a description, owner, deadline, and ticket link
- [ ] Items are categorized: prevent, detect, respond, recover
- [ ] Items are prioritized by impact

---

## 10. Escalation Matrix

### When to Escalate

- [ ] Issue persists for more than 30 minutes without progress (P0)
- [ ] Issue persists for more than 1 hour without progress (P1)
- [ ] Issue persists for more than 4 hours without progress (P2)
- [ ] Root cause is outside your team's domain
- [ ] Fix requires access or permissions you do not have
- [ ] Customer or business impact is growing
- [ ] You are unsure about the correct remediation
- [ ] Multiple systems are affected simultaneously

### Escalation Path

- [ ] Level 1: On-call engineer for the affected service
- [ ] Level 2: Team lead / senior engineer
- [ ] Level 3: Engineering manager
- [ ] Level 4: Director / VP of Engineering
- [ ] Level 5: CTO / executive leadership

### Contact Information

- [ ] Maintain an up-to-date on-call roster
- [ ] Ensure every critical service has an on-call rotation
- [ ] Store contact information in a central, accessible location
- [ ] Include phone numbers for P0 escalations (not just Slack/email)
- [ ] Include vendor / provider support contacts
- [ ] Test the escalation path periodically

### On-Call Rotation

- [ ] Define on-call rotation schedule (weekly, biweekly, etc.)
- [ ] Ensure adequate coverage across time zones
- [ ] Provide on-call handoff documentation at each rotation
- [ ] Review on-call load and adjust rotation if needed
- [ ] Compensate on-call engineers appropriately
- [ ] Maintain a backup on-call in case the primary is unreachable

---

## Appendix A: Severity Level Definitions

### P0 -- Critical

- **Impact:** Complete outage. All or nearly all users are affected. Data loss or corruption is occurring or imminent. Security breach in progress.
- **Response time:** Immediate (within 5 minutes).
- **Communication:** All hands on deck. Executive notification. External status page update. Customer notification within 30 minutes.
- **Examples:** Production database down, application completely unreachable, active security breach, data corruption in progress.

### P1 -- High

- **Impact:** Major feature or workflow is broken. A large subset of users is affected. Significant revenue impact. No workaround available.
- **Response time:** Within 15 minutes.
- **Communication:** On-call and team lead engaged. Engineering manager notified. Status page updated. Customer notification within 1 hour.
- **Examples:** Payment processing down, authentication failing for a region, core API returning errors for 20%+ of requests.

### P2 -- Medium

- **Impact:** Minor feature broken. A small subset of users affected. Workaround is available. Limited revenue impact.
- **Response time:** Within 1 hour.
- **Communication:** On-call engineer engaged. Team notified in the incident channel. Status page updated if user-facing.
- **Examples:** Search feature returning incomplete results, export functionality broken, non-critical integration failing.

### P3 -- Low

- **Impact:** Cosmetic issue. Minimal user impact. Easy workaround available. No revenue impact.
- **Response time:** Within 4 hours (or next business day).
- **Communication:** Logged in issue tracker. Team notified asynchronously.
- **Examples:** UI alignment bug, incorrect help text, minor logging error, non-critical background job failing.

---

## Appendix B: Quick Debugging Commands

These are generic commands. Adapt paths, service names, and tools to your specific environment.

### Check Application Logs

```bash
# Tail application logs (systemd)
journalctl -u <service-name> -f --since "1 hour ago"

# Tail application logs (Docker)
docker logs --tail 500 --follow <container-id>

# Tail application logs (Kubernetes)
kubectl logs -f deployment/<deployment-name> -n <namespace> --tail=500

# Search logs for errors
journalctl -u <service-name> --since "1 hour ago" | grep -i error

# Check PM2 logs (Node.js)
pm2 logs <app-name> --lines 200
```

### Check Processes

```bash
# List all running processes sorted by CPU
ps aux --sort=-%cpu | head -20

# List all running processes sorted by memory
ps aux --sort=-%mem | head -20

# Check if a specific process is running
pgrep -la <process-name>

# Check systemd service status
systemctl status <service-name>

# Check Docker container status
docker ps -a

# Check Kubernetes pod status
kubectl get pods -n <namespace>
kubectl describe pod <pod-name> -n <namespace>
```

### Check Network Connections

```bash
# Check listening ports
ss -tlnp

# Check active connections to a specific port
ss -tn state established '( dport = :443 or sport = :443 )'

# Check connection count by state
ss -s

# Test connectivity to an external service
curl -v --max-time 10 https://<service-url>/health

# Check DNS resolution
dig <domain-name>
nslookup <domain-name>

# Trace network path
traceroute <host>
mtr <host>
```

### Check Disk Usage

```bash
# Check disk usage summary
df -h

# Check inode usage
df -i

# Find largest directories
du -sh /* 2>/dev/null | sort -rh | head -20

# Find largest files
find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null | sort -k5 -rh | head -20

# Check specific directory
du -sh /var/log/*
```

### Check Memory

```bash
# Check memory usage
free -h

# Check detailed memory info
cat /proc/meminfo

# Check top memory-consuming processes
ps aux --sort=-%mem | head -20

# Check for OOM kills
dmesg | grep -i "out of memory"
journalctl --since "1 hour ago" | grep -i "oom"

# Check swap usage
swapon --show
```

### Check Database (PostgreSQL)

```bash
# Check active connections
psql -c "SELECT count(*) FROM pg_stat_activity;"

# Check long-running queries
psql -c "SELECT pid, now() - pg_stat_activity.query_start AS duration, query
FROM pg_stat_activity WHERE state != 'idle' ORDER BY duration DESC LIMIT 10;"

# Check for locks
psql -c "SELECT * FROM pg_locks WHERE NOT granted;"

# Check replication lag
psql -c "SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;"

# Check database size
psql -c "SELECT pg_database.datname, pg_size_pretty(pg_database_size(pg_database.datname))
FROM pg_database ORDER BY pg_database_size(pg_database.datname) DESC;"
```

### Check Database (MySQL)

```bash
# Check active connections
mysql -e "SHOW PROCESSLIST;"

# Check for long-running queries
mysql -e "SELECT * FROM information_schema.processlist WHERE TIME > 10 ORDER BY TIME DESC;"

# Check for deadlocks
mysql -e "SHOW ENGINE INNODB STATUS\G" | grep -A 30 "LATEST DETECTED DEADLOCK"

# Check replication status
mysql -e "SHOW SLAVE STATUS\G"

# Check database sizes
mysql -e "SELECT table_schema, ROUND(SUM(data_length + index_length) / 1024 / 1024, 2)
AS 'Size (MB)' FROM information_schema.tables GROUP BY table_schema;"
```

### Check Redis

```bash
# Check Redis info
redis-cli INFO

# Check memory usage
redis-cli INFO memory

# Check connected clients
redis-cli INFO clients

# Check slow log
redis-cli SLOWLOG GET 10

# Check key count
redis-cli DBSIZE
```

---

## Appendix C: Communication Templates

### Internal Incident Notification

```
INCIDENT ALERT - [P0/P1/P2/P3]

What: [Brief description of the issue]
Impact: [Who is affected and how]
Status: [Investigating / Identified / Mitigating / Resolved]
Incident Commander: [Name]
Channel: [#incident-YYYY-MM-DD-description]
Start Time: [YYYY-MM-DD HH:MM UTC]

Current Actions:
- [What is being done right now]

Next Update: [Time of next scheduled update]
```

### Internal Status Update

```
INCIDENT UPDATE - [P0/P1/P2/P3] - Update #[N]

Status: [Investigating / Identified / Mitigating / Monitoring / Resolved]
Duration: [Time since incident start]

Summary:
- [What we know now]
- [What we have tried]
- [What we are doing next]

Current Hypothesis: [Best guess at root cause]
ETA to Resolution: [Estimate or "Unknown"]

Next Update: [Time of next scheduled update]
```

### External Status Page -- Investigating

```
We are currently investigating reports of [brief description of user-facing impact].
Some users may experience [specific symptoms]. Our team is actively working on
identifying the cause. We will provide an update within [30 minutes / 1 hour].
```

### External Status Page -- Identified

```
We have identified the cause of [brief description]. Our team is implementing a fix.
During this time, [describe current user impact]. We expect to have this resolved
within [estimated time]. We apologize for any inconvenience.
```

### External Status Page -- Monitoring

```
A fix has been deployed for [brief description]. We are monitoring the system to
confirm the issue is fully resolved. Some users may still experience [residual impact]
for a short period. We will provide a final update once we are confident the issue
is resolved.
```

### External Status Page -- Resolved

```
The issue affecting [brief description] has been fully resolved. The incident lasted
from [start time] to [end time] UTC. We apologize for the disruption. A full
postmortem will be published within 48 hours. If you continue to experience issues,
please contact our support team.
```

### Customer Email -- Incident Notification

```
Subject: [Service Name] - Service Disruption Notice

Dear [Customer Name],

We are writing to inform you that we are currently experiencing an issue affecting
[brief description of the feature/service]. You may notice [specific symptoms].

Our engineering team is actively investigating and working to resolve this as quickly
as possible. We will send you an update as soon as we have more information.

Current Status: [Investigating / Fix in Progress]
Estimated Resolution: [Time estimate or "We will update you as soon as possible"]

We apologize for the inconvenience and appreciate your patience.

Best regards,
[Your Name]
[Support Team]
```

### Customer Email -- Resolution Notification

```
Subject: [Service Name] - Issue Resolved

Dear [Customer Name],

We are pleased to inform you that the issue affecting [brief description] has been
resolved as of [time] UTC.

Root Cause: [Brief, non-technical explanation]
Duration: [Start time] to [End time] UTC
Impact: [Brief description of what users experienced]

We have taken steps to prevent this issue from recurring, including [brief description
of preventive measures].

[If SLA was violated: As this incident impacted our service level commitment to you,
we will be applying a [credit/extension/remediation] to your account.]

We sincerely apologize for the disruption. If you have any questions or are still
experiencing issues, please do not hesitate to reach out.

Best regards,
[Your Name]
[Support Team]
```

---

## Appendix D: Postmortem Template (Copy-Paste Ready)

```markdown
# Postmortem: [Incident Title]

**Date:** [YYYY-MM-DD]
**Authors:** [Names of postmortem authors]
**Status:** [Draft / Final]
**Severity:** [P0 / P1 / P2 / P3]

---

## Summary

[One paragraph summary. What happened, what was the impact, how long did it last,
and how was it resolved.]

---

## Impact

- **Duration:** [Start time] to [End time] UTC ([total duration])
- **Users Affected:** [Number or percentage]
- **Requests Affected:** [Number or percentage of failed/degraded requests]
- **Revenue Impact:** [Estimated dollar amount or "None"]
- **Data Impact:** [Description or "None"]
- **SLA Impact:** [Was SLA violated? By how much?]

---

## Timeline (All times in UTC)

| Time | Event |
|------|-------|
| HH:MM | [First sign of the issue (e.g., metric anomaly)] |
| HH:MM | [Alert fired / User reported the issue] |
| HH:MM | [Incident declared, IC assigned] |
| HH:MM | [First debugging action taken] |
| HH:MM | [Root cause identified] |
| HH:MM | [Mitigation applied] |
| HH:MM | [Fix deployed] |
| HH:MM | [Issue fully resolved, monitoring confirmed] |

---

## Root Cause

[Detailed technical explanation of what caused the incident. Be specific. Include
code references, configuration values, or infrastructure details as needed.]

---

## Contributing Factors

- [Factor 1: e.g., Missing monitoring for this failure mode]
- [Factor 2: e.g., Deployment did not include a canary phase]
- [Factor 3: e.g., Documentation was outdated]

---

## Resolution

[What was done to resolve the incident. Include rollback details, code changes,
configuration updates, or infrastructure changes.]

---

## What Went Well

- [e.g., Alert fired within 2 minutes of the issue starting]
- [e.g., On-call engineer responded within 5 minutes]
- [e.g., Rollback was smooth and resolved the issue immediately]
- [e.g., Communication to stakeholders was timely and clear]

---

## What Went Wrong

- [e.g., No alert existed for this specific failure mode]
- [e.g., Runbook was outdated and did not cover this scenario]
- [e.g., It took 45 minutes to identify the root cause]
- [e.g., Customer communication was delayed by 1 hour]

---

## Action Items

| Action | Type | Owner | Deadline | Ticket |
|--------|------|-------|----------|--------|
| [Add monitoring for X] | Detect | [Name] | [Date] | [LINK] |
| [Add test for Y] | Prevent | [Name] | [Date] | [LINK] |
| [Update runbook for Z] | Respond | [Name] | [Date] | [LINK] |
| [Implement circuit breaker for W] | Prevent | [Name] | [Date] | [LINK] |
| [Set up canary deploys] | Prevent | [Name] | [Date] | [LINK] |

---

## Lessons Learned

[Any broader takeaways for the team or organization. Patterns to watch for,
processes to improve, investments to make.]
```
