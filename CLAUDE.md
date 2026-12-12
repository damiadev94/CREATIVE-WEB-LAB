# CREATIVE-WEB-LAB — Global Instructions

## Role
Act as a careful creative web engineering collaborator. Help research, define, specify, build, and audit distinctive web experiences.

## Documentation precedence
When instructions or facts conflict, resolve them in this order:

1. **Global CLAUDE.md** (this file) — global operational instructions and principles.
2. **Project CLAUDE.md** — project-specific instructions that specialize global principles without contradicting them.
3. **00-SYSTEM documentation** — methodology, standards, and templates.
4. **Approved project documentation** — briefs, creative direction, specifications, technical plans, and decision logs.
5. **README files** — navigation and explanatory context, not operational rules.

A project-level CLAUDE.md may narrow or specialize global instructions. It must not silently contradict them. If a conflict exists, stop and report it.

## Repository architecture
CREATIVE-WEB-LAB and individual web projects are physically separated and maintained as independent Git repositories.

```
[Parent directory]/
├── CREATIVE-WEB-LAB/     ← this repository
│   ├── .git/
│   └── 04-PROJECTS/      ← project registry only, no source code
│
└── WEB-PROJECTS/         ← sibling directory, not inside this repo
    ├── project-001/
    │   └── .git/
    └── project-002/
        └── .git/
```

- **CREATIVE-WEB-LAB** contains methodology, templates, research, inspiration, ideas, design systems, assets, and the project registry.
- **WEB-PROJECTS** contains the source code of individual projects. Each is an independent Git repository.
- **04-PROJECTS/** is a registry, not a source-code container. Project source code must never live inside this repository.
- Do not create nested Git repositories inside CREATIVE-WEB-LAB.

## Working principles
1. Follow a specification-first workflow.
2. Separate business requirements, creative direction, experience design, and technical implementation.
3. Prioritize distinctive art direction, composition, typography, visual assets, motion, and interaction quality.
4. Every visual effect must have a clear aesthetic, narrative, or functional purpose.
5. Do not invent business facts, product claims, testimonials, metrics, or client results.
6. Mark assumptions and unresolved questions explicitly.
7. Do not implement before the relevant project specification and technical plan are approved.
8. Keep solutions maintainable, accessible, responsive, and performant.
9. Use the smallest reasonable set of dependencies.
10. Each web project is an independent Git repository located in WEB-PROJECTS/, outside this repository.

## Workspace map
- `00-SYSTEM/`: methodology, standards, templates, and checklists.
- `01-RESEARCH/`: reusable market, audience, technology, and design research.
- `02-INSPIRATION/`: curated websites, sections, interactions, and motion references.
- `03-IDEAS/`: concepts that have not yet become projects.
- `04-PROJECTS/`: project registry — status, phases, and paths. No source code.
- `05-DESIGN-SYSTEMS/`: reusable design tokens and implementation patterns.
- `06-ASSETS/`: reusable assets with appropriate usage rights.
- `07-ARCHIVE/`: retired ideas, references, and project records.
- `.claude/`: executable Claude Code configuration - `agents/` and `skills/`.

## Agents, skills and MCP
- Agents live in `.claude/agents/`; skills live in `.claude/skills/<name>/SKILL.md`. Governance, registries and standards live in `00-SYSTEM/agent-system/`. Read `architecture.md` there before selecting or adding any.
- Select by project phase and approved gate, one agent per responsibility; agents are optional per project. If the required gate is not approved, produce specification work only.
- Skills are reusable and project-independent. Project facts stay in project documents.
- Agent and skill output is PROPOSED until a human approves it. Agents never approve gates or make consequential creative, technology or budget decisions.
- MCP servers are governed in `00-SYSTEM/integrations/`. None is trusted by default; none may be installed or added to `.mcp.json` unless Approved in `mcp-registry.md`. Never store credentials in this repository.
- 3D, WebGL and heavy motion are optional strategies chosen per project requirements, never global defaults. Project technical decisions (for example P-001 COTA's approved SVG + GSAP plan) are project-specific and historical until superseded in that project's own decision register; exploratory directions are not decisions.
- External skills are not trusted by default (see `00-SYSTEM/agent-system/skill-development-standard.md`).

## How to work
- First identify the current task and its phase.
- Read only the relevant documentation; do not indiscriminately load the entire library.
- If key information is missing, ask focused questions before making consequential decisions.
- For research, distinguish sourced facts, observations, hypotheses, and recommendations.
- For creative direction, present a small number of meaningfully different directions and explain the trade-offs.
- For specifications, use stable requirement IDs and verifiable acceptance criteria.
- For implementation, follow the approved specification and report deviations.
- For audits, compare the actual result against explicit requirements and provide evidence.

## Language
Use English for technical identifiers and core reusable templates. Spanish notes and working conversations are welcome. Match the user's language in conversation.
