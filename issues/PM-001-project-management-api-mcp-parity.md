# PM-001 — API / MCP: Complete agent-operable project lifecycle

**Product:** Project Management
**Type:** Integrations
**Status:** New
**Impact:** High
**Date reported:** 2026-12-08
**Source:** [Agent operability brief](https://github.com/IvoDimitrovPro/highlevel-product-feedback/blob/main/references/project-management-agent-operability-2026-12-08.md); [Projects API](https://marketplace.gohighlevel.com/docs/ghl/projects/projects-api/index.html); [Project Management MCP](https://help.gohighlevel.com/support/solutions/articles/155000009246) - verified 2026-12-08

## Observed
REST v3 already covers core hierarchy, task CRUD, search, comments, statuses, list membership and recurrence. MCP documentation confirms basic task/space/list operations, custom field values and comments. The complete per-operation parity matrix, including all UI-only operations, was not established. The October 30 live MCP read succeeded for Spaces; writes were not verified.

## Why it matters
An external agent should be able to execute an entire project without an employee translating its plan into UI clicks.

## Expected
Publish a versioned REST/MCP/UI coverage matrix with capability discovery and usable schemas. Close uncovered gaps, including dependency relationships, moving/copying hierarchy, templates, attachments/checklists and field/status configuration wherever supported in the UI; document any intentional differences. Support unambiguous resource discovery, optional due dates for backlog tasks where appropriate, and multiple assignees if supported by the product. The current [create task contract](https://marketplace.gohighlevel.com/docs/ghl/projects/create-projects-list-task/index.html) requires a due date and permits only one assignee. Return IDs and read-back verification. See [acceptance tests](https://github.com/IvoDimitrovPro/highlevel-product-feedback/blob/main/references/project-management-agent-operability-2026-12-08.md).

## HighLevel response
No complete delivery established for this specific requirement. Existing REST/MCP features are acknowledged in the linked brief.
