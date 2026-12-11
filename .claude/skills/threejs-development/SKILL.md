---
name: threejs-development
description: Implementation standards for Three.js and React Three Fiber (with Drei) - renderer setup, scene lifecycle, resource disposal, loading glTF, render loop control and performance. Use only after a 3D scene specification and technical plan are approved.
---

# Three.js development

## When to activate
- Implementing an approved 3D scene in a project repository.
- Reviewing 3D code for lifecycle, disposal or performance problems.

Not for deciding whether to use 3D (see `3d-web-experience`).

## Required inputs
Approved scene spec and technical plan; approved asset list with budgets; chosen approach (vanilla Three.js vs React Three Fiber) recorded as a decision.

## Procedure
1. Confirm the decision and versions in the project's technical plan; do not upgrade or add packages unprompted.
2. Read the relevant research: `01-RESEARCH/technologies/3d-web/threejs.md`, `react-three-fiber.md`, `webgl-performance.md`.
3. Set up renderer with explicit device pixel ratio cap, color management and tone mapping decisions recorded.
4. Load assets through the approved loader path; handle loading and error states.
5. Control the render loop: render on demand when the scene is static; pause when off-screen or tab hidden.
6. Dispose geometries, materials, textures and render targets on teardown.
7. Provide a non-WebGL and reduced-motion fallback as specified.
8. Measure (draw calls, triangles, frame time, memory) against the budget.

## Technical standards
- No `any`; explicit error handling for loaders and context loss.
- Keep scene logic out of UI components; keep React state out of the per-frame path.
- Pin dependency versions per project policy.

## Quality checks
Budgets met on a mid-range mobile profile; no leaks after repeated mount/unmount; context loss handled; accessible HTML alternative for essential content.

## Expected outputs
Implementation in `WEB-PROJECTS/<project>/`; measurement notes.

## Limitations
API details change between versions; verify against the installed version's documentation. Not a shader-authoring guide.

## Related
Skills: `3d-web-experience`, `asset-production`, `motion-design`, `visual-qa`. Agents: `3d-experience-architect`, `3d-artist`.
