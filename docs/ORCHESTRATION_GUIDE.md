# Orchestration Guide

## When to Spawn vs Execute Directly

### Decision Tree

```
Task received
│
├─ Can I answer in < 10 seconds?
│  ├─ YES → Execute directly
│  └─ NO ↓
│
├─ Does it involve multiple steps?
│  ├─ YES → Spawn sub-agent
│  └─ NO ↓
│
├─ Does it involve git/build/deploy?
│  ├─ YES → Spawn sub-agent (Opus)
│  └─ NO ↓
│
├─ Does it involve content creation?
│  ├─ YES → Spawn sub-agent (Sonnet)
│  └─ NO ↓
│
└─ Execute directly (probably simple enough)
```

### Concrete Examples

#### Execute Directly ✅
- "What's in MEMORY.md?" → Read file, respond
- "What time is it?" → Check clock, respond
- "List my sub-agents" → Run `subagents list`, respond
- "Acknowledge this" → React/respond immediately

#### Spawn with Sonnet 🔵
- "Write a summary of yesterday's activity" → Multi-file read + synthesis
- "Search for restaurants near me" → Web search + formatting
- "Create a new memory file for today" → Template + write + confirm
- "Analyze this CSV and give insights" → Parse + compute + report

#### Spawn with Opus 🟣
- "Create a new skill and publish to GitHub" → Many files + git + tests
- "Debug why the API is failing" → Read logs + trace + fix + test
- "Refactor the authentication module" → Multi-file edit + tests
- "Audit the codebase for security issues" → Deep analysis + report

### Anti-Patterns

#### Over-Spawning ❌
```
User: "Read HEARTBEAT.md"
Bad:  Spawn sub-agent to read one file
Good: Read it directly, respond in 2 seconds
```

#### Under-Spawning ❌
```
User: "Create 6 skills, test them, and push to GitHub"
Bad:  Try to do everything in the main session (blocks conversation)
Good: Spawn sub-agent(s) for the heavy work, stay available for chat
```

#### Missing Labels ❌
```
Bad:  sessions_spawn --task "..." --label "task1"
Good: sessions_spawn --task "..." --label "create-auth-skill"
```

#### No Timeout ❌
```
Bad:  Spawn with no timeout → agent runs forever
Good: Set timeout based on expected duration (1.5-2× estimate)
```

## Parallel vs Sequential

### Parallel (independent tasks)
```
Task: "Create skill A and skill B"
→ Spawn agent-1 --label "create-skill-a"
→ Spawn agent-2 --label "create-skill-b"
Both run simultaneously
```

### Sequential (dependent tasks)
```
Task: "Build the app, then deploy it"
→ Spawn agent-1 --label "build-and-deploy"
   (agent handles sequencing internally)
```

### Hybrid
```
Task: "Research topic X, write article, then publish"
→ Spawn agent-1 --label "research-topic-x"
→ When done: Spawn agent-2 --label "write-and-publish-article"
```
