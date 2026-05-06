# From Markdown to Structured Data: Why Agent Files Should Be JSON

## The Problem with Markdown

The multi-agent framework originally used markdown files for all agent communication: `status.md`, `handoff.md`, `todo.md`, `role.md`, `clock.md`. Markdown is human-readable and familiar, but it introduces a fundamental inefficiency when AI agents are the primary readers and writers.

When an agent reads a markdown file, it must perform natural language interpretation to extract structured information. A status file that says "I completed the parser module and I am now working on the validator module, but I am blocked because the Scientist has not yet confirmed the convergence criterion" contains three distinct pieces of information — a completed task, a current task, and a blocker — embedded in prose. The agent must parse this sentence, identify the three components, and map them to its internal understanding. This parsing consumes context window tokens, introduces ambiguity (does "blocked" mean fully stopped or partially impeded?), and is not reliably repeatable across compaction events.

When the Coordinator reads nine agents' status files, each written in free-form prose, the parsing overhead multiplies. The Coordinator spends significant context on interpreting language rather than making decisions. This is computation spent on format, not on substance.

## The Solution: JSON for All Agent Files

The revised architecture replaces all markdown agent files with JSON. JSON is unambiguous, compact, trivially parseable by language models, and eliminates the interpretation overhead entirely. An agent reading its `todo.json` does not need to figure out what the Coordinator meant — the structure makes it explicit.

The per-agent file architecture becomes:

**`role.json`** — the agent's identity, responsibilities, permissions, and constraints. Written once during project setup by the Coordinator.

**`todo.json`** — current task assignments from the Coordinator. Contains structured task objects with fields for task ID, title, description, priority, confidence threshold, auto-approve flag, escalation rule, deadline, dependencies, creation timestamp, and status.

**`state.json`** — the agent's current operational state. Contains structured fields for current status (idle, working, blocked, done, sleeping), current task reference, completed tasks with file paths, blockers with descriptions, and questions for the Coordinator.

**`memory.json`** — persistent memory across compaction events. Contains structured fields for completed work (with file paths and descriptions), in-progress work (with exact stopping points), decisions made (with rationale), queued work, and blockers. The agent reads this on wake-up to restore context.

**`log.json`** — rolling activity log. An array of timestamped entries recording wake-up time, sleep time, duration, and action taken. Limited to the last twenty entries.

**`history.log`** — archive of older log entries. Uses `.log` extension so agents do not auto-load it. Append-only. Read by the Coordinator for historical analysis.

**`inbox.json`** — incoming messages from other agents, delivered by the Postman.

**`outbox.json`** — outgoing messages the agent has written, waiting for Postman delivery.

## Why JSON Over Other Formats

