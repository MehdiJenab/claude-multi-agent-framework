# Multi-Agent Code Development Template

A sidecar workflow template for multi-agent AI coding projects. Deploy this inside your project's `.agent_workspaces/` directory, populate `ground_truth/`, start the Coordinator, and the agents operate on your project files directly.

## How to Use

```bash
# 1. Inside your project, create the workspace
mkdir -p .agent_workspaces
cp -r /path/to/framework/project_code_development/ .agent_workspaces/code_development/

# 2. Optionally ignore sidecar state in your main repo
echo ".agent_workspaces/" >> .gitignore

# 3. Populate ground truth
cp -r /path/to/reference-material .agent_workspaces/code_development/ground_truth/
chmod -R a-w .agent_workspaces/code_development/ground_truth/

# 4. Start the Coordinator
# Open a Claude Code session from your project root.
# Provide .agent_workspaces/code_development/agents/coordinator/role.md as the system prompt.
```

## What Lives Where

| Location | Contains | Examples |
|----------|----------|----------|
| **Parent project** | Source code, tests, docs, config | `src/`, `tests/`, `docs/`, `.claude/` |
| **Sidecar `agents/`** | Agent orchestration state | `role.md`, `todo.md`, `state.md`, `memory.md`, `log.md` |
| **Sidecar `ground_truth/`** | Read-only reference material | Old code, papers, equations, specs |
| **Parent `.claude/`** | Durable project assets | Skills, MCPs, hooks created by the Optimizer |

Agents write to the **parent project** (source code, tests, documentation, figures, reports). Agent state files stay in the **sidecar**. The Optimizer writes reusable artifacts to the **parent project's `.claude/`** directory.

## Structure

```
your_project/                           <- parent project root
+-- src/
+-- tests/
+-- .claude/                            <- parent Claude config + Optimizer artifacts
+-- .agent_workspaces/
    +-- code_development/               <- this template (the sidecar)
        +-- README.md                   <- you are here
        +-- CLAUDE.md                   <- sidecar-level AI instructions
        +-- .gitignore
        +-- ground_truth/               <- READ-ONLY source material
        +-- agents/
        |   +-- coordinator/            <- role.md, state.md, memory.md, log.md
        |   +-- scientist/              <- role.md, todo.md, state.md, memory.md, log.md
        |   +-- developer/
        |   +-- tester/
        |   +-- reviewer/
        |   +-- recorder/
        |   +-- documenter/
        |   +-- plotter/
        |   +-- reporter/
        |   +-- optimizer/
        +-- docs/
            +-- agent_starter.md
            +-- log_protocol.md
            +-- state_template.md
            +-- memory_template.md
```

## Two Layers, One Interface

**Human Layer.** You talk to the Coordinator (project management) and the Scientist (domain questions). All other agents are invisible to you.

**Agent Layer.** Each agent operates in isolation within its own sidecar folder. It reads only its own agent files. The Coordinator bridges all communication by writing targeted directives to each agent's `todo.md`.

## Per-Agent File Architecture

| File | Purpose | Written By | Read By |
|------|---------|-----------|---------|
| `role.md` | Identity and constraints | Coordinator (setup) | The agent, Coordinator |
| `todo.md` | Current directives | Coordinator | The agent |
| `state.md` | Current operational state | The agent | Coordinator |
| `memory.md` | Persistent memory across compaction | The agent | The agent, Coordinator |
| `log.md` | Rolling activity log (last 20 entries) | The agent | Coordinator |
| `history.log` | Archived log entries | The agent | Coordinator |

## Agent Roster

| Agent | Writes To (Parent Project) | Writes To (Sidecar) |
|-------|---------------------------|---------------------|
| Coordinator | -- | `agents/coordinator/` |
| Scientist | `specs/` | `agents/scientist/` |
| Developer | `src/` | `agents/developer/` |
| Tester | `tests/` | `agents/tester/` |
| Reviewer | -- (read-only) | `agents/reviewer/` |
| Recorder | git operations | `agents/recorder/` |
| Documenter | `docs/` | `agents/documenter/` |
| Plotter | `figs/`, `scripts/plotting/` | `agents/plotter/` |
| Reporter | `reports/` | `agents/reporter/` |
| Optimizer | `.claude/` | `agents/optimizer/` |

## Key Concepts

**Sidecar Workspace.** This template lives inside your project as `.agent_workspaces/code_development/`. It contains agent state and ground truth. Agents read and write parent project files directly.

**Ground Truth.** Read-only source material in the sidecar. Three layers of protection: settings, OS sandbox, filesystem permissions.

**Strict Isolation.** Agents read only their own sidecar files. The Coordinator is the bridge.

**The Optimizer.** Extracts repetitive patterns into reusable skills, MCPs, and hooks, placed in the parent project's `.claude/` directory. These persist as project assets.

**Compaction Resilience.** Each agent's `memory.md` externalizes working memory to disk.

## Coordinator Startup: Parent `.claude/settings.json`

At startup, the Coordinator checks the parent project's `.claude/settings.json`:

- If missing, creates it with the default permission model (deny writes to ground truth, ask for destructive ops, allow standard dev tools).
- If present, merges required permission patterns without overwriting existing rules.

This ensures the sidecar agents have the permissions they need to operate on parent project files.

## License

[Choose your license]
