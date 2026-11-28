---
name: database-and-migrations
description: >-
  Use when designing schemas, writing database migrations (Alembic, Laravel,
  Prisma, SQL), optimizing queries/indexes, configuring connection pools, or
  managing vector/document stores (Weaviate, MongoDB) safely in production.
---

# Database Design, Queries & Zero-Downtime Migrations

## 1. Zero-Downtime Migrations (Expand & Contract)
Never couple destructive schema changes with application cutovers in a single deploy:
- **Expand**: Add new nullable columns, tables, or indexes first (using concurrent/online index creation where supported so writes are not locked).
- **Backfill & dual-write**: Backfill existing rows in bounded batches with throttling; dual-write while old and new app versions overlap.
- **Contract**: Switch reads to the new schema, enforce `NOT NULL` / constraints, and drop legacy columns or tables in a later release.
- Always inspect generated migration files (Alembic, Laravel, Prisma) before applying—verify down/rollback behavior and lock impact on large tables.

## 2. Query & Index Discipline
- Eliminate **N+1 queries** at the repository boundary using explicit eager loading (SQLAlchemy `selectinload`/`joinedload`, Eloquent `with()`, Prisma `include`).
- Design composite indexes using the leftmost-prefix rule: equality columns first, then range/sort columns; avoid redundant single-column indexes already covered by a composite prefix.
- Prefer **keyset/cursor pagination** over deep `OFFSET` for growing tables, and select only the columns required for the DTO/view.

## 3. Integrity, Transactions & Connection Pooling
- Enforce critical invariants at the database level (`UNIQUE`, `FOREIGN KEY`, `CHECK`, partial indexes)—application checks alone race under concurrency.
- Size connection pools intentionally for worker concurrency (e.g., Celery prefork workers, PHP-FPM, serverless Postgres/Neon pools) and always close/return sessions cleanly.
- Keep transactions short and local to DB work; never hold transactions open across HTTP, LLM, or broker calls.

## 4. Vector & Document Store Hygiene
- **Vector DBs (Weaviate / pgvector / Qdrant)**: Version collection/index schemas, store deterministic source IDs, tenant IDs, and content hashes as filterable metadata, upsert idempotently, and support clean re-indexing when chunking or embedding models change.
- **Document DBs (MongoDB)**: Keep embedded arrays bounded, index every production query/sort predicate, and validate document schemas at the boundary.

## 5. Verification
- Run migrations cleanly against a fresh database and verify rollback where applicable.
- Check query plans (`EXPLAIN` / `EXPLAIN ANALYZE`) on hot paths and assert bounded query counts in integration tests to catch N+1 regressions.
