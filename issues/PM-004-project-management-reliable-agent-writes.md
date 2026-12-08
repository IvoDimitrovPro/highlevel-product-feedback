# PM-004 — Reliability: Safe bulk changes and concurrent agent writes

**Product:** Project Management
**Type:** Integrations
**Status:** New
**Impact:** High
**Date reported:** 2026-12-08
**Source:** [Agent operability brief](https://github.com/IvoDimitrovPro/highlevel-product-feedback/blob/main/references/project-management-agent-operability-2026-12-08.md); [Projects API](https://marketplace.gohighlevel.com/docs/ghl/projects/projects-api/index.html); [Project Management MCP](https://help.gohighlevel.com/support/solutions/articles/155000009246) - verified 2026-12-08

## Observed
REST documents rate limits, search cursors and batch reads. A complete contract for idempotent multi-step writes, concurrency checks, bulk mutation partial failures and recovery has not been established.

## Why it matters
Agents retry after timeouts, operate in parallel and make coordinated updates; duplicate tasks and silent lost updates undermine project state.

## Expected
Expose idempotency keys or deterministic external IDs, optimistic concurrency with explicit conflicts, safe bulk writes with per-item results, dry-run/validation for destructive changes, structured error reasons, retry hints and read-after-write verification. Define pagination/reconciliation behavior and preserve audit evidence. See [acceptance tests](https://github.com/IvoDimitrovPro/highlevel-product-feedback/blob/main/references/project-management-agent-operability-2026-12-08.md).

## HighLevel response
No complete delivery established for this specific requirement. Existing REST/MCP features are acknowledged in the linked brief.
