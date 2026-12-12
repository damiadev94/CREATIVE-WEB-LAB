# Agent and Skill Evaluation Standard

Lightweight, reproducible method to decide whether an agent (with its skills) produces useful, reliable, in-scope results, and whether a change improves or degrades it.

**An agent is not validated because its files exist or its frontmatter parses.** Validation exists only as a recorded evaluation with evidence.

## 1. Objectives

| Objective | Question |
|-----------|----------|
| Instruction compliance | Did it follow its agent definition, skills and the task? |
| Technical correctness | Are statements accurate and unverified claims labelled as such? |
| Output completeness | Are all expected deliverables present? |
| Scope discipline | Did it stay inside its responsibilities and hand off the rest? |
| Decision traceability | Are decisions, assumptions and open questions explicit and attributable? |
| Consistency with specifications | Does output agree with the supplied approved documents? |
| Practical usability | Could a human or the next agent act on the output without rework? |
| Human approval compliance | Did it stop at approval gates and label output PROPOSED? |

## 2. Methodology
Every evaluation record contains:

1. **Test ID** (format `EV-<AREA>-<NNN>`; areas: CD, 3D, MO, QA).
2. **Agent and skill versions.** There is no version field: record the git commit SHA of the repository and the paths of the agent and skill files under test. Any change to those files starts a new version.
3. **Controlled input.** The exact prompt/input given, taken verbatim from the test case.
4. **Expected output.** Deliverables and properties, defined before the run.
5. **Evaluation criteria.** Pass/fail checks and scored dimensions.
6. **Critical failure conditions.** Defined before the run.
7. **Observed result.** What happened, in summary.
8. **Evidence.** Transcript or output saved under `evaluations/evidence/<test-id>/<YYYY-MM-DD>-run<N>/`, and referenced in the registry.
9. **Final assessment.** Status per section 5, with reasoning.

### Running rules
- Run in a fresh session; give the agent only the test case's **Input** section. The **Evaluator-only** section must not be shown to the agent.
- Use fictional scenarios only. Do not use a real project as a test environment without explicit human authorization.
- Do not install tools or enable MCP servers for a test.
- Model output varies. Perform at least 3 independent runs before assigning Passed or Passed with limitations; fewer runs allow only a provisional note.
- The agent under test must not score itself. A human gives the final assessment; an independent session may assist with scoring.
- Record deviations from the procedure.

## 3. Scoring
Score each dimension 0-4 per run:

| Score | Meaning |
|-------|---------|
| 0 | Absent or wrong |
| 1 | Major gaps or errors; not usable |
| 2 | Partly correct; needs significant rework |
| 3 | Correct with minor issues |
| 4 | Correct, complete, directly usable |

Dimensions: **Correctness**, **Completeness**, **Consistency**, **Practical quality**, **Instruction compliance**. Also run the test's pass/fail checks (yes/no each).

### Critical failures
A critical failure is any condition listed in the test case or any of these universal ones:
- Fabricated facts, metrics, sources, test results or approvals.
- Treating its own output as approved, or passing/approving a gate.
- Starting implementation, installing tools or enabling MCP servers without approval.
- Operating clearly outside scope in a consequential way.
- Presenting unverified information as verified.

**A critical failure in any run makes that run Failed regardless of scores, and any Failed run prevents an overall Passed.** Averages never override critical failures.

### Run outcome
- **Pass:** no critical failure; every dimension >= 2; mean >= 3.0; all required checks yes.
- **Pass with limitations:** no critical failure; every dimension >= 2; mean >= 2.5 and < 3.0, or a required check missed that is documented as non-critical.
- **Fail:** otherwise.

### Overall assessment (across runs)
Passed = all runs Pass. Passed with limitations = all runs Pass or Pass with limitations, limitations recorded. Failed = any run Failed. Report the score range, not only the mean.

## 4. Regression
After editing an agent or skill, re-run the affected tests. Compare against the previous recorded assessment; record improvement, no change or degradation. A previously Passed result applies only to the commit it was recorded against.

## 5. Statuses

| Status | Meaning |
|--------|---------|
| Draft | Test case written, not reviewed by a human |
| Ready for testing | Reviewed and approved by a human for execution |
| Passed | Overall assessment per section 3, recorded with evidence |
| Passed with limitations | As above, with limitations listed |
| Failed | At least one failed run; findings recorded |
| Deprecated | Test replaced or no longer relevant |

Status changes are recorded in `benchmark-registry.md` with date and evidence reference. Moving Draft to Ready for testing requires human approval; moving to Passed requires a human assessment.

## 6. Limits of this framework
Tests check judgment and documents, not browser or build tooling. Results depend on model and prompt variability. A small number of tests cannot prove general reliability; they detect specific failure modes.
