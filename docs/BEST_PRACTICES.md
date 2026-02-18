# Best Practices

## Timeouts

### Setting Timeouts

| Task Type | Recommended Timeout | Example |
|-----------|-------------------|---------|
| Simple (file ops, formatting) | 5 minutes | Format a document |
| Medium (search, analysis) | 15 minutes | Research a topic |
| Complex (code, multi-step) | 30 minutes | Create a feature |
| Heavy (build, deploy, audit) | 60-120 minutes | Full codebase audit |

**Rule of thumb**: Set timeout to 2× your estimated duration.

### Handling Timeouts

1. Check sub-agent logs for progress
2. If making progress → extend or re-spawn
3. If stuck → kill and re-approach

## Labels

### Good Labels
```
create-auth-module
fix-login-bug
write-api-docs
deploy-staging
audit-dependencies
research-caching-options
```

### Bad Labels
```
task1
test
tmp
do-stuff
agent
work
```

### Label Convention
- Use kebab-case: `create-new-skill`
- Be specific: `fix-cors-header` not `fix-bug`
- Include action: `write-`, `fix-`, `create-`, `audit-`, `deploy-`

## Cleanup

### Periodic Cleanup (every heartbeat)
```
1. List all sub-agents
2. For each agent:
   - Running > 2× expected? → Check logs, consider killing
   - Completed? → Note results, clean up
   - Failed? → Log error, retry if appropriate
```

### Resource Management
- **Max 5 concurrent agents** — Queue additional work
- **Kill idle agents** — If no progress in 10+ minutes
- **Don't re-spawn blindly** — Understand why it failed first

## Communication Patterns

### Status Updates
When spawning long tasks, inform the user:
```
"I've started working on X. This should take ~15 minutes. 
I'll let you know when it's done."
```

### Completion Reports
When a sub-agent finishes:
```
"✅ Task X completed:
- Created 5 files
- Pushed to GitHub
- Tests passing
[Link/details if relevant]"
```

### Failure Reports
When a sub-agent fails:
```
"❌ Task X failed:
- Error: [brief description]
- Attempted: [what was tried]
- Suggestion: [next steps]"
```

## Common Mistakes

1. **Spawning for trivial tasks** — Reading one file doesn't need a sub-agent
2. **Not setting timeouts** — Agents can run indefinitely
3. **Ignoring protection mode** — Always check before spawning Opus
4. **Poor labels** — Makes it impossible to track what's running
5. **Too many agents** — Diminishing returns past 3-5 concurrent
6. **Not logging decisions** — Future you needs to know why you chose Opus over Sonnet
