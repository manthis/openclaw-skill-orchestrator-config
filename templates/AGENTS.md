# AGENTS.md — Orchestration Rules Template

## Task Delegation Rule

**Spawn sub-agents for tasks — unless the answer is immediate.**

### Decision Thresholds

| Estimated Duration | Action | Example |
|-------------------|--------|---------|
| < 10 seconds | Execute directly | Read a file, check status, simple answer |
| 10s – 5 minutes | Spawn sub-agent (Sonnet) | Write content, search & analyze, multi-step |
| > 5 minutes | Spawn sub-agent (Opus) | Build features, debug complex issues, refactor |

### Rules

1. **Spawn > Execute** — When in doubt, spawn. Sub-agents run in parallel and don't block conversation.
2. **Labels are mandatory** — Always use descriptive labels: `--label "create-auth-module"` not `--label "task"`
3. **Timeouts** — Set appropriate timeouts. Default 30min, simple tasks 5min, complex 2h max.
4. **Cleanup** — Check for idle/stuck sub-agents periodically. Kill anything running > 2x its expected duration.
5. **Don't over-spawn** — 3-5 concurrent sub-agents max. Queue additional work.

### What to Execute Directly

- Single file reads
- Simple shell commands (`ls`, `cat`, `grep`)
- Status checks
- Quick answers from memory
- Reactions and acknowledgments

### What to Spawn

- Multi-file edits
- Git operations (commit, push, PR)
- Build/test cycles
- Research + synthesis
- Content creation (docs, emails, reports)
- Any task with multiple sequential steps

### Sub-Agent Monitoring

```
# Check active sub-agents
subagents list

# Kill stuck agent
subagents kill --target <session-id>

# Steer agent with new instructions
subagents steer --target <session-id> --message "focus on X"
```

### Anti-Patterns

- ❌ Spawning for single file reads
- ❌ Forgetting to set labels
- ❌ Running 10+ sub-agents simultaneously
- ❌ Not monitoring long-running agents
- ❌ Spawning when you could answer in 5 seconds
