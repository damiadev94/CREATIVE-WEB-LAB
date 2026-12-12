# Research: glTF/GLB Asset Pipeline and Blender

- **Research ID:** RES-3DW-005
- **Project association:** Global
- **Date:** 2026-12-11
- **Scope:** Medium
- **Researcher:** Claude (draft for human review)

## Research objective
Describe the asset path from Blender to the browser and its constraints.

## Sources to consult (not yet accessed)
Khronos glTF specification and extensions registry; Blender manual (glTF export); Three.js loader documentation; documentation of any compression tool considered.

## Findings

### glTF/GLB
> **Type:** Sourced fact (unsourced this session). **Provenance:** UNVERIFIED. **Confidence:** High.

glTF is an open Khronos format for runtime 3D delivery. `.gltf` is JSON with external resources; `.glb` is a single binary container. It carries meshes, materials (PBR metallic-roughness), textures, animations, skins and scene hierarchy.

### Blender as production tool
> **Type:** Observation. **Provenance:** UNVERIFIED.

Blender is open-source 3D software that includes a glTF exporter. Production settings (apply transforms, material mapping, texture handling) determine export quality. Blender-specific shader node setups do not all translate to glTF materials; only a supported subset exports.

### Optimization levers
> **Type:** Observation. **Provenance:** UNVERIFIED.

Reduce triangles; bake detail into textures; shrink and compress textures (GPU-compressed texture formats exist but require runtime support - verify); mesh compression extensions (e.g. Draco, meshopt) require a decoder at runtime; merge materials; remove unused data. Each lever has a runtime and quality trade-off.

### Pipeline
> **Type:** Recommendation. **Provenance:** PROPOSED.

Source (.blend, not shipped) -> export GLB -> optimize -> validate (loads, budgets, names) -> register in asset registry -> integrate. Keep source files versioned separately from runtime bundles.

### Licensing
> **Type:** Observation. **Provenance:** UNVERIFIED.

Third-party models and textures carry varying licenses (attribution, no-commercial, no-derivatives). Every asset requires a registry entry (`00-SYSTEM/templates/asset-registry-template.md`) before use.

### When not to use
> **Type:** Recommendation. **Provenance:** PROPOSED.

For a single product shot or looping background, pre-rendered video or images may outperform real-time 3D in payload and reliability.

## Limitations
No export tested; extension support and compression tooling versions not verified.

## Recommendations
1. Choose compression only after verifying runtime decoder support and measuring benefit.
2. Validate every asset with the `asset-production` checklist.
3. Do not enable Blender MCP until Approved in `00-SYSTEM/integrations/mcp-registry.md`; manual Blender work is the default.

## Verification register

### Source register
| # | Source | Official URL (expected, not yet opened) | Accessed | Version/release | Claim supported | Status |
|---|--------|------|----------|-----------------|-----------------|--------|
| S1 | Khronos glTF 2.0 specification | https://registry.khronos.org/glTF/ | Not accessed | TBD | glTF/GLB structure, PBR materials, extensions | Not accessed |
| S2 | Blender manual - glTF 2.0 add-on | https://docs.blender.org/manual/en/latest/ | Not accessed | TBD | Export options and supported material subset | Not accessed |
| S3 | Three.js loader documentation | https://threejs.org/docs/ | Not accessed | TBD | GLTFLoader and decoder requirements | Not accessed |

### Claims requiring primary-source verification
| ID | Claim (location) | Needs | Current tag |
|----|------------------|-------|-------------|
| C1 | GLB is a single binary container; glTF is JSON plus resources (glTF/GLB) | S1 | UNVERIFIED |
| C2 | Only a subset of Blender shader nodes exports (Blender) | S2 | UNVERIFIED |
| C3 | Draco/meshopt/texture compression need runtime decoders (Optimization) | S1, S3 | UNVERIFIED |
| C4 | GPU texture compression support varies by device (Optimization) | S1, S3 | UNVERIFIED |

Assumptions: none beyond those tagged above. Deprecated information: none identified (not checked).
