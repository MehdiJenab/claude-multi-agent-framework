# Ground Truth

This directory contains the **read-only source material** for the project. Place all reference material here before starting agents:

- Existing codebase to be refactored or rewritten
- Design documents, specifications, requirements
- Coding standards and style guides (beyond the included Clean Code framework)
- API documentation, interface contracts
- Test suites and expected behaviors
- Architecture diagrams, dependency maps

## Rules

- **No agent may modify anything in this directory.**
- This protection is enforced at three levels: parent `.claude/settings.json`, OS-level sandbox, and filesystem permissions.
- After placing your material here, make it read-only: `chmod -R a-w ground_truth/`
