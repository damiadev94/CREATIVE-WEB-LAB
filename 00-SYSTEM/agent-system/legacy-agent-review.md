# Legacy Agent Review: creative-web-spec-architect

- **Date:** 2026-12-11
- **File reviewed (unchanged):** `00-SYSTEM/agents/creative-web-spec-architect/AGENT.md` (2511 lines, 16 numbered sections, backslash-escaped Markdown, no frontmatter)
- **Basis:** section headings and sampled passages (Sections 2 and 14 read; others by heading only). Section-level claims below marked INFERRED were not read in full.

## 1. Responsibilities (from its structure)

| Section | Responsibility |
|---------|----------------|
| 1-2 Identity, primary objective | Senior creative web specialist; produce distinctive, feasible experiences; references are quality benchmarks, not templates |
| 3 Core operating principles | Working principles (INFERRED: specification-first, no blind imitation) |
| 4 Workspace integration | How to use CREATIVE-WEB-LAB folders |
| 5 Core capabilities | Capability catalogue (INFERRED: design, research, interaction, technical architecture) |
| 6 Visual interaction reverse engineering | Decompose reference interactions into specifiable parts |
| 7 Motion and interaction specification standard | Format for interaction specs; **referenced by** `creative-experience-process.md:412` |
| 8 Creative development knowledge | Technology knowledge base |
| 9-10 Project workflow, documentation output contract | Lifecycle and deliverable formats |
| 11-13 Quality, user interaction, research and tool usage | Standards and conduct |
| 14 Scope limitations | Design, research, specification and technical planning only; not production code or deployment |
| 15-16 Session protocol, final principle | Start-up behavior and closing rule |

## 2. Comparison with the new agents

| Area | Legacy | New agents | Relationship |
|------|--------|-----------|--------------|
| Art direction | Yes (identity, principles) | `creative-director` | **Overlap** |
| 3D feasibility and architecture | Section 8 knowledge, technical planning | `3d-experience-architect` | **Overlap** (partial) |
| Motion and interaction specification | Section 7 standard | `motion-engineer` (spec + implementation) | **Overlap** on specification; legacy defines the format |
| Implementation | Explicitly excluded (Section 14) | `motion-engineer` (after Gate C) | Compatible; new agent implements |
| Asset production | Not present (INFERRED) | `3d-artist` | No overlap |
| QA / verification | Quality standards only | `visual-qa` | Different (standards vs execution) |
| Reverse-engineering reference sites | Yes (Section 6) | None | **Unique** |
| Specification engineering / documentation output contract | Yes (Sections 9-10) | None | **Unique** |
| Workspace integration and research protocol usage | Yes | Partly, via skills and methodology | Overlap with methodology documents |

## 3. Unique responsibilities still useful
- Interaction reverse-engineering method (Section 6).
- Interaction/motion specification format (Section 7), already relied on by the methodology.
- Specification engineering and documentation output contract (Sections 9-10).

## 4. Risks of keeping it as is
- Not discoverable by Claude Code (outside `.claude/agents/`, no frontmatter).
- Backslash-escaped text is hard to maintain; it appears to be an export artifact.
- Very large, with overlapping content that now also exists in methodology documents: risk of two sources of truth.
- Overlap with `creative-director` may cause unclear selection once both are available.

## 5. Potential migration strategy (not executed)
1. Human decision on whether a specification-architect agent is wanted at all.
2. Un-escape the Markdown in a separate, reviewed change (no content change).
3. Split by responsibility instead of porting 2511 lines as one agent:
   - Specification-architect agent (specification engineering, documentation contract): small system prompt with frontmatter.
   - Interaction reverse-engineering and the interaction spec format as skills or methodology references.
   - Anything already in `00-SYSTEM/methodology/` removed from the agent in favor of links.
4. Update `creative-experience-process.md:412` and the registries in the same change.
5. Evaluate with the framework in `evaluations/` before marking it Active.

## 6. Recommendation
**Later, not now.** Reasons: the new agents are unvalidated; migrating a second unvalidated agent multiplies uncertainty; the legacy file is still referenced and functional as a document. Revisit after the first evaluation round. Do not migrate without a separate approved task. **Never:** deleting it, since its Section 7 is a dependency.
