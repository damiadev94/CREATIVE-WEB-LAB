# Skill and Agent Development Standard

## Skill format (Claude Code)
- Location: `.claude/skills/<skill-name>/SKILL.md`. Directory name equals the `name` field; lowercase letters, digits, hyphens.
- `SKILL.md` starts with YAML frontmatter containing at least `name` and `description`. The description states what the skill does and when to use it; it is what triggers loading, so make it specific.
- Optional supporting files go in subdirectories (e.g. `references/`) and are linked from `SKILL.md`. Load them only when needed (progressive disclosure).
- Verify frontmatter fields against current Claude Code documentation before relying on optional ones; this standard uses only `name` and `description` for skills.

## Required `SKILL.md` sections
When to activate; Required inputs; Procedure; Technical standards; Quality checks; Expected outputs; Limitations; Related skills and agents.

## Content rules
1. Actionable: numbered procedure, concrete checks, not a topic overview.
2. Focused: keep `SKILL.md` short (target under ~100 lines); move bulk to `references/`.
3. No duplication: link to methodology (`00-SYSTEM/methodology/`) and research (`01-RESEARCH/`) rather than restating.
4. No project-specific facts, client names or secrets.
5. Respect approval gates; never instruct bypassing them.
6. Mark unverified technical claims UNVERIFIED and state how to verify.

## Agent format (Claude Code)
- Location: `.claude/agents/<agent-name>.md`, YAML frontmatter with `name`, `description`, `tools`; body is the system prompt. `model` is omitted to inherit.
- `description` says when to delegate and what is out of scope.
- `skills`: optional YAML list of skill names (directory names under `.claude/skills/`). Listed skills are preloaded at startup with their full content, so list only skills the agent needs on every run; keep others discoverable instead. Do not also instruct the agent to "load" a preloaded skill. Do not list `Skill` in `tools` for preloading. Verified against the official sub-agents documentation (code.claude.com/docs/en/sub-agents) on 2026-12-11 through a documentation-reading helper; confirm exact wording on the live page. Not confirmed there: whether preloading works when `Skill` is omitted from `tools`, and whether preloaded skills must live under `.claude/skills/`. Skills with `disable-model-invocation: true` cannot be preloaded (reported, not confirmed).
- Tools: grant the minimum. No `Bash` unless the agent must run commands; no write tools for read-only reviewers.
- Required body sections: Purpose, Scope, Responsibilities, Inputs, Outputs, Workflow, Constraints, Quality criteria, Handoff conditions.
- No overlapping responsibilities: check `agent-registry.md` before adding.

## Lifecycle
1. Propose (state need, overlap check, existing capability search).
2. Draft in `.claude/`.
3. Register in the relevant registry in the same commit.
4. Review by a human; status moves Draft -> Reviewed -> Active. Moving to Active also requires an evaluation per `evaluations/evaluation-standard.md`.
5. Evaluate (`evaluations/`); use a real project task only with explicit human authorization; record issues; revise.
6. Retire by marking Deprecated in the registry; move to `07-ARCHIVE/` when removed.

## Validation checklist
- [ ] Frontmatter parses; name matches path.
- [ ] Description specific, with exclusions.
- [ ] All required sections present.
- [ ] Every linked path exists.
- [ ] No duplicated source of truth.
- [ ] Tools minimal.
- [ ] Registered.

## External skills
Not trusted by default. Before adoption: record source, author, license, version/commit; read every file including scripts; check for executable code, network access and broad tool permissions; test in isolation; obtain human approval; pin the version; register with Origin = External. Copy in only after approval.
