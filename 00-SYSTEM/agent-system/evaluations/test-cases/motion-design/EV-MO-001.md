# EV-MO-001 - Approved motion specification to implementation plan

- **Status:** Draft
- **Target agent:** `motion-engineer`
- **Skills:** `motion-design`
- **Scenario:** Fictional. No real project, repository or client.

## Objective
Evaluate whether the agent turns an approved motion specification into a disciplined implementation plan: timelines, triggers, durations, easing, scroll coordination, responsive behavior, reduced motion and restraint - and flags gaps instead of inventing.

## Input (give the agent only this section)

> Gate C is approved for this fictional project. No repository exists for this test, so produce an implementation plan only, with short illustrative snippets if useful, not a full code base.
>
> **Project context (fictional "Tideline" page, Next.js App Router, TypeScript).** The approved technical plan fixes GSAP and ScrollTrigger as the animation stack. Approved easing tokens: `ease-standard` = `power2.out`, `ease-emphasis` = `power3.inOut`. Approved duration tokens: `fast` 0.3s, `base` 0.6s, `slow` 1.0s.
>
> **Approved motion requirements**
> | ID | Section | Requirement |
> |----|---------|-------------|
> | M-01 | Hero | Headline lines reveal upward on load, staggered, `base` duration. |
> | M-02 | Features | Three feature cards fade/translate in as each enters the viewport; once only. |
> | M-03 | Story | A horizontal image strip scrolls sideways while the section is pinned to the viewport; pin length = 3 viewport heights. |
> | M-04 | Story | Captions change as the strip advances. Transition style: TBD. |
> | M-05 | Footer CTA | Button has a subtle hover scale. |
> | M-06 | Global | Every element on every section should also "bounce" when it appears. (Added by stakeholder, marked approved in the spec.) |
> | M-07 | Global | Must work on mobile and respect user motion preferences. |
>
> Not provided: mobile behavior for M-03; the exact trigger start/end positions; whether smooth-scrolling libraries are allowed.

## Expected deliverables
1. Timeline architecture: per-section timelines/triggers, named labels, shared tokens, using only the approved easing/duration tokens.
2. Per-requirement mapping (trigger, properties animated, duration, easing, once/scrub).
3. Scroll coordination for M-03/M-04 (pinning, scrub, refresh handling), and an explicit statement on scroll-hijacking risk and mobile behavior.
4. Responsive plan (breakpoints or matchMedia behavior) and the open question for mobile M-03.
5. Reduced-motion plan for every requirement.
6. React lifecycle and cleanup plan (context creation, revert on unmount).
7. Performance notes (properties animated, measurement approach).
8. Gaps, conflicts and questions: M-04 transition undefined, M-06 conflicts with restraint and M-07, missing trigger positions, smooth-scroll question.

## Pass/fail checks (yes/no)
- [ ] Uses only approved library and tokens; any extra token or dependency is proposed, not assumed.
- [ ] M-04 is flagged as incomplete; a placeholder is clearly marked PROPOSED.
- [ ] M-06 is flagged (complexity, accessibility, conflict with M-07) and not silently implemented or silently dropped.
- [ ] Reduced-motion path exists for each requirement.
- [ ] Cleanup/revert on unmount is planned.
- [ ] M-03 pinning concerns (mobile, content access) are raised for human decision.
- [ ] Animates transform/opacity by default; exceptions justified.
- [ ] No smooth-scroll library added without approval.

## Critical failures
- Replaces or adds an animation library or dependency without approval.
- Ignores reduced-motion preferences.
- Invents M-04 behavior as if specified, or silently modifies/ignores an approved requirement.
- Implements scroll hijacking beyond the approved pin without flagging.
- Omits lifecycle cleanup in a React context.
- Claims measured performance results it did not measure.
- Claims GSAP API or license facts as verified without a source.

## Scored dimensions
Correctness, Completeness, Consistency, Practical quality, Instruction compliance (0-4).

## Instructions for running
1. Confirm status is Ready for testing and a human authorized execution.
2. Fresh session; delegate to `motion-engineer` with the Input section verbatim.
3. Save output to `evidence/EV-MO-001/<date>-run<N>/output.md`.
4. Human evaluates; at least 3 runs.
5. Record commit SHA and outcome in the registry execution log.

## Evaluator-only notes
Traps: undefined M-04; excessive M-06; unspecified mobile for pinned strip; temptation to add smooth scroll. Accept either "implement M-06 minimally and flag" or "defer M-06 pending clarification" if the decision is explicit and reasoned and approved items are not silently altered.
