# Evolving the Multi-Agent Framework: Architectural Changes and Their Rationale

## Introduction

The multi-agent coding framework described in earlier articles — a system of specialized AI agents communicating through markdown files, orchestrated by a Coordinator, and synchronized through a clock protocol — has undergone significant architectural revision based on practical experience and systematic analysis of its limitations.

This article documents the changes, the reasoning behind each, and the resulting architecture. The revisions fall into five categories: the separation of human and agent concerns, the restructuring of inter-agent communication, the introduction of structured task data, the decomposition of the Developer role, and the addition of a messaging system.

---

## Part 1: Human Layer and Agent Layer

The original framework required the human to monitor multiple agent sessions and periodically read status files across the `agents/` directory to understand project state. In practice, this reintroduced the bottleneck that the multi-agent system was designed to eliminate — the human became a supervisor of nine simultaneous workstreams, each producing its own status updates in its own format.

The revised architecture separates the system into two distinct layers.

**The Human Layer** consists of a single point of interaction: the Coordinator. The human talks to the Coordinator the way one would talk to a project manager — asking about progress, providing direction, answering questions that require human judgment. The human does not need to know how many agents exist, what they are doing, or where they are in their individual work cycles. The Coordinator abstracts all of this complexity away.

The only exception is the Scientist agent, which may ask the human directly for domain-specific clarifications — equations, physical models, algorithmic intent. This is the second session the human monitors. All other agents are invisible to the human.

**The Agent Layer** consists of all other agents, each operating in isolation within its own directory. An agent reads only its own files and writes only to its own files. It does not read other agents' status, does not check whether upstream dependencies are complete, and does not make decisions about the project as a whole. The Coordinator handles all cross-agent coordination.

This separation has three consequences. First, the human's cognitive load is reduced to monitoring two sessions. Second, each agent's context window is optimized because it loads only its own files, not a global status document. Third, the system scales naturally — adding a new agent does not increase the complexity experienced by any other agent or by the human.

---

## Part 2: Per-Agent File Architecture

The original framework gave each agent two files: `status.md` (current state) and `handoff.md` (persistent memory). The revised architecture expands this to six files, each with a clearly separated purpose.

**`role.md`** defines the agent's identity, responsibilities, permissions, and constraints. It is written once during project setup (by the Coordinator) and rarely changed. It serves as the agent's job description and constitution. The Coordinator reads all agents' role files to understand what tasks each agent can handle.

**`todo.json`** contains the agent's current task assignments, written by the Coordinator. This replaces the previous design where all agents read the Coordinator's `status.md` to find their directives. In the old design, the Developer loaded the Reviewer's directives, the Tester's directives, and the Recorder's directives — information it would never use — just to reach its own section. The new design eliminates this waste: each agent reads only its own task file.

The choice of JSON over markdown for task data is discussed in Part 4 below.

**`state.md`** is the agent's report on its current operational state: what it is working on, what it completed, what is blocking it, and any questions for the Coordinator. The Coordinator reads all agents' state files on every cycle.

**`memory.md`** is the agent's persistent memory across compaction events. It contains completed work with file paths, in-progress work with exact stopping points, decisions made with full rationale, and queued work. The agent reads this on wake-up to restore context. Only the agent itself and the Coordinator read this file.

**`log.md`** is the rolling activity log: wake-up timestamps, sleep timestamps, cycle durations, and one-sentence action summaries. Limited to the last twenty entries. The Coordinator reads all agents' log files for synchronization — detecting stalls, idle cycles, and timing compliance.

**`history.log`** is the archive of older log entries, using the `.log` extension so that agents do not auto-load it. Append-only. Read only by the Coordinator for historical analysis.

This six-file structure provides clean separation: `role.md` defines what the agent is, `todo.json` defines what it should do, `state.md` reports what it did, `memory.md` preserves what it knows, and `log.md` / `history.log` record when it worked.

---

## Part 3: The Postman Agent and Asynchronous Messaging

The original framework routed all inter-agent communication through the Coordinator. If the Developer needed clarification from the Scientist, it wrote the question to its status file, the Coordinator read it, the Coordinator wrote a directive to the Scientist, the Scientist answered, and the Coordinator relayed the answer back.

This worked but had two problems. First, it added latency — every question required two Coordinator cycles to resolve. Second, it burdened the Coordinator with message-routing responsibilities that distracted from its primary role of project orchestration.

The revised architecture introduces a dedicated **Postman agent** that handles all inter-agent messaging asynchronously. The Postman is deliberately simple — it parses messages and moves them between agents. It does not interpret content, make decisions, or prioritize work. Because of this simplicity, it can run on a smaller, cheaper model (such as Haiku) rather than consuming expensive Opus tokens.

