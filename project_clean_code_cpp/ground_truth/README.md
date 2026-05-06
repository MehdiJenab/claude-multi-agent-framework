# Ground Truth

This directory contains the **read-only source material** for the project. Place all reference material here before starting agents:

- Existing C++ codebase to be refactored or rewritten
- CMakeLists.txt and build configuration
- Design documents, specifications, requirements
- API documentation, interface contracts
- Existing test suites and expected behaviors
- Architecture diagrams, dependency maps
- Compiler and platform requirements

## Rules

- **No agent may modify anything in this directory.**
- This protection is enforced at three levels: parent `.claude/settings.json`, OS-level sandbox, and filesystem permissions.
- After placing your material here, make it read-only: `chmod -R a-w ground_truth/`
