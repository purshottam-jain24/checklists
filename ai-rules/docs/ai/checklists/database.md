> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Universal Database Audit Checklist

## Purpose

A comprehensive, technology-agnostic checklist for auditing and designing databases. Covers relational databases (PostgreSQL, MySQL), NoSQL stores (MongoDB, Firestore, DynamoDB), and ORM layers. Intended for developers, DBAs, and local LLMs performing automated code and schema reviews.

## How to Use with a Local LLM

1. Copy the relevant sections into your prompt context.
2. Provide your schema definitions, query logs, or migration files alongside the checklist.
3. Ask the LLM to evaluate each checkbox item against your codebase and report findings.
4. See **Appendix E** for a ready-made prompt template.

---

## 1. Schema Design

- [ ] 1.1 Normalization level explicitly chosen and documented (1NF, 2NF, 3NF, BCNF)
- [ ] 1.2 Denormalization decisions justified with access-pattern reasoning
- [ ] 1.3 Denormalized fields have a documented sync/update strategy
- [ ] 1.4 Table and collection names use consistent convention (snake_case or camelCase, not mixed)
- [ ] 1.5 Column/field names are descriptive and unambiguous
- [ ] 1.6 Reserved words avoided in table and column names
- [ ] 1.7 Singular vs. plural naming convention consistent across all tables
- [ ] 1.8 Boolean columns use `is_` or `has_` prefix
- [ ] 1.9 Timestamp columns use `_at` suffix (e.g., `created_at`, `updated_at`)
- [ ] 1.10 Data types are the narrowest appropriate type (e.g., `SMALLINT` over `INT` when range allows)
- [ ] 1.11 String length limits defined where applicable
- [ ] 1.12 ENUM types avoided in favor of lookup tables or CHECK constraints (PostgreSQL) or application-level validation
- [ ] 1.13 JSON/JSONB columns used only when schema is genuinely dynamic
- [ ] 1.14 UUID vs. auto-increment decision documented with trade-offs
- [ ] 1.15 Composite primary keys avoided unless necessary; surrogate keys preferred
- [ ] 1.16 NOT NULL constraints applied to all columns that must have values
- [ ] 1.17 UNIQUE constraints applied to natural keys and business identifiers
- [ ] 1.18 CHECK constraints enforce domain rules at the database level
- [ ] 1.19 Foreign key constraints defined for all relational references
- [ ] 1.20 Default values set for columns where a sensible default exists
- [ ] 1.21 `created_at` and `updated_at` timestamps present on all mutable tables
- [ ] 1.22 `updated_at` auto-updates via trigger or ORM hook
- [ ] 1.23 Monetary values stored as integers (cents) or DECIMAL, never FLOAT
- [ ] 1.24 Date/time stored in UTC; timezone conversions happen at the application layer
- [ ] 1.25 Large text or binary data stored outside the main row (TOAST, blob storage, separate collection)
- [ ] 1.26 Array/multi-value columns evaluated for extraction into a join table
- [ ] 1.27 Polymorphic associations avoided or implemented with discriminator + FK per type
- [ ] 1.28 Self-referencing foreign keys use clear naming (e.g., `parent_id`)
- [ ] 1.29 No single table handles unrelated concerns (God table anti-pattern)
- [ ] 1.30 Schema changes reviewed by at least one other developer

---

## 2. Indexing

- [ ] 2.1 Every table has a primary key
- [ ] 2.2 Primary key index type appropriate (B-tree default, hash where applicable)
- [ ] 2.3 All foreign key columns are indexed
- [ ] 2.4 Columns used in WHERE clauses of frequent queries are indexed
- [ ] 2.5 Columns used in JOIN conditions are indexed
- [ ] 2.6 Columns used in ORDER BY are indexed (or covered by composite index)
- [ ] 2.7 Composite indexes ordered by selectivity (most selective column first)
- [ ] 2.8 Composite indexes match the query's column order in WHERE + ORDER BY
- [ ] 2.9 Covering indexes used for read-heavy, narrow queries
- [ ] 2.10 Partial indexes used for filtered subsets (e.g., `WHERE status = 'active'`)
- [ ] 2.11 Expression indexes used where queries filter on computed values
- [ ] 2.12 GIN/GiST indexes used for JSONB, full-text, array, or geospatial queries
- [ ] 2.13 Unique indexes enforced for business-unique columns
- [ ] 2.14 No duplicate or redundant indexes (e.g., index on `(a)` when `(a, b)` exists)
- [ ] 2.15 Unused indexes identified and removed (via `pg_stat_user_indexes`, `sys.dm_db_index_usage_stats`)
- [ ] 2.16 Index bloat monitored and periodic REINDEX or VACUUM scheduled
- [ ] 2.17 Write-heavy tables have minimal indexes to reduce write amplification
- [ ] 2.18 Index-only scans achievable for the most frequent queries
- [ ] 2.19 Multi-column indexes evaluated against multiple single-column indexes for the workload
- [ ] 2.20 Text search indexes (full-text, trigram) used instead of LIKE '%term%'
- [ ] 2.21 Index creation uses CONCURRENTLY (PostgreSQL) or online DDL to avoid locking
- [ ] 2.22 Cardinality of indexed columns is sufficient to benefit from the index
- [ ] 2.23 Boolean or low-cardinality columns not indexed alone (unless partial index)
- [ ] 2.24 Index naming convention is consistent (e.g., `idx_<table>_<columns>`)

