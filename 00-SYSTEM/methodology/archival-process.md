# Archival Process

## Purpose
Define how completed projects are archived and how reusable knowledge is promoted to the central workspace.

## When to archive
Archive a project when it is delivered and there is no ongoing maintenance work. Archiving is not deletion — it preserves history and captures knowledge for future work.

## Steps

### 1. Complete Gate D
Confirm the delivery checklist (`00-SYSTEM/checklists/delivery-checklist.md`) is fully signed off before archiving. Do not archive a project with open blocking issues.

### 2. Identify reusable knowledge
Before archiving, review the project for knowledge worth promoting to the central workspace:

| Knowledge type | Destination |
|---------------|-------------|
| Design patterns, tokens, or systems | `05-DESIGN-SYSTEMS/` |
| Reusable assets with verified licenses | `06-ASSETS/` |
| Market, audience, or technology research | `01-RESEARCH/` |
| Inspiration references worth keeping | `02-INSPIRATION/` |
| Technical approaches worth generalizing | `01-RESEARCH/technologies/` |

Promote knowledge deliberately. Do not bulk-copy project files. Each promoted item should be useful independently of the project it came from.

### 3. Create the archive record
In `07-ARCHIVE/`, create a folder: `07-ARCHIVE/[project-id]-[project-slug]/`

Include:
- `archive-summary.md` — project overview, outcome, key decisions, and lessons learned (use the template below).
- Screenshots of the delivered product (if permitted by the client).
- Link to the project repository and deployment URL.
- Note any promoted knowledge and where it was placed.

### 4. Update the project index
1. Move the project row from Active (or Completed) to Archived in `04-PROJECTS/PROJECT-INDEX.md`.
2. Record the archive path and archived date.

### 5. Close the project repository
- Confirm the repository is merged, tagged, and clean.
- Update the project `CLAUDE.md` phase to Delivery and gate to D.
- Optionally add a final Git tag: `v1.0-delivered`.

---

## Archive summary template

Create this file as `07-ARCHIVE/[project-id]-[project-slug]/archive-summary.md`:

```markdown
# Archive: [Project name]

- **Project ID:** P-XXX
- **Archived date:** YYYY-MM-DD
- **Repository:** [URL or local path]
- **Live URL:** [URL or "taken down"]
- **Client / stakeholder:** [Name or "internal"]

## Outcome
[What was delivered and whether objectives were met.]

## Key decisions
[The most consequential decisions made and why. Focus on decisions that are not obvious from the code.]

## What worked
[Approaches, tools, or processes worth repeating on future projects.]

## What to do differently
[Friction points, mistakes, or better approaches for next time.]

## Promoted knowledge
| Item | Destination in CREATIVE-WEB-LAB |
|------|----------------------------------|
| | |
```

---

## Principles
- Archive proactively — do not leave completed projects in Active indefinitely.
- Promote selectively — only promote knowledge with clear reuse value.
- Preserve context — the archive should allow someone to understand why decisions were made, not just what was built.
- Never delete project history casually. The archive is a preservation step, not cleanup.
