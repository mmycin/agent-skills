---
name: backend-architecture
description: >-
  Use when designing, building, or refactoring backend APIs, microservices, or
  server applications to enforce clean Spring-grade layered architecture (MVC,
  Controller-Service-Repository, Dependency Injection, and DTO boundaries) in
  any backend language.
---

# Backend Architecture Standards

Apply these layered architecture principles idiomatically in the project's language (Java/Spring, Go, Rust, Python, TypeScript, etc.)—clean, minimal, and extensible without ceremony.

## 1. Strict Layered Separation (Controller → Service → Repository)
- **Controller / Transport Layer**: Own HTTP/gRPC/CLI routing, request parsing, boundary validation, auth context extraction, and DTO mapping only. Never place business logic or direct database queries in controllers.
- **Service / Application Layer**: Own business rules, domain invariants, orchestration, authorization checks, and transaction boundaries. Operate on domain models/commands, never raw HTTP request/response types.
- **Repository / Persistence Layer**: Own data access, queries, and ORM/SQL mapping only. Expose clean persistence interfaces (ports) without leaking storage-specific exceptions or business rules upward.

## 2. Dependency Injection & Inversion of Control
- Use **constructor injection** against interfaces/protocols/traits at layer boundaries (e.g., Controller depends on a `UserService` interface; Service depends on a `UserRepository` interface and external client ports).
- Wire concrete implementations exclusively in the composition root / DI container (`@Configuration`, `main`, container module). Avoid hidden singletons, service locators, and hard-wired concretes inside business logic.

## 3. DTO & Model Boundaries
- Strictly separate **Request DTOs**, **Response DTOs**, **Domain Models**, and **Persistence Entities**.
- Never expose database entities directly in API responses or bind untrusted payloads directly onto persistence models.
- Validate inputs fail-fast at the API boundary (schema/annotation validation) and enforce business invariants inside the domain/service layer.
- Keep mapping explicit via dedicated mappers or factory methods so internal schema changes never silently break external contracts.

## 4. Extensible Design Patterns
- Apply patterns only where they isolate real variation or future growth: **Strategy** for swappable policies/providers, **Factory** for complex domain construction, **Adapter** around third-party APIs, **Decorator** for cross-cutting concerns (caching, metrics, retries).
- Keep dependencies pointing inward toward domain logic so frameworks, transports, and storage backends remain replaceable.

## 5. Production Hygiene
- **Centralized error handling**: Map domain and application exceptions to consistent, typed error envelopes (e.g., RFC 9457 Problem Details: code, message, correlation ID) in one global handler/middleware—never leak stack traces or raw DB errors.
- **Transactions**: Define explicit transaction boundaries at the service layer; keep transactions short and never hold DB transactions open across remote network calls.
- **API contracts**: Standardize pagination, filtering, sorting, and idempotent write semantics; use strongly typed config validated at startup.
- **Observability**: Emit structured logs carrying request/correlation IDs; never log secrets or PII.

## 6. Verification
- Audit layer direction: confirm zero Controller → Repository shortcuts, zero Repository → Service imports, and zero HTTP transport types inside Services.
- Run service unit tests against faked/mocked repository ports, plus controller/integration tests and the project's build/linter after final edits.
