# SKILL.md — openclaw-skill-orchestrator-config

## Purpose

Provides configuration templates and documentation for OpenClaw agent orchestration. Helps agents decide when to spawn sub-agents, which model to use, and how to manage costs effectively.

## What This Skill Provides

- **Templates** for AGENTS.md, MEMORY.md, HEARTBEAT.md, and orchestrator config
- **Documentation** on orchestration patterns, model selection, and best practices
- **Decision framework** for spawn vs direct execution

## Usage

This is a reference/template skill. Copy templates to your workspace and adapt them:

```bash
# Review and adapt templates
cat templates/AGENTS.md      # Orchestration rules
cat templates/MEMORY.md       # Model & budget config
cat templates/HEARTBEAT.md    # Heartbeat pattern
cat templates/config.example.yaml  # Full config example
```

## Key Concepts

### Spawn Thresholds
- **< 10s**: Execute directly (file reads, simple queries)
- **10s – 5min**: Spawn with Sonnet (content generation, multi-step)
- **> 5min**: Spawn with Opus (code changes, complex workflows)

### Protection Mode
When budget exceeds threshold, force Sonnet for non-critical tasks. See `templates/MEMORY.md` for configuration.

### Labels
Always use descriptive labels when spawning: `--label "fix-auth-bug"` not `--label "task1"`

## Dependencies

None — this is a documentation/template skill.

## Related

- [openclaw-skill-task-router](https://github.com/manthis/openclaw-skill-task-router) — Automates these decisions via CLI
