# Agent design blueprint

<!-- Copy to the target repository as .agents-cli-spec.md. Replace the prompts
with concrete decisions; mark intentional exclusions and unresolved needs. -->

## Outcome and scope

- Agent name and intended user:
- Workflow and success criterion:
- Representative request and expected result:
- Constraints and excluded capabilities:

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
| `app/agent.py` | Model adapter, context/memory lifecycle, bounded orchestration |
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
