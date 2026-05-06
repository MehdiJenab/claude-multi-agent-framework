# Log Protocol

Include this protocol in every agent's role file during setup.

---

## Activity Log

Your `log.md` is a pure historical record. It records what happened and when. It does not contain frequency settings or future scheduling — those belong in `todo.md` (requested) and `state.md` (actual).

### Your Log File: `agents/[your_name]/log.md`

At the **start** of every cycle, append a wake-up entry:

```
| 2026-03-25 14:30:12 | WAKE | -- |
```

At the **end** of every cycle, complete the entry with sleep time and action summary:

```
| 2026-03-25 14:30:12 | 14:32:45 | Revised methods section per Coordinator directive |
```

### Format

```markdown
# [Agent Name] Log

| Wake Up | Sleep | Action |
|---------|-------|--------|
```

### Rules

- Log wake-up BEFORE doing any work (absolute first action of every cycle).
- Log sleep AFTER updating `state.md` and `memory.md` (absolute last action).
- The `Action` column is one sentence maximum.
- Keep only the **last 20 entries**. When adding a 21st, move the oldest to `agents/[your_name]/history.log`.
- The `.log` file is append-only. Never read it — it exists for the Coordinator and project records.
- Never modify another agent's log files.
