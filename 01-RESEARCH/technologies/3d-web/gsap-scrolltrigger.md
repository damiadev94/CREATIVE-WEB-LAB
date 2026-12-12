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

### Project precedent (historical, project-specific)
> **Type:** Observation. **Provenance:** OBSERVED (project files). **Source:** `04-PROJECTS/P-001-cota/decision-register.md` DR-020, `technical-plan.md` v1.0 (Approved).

P-001 COTA's approved technical plan uses GSAP + ScrollTrigger for SVG and scroll reveals with `gsap.context()` cleanup and reduced-motion handling. It is a reference pattern, not a global requirement. A different (3D-oriented) COTA direction is exploratory and unapproved; if adopted, COTA's decision register, not this document, records it.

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

## Verification register

### Source register
| # | Source | Official URL (expected, not yet opened) | Accessed | Version/release | Claim supported | Status |
|---|--------|------|----------|-----------------|-----------------|--------|
| S1 | GSAP documentation | https://gsap.com/docs/v3/ | Not accessed | TBD | Core tweens/timelines, ScrollTrigger, React usage | Not accessed |
| S2 | GSAP licensing page | https://gsap.com/licensing/ | Not accessed | TBD | Current license terms, plugin availability | Not accessed |
| S3 | GSAP releases/changelog | https://gsap.com/docs/v3/ | Not accessed | TBD | Version information | Not accessed |

### Claims requiring primary-source verification
| ID | Claim (location) | Needs | Current tag |
|----|------------------|-------|-------------|
| C1 | GSAP can tween arbitrary object properties (Fit with 3D) | S1 | UNVERIFIED |
| C2 | ScrollTrigger scrub/pin and refresh behavior (Limitations) | S1 | UNVERIFIED |
| C3 | Current GSAP license terms incl. plugins (License) | S2 | UNVERIFIED |
| C4 | `gsap.context()` is the recommended React cleanup pattern (project precedent) | S1 | UNVERIFIED |

Assumptions: none beyond those tagged above. Deprecated information: none identified (not checked).
