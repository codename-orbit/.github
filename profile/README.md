# codename-orbit

Autonomous, non-IDE agentic software engineering platform built on **Antigravity SDK** and strict **BYOK (Bring Your Own Key)**.

> **Roadmap & Progress:** Tracked across all repositories in [codename-orbit Projects](https://github.com/orgs/codename-orbit/projects/4).

## Core Principles
- **Agent-First App, Not an IDE:** A standalone command center to run and supervise parallel agents synchronously and asynchronously — decoupled from any single IDE or repository, designed to dual-wield alongside your editor of choice.
- **Artifact-Driven Workflow:** Guide agents through structured artifacts (plans, reports, diffs, test logs) with direct feedback, lifecycle hooks, and Human-in-the-Loop (HITL) approvals.
- **Strict BYOK:** Powered by the Antigravity SDK using your own Gemini / Vertex AI or OpenAI-compatible API keys — no OAuth token proxying or subscription pooling.
- **Safe Local Execution:** Hybrid OS-level and optional container sandboxes, clean workspace/`git worktree` separation, and configurable tool-execution policies by default.

## Repositories
- [`architecture`](https://github.com/codename-orbit/architecture) — PRD, Non-Goals Matrix, ADRs, UML 2.x diagrams, threat model, and shared event contracts.
- `core` *(planned)* — Python orchestrator, `AgentRuntimeAdapter`, HITL hooks, and hybrid `SandboxProvider`.
- `byok-proxy` *(planned)* — Local sidecar gateway for multi-provider BYOK routing and budget limits.
- `ui` *(planned)* — Local-first Desktop Agent Command Center client.

## License
All repositories in this organization are licensed under the **Apache License 2.0** unless noted otherwise.
