# Agent Telemetry Review Checklist

Use this before enabling or expanding an AI-agent workflow.

- [ ] The user intent is recorded in plain language.
- [ ] Read permissions are listed.
- [ ] Write permissions are listed.
- [ ] Tool and connector access is listed.
- [ ] Approval points are defined before irreversible actions.
- [ ] Evidence requirements are defined.
- [ ] Output artifacts are named.
- [ ] Exceptions and reversals are captured.
- [ ] Human owner of final acceptance is named.
- [ ] Retention period is defined.
- [ ] Excluded data is defined.
- [ ] Public artifacts are checked for secrets and local paths.

## Decision

- Approve when the agent's authority, evidence, and human decision record are aligned.
- Approve with conditions when the workflow is useful but missing a review field.
- Reject when the agent can change shared state without an inspectable trail.