---

## 3. Query Performance

- [ ] 3.1 N+1 query patterns detected (via ORM logging, query counters, or static analysis)
- [ ] 3.2 N+1 queries resolved with eager loading, joins, or batch fetching
- [ ] 3.3 EXPLAIN / EXPLAIN ANALYZE run on all slow queries (> threshold)
- [ ] 3.4 Sequential scans on large tables investigated and resolved
- [ ] 3.5 SELECT * avoided; only needed columns are fetched
- [ ] 3.6 COUNT(*) preferred over COUNT(column) unless NULL exclusion is intended
- [ ] 3.7 EXISTS used instead of COUNT when checking for presence
- [ ] 3.8 Pagination implemented (LIMIT/OFFSET or cursor-based)
- [ ] 3.9 Cursor-based pagination used for large datasets (OFFSET is O(n))
- [ ] 3.10 Subqueries evaluated for conversion to JOINs or CTEs
- [ ] 3.11 Correlated subqueries minimized or eliminated
- [ ] 3.12 UNION ALL used instead of UNION when duplicates are acceptable
- [ ] 3.13 Batch inserts/updates used instead of row-by-row operations
- [ ] 3.14 Bulk upserts use ON CONFLICT / INSERT ... ON DUPLICATE KEY
- [ ] 3.15 Query caching configured where appropriate (application-level or query result cache)
- [ ] 3.16 Cache invalidation strategy defined for cached query results
- [ ] 3.17 Prepared statements used for repeated query patterns
- [ ] 3.18 Implicit type casts in WHERE clauses avoided (they prevent index use)
- [ ] 3.19 Functions on indexed columns in WHERE avoided (use expression indexes instead)
- [ ] 3.20 OR conditions evaluated for conversion to UNION ALL
- [ ] 3.21 Large IN lists replaced with temp tables or joins
- [ ] 3.22 Materialized views considered for expensive, infrequently-changing aggregations
- [ ] 3.23 Materialized views have a refresh strategy
- [ ] 3.24 Query execution time tracked and alerted on regression
- [ ] 3.25 Slow query log enabled and reviewed regularly

---

## 4. Migrations

- [ ] 4.1 Every schema change has a migration file (no manual DDL in production)
- [ ] 4.2 Migration files are version-controlled alongside application code
- [ ] 4.3 Migrations are idempotent or guarded with IF EXISTS / IF NOT EXISTS
- [ ] 4.4 Each migration has a corresponding rollback (down migration)
- [ ] 4.5 Rollback migrations tested in staging before production deploy
- [ ] 4.6 Non-destructive changes preferred (add column, then backfill, then enforce NOT NULL)
- [ ] 4.7 Column drops are two-phase: stop reading first, drop in next release
- [ ] 4.8 Column renames are two-phase: add new, backfill, migrate reads, drop old
- [ ] 4.9 Large table migrations use online DDL (pt-online-schema-change, pg_repack, gh-ost)
- [ ] 4.10 Data backfill runs in batches with rate limiting
- [ ] 4.11 Backfill progress is logged and resumable
- [ ] 4.12 Migration locks considered (long-running ALTER TABLE can block reads/writes)
- [ ] 4.13 Migration execution time estimated and communicated to the team
- [ ] 4.14 Migrations tested against a production-size dataset in staging
- [ ] 4.15 Seed data is separate from migrations
- [ ] 4.16 Migration order dependencies are explicit
- [ ] 4.17 No business logic in migration files
- [ ] 4.18 Migration tool version pinned in project dependencies
- [ ] 4.19 Migration state table (`schema_migrations`) is backed up
- [ ] 4.20 Failed migrations leave the database in a known state (transactional DDL where supported)

