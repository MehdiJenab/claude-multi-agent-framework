# State File Template

Include this format specification in every agent's role file. The agent fills in the content each cycle.

---

```markdown
# [Agent Name] State
## Last Updated: [YYYY-MM-DD HH:MM]
## Current Frequency: [X min | sleeping]
## Current Status: [idle | working | blocked | done | sleeping]
## Current Task: [from todo.md]

### Output
[What was produced this cycle -- file paths and brief descriptions]

### Blockers / Questions
[Anything preventing progress -- routed through Coordinator via this file]
```

### Frequency

The `Current Frequency` field reflects the agent's **actual operational frequency** — the frequency it adopted after reading `todo.md`. If the Coordinator changes the requested frequency in `todo.md` but the agent has not yet picked it up, the difference is visible: `todo.md` shows the new request, `state.md` shows the old value until the agent's next cycle.

The Coordinator's state file is different: it serves as a human-facing project dashboard rather than containing directives. Directives go in each agent's `todo.md`.
