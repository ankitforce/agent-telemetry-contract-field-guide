# Agent Tasks

## Draft A Telemetry Contract

Input:
- workflow name
- tools/connectors involved
- data sources
- write actions
- approval requirements

Output:
- intent boundary
- permission boundary
- evidence requirements
- action log requirements
- human decision record
- excluded data list

## Create A Session Record

Input:
- task summary or transcript
- files/tools touched
- approvals requested
- final outcome

Output:
- JSON matching `schemas/agent-session.schema.json`
- short explanation of missing or uncertain fields

## Review A Permission Boundary

Input:
- proposed agent capability
- affected systems
- risk level

Output:
- approve / approve with conditions / reject
- required telemetry fields
- required human approval points
- retention recommendation