---

## 5. Connection Management

- [ ] 5.1 Connection pooling enabled (PgBouncer, HikariCP, Prisma connection pool, etc.)
- [ ] 5.2 Pool size calculated based on: `connections = (core_count * 2) + effective_spindle_count`
- [ ] 5.3 Maximum pool size does not exceed database `max_connections`
- [ ] 5.4 Minimum pool size set to handle baseline load without cold starts
- [ ] 5.5 Connection timeout configured (fail fast rather than queue indefinitely)
- [ ] 5.6 Idle connection timeout configured to reclaim unused connections
- [ ] 5.7 Connection max lifetime set to rotate connections periodically
- [ ] 5.8 Connection validation/health check enabled (test-on-borrow or background validation)
- [ ] 5.9 Connection leak detection enabled with logging
- [ ] 5.10 Separate pools for transactional and long-running queries
- [ ] 5.11 Serverless environments use external pooler (PgBouncer, RDS Proxy, Neon pooler)
- [ ] 5.12 Connection string stored in environment variable, not in code
- [ ] 5.13 Connection string uses SSL/TLS parameters
- [ ] 5.14 Database host uses a DNS name (not IP) for failover flexibility
- [ ] 5.15 Read replicas have separate connection pool/string
- [ ] 5.16 Connection pool metrics exported (active, idle, waiting, timed-out)
- [ ] 5.17 Application gracefully handles connection pool exhaustion
- [ ] 5.18 Connection pool drains gracefully on application shutdown

---

## 6. Transactions & Consistency

- [ ] 6.1 ACID compliance required for financial, inventory, or critical-path operations
- [ ] 6.2 Transaction scope is as small as possible (no network calls inside transactions)
- [ ] 6.3 Long-running transactions avoided to prevent lock contention
- [ ] 6.4 Transaction isolation level chosen deliberately (READ COMMITTED default, SERIALIZABLE where needed)
- [ ] 6.5 Deadlock potential analyzed (consistent lock ordering, minimal lock scope)
- [ ] 6.6 Deadlock errors caught and retried with backoff
- [ ] 6.7 Optimistic locking implemented for concurrent updates (version column or ETag)
- [ ] 6.8 Pessimistic locking used only when contention is high and optimistic retries are expensive
- [ ] 6.9 SELECT ... FOR UPDATE used only when necessary, with SKIP LOCKED or NOWAIT where appropriate
- [ ] 6.10 Savepoints used for partial rollback within a transaction
- [ ] 6.11 Distributed transactions avoided; use saga pattern or outbox pattern instead
- [ ] 6.12 Outbox pattern implemented for reliable event publishing
- [ ] 6.13 Idempotency keys used for retryable operations
- [ ] 6.14 Read-after-write consistency requirements documented
- [ ] 6.15 Eventual consistency acceptable paths documented
- [ ] 6.16 Two-phase commit avoided in microservices; compensating transactions preferred
- [ ] 6.17 Transaction retry logic includes jitter to avoid thundering herd
- [ ] 6.18 No user interaction or external API calls within a transaction boundary

---

## 7. Data Integrity

- [ ] 7.1 Referential integrity enforced via foreign keys (not only in application code)
- [ ] 7.2 Cascading deletes configured only where semantically correct (e.g., order -> order_items)
- [ ] 7.3 Cascading updates avoided (immutable primary keys preferred)
- [ ] 7.4 ON DELETE SET NULL used for optional relationships
- [ ] 7.5 ON DELETE RESTRICT used where orphan prevention is critical
- [ ] 7.6 Orphan records detected and cleaned periodically (where FK cannot be enforced)
- [ ] 7.7 Unique constraints enforce business rules (e.g., one active subscription per user)
- [ ] 7.8 Multi-column unique constraints used where single-column is insufficient
- [ ] 7.9 CHECK constraints validate data ranges and formats at DB level
- [ ] 7.10 EXCLUSION constraints used for non-overlap rules (e.g., date ranges)
- [ ] 7.11 Triggers used sparingly; logic documented when present
- [ ] 7.12 Application-level validation mirrors database constraints (defense in depth)
- [ ] 7.13 Data import/ETL pipelines validate before insert
- [ ] 7.14 Constraint violations produce meaningful error messages to the application
- [ ] 7.15 Soft-deleted records excluded from unique constraint via partial unique index
- [ ] 7.16 Null semantics understood and intentional (NULL != empty string, NULL != 0)
- [ ] 7.17 Composite foreign keys used when referencing composite primary keys
- [ ] 7.18 Circular foreign key dependencies avoided
- [ ] 7.19 Database-level enums or check constraints enforce allowed values
- [ ] 7.20 Historical data integrity maintained (no retroactive changes to immutable records)

