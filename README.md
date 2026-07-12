# Agent Telemetry Contract Field Guide

This repo accompanies the Substack article:

https://ankitkumar3514.substack.com/p/agent-telemetry-contract

It turns the article's argument into reusable artifacts for teams adopting AI agents across files, inboxes, calendars, shells, browsers, APIs, and enterprise connectors.

## Start Here

- Read `docs/agent-telemetry-contract.md` for the operating model.
- Use `checklists/agent-telemetry-review.md` before expanding agent permissions.
- Use `schemas/agent-session.schema.json` to standardize reviewable records.
- Copy `templates/agent-session.example.json` as a starting point for a session log.

## What Humans Can Use

- A checklist for deciding whether an agent action needs stronger review.
- A schema for capturing intent, permissions, evidence, action, and human decision.
- A source note that separates official claims from community radar.

## What Agents Can Do

Agents can read the manifest and produce:

- a telemetry contract for a new workflow
- an agent-session record from a transcript or task summary
- a review checklist for a proposed tool or connector
- a gap analysis for an existing agent rollout

## What Is Intentionally Excluded

This repo does not include private drafts, cookies, tokens, account data, subscriber data, local browser data, or raw private working notes.

It does not claim that every community report is fact. Community radar should be used to identify questions, then verified against official or reputable sources.
