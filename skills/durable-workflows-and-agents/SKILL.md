---
name: durable-workflows-and-agents
description: >-
  Use when designing or implementing agentic AI workflows, tool-calling loops,
  background job runners (such as Celery, BullMQ, Dramatiq, or Temporal), or
  async pipelines requiring idempotency, bounded loops, checkpoints, and
  human-in-the-loop breakpoints.
---

# Durable Workflows, Background Workers & Agentic AI

Design every agent loop and background worker assuming crashes, duplicate deliveries, partial failures, and timeouts will happen in production.

## 1. Idempotency by Default
- Require a deterministic **idempotency key** for every side-effecting job or tool call (writes, payments, notifications, external API mutations).
- Enforce deduplication at the persistence layer (unique constraints, upsert semantics, or an idempotency ledger table)—never rely solely on in-memory checks.
- Model workflow lifecycle as an explicit state machine with atomic **compare-and-swap** transitions (`WHERE id = ? AND state = 'PENDING'`) so duplicate workers cannot double-execute.
- Separate pure/compute steps (LLM calls, planning, transformations) from side-effecting steps (DB writes, external APIs) so retries remain safe.

## 2. Bounded Loops & Failure Control
- Never ship an unbounded agent or retry loop. Enforce hard caps on every loop: `max_iterations`, wall-clock `timeout`, and (for LLM agents) `max_tokens` / cost budget.
- Implement **cycle and stall detection** (detect repeated identical tool calls/arguments or zero-progress turns) and exit cleanly with a structured terminal status rather than spinning.
- Classify errors explicitly into **retryable** (timeouts, 429s, transient 5xx, network drops) vs. **terminal** (4xx validation errors, auth failures, schema mismatches).
- Retry only retryable errors with capped exponential backoff + jitter; route exhausted or poisoned jobs to a **Dead-Letter Queue (DLQ)** with full diagnostic context.

## 3. Checkpoints, Resumability & Breakpoints
- Persist a durable **checkpoint** after each completed step or tool call (step index, inputs, outputs, state version) so crashed or interrupted runs resume cleanly instead of restarting from scratch.
- Place explicit **breakpoints / human-in-the-loop (HITL) gates** before irreversible, high-impact, or external side effects (deletions, financial actions, production deploys, bulk messaging): persist paused state, expose a clear approval payload, and resume only on explicit approval or rejection.
- Record structured, append-only **execution traces** (run ID, step ID, tool/task name, inputs, outputs, latency, token usage, error class) for deterministic replay and post-mortem debugging.

## 4. Background Runner Hygiene (Celery / Queues)
- Pass lightweight entity IDs and version tokens in queue payloads—never fat mutable blobs or secrets.
- Enable `acks_late` (acknowledge after completion) with broker visibility timeouts comfortably exceeding the hard task time limit, and handle `SIGTERM` for graceful shutdown.
- Set explicit soft and hard time limits per task, isolate slow/heavy queues from latency-sensitive queues, and enforce concurrency/rate limits against downstream dependencies.

## 5. Verification
- **Duplicate delivery test**: Running the same job/step twice with the same idempotency key produces exactly one side effect.
- **Crash-and-resume test**: Simulating failure mid-workflow resumes from the last checkpoint without duplicating prior side effects.
- **Loop termination test**: Hitting `max_iterations` or a repeated-action cycle terminates cleanly with a terminal status and recorded trace.
