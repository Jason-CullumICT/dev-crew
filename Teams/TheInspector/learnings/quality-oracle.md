# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Audit: 2026-12-12

### Project Architecture (Critical to Understand)

This repo contains **two separate applications**:

| App | Directory | Spec | FR Scheme |
|-----|-----------|------|-----------|
| Self-Judging Workflow Engine | `Source/` | `Specifications/workflow-engine.md` + `Plans/self-judging-workflow/requirements.md` | `FR-WF-001` to `FR-WF-013` |
| Dev Workflow Platform (portal) | `portal/` | `Specifications/dev-workflow-platform.md` | `FR-001` to `FR-069` |

The inspector config (`source.dirs: ["Source/"]`) targets only the **Source/** app. Do not confuse FRs from dev-workflow-platform.md with Source/ coverage — they target `portal/`.

### Traceability Enforcer Scope

`python3 tools/traceability-enforcer.py` checks only the **most recently modified** `Plans/*/requirements.md`. As of this run, it targets `Plans/self-judging-workflow/requirements.md` (FR-WF-001 to FR-WF-013). It does NOT cover:
- `Specifications/dev-workflow-platform.md` (74 FRs for portal/)
- `Plans/dependency-linking/requirements.md` (16 FR-dependency-* IDs)

To check dependency plan: `python3 tools/traceability-enforcer.py --plan dependency-linking`

### Spec Coverage (Source/ App)

- **FR-WF-001 to FR-WF-013**: 13/13 fully traced ✅ (enforcer passes)
- **FR-dependency-***: 15/16 traced; `FR-dependency-search` is NOT wired into app.ts ❌
- **FR-001 to FR-069**: 0/74 traced in Source/ (by design — targets portal/)

### Persistent Open Issues (as of 2026-12-12)

| ID | Severity | Issue |
|----|----------|-------|
| QO-001 | P1 | `GET /api/search` not registered in `Source/Backend/src/app.ts` despite implementation in `workflow.ts` and test expectations in `search.test.ts` |
| QO-002 | P2 | Route handlers in `workItems.ts` and `workflow.ts` import directly from store, bypassing the service layer (architecture rule violation) |
| QO-003 | P2 | Portal: `UpdateBugInput` and `UpdateFeatureRequestInput` in `portal/Shared/api.ts` missing `blocked_by?: string[]` (FR-dependency-api-types) |
| QO-004 | P2 | Portal: No `seed.ts` in `portal/Backend/src/database/` (FR-dependency-seed) |
| QO-005 | P2 | Portal: `DependencySection.test.tsx` and `BlockedBadge.test.tsx` missing from `portal/Frontend/tests/` (FR-dependency-frontend-tests) |
| QO-006 | P3 | Dual logger architecture — `src/utils/logger.ts` and `src/logger.ts` (wrapper). Store uses utils, routes use wrapper |
| QO-007 | P3 | `eslint-disable-next-line react-hooks/exhaustive-deps` in `useWorkItems.ts:63` and `DependencyPicker.tsx:82` |

### Useful File Paths for Future Audits

- Traceability enforcer: `tools/traceability-enforcer.py`
- Source app entry: `Source/Backend/src/app.ts`
- Route registration (missing search): `Source/Backend/src/app.ts:22-31`
- Known broken tests: `Source/Backend/tests/routes/search.test.ts` (self-documented as failing)
- Portal plan delta: `Plans/dependency-linking/requirements.md` (Implementation Delta section)
- Portal api types: `portal/Shared/api.ts`

### Common Pattern Violations Found

1. **Route-to-store direct access** (not route-to-service-to-store) is pervasive in Source/Backend/src/routes/
2. **Traceability enforcer blind spot**: Only checks most recently modified plan, not all Specifications/
3. **Search endpoint gap**: Frontend DependencyPicker will silently fail on /api/search calls
