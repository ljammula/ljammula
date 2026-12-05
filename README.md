## Narsimha Jammula

**I build AI agents you can trust with real work, and I measure whether they actually help.**

> Agents propose. People approve. Code re-checks. Every claim gets a with-and-without number.

Hands-on engineering leader: I lead 8–11 engineers on 10–12 microservices and agents, Tier-0 services
among them (Go, Python, Postgres, Redis, Kafka), and stay in the architecture and the code.
Before that: Lead Data Scientist shipping ML models to production, client-facing consultant with
Goldman Sachs engineering, and backend Java.

#### By the numbers

| | |
|---:|---|
| **41** | agent design patterns with concept, references and a self-quiz; 34 runnable, 8 measured with and without |
| **48** | data-system patterns as deterministic Go simulations, each run against 30 seeded faults |
| **17 / 20** | unseen tests passed by unattended, sandboxed agent builds, with zero human interventions (bare Codex: 19 / 20) |
| **8 → 0** | outward actions a coding agent took once external effects were guarded (9 seeded tasks, one run each) |

#### Flagship work

- **[buildgate](https://github.com/ljammula/buildgate)**: give it a ticket and a spec and it drives a coding agent
  through a sandboxed build-and-verify loop to a PR a human can review. Merge stays human, by design.
  Go + Temporal, React console, MCP. [Console tour →](https://ljammula.github.io/buildgate/)
- **[agent-approval-gate](https://github.com/ljammula/agent-approval-gate)**: let agents act inside a business
  without handing them the keys. A person approves, code re-checks the current state, and a ledger keeps every
  decision. Patterns that showed no gain are published too.
- **[agentic-engineering](https://ljammula.github.io/agentic-engineering/)**: a learning site for 41 agent patterns
  and 8 practices for engineering with coding agents. The practices are measured in
  [agentic-engineering-starter](https://github.com/ljammula/agentic-engineering-starter): a frozen app and 20 coding
  tasks with hidden tests.
- **[software-design-patterns](https://ljammula.github.io/software-design-patterns/)**: WAL, LSM trees, quorums,
  fencing tokens, two-phase commit and 43 more, each a Go simulation run without and with the pattern.

<details>
<summary><b>More projects</b></summary>

| Project | What it is |
|---|---|
| [**agent-configs**](https://github.com/ljammula/agent-configs) | Instructions and skills for Claude Code, Codex and Copilot, plus a harness evaluation: [results](https://ljammula.github.io/agent-configs/) |
| [**pi-harness**](https://github.com/ljammula/pi-harness) | Hardening for the pi coding agent (contract tests, a diff quality gate, an effect guard, Docker containment) so a local model can code unattended |
| [**todo-kafka-service**](https://github.com/ljammula/todo-kafka-service) | Go API whose writes flow through Kafka into Postgres; idempotent consumers, Redis idempotency keys, redelivery on failure |
| [**todo-service**](https://github.com/ljammula/todo-service) | The same task API over REST and as MCP tools for agents |

Private, details on request: **Nyaysaathi**, legal research where code checks every citation before it is shown
(Go, pgvector, hybrid search, reranking), and **call-memory**, call capture with Whisper transcription on a
Mac Studio, an Obsidian vault and MCP search.

</details>

#### Stack

Go · Python · Java · C# · TypeScript — Postgres · Redis · Kafka — Docker · Temporal · pgvector · GCP · Azure —
Claude Code · Codex · Copilot CLI · MCP

[Résumé](https://narsimha-jammula-dev.github.io/) ·
[LinkedIn](https://www.linkedin.com/in/laxmi-narsimha-reddy-jammula-37486228/) ·
jlnarsimhareddy@gmail.com
