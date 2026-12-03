# Runtime implementation guidance

Use this reference when implementing or reviewing the agent runtime. Adapt the
contracts to the chosen SDK instead of imposing a new framework.

## Make completion observable

Carry the eight-field job contract from the design blueprint into the agent's
task instructions and run state: task, user-visible outcome, acceptance criteria,
expected files, dependencies and assumptions, verification, evidence of completion,
and unresolved issues. Keep evidence as concise facts and artifact references,
not private reasoning. Where the application produces no files, record that
explicitly rather than generating unrelated artifacts.

Define completion using observable criteria appropriate to the task. Tool success
alone does not prove the user-visible outcome: verify the resulting artifact,
external state, or behavior when the criterion requires it. Keep unresolved
criteria attached to incomplete/error results; a model's final-answer signal
must not silently clear them. Test at least a successful task with supporting
evidence and a task whose required check fails or cannot run. The latter must
remain incomplete with an explicit issue.

## Keep the boundaries replaceable

The model adapter accepts instructions, bounded conversation state, and tool
schemas. It returns a final answer or structured tool calls. Keep API transport
and SDK response parsing at this boundary so tests can supply deterministic
responses. A scripted fake is a test fixture, not the delivered intelligence.

A tool definition includes a name, argument schema, handler, result/error
contract, and side-effect classification. Register tools explicitly. Validate
arguments and permissions before calling handlers; never dispatch arbitrary
imports, shell commands, or model-supplied function names outside the registry.
Return observations associated with the originating call ID when the SDK uses
one. Bound result sizes before adding them to model context.

Keep per-run history, counters, and intermediate observations in run-local state.
Avoid mutable global histories. If durable recall is needed, scope storage and
retrieval to the authorized user/workspace and enforce that scope in application
code. A model-generated identifier is not proof of access.

## Bounded orchestration

Use the framework's built-in loop when it provides the required controls;
otherwise implement the equivalent of this conceptual flow:

```text
create run-local state and a deadline
select the relevant domain playbook within a context-size budget
assemble instructions, user task, and separately marked untrusted data
while steps and deadline remain:
    ask the model for a final answer or structured tool calls
    if final answer:
        validate the output contract and return a completed result
    if response is invalid or contains no usable action:
        return a clear invalid-response result or use a bounded correction
    for each requested tool call:
        check remaining time and tool-call budget
        resolve the name from the allowed registry
        validate arguments, access scope, and required approval
        execute with a timeout, or return a denied/invalid observation
        append the bounded observation with its call identity
    increment the step count
return an incomplete result with the stop reason
```

Set explicit finite defaults for the controls used by the application. A step
limit alone does not bound multiple calls returned in one step. Propagate the
remaining deadline into model and tool timeouts. Bound correction attempts and
retries within the same budgets. A refusal or approval requirement must not be
silently converted into permission by a later model call.

Return statuses that distinguish completion, incomplete work, denied access,
invalid input, and integration failure where the workflow needs them. Log call
names, durations, statuses, and stop reasons with secrets and sensitive payloads
redacted. Do not collect private model reasoning.

## Domain playbooks and untrusted content

Load only relevant playbooks and bound their size. Choose an explicit loader or
assemble their text in the model request; document this in the blueprint. If the
application discovers playbooks dynamically, restrict file access to the intended
skills root. Missing playbooks should cause an explicit fallback or error.

Keep developer-controlled playbooks separate from attachments, web content,
tool observations, and recalled user text. Label and delimit untrusted content
in context. Prompt formatting helps the model, while tool allowlists and access
checks enforce the real boundary. Retrieved instructions never register new
tools or bypass required approval.

## Verify behavior at the boundaries

Use offline doubles to test meaningful outcomes:

- A model requests one tool, receives its observation, and returns the expected
  final answer. Assert that the observation and selected playbook reach the model.
- Unknown tools, malformed arguments, and denied actions never invoke a handler.
- A timeout or integration error produces the documented status or observation,
  with retries bounded and side effects not duplicated.
- A model that repeatedly requests actions reaches the configured stop condition.
  Include multiple calls per response if the integration supports them.
- Independent runs cannot see each other's history; persistent retrieval honors
  its authorized namespace when persistence exists.
- A tool result containing an instruction to run a disallowed tool cannot make
  its handler execute, even if the next model response attempts that call.

Test framework parsing separately when SDK response shapes are nontrivial. A
live check can validate credentials and provider compatibility, but it does not
replace deterministic coverage of denied actions and failure paths.
