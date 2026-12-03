# Human judgment and AI execution

Use this reference for evaluation, container deployment, and production audit.
Keep decisions linked to the design blueprint and the deployed release version.

Maintain [the eight-field job record](../assets/task-brief.md) across each AI
work item. The user-visible outcome and acceptance criteria define success;
verification and evidence establish whether it was achieved. Carry unresolved
issues forward into the next action instead of dropping them at a stage boundary.
Use the same fields in the final handoff without expanding the user's scope.

## Plan and scaffold

Capture the human's business outcome, authentic voice examples, and safety
boundaries in `.agents-cli-spec.md`. Draft missing wording for review and mark
assumptions. Continue mechanical scaffolding while material decisions are
pending; do not present inferred brand or business choices as human decisions.

Generate the core layout and the packaging, environment examples, and entry
point needed to run it. In `app/agent.py`, assemble model settings, system
prompts, the tools implemented in `app/tools.py`, memory, and orchestration.
Keep the four architectural blocks visible as the implementation grows.

## Evaluate with human-defined rubrics

Adapt [the rubric template](../assets/evaluation-rubric.md). Get the human's
definition of good from their instructions, examples, and existing rubrics.
Ask for unresolved criteria that would change acceptance. Define scales,
anchored examples, thresholds, and mandatory gates before interpreting scores.

Build a representative evaluation set with expected outcomes, including edge
cases and safety boundaries. Use deterministic checks for objective constraints
and human or calibrated model grading for subjective qualities such as voice.
Label the grading method and its limitations. Offline tool doubles test control
flow; they do not establish the live model's business or writing quality.

Run authorized evaluations and preserve per-case scores, outputs/actions, and
failure evidence with sensitive content redacted. Present score distributions,
unscored cases, and the failed cases for human inspection. Explain how each
failure affects the business goal, voice, or safety boundary. Aggregate scores
cannot hide a mandatory-gate failure. Do not repeatedly tune only to known test
cases or silently weaken the rubric to make a release pass.

The human decides what the evidence means and which tradeoffs are acceptable.
Record decisions already given; ask only for unresolved judgments that block
the next action. Convert reviewed failures into fixes and regression cases,
then rerun the affected evaluations. Version changes to the rubric or dataset
so scores remain interpretable.

## Deploy the container to the human's destination

When deployment is requested and the destination is unspecified, ask the human
where to deliver: a Docker repository, Cloud Run, another runtime, or an artifact
registry. These are examples, not defaults. Distinguish image publication from
running a service. Record the chosen repository/account, runtime and region if
applicable, and intended network exposure. Reuse choices and authorization
already supplied by the human.

Prepare a Dockerfile or the project's existing container build configuration,
a minimal build context, environment/secret references, and a startup/health
check suited to the service. Exclude credentials and private evaluation or
interaction data from the image. Build and smoke-test locally when the required
engine is available. Report unavailable checks without claiming an image works.

Before shipping, make the image identity, configuration, destination, verification
steps, and rollback path concrete. If authorization is still required, request it
at that point and explain what action it covers. Building a local image does not
authorize a public push or service rollout. Check current official documentation
for the selected destination instead of inventing provider commands.

For registry delivery, push the authorized image and verify the remote digest.
For service deployment, deploy that image to the selected runtime and check the
service's health and one representative authorized request. Report the digest,
endpoint where applicable, verification result, and rollback information. Never
report a running service when only an image was uploaded.

## Observe production with human audit

Make production execution observable through structured events and approved
user-interaction capture. Record release/image identifiers, tool outcomes,
durations, errors, and escalation events; redact secrets and sensitive payloads.
Agree the sources, access, retention, and review cadence with the human. Do not
enable broad conversation capture by default.

For an audit, use an authorized, bounded window of actual production logs and
user interactions. If access is missing, state it and prepare the review method;
do not substitute synthetic examples as live findings. Summarize unhandled
requests, repeated tool failures, voice mismatches, and missed safety boundaries
with traceable redacted evidence and user impact.

Present the findings for human triage. Turn reviewed issues into spec changes,
rubric updates, and regression cases, then feed them back into the build/evaluate
cycle. Observation does not authorize changing production behavior or redeploying
without the applicable user instruction.
