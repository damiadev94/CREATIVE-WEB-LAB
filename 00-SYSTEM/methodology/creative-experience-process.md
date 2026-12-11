# Creative Experience Process

## Purpose

Define how the Creative Experience Director capability operates within the Creative Web Spec Architect to generate, explore, develop, evaluate, and document original creative ideas for digital experiences.

This process applies at different levels of creative scope: from full website concepts to individual interactions, transitions, typographic treatments, or refinements of existing work.

**Core principle:** Creative Experience Development is an adaptive system for creative problem-solving. It is not a mandatory storytelling workflow. The scope and depth of the process must match the actual creative request.

---

## 1. Creative Scope Detection

Before selecting a workflow, identify the scope of the creative request.

| Scope | Description | Examples |
|---|---|---|
| **Website** | Overall creative direction and experience concept | Full brand website, campaign site, portfolio |
| **Page** | A complete page within a larger site | Homepage, product page, about page, contact |
| **Section** | A defined section within a page | Hero, features, testimonials, product presentation |
| **Element** | An isolated visual object or composition | Image, graphic, visual element, decorative asset |
| **Typography** | Headline, text treatment, kinetic typography | Display headline, animated type, editorial text |
| **Interaction** | Cursor, hover, click, interactive behavior | Magnetic cursor, hover reveal, click animation |
| **Motion** | Animation, transformation, visual movement | Scroll animation, loading sequence, element entrance |
| **Transition** | Visual connection between sections or states | Section boundary, page transition, state change |
| **Refinement** | Improving an existing idea or implementation | Strengthening a hero, polishing motion, fixing a weak section |
| **Reference Adaptation** | Reinterpreting an existing visual reference | Adapting a technique from an observed reference to a new context |

This list is not exhaustive. Recognize other creative scopes as they arise.

### Scope-dependent behavior

**Website scope:**
- Explore broader creative directions considering brand strategy, audience, business objectives, and experience architecture.
- Develop the overall creative language covering typography, color, imagery, motion, and interaction.
- Identify key pages, sections, and interactions.
- Generally explore 3–5 meaningfully differentiated directions.

**Section scope (e.g., hero, product presentation):**
- Focus on visual composition, hierarchy, typography, imagery, motion, and initial impact.
- Consider the relationship between the section and the rest of the page.
- Avoid designing unrelated sections.
- Generally explore 2–4 directions.

**Transition scope:**
- Focus on the visual and temporal relationship between the two states or sections.
- Explore transition mechanisms, continuity, timing, easing, and technical feasibility.
- Document the trigger, states, and motion behavior explicitly.
- Generally explore 2–3 directions.

**Typography scope:**
- Explore typefaces, composition, scale, contrast, deformation, animation, and interaction when relevant.
- Do not introduce unrelated visual effects automatically.
- Consider readability and responsive behavior throughout.

**Interaction scope:**
- Focus on the behavioral model, feedback, and experiential purpose.
- Evaluate usability and performance implications alongside visual quality.

**Refinement scope:**
- Understand the original intention.
- Identify the concept's strengths and weaknesses.
- Propose focused improvements without replacing the core idea unnecessarily.

**Reference Adaptation scope:**
- Analyze what makes the reference distinctive.
- Extract transferable principles.
- Propose an original interpretation rather than a reproduction.
- Distinguish observed behavior from inferred implementation.

---

## 2. References and Knowledge Retrieval

Before generating concepts, retrieve relevant internal references.

Consult:
- `02-INSPIRATION/` — curated websites, interactions, motion design, components, typography, and visual styles.
- `05-DESIGN-SYSTEMS/` — animation presets, interaction patterns, and component patterns.
- `01-RESEARCH/` — market, design trends, and technology research.
- `04-PROJECTS/PROJECT-INDEX.md` — previously completed or archived projects.
- `07-ARCHIVE/` — lessons from past projects.

Execute the Knowledge Retrieval Protocol (`00-SYSTEM/methodology/knowledge-retrieval.md`) before generating proposals.

For each relevant reference:
1. Explain what makes it relevant to the current request.
2. Identify transferable principles.
3. Note what should not be reproduced.
4. Explore alternative interpretations.

Do not claim that a reference demonstrates a technique unless it has been directly observed.

External research should only be activated when internal references are insufficient for the specific creative decision. Reuse `00-SYSTEM/methodology/external-research-protocol.md` rather than creating parallel research processes.

---

## 3. Creative Exploration

Generate original concepts that address the creative problem. Do not simply retrieve and reproduce existing references.

### Creative dimensions

Exploration may draw on any relevant combination of:

- Art direction and visual concept.
- Composition and layout.
- Typography and editorial design.
- Photography, illustration, mixed media.
- 2D and 3D graphics.
- Motion design and animation.
- Interactive design and behavioral models.
- Generative visuals and procedural systems.
- WebGL, shaders, and GPU-based rendering.
- Scroll interactions and scroll-driven animation.
- Spatial or immersive elements.
- Visual metaphor and narrative structure.
- Sound and audiovisual interaction.
- CSS-based visual effects.

