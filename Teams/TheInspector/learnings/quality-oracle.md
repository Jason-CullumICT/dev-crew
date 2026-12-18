# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Audit: 2026-12-18 (Full Audit)

### Key Structural Facts

| Item | Detail |
|------|--------|
| Spec dir | `Specifications/` (3 domain specs) |
| Plans dir | `Plans/` (8 plans with requirements.md, 11 plans without) |
| Source dirs | `Source/Backend/src/`, `Source/Frontend/src/`, `Source/Shared/` |
| Test dirs | `Source/Backend/tests/`, `Source/Frontend/tests/` |
| Active enforcer target | `Plans/self-judging-workflow/requirements.md` (most recently modified) |

### Coverage by Plan (at time of audit)

| Plan | Scope | Coverage |
|------|-------|----------|
| self-judging-workflow | Source/ | 13/13 (100%) ✅ |
| dependency-linking | portal/ (not Source/) | ~15/17 (88%) in portal; enforcer doesn't scan portal/ |
| dev-workflow-platform | Source/ (future) | 0/32 (0%) |
| orchestrated-dev-cycles | Source/ (future) | 0/17 (0%) |
| dev-cycle-traceability | Source/ (future) | 0/20 (0%) |
| image-upload | Source/ (future) | 0/20 (0%) |
| duplicate-deprecated-status | Source/ (future) | 0/15 (0%) |
| orchestrator-cycle-dashboard | Source/ (future) | 0/7 (0%) |

### File Navigation Shortcuts

- **Traceability enforcer**: `tools/traceability-enforcer.py` — scans one plan at a time (most recently modified)
- **Backend routes with store access**: `Source/Backend/src/routes/workItems.ts`, `workflow.ts`, `intake.ts`
- **Logger abstraction**: `Source/Backend/src/logger.ts` (re-export) → `Source/Backend/src/utils/logger.ts` (implementation)
- **Intentionally failing test**: `Source/Backend/tests/routes/search.test.ts` (GET /api/search not wired in app.ts)
- **Frontend test gaps**: Layout, PriorityBadge, StatusBadge, TypeBadge, DebugPortalPage, useDashboard, useWorkItems

### Persistent Findings from This Audit

#### P1
- None

#### P2
1. **Enforcer single-plan blindspot**: `traceability-enforcer.py` only scans the most recently modified requirements.md. 7 plans with requirements are invisible to the gate.
2. **FR number collisions**: FR-070 is used in both `image-upload` and `orchestrator-cycle-dashboard` plans for different requirements.
3. **Architecture violation — direct store access from routes**: `workItems.ts`, `workflow.ts`, `intake.ts` all bypass service layer for WorkItem CRUD; no WorkItemService exists.
4. **Missing /api/search endpoint (FR-dependency-search)**: Test file documents the gap; route exists in portal/ but not wired in Source/ app.ts.

#### P3
5. **Dashboard route missing Prometheus metrics**: `routes/dashboard.ts` logs but records no Prometheus metrics for domain-significant operations.
6. **Frontend test coverage gaps**: 7 frontend source files have zero test coverage (Layout, PriorityBadge, StatusBadge, TypeBadge, DebugPortalPage, useDashboard, useWorkItems).
7. **portal/Backend/src/database/seed.ts missing**: FR-dependency-seed explicitly flagged ❌ Missing in plan status table; seed.ts file absent.

#### P4
8. **eslint-disable comments**: 2 instances in production source (DependencyPicker.tsx:82, useWorkItems.ts:63) with react-hooks/exhaustive-deps.
9. **Silenced search errors without logging**: DependencyPicker.tsx:56 catch block suppresses errors with no log call (comment justifies it).

### Patterns to Check in Future Audits
- Run enforcer against ALL plans: `python3 tools/traceability-enforcer.py --file Plans/<plan>/requirements.md`
- Check `portal/` directory separately — dependency-linking targets it, enforcer only scans Source/
- FR number namespace collisions — recommend scoped FR IDs (e.g., FR-IMG-XXX, FR-OCD-XXX)
