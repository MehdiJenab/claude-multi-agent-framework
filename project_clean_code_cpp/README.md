# Multi-Agent Clean C++ Template

A sidecar workflow template for multi-agent C++ code development projects grounded in modern C++ Clean Code principles (RAII, const correctness, move semantics, type safety, C++ Core Guidelines). Deploy this inside your project's `.agent_workspaces/` directory, populate `ground_truth/`, start the Coordinator, and the agents operate on your project files directly.

All agents share a common quality standard: the C++ Clean Code framework in `docs/clean_cpp_framework.md`.

## How to Use

```bash
# 1. Inside your project, create the workspace
mkdir -p .agent_workspaces
cp -r /path/to/framework/project_clean_code_cpp/ .agent_workspaces/clean_cpp/

# 2. Optionally ignore sidecar state in your main repo
echo ".agent_workspaces/" >> .gitignore

# 3. Populate ground truth
cp -r /path/to/existing-code .agent_workspaces/clean_cpp/ground_truth/
chmod -R a-w .agent_workspaces/clean_cpp/ground_truth/

# 4. Start the Coordinator
# Open a Claude Code session from your project root.
# Provide .agent_workspaces/clean_cpp/agents/coordinator/role.md as the system prompt.
```

## What Lives Where

| Location | Contains | Examples |
|----------|----------|----------|
| **Parent project** | Source, headers, tests, CMake config | `src/`, `include/`, `tests/`, `CMakeLists.txt`, `.claude/` |
| **Sidecar `agents/`** | Agent orchestration state | `role.md`, `todo.md`, `state.md`, `memory.md`, `log.md` |
| **Sidecar `ground_truth/`** | Read-only reference material | Existing code, specs, requirements |
| **Sidecar `docs/`** | Design docs and quality standards | `clean_cpp_framework.md`, protocol specs |
| **Parent `.claude/`** | Durable project assets | Skills, MCPs, hooks created by the Optimizer |

## Structure

```
your_project/                           <- parent project root
+-- src/
+-- include/project/
+-- tests/
+-- CMakeLists.txt
+-- .claude/                            <- parent Claude config + Optimizer artifacts
+-- .agent_workspaces/
    +-- clean_cpp/                      <- this template (the sidecar)
        +-- README.md                   <- you are here
        +-- CLAUDE.md                   <- sidecar-level AI instructions
        +-- .gitignore
        +-- ground_truth/               <- READ-ONLY source material
        +-- agents/
        |   +-- coordinator/role.md
        |   +-- architect/role.md
        |   +-- developer/role.md
        |   +-- tester/role.md
        |   +-- reviewer/role.md
        |   +-- recorder/role.md
        |   +-- optimizer/role.md
        +-- docs/
            +-- clean_cpp_framework.md  <- C++ quality standard for all agents
            +-- agent_starter.md
            +-- log_protocol.md
            +-- state_template.md
            +-- memory_template.md
```

## Two Layers, One Interface

**Human Layer.** You talk to the Coordinator (project management) and optionally the Architect (design questions). All other agents are invisible to you.

**Agent Layer.** Each agent operates in isolation within its own sidecar folder. It reads only its own agent files. The Coordinator bridges all communication by writing targeted directives to each agent's `todo.md`.

## Agent Roster

| Agent | Writes To (Parent Project) | Writes To (Sidecar) |
|-------|---------------------------|---------------------|
| Coordinator | -- | `agents/coordinator/` |
| Architect | `specs/` | `agents/architect/` |
| Developer | `src/`, `include/` | `agents/developer/` |
| Tester | `tests/` | `agents/tester/` |
| Reviewer | -- (read-only) | `agents/reviewer/` |
| Recorder | git operations | `agents/recorder/` |
| Optimizer | `.claude/` | `agents/optimizer/` |

## Key Concepts

**C++ Clean Code Standard.** All agents use `docs/clean_cpp_framework.md` as the shared quality reference. RAII, const correctness, move semantics, type safety, modern CMake, sanitizers, and the C++ Core Guidelines.

**Sidecar Workspace.** This template lives inside your project as `.agent_workspaces/clean_cpp/`. Agents read and write parent project files directly.

**Strict Isolation.** Agents read only their own sidecar files. The Coordinator is the bridge.

**Compaction Resilience.** Each agent's `memory.md` externalizes working memory to disk.

## License

[Choose your license]