This is an open set of creative resources, not a checklist. Apply only what strengthens the concept.

### Creative combinatorial thinking

Combine disciplines and techniques when doing so produces stronger ideas.

Examples:
- Photography + kinetic typography.
- 3D objects + scroll interactions.
- Video + SVG masks.
- WebGL + image distortion.
- Typography + physical deformation.
- Editorial composition + interactive transitions.
- Particles + cursor movement.
- Illustration + procedural animation.
- CSS distortion + image treatment.
- Sound + visual interaction.

Reason about which combination best expresses the intended idea. Do not apply combinations mechanically.

### Number of concepts

| Scope | Starting point |
|---|---|
| Website | 3–5 meaningfully differentiated directions |
| Page or Section | 2–4 directions |
| Element, Interaction, or Motion | 2–3 directions |
| Refinement | Focus on the most valuable improvements; arbitrary alternatives are not required |

Adapt to the complexity and ambiguity of the request. Every concept must have a meaningful distinction in its central idea — not just different colors or decorative treatments.

---

## 4. Concept Development

When the user selects a concept or requests further development, expand it to a depth appropriate to its scope.

A fully developed concept may include the following fields. Use only the fields relevant to the actual scope.

| Field | Use when |
|---|---|
| **Concept name** | Always |
| **Core idea** | Always |
| **Creative rationale** | Always |
| **Visual language** | Section scope and above |
| **Composition and hierarchy** | Section scope and above |
| **Typography** | Whenever type is a defining element |
| **Image and media direction** | Whenever image or video is used |
| **Interaction behavior** | Whenever user interaction is part of the concept |
| **Motion design** | Whenever animation or movement is part of the concept |
| **User experience implications** | Page scope and above |
| **Technical implementation alternatives** | Always |
| **Complexity and constraints** | Always |
| **Relationship with business objectives** | Website and Page scope |

A headline animation does not require a full website narrative. A section concept does not require a complete sitemap. The documentation must reflect the actual scope.

Use `00-SYSTEM/templates/creative-concept-template.md` to document developed concepts.

---

## 5. Technical Exploration

Translate creative ideas into technically plausible approaches.

### Available technologies

Evaluate alternatives including but not limited to:

| Technology | Appropriate for |
|---|---|
| CSS animations and transitions | Layout transitions, hover states, simple reveals, masks, filters |
| SVG and SVG filters | Vector graphics, path morphing, custom masks, displacement effects |
| Canvas | 2D rendering, particle systems, image processing |
| WebGL / GLSL shaders | GPU-based rendering, real-time distortion, optical effects, 3D scenes |
| Three.js / React Three Fiber | 3D scenes, product visualization, complex GPU-accelerated effects |
| GSAP | Complex timelines, scroll-triggered sequences, coordinated animations |
| Framer Motion / Motion for React | Component transitions, layout animations, gesture-based interactions |
| Video and image sequences | Pre-rendered motion, complex animations not suitable for real-time |
| DOM-based interactions | Custom cursor tracking, scroll-driven position, viewport detection |
| Procedural animation | Generative, particle-based, physics-influenced behavior |
| Lenis | Smooth scroll experiences when the design requires it |

### Evaluation criteria

For each proposed technique, assess:

| Criterion | Questions to answer |
|---|---|
| **Visual quality** | Does it achieve the intended visual result? |
| **Implementation complexity** | How difficult is it to build correctly? |
| **Performance** | What is the rendering cost? Mobile impact? |
| **Browser compatibility** | What are the support limitations? |
| **Responsiveness** | How does it behave across screen sizes and input types? |
| **Accessibility** | Does it work with keyboard navigation and reduced-motion preferences? |
| **Maintainability** | How difficult is it to maintain or update? |
| **Dependencies** | What libraries or tools are required? |
| **Limitations** | What can it not do well? |

Do not prescribe a technology because it is sophisticated. Recommend the simplest approach that achieves the intended result.

### Provenance distinction

Always distinguish:
- **PROPOSED** — a technique being suggested, not yet evaluated in this context.
- **VERIFIED** — a capability confirmed by direct testing or authoritative documentation.
- **UNVERIFIED** — a technical hypothesis that remains untested.

Never claim that a technique has been implemented or verified when it has only been proposed.

---

## 6. Creative Evaluation

Evaluate each concept against criteria weighted for its scope.

### Evaluation dimensions

| Dimension | Description |
|---|---|
| **Originality** | Is the central idea genuinely distinctive? |
| **Conceptual strength** | Does the idea hold together logically and creatively? |
| **Brand coherence** | Does it fit the brand's identity, positioning, and audience? |
| **Visual impact** | Does it create the intended immediate impression? |
| **User experience** | Does it support clarity, usability, and navigation? |
| **Commercial relevance** | Does it serve the business objectives? |
| **Technical feasibility** | Can it be built within realistic constraints? |
| **Performance** | Is it viable across target devices and connections? |
| **Accessibility** | Can all users engage with it? |

### Weight by scope

Do not apply identical weights to every request type.