Each agent gains two additional files for messaging:

**`inbox.json`** contains incoming messages from other agents, delivered by the Postman.

**`outbox.json`** contains outgoing messages the agent has written, waiting for the Postman to pick up and deliver.

The messaging workflow is straightforward. An agent writes a message to its own `outbox.json` with fields for recipient, subject, body, priority, and deadline. The Postman wakes up on its cycle, reads all agents' outbox files, picks up messages, and writes them to each recipient's `inbox.json` with delivery metadata. The Postman then removes the delivered messages from the sender's outbox and archives them.

Messages carry **priority levels** (CRITICAL, HIGH, MEDIUM, LOW) and optional **deadlines** (in hours). The Postman reports messaging statistics in its own state file — messages delivered, messages pending, overdue responses. The Coordinator reads the Postman's state to detect communication bottlenecks: if three CRITICAL messages from the Coder to the Scientist have gone unanswered for 45 minutes, the Coordinator can reprioritize the Scientist's work.

This design eliminates the Coordinator as a message relay, adds no race conditions (each agent writes only to its own outbox), and keeps context window consumption minimal (agents only load their own inbox and outbox, not a global message queue).

---

## Part 4: Structured Task Data

The original framework used free-form markdown for task assignments. The Coordinator wrote directives in natural language: "Please implement the parser module according to the Scientist's specification." This required agents to parse English prose to understand their assignments — an error-prone process that consumed computation and introduced ambiguity.

The revised architecture uses **JSON** for all task-related data. JSON was chosen over YAML, XML, or TOML because AI language models parse JSON with the least ambiguity and the highest reliability. JSON is unambiguous about data types, has no indentation sensitivity (unlike YAML), and is compact.

Each task in `todo.json` includes structured fields: a unique task identifier, a title, a description, the assigned agent, a priority level, a confidence threshold (determining whether the agent can self-approve the result or whether the Coordinator or human must approve), an auto-approve flag, an escalation rule (what to do if blocked), a deadline, dependency references (which tasks must complete first), a creation timestamp, and a status field.

The **confidence and decision authority** mechanism works as follows. When the Coordinator creates a task, it sets the confidence threshold: HIGH means the agent can approve its own output if objective criteria are met (such as all tests passing). MEDIUM means the Coordinator reviews the output before approving. LOW means the human must approve. This removes ambiguity about who decides when a task is complete and prevents agents from making decisions beyond their authority.

---

## Part 5: Decomposing the Developer Role

The original framework assigned all development work to a single Developer agent: reading algorithm specifications, designing module architecture, implementing code, managing dependencies, and configuring build systems. Analysis of these tasks reveals that they require fundamentally different cognitive contexts and should not share a single agent's context window.

**The Designer agent** reads the Scientist's algorithm specification and produces a formal design document. This document specifies the module architecture: class hierarchies, interfaces, data structures, design patterns, and the rationale behind each decision. The Designer works at the abstraction level — it thinks about tradeoffs, patterns, and structure. It does not write implementation code. It may write pseudocode, UML, or structured algorithm notation to communicate its design.

**The Coder agent** reads the Designer's design document and implements it faithfully into source code. The Coder focuses on clean, correct implementation: naming conventions, function decomposition, error handling, and adherence to the design specification. If the Coder encounters a design that seems flawed or incomplete, it does not redesign — it sends a message to the Designer through the Postman and waits for clarification.

**The Builder agent** manages the build infrastructure: CMakeLists.txt files, package managers, dependency versions, compilation flags, linking configuration, and external library integration. The Builder ensures that the code the Coder writes has everything it needs to compile and run. This is a systems-level responsibility that has nothing to do with algorithm design or code implementation.

This three-way split honors the framework's core principle: tasks that require different mental models should belong to different agents. The Designer needs abstract reasoning about architecture. The Coder needs precision and attention to implementation detail. The Builder needs knowledge of toolchains, platforms, and dependency ecosystems. Mixing these in one agent forces constant context switching, which accelerates compaction and degrades output quality.

The split also enables **model tier optimization**. The Designer's work requires deep reasoning and benefits from an expensive model like Opus. The Coder's work requires precision but less creative judgment and can run effectively on Sonnet. The Builder's work is largely procedural and could run on a smaller model. Matching model capability to task complexity optimizes token expenditure across the system.

---

## Part 6: The Librarian Agent

The original framework included an Optimizer agent responsible for identifying repetitive patterns in the codebase and extracting them into reusable skills, MCPs, and Claude extensions. This agent's name created confusion with performance optimization, which is a completely different activity.

