---
name: security-and-auth-review
description: >-
  Use when implementing or auditing authentication, authorization, payments,
  webhooks, file uploads, multi-tenant APIs, or AI agent tool permissions—and
  before shipping security-sensitive changes.
---

# Security & Auth Review

## 1. Authentication & Authorization (Prevent IDOR / BOLA)
- Verify **both** authentication (who is calling) and **object/tenant-level authorization** (whether they own or may act on this specific resource ID) on every read, mutation, and delete path—never trust client-supplied `user_id` or `tenant_id` without checking session ownership.
- Hash passwords with Argon2id or bcrypt; compare tokens, API keys, and webhook HMACs using constant-time comparison (`hmac.compare_digest` / `crypto.timingSafeEqual`).
- Use short-lived access tokens, rotated refresh tokens, and hardened session cookies (`HttpOnly`, `Secure`, `SameSite=Lax` or `Strict`).

## 2. Input, Webhook & File Upload Boundaries
- Use parameterized queries / ORM bindings exclusively—never concatenate untrusted input into SQL, shell commands, or template engines.
- Verify cryptographic webhook signatures (e.g., Stripe, GitHub) against the **raw** request body and enforce timestamp tolerance + event-ID deduplication to stop replay attacks.
- For file uploads and S3 presigned URLs: validate allowlisted MIME types and max byte size server-side, generate opaque random storage keys (never trust raw filenames/paths), block path traversal, and keep buckets private by default.

## 3. SSRF, XSS & AI Agent Safety
- Validate and restrict outbound requests triggered by user-supplied URLs: block loopback, link-local, RFC 1918 private networks, and cloud metadata IPs (`169.254.169.254`).
- Treat retrieved documents, web pages, emails, and user inputs in LLM/agent pipelines as **untrusted data**: enforce least-privilege tool schemas, validate all tool arguments server-side, and require explicit human approval before destructive or external side effects.
- Enforce strict CORS allowlists (never wildcard `*` with credentials), standard security headers, and rate limiting on auth, OTP, webhook, and expensive AI/compute endpoints.

## 4. Secrets & Error Hygiene
- Never commit secrets, `.env` files, private keys, or credentials to git; scrub secrets, tokens, and PII from logs and error trackers.
- Return generic, typed error responses externally—never expose stack traces, SQL fragments, or internal hostnames.

## 5. Verification
- Write negative authorization tests (User B attempting to read/modify User A's resource must return `403`/`404`).
- Test invalid/missing webhook signatures and oversized/disallowed upload types.
- Audit the git diff for hardcoded secrets, unsafe sinks (`eval`, shell interpolation, raw SQL, `dangerouslySetInnerHTML`), and missing auth middleware.
