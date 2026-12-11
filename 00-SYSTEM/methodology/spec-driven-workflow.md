# Spec-Driven Workflow

## Lifecycle
1. Intake: capture the idea, business context, goals, constraints, and available materials. When brand work is required (new brand or unclear positioning), activate the Brand Strategy Process (`00-SYSTEM/methodology/brand-strategy-process.md`) within this stage and produce a Brand Brief before proceeding.
2. Research: investigate audience, market, competitors, references, and relevant technical approaches. Internal knowledge retrieval (`00-SYSTEM/methodology/knowledge-retrieval.md`) always precedes external research. External research is activated only when the workspace has insufficient or outdated information for a specific decision (`00-SYSTEM/methodology/external-research-protocol.md`).
3. Creative direction: explore, develop, and approve the creative experience concept. Activate the Creative Experience Director capability to detect scope, retrieve relevant internal references, explore differentiated directions, develop the selected concept, evaluate it technically and creatively, and prepare the implementation handoff. The workflow must scale to the actual request — a focused creative task does not require the full website lifecycle. See `00-SYSTEM/methodology/creative-experience-process.md` for the complete process. If brand strategy work was conducted, the Brand Brief must be substantively complete before creative direction begins.
4. Experience architecture: define page structure, content hierarchy, navigation, and interaction model.
5. Specification: document requirements, content, visuals, motion, responsive behavior, assets, and acceptance criteria.
6. Technical planning: select architecture, stack, components, integrations, and implementation approach.
7. Approval gate: resolve critical unknowns and obtain approval before implementation.
8. Implementation: build against the approved spec.
9. QA: audit visual fidelity, functionality, responsiveness, accessibility, and performance.
10. Delivery: deploy, document, capture screenshots, and prepare the portfolio case study.

## Rules
- Do not confuse a brief with a specification.
- Do not confuse a visual reference with an implementation requirement.
- Record assumptions and decisions.
- Use explicit `TBD` markers for unresolved items; do not disguise uncertainty.
- Requirements should be testable where possible.
- Any approved scope change must be reflected in the spec and acceptance criteria.
- A gate is not passed merely because its documents exist. Each criterion must be reviewed and explicitly approved by a human before proceeding.
- External research findings are classified as OBSERVED, VERIFIED, INFERRED, PROPOSED, or UNVERIFIED. A PROPOSED finding is an agent recommendation — it does not become a decision until explicitly approved.
- Brand strategy decisions are PROPOSED until recorded in an approved Brand Brief. No creative direction work may begin on the basis of a proposed but unapproved brand position.

## Approval gates

### Gate A — Brief and project goals

**Purpose:** Confirm the project is worth pursuing and that its goals, context, and constraints are well enough understood to begin research and creative direction.

**Required inputs:**
- Completed `brief.md` using the brief template.
- Stakeholder or client input if applicable.

**Required deliverables:**
- `brief.md` with no unresolved P0 unknowns.

**Validation criteria:**
- Business context is clear and accurately described.
- Primary objective is defined and measurable or observable.
- Audience is described with enough specificity to inform design decisions.
- Known constraints (budget, timeline, platform, legal, technical) are documented.
- In-scope and out-of-scope boundaries are explicitly stated.
- All P0 unknowns have a resolution plan.

**Exit conditions:**
- All validation criteria are met.
- No TBD items on critical requirements (objective, audience, primary action).

**Human approval required:** Yes — explicit sign-off before beginning research or creative direction.

---

### Gate B — Creative direction and experience concept

**Purpose:** Confirm the visual and experiential direction before writing detailed requirements. Prevents wasted specification work on an unapproved direction.

**Required inputs:**
- Gate A approved.
- Research findings (audience, market, references).
- Creative direction document with concept, visual principles, and reference analysis.
- Experience architecture document with sitemap, section hierarchy, and user journeys.

**Required deliverables:**
- Approved creative direction document (using `00-SYSTEM/templates/creative-concept-template.md` or equivalent).
- Approved experience architecture document.

**Validation criteria:**
- Creative direction is distinctive and appropriate to the project goals and audience.
- References are analyzed by observable attributes — not merely listed as links.
- Creative concepts are marked APPROVED, not merely PROPOSED or SELECTED.
- Experience architecture shows page hierarchy, section order, and primary user journeys.
- Mobile experience is explicitly addressed — not deferred to later.
- Assets required by the direction are identified, with their source or production method noted.
- No direction-level conflicts remain unresolved.

**Exit conditions:**
- Creative direction and experience architecture are approved in writing or recorded in the decision log.

**Human approval required:** Yes — explicit sign-off before writing the specification.

---

### Gate C — Specification and technical plan

**Purpose:** Confirm that requirements are complete, testable, and implementable before any code is written.

**Required inputs:**
- Gate B approved.
- Completed `spec.md` with acceptance criteria for each section.
- Completed `technical-plan.md` with stack, architecture, and implementation sequence.

**Required deliverables:**
- Approved `spec.md`.
- Approved `technical-plan.md`.

**Validation criteria:**
- Every page section has stated acceptance criteria.
- Motion and interactions are fully described (trigger, initial state, end state, timing, easing, reduced-motion behavior).
- Responsive behavior is defined for all required breakpoints.
- Asset production plan is complete — no assets are TBD that would block implementation.
- Technical plan addresses performance targets, accessibility conformance, and deployment strategy.
- No TBD items that would block implementation.
- Implementation sequence is defined and agreed.

**Exit conditions:**
- Spec and technical plan are approved in writing.
- Implementation sequence is confirmed.

**Human approval required:** Yes — explicit sign-off before writing any production code.

---

### Gate D — QA and delivery

**Purpose:** Confirm that the delivered result meets the approved requirements before final handoff.

**Required inputs:**
- Gate C approved.
- Deployed build accessible at the production or staging URL.
- Completed QA review comparing the build against each acceptance criterion in `spec.md`.
- Completed `delivery-checklist.md` from `00-SYSTEM/checklists/`.

**Required deliverables:**
- QA report documenting the result for each acceptance criterion (pass / fail / accepted deviation).
- Completed and signed-off delivery checklist.

**Validation criteria:**
- All acceptance criteria are met, or deviations are explicitly documented and accepted.
- No critical functional, visual fidelity, or accessibility issues remain open.
- Performance targets from the technical plan are met.
- Repository is clean, documented, and contains no secrets or credentials.
- Asset registry is complete and all licenses verified.

**Exit conditions:**
- All open issues are resolved or accepted.
- Delivery checklist is signed off.

**Human approval required:** Yes — explicit sign-off before closing the project and beginning archival.
