---
name: visual-qa
description: Verify an implemented web experience against its approved specification - visual comparison, responsive, accessibility, performance and cross-browser checks with recorded evidence. Use at the QA phase or whenever conformance evidence is required.
---

# Visual QA

## When to activate
- Implementation exists and acceptance criteria are defined.
- Evidence is needed before Gate D.

## Required inputs
Approved spec with requirement IDs; running build or preview URL; budgets from the technical plan; `00-SYSTEM/standards/quality-standards.md`.

## Procedure
1. Build a test matrix: requirement ID x breakpoint x browser x check type. Mark untestable items.
2. Visual: compare against approved designs at defined breakpoints; log differences with screenshots.
3. Responsive: verify layout at the spec breakpoints plus intermediate widths and orientation changes.
4. Accessibility: keyboard path, focus visibility, contrast, semantic structure, reduced-motion behavior, accessible names. Automated tools find only part of the issues; note manual checks performed.
5. Performance: measure with stated device and throttling; compare to budgets. See `references/report-template.md`.
6. Browser: test the supported browser set defined in the spec.
7. Report using the template. Do not pass a criterion without evidence.

## Technical standards
- Browser automation tools must be approved in `00-SYSTEM/integrations/mcp-registry.md`, or be local project tooling approved by the human.
- Test only local or authorized URLs; never store credentials in reports.

## Quality checks
Findings are reproducible and traced to requirement IDs; unmeasured items are labelled UNVERIFIED.

## Expected outputs
QA report; defect list with severity; Gate D readiness summary (human approves).

## Limitations
Cannot replace testing on real devices; does not fix defects or change the spec.

## Related
Skills: `web-design`, `motion-design`, `threejs-development`. Agent: `visual-qa`.
