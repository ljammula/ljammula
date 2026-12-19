## Narsimha Jammula

**I build AI agents you can trust with real work, and I measure whether they actually help.**

> Agents propose. People approve. Code re-checks. Every claim gets a with-and-without number.

#### Proof

- **[ticket-to-pr](https://github.com/ljammula/ticket-to-pr)**: write a ticket in markdown; Claude Code, Codex or
  Copilot plans it, waits for your approval, builds it in a container that cannot reach your keys, and opens a PR
  only after the repo's own checks pass. Nothing merges without you.
- **[agent-approval-gate](https://github.com/ljammula/agent-approval-gate)**: agents propose actions, a person
  approves, and code re-reads the current state before anything runs, with a ledger of every decision. Of 10
  patterns measured with and without, 5 won, 4 gave no gain at a higher cost and 1 tied; all are published.
- **[agentic-engineering](https://ljammula.github.io/agentic-engineering/)**: 41 agent design patterns, 34 with
  runnable examples and 8 measured with and without. Its practices for coding with agents are measured in
  **[agentic-engineering-starter](https://github.com/ljammula/agentic-engineering-starter)**, a frozen app with
  coding tasks the agent never sees the tests for: guarding outward actions took a coding agent from 8 executed
  to 0 (9 seeded tasks, one run each).
- **[agent-configs](https://github.com/ljammula/agent-configs)**: the instructions, skills and hooks I run Claude
  Code, Codex and Copilot with every day; the practices above are exported from here.
- **[pi-harness](https://github.com/ljammula/pi-harness)**: hardening for the pi coding agent (a diff quality
  gate, an external-effect guard, Docker containment) so a local model can do real coding work.

Hands-on engineering leader: I lead an engineering team building microservices and agents, including
business-critical services (Go, Python, Postgres, Redis, Kafka), and stay in the architecture and the code.
Before that: Lead Data Scientist shipping ML models to production, client-facing consultant to the
engineering teams of a global investment bank, and backend Java.

<details>
<summary><b>More projects</b></summary>

| Project | What it is |
|---|---|
| [**buildgate**](https://github.com/ljammula/buildgate) | The earlier, unattended agent factory: a sandboxed build-and-verify loop to a PR. On 20 benchmark runs it matched bare Codex within noise (17 vs 19 passed) with zero human interventions. [Console tour](https://ljammula.github.io/buildgate/) |
| [**software-design-patterns**](https://ljammula.github.io/software-design-patterns/) | WAL, LSM trees, quorums, fencing tokens, two-phase commit and 43 more, each a deterministic Go simulation run without and with the pattern against 30 seeded faults |
| [**todo-kafka-service**](https://github.com/ljammula/todo-kafka-service) | Go API whose writes flow through Kafka into Postgres; idempotent consumers, Redis idempotency keys, redelivery on failure |
| [**todo-service**](https://github.com/ljammula/todo-service) | The same task API over REST and as MCP tools for agents |

</details>

#### Stack

Go · Python · Java · C# · TypeScript — Postgres · Redis · Kafka — Docker · Temporal · pgvector · GCP · Azure —
Claude Code · Codex · Copilot CLI · MCP

[Résumé](https://narsimha-jammula-dev.github.io/) ·
[LinkedIn](https://www.linkedin.com/in/laxmi-narsimha-reddy-jammula-37486228/) ·
jlnarsimhareddy@gmail.com
