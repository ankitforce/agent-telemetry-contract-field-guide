# Agent Telemetry Contract

An AI-agent telemetry contract is the minimum record an agent should leave when it performs delegated work.

The contract exists because agent authority is expanding from read-only assistance into write-capable action across files, email, calendars, browsers, shells, APIs, and connectors.

## Five Required Fields

1. Intent: what the user wanted.
2. Boundary: what the agent was allowed to read, write, execute, or send.
3. Evidence: what sources, files, logs, tests, or tool outputs supported the work.
4. Action: what the agent changed or proposed.
5. Human decision: what was approved, edited, rejected, reversed, or left pending.

## Authority Rule

The more authority an agent has, the more reviewable its trail should be.

Draft-only agents can leave lightweight notes. Write-capable agents need approval points, changed-state records, and final human decisions. Background or multi-agent workflows need subtask ownership, exception summaries, and final artifacts.

## Exclusions

A telemetry contract should not become surveillance. Do not collect secrets, private keys, cookie values, unrelated browser history, or full sensitive content unless it is necessary and explicitly allowed.