---

## 8. Security

- [ ] 8.1 Database users follow least-privilege principle (separate users for app, migration, admin)
- [ ] 8.2 Application connects with a non-superuser role
- [ ] 8.3 Root/admin credentials never used in application connection strings
- [ ] 8.4 Database credentials rotated on a schedule
- [ ] 8.5 Credentials stored in a secrets manager (not in code, not in env files committed to VCS)
- [ ] 8.6 All queries use parameterized statements (no string interpolation for SQL)
- [ ] 8.7 ORM query builder used; raw SQL is reviewed for injection risk
- [ ] 8.8 User input validated and sanitized before reaching the query layer
- [ ] 8.9 Sensitive data encrypted at rest (column-level or full-disk encryption)
- [ ] 8.10 PII fields identified and encrypted or hashed as appropriate
- [ ] 8.11 Database connections encrypted with TLS (require SSL in connection string)
- [ ] 8.12 TLS certificate verified (no `sslmode=disable` or `rejectUnauthorized=false` in production)
- [ ] 8.13 Database port not exposed to the public internet
- [ ] 8.14 Network access restricted via VPC, security groups, or firewall rules
- [ ] 8.15 Audit logging enabled for DDL and sensitive DML operations
- [ ] 8.16 Query logging does not capture sensitive data (mask PII in logs)
- [ ] 8.17 Row-level security (RLS) used for multi-tenant data isolation where supported
- [ ] 8.18 Views or functions used to restrict column visibility for specific roles
- [ ] 8.19 Backup files encrypted
- [ ] 8.20 Database admin access requires MFA and is logged

---

## 9. Backup & Recovery

- [ ] 9.1 Automated backups scheduled (daily minimum for production)
- [ ] 9.2 Backup frequency matches RPO (Recovery Point Objective)
- [ ] 9.3 Point-in-time recovery (PITR) enabled via WAL archiving or equivalent
- [ ] 9.4 Backup restoration tested at least quarterly
- [ ] 9.5 Restoration time measured and meets RTO (Recovery Time Objective)
- [ ] 9.6 Backup retention policy defined and enforced (e.g., 30 days daily, 12 months monthly)
- [ ] 9.7 Cross-region backup for disaster recovery
- [ ] 9.8 Backup integrity verified (checksums, test restore)
- [ ] 9.9 Logical backups (pg_dump, mongodump) taken in addition to physical backups
- [ ] 9.10 Backup process does not degrade production performance (taken from replica or snapshot)
- [ ] 9.11 Backup monitoring and alerting on failure
- [ ] 9.12 Documented runbook for database restoration
- [ ] 9.13 Backup encryption at rest and in transit
- [ ] 9.14 Backup access restricted to authorized personnel
- [ ] 9.15 Schema-only backup maintained separately for quick reference

---

## 10. NoSQL Specific

- [ ] 10.1 Document structure designed around query access patterns (not entity relationships)
- [ ] 10.2 Embedding vs. referencing decision documented per relationship
- [ ] 10.3 Embedded documents do not grow unboundedly (avoid unbounded arrays)
- [ ] 10.4 Document size within limits (16MB MongoDB, 1MB Firestore, 400KB DynamoDB)
- [ ] 10.5 Denormalization strategy documented with update/sync mechanism
- [ ] 10.6 Fan-out on write vs. fan-out on read trade-off evaluated
- [ ] 10.7 Partition key (DynamoDB) or shard key (MongoDB) selected for even distribution
- [ ] 10.8 Hot partition risk analyzed (no time-based or sequential partition keys without suffix)
- [ ] 10.9 Sort key (DynamoDB) supports range queries on the most common access pattern
- [ ] 10.10 Global Secondary Indexes (GSI) created for alternative access patterns
- [ ] 10.11 GSI projection includes only needed attributes (cost and throughput optimization)
- [ ] 10.12 Composite sort keys used for hierarchical queries (e.g., `STATUS#TIMESTAMP`)
- [ ] 10.13 Single-table design evaluated for DynamoDB (reduces latency and cost)
- [ ] 10.14 Collection group queries planned for Firestore
- [ ] 10.15 Firestore security rules enforce access control per document/collection
- [ ] 10.16 Firestore composite indexes created for multi-field queries
- [ ] 10.17 MongoDB aggregation pipelines use indexed fields in early stages ($match, $sort)
- [ ] 10.18 MongoDB change streams used for real-time sync instead of polling
- [ ] 10.19 TTL indexes configured for auto-expiring data (sessions, logs)
- [ ] 10.20 Read/write capacity mode chosen (provisioned vs. on-demand for DynamoDB)
- [ ] 10.21 Eventual consistency accepted where possible (cheaper reads in DynamoDB)
- [ ] 10.22 Strong consistency used only for critical reads
- [ ] 10.23 Atomic counters or transactions used for counters and balances
- [ ] 10.24 Batch operations used for multi-item reads/writes
- [ ] 10.25 Subcollection vs. root collection decision documented (Firestore)

