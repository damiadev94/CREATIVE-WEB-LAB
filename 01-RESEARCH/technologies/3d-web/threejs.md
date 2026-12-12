# Research: Three.js

- **Research ID:** RES-3DW-001
- **Project association:** Global
- **Date:** 2026-12-11
- **Scope:** Medium
- **Researcher:** Claude (draft for human review)

## Research objective
Decide when Three.js is an appropriate rendering layer for a web experience and what constraints come with it.

## Sources to consult (not yet accessed)
Official documentation and manual at threejs.org; release notes on the project's GitHub repository; browser vendor documentation on WebGL/WebGPU support.

## Findings

### What it is
> **Type:** Sourced fact (unsourced this session). **Provenance:** UNVERIFIED. **Confidence:** High (widely known).

Three.js is a JavaScript library that provides a scene graph, cameras, lights, materials, geometry, loaders and a renderer, mainly over WebGL. It abstracts raw WebGL, but not the cost model of the GPU.

### Strengths
> **Type:** Observation. **Provenance:** UNVERIFIED.

Large ecosystem and examples; loaders for glTF; works without a UI framework; fine control of the render loop; extensible with custom shaders.

### Limitations
> **Type:** Observation. **Provenance:** UNVERIFIED.

- Rendering cost is yours to manage (draw calls, overdraw, texture memory); the library does not make a scene cheap.
- Library API evolves between releases; examples online may target older versions.
- Canvas content is not accessible by default; meaning must be mirrored in HTML.
- Mobile GPUs and thermal limits constrain budgets.
- Not a design tool: art direction and asset quality determine results more than the library.

### When to use
> **Type:** Recommendation. **Provenance:** PROPOSED.

- Real-time interactive 3D that conveys something 2D cannot (product inspection, spatial narrative, data in space).
- Custom shader or particle effects tied to the concept.
- The team accepts an asset pipeline and performance testing budget.

### When not to use
> **Type:** Recommendation. **Provenance:** PROPOSED.

- Content is flat, editorial or SVG-appropriate. (Example, historical and project-specific: the approved P-001 COTA v1.0 technical plan chose SVG for its 2D cartographic elements. This is not a global rule, and any later COTA direction is exploratory until approved in its own decision register.)
- A pre-rendered video or image sequence achieves the same effect with less risk.
- Target audience relies on low-power devices or constrained bandwidth and no fallback is acceptable.
- Timeline or budget lacks room for testing on real devices.

### Vanilla vs React Three Fiber
> **Type:** Hypothesis. **Provenance:** INFERRED.

Vanilla Three.js suits a self-contained canvas or non-React stack; R3F suits scenes embedded in a React/Next.js app that share state with UI (see `react-three-fiber.md`). The choice is a PROPOSED decision per project.

## Limitations
No primary-source verification; no benchmark performed; version-specific behavior not checked.

## Implications
Treat Three.js as a justified, budgeted choice. Pin the version and verify API against its documentation at the start of implementation.

## Recommendations
1. Evaluate 3D need via `3d-web-experience` before selecting Three.js.
2. Define budgets before building (see `webgl-performance.md`).
3. Plan HTML equivalents and fallbacks for meaningful canvas content.

## Verification register

### Source register
| # | Source | Official URL (expected, not yet opened) | Accessed | Version/release | Claim supported | Status |
|---|--------|------|----------|-----------------|-----------------|--------|
| S1 | Three.js documentation and manual | https://threejs.org/docs/ | Not accessed | TBD | Renderer, scene graph, loaders, disposal, API stability | Not accessed |
| S2 | Three.js repository releases | https://github.com/mrdoob/three.js | Not accessed | TBD | Release/version information, WebGPU status | Not accessed |

### Claims requiring primary-source verification
| ID | Claim (location) | Needs | Current tag |
|----|------------------|-------|-------------|
| C1 | Scene graph, renderer and loaders exist as described (What it is) | S1 | UNVERIFIED |
| C2 | WebGL is the main backend; WebGPU path status (README, fit) | S1, S2 | UNVERIFIED |
| C3 | API changes between releases (Limitations) | S2 | UNVERIFIED |
| C4 | Resource disposal is manual (webgl-performance, skill) | S1 | UNVERIFIED |

Assumptions: none beyond those tagged above. Deprecated information: none identified (not checked).
