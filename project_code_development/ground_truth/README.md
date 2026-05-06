# Ground Truth

This directory contains the **read-only source material** for the project. Place all reference material here before starting agents:

- Old implementations or legacy code
- Papers, publications, technical reports
- Equations, derivations, pseudocode
- Design documents, specifications
- Data files, experimental results
- Prior reviewer comments (for paper projects)
- Style files, templates (for paper projects)

## Rules

- **No agent may modify anything in this directory.**
- This protection is enforced at three levels: `.claude/settings.json`, OS-level sandbox, and filesystem permissions.
- After placing your material here, make it read-only: `chmod -R a-w ground_truth/`