---

## 11. ORM Best Practices

- [ ] 11.1 Eager loading configured for known association traversals
- [ ] 11.2 Lazy loading disabled or controlled to prevent N+1 in production
- [ ] 11.3 N+1 detection tool integrated (e.g., bullet gem, django-debug-toolbar, Prisma query logging)
- [ ] 11.4 Query logging enabled in development to review generated SQL
- [ ] 11.5 Raw SQL escape hatch available and used for complex queries the ORM handles poorly
- [ ] 11.6 Raw SQL queries use parameterized inputs
- [ ] 11.7 Model validations complement (not replace) database constraints
- [ ] 11.8 Migration generation reviewed before applying (ORM-generated migrations can be suboptimal)
- [ ] 11.9 Seed data scripts are idempotent and environment-aware
- [ ] 11.10 Factory/fixture data used for testing, not production seed data
- [ ] 11.11 ORM connection pool settings match database pool configuration
- [ ] 11.12 ORM query builder used over string concatenation
- [ ] 11.13 Soft delete plugin/library configured consistently
- [ ] 11.14 Timestamps (created_at, updated_at) managed by ORM hooks
- [ ] 11.15 Model relationships match database foreign keys
- [ ] 11.16 Circular eager loading prevented
- [ ] 11.17 ORM schema introspection matches actual database schema
- [ ] 11.18 Database-specific features accessible through ORM (e.g., JSONB operators, CTEs)
- [ ] 11.19 Pagination implemented at the ORM query level, not in-memory
- [ ] 11.20 Bulk operations use ORM batch methods, not loops with individual saves

---

## 12. Scaling

- [ ] 12.1 Read replicas configured for read-heavy workloads
- [ ] 12.2 Application routes read queries to replicas and writes to primary
- [ ] 12.3 Replication lag monitored and handled (stale read tolerance)
- [ ] 12.4 Sharding strategy evaluated (range, hash, directory-based)
- [ ] 12.5 Shard key chosen to minimize cross-shard queries
- [ ] 12.6 Application handles shard routing or uses a proxy
- [ ] 12.7 Connection limits set per application instance to prevent pool exhaustion
- [ ] 12.8 Total application connections do not exceed database max_connections
- [ ] 12.9 Query timeout configured to kill long-running queries
- [ ] 12.10 Statement timeout set at the database level as a safety net
- [ ] 12.11 Slow query logging enabled with appropriate threshold
- [ ] 12.12 Database CPU, memory, disk I/O, and connection count monitored
- [ ] 12.13 Alerting configured for high CPU, disk usage > 80%, replication lag
- [ ] 12.14 Vertical scaling headroom evaluated before horizontal scaling
- [ ] 12.15 Database vacuum/compaction tuned for write volume (PostgreSQL autovacuum, MongoDB compaction)
- [ ] 12.16 Table partitioning used for very large tables (time-based, range-based)
- [ ] 12.17 Partition pruning verified in query plans
- [ ] 12.18 Archive partitions detached or moved to cold storage
- [ ] 12.19 Caching layer (Redis, Memcached) used for hot data
- [ ] 12.20 Cache-aside pattern implemented with proper invalidation

---

## 13. Data Lifecycle

