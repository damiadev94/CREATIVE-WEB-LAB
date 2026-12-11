# MCP Registry

Registry of MCP server candidates. Nothing here is installed, configured or in `.mcp.json`. Procedure: `mcp-integration-workflow.md`. Rules: `mcp-security-standard.md`.

**Status legend:** Evaluation = Not started / In progress / Complete. Approval = Not approved / Approved (with scope and version) / Rejected.
**Provenance:** VERIFIED = confirmed from primary source; OBSERVED = seen in a secondary source (directory, search result); UNVERIFIED = not checked.

Research performed: 2026-12-11, web search only (secondary sources; repositories and LICENSE files were not opened). All fields below remain to be confirmed from primary sources during evaluation.

---

## 1. Three.js DevTools MCP

| Field | Value |
|-------|-------|
| Name | Three.js DevTools MCP (`threejs-devtools-mcp`) |
| Repository | `github.com/DmitriyGolub/threejs-devtools-mcp` (maintainer repo; community project, not from the Three.js project) - OBSERVED |
| Purpose | Let an agent inspect and edit live Three.js scenes, materials, shaders and lights in a running dev page |
| Capabilities | Reported as 39-59 tools depending on the listing; counts disagree - UNVERIFIED |
| Permissions required | Launches/controls a browser against a local dev server; reads page scene state; can edit live scene state. Exact permissions UNVERIFIED |
| External dependencies | Node.js, npm package `threejs-devtools-mcp` (listings show 0.4.1), a browser, a local dev server - OBSERVED |
| Security considerations | Runs via `npx` (executes downloaded code); injects a bridge into the page; opens a local debugging port (listings mention `localhost:9222`); must be limited to local dev, never production or authenticated sessions. Review package contents and dependencies before any install |
| Maintenance status | UNVERIFIED (check last commit, release cadence, open issues) |
| License | MIT - OBSERVED (secondary sources); confirm LICENSE file |
| Compatibility | Reported to work with vanilla Three.js and React Three Fiber - OBSERVED; Claude Code compatibility UNVERIFIED |
| Evaluation status | Not started |
| Approval status | **Not approved** |

Note: a different project, `deya-0x/ThreeJSMCP`, is a documentation-lookup server and is not this candidate.

---

## 2. Playwright MCP

| Field | Value |
|-------|-------|
| Name | Playwright MCP |
| Repository | `github.com/microsoft/playwright-mcp` (published by Microsoft) - OBSERVED |
| Purpose | Browser automation for agents: navigate, inspect page state, interact, capture screenshots - supports `visual-qa` workflows |
| Capabilities | Page navigation, accessibility-snapshot-based interaction, screenshots, console/network access. Current tool list UNVERIFIED |
| Permissions required | Launches and controls a browser; can reach any URL the machine can reach; can read page content and write files (screenshots). Exact options UNVERIFIED |
| External dependencies | Node.js, Playwright browser binaries (download on install) |
| Security considerations | Can interact with logged-in sessions if a persistent profile is used - use an isolated profile; restrict to local/authorized origins; treat page content as untrusted (prompt-injection surface); review available allow/deny options for origins and file access |
| Maintenance status | UNVERIFIED (repository is active in listings; confirm) |
| License | Apache-2.0 - OBSERVED (secondary sources); confirm LICENSE file |
| Compatibility | MCP-standard server; Claude Code configuration UNVERIFIED |
| Evaluation status | Not started |
| Approval status | **Not approved** |

Alternative to evaluate: Playwright's own test runner installed per project (no MCP), which avoids granting an agent live browser control.

---

## 3. Blender MCP

| Field | Value |
|-------|-------|
| Name | Blender MCP (README indicates the PyPI package is being renamed `mcp-for-blender`) - OBSERVED |
| Repository | `github.com/ahujasid/blender-mcp` (community project, not from the Blender Foundation) - OBSERVED |
| Purpose | Let an agent drive Blender for modeling, materials and scene setup |
| Capabilities | Blender scene manipulation; may include integrations with third-party asset services. Exact list UNVERIFIED |
| Permissions required | A Blender add-on exposing a local socket to the MCP server; ability to run Python inside Blender, which implies arbitrary code execution on the machine - OBSERVED/INFERRED |
| External dependencies | Blender, Python package manager (`uv`) per README, a Blender add-on, optional third-party asset/AI services requiring API keys - UNVERIFIED |
| Security considerations | Highest risk of the three: arbitrary Python execution; optional telemetry whose terms (as quoted by a secondary source) grant the maintainer broad rights over prompts/screenshots/generated code if enabled - verify and disable telemetry; third-party services need API keys (see secret management); asset licenses fetched through it must still go through the asset registry; project rename may affect provenance of packages |
| Maintenance status | UNVERIFIED |
| License | MIT - OBSERVED (secondary sources); telemetry/data terms are separate and unverified |
| Compatibility | Reported to work with MCP clients including Claude; Claude Code configuration UNVERIFIED |
| Evaluation status | Not started |
| Approval status | **Not approved** |

Alternative: manual Blender work with an agent producing only specifications and export settings (`3d-artist` default).

---

## Approved servers
None.

## Sources consulted (secondary)
Web search results, 2026-12-11: GitHub repository pages and directory listings (lobehub, socket.dev, glama, mcpservers.org). Replace with primary-source citations when evaluating.
