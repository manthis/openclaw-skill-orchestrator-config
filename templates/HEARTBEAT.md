# HEARTBEAT.md — Heartbeat Pattern Template

## Periodic Checks

On each heartbeat, rotate through these checks (2-4 times per day):

### Priority Checks
- [ ] **Sub-agent health** — Any stuck/idle agents? Kill if running > 2× expected duration
- [ ] **Protection mode** — Check `memory/claude-usage-state.json`, adjust model selection

### Standard Checks (rotate)
- [ ] **Email** — Urgent unread messages?
- [ ] **Calendar** — Events in next 24-48h?
- [ ] **Notifications** — Mentions, alerts?

### Background Maintenance (when idle)
- [ ] **Memory cleanup** — Review recent daily files, update MEMORY.md
- [ ] **Git status** — Any uncommitted work in projects?
- [ ] **Documentation** — Anything outdated?

## Tracking

Update `memory/heartbeat-state.json`:

```json
{
  "lastChecks": {
    "subagents": null,
    "protection_mode": null,
    "email": null,
    "calendar": null
  }
}
```

## Quiet Hours

- **23:00 – 08:00**: HEARTBEAT_OK unless urgent
- **During active conversation**: Skip non-critical checks
- **Just checked < 30 min ago**: HEARTBEAT_OK
