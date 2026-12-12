# System

This folder defines how the workspace operates. Keep global rules concise and reusable. Project-specific decisions belong in the relevant project folder.

## Contents

- `methodology/`: workflows for research, creative direction, specification, delivery, and archival.
- `standards/`: quality and review standards.
- `templates/`: reusable starting documents.
- `checklists/`: gate and delivery checklists.
- `agent-system/`: governance of agents and skills (executable files live in `.claude/`), including `evaluations/`.
- `integrations/`: MCP registry, security standard and integration workflow.
- `agents/`: legacy specification-architect system instructions (see `agent-system/agent-registry.md`).

## Methodology documents

| Document | Purpose |
|----------|---------|
| `spec-driven-workflow.md` | Project lifecycle and approval gates A–D |
| `creative-direction-process.md` | How to define and approve creative direction |
| `archival-process.md` | How to archive completed projects and promote reusable knowledge |

## Templates

| Template | Used for |
|----------|---------|
| `brief-template.md` | Project brief (Gate A) |
| `research-template.md` | Research documents |
| `reference-template.md` | Inspiration reference analysis |
| `idea-template.md` | Idea capture and evaluation |
| `experience-architecture-template.md` | Experience structure (Gate B) |
| `spec-template.md` | Full project specification (Gate C) |
| `technical-plan-template.md` | Implementation strategy (Gate C) |
| `project-claude-template.md` | Project-level CLAUDE.md |
| `asset-registry-template.md` | Asset licensing and usage records |

## Checklists

| Checklist | Used at |
|-----------|---------|
| `delivery-checklist.md` | Gate D — before final delivery |
