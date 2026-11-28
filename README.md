# agent-skills

Personal Antigravity global engineering rules and domain-specific skills.

## Repository Structure

```text
agent-skills/
├── rules/
│   └── GEMINI.md                        # Always-on global engineering standards
└── skills/
    ├── backend-architecture/
    │   └── SKILL.md                     # Layered MVC / DI / DTO / Controller-Service-Repository
    ├── database-and-migrations/
    │   └── SKILL.md                     # Zero-downtime migrations, N+1/index hygiene, pooling, vector DBs
    ├── docker-and-production-ops/
    │   └── SKILL.md                     # Multi-stage builds, non-root, healthchecks, observability
    ├── durable-workflows-and-agents/
    │   └── SKILL.md                     # Idempotency, bounded loops, checkpoints, HITL breakpoints
    ├── event-driven-and-messaging/
    │   └── SKILL.md                     # Outbox pattern, versioned events, Kafka/RabbitMQ, DLQs
    ├── ml-and-cv-pipelines/
    │   └── SKILL.md                     # Dataset splits, bbox invariants, ONNX parity, inference serving
    ├── nextjs-react-engineering/
    │   └── SKILL.md                     # Server/Client boundaries, waterfalls, hydration, actions
    └── security-and-auth-review/
        └── SKILL.md                     # IDOR/BOLA prevention, webhooks, presigned uploads, AI safety
```

## How Antigravity Discovers These by Default

- **Skills** are registered via `~/.gemini/config/skills.json`:
  ```json
  {
    "entries": [
      {
        "path": "~/Work/Code/agent-skills/skills"
      }
    ]
  }
  ```
  Antigravity scans `~/Work/Code/agent-skills/skills` one level deep at session startup and loads skill metadata (`name` + `description`) via progressive disclosure, reading the full `SKILL.md` on demand when a task matches.
- **Global Rule** (`rules/GEMINI.md`) is symlinked at `~/.gemini/config/GEMINI.md`, so its standards are active in every session.

## Adding a New Skill

Create `skills/<skill-name>/SKILL.md` with YAML frontmatter (`name` and `description`). Antigravity will automatically discover it on the next session without editing `skills.json`.

## Pushing to GitHub

```bash
git remote add origin <repo-url>
git push -u origin main
```
