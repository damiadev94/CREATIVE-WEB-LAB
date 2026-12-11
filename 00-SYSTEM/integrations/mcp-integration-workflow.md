# MCP Integration Workflow

Applies to every new MCP server and every version change. Standard: `mcp-security-standard.md`. Registry: `mcp-registry.md`.

```mermaid
flowchart LR
  N[1 Need] --> C[2 Candidate entry] --> V[3 Verification] --> R[4 Risk review] --> T[5 Isolated trial]
  T --> A{6 Human approval}
  A -->|yes| I[7 Pinned install] --> M[8 Monitor/review]
  A -->|no| X[Rejected - record why]
  M --> U[Removal when no longer needed]
```

## Steps
1. **Need.** State the task, why existing capabilities (local tooling, manual work) are insufficient, and which agent would use it.
2. **Candidate entry.** Add or update the entry in `mcp-registry.md` with status Not started / Not approved.
3. **Verification.** Complete provenance checks from primary sources (standard section 2). Replace OBSERVED/UNVERIFIED with VERIFIED where confirmed, citing sources.
4. **Risk review.** Complete permissions list and data exposure assessment (sections 1 and 5). Decide local/remote suitability.
5. **Isolated trial.** On a throwaway project or environment with no client data and no real credentials, following the proposed commands as written for approval. Record what the server actually did.
6. **Human approval.** Present: purpose, permissions, risks, pinned version, scope (project/user), removal plan. Approval is recorded in the registry with date, version and scope.
7. **Pinned install.** Human runs or explicitly authorizes each command. Configuration lives at project level; contains no secrets. Add to `.mcp.json` only now.
8. **Monitor and review.** Re-verify on upgrade and quarterly. Log incidents.

## Definition of done for an approval
Registry entry complete; all required fields VERIFIED or explicitly accepted as UNVERIFIED by the human; version pinned; permissions scoped; removal procedure noted; agents allowed to use it listed.

## Rules
- No server is installed or configured by an agent without approval for that step.
- No `.mcp.json` entry may exist for a server that is not Approved in the registry.
- Agents referencing MCP tools must name the registry entry that approves them.