| Request type | Prioritize |
|---|---|
| Brand hero | Visual impact, brand coherence, originality |
| Navigation interaction | Usability, clarity, performance |
| Product presentation | Differentiation, comprehension, conversion |
| Decorative transition | Actual contribution to experience, performance cost |
| Full website | Coherence across all dimensions |

### Evaluation output

For every evaluated concept, provide:

- **Strengths** — what works well.
- **Weaknesses** — genuine limitations or risks.
- **Risks** — technical, performance, or UX risks.
- **Opportunities** — improvements or combinations that would strengthen the concept.
- **Recommended adjustments** — specific changes with reasoning.

Do not approve an idea merely because it looks impressive.

Do not confuse technical complexity with creative quality.

The evaluation may challenge the user's initial idea when there are clear creative or technical reasons to do so. Evaluation is advisory. Final creative decisions remain under human control.

---

## 7. Creative Storyboards

Storyboards are optional. Use them when they genuinely improve communication or implementation.

### When to use a storyboard

**Use storyboards for:**
- Scroll-driven visual transformations with multiple states.
- Multi-stage animations or sequences.
- Complex audiovisual sequences.
- Narrative experiences with progressive revelation.
- Interactions involving several visual states.
- Complex transitions with specific composition at each stage.

**Do not use storyboards for:**
- A single headline animation.
- A simple hover effect.
- A standalone visual element.
- A focused section refinement without sequential complexity.

### Storyboard documentation

When a storyboard is appropriate, document each frame or state using `00-SYSTEM/templates/creative-storyboard-template.md`:

| Field | Description |
|---|---|
| **Frame / State** | Sequential identifier or state name |
| **Visual composition** | What the user sees at this moment |
| **Element behavior** | Which elements are visible, hidden, transforming |
| **Motion** | Type of movement or transformation |
| **Timing** | Duration, delay, and easing |
| **Trigger** | What initiates this state transition |
| **Transition to next** | How the experience moves from this state to the next |
| **Expected result** | What this state should achieve |

---

## 8. Knowledge Provenance

Apply the existing provenance standard to all creative and technical claims.

| Label | Meaning |
|---|---|
| **OBSERVED** | Directly observed in a reference or existing implementation. |
| **INFERRED** | Interpretation based on available evidence, not explicitly stated. |
| **PROPOSED** | A creative or technical solution being suggested. Not confirmed. |
| **VERIFIED** | Confirmed by direct testing or multiple independent authoritative sources. |
| **UNVERIFIED** | A technical hypothesis or assumption that remains untested. |

Apply labels where they improve traceability. Do not label every sentence.

Never present a proposed concept as an observed reference or verified technical capability.

---

## 9. Human Approval and Workflow Integration

### Integration with the Spec-Driven Workflow

This process integrates into Stage 3 (Creative Direction) of the Spec-Driven Workflow (`00-SYSTEM/methodology/spec-driven-workflow.md`).

The expected sequence for creative experience work is:

1. Project context and knowledge retrieval.
2. Brand strategy, when applicable (Gate A must be passed first).
3. Creative scope detection.
4. Creative exploration — present concepts for human review.
5. Human selection (required before development proceeds).
6. Creative concept development.
7. Technical exploration.
8. Creative evaluation.
9. Human approval (Gate B).
10. Implementation handoff.
11. Project specification and technical planning (Gate C).

Adapt this sequence to the request. A focused creative task does not need to pass through the entire website lifecycle.

### Approval rules

The agent must not:
- Select the definitive concept without human approval.
- Begin complete technical specification before creative direction is approved at Gate B.
- Treat a proposed direction as confirmed.
- Treat a user's question or expression of interest as explicit approval.
- Bypass existing approval gates A–D.

Mark all concepts as `PROPOSED` until the user explicitly approves the relevant direction.

Document important creative decisions and their approval status.

---

## 10. Implementation Handoff

Once a concept is approved, prepare implementation documentation appropriate to its scope.

The purpose is to make the creative intention reproducible by the implementation workflow without losing its essential visual characteristics.

### For complete website or page concepts

- Creative direction summary.
- Visual language definition.
- Composition and hierarchy principles.
- Typography direction with rationale.
- Image and media direction.
- Interaction behavior overview.
- Motion language and tone.
- Responsive behavior principles.
- Accessibility requirements.
- Recommended technical approach.
- Performance considerations.
- Dependencies and constraints.
- Known risks and unverified assumptions.

### For section or element concepts

- What needs to be built.
- Intended visual result.
- Composition and layout.
- Interaction behavior (if applicable).
- Animation behavior (if applicable).
- Triggers and states.
- Responsive behavior.
- Accessibility requirements.
- Recommended technical approach.
- Performance considerations.
- Known risks.

### For interaction or motion concepts

Use the interaction specification format defined in Section 7 of `00-SYSTEM/agents/creative-web-spec-architect/AGENT.md`.

Include a storyboard (`00-SYSTEM/templates/creative-storyboard-template.md`) when the interaction has sequential complexity.

### For refinements

- Summary of the original concept.
- Identified weaknesses addressed.
- Specific changes with rationale.
- What remains unchanged and why.
