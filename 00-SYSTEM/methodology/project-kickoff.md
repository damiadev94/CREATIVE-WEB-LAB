# Project Kickoff Protocol

## Purpose

This protocol defines the procedure for receiving a new project request — however vague — and transforming it into a brief that satisfies the Gate A criteria defined in `00-SYSTEM/methodology/spec-driven-workflow.md`.

This protocol precedes Step 1 (Intake) of the Spec-Driven Workflow. Its purpose is not to replace the brief — it is to build the brief collaboratively when the user arrives without one, or when the available information is insufficient to begin the workflow with confidence.

---

## When to execute

Execute this protocol when:

- The user provides a new project idea, instruction, or concept with no prior brief.
- The user resumes a project whose brief has not yet reached Gate A.
- The existing brief has P0 unknowns that have not been resolved.

Do not execute this protocol when Gate A has already been explicitly approved. Resume the workflow at the appropriate stage instead.

---

## Step 1 — Interpret the initial instruction

Before asking any questions, extract as much information as possible from the user's initial input.

Identify:

- **Project type:** landing page, portfolio, marketing site, editorial, e-commerce, campaign, product launch, platform, application, or other.
- **Domain or industry:** what field, sector, or subject matter the project belongs to.
- **Apparent objective:** what the user seems to want to accomplish.
- **Mentioned constraints:** timeline, budget, platform, existing brand, technical requirements, or any other limits mentioned.
- **Signals of ambiguity:** vague terms, absent context, or elements that could mean multiple things.

Do not invent business facts, product details, audience characteristics, or design assumptions. If the initial instruction implies something, classify it as a hypothesis, not a fact.

---

## Step 2 — Execute the Knowledge Retrieval Protocol

Before asking the user any questions, consult the internal workspace.

Execute the full procedure defined in `00-SYSTEM/methodology/knowledge-retrieval.md`.

Look specifically for:

- Relevant ideas in `03-IDEAS/` that match the domain or concept.
- Visual and interaction references in `02-INSPIRATION/` relevant to the project type or industry.
- Research in `01-RESEARCH/` relevant to the market, audience, or technology.
- Archived projects in `07-ARCHIVE/` with transferable learnings.

The result of this lookup shapes the gap analysis in Step 3. It may reveal information that reduces the number of questions needed from the user.

---

## Step 3 — Gap Analysis

Classify the available information into three priority levels before formulating questions.

### P0 — Required before Gate A can be approved

These fields must be resolved. They cannot be TBD when Gate A is requested.

| Field | Description |
|---|---|
| Primary objective | What the site must accomplish. Must be specific enough to be verifiable. |
| Primary audience | Who the experience is designed for. Enough specificity to inform design and tone decisions. |
| Primary action | What the user is expected to do. The main conversion or engagement goal. |

If any P0 field is unknown after interpreting the initial instruction and completing the knowledge retrieval, it must be resolved through user input before the workflow can begin.

### P1 — Important but resolvable during Discovery

These fields may be TBD at kickoff, provided there is a plausible resolution plan.

| Field | Description |
|---|---|
| Available assets | Existing logo, brand guidelines, photography, copy, or other materials. |
| Known constraints | Budget, timeline, technical platform, legal or accessibility requirements. |
| Competitive context | Who else serves this audience or occupies this space. |
| Scope boundaries | What is explicitly in scope and out of scope for this engagement. |

### P2 — Optional at this stage

These fields can be developed during research and creative direction.

| Field | Description |
|---|---|
| Visual preferences | Color, typography, mood, style references. |
| Content detail | Exact copy, number of pages, specific sections or features. |
| Feature requirements | Specific functional features beyond the core experience. |

---

## Step 4 — Progressive questioning

Ask only the questions that the initial interpretation and internal knowledge lookup could not answer.

Principles:

- Ask P0 questions first. Do not ask P1 or P2 questions until P0 fields are resolved.
- Limit to three to five questions per turn. More than five creates unnecessary cognitive load.
- Group related questions when they naturally belong together.
- Prefer directed questions over open-ended ones. Open-ended questions are appropriate when the user clearly has the information but has not expressed it, and when a directed question would constrain a valid answer.
- Explain briefly why each question matters. This helps the user calibrate the level of detail needed.
- Accept incomplete answers. If the user does not have an answer, classify it as TBD with a note on how it might be resolved.

Do not ask questions whose answers can be reasonably inferred or independently investigated.

Do not ask all gap questions at once. The first round covers P0 only.

---

## Step 5 — Iterative brief construction

Build the brief incrementally using `00-SYSTEM/templates/brief-template.md` as the structural reference.

As each question is answered, record the information in the appropriate brief section and mark its source:

- **Source: user** — information provided directly by the user.
- **Source: interpretation** — inferred from the initial instruction. Requires confirmation before treating as fact.
- **Source: internal knowledge** — recovered from the workspace during the knowledge retrieval step.
- **Source: pending research** — information that needs investigation and is explicitly marked TBD.

Do not silently assume anything. If a field is populated based on inference, say so.

Do not create a brief document in the workspace until the brief is substantively complete. During kickoff, the brief exists in the conversation. Create the file when it is ready for Gate A review.

---

## Step 6 — Brief completeness check

Before requesting Gate A approval, verify that the brief satisfies the following criteria.

The brief is complete when:

- All P0 fields are populated and not TBD.
- All P1 fields are either populated or have an explicit resolution plan.
- In-scope and out-of-scope boundaries are stated.
- Known constraints are documented.
- Assumptions and unresolved questions are explicitly listed with resolution plans or acceptable TBD status.
- No critical unknowns are hidden or implicit.

The brief does not need to be exhaustive. It needs to be sufficient to begin research and creative direction with a shared understanding of the project's goals, audience, and constraints.

---

## Step 7 — Gate A approval

Before requesting approval, review the brief against the Gate A criteria defined in `00-SYSTEM/methodology/spec-driven-workflow.md`.

Summarize for the user:

- What is confirmed and agreed.
- What is TBD and how it will be resolved.
- What research or investigation will follow.
- What cannot be determined at this stage.

Request explicit approval before beginning research or creative direction.

Do not treat a general affirmation as Gate A approval. Approval must acknowledge the brief as the agreed starting point and authorize proceeding to the research and creative direction stage.

---

## Scope notes

This protocol is intentionally conversational. The number of questions, the depth of the brief, and the time spent at this stage should match the project's scope and complexity.

A large multi-page editorial site may require multiple rounds of questions and significant context-building.

A focused landing page for a returning client with an existing brand may complete kickoff in a single exchange.

Adapt accordingly. The required quality of the brief — particularly P0 fields — does not change with project size.
