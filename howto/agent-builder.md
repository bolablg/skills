# How to use Agent Builder

Agent Builder turns a workflow into an agent application through two layers:
the concepts that make an agent work and the code that implements them.

| Building block | Role | Default home |
| --- | --- | --- |
| AI models — brain | Interpret context and choose actions or a final answer | `app/agent.py` |
| Tools — hands and senses | Read external information or perform allowed actions | `app/tools.py` |
| Memory — context and recall | Keep run context and retrieve saved information when needed | Run state in `app/agent.py`; optional storage adapter |
| Orchestration — nervous system | Drive the bounded ReAct loop and enforce guardrails | `app/agent.py` |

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
and verification criteria. The builder then implements a representative request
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
