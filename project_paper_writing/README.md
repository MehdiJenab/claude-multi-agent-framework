# Multi-Agent Paper Writing Template

A sidecar workflow template for multi-agent AI paper writing projects. Deploy this inside your project's `.agent_workspaces/` directory, populate `ground_truth/`, start the Coordinator, and the agents operate on your manuscript directly.

## How to Use

```bash
# 1. Inside your project, create the workspace
mkdir -p .agent_workspaces
cp -r /path/to/framework/project_paper_writing/ .agent_workspaces/paper_writing/

# 2. Optionally ignore sidecar state in your main repo
echo ".agent_workspaces/" >> .gitignore

# 3. Populate ground truth
# The Coordinator extracts numerical data, equations, and figures inventory
# from your manuscript into ground_truth/ during bootstrap.

# 4. Start the Coordinator
# Open a Claude Code session from your project root.
# Provide .agent_workspaces/paper_writing/agents/coordinator/role.md as the system prompt.
```

## What Lives Where

| Location | Contains | Examples |
|----------|----------|----------|
| **Parent project** | Manuscript, bibliography, figures | `main.tex`, `references.bib`, `plots/` |
| **Sidecar `agents/`** | Agent orchestration state | `role.md`, `todo.md`, `state.md`, `memory.md`, `log.md` |
| **Sidecar `ground_truth/`** | Read-only extracted data | `results_data.md`, `equations.md`, `figures_inventory.md` |

Agents write to the **parent project** (manuscript, bibliography). Agent state files stay in the **sidecar**.

## Structure

```
your_project/                           <- parent project root
+-- main.tex
+-- references.bib
+-- plots/
+-- .claude/                            <- parent Claude config
+-- .agent_workspaces/
    +-- paper_writing/                  <- this template (the sidecar)
        +-- README.md                   <- you are here
        +-- CLAUDE.md                   <- sidecar-level AI instructions
        +-- .gitignore
        +-- ground_truth/               <- READ-ONLY extracted data
        +-- agents/
        |   +-- coordinator/            <- role.md, state.md, memory.md, log.md
        |   +-- scientist/              <- role.md, todo.md, state.md, memory.md, log.md
        |   +-- writer/
        |   +-- reviewer/
        |   +-- editor/
        |   +-- recorder/
        +-- docs/
            +-- agent_starter.md
            +-- log_protocol.md
            +-- state_template.md
            +-- memory_template.md
```

## Two Layers, One Interface

**Human Layer.** You talk to the Coordinator (project management) and the Scientist (domain questions). All other agents are invisible to you.

**Agent Layer.** Each agent operates in isolation within its own sidecar folder. It reads only its own agent files. The Coordinator bridges all communication by writing targeted directives to each agent's `todo.md`.

## Agent Roster

| Agent | Writes To (Parent Project) | Writes To (Sidecar) |
|-------|---------------------------|---------------------|
| Coordinator | `ground_truth/` (initial extraction only) | `agents/coordinator/` |
| Scientist | `references.bib` | `agents/scientist/` |
| Writer | `main.tex` | `agents/writer/` |
| Reviewer | -- (read-only) | `agents/reviewer/` |
| Editor | `main.tex` (formatting only) | `agents/editor/` |
| Recorder | git operations, `.gitignore` | `agents/recorder/` |

## Key Concepts

**Sidecar Workspace.** This template lives inside your project as `.agent_workspaces/paper_writing/`. It contains agent state and ground truth. Agents read and write parent project files directly.

**Ground Truth.** Read-only numerical results, equations, and figures extracted from the manuscript. The Writer must preserve all values exactly. The Scientist verifies compliance.

**Strict Isolation.** Agents read only their own sidecar files. The Coordinator is the bridge.

**Compaction Resilience.** Each agent's `memory.md` externalizes working memory to disk.

## Coordinator Startup: Parent `.claude/settings.json`

At startup, the Coordinator checks the parent project's `.claude/settings.json`:

- If missing, creates it with the default permission model.
- If present, merges required permission patterns without overwriting existing rules.

## License

[Choose your license]
