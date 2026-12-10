# Projects Registry

This directory is a **registry**, not a source-code container. Project source code lives outside this repository, in the sibling `WEB-PROJECTS/` directory.

## What belongs here
- `PROJECT-INDEX.md` — the central registry of all projects, their status, phases, and paths.
- Per-project notes or decision summaries if useful, but not source code or build artifacts.

## What does not belong here
- Project source code, build output, or dependencies.
- Git repositories nested inside this directory.

## How projects are organized

```
[Parent directory]/
├── CREATIVE-WEB-LAB/
│   └── 04-PROJECTS/        ← registry only (you are here)
│       └── PROJECT-INDEX.md
│
└── WEB-PROJECTS/
    ├── project-slug-001/   ← independent Git repository
    │   ├── .git/
    │   ├── CLAUDE.md
    │   ├── docs/
    │   └── src/
    └── project-slug-002/
        └── ...
```

## Starting a new project
1. Assign a project ID in `PROJECT-INDEX.md` (`P-001`, `P-002`, etc.).
2. Create a directory in `WEB-PROJECTS/[project-slug]/` (sibling to CREATIVE-WEB-LAB).
3. Initialize a Git repository in that directory.
4. Create the project `CLAUDE.md` using `00-SYSTEM/templates/project-claude-template.md`.
5. Create the `docs/` structure for the project documentation.
6. Register the project in `PROJECT-INDEX.md`.
