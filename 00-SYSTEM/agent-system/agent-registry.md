# Agent Registry

Index of agents. Behavior is defined in the linked file, not here.

| Agent | Definition | Responsibility | Primary skills | Earliest gate for implementation work | Status |
|-------|-----------|----------------|----------------|--------------------------------------|--------|
| `creative-director` | `.claude/agents/creative-director.md` | Art direction, identity expression, composition, typography, coherence | `creative-direction`, `web-design` | Gate A approved (direction work) | Draft - unreviewed |
| `3d-experience-architect` | `.claude/agents/3d-experience-architect.md` | 3D architecture, scenes, sequencing, camera, 3D/HTML integration | `3d-web-experience`, `threejs-development` (reference for feasibility; this agent does not implement) | Gate B approved | Draft - unreviewed |
| `motion-engineer` | `.claude/agents/motion-engineer.md` | GSAP/ScrollTrigger, timelines, scroll interaction, motion performance | `motion-design` | Gate C approved (code) | Draft - unreviewed |
| `3d-artist` | `.claude/agents/3d-artist.md` | Geometry, materials, lighting, models, optimization, export | `asset-production` | Scene spec approved | Draft - unreviewed |
| `visual-qa` | `.claude/agents/visual-qa.md` | Visual, responsive, accessibility, performance, browser verification | `visual-qa` | Build available | Draft - unreviewed |
| `creative-web-spec-architect` (legacy) | `00-SYSTEM/agents/creative-web-spec-architect/AGENT.md` | Specification architecture and creative experience direction (system instructions) | - | Referenced by `creative-experience-process.md` | Legacy - not in Claude Code format |

## Responsibility boundaries

| Concern | Owner |
|---------|-------|
| Visual identity, type, composition | `creative-director` |
| Scene and camera architecture | `3d-experience-architect` |
| Timelines and scroll mechanics | `motion-engineer` |
| Models, materials, export | `3d-artist` |
| Verification and evidence | `visual-qa` |

## Skill loading
Skills listed above are declared in each agent's `skills` frontmatter and are preloaded at subagent startup (the full skill content is injected). They are not loaded manually by workflow steps. Preloading does not restrict which other skills an agent may discover.

## Notes
- "Draft - unreviewed" means the definition has not been exercised on a real project or approved by a human. Update after first use.
- Legacy agent: kept in place because `creative-experience-process.md` references its Section 7. Its Markdown is backslash-escaped and it lacks frontmatter. Migration to `.claude/agents/` is PENDING and requires its own task and approval. Review and recommendation: `legacy-agent-review.md` (recommendation: later, not now).
- The legacy agent overlaps conceptually with `creative-director` (creative direction). Until migration is decided, the methodology documents decide precedence: the process documents govern; neither agent overrides them.
