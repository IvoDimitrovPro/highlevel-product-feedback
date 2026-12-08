# Project Management as an AI-agent operating system - 2026-12-08

## Goal
HighLevel should be the source of truth for business work, with complete, secure programmatic operability. External and native agents should plan, execute, delegate, verify and report work through supported interfaces; users open the UI only when they choose to inspect or intervene. This is a proposed product contract, not a claim that every feature is missing.

## Verified baseline
- [REST Projects API](https://marketplace.gohighlevel.com/docs/ghl/projects/projects-api/index.html): location-bound OAuth/PIT, Version v3, workspace/tasks/comments/recurrence scopes, hierarchy, list membership and status management. The October 30 research recorded 45 endpoints at the time; not a current endpoint count.
- [Official MCP guide](https://help.gohighlevel.com/support/solutions/articles/155000009246): OAuth hosted connection and supported space/list/task/subtask, status/value and comment operations. October 30 authenticated Codex MCP read returned HTTP 200 for get-projects-spaces; writes, cross-location selection and all permissions were not verified. The location-list call failed then; this is historical, not a current outage claim.
- [Tasks API](https://marketplace.gohighlevel.com/docs/ghl/projects/tasks/index.html): CRUD, search, batch fetch, custom fields and subtasks. [Search](https://marketplace.gohighlevel.com/docs/ghl/projects/search-projects-tasks/index.html) supports updatedAt filters/sorting, and [Create](https://marketplace.gohighlevel.com/docs/ghl/projects/create-projects-list-task/index.html) documents a required due date and at most one assignee. Do not request basic operations as if absent.
- [Webhook catalog](https://marketplace.gohighlevel.com/docs/category/webhook/) and [TaskCreate](https://marketplace.gohighlevel.com/docs/webhook/TaskCreate/index.html): generic task events exist; the documented example is contact-centric. Confirm actual Project Management event coverage rather than assuming it.
- No fresh authenticated mutation or full MCP tool inventory was performed on December 8; gaps in documentation are requests for confirmation or completion, not demonstrated runtime failures.

## Four independently actionable deliverables
1. PM-001: complete REST/MCP/UI capability parity, machine-readable metadata and missing lifecycle actions. Define optional backlog dates, resource relations/dependencies and human-readable field schemas.
2. PM-002: agent principals, permission-scoped delegation and auditable execution. Distinguish the assigning human, executing agent and approving human. Support safe handoff and explicit blocked/failed states.
3. PM-003: event-driven work and integration with native Workflows, with reliable change feed and replay. Avoid polling or feedback loops.
4. PM-004: idempotent, concurrency-safe writes and recoverable bulk actions, with explicit errors and verification.

## Acceptance scenarios
| ID | Test | Expected evidence |
| --- | --- | --- |
| A1 | Discover an authorized location, spaces, lists, fields and statuses | Stable IDs, supported actions, required/optional fields and scopes without UI scraping |
| A2 | Create a project hierarchy, task, subtask and comment | REST and MCP readback match the UI, including list membership |
| A3 | Create a backlog task without inventing a deadline; assign supported workers | Explicit success or documented product constraint |
| A4 | Set dependency, mark blocker done and find ready work | Dependency graph, readiness and transition are verifiable |
| A5 | Agent A delegates a task to Agent B, then requests human approval | Distinct actor/run IDs, scoped access, assignment and handoff history |
| A6 | Revoke agent access and attempt access to an unauthorized location | Denial without leaking records or cross-tenant metadata |
| A7 | Change task status, assign, mention, delete/restore | Typed events with stable IDs, timestamps and actor; replay and reconciliation include deletion |
| A8 | Simulate delivery retry and duplicate event | One downstream action; replayable delivery diagnostics |
| A9 | Retry task creation after response loss | Exactly one task, same ID |
| A10 | Two agents update the same version | Explicit conflict or safe merge, no lost update |
| A11 | Bulk update with one invalid record | Per-item success/failure, recoverable operation and no hidden partial result |
| A12 | Complete onboarding from template/requirements through verification | Human sees progress, blockers, evidence and approvals without re-entering work manually |

## Definition of done
Publish versioned specs, MCP tool mapping, permissions/entitlements matrix, migration notes and sample agent integration. Demonstrate the scenarios in a disposable location with no production customer data. Document any intentionally unsupported operation. Existing features count as delivered only for their verified scope.
