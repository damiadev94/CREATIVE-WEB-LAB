# Project Index

Central registry for all web projects. Update this file when a project is created, when its phase or status changes, and when it is delivered or archived.

---

## Active projects

| ID | Name | Type | Description | Local path | GitHub | Deployment | Status | Phase | Last updated | Notes |
|----|------|------|-------------|------------|--------|-----------|--------|-------|--------------|-------|
| P-001 | COTA | Conceptual / Portfolio | Specialty coffee brand — single origin, cartographic identity | `04-PROJECTS/P-001-cota/` | TBD | TBD | Active | Specification | 2026-12-11 | Fully fictional brand. Spec complete, ready for development in WEB-PROJECTS/cota |

---

## Completed projects

| ID | Name | Type | Description | Local path | GitHub | Deployment | Delivered | Notes |
|----|------|------|-------------|------------|--------|-----------|-----------|-------|

---

## Archived projects

| ID | Name | Archive path | Archived date | Notes |
|----|------|-------------|--------------|-------|

---

## How to maintain this index

### When a new project starts
1. Assign the next available ID (`P-001`, `P-002`, etc.).
2. Create the project repository in the sibling `WEB-PROJECTS/[project-slug]/` directory, outside CREATIVE-WEB-LAB.
3. Add a row to **Active projects**.
4. Leave GitHub and Deployment blank until they exist — do not invent URLs.

### When a project advances
- Update **Phase** and **Last updated**.
- Update **Status** when it changes.

### When a project is delivered
1. Move the row from Active to **Completed projects**.
2. Add Deployment URL and Delivered date.

### When a project is archived
1. Move the row from Completed to **Archived projects**.
2. Record the archive path in `07-ARCHIVE/`.

---

## Status values

| Status | Meaning |
|--------|---------|
| Active | In progress — work is ongoing |
| On hold | Paused — waiting for client, assets, or a decision |
| Review | Awaiting approval at a gate |
| Delivered | Live and handed off |
| Archived | No longer active; knowledge preserved |

## Phase values

Discovery → Research → Creative Direction → Specification → Planning → Development → QA → Delivery
