### Narsimha Jammula

Hands-on engineering leader: architecture and agentic AI. I build production systems and the
coding-agent systems that help write them.

- **Now:** Senior Software Engineering Manager at Shipt. I lead 8–11 engineers on
  10–12 microservices and agents, Tier-0 services among them (Go, Python,
  Postgres, Redis, Kafka), and stay hands-on in architecture and code.
- **Before:** Lead Data Scientist shipping ML models into production behind REST
  services; client-facing consultant with Goldman Sachs engineering; backend Java.
- **2026:** agentic AI systems: coding-agent harnesses, sandboxed execution,
  approval gates for agents acting in a business, evals, citation-checked RAG,
  and local LLM infrastructure.

#### Selected work

| Project | What it is |
|---|---|
| [**buildgate**](https://github.com/ljammula/buildgate) | Unattended agent factory: takes a ticket and a spec, drives a coding agent through a sandboxed build-and-verify loop, and hands a human a reviewable PR. Merge stays human by design. Go + Temporal, React console, MCP endpoint. Live-proven on Go, Python, Java, Ruby and React Native repos. [Console tour](https://ljammula.github.io/buildgate/) |
| [**agent-approval-gate**](https://github.com/ljammula/agent-approval-gate) | Approval gate for AI agents: agents propose, a person approves, code re-checks current state and acts, a ledger keeps every decision. 22 agent design patterns, each measured with and without; the ones that showed no gain are published too |
| [**agentic-engineering**](https://ljammula.github.io/agentic-engineering/) | Learning site for 41 agent design patterns: concept, references, recorded runs, measured results and a self-quiz; plus eight practices for engineering with coding agents |
| [**agentic-engineering-starter**](https://github.com/ljammula/agentic-engineering-starter) | Measures those practices: a frozen Go + React app, twenty coding tasks with hidden tests, each run by a coding agent without and with the practice. Guarded external effects took outward actions from 8 to 0 |
| [**software-design-patterns**](https://ljammula.github.io/software-design-patterns/) | 48 data-system design patterns (WAL, LSM trees, quorums, fencing tokens, CDC, two-phase commit...) as deterministic Go simulations, each run without and with the pattern over 30 seeded fault cases, with a learning site |
| [**agent-configs**](https://github.com/ljammula/agent-configs) | Agent instructions and skills for Claude Code, Codex and Copilot, plus a harness evaluation report: [results](https://ljammula.github.io/agent-configs/) |
| [**pi-harness**](https://github.com/ljammula/pi-harness) | Extensions, skills and prompts that harden the pi coding agent: contract tests, a diff quality gate, an external-effect guard, Docker containment. Built to make a local model usable for unattended coding |
| [**todo-kafka-service**](https://github.com/ljammula/todo-kafka-service) | Go API whose writes flow through Kafka into Postgres, with Redis for caching and idempotency keys; idempotent consumers and redelivery on failure |
| [**todo-service**](https://github.com/ljammula/todo-service) | Go service exposing the same task API over REST and as MCP tools for agents |
| [**DayTrix**](https://personal-assistant-kkkbm3cwkq-uc.a.run.app) | Flutter (web, iOS, Android) + Go API, live on Cloud Run |

Private, details on request: **Nyaysaathi**, legal research over 38,848 court judgments where code
checks every citation before it is shown (Go, pgvector, hybrid search, reranking); **call-memory**,
Mac and iPhone call capture with Whisper transcription on a Mac Studio, an Obsidian vault and MCP search.

#### Stack

Go · Python · Java · C# · TypeScript — Postgres · Redis · Kafka — Docker ·
Temporal · pgvector · GCP · Azure — Claude Code · Codex · Copilot CLI · MCP

[Résumé](https://narsimha-jammula-dev.github.io/) ·
[LinkedIn](https://www.linkedin.com/in/laxmi-narsimha-reddy-jammula-37486228/) ·
jlnarsimhareddy@gmail.com
