# Research: GSAP and ScrollTrigger

- **Research ID:** RES-3DW-003
- **Project association:** Global
- **Date:** 2026-12-11
- **Scope:** Medium
- **Researcher:** Claude (draft for human review)

## Research objective
Document GSAP's role in scroll-driven and timeline animation, its fit with 3D, and its constraints.

## Sources to consult (not yet accessed)
gsap.com documentation (core, ScrollTrigger, React guidance via `gsap.context`/React helper); GSAP license page; GSAP changelog.

## Findings

### Role
> **Type:** Sourced fact (unsourced this session). **Provenance:** UNVERIFIED. **Confidence:** High.

GSAP is a general animation engine (tweens and timelines) that can animate DOM, SVG and arbitrary JavaScript object properties. ScrollTrigger is a plugin linking animations to scroll position (scrub, pin, toggle actions).

### Fit with 3D
> **Type:** Hypothesis. **Provenance:** INFERRED.

Because GSAP can tween numeric properties on any object, it can drive Three.js camera or object properties from scroll. The canvas keeps its own render loop; coordinate so values updated by GSAP are read on render and invalidation (for on-demand rendering) is requested when they change.

### Project precedent
> **Type:** Observation. **Provenance:** OBSERVED (project files). **Source:** `04-PROJECTS/P-001-cota/decision-register.md` DR-020, `technical-plan.md`.

P-001 uses GSAP + ScrollTrigger for SVG and scroll reveals with `gsap.context()` cleanup and reduced-motion handling. Reuse that pattern before inventing a new one.

### License
> **Type:** Sourced fact. **Provenance:** UNVERIFIED. **Confidence:** Low-Medium.

GSAP's licensing has changed over time (including its plugins). Verify current terms on the official license page before commercial use and record the result in the project.

### Limitations and risks
> **Type:** Observation. **Provenance:** UNVERIFIED.

- Pinned/scrubbed sections can conflict with mobile browser UI changes and require `ScrollTrigger.refresh()` after layout changes.
- Smooth-scroll libraries combined with ScrollTrigger add integration complexity and can alter native scroll behavior (accessibility concern).
- Cleanup is mandatory in React to avoid duplicate triggers.
- Long pinned sequences can harm usability and content access.

### When to use / not use
> **Type:** Recommendation. **Provenance:** PROPOSED.

Use for coordinated timelines and scroll-linked behavior beyond what CSS offers. Prefer CSS transitions or native scroll-driven CSS features (browser support UNVERIFIED) for simple effects. Avoid scroll hijacking without explicit approval.

## Limitations
No primary-source verification; license terms and current API not confirmed.

## Recommendations
1. Verify license and API against official docs when starting a project.
2. Always provide a `prefers-reduced-motion` path.
3. Follow `motion-design` skill for lifecycle and performance standards.
