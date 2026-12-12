# CREATIVE-WEB-LAB

A central workspace for researching, specifying, designing, and documenting distinctive web experiences with Claude Code.

## Repository architecture

This repository is the knowledge and methodology hub. Individual web projects live outside it, as independent Git repositories.

```
[Parent directory]/
├── CREATIVE-WEB-LAB/     ← this repository
└── WEB-PROJECTS/
    ├── project-001/      ← independent Git repository
    └── project-002/      ← independent Git repository
```

## First steps
1. Read `CLAUDE.md` for operational instructions and documentation precedence.
2. Read `00-SYSTEM/methodology/spec-driven-workflow.md` for the project lifecycle.
3. Capture useful references in `02-INSPIRATION/`.
4. Record unvalidated concepts in `03-IDEAS/inbox/`.
5. When a project is approved, create its Git repository in the sibling `WEB-PROJECTS/` directory.
6. Register the project in `04-PROJECTS/PROJECT-INDEX.md`.

## Agents, skills and integrations
- `.claude/agents/`: specialized agents (`creative-director`, `3d-experience-architect`, `motion-engineer`, `3d-artist`, `visual-qa`).
- `.claude/skills/`: reusable skills (`creative-direction`, `web-design`, `motion-design`, `threejs-development`, `3d-web-experience`, `asset-production`, `visual-qa`).
- `00-SYSTEM/agent-system/`: architecture, agent and skill registries, development standard, legacy-agent review, and `evaluations/` (standard, benchmark registry, test cases). No agent or skill is validated yet.
- `00-SYSTEM/integrations/`: MCP registry, security standard and integration workflow. No MCP server is installed or approved yet.
- `01-RESEARCH/technologies/3d-web/`: Three.js, React Three Fiber, GSAP, WebGL performance and glTF research.

Agents and skills are optional and never replace the methodology or its approval gates.

## Principles
- Markdown files are the source of truth.
- Each project has its own Git repository and project-level `CLAUDE.md`.
- `04-PROJECTS/` is a registry, not a source-code container.
- Do not begin implementation until the brief, creative direction, specification, and technical plan have been reviewed and approved.
- Treat references as inspiration and analysis material, not assets to copy.
- Prefer deliberate art direction over effects for their own sake.
