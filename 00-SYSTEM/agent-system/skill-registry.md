# Skill Registry

Index of skills. Procedures live in each `SKILL.md`; this file only indexes them.

| Skill | Path | Purpose | Used by | Origin | Status |
|-------|------|---------|---------|--------|--------|
| `creative-direction` | `.claude/skills/creative-direction/` | Direction options, visual rules, coherence review | `creative-director` | Internal | Draft - unreviewed |
| `web-design` | `.claude/skills/web-design/` | Layout, type, spacing, responsive and accessible UI rules | `creative-director` | Internal | Draft - unreviewed |
| `motion-design` | `.claude/skills/motion-design/` | GSAP/ScrollTrigger motion spec and implementation | `motion-engineer` | Internal | Draft - unreviewed |
| `threejs-development` | `.claude/skills/threejs-development/` | Three.js / R3F implementation standards | `3d-experience-architect` (preloaded as feasibility reference); implementation work after approval | Internal | Draft - unreviewed |
| `3d-web-experience` | `.claude/skills/3d-web-experience/` | Decide and architect 3D experiences | `3d-experience-architect` | Internal | Draft - unreviewed |
| `asset-production` | `.claude/skills/asset-production/` | Asset planning, optimization, export, licensing | `3d-artist` | Internal | Draft - unreviewed |
| `visual-qa` | `.claude/skills/visual-qa/` | Evidence-based verification | `visual-qa` | Internal | Draft - unreviewed |

## Evaluation
No skill or agent has been validated. Test cases and statuses: `evaluations/benchmark-registry.md`.

## External skills
None installed. No external skill is trusted by default; adopting one requires the review in `skill-development-standard.md` (section "External skills") and human approval. Record candidates here before use.

## Shared ownership notes
- The agent and skill both named `visual-qa` live in different namespaces (`.claude/agents/` vs `.claude/skills/`). The agent runs the process; the skill holds the procedure.
- Technical facts are in `01-RESEARCH/technologies/3d-web/`; skills link to them rather than duplicate them.
