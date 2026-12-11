# External Research Protocol

## Purpose

This protocol defines when and how to research information from external sources. It activates only after the Knowledge Retrieval Protocol has confirmed that internal workspace knowledge is insufficient for a specific decision.

External research is never the default starting point. It is a targeted response to a confirmed gap.

---

## When to activate

Activate external research when at least one of the following conditions is true:

- The Knowledge Retrieval Protocol returned NOT FOUND or INSUFFICIENT for information that a specific decision requires.
- Internal knowledge exists but is potentially outdated for a time-sensitive decision.
- A business, strategic, or creative direction decision requires current market evidence.
- Competitive or sector analysis is needed and no current internal research covers the relevant area.
- A technology, library, or technical capability needs to be verified against current documentation.
- Brand strategy development requires understanding a market or competitor the workspace does not cover.
- The user explicitly requests external research on a topic.

Do not activate external research when:

- The internal workspace already contains sufficient and current information on the topic.
- The question can be answered by the user directly and asking them is faster and more reliable.
- The research question is not tied to a specific project decision.
- An internal research document covers the topic well enough for the decision at hand.

---

## Procedure

### Step 1 — Define the research question

State the specific question the research must answer. A research question is not a topic — it is a question whose answer will inform a specific decision.

**Good:** "What visual conventions do premium sustainable architecture firms use in their digital presence?"

**Too broad:** "Research sustainable architecture."

One search session should answer one or two focused questions. If the scope is wider, break it into separate sessions.

### Step 2 — Identify the contributing decision

Before searching, state which project or strategy decision depends on this answer. If no specific decision depends on the answer, do not conduct the research.

This prevents exploratory research from consuming time without contributing to progress.

### Step 3 — Confirm the internal gap

Confirm that the Knowledge Retrieval Protocol has been executed and returned NOT FOUND or INSUFFICIENT for this specific topic. Do not assume the workspace is empty — check it first.

### Step 4 — Formulate targeted queries

Write specific search queries. Prefer queries that target:

- Official sources and documentation.
- Primary research and published studies.
- Original websites rather than aggregator summaries.
- Recent publications when recency matters to the decision.

Avoid queries so broad they return noise, or queries designed to confirm a pre-existing hypothesis rather than test it.

### Step 5 — Evaluate sources before treating findings as reliable

For each source, assess:

- Is it a primary source (original author or publisher) or secondary (summarized by a third party)?
- Does it have a known publication or last-update date?
- Is it promoting a commercial product or service?
- Does it cite its own sources for key claims?

Assign a confidence level to each source before recording its findings (see Knowledge Provenance below).

### Step 6 — Corroborate when stakes are high

For findings that will materially affect project direction, seek a second independent source to corroborate. When corroboration is not possible, record the finding as UNVERIFIED rather than VERIFIED.

Do not treat lack of contradiction as corroboration.

### Step 7 — Classify each finding

Apply the Knowledge Provenance standard (see below) to every finding. Never present an interpretation as a verified fact.

### Step 8 — Record findings and sources

Document all significant findings using the workspace research template: `00-SYSTEM/templates/research-template.md`.

For each finding, record:

- Source name and URL.
- Source type and date of access.
- The specific finding.
- Provenance label and confidence level.
- The decision this finding contributes to.

### Step 9 — Report limitations explicitly

Before concluding a research session, state:

- What was searched and not found.
- Findings where corroboration was not possible (UNVERIFIED).
- Topics where reliable sources were unavailable or contradictory.
- What would require further investigation to resolve.

---

## Source categories

| Research type | Preferred source categories |
|---|---|
| Technical capabilities, libraries, APIs | Official documentation, GitHub repositories, technical specifications, release notes |
| Design and visual references | Awwwards, Godly, Codrops, SiteInspire, Land-book, original studio websites |
| Market and sector research | Industry reports, analyst publications, sector associations, academic research |
| Competitor analysis | Original competitor websites, official documentation, published case studies |
| Audience and UX research | Published UX studies, accessibility guidelines, sector surveys, behavioral research |
| Design trends | Specialized design publications, annual reports from recognized design organizations |

Do not treat the following as independent evidence:

- Press releases or marketing copy.
- Unattributed statistics or claims.
- Promotional content masquerading as research.
- AI-generated summaries without primary source verification.
- One source repeating another source without independent verification.

---

## Knowledge Provenance

Every finding from external research must carry a provenance classification. This standard applies to findings integrated into any project document.

### Provenance labels

| Label | Meaning |
|---|---|
| **OBSERVED** | Directly seen or read from a primary source. The source is cited and can be independently verified. |
| **VERIFIED** | Confirmed by two or more independent sources. Corroboration is explicitly documented. |
| **INFERRED** | Derived from observed evidence through reasoning. Logical but not explicitly stated by any source. |
| **PROPOSED** | An agent recommendation based on observed, verified, or inferred findings. It is not a fact. |
| **UNVERIFIED** | Obtained from a single source that could not be corroborated, or from a source of uncertain reliability. |

### Relationship to research template finding types

The workspace research template (`00-SYSTEM/templates/research-template.md`) uses a parallel classification system. The mapping is:

| Provenance label | Research template type |
|---|---|
| OBSERVED | Observation |
| VERIFIED | Sourced fact |
| INFERRED | Hypothesis |
| PROPOSED | Recommendation |
| UNVERIFIED | *(new — see below)* |

**UNVERIFIED** is an addition not present in the original research template type key. Use it when a finding comes from a single non-primary source or when corroboration was not possible. Record it explicitly rather than treating it as a sourced fact.

### Applying provenance in research documents

When recording a finding in `research-template.md`, extend the type annotation as follows:

```
> **Type:** [Research template type] — [Provenance label]
> **Source:** [#N]
> **Confidence:** High / Medium / Low
> **Contributing to:** [The specific decision this finding informs]
```

Example:

```
> **Type:** Observation — OBSERVED
> **Source:** #2
> **Confidence:** High
> **Contributing to:** Visual identity direction for sustainable architecture brand
```

### PROPOSED findings and approval

A PROPOSED finding or recommendation must never appear in a brief, specification, decision log, or creative direction document as an approved decision until a human explicitly accepts it.

The agent's recommendations are always PROPOSED. They become decisions only when approved.

---

## Order of operations

This protocol always activates after internal knowledge retrieval, never before:

1. Execute the Knowledge Retrieval Protocol (`00-SYSTEM/methodology/knowledge-retrieval.md`).
2. Identify what is NOT FOUND or INSUFFICIENT.
3. Confirm that external research is necessary — not merely convenient or faster.
4. Execute this protocol for specific, decision-bound research questions only.
5. Record findings in `research-template.md` with provenance metadata.
6. Report findings to the user before incorporating them into project decisions.

Do not substitute a web search for a failed internal lookup unless the workspace has been confirmed to lack relevant content on the topic.
