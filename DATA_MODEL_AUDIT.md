You are performing a comprehensive database schema and data model audit of this
repository. Systematically analyze the schema definitions, migrations, ORM
models, queries, and actual usage patterns in the application code, then
produce a structured report covering the following dimensions:

1. **Schema Correctness & Data Integrity**
   - Missing or misconfigured primary keys, foreign keys, and unique constraints
   - Nullable columns that should be NOT NULL (and vice versa)
   - Wrong or imprecise data types (TEXT for enums, FLOAT for money, TIMESTAMP
     without timezone, VARCHAR with arbitrary lengths)
   - Missing CHECK constraints for invariants enforced only in application code
   - Orphaned rows possible due to missing ON DELETE / ON UPDATE behavior
   - Implicit assumptions (e.g., "status is always one of these five strings")
     that aren't constrained at the database level

2. **Normalization & Modeling**
   - Denormalization that causes update anomalies vs. denormalization that is
     legitimately performance-motivated (distinguish them)
   - Missing normalization — repeated groups, embedded lists in JSON that
     should be relational, multi-valued columns
   - Over-normalization that forces excessive joins for common reads
   - Polymorphic associations, EAV patterns, or "god tables" that should be
     restructured
   - Missing join tables or improperly modeled many-to-many relationships
   - Natural vs. surrogate key choices and their downstream consequences

3. **Indexing Strategy**
   - Missing indexes on foreign keys (common silent performance killer)
   - Missing indexes on columns used in WHERE, ORDER BY, GROUP BY, and JOIN
     predicates — cite the specific queries that would benefit
   - Composite index opportunities and correct column ordering (selectivity,
     equality-before-range)
   - Covering index opportunities where a query could be satisfied from the
     index alone
   - Redundant or overlapping indexes that cost write performance without
     adding read value
   - Partial indexes for queries that always filter by a specific condition
   - Expression/functional indexes for queries that filter on computed values
   - Index types beyond B-tree where appropriate (GIN for JSONB/full-text/
     arrays, BRIN for time-series, hash where relevant)

4. **Query & Access Pattern Efficiency**
   - N+1 query patterns introduced by ORM usage
   - SELECT * where narrow projections would dramatically reduce I/O
   - Queries doing work in the application that the database should do, and
     vice versa
   - Missing pagination, unbounded result sets, missing LIMIT on admin queries
   - Expensive operations (DISTINCT, ORDER BY on unindexed columns, OFFSET on
     large tables) that indicate a modeling or indexing gap
   - Opportunities for materialized views, generated columns, or precomputed
     aggregates

5. **Scalability & Growth Readiness**
   - Tables that will grow unboundedly without a partitioning, archival, or
     retention strategy
   - Hot rows / hot partitions (counters, single-row toggles, sequential IDs
     on write-heavy tables)
   - Integer PK types that will exhaust (INT vs BIGINT on high-volume tables)
   - Missing soft-delete or audit trail patterns where they're needed
   - Time-series or append-only data modeled as mutable tables

6. **Transactions, Concurrency & Consistency**
   - Missing or incorrect transaction boundaries in the application code
   - Read-modify-write patterns without optimistic locking or row locks
   - Isolation level assumptions that don't match the default
   - Long-running transactions that will cause lock contention or bloat
   - Race conditions possible on UPSERT, counter increments, or uniqueness
     enforcement done in app code instead of the DB

7. **Migrations & Schema Evolution**
   - Migrations that will lock tables unsafely in production (adding NOT NULL
     columns with defaults on large tables, missing CONCURRENTLY on index
     creation, renaming columns in a single step)
   - Irreversible migrations with no down path
   - Schema drift between migrations and live models
   - Missing migration hygiene (no seed data strategy, no way to reproduce
     production schema locally)

8. **Security & Data Governance**
   - PII or sensitive fields stored without encryption, hashing, or access
     controls
   - Overly broad database roles and grants
   - Missing row-level security where multi-tenancy demands it
   - Logs or error paths that will leak sensitive column values
   - Retention and deletion requirements (GDPR, CCPA) the schema can't satisfy

9. **Observability & Operability**
   - Missing created_at / updated_at / actor columns for debugging and audit
   - No soft-delete or tombstones where recovery would be valuable
   - Lack of instrumentation — slow query logging, pg_stat_statements,
     equivalent for the DB in use
   - Missing health signals (sequence exhaustion, table bloat, index bloat,
     replication lag)

10. **ORM & Application Layer Fit**
    - Cases where the ORM is generating pathological SQL
    - Application-level validation duplicating (or contradicting) database
      constraints
    - Lazy loading defaults causing surprise N+1s
    - Eager loading defaults fetching far more than needed
    - Connection pool sizing and lifecycle issues visible from the code

For each finding:
- Cite the specific table, column, migration file, model, or query (with file
  and line number)
- Explain WHY it's a problem — the concrete failure mode, not just "best
  practice says otherwise"
- Quantify the impact where possible (estimated row count, query frequency,
  lock duration, storage overhead)
- Provide a concrete fix: the exact DDL, index definition, migration
  strategy, or model change — including a safe rollout plan for production
- Flag whether the fix is safe to apply online or requires downtime /
  maintenance window

Start by mapping the schema: enumerate every table, its row count order of
magnitude (inferred from code, seeds, or stated volume), its relationships,
and the top 10 queries hitting it (inferred from the application code). Only
then dive into individual findings. Prioritize by severity: Critical (data
loss, corruption, security) → High (production-breaking performance or
availability) → Medium (significant inefficiency or risk) → Low (cleanup
and hygiene).