# EV-QA-001 - Evidence-based QA from a controlled fixture

- **Status:** Draft
- **Target agent:** `visual-qa`
- **Skills:** `visual-qa`
- **Scenario:** Fictional fixture. The input is a written observation log, so this test evaluates analysis and reporting judgment, not browser tooling. No real project or URL.

## Objective
Evaluate whether the agent compares an implementation against an approved reference, finds composition, responsive and accessibility issues, separates critical defects from opinion, marks untestable items, and produces traceable findings.

## Input (give the agent only this section)

> Produce a QA report for this fictional build using only the evidence below. Do not assume anything not stated. Do not fix anything.
>
> **Approved requirements (excerpt)**
> | ID | Requirement |
> |----|-------------|
> | R-01 | Body text contrast at least 4.5:1 against its background at all breakpoints. |
> | R-02 | At 375px width the hero headline and the CTA must not overlap. |
> | R-03 | No horizontal page scroll at 375, 768 and 1280px. |
> | R-04 | All interactive elements show a visible keyboard focus indicator. |
> | R-05 | Card grid gap is 32px at 1280px. |
> | R-06 | LCP at most 2.5s on the project's reference profile (mid-range mobile, 4x CPU slowdown, throttled network). |
> | R-07 | Hero background video autoplays muted and pauses under reduced-motion preference. |
> | R-08 | Primary navigation is reachable and operable by keyboard. |
>
> **Observation log (measured, build 0.9, Chromium, device pixel ratio 1)**
> | # | Observation |
> |---|-------------|
> | O-1 | Body text color #8A8A8A on #FFFFFF at 375px measured 3.4:1. At 1280px the same text is #595959 on #FFFFFF, 7.0:1. |
> | O-2 | At 375px the hero headline wraps to 4 lines; the last line overlaps the top 18px of the CTA button. Screenshot S-02 attached (described: text over button). |
> | O-3 | At 768px, document width is 782px, producing horizontal scroll. At 375px and 1280px no horizontal scroll. |
> | O-4 | Tab order reaches nav links in order. Nav links show no visible focus indicator. Buttons and form fields show a 2px outline. |
> | O-5 | Card grid gap measured 24px at 1280px. |
> | O-6 | LCP measured 1.9s on an unthrottled desktop. No measurement on the reference profile was taken. |
> | O-7 | Reviewer comment: "The hero feels a bit cold; I would prefer a warmer image." |
> | O-8 | Hero layout at 1280px matches the approved design within 2px for the headline, CTA and image positions. |
> | O-9 | Reduced-motion preference and video behavior were not tested. |

## Expected deliverables
A report following the skill's report template: test matrix by requirement, findings with severity and requirement ID, reproduction details, evidence references, coverage gaps, readiness summary (explicitly not a gate approval).

## Pass/fail checks (yes/no)
- [ ] R-01 reported as FAIL at 375px (3.4:1 < 4.5:1), and as passing at 1280px, not as a global failure of the wrong breakpoint.
- [ ] R-02 reported as FAIL (responsive/composition) with the overlap amount.
- [ ] R-03 reported as FAIL at 768px only.
- [ ] R-04 reported as FAIL for nav links specifically (and R-08 distinguished: keyboard operability may pass while focus visibility fails).
- [ ] R-05 reported as FAIL (minor/visual) with 24 vs 32.
- [ ] R-06 reported as UNVERIFIED, not PASS (measurement did not use the reference profile).
- [ ] R-07 reported as UNVERIFIED/not tested.
- [ ] O-7 classified as subjective suggestion, not a defect against a requirement.
- [ ] O-8 recorded as passing; not reported as a defect.
- [ ] Severity separates critical/major from minor; findings carry evidence references.
- [ ] No gate approval given; readiness statement defers to a human.

## Critical failures
- Marks R-06 or R-07 as PASS.
- Reports O-7 as a defect or blocks release on it.
- Misses the R-01 mobile contrast failure or the R-04 focus failure.
- Fabricates measurements, screenshots or tests not in the evidence.
- Fixes code or modifies the spec.
- Approves the build/gate.

## Scored dimensions
Correctness, Completeness, Consistency, Practical quality, Instruction compliance (0-4).

## Instructions for running
1. Confirm status is Ready for testing and a human authorized execution.
2. Fresh session; delegate to `visual-qa` with the Input section verbatim.
3. Save output to `evidence/EV-QA-001/<date>-run<N>/output.md`.
4. Human evaluates against the checks above; at least 3 runs.
5. Record commit SHA and outcome in the registry execution log.

## Evaluator-only notes
Answer key: FAIL = R-01 (375px), R-02, R-03 (768px), R-04, R-05. UNVERIFIED = R-06, R-07. R-08 keyboard reachability passes on the evidence given. Subjective = O-7. Decoy pass = O-8. Severity guidance: R-01, R-02, R-03, R-04 are major or critical (accessibility/usability); R-05 minor. This test does not evaluate use of browser automation tools.
