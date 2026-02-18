# MEMORY.md — Model Configuration Template

## Model Configuration

### Primary Models

| Model | Use Case | Cost | Speed |
|-------|----------|------|-------|
| `anthropic/claude-sonnet-4-5` | Default — content, analysis, multi-step tasks | Medium | Fast |
| `anthropic/claude-opus-4-6` | Complex code, debugging, architecture, audits | High | Slower |
| `anthropic/claude-codex` | Fallback, general tasks | Low | Fast |

### Model Selection Rules

1. **Sonnet** (default): Content generation, data processing, search, formatting, documentation
2. **Opus**: Code changes, debugging, refactoring, security audits, complex multi-file edits
3. **Codex**: Simple tasks, fallback when protection mode is active

## Protection Mode

### Configuration

```json
// memory/claude-usage-state.json
{
  "protection_mode": false,
  "weekly_cost": 0,
  "weekly_budget": 625,
  "threshold_percent": 50,
  "last_check": "2025-01-01T00:00:00Z",
  "weekly_reset_day": "monday",
  "weekly_reset_hour": 21,
  "timezone": "Europe/Paris"
}
```

### Behavior When Active

- **Force Sonnet** for all non-critical sub-agent tasks
- **Allow Opus** only for explicitly urgent/critical tasks from user
- **Alert user** when complex task forced to Sonnet (cost vs performance trade-off)

### Alert Thresholds

| Threshold | Action |
|-----------|--------|
| Daily cost > 2× average | ⚠️ Warning notification |
| Weekly > 50% of budget | 🛡️ Activate protection mode |
| Weekly > 80% of budget | 🚨 Urgent alert |
| Projection > budget | ⚠️ Projection warning |

## Budget Tracking

Track costs in daily memory files (`memory/YYYY-MM-DD.md`):

```markdown
## Claude Usage
- Tasks spawned: 5
- Models used: Sonnet ×3, Opus ×2
- Estimated cost: ~$XX
- Protection mode: inactive
```

## Skills Reference

- **Orchestration config**: `skills/openclaw-skill-orchestrator-config/`
- **Task router**: `skills/openclaw-skill-task-router/`
