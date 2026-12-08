# PM-003 — Events: Reliable project changes and agent triggers

**Product:** Project Management
**Type:** Integrations
**Status:** New
**Impact:** High
**Date reported:** 2026-12-08
**Source:** [Agent operability brief](https://github.com/IvoDimitrovPro/highlevel-product-feedback/blob/main/references/project-management-agent-operability-2026-12-08.md); [Projects API](https://marketplace.gohighlevel.com/docs/ghl/projects/projects-api/index.html); [Project Management MCP](https://help.gohighlevel.com/support/solutions/articles/155000009246) - verified 2026-12-08

## Observed
Task search supports updatedAt-based incremental reads. The published [TaskCreate webhook](https://marketplace.gohighlevel.com/docs/webhook/TaskCreate/index.html) is contact-centric; a complete Project Management-specific event and workflow trigger contract for task, comment, dependency and hierarchy changes was not established.

## Why it matters
Agents should react to assigned work, unblocked dependencies and human feedback without repeatedly polling every project.

## Expected
Expose scoped events and native Workflow triggers/actions for task creation/update/assignment/status/due dates, comments/mentions, dependency changes, hierarchy and deletion/restoration. Include stable event/resource IDs, actor, previous/new values or change mask, timestamps, delivery status, retry/replay and documented deduplication semantics. Support incremental reconciliation including deletions, and prevent agent feedback loops. See [acceptance tests](https://github.com/IvoDimitrovPro/highlevel-product-feedback/blob/main/references/project-management-agent-operability-2026-12-08.md).

## HighLevel response
No complete delivery established for this specific requirement. Existing REST/MCP features are acknowledged in the linked brief.
