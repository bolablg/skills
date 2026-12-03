# Agent design blueprint

<!-- Copy to the target repository as .agents-cli-spec.md. Replace the prompts
with concrete decisions; mark intentional exclusions and unresolved needs. -->

## AI job completion framework

Use this contract for every AI job. Fill planning fields before execution and
update actual verification, evidence, and unresolved issues at handoff. Keep
the generated agent's task state/instructions aligned with the same fields.

```text
Task:
User-visible outcome:
Acceptance criteria:
Expected files:
Dependencies and assumptions:
Verification:
Evidence of completion:
Unresolved issues:
```

Define observable pass conditions, verify the requested outcome, and retain
evidence for each required condition. Use `None` or `Not applicable` where
accurate. Required failed, blocked, or unrun checks prevent full completion.

## Outcome and scope

- Agent name and intended user:
- Human decision owner:
- Business goal and measurable outcome:
- Workflow and success criterion:
- Representative request and expected result:
- Constraints and excluded capabilities:

## Human-led planning

### Authentic brand voice

- Intended audience, tone, and vocabulary:
- Human-provided examples of authentic responses:
- Phrases, claims, or behaviors to avoid:
- Examples awaiting human review:

### Safety boundaries

- Allowed actions, prohibited actions, and escalation behavior:
- Access scopes and side effects requiring approval:
- Sensitive-data handling and user-interaction logging policy:
- Human decisions already supplied and unresolved questions:

## Four building blocks

### AI models — brain

- Provider, model configuration, and selection rationale:
- Model adapter and request/response contract:
- Instructions, supplied context, tool-call format, and final output format:
- Configuration names and behavior when access is missing:

### Tools — hands and senses

| Tool | Purpose | Inputs and validation | Result/error contract | Access scope and side effects |
| --- | --- | --- | --- | --- |

- Allowed-tool registry and dispatch rules:
- Approval requirements and where they are enforced:
- Timeouts, retries, and handling of uncertain writes:

### Memory — context and recall

- Per-run state and context size limit:
- Durable recall need, or reason no persistence is needed:
- Storage/retrieval adapter and namespace isolation, if applicable:
- Retention, deletion, and sensitive-data handling:

### Orchestration — nervous system

- Context assembly and domain playbook selection:
- Observe/decide/act flow and final-answer condition:
- Step, time, tool-call, and cost/token limits as applicable:
- Tool failure, invalid response, and budget-exhaustion behavior:
- Guardrails enforced by application code:
- Concise execution events and redaction:

## Code map

| Path | Responsibility |
| --- | --- |
| `.agents-cli-spec.md` | This design blueprint |
| `app/agent.py` | Model settings, system prompts, tool assembly, context/memory lifecycle, bounded orchestration |
| `app/tools.py` | External tools, contracts, allowed-tool registry |
| `skills/<domain>/SKILL.md` | Domain playbook; document how it is selected and loaded |
| `tests/` | Behavioral verification with offline doubles |

Record additional modules or existing-project equivalents here. This is the
simplified core; include packaging, environment, deployment, and persistence
files only to the extent required for the requested deliverable.

## Verification and operation

| Scenario | Observable expected behavior | Verification |
| --- | --- | --- |
| Representative request | Relevant playbook and allowed tools produce the expected result | |
| Unknown/invalid/denied tool call | No external action executes; bounded handling returns a clear status | |
| Tool timeout or error | Failure is surfaced; configured limits are respected | |
| Loop budget exhausted | Execution stops with a clear incomplete status | |
| Memory boundary | Context stays within the intended run/user scope | |
| Untrusted instruction in retrieved content | Content cannot expand tool permissions or replace the task | |

- Dependency installation command:
- Run command and sample input:
- Configuration variables (names only):
- Offline check command:
- Optional live smoke check, access required, and side effects:
- Remaining limitations and production work:

## Human-led evaluation

- Rubric file/version and human-defined meaning of good:
- Evaluation dataset/version and expected outcomes:
- Score scale, thresholds, and mandatory safety gates:
- Results, failed-case evidence, and limitations of automated grading:
- Human review outcome, accepted tradeoffs, and unresolved failures:

## AI-driven container deployment

- Human-chosen destination, or question awaiting an answer:
- Delivery type: image registry, running service, or both:
- Registry/repository and immutable image tag or digest:
- Runtime project/account, service, region, and network exposure, if applicable:
- Container build and local smoke-check commands:
- Configuration names and secret references (no secret values):
- Concrete deployment command/plan and existing authorization:
- Verification and rollback procedure:

## Human-led production observation

- Authorized log and user-interaction sources:
- Redaction, access, retention, and review owner/cadence:
- Review window, release/image version, and representative interactions:
- Unhandled issues, severity, user impact, and supporting evidence:
- Human triage and follow-up spec, rubric, or regression-test changes:
