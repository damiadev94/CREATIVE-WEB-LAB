---
name: asset-production
description: Plan, source, optimize, export and register web assets, especially 3D models in glTF/GLB, textures and licensing records. Use when a scene needs assets or when assets must be validated against budgets.
---

# Asset production

## When to activate
- A scene specification needs an asset list.
- An asset must be acquired, produced, optimized or validated.

## Required inputs
Approved scene spec; budgets (file size, triangles, texture dimensions); approved material and mood rules; existing registry in `06-ASSETS/` or the project.

## Procedure
1. Check `06-ASSETS/` and registries for reusable assets first.
2. For each needed asset define: ID, purpose, budget, source (produced / licensed / free-license), license requirements.
3. Verify license for commercial use and modification before use; record it using `00-SYSTEM/templates/asset-registry-template.md`.
4. Produce or specify production per `01-RESEARCH/technologies/3d-web/gltf-glb-pipeline.md`.
5. Validate with `references/validation-checklist.md`; record measured values.
6. Report budget deviations as proposals.

## Technical standards
- Prefer glTF/GLB for runtime delivery; keep source files (e.g. .blend) outside runtime payloads.
- Name nodes and materials consistently; document animation clip names.
- Texture size and compression choices follow the approved budget.

## Quality checks
See `references/validation-checklist.md`.

## Expected outputs
Asset brief, registry entries, validation record.

## Limitations
Does not grant legal clearance - ambiguous licenses go to the human. Does not use Blender MCP unless it is Approved in the MCP registry.

## Related
Skills: `threejs-development`, `3d-web-experience`. Agent: `3d-artist`.
