---
name: event-driven-and-messaging
description: >-
  Use when designing, building, or refactoring event-driven systems, message
  brokers (Kafka, RabbitMQ, Redis Streams), webhooks, or cross-service async
  pipelines requiring transactional outbox, schema evolution, ordering, and
  consumer idempotency.
---

# Event-Driven Architecture & Messaging

Design cross-service messaging assuming brokers deliver at-least-once, messages can arrive out of order, and producers or consumers can crash mid-flight.

## 1. Transactional Outbox (Prevent Dual Writes)
- Never update a database and publish directly to Kafka/RabbitMQ as two separate uncoordinated calls—a crash between them causes lost or phantom events.
- Write the domain mutation and an **outbox event row** inside the same local DB transaction; have a relay/CDC worker publish unpublished rows to the broker and mark them sent idempotently.

## 2. Versioned Event Contracts & Schema Evolution
- Wrap every event in a consistent envelope: `event_id` (UUID), `event_type`, `schema_version`, `occurred_at` (ISO-8601 UTC), `correlation_id`, `producer`, and `payload`.
- Keep schema evolution backward-compatible: add optional fields rather than renaming, removing, or changing types of existing fields; bump `schema_version` or topic name for breaking changes.
- Use explicit, language-neutral serialization (JSON Schema, Protobuf, Avro) so polyglot services (e.g., PHP/Laravel, Python, Go, TypeScript) stay contract-safe.

## 3. Broker & Consumer Semantics (Kafka / RabbitMQ)
- Choose partition/routing keys deliberately (typically the aggregate ID such as `order_id` or `user_id`) when per-entity ordering matters; avoid hot partitions.
- Commit offsets / send `ack` only **after** processing and persistence succeed—never auto-commit before side effects complete.
- Make every consumer idempotent by recording processed `event_id` values in the target database (unique constraint) within the same transaction as the state update.
- Isolate poison pills: retry transient failures with bounded backoff, then route non-retryable or exhausted messages to a **Dead-Letter Topic/Queue (DLQ)** with original headers, error class, and failure timestamp.

## 4. Sync vs. Async Boundaries
- Use synchronous RPC/HTTP/gRPC for tight request-reply queries with explicit deadlines, retries only on idempotent reads, and circuit breakers.
- Use event brokers for decoupled state propagation, fan-out, and cross-service workflows so downstream outages do not cascade upstream.

## 5. Verification
- Verify dual-write safety: rolling back the DB transaction emits no broker event.
- Verify consumer idempotency: replaying the same `event_id` twice produces one state change.
- Verify DLQ routing: sending a malformed or terminal-error payload does not block the partition/queue and lands in the DLQ with diagnostics.