- [ ] 13.1 Data retention policies defined per table/collection
- [ ] 13.2 Retention enforcement automated (cron job, TTL index, lifecycle policy)
- [ ] 13.3 Archival strategy defined (move to cold storage, separate archive table, export to data lake)
- [ ] 13.4 Archived data remains queryable if business requires it
- [ ] 13.5 GDPR right-to-erasure implemented (hard delete or anonymization)
- [ ] 13.6 GDPR data portability supported (export user data in machine-readable format)
- [ ] 13.7 CCPA and other regional privacy regulations evaluated
- [ ] 13.8 Soft delete implemented where recovery is needed
- [ ] 13.9 Soft-deleted records excluded from application queries by default
- [ ] 13.10 Hard delete used for data that must be irrecoverable (legal, compliance)
- [ ] 13.11 Audit trail captures who changed what and when
- [ ] 13.12 Audit log is append-only and tamper-resistant
- [ ] 13.13 Audit log stored separately from operational data
- [ ] 13.14 PII access logged for compliance auditing
- [ ] 13.15 Data classification labels applied (public, internal, confidential, restricted)
- [ ] 13.16 Test and staging environments use anonymized production data or synthetic data
- [ ] 13.17 Production data never copied to developer machines without anonymization
- [ ] 13.18 Expired sessions and tokens purged automatically
- [ ] 13.19 Temporary/staging tables cleaned up after use
- [ ] 13.20 Data growth rate tracked and capacity planned quarterly

---

## Appendix A: Common SQL Anti-Patterns

### A.1 Schema Anti-Patterns

| Anti-Pattern | Problem | Fix |
|---|---|---|
| **God Table** | One table with 50+ columns handling unrelated concerns | Split into focused, normalized tables |
| **EAV (Entity-Attribute-Value)** | Flexible but unqueryable; no type safety, no constraints | Use JSONB column or proper relational modeling |
| **Polymorphic Association** | `commentable_type` + `commentable_id` with no FK | Separate FK per type or use an intermediate join table |
| **Metadata Tribbles** | Columns like `field1`, `field2`, `field3` | Normalize into a child table |
| **Float for Money** | Rounding errors in financial calculations | Use DECIMAL/NUMERIC or store as integer cents |
| **Implicit Columns (SELECT *)** | Breaks on schema change; wastes bandwidth | Explicitly name columns |
| **Jaywalking** | Comma-separated values in a single column | Normalize into a join table |
| **Multi-column Attributes** | `phone1`, `phone2`, `phone3` | Child table with one phone per row |
| **Clone Tables** | `orders_2023`, `orders_2024` | Use table partitioning |

### A.2 Query Anti-Patterns

| Anti-Pattern | Problem | Fix |
|---|---|---|
| **N+1 Queries** | One query per related record | Use JOINs, eager loading, or batch IN queries |
| **Implicit Type Cast** | `WHERE int_col = '5'` prevents index use | Match types explicitly |
| **LIKE '%prefix'** | Leading wildcard prevents index use | Use full-text search or trigram index |
| **OFFSET for Deep Pagination** | Scans and discards N rows | Use cursor-based (keyset) pagination |
| **DISTINCT as Deodorant** | Hides duplicates caused by bad joins | Fix the join logic |
| **Nested Subqueries** | Hard to optimize, often sequential | Rewrite as JOINs or CTEs |
| **OR on Different Columns** | Prevents single index use | Rewrite as UNION ALL |
| **ORDER BY RAND()** | Full table scan and sort | Use application-side randomization or `TABLESAMPLE` |
| **Sargable Violations** | `WHERE YEAR(date_col) = 2024` prevents index | `WHERE date_col >= '2024-01-01' AND date_col < '2025-01-01'` |

### A.3 Management Anti-Patterns

| Anti-Pattern | Problem | Fix |
|---|---|---|
| **No Migrations** | Schema changes applied manually and diverge across envs | Use a migration tool (Flyway, Alembic, Prisma Migrate) |
| **No Backups** | Data loss risk | Automate backups with restoration testing |
| **Root in App** | Application has superuser access | Create a dedicated application user with minimal permissions |
| **No Connection Pooling** | Connection churn; max_connections exhaustion | Use PgBouncer, HikariCP, or built-in ORM pooling |
| **Unmonitored Queries** | Silent performance regression | Enable slow query log, export metrics |

---

## Appendix B: Index Selection Guide

### Decision Flowchart

```
Is the column in a WHERE clause, JOIN, or ORDER BY?
  No  --> Do not index
  Yes --> Is the table frequently written to?
            Yes --> Is the query critical for user experience?
                      Yes --> Index, but monitor write impact
                      No  --> Consider query redesign first
            No  --> Index it

Is the column low cardinality (boolean, status)?
  Yes --> Use a partial index (WHERE status = 'active')
  No  --> Standard B-tree index

Does the query filter on multiple columns together?
  Yes --> Create a composite index in (equality, equality, range) order
  No  --> Single column index

Does the query only need columns from the index?
  Yes --> Create a covering index (INCLUDE clause)
  No  --> Standard index

Is the query a text search?
  Yes --> Full-text index (tsvector/GIN) or trigram (pg_trgm/GIN)
  No  --> B-tree
```

