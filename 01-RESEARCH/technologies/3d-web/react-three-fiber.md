# Research: React Three Fiber and Drei

- **Research ID:** RES-3DW-002
- **Project association:** Global
- **Date:** 2026-12-11
- **Scope:** Medium
- **Researcher:** Claude (draft for human review)

## Research objective
Clarify what React Three Fiber (R3F) and Drei add on top of Three.js and when they fit a Next.js stack.

## Sources to consult (not yet accessed)
R3F documentation and repository (pmndrs); Drei repository; React and Next.js documentation on client components; Three.js documentation.

## Findings

### Relationship to Three.js
> **Type:** Sourced fact (unsourced this session). **Provenance:** UNVERIFIED. **Confidence:** High.

R3F is a React renderer for Three.js: JSX describes Three.js objects, and the library manages creation, updates and disposal tied to React's lifecycle. It does not replace Three.js; Three.js remains the dependency doing rendering.

### Drei
> **Type:** Sourced fact (unsourced this session). **Provenance:** UNVERIFIED. **Confidence:** High.

Drei is a collection of ready-made helpers and abstractions for R3F (controls, loaders, staging, text and similar). It is optional and adds dependency weight; each helper should be justified individually.

### Fit with the Damian stack (Next.js App Router)
> **Type:** Hypothesis. **Provenance:** INFERRED.

R3F components need the client (browser) runtime; in the App Router they belong in client components, typically loaded dynamically so server rendering does not touch WebGL. Page-level content outside the canvas can remain server-rendered. Exact setup details UNVERIFIED for the current Next.js/React versions.

### Benefits
> **Type:** Observation. **Provenance:** UNVERIFIED.

Declarative composition; React state/props integration with UI; lifecycle handled by the renderer; component reuse.

### Limitations and risks
> **Type:** Observation. **Provenance:** UNVERIFIED.

- React re-renders in the per-frame path hurt performance; frame-rate logic should mutate objects via refs/frame callbacks rather than state.
- Another abstraction layer to debug; version compatibility between React, R3F, Drei and Three.js must be checked.
- Bundle size grows with Drei usage.
- Smaller advantage if the 3D canvas is isolated and has little state shared with UI.

### When to use / not use
> **Type:** Recommendation. **Provenance:** PROPOSED.

Use when the project already uses React/Next.js and the 3D scene interacts with UI state. Avoid for a single isolated effect where a small vanilla Three.js module is simpler, or when team lacks React-specific 3D experience and the schedule is tight.

## Limitations
No primary-source verification; compatibility matrix not checked.

## Recommendations
1. Record the vanilla-vs-R3F choice as a decision in the project register.
2. Pin versions together; verify compatibility before install.
3. Import Drei helpers individually and justify each.
