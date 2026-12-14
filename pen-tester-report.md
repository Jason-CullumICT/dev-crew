## Attack Surface Map Complete

**11 findings** written to `Teams/TheGuardians/artifacts/attack-surface-map.md` and learnings updated.

---

### Summary by Severity

| ID | Title | Severity |
|----|-------|----------|
| PEN-001 | Complete Authentication Bypass — No Auth Middleware | **Critical** |
| PEN-002 | Zendesk Webhook Has No HMAC Signature Verification | **Critical** |
| PEN-003 | State Machine Bypass via `overrideRoute: fast-track` | **Critical** |
| PEN-004 | No Pagination Upper Bound — Full Data Enumeration | High |
| PEN-005 | Soft-Deleted Blocker Causes Permanent Dispatch Block | High |
| PEN-006 | Manual `/approve` Override with No Role Check | High |
| PEN-007 | Intake Webhooks Accept Invalid Enum Values | Medium |
| PEN-008 | Unbounded `blockedBy` Array — Dependency Flooding | Medium |
| PEN-009 | Race Condition in Status Transition Handlers | Medium |
| PEN-010 | Unprotected Prometheus `/metrics` Endpoint | Low |
| PEN-011 | Unimplemented `/api/search` — Future Attack Surface | Low |

---

### Highest-Impact Chain (3 HTTP calls, zero auth)

```
POST /api/intake/zendesk         → inject a work item
POST /api/work-items/<id>/route  {"overrideRoute":"fast-track"}  → skip all review, go to Approved
POST /api/work-items/<id>/dispatch {"team":"TheATeam"}           → dispatch to dev team
```

This directly achieves all four red-team objectives. The root cause across every finding is the **complete absence of authentication middleware** in `app.ts`.
