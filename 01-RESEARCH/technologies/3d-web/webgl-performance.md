# Research: WebGL Performance and Browser Constraints

- **Research ID:** RES-3DW-004
- **Project association:** Global
- **Date:** 2026-12-11
- **Scope:** Medium
- **Researcher:** Claude (draft for human review)

## Research objective
Identify the main performance constraints for WebGL content and a basis for budgets.

## Sources to consult (not yet accessed)
MDN WebGL best practices; Three.js manual on disposal and performance; Chrome DevTools performance and GPU documentation; web.dev performance guidance; device/browser support data.

## Findings

### Cost drivers
> **Type:** Observation. **Provenance:** UNVERIFIED. **Confidence:** High (well-known).

Draw calls (CPU-side submission), triangle count, overdraw and transparency, shader complexity, texture memory and resolution, post-processing passes, render resolution (device pixel ratio), shadow maps, and per-frame JavaScript allocations.

### Browser and device constraints
> **Type:** Observation. **Provenance:** UNVERIFIED.

- Mobile GPUs and thermal throttling lower sustained frame rates.
- GPU memory is limited and not directly reported; large uncompressed textures are a common cause of crashes.
- WebGL context can be lost (tab backgrounding, memory pressure) and must be handled.
- Multiple canvases multiply cost.
- Hidden tabs throttle animation; behavior varies by browser.
- Page load: large GLB/textures compete with content for bandwidth.

### Mitigations
> **Type:** Recommendation. **Provenance:** PROPOSED.

Cap device pixel ratio; render on demand when static; pause off-screen; instance repeated meshes; merge static geometry; reuse materials; compress textures and geometry (see `gltf-glb-pipeline.md`); lazy-load the 3D module after critical content; provide static fallback; dispose resources on teardown.

### Budgets
> **Type:** Hypothesis. **Provenance:** INFERRED.

No universal numeric budget exists. Define project budgets from a chosen target device (e.g. mid-range phone) and measure. Any numbers proposed must be labelled PROPOSED until measured on that device.

### Measurement
> **Type:** Recommendation. **Provenance:** PROPOSED.

Measure frame time (not only FPS), draw calls and triangles from the renderer's stats, memory in browser tools, load metrics for the page, using throttled CPU and a real device where possible. Record tool, device and conditions.

## Limitations
No benchmarks performed; no numeric thresholds verified.

## Recommendations
1. Set budgets in the technical plan before implementation.
2. Test on a real mid-range mobile device before Gate D.
3. Make the 3D layer removable without breaking the page.

## Verification register

### Source register
| # | Source | Official URL (expected, not yet opened) | Accessed | Version/release | Claim supported | Status |
|---|--------|------|----------|-----------------|-----------------|--------|
| S1 | MDN WebGL best practices | https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices | Not accessed | TBD | Cost drivers, context loss, best practices | Not accessed |
| S2 | Three.js manual (performance/disposal) | https://threejs.org/manual/ | Not accessed | TBD | Disposal and rendering cost guidance | Not accessed |
| S3 | web.dev performance guidance | https://web.dev/ | Not accessed | TBD | Page load metrics and thresholds | Not accessed |

### Claims requiring primary-source verification
| ID | Claim (location) | Needs | Current tag |
|----|------------------|-------|-------------|
| C1 | Draw calls, overdraw, texture memory as main cost drivers (Cost drivers) | S1, S2 | UNVERIFIED |
| C2 | WebGL context loss handling (Browser constraints) | S1 | UNVERIFIED |
| C3 | Hidden-tab throttling behavior varies by browser (Browser constraints) | S1 | UNVERIFIED |
| C4 | Metric thresholds used in any budget (Budgets) | S3, device testing | UNVERIFIED |

Assumptions: none beyond those tagged above. Deprecated information: none identified (not checked).
