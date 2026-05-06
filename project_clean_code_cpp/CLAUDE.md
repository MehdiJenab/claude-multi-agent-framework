# CLAUDE.md — Multi-Agent Sidecar Workspace (Clean C++)

## Sidecar Model

This is a sidecar workspace deployed under the parent project's `.agent_workspaces/` directory. Agents operate on **parent project files** directly (source code, headers, tests, CMake files). Agent orchestration state stays here in the sidecar.

**Parent project root:** `../../` (relative to this sidecar)

## CRITICAL: Ground Truth Directory — READ-ONLY

The `ground_truth/` directory in this sidecar is **READ-ONLY**. No agent may modify, move, rename, delete, or overwrite any file within it.

**If you are about to write to anything in `ground_truth/`, STOP. You are making a mistake.**

## Quality Standard

This workspace uses modern C++ Clean Code principles as the quality standard for all code produced. The full framework is in `docs/clean_cpp_framework.md`. Key pillars: RAII, const correctness, move semantics, type safety, Rule of Zero, and the C++ Core Guidelines.

## What Lives Where

| Location | Contains |
|----------|----------|
| Parent project (`../../`) | Source code, headers, tests, CMake config, `.claude/` config and Optimizer artifacts |
| This sidecar (`agents/`) | Agent state files (role, todo, state, memory, log) |
| This sidecar (`ground_truth/`) | Read-only reference material |
| This sidecar (`docs/`) | Design documentation, C++ clean code framework, protocol specs |

## Agent Communication

Each agent maintains six files in `agents/[name]/`:

| File | Purpose | Written By | Read By |
|------|---------|-----------|---------|
| `role.md` | Identity and constraints | Coordinator (setup) | The agent, Coordinator |
| `todo.md` | Current directives | Coordinator | The agent |
| `state.md` | Current operational state | The agent | Coordinator |
| `memory.md` | Persistent memory across compaction | The agent | The agent, Coordinator |
| `log.md` | Rolling activity log (last 20 entries) | The agent | Coordinator |
| `history.log` | Archived log entries | The agent | Coordinator (historical analysis) |

**Strict isolation:** Each agent reads only its own files. The Coordinator bridges all communication via `todo.md` directives.

## Permissions

- Only the Coordinator may execute dangerous commands
- Other agents request destructive operations through the Coordinator
- Ground truth is protected at three levels: parent `.claude/settings.json`, OS sandbox, and filesystem permissions
- The Coordinator initializes or merges permission rules into the parent project's `.claude/settings.json` at startup
