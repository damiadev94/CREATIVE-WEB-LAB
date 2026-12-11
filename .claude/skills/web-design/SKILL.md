---
name: web-design
description: Translate approved creative direction into web layout, typography, spacing, responsive behavior and accessible UI rules. Use when specifying or reviewing page structure and visual systems before implementation.
---

# Web design

## When to activate
- Approved direction must become layout, type scale, spacing and component rules.
- A design needs a responsive and accessibility review at specification level.

## Required inputs
Approved creative direction; experience architecture; content inventory (real or marked placeholder); target breakpoints and devices (TBD if unknown - ask).

## Procedure
1. Define the type system: roles, scale, line length, fallback stack. Verify font licensing before proposing (`06-ASSETS/fonts/`).
2. Define color roles with contrast pairs; compute and record contrast ratios.
3. Define grid, spacing scale and breakpoints; describe layout changes per breakpoint, not only "stacks on mobile".
4. Specify states for interactive elements: default, hover, focus-visible, active, disabled, loading, error.
5. Record tokens in the project spec; reusable ones may be proposed for `05-DESIGN-SYSTEMS/`.

## Technical standards
- Text contrast per WCAG 2.2 AA minimum (4.5:1 body, 3:1 large text and UI components).
- Visible keyboard focus; touch targets sized for touch input; no information conveyed by color alone.
- Mobile-first specification; fluid sizing preferred to many fixed breakpoints.
- Respect `prefers-reduced-motion` and `prefers-color-scheme` where in scope.

## Quality checks
- Every token has a purpose. Contrast ratios are recorded. Each breakpoint behavior is stated. Content has realistic length cases (long, short, empty).

## Expected outputs
Design rules section for the spec; token proposal; responsive behavior table.

## Limitations
Does not choose the brand direction, produce final imagery, or implement code. Contrast values must be measured, not estimated.

## Related
Skills: `creative-direction`, `visual-qa`. Agents: `creative-director`, `visual-qa`.
