# 3D Web Research

Reusable technical research on 3D and scroll-driven web experiences. Global scope (not tied to a project).

## Status of these documents
- Date written: 2026-12-11.
- **No finding here has been verified against primary sources in this session.** Technical statements come from prior knowledge and are tagged `UNVERIFIED`. Statements derived by reasoning are `INFERRED`; recommendations are `PROPOSED`. Nothing is `VERIFIED` (the research template requires two independent sources).
- Before a project depends on any version-, API- or license-specific claim, verify it against the official documentation listed under each document's "Sources to consult" and update the tag.
- Operational procedures are not repeated here: see skills `threejs-development`, `motion-design`, `3d-web-experience`, `asset-production`.

## Documents

| Document | Topic |
|----------|-------|
| `threejs.md` | Three.js as the rendering library |
| `react-three-fiber.md` | React Three Fiber and Drei |
| `gsap-scrolltrigger.md` | GSAP and ScrollTrigger |
| `webgl-performance.md` | WebGL performance and browser constraints |
| `gltf-glb-pipeline.md` | glTF/GLB delivery and Blender as production tool |

## How the technologies fit together

```mermaid
flowchart LR
  BL[Blender<br/>production tool] -->|export| GLB[glTF / GLB<br/>delivery format]
  GLB -->|loaded by| TH[Three.js<br/>scene graph + renderer]
  TH -->|WebGL2 / WebGL| GPU[Browser + GPU]
  R3F[React Three Fiber<br/>React renderer for Three.js] --> TH
  DR[Drei<br/>helpers for R3F] --> R3F
  GS[GSAP + ScrollTrigger<br/>timelines and scroll] -->|drives properties of| TH
  GS -->|drives| DOM[HTML/CSS layer]
```

> **Type:** Observation. **Provenance:** UNVERIFIED (prior knowledge; the relationships are widely documented).

- Blender produces; glTF/GLB delivers; Three.js renders; R3F is an optional React binding to Three.js (not an alternative renderer); Drei is an optional helper layer for R3F; GSAP is independent of Three.js and can animate DOM, SVG or Three.js object properties.
- WebGL2 is the underlying API; a newer GPU API (WebGPU) exists in browsers and Three.js has an experimental/evolving path for it - current status UNVERIFIED, check before relying on it.

## Do not assume 3D
> **Type:** Recommendation. **Provenance:** PROPOSED.

The existing project P-001 (COTA) uses GSAP on SVG and explicitly rejects Three.js (`04-PROJECTS/P-001-cota/technical-plan.md`). Treat 3D as a decision with a cost, evaluated in `3d-web-experience`, not as a default.

## Overlap note
`00-SYSTEM/methodology/creative-experience-process.md` (technology table) gives one-line guidance per technology. These documents go deeper; if they diverge, the methodology document governs until reconciled.
