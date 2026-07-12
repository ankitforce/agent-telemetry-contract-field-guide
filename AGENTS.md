# Agent Instructions

Read order:

1. `README.md`
2. `agent/manifest.json`
3. `docs/agent-telemetry-contract.md`
4. `checklists/agent-telemetry-review.md`
5. `schemas/agent-session.schema.json`
6. `templates/agent-session.example.json`
7. `sources.md`

Allowed tasks:

- Draft a telemetry contract for a specific AI-agent workflow.
- Convert a task transcript into an `agent-session` record.
- Review whether a proposed tool permission has enough evidence and approval points.
- Create a concise gap analysis for an agent rollout.

Safety boundaries:

- Do not request or store secrets, cookies, tokens, private keys, subscriber data, or unrelated browser history.
- Do not invent evidence. Mark missing fields as `unknown` or `not_recorded`.
- Keep public outputs free of local absolute paths and private workspace details.
- Treat community radar as discovery, not proof.

Output style:

- Be concrete and operational.
- Separate facts, assumptions, and recommendations.
- Prefer checklists and structured records over generic prose.