### Index Type Quick Reference

| Index Type | Use Case | Database |
|---|---|---|
| **B-tree** | Equality, range, sorting (default) | All |
| **Hash** | Equality only, smaller than B-tree | PostgreSQL 10+, MySQL Memory |
| **GIN** | JSONB, arrays, full-text search | PostgreSQL |
| **GiST** | Geospatial, range types, nearest-neighbor | PostgreSQL |
| **BRIN** | Very large, naturally ordered tables (time-series) | PostgreSQL |
| **Partial** | Subset of rows (e.g., `WHERE active = true`) | PostgreSQL |
| **Covering** | Include extra columns for index-only scans | PostgreSQL (INCLUDE), MySQL (composite) |
| **Compound** | Multiple field queries | MongoDB |
| **TTL** | Auto-expire documents | MongoDB, DynamoDB |
| **Composite** | Multi-field filter and sort | Firestore |

### Composite Index Column Ordering Rules

1. **Equality columns first** -- columns compared with `=`
2. **Sort columns next** -- columns in ORDER BY
3. **Range columns last** -- columns compared with `<`, `>`, `BETWEEN`, `IN`

Example: `WHERE status = 'active' AND created_at > '2024-01-01' ORDER BY priority`
Index: `(status, priority, created_at)`

---

## Appendix C: NoSQL Modeling Patterns

### C.1 Embedding vs. Referencing (MongoDB, Firestore)

| Criteria | Embed | Reference |
|---|---|---|
| Read together? | Always | Sometimes or rarely |
| Update frequency | Low | High |
| Data size | Small, bounded | Large or unbounded |
| Atomicity needed? | Yes (single document) | No (eventual is OK) |
| Example | Order + OrderItems | User + Posts |

### C.2 DynamoDB Access Pattern Modeling

| Pattern | Implementation |
|---|---|
| **One-to-many** | Partition key = parent ID, sort key = child ID |
| **Many-to-many** | Two GSIs with inverted key schemas |
| **Hierarchical** | Sort key = `TYPE#SUBTYPE#ID` |
| **Time-series** | Partition key = entity + time bucket, sort key = timestamp |
| **Status filter** | Sparse GSI on status field |

### C.3 Firestore Patterns

| Pattern | Implementation |
|---|---|
| **Subcollection** | `/users/{uid}/orders/{orderId}` for scoped queries |
| **Root collection** | `/orders` with `userId` field for cross-user queries |
| **Denormalized counters** | Increment counter field in parent doc on child write |
| **Distributed counter** | Shard counter across subcollection documents |
| **Aggregate data** | Cloud Function triggers to maintain summary documents |
| **Data bundles** | Pre-built query results served from CDN |

### C.4 Common NoSQL Mistakes

- Treating NoSQL like a relational database (normalizing everything)
- Unbounded arrays in documents (grows beyond size limits)
- Not planning access patterns before designing schema
- Using scan operations instead of queries
- Ignoring hot partition risk with sequential or timestamp keys
- Over-indexing in DynamoDB (each GSI costs write capacity)

---

## Appendix D: Quick Commands for Database Health Check

### PostgreSQL

```sql
-- Active connections and state
SELECT state, count(*)
FROM pg_stat_activity
GROUP BY state;

-- Long-running queries (> 5 minutes)
SELECT pid, now() - pg_stat_activity.query_start AS duration, query, state
FROM pg_stat_activity
WHERE (now() - pg_stat_activity.query_start) > interval '5 minutes'
  AND state != 'idle'
ORDER BY duration DESC;

-- Table sizes
SELECT schemaname, tablename,
       pg_size_pretty(pg_total_relation_size(schemaname || '.' || tablename)) AS total_size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname || '.' || tablename) DESC;

-- Index usage stats
SELECT schemaname, tablename, indexname, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;

-- Unused indexes (0 scans)
SELECT schemaname, tablename, indexname, pg_size_pretty(pg_relation_size(indexrelid))
FROM pg_stat_user_indexes
WHERE idx_scan = 0
  AND schemaname = 'public'
ORDER BY pg_relation_size(indexrelid) DESC;

-- Cache hit ratio (should be > 99%)
SELECT
  sum(heap_blks_read) AS heap_read,
  sum(heap_blks_hit) AS heap_hit,
  round(sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read))::numeric, 4) AS ratio
FROM pg_statio_user_tables;

-- Dead tuples and vacuum stats
SELECT schemaname, relname, n_dead_tup, last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
WHERE n_dead_tup > 1000
ORDER BY n_dead_tup DESC;

-- Bloated indexes
SELECT
  schemaname, tablename, indexname,
  pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC
LIMIT 20;

-- Lock monitoring
SELECT pid, locktype, relation::regclass, mode, granted
FROM pg_locks
WHERE NOT granted;

-- EXPLAIN ANALYZE a query
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) SELECT ...;

-- Table bloat estimation
SELECT schemaname, tablename,
       pg_size_pretty(pg_total_relation_size(schemaname || '.' || tablename)) AS total,
       pg_size_pretty(pg_table_size(schemaname || '.' || tablename)) AS table_only,
       pg_size_pretty(pg_indexes_size(schemaname || '.' || tablename)) AS indexes
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname || '.' || tablename) DESC;
```