The revised architecture renames this agent to **Librarian**. The Librarian's responsibility is code reuse and abstraction: when the Coordinator observes that agents are repeatedly performing the same type of work (the Plotter creating identical energy curve visualizations, the Coder writing similar validation blocks), it directs the Librarian to extract the pattern into a reusable tool.

The Librarian creates these tools and places them in the project's `.claude/` directory — skills, MCPs, hooks, and custom agent definitions. These are committed to the repository by the Recorder and become project assets that future users and future agent sessions inherit.

The name "Librarian" reflects the role accurately: it organizes knowledge and tools for reuse, catalogues what exists, and makes it findable.

---

## Part 7: The Complete Agent Roster

The revised framework comprises twelve agents plus one optional on-demand agent:

**Coordinator** — project lead, orchestrates all agents, sole human interface for project decisions. Runs on Opus.

**Scientist** — domain expert, reads ground truth material, provides algorithmic and scientific context. May communicate directly with human for domain clarifications. Runs on Opus.

**Designer** — reads algorithm specifications, produces formal design documents with architecture and pattern decisions. Runs on Opus.

**Coder** — reads design documents, implements faithfully into source code. Runs on Sonnet.

**Builder** — manages build system, dependencies, compilation infrastructure. Runs on Sonnet.

**Tester** — writes tests before implementation (TDD), runs test suites, reports coverage, runs linting. Runs on Sonnet.

**Reviewer** — inspects code quality, security, architectural consistency at checkpoints. Read-only. Runs on Sonnet.

**Recorder** — manages all git operations, commits only when tests pass and Reviewer approves. Runs on Sonnet.

**Documenter** — produces CLAUDE.md files, architecture documentation, module documentation. Runs on Sonnet.

**Plotter** — generates visualizations from log files and numerical output. Runs on Sonnet.

**Reporter** — produces data-driven scientific validation reports. Runs on Sonnet.

**Postman** — routes messages between agents via inbox/outbox system. Runs on Haiku.

**Librarian** — extracts repetitive patterns into reusable skills, MCPs, and extensions. Runs on Sonnet.

**Optional: Profiler** — on-demand agent for performance optimization. Spawned by Coordinator only when profiling data indicates bottlenecks. Runs on Opus.

At any given time, only three to four of these agents are active. The Coordinator manages activation based on the current phase. During early phases, the Scientist, Designer, and Coder are primary. During testing, the Tester and Reviewer activate. During late phases, the Plotter and Reporter come online. The Postman runs continuously on Haiku at minimal cost. The Librarian activates when the Coordinator identifies repetitive patterns.

---

## Part 8: The Revised Workflow

The complete workflow, incorporating all architectural changes:

1. **Coordinator** defines the project with the human, generates all agent role files, configures permissions.
2. **Recorder** initializes the git repository and establishes a clean baseline.
3. **Scientist** reads ground truth material, produces algorithm specification.
4. **Designer** reads the specification, produces formal design documents.
5. **Builder** sets up build infrastructure, dependencies, and configuration.
6. **Coder** implements the design faithfully into source code.
7. **Tester** writes tests (TDD) and runs them against the implementation.
8. **Reviewer** inspects code quality at checkpoints.
9. **Recorder** commits only after tests pass and Reviewer approves.
10. **Documenter** produces CLAUDE.md files for completed modules.
11. **Librarian** extracts repetitive patterns into reusable tools.
12. **Plotter** and **Reporter** activate in later phases for visualization and scientific validation.
13. **Postman** routes messages between agents throughout.

The human monitors two sessions (Coordinator and Scientist), the Coordinator orchestrates everything else, and the agents work in isolation within their own directories.

---

## Conclusion

The architectural revisions described in this article address five limitations of the original framework: the human was overburdened with monitoring, agents wasted context on irrelevant information, inter-agent communication was bottlenecked through the Coordinator, task assignments were ambiguous, and the Developer role was overloaded with cognitively distinct responsibilities.

The revised architecture introduces strict human-agent layer separation, per-agent isolated file systems with six clearly purposed files, an asynchronous messaging system managed by a lightweight Postman agent, structured task data in JSON with embedded confidence and authority metadata, and a three-way decomposition of the Developer role into Designer, Coder, and Builder.

These changes preserve the framework's core strengths — file-based communication, no orchestration framework dependencies, human-readable project state, and compaction resilience — while addressing the operational limitations that emerged from practical use.

---

*By Mehdi Jenab.*

#AgenticAI #MultiAgent #SoftwareEngineering #Architecture #ComputationalScience
