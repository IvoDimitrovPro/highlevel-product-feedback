# PM-002 — Agents: Scoped identities and accountable delegation

**Product:** Project Management
**Type:** Feature
**Status:** New
**Impact:** High
**Date reported:** 2026-12-08
**Source:** [Agent operability brief](https://github.com/IvoDimitrovPro/highlevel-product-feedback/blob/main/references/project-management-agent-operability-2026-12-08.md); [Projects API](https://marketplace.gohighlevel.com/docs/ghl/projects/projects-api/index.html); [Project Management MCP](https://help.gohighlevel.com/support/solutions/articles/155000009246) - verified 2026-12-08

## Observed
The documented REST API is location-scoped; MCP authorizes users through OAuth. Dedicated service/agent principals, agent assignment and a durable delegation contract have not been established.

## Why it matters
Multiple autonomous agents must collaborate with humans without sharing accounts or losing traceability.

## Expected
Provide distinct agent identities or delegated service principals with explicit location, space/list and action scopes. Allow agents to be assignees or workers without pretending to be human users; record agent/run identity, requester, task claim/lease, handoff, blockers, approval and evidence links. Enforce least privilege, revocation, human override and tenant isolation. Publish audit history and supported OAuth/service access. See [acceptance tests](https://github.com/IvoDimitrovPro/highlevel-product-feedback/blob/main/references/project-management-agent-operability-2026-12-08.md).

## HighLevel response
No complete delivery established for this specific requirement. Existing REST/MCP features are acknowledged in the linked brief.