**JSON over YAML:** YAML is more human-readable but has indentation sensitivity that can cause parsing errors. A misplaced space in YAML changes the data structure silently. JSON has no such ambiguity — braces and brackets define structure explicitly. Since humans are not the primary readers of these files (the Coordinator's `state.json` is the human-facing dashboard, and even that benefits from structured data), human readability is secondary to parsing reliability.

**JSON over XML:** XML is verbose. Every piece of data requires an opening and closing tag. JSON expresses the same information in roughly half the characters, which matters when agents load these files into finite context windows. XML's verbosity wastes tokens on format rather than content.

**JSON over TOML:** TOML is designed for configuration files with flat or shallow nesting. Agent task data often has nested structures (a task with dependencies, each dependency having its own status and metadata). JSON handles arbitrary nesting naturally. TOML becomes awkward beyond two levels of depth.

## What This Changes in Practice

**For the Coordinator:** Instead of reading nine prose status files and interpreting their meaning, the Coordinator reads nine `state.json` files and programmatically checks fields. "Is any agent's status set to 'blocked'?" is a field lookup, not a comprehension exercise. "Which tasks have exceeded their deadline?" is a timestamp comparison, not a search through paragraphs of text.

**For individual agents:** Instead of parsing a free-form todo list and deciding what the Coordinator meant, the agent reads a structured task object with explicit fields. The priority is a value, not an adjective to interpret. The deadline is a timestamp, not a phrase like "as soon as possible." The confidence threshold is a defined level, not an implication.

**For the Postman:** Messages in `inbox.json` and `outbox.json` are structured objects with explicit sender, recipient, subject, body, priority, deadline, and message ID fields. The Postman parses these mechanically — no interpretation required. This is why the Postman can run on a lightweight model like Haiku.

**For the Librarian:** When the Librarian creates a new skill or MCP, it updates a structured registry in the project's `.claude/` directory. Other agents can query this registry programmatically rather than searching through documentation.

**For debugging:** JSON files are still human-readable (with proper formatting). When the human needs to inspect an agent's state, they can read the JSON directly or pipe it through a formatter. The structured format also enables tooling — a simple script can aggregate all agents' states into a dashboard, flag overdue tasks, or visualize the dependency graph.

## The Remaining Markdown Files

Two files in the framework remain as markdown:

**`CLAUDE.md`** in the project root — this file is read by Claude Code automatically and serves as a prompt-level instruction. It must remain markdown because that is what Claude Code expects.

**Human-facing reports** — when the Reporter agent produces scientific validation reports, or when the Documenter produces architecture documentation, the output is markdown (or LaTeX) because the audience is human. These are project deliverables, not agent communication files.

The principle is clear: **files that agents read and write to each other are JSON. Files that humans read are markdown or LaTeX.** Agent-to-agent communication optimizes for machine parseability. Human-facing output optimizes for readability.

## The Complete Per-Agent File Structure

Each agent's directory now contains:

| File | Format | Purpose | Written By | Read By |
|------|--------|---------|-----------|---------|
| `role.json` | JSON | Identity, responsibilities, permissions | Coordinator (once) | Agent + Coordinator |
| `todo.json` | JSON | Task assignments with metadata | Coordinator | Agent |
| `state.json` | JSON | Current operational state | Agent | Coordinator |
| `memory.json` | JSON | Persistent memory across compaction | Agent | Agent + Coordinator |
| `log.json` | JSON | Rolling activity log (last 20 entries) | Agent | Coordinator |
| `history.log` | Text | Archived log entries | Agent | Coordinator (rare) |
| `inbox.json` | JSON | Incoming messages | Postman | Agent |
| `outbox.json` | JSON | Outgoing messages | Agent | Postman |

Eight files per agent. Six are JSON (structured, machine-parseable). One is a text archive. One is a JSON message queue. No markdown in the agent communication layer.

## Impact on Context Window Consumption

The move to JSON reduces context window consumption in two ways.

First, JSON is more compact than prose. A status report that says "I completed the parser module located at project/src/parser.py with 47 functions, all type-hinted, and I am now working on the validator module, but I am blocked waiting for the Scientist to confirm the convergence criterion" becomes a structured object with explicit fields. The information content is identical, but the token count is lower because JSON eliminates connective language, transition words, and grammatical structure that carry no information for a machine reader.

Second, JSON enables selective reading. An agent that only needs to check whether it has new tasks can read the `todo.json` file and check the status field without loading the full description of every task. A Coordinator that only needs to check for blockers can scan the `blocked` field across all agents' `state.json` files without reading their full work descriptions. Markdown does not support this kind of selective access — the entire file must be read and interpreted to extract any single piece of information.

## Conclusion

The transition from markdown to JSON for agent communication files is not a cosmetic change. It is a structural optimization that reduces context window consumption, eliminates parsing ambiguity, enables programmatic inspection and aggregation, and aligns the file format with its actual audience — AI agents, not human readers.

The framework retains markdown where it belongs: in human-facing deliverables (documentation, reports, CLAUDE.md) and in project-level files that Claude Code expects to find in markdown format. Everything else — the operational backbone of agent communication — is JSON.

---

*By Mehdi Jenab.*

#AgenticAI #MultiAgent #SoftwareEngineering #Architecture #ComputationalScience
