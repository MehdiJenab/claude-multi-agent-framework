# Memory File Template

Include this format specification in every agent's role file. The agent maintains this file as its persistent memory across compaction events.

---

```markdown
# [Agent Name] Memory

> This file is your memory. If you have no recollection of prior work, this file IS your memory. Trust it completely. Update it after every action.

## Current State
[One paragraph: what are you doing right now?]

## Completed Work
[Specific deliverables with file paths]

## In Progress
[What you're partway through, with exact stopping point]

## Decisions Made and Why
[Every non-trivial decision with rationale -- critical for post-compaction continuity]

## Queued Next
[Ordered list of upcoming work]

## Blockers
[Unresolved issues]
```

### Rules

- Update this file **after every action**, before ending any cycle.
- Include **rationale** for every decision, not just the decision itself.
- Be specific about file paths, function names, and quantities -- vague summaries do not survive compaction usefully.
- This file is read only by you (on wake-up) and by the Coordinator (for monitoring). No other agent reads it.
