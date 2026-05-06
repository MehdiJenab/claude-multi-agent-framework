# Claude Multi-Agent Framework

A collection of workflow templates for orchestrating multiple AI coding agents on complex, long-running tasks.

## What This Is

Each folder in this repository is a **workflow template** designed to be deployed as a sidecar workspace inside your project. You copy a template into your project's `.agent_workspaces/` directory, populate `ground_truth/`, start the Coordinator, and the agents operate on your project files directly.

## Deployment Model

```
your_project/
  src/
  tests/
  docs/
  .claude/                          <- parent project's Claude config
  .agent_workspaces/
    code_development/               <- copied from this repo
      agents/
      ground_truth/
      docs/
      ...
    paper_writing/                  <- copied from this repo
      agents/
      ground_truth/
      docs/
      ...
```

The sidecar workspace contains orchestration state (agent files, ground truth, design docs). Agents read and write your **parent project** files directly — source code, tests, documentation, manuscripts. The sidecar is the control plane; the parent project is the data plane.

You may add `.agent_workspaces/` to your parent project's `.gitignore` to keep orchestration state out of the main repo.

## Available Templates

| Template | Purpose | Agents |
|----------|---------|--------|
| `project_code_development/` | Scientific codebase development | Coordinator, Scientist, Developer, Tester, Reviewer, Recorder, Documenter, Plotter, Reporter, Optimizer |
| `project_paper_writing/` | Scientific manuscript writing | Coordinator, Scientist, Writer, Reviewer, Editor, Recorder |
| `project_clean_code_generic/` | Clean code development (general / Python) | Coordinator, Architect, Developer, Tester, Reviewer, Recorder, Optimizer |
| `project_clean_code_cpp/` | Clean code development (modern C++) | Coordinator, Architect, Developer, Tester, Reviewer, Recorder, Optimizer |

## How to Use a Template

```bash
# 1. Inside your project, create the workspace directory
mkdir -p .agent_workspaces
cp -r /path/to/framework/project_code_development/ .agent_workspaces/code_development/

# 2. Optionally ignore sidecar state in your main repo
echo ".agent_workspaces/" >> .gitignore

# 3. Populate ground truth with source material
cp -r /path/to/reference-papers .agent_workspaces/code_development/ground_truth/
chmod -R a-w .agent_workspaces/code_development/ground_truth/

# 4. Start the Coordinator
# Open a Claude Code session from your project root.
# Provide agents/coordinator/role.md from the sidecar as the system prompt.
# The Coordinator walks you through the rest.
```

## Architecture

**Two layers.** The human talks to the Coordinator (and optionally the Scientist for domain questions). All other agents are invisible to the human.

**Sidecar workspace.** The template lives inside your project as a self-contained orchestration workspace. Agent state files, ground truth, and prompts stay in the sidecar. Agents read and write parent project files (source code, tests, manuscripts) directly.

**Strict agent isolation.** Each agent operates within its own folder under `agents/`. It reads and writes only its own sidecar files and its designated parent project files. The Coordinator bridges all inter-agent communication.

**Six files per agent:**

| File | Purpose |
|------|---------|
| `role.md` | Identity, responsibilities, constraints |
| `todo.md` | Current directives from the Coordinator |
| `state.md` | Current operational state (written by agent, read by Coordinator) |
| `memory.md` | Persistent memory surviving context compaction |
| `log.md` | Rolling activity log (last 20 cycles) |
| `history.log` | Archived log entries |

**Optimizer writes to parent `.claude/`.** Reusable artifacts (skills, MCPs, hooks) are placed in the parent project's `.claude/` directory so they persist as project assets and are available to anyone who clones the project.

**Compaction resilience.** Each agent's `memory.md` externalizes working memory to disk so the agent can recover after compaction.

**Read-only ground truth.** Source material in the sidecar's `ground_truth/` is immutable.

## What Lives Where

| Location | Contains |
|----------|----------|
| Parent project (`../../`) | Source code, tests, docs, manuscripts, `.claude/` config and skills |
| Sidecar (`agents/`) | Agent state files (role, todo, state, memory, log) |
| Sidecar (`ground_truth/`) | Read-only reference material |
| Sidecar (`docs/`) | Design documentation and reference specs |

## Top-Level Files

- `clean_code_framework.md` — Uncle Bob's Clean Code principles, used as a quality reference for code development projects.

## Adding New Templates

1. Copy an existing template folder.
2. Modify the agent roster and role files for the new domain.
3. Update the README to describe the new template.

Templates should be fully self-contained. Prefer portable duplication over shared dependencies.

## License

[MIT](./LICENSE) — use, modify, and redistribute freely.
