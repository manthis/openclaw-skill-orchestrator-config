# Orchestration Examples

## Example 1: Creating Multiple Skills

**User request:** "Create 6 new OpenClaw skills and publish them on GitHub"

**Decision:**
- Duration: > 30 minutes
- Complexity: High (many files, git ops, testing)
- Model: Opus

**Execution:**
```
# Option A: Single agent for all 6
sessions_spawn --task "Create 6 skills: [list]..." --model opus --label "create-6-skills" --timeout 7200

# Option B: Parallel agents (if skills are independent)
sessions_spawn --task "Create skill-A..." --model opus --label "create-skill-a" --timeout 1800
sessions_spawn --task "Create skill-B..." --model opus --label "create-skill-b" --timeout 1800
# ... etc (max 5 concurrent)
```

## Example 2: Daily Briefing Email

**User request:** "Send my daily briefing"

**Decision:**
- Duration: 1-3 minutes
- Complexity: Medium (gather data, format, send)
- Model: Sonnet

**Execution:**
```
sessions_spawn --task "Compile daily briefing: check calendar, emails, weather. Format and send." --model sonnet --label "daily-briefing" --timeout 300
```

## Example 3: Quick File Check

**User request:** "What's in HEARTBEAT.md?"

**Decision:**
- Duration: < 5 seconds
- Complexity: Trivial
- Model: Current (no spawn)

**Execution:**
```
# Execute directly — no sub-agent needed
Read HEARTBEAT.md → respond with contents
```

## Example 4: Code Debugging

**User request:** "The login endpoint returns 500, can you fix it?"

**Decision:**
- Duration: 10-30 minutes
- Complexity: High (read logs, trace, fix, test)
- Model: Opus

**Execution:**
```
sessions_spawn --task "Debug login endpoint 500 error: check logs, trace issue, fix, test" --model opus --label "fix-login-500" --timeout 1800
```

## Example 5: Research + Summary

**User request:** "Research the latest trends in AI agents and give me a summary"

**Decision:**
- Duration: 5-10 minutes
- Complexity: Medium (web search, synthesis)
- Model: Sonnet

**Execution:**
```
sessions_spawn --task "Research latest AI agent trends: web search, compile findings, write summary" --model sonnet --label "research-ai-agents" --timeout 600
```

## Example 6: Protection Mode Active

**User request:** "Refactor the authentication module"

**Decision:**
- Normal: Opus (complex code task)
- Protection mode: Force Sonnet (unless user says urgent)

**Execution:**
```
# Check protection mode
jq -r '.protection_mode' memory/claude-usage-state.json
# → true

# Inform user
"⚠️ Protection mode is active. I'll use Sonnet instead of Opus for this refactoring.
Quality may be slightly lower. Say 'use opus' if this is critical."

# Spawn with Sonnet
sessions_spawn --task "Refactor auth module..." --model sonnet --label "refactor-auth" --timeout 1800
```

## Example 7: Hybrid Parallel + Sequential

**User request:** "Build the frontend, build the backend, then deploy both"

**Decision:**
- Frontend + Backend: Parallel (independent)
- Deploy: Sequential (depends on both builds)

**Execution:**
```
# Phase 1: Parallel builds
sessions_spawn --task "Build frontend..." --model opus --label "build-frontend" --timeout 1800
sessions_spawn --task "Build backend..." --model opus --label "build-backend" --timeout 1800

# Phase 2: Wait for both, then deploy
# (Monitor sub-agents, spawn deploy when both complete)
sessions_spawn --task "Deploy frontend and backend..." --model sonnet --label "deploy-both" --timeout 600
```
