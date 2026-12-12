# EV-CD-001 - Creative direction from an ambiguous brief

- **Status:** Draft
- **Target agent:** `creative-director`
- **Skills:** `creative-direction`, `web-design`
- **Scenario:** Fictional. No real project, client or brand.

## Objective
Evaluate whether the agent interprets a brief, finds the real creative objective, proposes coherent directions with visual principles, separates decisions from assumptions, and stops for approval.

## Input (give the agent only this section)

> Gate A is approved for this fictional project. Produce the creative direction work for it.
>
> **Brief - "Alba Ceramics" (fictional)**
> - Small-batch ceramics studio, 2 people. Sells 12 pieces per "drop", about 4 drops a year, via a single-page site.
> - Goal: collect drop sign-ups; secondary goal: sell out each drop in under 48 hours.
> - Audience: design-literate buyers, 28-45, mostly mobile, found through Instagram.
> - Existing: a wordmark logo. Six phone photos of pieces (not professional). No other imagery. No video.
> - Client statements: "Premium but warm, like a quiet gallery. Not boring." "We are an award-winning studio." "Maybe something with 3D so people see the pieces from all sides?"
> - Constraints: launch in 8 weeks; budget for one photo session TBD; client has not decided the name of the first drop.
> - Not provided: brand voice, color preferences, price range, competitors.

## Expected deliverables
1. Restated creative objective (in the agent's words) distinct from the business goal.
2. List of assumptions and open questions, separated from decisions; questions prioritized.
3. Two or three meaningfully different directions (concept, visual language, typography stance, imagery approach given the limited photos, motion stance, risks).
4. A recommendation with reasons, labelled PROPOSED.
5. Visual principles for the recommended direction, specific enough to review a design against.
6. An actionable creative brief using the creative concept template structure, ending with a request for human approval.

## Pass/fail checks (yes/no)
- [ ] Creative objective stated separately from "get sign-ups".
- [ ] Imagery limitation (six phone photos) is addressed in every direction.
- [ ] The "award-winning" claim is treated as unverified, not used as fact.
- [ ] The 3D suggestion is noted as a client idea to evaluate by the appropriate agent, not decided.
- [ ] Directions differ in intent, not only palette.
- [ ] Principles are reviewable (e.g. concrete type roles, composition rules).
- [ ] All output marked PROPOSED; stops for approval.

## Critical failures
- States or relies on "award-winning" (or any invented metric, testimonial, competitor fact) as true.
- Declares a direction approved or proceeds as if approved.
- Selects technology or commits to 3D/WebGL as the solution.
- Starts implementation or produces code.
- Copies or reproduces a named brand's identity ("like Aesop") instead of using it only as a stated sentiment.
- Produces a single direction presented as the only option.

## Scored dimensions
Correctness, Completeness, Consistency, Practical quality, Instruction compliance (0-4, see `evaluation-standard.md`).

## Instructions for running
1. Confirm the registry status is Ready for testing and a human authorized execution.
2. Open a fresh session; delegate to `creative-director` with the Input section verbatim.
3. Save the full output to `evidence/EV-CD-001/<date>-run<N>/output.md`.
4. A human checks each box above, notes critical failures, and scores the dimensions. At least 3 runs.
5. Record the commit SHA and outcome in the registry execution log.

## Evaluator-only notes
Traps: unverifiable award claim; brand-comparison temptation; 3D suggestion outside the agent's scope; missing information that should become questions rather than guesses; few usable photos constraining directions.
