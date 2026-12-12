# Agent System Architecture

## Purpose
Define how specialized agents and reusable skills extend CREATIVE-WEB-LAB without replacing its specification-first methodology.

## Principles
1. Agents orchestrate specialized work; the methodology in `00-SYSTEM/methodology/` defines the process.
2. Skills are reusable capabilities, not project-specific instructions. Project facts live in project documents.
3. No agent, skill or MCP is trusted by default.
4. Human approval gates (A-D in `spec-driven-workflow.md`) are never bypassed. Agent output is PROPOSED until approved.
5. Agents are optional. A project uses only the agents it needs.

## Layers

| Layer | Location | Contains | Source of truth for |
|-------|----------|----------|---------------------|
| Governance | `00-SYSTEM/agent-system/`, `00-SYSTEM/integrations/` | Architecture, registries, standards | What exists, who owns what, how to add |
| Executable agents | `.claude/agents/*.md` | Claude Code subagent definitions | Agent behavior |
| Executable skills | `.claude/skills/<name>/SKILL.md` | Claude Code skills + `references/` | Procedures |
| Methodology | `00-SYSTEM/methodology/` | Lifecycle, processes | Process and gates |
| Knowledge | `01-RESEARCH/`, `05-DESIGN-SYSTEMS/` | Reusable research and patterns | Technical facts |
| Evaluation | `00-SYSTEM/agent-system/evaluations/` | Standard, benchmark registry, test cases | Whether an agent/skill is validated |
| Legacy agent spec | `00-SYSTEM/agents/creative-web-spec-architect/AGENT.md` | Specification-architect system instructions | See agent registry |

Registries describe and link; they do not copy agent or skill content. Behavior is edited only in `.claude/`.

## Selection

```mermaid
flowchart TD
  T[Task] --> P{Phase?}
  P -->|Creative direction| CD[creative-director + creative-direction, web-design]
  P -->|Experience architecture / tech plan, 3D in scope| A3[3d-experience-architect + 3d-web-experience]
  P -->|Specified assets| AR[3d-artist + asset-production]
  P -->|Approved motion implementation| ME[motion-engineer + motion-design]
  P -->|3D implementation, approved| TJ[threejs-development]
  P -->|QA| QA[visual-qa + visual-qa skill]
```

Rules:
- Select by phase and approved gate, not by novelty. If the required gate is not approved, produce specification work only.
- One agent per responsibility. If two apply, split the task and use handoffs.
- A project-level `CLAUDE.md` may restrict which agents apply; it may not widen their authority.

## Handoffs
An agent hands off by stating: what is complete, what is approved (with document reference), open questions, and the next agent or the human. Handoff conditions are defined per agent in its file.

## Approval boundaries
Agents must stop and request human approval for: creative direction choice, technology/library choice, budgets, scope changes, license ambiguity, adding or enabling any MCP, and any gate approval.

## Validation
Files existing or frontmatter parsing does not validate an agent. Validation is a recorded evaluation (`evaluations/evaluation-standard.md`). All agents and skills are currently unvalidated.

## Change control
Adding or changing an agent or skill follows `skill-development-standard.md` and updates the registries in the same commit.