### MySQL

```sql
-- Active connections
SHOW PROCESSLIST;

-- Slow query log status
SHOW VARIABLES LIKE 'slow_query_log%';

-- Enable slow query log
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;

-- Table sizes
SELECT table_schema, table_name,
       ROUND((data_length + index_length) / 1024 / 1024, 2) AS size_mb
FROM information_schema.tables
WHERE table_schema = 'your_database'
ORDER BY (data_length + index_length) DESC;

-- Index usage
SELECT * FROM sys.schema_unused_indexes;

-- InnoDB buffer pool hit ratio
SHOW STATUS LIKE 'Innodb_buffer_pool_read%';

-- EXPLAIN a query
EXPLAIN ANALYZE SELECT ...;

-- Deadlock info
SHOW ENGINE INNODB STATUS;
```

### MongoDB

```javascript
// Current operations
db.currentOp({ "active": true, "secs_running": { "$gt": 5 } })

// Collection stats
db.collection.stats()

// Index usage
db.collection.aggregate([{ $indexStats: {} }])

// Explain a query
db.collection.find({ field: "value" }).explain("executionStats")

// Slow query log (profiler)
db.setProfilingLevel(1, { slowms: 100 })
db.system.profile.find().sort({ ts: -1 }).limit(10)

// Replica set status
rs.status()

// Server status
db.serverStatus()

// Connection pool info
db.serverStatus().connections
```

### DynamoDB (AWS CLI)

```bash
# Table description and key schema
aws dynamodb describe-table --table-name MyTable

# Consumed capacity
aws cloudwatch get-metric-statistics \
  --namespace AWS/DynamoDB \
  --metric-name ConsumedReadCapacityUnits \
  --dimensions Name=TableName,Value=MyTable \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-02T00:00:00Z \
  --period 3600 \
  --statistics Sum

# Throttled requests
aws cloudwatch get-metric-statistics \
  --namespace AWS/DynamoDB \
  --metric-name ThrottledRequests \
  --dimensions Name=TableName,Value=MyTable \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-02T00:00:00Z \
  --period 3600 \
  --statistics Sum

# Scan for table item count (use cautiously)
aws dynamodb scan --table-name MyTable --select COUNT
```

---

## Appendix E: Prompt Template for Local LLM Database Audit

Use the following prompt with a local LLM (or any AI assistant) to perform a database audit on your project.

```
You are a senior database engineer performing a thorough audit. I will provide you
with schema definitions, query samples, and configuration files. Evaluate them against
the checklist below and produce a report with:

1. **PASS** items: briefly confirm compliance.
2. **FAIL** items: describe the issue, its impact, and a specific fix.
3. **N/A** items: explain why the item does not apply.
4. **Priority ranking**: order FAIL items by severity (Critical, High, Medium, Low).

## Context
- Database engine: [PostgreSQL / MySQL / MongoDB / Firestore / DynamoDB]
- ORM/driver: [Prisma / Drizzle / TypeORM / Mongoose / raw driver]
- Scale: [rows/documents count, read/write ratio, concurrent users]
- Environment: [production / staging / development]

## Schema
<paste your schema here: SQL DDL, Prisma schema, Mongoose models, etc.>

## Sample Queries
<paste slow or critical queries, ORM code that generates queries>

## Configuration
<paste connection pool config, database config, relevant env vars (redact secrets)>

## Migration History
<paste recent migration files or summaries>

## Checklist Sections to Evaluate
[List the section numbers from the checklist, e.g., 1, 2, 3, 5, 8]

Produce the audit report in markdown format with a summary table at the top
showing pass/fail/na counts per section.
```

---

**Total checkpoints: 258**
