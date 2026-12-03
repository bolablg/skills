# How to use Agent Builder

Agent Builder turns a workflow into an agent application through two layers:
the concepts that make an agent work and the code that implements them.

| Building block | Role | Default home |
| --- | --- | --- |
| AI models — brain | Interpret context and choose actions or a final answer | `app/agent.py` |
| Tools — hands and senses | Read external information or perform allowed actions | `app/tools.py` |
| Memory — context and recall | Keep run context and retrieve saved information when needed | Run state in `app/agent.py`; optional storage adapter |
| Orchestration — nervous system | Drive the bounded ReAct loop and enforce guardrails | `app/agent.py` |

## Human judgment and AI execution

| Human-led judgment | AI-driven execution |
| --- | --- |
| **Plan:** Set business goals, authentic brand voice, and safety boundaries in `.agents-cli-spec.md`. | **Scaffold:** Generate the repository skeleton and project configuration. |
| **Evaluate:** Define what good means, review rubric scores, and inspect failed cases. | **Build:** Assemble model settings, system prompts, orchestration, and tools in `app/agent.py`, with external implementations in `app/tools.py`. |
| **Observe:** Audit production logs and user interactions to find unhandled issues. | **Deploy:** Build a container image and ship it to the destination you choose. |

The cycle is plan → scaffold/build → evaluate → deploy → observe → improve.
The human owns the judgments; the AI implements the decisions and prepares the
evidence. Production findings feed back into the spec, rubrics, and regression
tests.

## Give every AI job a completion contract

Use this framework for a whole agent build or an individual scaffold, code,
evaluation, deployment, or audit job:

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

Start with [the task brief template](../skills/agent-builder/assets/task-brief.md).
Define observable success before implementation. The builder fills reasonable
details from your request and existing context, tracks assumptions, and updates
the record with actual verification and evidence. It uses the same fields in
the handoff and carries the contract into generated-agent task instructions.
No-file jobs can say `Not applicable` under expected files. Failed or blocked
required checks remain visible; writing the code alone does not complete the job.

## Start a build

Install through the collection's [installation instructions](../README.md),
selecting `agent-builder` for an individual installation. Open the intended
application repository and invoke the skill with a concrete workflow:

```text
Use $agent-builder to build a Python agent that answers questions about local
Markdown support articles and cites the files it used.

Use the model provider already configured in this repository. Give it read-only
access to ./articles. Keep memory within each run, with no durable storage.
Include a CLI entry point and offline tests. Do not deploy it.
```

On a host without `$skill-name` invocation, ask it to use Agent Builder by name
or load [the skill instructions](../skills/agent-builder/SKILL.md).

Give it the desired outcome, example input/output, external systems it may use,
model/framework preferences, and memory needs. Existing repository conventions
guide unspecified choices. Missing integration access is reported explicitly.

## What it produces

The default simplified core is:

```text
my-agent/
├── .agents-cli-spec.md
├── app/
│   ├── agent.py
│   └── tools.py
├── skills/
│   └── <domain>/
│       └── SKILL.md
└── tests/
```

The [blueprint template](../skills/agent-builder/assets/agents-cli-spec.md)
becomes `.agents-cli-spec.md` in the application. It records the four blocks,
tool access, context and memory policy, loop limits, file map, run commands,
and verification criteria, including business goals, voice, and safety boundaries.
The builder then implements a representative request
through the runtime and verifies observable behavior with offline doubles.

This core layout is intentionally simplified. A runnable project also receives
the packaging and configuration it needs. Production work can add deployment
files, environment variable examples, persistent storage, and operational
support when requested. Credentials stay outside version control.

## Continue an existing agent

```text
Use $agent-builder to review this agent's architecture. Map its models, tools,
memory, and orchestration in .agents-cli-spec.md. Implement a bounded tool-call
loop and tests for invalid calls and budget exhaustion. Preserve the existing
framework and entry point.
```

Review the blueprint and verification results together. Offline tests exercise
logic; a successful live integration check requires real access. The builder
reports that distinction and lists remaining production work.

## Define what good means

Use the [evaluation rubric template](../skills/agent-builder/assets/evaluation-rubric.md)
to define task success, authentic voice, and mandatory safety gates. Review
case-level scores and inspect failed inputs, outputs, and tool actions. Decide
whether to revise or release; the AI records your decision and adds regression
cases for reviewed failures.

## Choose where to deploy

```text
Use $agent-builder to containerize this agent. Build and smoke-test the image,
then ask me where to deploy it before pushing or creating a service.
```

Choose an image repository such as Docker Hub or Artifact Registry, a runtime
such as Cloud Run, or both. The builder asks when the destination is missing,
then uses your existing choice and authorization. An uploaded image and a
running service have different verification steps; the result says which was
delivered and includes the image identity and endpoint where applicable.

## Audit production and improve

```text
Use $agent-builder to prepare a human review of the last seven days of this
agent's authorized production logs and redacted user interactions. Show the
unhandled issues and supporting evidence, then propose spec, rubric, and
regression-test updates for my review.
```

Set the log sources, access, retention, and review cadence. The builder prepares
findings for your judgment; it reports missing production access explicitly.
