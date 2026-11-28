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
    └── durable-workflows-and-agents/
        └── SKILL.md                     # Idempotency, bounded loops, checkpoints, HITL breakpoints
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
