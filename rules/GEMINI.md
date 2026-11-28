# Core Engineering Standards

## Design & Simplicity
- Write simple, concise, low-verbosity code. Avoid dead code, speculative abstractions, boilerplate wrappers, and unnecessary dependencies.
- Keep solutions adaptable and extensible: separate pure domain logic from I/O and framework glue, program to interfaces at boundaries, and isolate side effects.
- Apply classic design patterns (Strategy, Factory, Adapter, Repository, Dependency Injection, Observer) only where they create genuine extension seams or decouple volatility—never for ceremony.
- Prefer composition over inheritance, explicit dependencies over hidden globals, and fail-fast validation at system boundaries.

## Craft & Thoughtfulness
- Match existing repository conventions first; introduce new patterns only when justified by real complexity or greenfield design.
- Design APIs, schemas, and module boundaries for future evolution (clear contracts, explicit versioning/extension points, minimal coupling).
- Surface non-obvious trade-offs concisely before committing to irreversible architectural choices.

## Verification
- Never declare work complete without running the relevant build, lint, or test commands after the final edit and verifying the actual output.
