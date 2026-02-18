# Model Selection Guide

## Available Models

| Model | Identifier | Strengths | Cost | Speed |
|-------|-----------|-----------|------|-------|
| **Sonnet** | `anthropic/claude-sonnet-4-5` | Balanced, good at content & analysis | $$ | Fast |
| **Opus** | `anthropic/claude-opus-4-6` | Best at code, complex reasoning, architecture | $$$$ | Slower |
| **Codex** | `anthropic/claude-codex` | General purpose, cost-effective | $ | Fast |

## Selection Criteria

### Use Sonnet When:
- Writing documentation or content
- Analyzing data or files
- Multi-step but straightforward tasks
- Search and synthesis
- Formatting and organizing
- Any task during protection mode (default)

### Use Opus When:
- Writing or modifying complex code
- Debugging subtle issues
- Security audits
- Architecture decisions
- Multi-file refactoring
- Tasks requiring deep reasoning
- Creating new skills or tools

### Use Codex When:
- Simple general tasks
- As fallback when other models unavailable
- Cost-sensitive non-critical work
- Quick prototyping

## Cost vs Performance Matrix

```
Performance ↑
    │
    │  ★ Opus
    │       (best quality, highest cost)
    │
    │     ★ Sonnet
    │        (good balance)
    │
    │  ★ Codex
    │    (cost-effective)
    │
    └──────────────────→ Cost
```

### Cost Estimates (relative)

| Model | Input Cost | Output Cost | Typical Task Cost |
|-------|-----------|-------------|-------------------|
| Sonnet | 1× | 1× | $0.01 – $0.10 |
| Opus | 5× | 5× | $0.05 – $0.50 |
| Codex | 0.5× | 0.5× | $0.005 – $0.05 |

## Protection Mode Behavior

### Normal Mode
- Select model based on task complexity
- Opus for code/complex, Sonnet for everything else

### Protection Mode Active
- **Default**: Force Sonnet for all tasks
- **Override**: Only for explicitly critical/urgent tasks from user
- **Warning**: Alert when complex task forced to use Sonnet

### Decision Override

```
Protection mode ON + Complex task:

1. Check: Is this explicitly marked urgent by user?
   ├─ YES → Use Opus (with cost warning)
   └─ NO → Use Sonnet (with quality warning)

2. Log the decision in daily memory file
```

## Model Switching During Tasks

Sub-agents use the model they were spawned with. To change:

1. Kill the current sub-agent
2. Re-spawn with the desired model
3. Provide context from the previous attempt

Avoid switching mid-task — it's expensive and loses context.
