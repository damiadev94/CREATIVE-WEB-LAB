---
name: 3d-web-experience
description: Decide whether 3D is justified and architect 3D web experiences - scene inventory, narrative sequencing, camera strategy, 3D/HTML layering, fallbacks and budgets. Use during experience architecture and technical planning for projects with a 3D component.
---

# 3D web experience

## When to activate
- A concept proposes 3D, WebGL or immersive scrolling.
- Experience architecture must specify scenes, camera and fallbacks.

## Required inputs
Approved creative direction; content and goals from the brief; target devices and performance constraints (ask if unknown); audience context.

## Procedure
1. Justify: what does 3D communicate that image, video, SVG or CSS cannot? If nothing, recommend against 3D.
2. List alternatives with trade-offs (payload, effort, accessibility, device reach).
3. If 3D is justified, define: scene inventory, narrative beats mapped to scroll or interaction, camera states and transitions, HTML/canvas layering, loading strategy.
4. Define fallbacks: no WebGL, low power, reduced motion, slow network.
5. Propose budgets (payload, triangles, draw calls, texture memory) as PROPOSED, informed by `01-RESEARCH/technologies/3d-web/webgl-performance.md`.
6. Write requirements with IDs and acceptance criteria; stop for approval.

## Technical standards
- Canvas content that carries meaning needs an HTML equivalent.
- The page must remain usable if 3D fails to load.
- Do not tie critical navigation or conversion actions to the canvas only.

## Quality checks
Each scene has a purpose; fallbacks are written; budgets are testable; scope matches the approved brief.

## Expected outputs
3D section of experience architecture and technical plan; risk list.

## Limitations
Does not create assets or write implementation code. Budgets are proposals until measured on target devices.

## Related
Skills: `threejs-development`, `motion-design`, `asset-production`, `creative-direction`. Agent: `3d-experience-architect`.
