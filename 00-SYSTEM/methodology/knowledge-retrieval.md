# Knowledge Retrieval Protocol

## Purpose

This protocol defines how to search the internal CREATIVE-WEB-LAB workspace before generating new content, making recommendations, or seeking information from external sources.

The objective is to prevent duplication of work, to surface existing references and learnings, and to ensure that internal knowledge is used before external research is activated.

---

## When to execute

Execute this protocol at the start of every project kickoff and before any of the following actions:

- Collecting or proposing visual references for a project.
- Defining creative direction.
- Specifying interactions or motion patterns.
- Selecting technologies or implementation approaches.
- Identifying market, audience, or competitive context.

Do not skip this protocol because the workspace "seems empty." Check it. Record what was found and what was not. An empty result is still information: it tells you where the workspace has gaps that external research or future contributions could fill.

---

## Lookup map

The following table defines which workspace folders to consult for each type of information.

| Information needed | Primary folder | Secondary folder |
|---|---|---|
| Previous ideas related to current concept or domain | `03-IDEAS/inbox/`, `03-IDEAS/validated/` | `07-ARCHIVE/` |
| Visual references for a specific industry or concept | `02-INSPIRATION/websites/` | `02-INSPIRATION/visual-styles/` |
| Interaction or motion references | `02-INSPIRATION/interactions/` | `02-INSPIRATION/motion-design/` |
| Component or section references | `02-INSPIRATION/components/` | — |
| Typography references | `02-INSPIRATION/typography/` | `05-DESIGN-SYSTEMS/typography-systems/` |
| Color systems or visual language references | `02-INSPIRATION/visual-styles/` | `05-DESIGN-SYSTEMS/color-palettes/` |
| Animation presets or easing systems | `05-DESIGN-SYSTEMS/animation-presets/` | `02-INSPIRATION/interactions/` |
| Interaction patterns | `05-DESIGN-SYSTEMS/interaction-patterns/` | `02-INSPIRATION/interactions/` |
| Market, audience, or sector research | `01-RESEARCH/markets/` | `01-RESEARCH/competitors/` |
| Competitor or reference site analysis | `01-RESEARCH/competitors/` | `02-INSPIRATION/websites/` |
| Conversion patterns or UX patterns | `01-RESEARCH/conversion-patterns/` | — |
| Technology or implementation research | `01-RESEARCH/technologies/` (3D web: `technologies/3d-web/`) | `05-DESIGN-SYSTEMS/component-patterns/` |
| Design trends | `01-RESEARCH/design-trends/` | — |
| Lessons from past projects | `07-ARCHIVE/` | `04-PROJECTS/PROJECT-INDEX.md` |
| Available reusable assets | `06-ASSETS/` | — |
| Active or recent project registry | `04-PROJECTS/PROJECT-INDEX.md` | — |

---

## Search procedure

The workspace is a file system. The available search tools are:

- **Glob:** find files by path pattern.
- **Grep:** search for specific text within files.
- **Read:** read the full content of a specific file.

There is no semantic or vector search. Retrieval depends on navigating the folder structure and searching for relevant keywords in filenames and document content.

### Step 1 — Identify candidate folders

Based on the project type and the information needed, identify which folders from the Lookup Map are relevant to this lookup. Do not search all folders every time.

### Step 2 — List files in candidate folders

Use Glob to list the files in each candidate folder. For example:

- `02-INSPIRATION/interactions/**/*.md` — all interaction references.
- `01-RESEARCH/**/*.md` — all research documents.
- `07-ARCHIVE/**/*.md` — all archive summaries.

A folder containing only `.gitkeep` has no content. Record it as empty (NOT FOUND).

### Step 3 — Read README files

If a candidate folder has a README, read it. READMEs describe the intended content and organization of the folder. They may reveal that content is organized in a way that affects the search strategy.

### Step 4 — Read likely-relevant files

Based on filenames and folder structure, identify which documents are likely to be relevant to the current project. Read those documents.

Prioritize files whose names suggest a match with the project's domain, industry, interaction type, or visual style.

### Step 5 — Search for specific keywords when needed

If the initial file listing did not surface clearly relevant documents, use Grep to search for specific keywords within the relevant folders.

Search for terms related to:

- The industry or domain (e.g., `architecture`, `pharmaceutical`, `fashion`).
- The interaction type (e.g., `scroll`, `cursor`, `parallax`, `transition`).
- The visual style (e.g., `editorial`, `minimal`, `brutalist`, `dark`).
- The technology (e.g., `WebGL`, `GSAP`, `Three.js`, `Canvas`).

Avoid keywords that are too generic. Terms like `web`, `design`, or `color` will match almost everything and produce noise rather than signal.

---

## Finding classification

After completing the search, classify each lookup result using one of the following states:

| State | Meaning |
|---|---|
| **FOUND** | A directly relevant document exists and contains sufficient information for the current task. |
| **FOUND — INSUFFICIENT** | A relevant document exists but lacks the depth or specificity needed. Useful as a starting point but requires supplementation. |
| **FOUND — POTENTIALLY OUTDATED** | A relevant document exists but may contain stale information. Use with caution and verify critical facts before relying on it. |
| **NOT FOUND** | No relevant document exists in this folder or area of the workspace. |

### Signals of potentially outdated content

A document may warrant the POTENTIALLY OUTDATED classification if it:

- References technology versions or capabilities without noting a source date.
- Describes market conditions or design trends without citing when that information was current.
- Contains information that conflicts with more recent documents in the same area.
- Was added significantly earlier than other documents in the same folder and covers a fast-moving topic.

When a document is classified as POTENTIALLY OUTDATED, do not discard it. Use it as context, note the limitation explicitly, and verify any specific fact that is critical to the current decision.

---

## Lookup record

At the end of each retrieval session, maintain a brief lookup record in the working conversation context. This record does not need to be saved as a file unless the findings are substantial enough to become a research document or require future reference.

Suggested format:

```
Knowledge Retrieval — [date] — [project name or topic]

Consulted:
- [folder or file path]: [state] — [brief note]
- [folder or file path]: [state] — [brief note]

Key findings:
- [one-line summary of relevant content found]

Gaps requiring user input or external research:
- [information needed that was not found internally]
```

---

## Reporting findings to the user

After completing the retrieval, summarize the findings before proceeding.

Report:

- What relevant knowledge exists in the workspace and how it applies to the current task.
- What was searched and not found.
- What was found but is insufficient or potentially outdated.
- What information gaps will need to be filled through user input or, in Phase 2, external research.

Keep the summary concise. The user does not need a file-by-file audit. They need to know:

1. What you already know from the workspace.
2. What you still need and why.

---

## Order of operations

Internal knowledge retrieval always precedes external research.

The sequence is:

1. Execute this protocol.
2. Identify what is FOUND, INSUFFICIENT, POTENTIALLY OUTDATED, or NOT FOUND.
3. For NOT FOUND and INSUFFICIENT items: determine whether user input can fill the gap.
4. For items that genuinely require external research: activate the external research protocol (Phase 2 capability).

Do not substitute a web search for a failed internal lookup unless it has been confirmed that the workspace has no relevant content on the topic.

---

## Limitations

This protocol is bounded by the actual content of the workspace. It cannot surface knowledge that has not been documented.

If the workspace is new or largely empty, most lookups will return NOT FOUND. This is the expected starting state, not a failure of the protocol. It means the workspace has not yet accumulated knowledge on this topic. As more projects are completed and learnings are archived, the value of internal retrieval will increase.
