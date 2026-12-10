# [Project Name] — Project Instructions

> This file governs Claude Code behavior when working on this project repository. It is self-contained. This project does not require the CREATIVE-WEB-LAB workspace to be open to operate correctly.

## Project identity

- **Project ID:** P-XXX
- **Name:** [Project name]
- **Type:** Landing page / SaaS / E-commerce / Corporate / Portfolio / Experimental
- **Description:** [One sentence.]
- **Repository:** [Local path and/or GitHub URL]
- **Current phase:** [See phases below]
- **Current gate:** [A / B / C / D / Delivered]

## Project phases

Valid phases in order:

| Phase | Description | Requires |
|-------|-------------|---------|
| Discovery | Brief is being written or reviewed | — |
| Research | Research and reference collection underway | Gate A passed |
| Creative Direction | Defining visual concept and experience structure | Gate A passed |
| Specification | Writing spec.md and experience architecture | Gate B passed |
| Planning | Writing technical plan | Gate B passed |
| Development | Implementing against approved spec | Gate C passed |
| QA | Auditing against acceptance criteria | Gate C passed |
| Delivery | Final deployment, handoff, and archival | Gate D passed |

Do not advance past a phase without explicit approval at the relevant gate.

## Approval gates

- **Gate A** — Brief and project goals approved. Required before research or creative direction.
- **Gate B** — Creative direction and experience concept approved. Required before writing the specification.
- **Gate C** — Specification and technical plan approved. Required before writing production code.
- **Gate D** — QA findings accepted and delivery approved. Required before closing the project.

Gate criteria are defined in `00-SYSTEM/methodology/spec-driven-workflow.md` in the CREATIVE-WEB-LAB repository. A gate is not passed merely because its documents exist — each requires explicit human approval.

## Documentation sources of truth

Read and follow, in order:

1. This file (`CLAUDE.md`) — project-specific operational instructions.
2. `docs/brief.md` — project goals, constraints, and scope.
3. `docs/creative-direction/` — approved creative direction documents.
4. `docs/experience-architecture.md` — approved experience structure.
5. `docs/spec.md` — approved specification and acceptance criteria.
6. `docs/technical-plan.md` — approved technical plan.
7. `docs/decisions/` — approved decision log.

If documents conflict, stop and report the conflict. Do not silently choose.

## Development rules

- Do not invent or replace approved copy, assets, or interactions.
- Do not add visual effects that are not in the approved direction without proposing them first.
- Match the specification across all defined breakpoints.
- Preserve accessibility and performance requirements from the technical plan.
- Record any deviations from the spec and explain why they are necessary.
- Do not advance to the next phase without explicit gate approval.

## Updating project status

When a gate is passed:
1. Update **Current phase** and **Current gate** in this file.
2. Update the row for this project in `04-PROJECTS/PROJECT-INDEX.md` in the CREATIVE-WEB-LAB repository.
3. Record the approval date and approver in the relevant document.

## Project-specific instructions

[Add any project-specific rules, constraints, naming conventions, or notes here. This section is the primary place to specialize or narrow global instructions for this project.]

## Known decisions

[Link to the decision log at `docs/decisions/` or list key approved decisions here.]
