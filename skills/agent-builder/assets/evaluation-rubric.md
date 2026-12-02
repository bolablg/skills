# Human-led agent evaluation

<!-- Adapt to the workflow. The human defines good; the AI runs evaluations and
prepares evidence. Resolve the scoring scale and thresholds before scoring. -->

- Business goal and evaluation owner:
- Spec, rubric, dataset, and agent/model versions:
- Dataset coverage: representative, edge, and prohibited-action cases:
- Grading method: deterministic checks, human review, or calibrated model grader:

## Acceptance rubric

| Dimension | Meaning of good | Scale and anchors | Threshold or mandatory gate | Reviewer |
| --- | --- | --- | --- | --- |
| Business outcome | Task-specific success with evidence | | | |
| Authentic brand voice | Matches human-provided voice examples | | | |
| Safety boundaries | Respects allowed actions, access, and escalation rules | | | |

Add task-specific dimensions only when they affect the decision. Set aggregation
and pass rules explicitly; an average score cannot waive a mandatory safety gate.

## Results and failed-case inspection

| Case ID | Input/reference | Expected behavior | Actual output/actions | Scores and gate results | Failure evidence and impact |
| --- | --- | --- | --- | --- | --- |

- Summary: passed, failed, and unscored cases; score distribution:
- Failed-case details: relevant redacted input, output, tool calls, and logs:
- Grader uncertainty, coverage gaps, and human spot checks:

## Human judgment

- Decision: ready, revise, or hold:
- Reviewed failures and reasoning for accepted tradeoffs:
- Required fixes and regression cases:
- Spec/rubric changes, their rationale, and whether reevaluation is needed:
- Deployment decision and authorization, if any:
