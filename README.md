## Narsimha Jammula

**I build AI agents you can trust with real work, and I measure whether they actually help.**

> Agents propose. People approve. Code re-checks. Every claim gets a with-and-without number.

#### Shipped

- **[DayTrix](https://apps.apple.com/us/app/daytrix/id6763190763)**: reminders, checklists, notes, routines, habits and a daily briefing in one app, for
  planning on your own or together. Free on the App Store for iPhone and iPad; Flutter on a Go API.

#### Proof

- **[ticket-to-pr](https://github.com/ljammula/ticket-to-pr)**: write a ticket in markdown; on the local
  runner, Claude Code, Codex or Copilot plans medium and hard tickets and waits for your approval; it builds in a
  container that cannot reach your keys and opens a PR only after the repo's own checks pass. Runs on a Mac (Colima)
  or Linux, or on GitHub Actions without the plan. The runner never merges. No with-and-without gain
  measured yet: on 35 tasks, Opus 5.6 alone already passed all 35 (34 through the runner, plan off), so they were too
  easy to tell.
- **[agent-approval-gate](https://github.com/ljammula/agent-approval-gate)**: agents propose actions, a person
  approves, and code re-reads the current state before anything runs, with a ledger of every decision. Of 10
  patterns measured with and without on one model, 5 won; in the other 5 both arms passed every probe, so they
  showed no difference. All are published.
- **[agentic-engineering](https://ljammula.github.io/agentic-engineering/)**: 46 agent design patterns, 39 with
  runnable examples; 8 patterns measured with and without (Haiku and Codex, 3 runs each). A pattern paid off
  where the model failed without it: an agent loop took Codex from 16-19 to 33-36 of 40 questions, at about 7x the
  cost. Its practices for coding with agents are measured in
  **[agentic-engineering-starter](https://github.com/ljammula/agentic-engineering-starter)**, a fixed sample app with
  coding tasks the agent never sees the tests for: guarding outward actions cut Claude Code (Sonnet) from 8
  outward actions to 0 across 9 seeded tasks, one run each, with every task still passing.
- **[agent-configs](https://github.com/ljammula/agent-configs)**: the instructions, skills and hooks I run Claude
  Code, Codex and Copilot with; the practices above are exported from here.
- **[pi-harness](https://github.com/ljammula/pi-harness)**: hardening for the pi coding agent (a diff quality
  gate, an external-effect guard, Docker containment) for coding with a local model; trial notes are in agent-configs, with no with-and-without
  number yet.

Also building, privately: legal research where code checks every citation, a local-first memory for calls,
local LLM infrastructure, a multi-agent personal assistant, and another cross-platform Go + Flutter app. Details on
request.

Hands-on engineering leader: I lead an engineering team building microservices and agents, including
business-critical services (Go, Python, Postgres, Redis, Kafka), and stay in the architecture and the code.
Before that: Lead Data Scientist shipping ML models to production, client-facing consultant to the
engineering teams of a global investment bank, and backend Java.

<details>
<summary><b>More projects</b></summary>

| Project | What it is |
|---|---|
| [**buildgate**](https://github.com/ljammula/buildgate) | The earlier, unattended agent factory: a sandboxed build-and-verify loop to a PR. Over 10 tasks × 2 runs per arm it passed 17 of 20 to bare Codex's 19 (same model), within noise; 0 interventions in both arms. [Console tour](https://ljammula.github.io/buildgate/) |
| [**software-design-patterns**](https://ljammula.github.io/software-design-patterns/) | WAL, LSM trees, quorums, fencing tokens, two-phase commit and 43 more, each a deterministic Go simulation run without and with the pattern: 32 scored on 30 seeded faults, 16 on a cost metric |
| [**todo-kafka-service**](https://github.com/ljammula/todo-kafka-service) | Go API whose writes flow through Kafka into Postgres; idempotent consumers, Redis idempotency keys, redelivery on failure |
| [**todo-service**](https://github.com/ljammula/todo-service) | The same task API over REST and as MCP tools for agents |

</details>

#### Stack

Go · Python · Java · C# · TypeScript — Postgres · Redis · Kafka — Docker · Temporal · pgvector · GCP · Azure —
Claude Code · Codex · Copilot CLI · MCP

[Résumé](https://narsimha-jammula-dev.github.io/) ·
[LinkedIn](https://www.linkedin.com/in/laxmi-narsimha-reddy-jammula-37486228/) ·
jlnarsimhareddy@gmail.com
