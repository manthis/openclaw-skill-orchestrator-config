# openclaw-skill-orchestrator-config

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![OpenClaw Skill](https://img.shields.io/badge/OpenClaw-Skill-blue.svg)](https://github.com/manthis/openclaw-skill-orchestrator-config)

Configuration templates and documentation for OpenClaw agent orchestration — when to spawn sub-agents, which model to use, and how to manage costs.

## Quick Start

```bash
# Clone into your OpenClaw skills directory
git clone https://github.com/manthis/openclaw-skill-orchestrator-config.git ~/.openclaw/workspace/skills/openclaw-skill-orchestrator-config

# Copy templates to your workspace (adapt as needed)
cp templates/AGENTS.md ~/.openclaw/workspace/AGENTS.md
cp templates/MEMORY.md ~/.openclaw/workspace/MEMORY.md
cp templates/HEARTBEAT.md ~/.openclaw/workspace/HEARTBEAT.md
```

## What's Inside

### Templates

| File | Purpose |
|------|---------|
| `templates/AGENTS.md` | Orchestration rules: when to spawn vs execute directly |
| `templates/MEMORY.md` | Model configuration, protection mode, budget tracking |
| `templates/HEARTBEAT.md` | Heartbeat pattern for periodic checks |
| `templates/config.example.yaml` | Example orchestrator configuration |

### Documentation

| File | Purpose |
|------|---------|
| `docs/ORCHESTRATION_GUIDE.md` | Decision tree for spawning sub-agents |
| `docs/MODEL_SELECTION.md` | Opus vs Sonnet vs Codex criteria |
| `docs/BEST_PRACTICES.md` | Timeouts, labels, cleanup patterns |
| `docs/EXAMPLES.md` | Real-world orchestration examples |

## Core Principles

1. **Spawn > Execute** — Delegate multi-step tasks to sub-agents
2. **Direct for trivial** — Simple reads/checks don't need sub-agents
3. **Cost-aware** — Use protection mode to cap spending
4. **Clean up** — Always monitor and terminate idle sub-agents

## Decision Quick Reference

| Task Duration | Action | Model |
|--------------|--------|-------|
| < 10 seconds | Execute directly | Current model |
| 10s – 5 min | Spawn sub-agent | Sonnet |
| > 5 min / complex | Spawn sub-agent | Opus |
| Fallback / general | Spawn sub-agent | Codex |

## Related Skills

- [openclaw-skill-task-router](https://github.com/manthis/openclaw-skill-task-router) — CLI tool that automates the decision logic

## License

MIT
